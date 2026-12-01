---
title: "d04：权限审批 Channel 竞态仲裁与 Context 级联取消深挖"
date: "2026-12-01"
updated: "2026-12-01T22:00:00.000Z"
category: "crush"
categories: ["crush"]
tags: ["Crush", "Go", "Permission", "Channel", "Context", "并发编程", "os/exec"]
---

# d04：权限审批 Channel 竞态仲裁与 Context 级联取消深挖

> **源项目地址**：[charmbracelet/crush](https://github.com/charmbracelet/crush)（重点对照源码：`internal/permission/permission.go`、`internal/agent/agent.go`、`internal/shell/exec_windows.go` 与 `internal/shell/exec_unix.go`）

上一篇拆解完 `demo=1`（Agent 主循环与忙态排队折叠）后，继续用 `demo-agent-loop` 推进阶段二的另外两块硬骨头：**`demo=4`（Channel 权限拦截与并发竞态仲裁）** 和 **`demo=5`（`context.Context` 级联取消与跨平台子进程清理）**。

这两部分代码量不大，但几乎每一行都在防御并发死锁、状态撕裂和子进程管道卡死。下面把阅读过程中陆续拆出来的 **6 个核心追问** 整理成文。

![权限审批 Channel 竞态仲裁与 Context 级联取消全景图](/img/crush/d04-permission-and-cancel.svg)

---

## 1. 从 Demo 4 看 `PermissionService`：权限模式与跨协程审批骨架

在 Crush 的 [internal/permission/permission.go](https://github.com/charmbracelet/crush/blob/main/internal/permission/permission.go) 中，工具协程（比如准备落盘改文件的 `EditTool` 或准备执行命令的 `BashTool`）不能直接弹窗卡住整个系统，而是通过 `PermissionService` 完成跨协程挂起与放行：

- **三种权限模式**：
  - `PermissionModeNormal`：只读白名单自动放行，其余操作挂起等待外部订阅者决定 `Grant`（仅本次）、`GrantPersistent`（按 `PermissionKey` + 命令粒度 `GrantKey` 在本会话记住）或 `Deny`（拒绝）。
  - `PermissionModeYolo`：普通操作免确认直接放行，但命中高危特征（如 `rm -rf`、`mkfs`）会直接返回 `ErrDangerousCommandDenied` 拦截。
  - `PermissionModeSysadmin`：全放行模式（非交互批处理或纯工具演练时使用）。

核心挂起与唤醒骨架如下（摘自教学 Demo `demo-agent-loop/permission.go`）：

```go
func (s *PermissionService) Request(ctx context.Context, req PermissionRequest) (bool, error) {
	if err := ctx.Err(); err != nil {
		return false, err
	}

	s.mu.Lock()
	mode := s.mode

	// 1. 先检查免审批模式（Sysadmin 全放行，Yolo 放行普通命令但拦截高危命令）
	switch mode {
	case PermissionModeSysadmin:
		s.mu.Unlock()
		s.publishNotification(PermissionNotification{
			SessionID:  req.SessionID,
			ToolCallID: req.ToolCallID,
			Granted:    true,
		})
		return true, nil
	case PermissionModeYolo:
		s.mu.Unlock()
		if req.Danger != "" {
			s.publishNotification(PermissionNotification{
				SessionID:  req.SessionID,
				ToolCallID: req.ToolCallID,
				Denied:     true,
			})
			return false, fmt.Errorf("%w: %s", ErrDangerousCommandDenied, req.Danger)
		}
		s.publishNotification(PermissionNotification{
			SessionID:  req.SessionID,
			ToolCallID: req.ToolCallID,
			Granted:    true,
		})
		return true, nil
	}

	// 2. 检查当前会话是否已经通过 GrantPersistent 记住过该授权键
	key := permissionKeyFor(req)
	if s.sessionGrants[key] {
		s.mu.Unlock()
		s.publishNotification(PermissionNotification{
			SessionID:  req.SessionID,
			ToolCallID: req.ToolCallID,
			Granted:    true,
		})
		return true, nil
	}

	// 3. 登记一条待审批记录，respCh 必须带 1 个缓冲
	s.nextID++
	if req.ID == "" {
		req.ID = fmt.Sprintf("perm-%d", s.nextID)
	}
	respCh := make(chan bool, 1)
	s.pending[req.ID] = pendingRequest{req: req, respCh: respCh}
	s.mu.Unlock()

	defer func() {
		s.mu.Lock()
		delete(s.pending, req.ID)
		s.mu.Unlock()
	}()

	s.publishRequest(req)

	// 4. 关键 select：同时等待“用户审批结果”与“上下文取消”
	select {
	case <-ctx.Done():
		if _, wonCancel := s.takePending(req.ID); wonCancel {
			s.publishNotification(PermissionNotification{
				SessionID:  req.SessionID,
				ToolCallID: req.ToolCallID,
				Cancelled:  true,
			})
			return false, ctx.Err()
		}
		<-respCh
		return false, ctx.Err()
	case granted := <-respCh:
		return granted, nil
	}
}
```

---

## 2. 拆解 Demo 4 的 4 个核心并发追问

### Q1：刚 `s.mu.Lock()`，为什么进 `switch case` 就立刻释放锁？

这里故意**不用 `defer s.mu.Unlock()`**，而是在每个提前出口手动放锁，背后有三个配合在一起的原因：

1. **不能用 `defer`（最核心）**：如果没走免审批分支，函数会卡在下面的 `select` 里干等外部审批。要是写了 `defer s.mu.Unlock()`，锁就会一直占到 `Request` 返回；此时外部协程调 `Grant()` / `Deny()` 进 `resolve()` 需要拿 `s.mu.Lock()`——结果 **`Request` 拿着锁等审批，审批等 `Request` 放锁，直接死锁**（连 `ctx.Done()` 里的 `takePending` 都会自死锁）。
2. **为什么不干脆在 `switch` 前放锁，而要拖到 `case` 里放？**：为了把正常路径的三个操作合并成**一次连续的原子临界区**：
   - 读 `s.mode`（防并发 `SetMode` 竞争）；
   - 查 `s.sessionGrants[key]`；
   - 自增 `s.nextID` 并写入 `s.pending[req.ID]`。
   如果进 `switch` 命中了快路径，后面两步不会走了，立刻放锁即可；没命中就不放锁顺着往下走完这三步，既省一次加解锁，也防止检查和登记之间被插队。
3. **为什么要在 `publishNotification` 之前释放 `s.mu`？**：`PermissionService` 里有两把锁——`s.mu`（保护权限状态）和 `s.subsMu`（保护订阅列表）。`publishNotification` 内部会加 `s.subsMu.RLock()`，而且发通知用的是值拷贝的 `req` 字段，根本不碰 `s.mu` 保护的共享状态。先放 `s.mu` 再发通知，既**避免两把锁嵌套**（防止不同加锁顺序埋下死锁隐患），又能**缩小临界区**。

---

### Q2：`select` 是异步循环吗？授权成功时到底是哪里往 `respCh` 写的？

先纠正一个第一眼容易误解的点：**这里的 `select` 外面没有 `for`，它不是循环，而是一个单次阻塞等待器**——工具协程停在这里不动，直到 `ctx.Done()` 或 `respCh` 中任意一个先有信号，就执行对应分支并直接 `return`。

授权成功的数据流由**两个协程接力完成**：

1. **工具协程（调用 `Request`）**：创建带 1 个缓冲的 `respCh := make(chan bool, 1)`，把它连同请求塞进共享字典 `s.pending[req.ID]`，调用 `s.publishRequest(req)` 把 `req` 广播出去，然后阻塞在 `select`。
2. **UI / 审批协程（消费 `Subscribe(ctx)`）**：从 `reqCh` 收到弹窗请求后，根据用户操作调用 `perm.Grant(req.ID)`、`perm.GrantPersistent(req.ID)` 或 `perm.Deny(req.ID)`。
3. **统一汇入 `resolve()` 写入结果**：三个方法底层都调 `resolve`：

```go
func (s *PermissionService) resolve(id string, granted bool, onWin func(PermissionRequest)) bool {
	s.mu.Lock()
	p, ok := s.pending[id]
	if !ok {
		s.mu.Unlock()
		return false
	}
	delete(s.pending, id)
	if onWin != nil {
		// 在锁内写入 sessionGrants，防止输给 Deny 的 GrantPersistent 泄露永久授权
		onWin(p.req)
	}
	s.mu.Unlock()

	s.publishNotification(PermissionNotification{
		SessionID:  p.req.SessionID,
		ToolCallID: p.req.ToolCallID,
		Granted:    granted,
		Denied:     !granted,
	})

	p.respCh <- granted // <-- 就是这里唤醒工具协程！
	return true
}
```

---

### Q3：取消和审批同一纳秒撞车怎么办？“情况 B”时序拆解

当用户按 `Esc` 取消（触发 `ctx.Done()`）和前端几乎同时点击 `Grant` 撞在一起时，靠 **`s.mu` 锁内对 `s.pending[req.ID]` 的“查并删”**充当唯一裁判：

- **情况 A（`wonCancel == true`，取消抢赢）**：`takePending(req.ID)` 抢先把 `req.ID` 从 `s.pending` 删掉。慢了 1 纳秒才进 `resolve()` 的审批协程查不到 `!ok`，直接 `return false`——不发 `Granted` 通知，不执行 `onWin`（绝不泄露 `GrantPersistent`），也不写 `respCh`。取消方放心发唯一一条 `Cancelled: true` 通知后退出。
- **情况 B（`wonCancel == false`，审批抢赢但 `select` 走了 `ctx.Done()`）**：很多读者第一眼会卡在这里——既然已经取消了，为什么还要等一句 `<-respCh`？

把时间线拉慢拆开就完全清楚了，原因在于 **`resolve` 是先删 `pending`，最后才写 `respCh`**：

| 时刻 | 工具协程 (`Request`) | 共享 `s.pending` | UI 审批协程 (`Grant -> resolve`) |
| :--- | :--- | :--- | :--- |
| **T0** | 卡在 `select`，同时等 `ctx.Done()` 和 `respCh` | 有 `"perm-1"` | 刚收到弹窗请求，用户点了允许 |
| **T1** | *(继续阻塞)* | **被 `resolve` 加锁删掉** | 抢到 `s.mu`，**删掉 `"perm-1"`**，释放 `s.mu`（审批抢赢，但**还没写 `respCh`**） |
| **T2** | **外部触发 `cancel(ctx)`！** 此时 `respCh` 还是空的，`select` 立刻进入 `case <-ctx.Done():` | 空 | 正准备执行 `publishNotification(Granted)` |
| **T3** | 调 `takePending("perm-1")` 加锁去查 | 空（查不到！） | *(正在发 `Granted` 通知)* |
| **T4** | 拿到 `wonCancel = false`（发现审批先赢了），**跳过 `if`（绝不再发 `Cancelled` 通知）**，停在 `<-respCh` 等一下 | 空 | 发完 `Granted` 通知，执行 **`p.respCh <- true`** |
| **T5** | `<-respCh` 收到并丢弃这个 `true`，最终执行 `return false, ctx.Err()` | 空 | `resolve` 返回 `true`，彻底结束 |

这里有三个精妙的保障：
1. **不会死锁**：在 `Request` 退出前，只有 `takePending` 和 `resolve` 会删 `s.pending[req.ID]`。既然 `takePending` 没删到，**100% 说明是 `resolve` 删走的**，而 `resolve` 一旦删成功就必然一路走到 `p.respCh <- granted`。
2. **保证通知不冲突 + 同步汇合**：前端只会收到 `resolve` 发出的 `Granted/Denied`，不会再收到矛盾的 `Cancelled`；同时 `<-respCh` 相当于一个同步汇合点，确保 `resolve` 发完通知收尾后，工具协程才退出（若 `ctx.Done()` 和 `respCh` 同时就绪被 `select` 随机抽中了 `ctx.Done()`，这里也能顺手把缓冲区排空）。
3. **缓冲大小 1（`make(chan bool, 1)`）的双重保险**：就算 `resolve` 写 `p.respCh <- granted` 时工具协程还没走到 `<-respCh`，有 1 个缓冲槽兜着，审批协程也绝不会阻塞。

---

### Q4：先 `select` 再进锁 `takePending`，这算 Double-Check 吗？

**形很像，但本质不是一回事。**

- **相似之处**：都是“锁外感知触发 → 锁内最终确认”。
- **本质区别**：
  - **经典 Double-Checked Locking（如懒汉单例）**：锁外和锁内查的是**同一个条件**（`if obj == nil { Lock(); if obj == nil { ... } }`），核心目的是**性能优化**（平时走无锁快路径，省锁开销）。
  - **这里的 `takePending`**：外层 `select` 看的是 `ctx` 信号，内层抢的是 `s.pending[req.ID]` 的**所有权**，核心目的是**并发仲裁（抢唯一胜者）**。在并发编程里更准确的叫法是 **原子抢占（Atomic Claim / Take）**，本质等价于 **CAS（Compare-And-Swap）**：谁先把状态从“待审批”原子改成“已认领”，谁就拿到唯一终结权。

---

## 3. 从 Demo 5 看 `context.Context` 级联取消的三层穿透

理解完权限模块，再看 `demo=5` 就很顺了。在 `agent.go` 中，`SessionAgent.Run` 并没有直接把内部创建的子 `ctx` 暴露出去，而是把它的 `cancel` 函数按 `sessionID` 存进 `activeCancels` 字典，对外提供 `agent.Cancel(sessionID)` 遥控器：

```go
turnCtx, cancel := context.WithCancel(ctx)
a.activeCancels[sessionID] = cancel
```

这样就形成了**父子两层隔离**：
- **外层父 `ctx`**：管整个程序或通知订阅生命周期（例如 `demo=5a` 中的 `notifCh5a := perm5a.SubscribeNotifications(ctx5a)`）。
- **内层子 `turnCtx`**：只管**当前这一个会话回合**。调用 `agent.Cancel(sessionID)` 时，只触发当前 `turnCtx` 并顺手清空该会话尚未折叠的 `queues`，**不会误伤外层父 `ctx`**（因此 `notifCh5a` 依然活着，能顺利收到 `Cancelled: true` 通知）；而一旦外层父 `ctx` 取消，也会自动级联取消 `turnCtx`。

随后 `turnCtx` 一路向下透传，打通了整条调用链的取消穿透：

1. **5a：穿透挂起的权限审批 + `InterruptedCalls` 记账**
   - 当工具卡在 `perm.Request(turnCtx, ...)` 等用户审批时，外部按 Esc 调用 `agent5a.Cancel("sess-5a")` → `turnCtx` 关闭 → 直接唤醒上一节拆过的 `select { case <-ctx.Done(): ... }`，原子抢占 `pending` 并广播 `NotificationCancelled=true`。
   - 回到 `Run` 循环，检测到 `turnCtx.Err() != nil` 后，还会用一个 `for j := i` 循环把**正在中断的当前工具以及后面尚未跑到的同批所有 `ToolCall.ID`** 全记入 `res.InterruptedCalls`，为阶段三“补齐配对 `tool_result`、避免下次调大模型报 400”做好现场记账。

2. **5b：穿透正在运行的慢速 Shell 命令（防管道永久卡死）**
   - 为什么不能只写普通的 `exec.CommandContext(ctx, ...).Run()`？因为真实终端里，如果 `cmd.exe` 或 `sh` 起了后台孙进程（如 `ping`），且孙进程继承了 `stdout`/`stderr` 管道句柄，取消时默认只杀掉父 shell，孙进程依然抓着管道写端不松手，导致 `cmd.Wait()` **永久卡死**。
   - Demo 对照 Crush 的 [internal/shell/exec_windows.go](https://github.com/charmbracelet/crush/blob/main/internal/shell/exec_windows.go) 与 [internal/shell/exec_unix.go](https://github.com/charmbracelet/crush/blob/main/internal/shell/exec_unix.go) 做了平台分治：
     - **Windows（`exec_windows.go`）**：显式配置 `cmd.WaitDelay = 300 * time.Millisecond`，并把取消后非零退出码统一抹平为 `ctx.Err()`：
       ```go
       cmd := exec.CommandContext(ctx, "cmd", "/C", command)
       cmd.Cancel = func() error {
           if cmd.Process != nil {
               return cmd.Process.Kill()
           }
           return nil
       }
       cmd.WaitDelay = 300 * time.Millisecond
       ```
     - **Unix / macOS（`exec_unix.go`）**：用 `cmd.SysProcAttr = &syscall.SysProcAttr{Setsid: true}` 为子命令建独立进程组，并通过 `context.AfterFunc(ctx, ...)` 向**负 PID（`-cmd.Process.Pid`，代表整个进程组连同孙进程）**先发 `SIGINT` 优雅退出，200ms 后若仍存活则升级为 `SIGKILL`，同时同样配有 `WaitDelay = 500 * time.Millisecond` 兜底。

---

## 4. 关于 `cmd.WaitDelay` 的 2 个延伸追问

### Q5：`cmd.WaitDelay = 300 * time.Millisecond` 写死了，难道要预估任务运行时间？

**完全不用。`cmd.WaitDelay` 不是“任务执行超时时间”。** 就算一条命令正常要跑 10 分钟，设了 `300ms` 也绝不会在 300ms 时把它杀掉。

- **任务能跑多久（执行超时）**：由外部传进去的 **`ctx`** 控制（如 `context.WithTimeout(ctx, 5*time.Minute)` 或用户主动调用 `Cancel`）。
- **`cmd.WaitDelay`（死后 / 取消后的收尾宽限期）**：只管“都已经要结束了，最多再多等几百毫秒收尾”，只在这两种时刻才开始倒计时：
  1. **`ctx` 被取消之后**：Go 调用 `cmd.Cancel` 杀进程，此时起算 300ms；如果孙进程还抓着管道不放，到点强行关管道退出。
  2. **主进程已正常退出，但 I/O 管道还没关**：比如主命令已经干完活退出了，后台残留孙进程仍占着 `stdout` 句柄，主进程退出那一刻才起算 300ms。

---

### Q6：`WaitDelay` 是操作系统提供的能力吗？

**不是，它是 Go 标准库 `os/exec`（Go 1.20 引入）在语言层自己实现的跨平台兜底机制**，底层只是组合了 OS 最基础的“杀进程 + 关文件句柄”。

当 `cmd.Run()` 跑起来时，Go 内部会启动 goroutine 把子进程的 `stdout`/`stderr` 管道数据搬运到 `out`。一旦触发 `ctx` 取消或主进程退出且管道仍未关闭，Go 标准库就会启动 `WaitDelay` 定时器：如果到点管道还没读完关闭，Go 会**直接从父进程这一侧强行 `Close()` 掉管道读端句柄**——搬运 goroutine 立刻报错退出，`cmd.Wait()` 随之解除阻塞。

把两个文件的能力来源分清就一目了然了：
- **Go 标准库能力（跨平台通用）**：`cmd.WaitDelay` 定时强关管道防卡死。
- **OS 内核直接提供的能力**：`exec_unix.go` 里的 `Setsid: true`（新建进程组）与 `syscall.Kill(-pid, SIGINT/SIGKILL)`（向整个进程组发信号清理孙进程树）。Windows 没有 POSIX 进程组概念（完整杀进程树需调用 Job Object API），因此教学 Demo 与精简路径上选择直接依靠 `Process.Kill()` + Go 的 `WaitDelay` 兜底快速退出。

---

## 小结

至此，阶段二（`demo=1`～`demo=5`）最硬核的两条并发主线全部跑通：
- **权限侧**：用锁内 `s.pending[id]` 原子抢占（`takePending` vs `resolve`）+ 缓冲为 1 的 `respCh` + 锁外发通知，搞定了跨协程挂起审批与取消撞车仲裁。
- **取消侧**：用 `turnCtx` 隔离单回合电闸并向下穿透，配合 `InterruptedCalls` 记账，以及 Windows `WaitDelay` / Unix 负 PID 进程组清理，保证了“一键取消，全链路干净收口、绝不卡死”。

接下来将进入**阶段三（Day 6～8）**：深挖 SQLite WAL 持久化与 `InterruptedCalls` 断线修复规则、LSP 诊断回喂，以及上下文自动压缩策略。
