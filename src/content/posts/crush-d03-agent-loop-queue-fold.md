---
title: "d03：Agent 主循环、忙态排队折叠与 6 个核心并发追问"
date: "2026-12-01"
updated: "2026-12-01T20:20:00.000Z"
category: "crush"
categories: ["crush"]
tags: ["Crush", "Go", "Agent Loop", "Context", "并发编程", "乐观锁"]
---

# d03：Agent 主循环、忙态排队折叠与 6 个核心并发追问

> **源项目地址**：[charmbracelet/crush](https://github.com/charmbracelet/crush)（重点对照源码：`internal/agent/agent.go`、`internal/agent/loop_detection.go`、`internal/agent/tools/edit.go` 与 `internal/filetracker/service.go`）

啃完 Pub/Sub 事件解耦后，正式进入**阶段二（Day 3～5）**：拆解 Crush 的 Agent 核心循环、并发排队折叠、上下文级联取消，以及工具层护栏。

为了把抽象代码拆成可单步调试的骨架，我先把整个阶段二浓缩成了一个零外部依赖的 Go 教学 Demo（`demo-agent-loop`），本篇先围绕 **`demo=1`（主循环与排队折叠）** 展开，结合实操时陆续冒出来的 **6 个核心追问** 和 **1 个断点踩坑**，把 Agent Loop 的并发设计彻底讲透。

![Agent 主循环、忙态排队与折叠机制图](/img/crush/d03-agent-loop-queue-fold.svg)

---

## 1. 从 Demo 1 看 Agent 主循环与忙态排队折叠

在 Crush 的 [internal/agent/agent.go](https://github.com/charmbracelet/crush/blob/main/internal/agent/agent.go) 中，`SessionAgent.Run` 面对的最典型并发问题是：**同一个 `sessionID` 正在后台跑工具，用户又发了一条新指令进来怎么办？**

- 如果直接再开一个协程并发跑 `Run`：两个协程会同时改写同一个会话的 `history` 和数据库状态，直接乱套。
- 如果粗暴报错“AI 正忙请稍后再试”：用户在中途想补充条件或纠偏时体验极差。

Crush 给出的解法是 **“占坑排队 + 步间折叠（`enqueueCall` + `drainQueueForStep`）”**。精简后的核心骨架如下：

```go
func (a *SessionAgent) Run(ctx context.Context, sessionID, prompt string) (RunResult, error) {
	res := RunResult{AnsweredCalls: make(map[string]bool)}

	a.mu.Lock()
	// 1. 已经有同会话在跑？直接塞进 queues 排队并秒返 Queued=true
	if _, busy := a.activeCancels[sessionID]; busy {
		a.queues[sessionID] = append(a.queues[sessionID], prompt)
		a.mu.Unlock()
		res.Queued = true
		return res, nil
	}
	// 2. 空闲则新建独立电闸 turnCtx，并顺便用 activeCancels 占坑
	turnCtx, cancel := context.WithCancel(ctx)
	a.activeCancels[sessionID] = cancel
	a.mu.Unlock()

	defer func() {
		cancel()
		a.mu.Lock()
		delete(a.activeCancels, sessionID) // 退出时摘牌恢复空闲
		a.mu.Unlock()
	}()

	history := []Message{{Role: "user", Content: prompt}}
	detector := NewLoopDetector(a.windowSize, a.maxRepeats)

	for step := 1; step <= a.maxSteps; step++ {
		// 3. 从 Step 2 开始，每步推演前抽干排队消息并“折叠”进当前上下文
		if step > 1 {
			if folded := a.drainQueueForStep(sessionID); len(folded) > 0 {
				for _, fp := range folded {
					history = append(history, Message{
						Role:    "user",
						Content: "[并发新指令折叠] " + fp,
					})
					res.FoldedPrompts = append(res.FoldedPrompts, fp)
				}
			}
		}

		out, err := a.llm.StreamStep(turnCtx, step, history)
		if err != nil {
			return res, err
		}
		// ... 追加 assistant 消息；若无 ToolCalls 则直接 return FinalText
		// ... 遍历执行 ToolCalls、记录 AnsweredCalls / InterruptedCalls
		// ... 调用 detector.RecordAndCheck 防死循环熔断
	}
	return res, fmt.Errorf("达到最大步数上限 (%d)", a.maxSteps)
}
```

运行 `go run . -demo=1` 时，协程 1 在 `0ms` 占坑进入 Step 1（模拟请求停顿 `120ms`），主协程在 `40ms` 插嘴投递第二条请求 `"顺便确认下版本号"`，控制台输出非常清晰：

```text
[Agent] Session=sess-1 Step=1 开始推演...
[Queue] 会话 sess-1 正忙，新消息已入队等待折叠: "顺便确认下版本号"
[调用方] 第二条请求返回: Queued=true err=<nil>
  [Stream] 我先调用 view 读取 app.txt。
  [ToolCall] id=call-1 name=view args=map[path:...\app.txt]
  [ToolResult] id=call-1 ok (46 bytes)
[Fold] Step 2 开始前将排队消息折叠进上下文: "顺便确认下版本号"
[Agent] Session=sess-1 Step=2 开始推演...
[结果] 主回合结束: Steps=2 Folded=[顺便确认下版本号] Final="读取完成！是否看到折叠的新指令=true，最终回答：version=1.0.0。" err=<nil>
```

整条排队数据流可以总结为 **“存 → 取并折叠 → 兜底清”** 三步：
1. **存**：副协程发现会话正忙，执行 `a.queues[sessionID] = append(...)` 放进切片并立刻返回。
2. **取并折叠**：主协程在 `step > 1` 间隙调用 `drainQueueForStep`，加锁取出整批消息并 `delete(a.queues, sessionID)` 原子清空篮子，再追加进 `history`。
3. **清**：若用户调用 `Cancel(sessionID)` 强行终止本轮，锁内一并 `delete(a.queues, sessionID)` 作废未消费的排队指令。

---

## 2. 拆解过程中的 6 个核心工程追问

只看代码跑通还不够，在逐行对照源码时我连续挖出了 6 个关键问题，把每个“为什么”理顺后整套设计才算真正落地。

### Q1：后追加的用户消息为什么叫“折叠指令”？到底折叠在哪？

“折叠”直接源于 Crush 源码里的术语 **`fold` / `foldedPrompt`**（见 [agent.go](https://github.com/charmbracelet/crush/blob/main/internal/agent/agent.go) 的 `drainQueueForStep` 与 `midTurnCall`）：**把原本需要另起一轮对话的新消息，并进正在跑的当前回合里一并处理掉，两轮并作一轮。**

它的物理位置非常明确——**紧跟在 `Step 1 工具结果` 的正后面、`Step 2 请求大模型` 的正前面**：

```text
Step 1 发给大模型的 history：
  [0] user      : "帮我看看 app.txt"

Step 1 工具跑完、进入 Step 2 前，history 变成：
  [0] user      : "帮我看看 app.txt"
  [1] assistant : 调用工具 view(app.txt)
  [2] tool      : "version=1.0.0\nstatus=ok"
  [3] user      : "[并发新指令折叠] 顺便确认下版本号"   <--- 就折叠插在这里！
```

> **源码补充细节**：在 Anthropic 等真实协议中，`tool_result` 本身就是装在 `user` 角色消息里的。所以 Crush 在注释里专门解释：“*Folded calls share a user turn with the step's tool results, so each is framed as new input to act on.*”——为了让模型别把用户的新指令当成工具输出扫一眼略过，源码里会在前面自动拼一段 `message.MidTurnUserNote` 提示词框定边界。

---

### Q2：这样做的好处到底在哪？最后不都是调用了 2 次 LLM 吗？

只看 Demo 1 很容易误以为“反正调了两次”，但把账算清楚：**不折叠其实要调 3 次，折叠才只要 2 次**：

- **不折叠（等第 1 轮彻底结束再开第 2 轮）→ 3 次 LLM**：
  1. Step 1 收到“帮我看看 app.txt” → 返回 `view(app.txt)`；
  2. Step 2 拿到文件内容 → 先总结回答完第一件事，Turn 1 结束；
  3. Turn 2 新开一轮，把整段历史 + `"顺便确认下版本号"` 再发给模型，再答一次。
- **折叠（Demo 1）→ 2 次 LLM**：
  1. Step 1 返回 `view(app.txt)`；
  2. Step 2 同时看到文件内容与折叠进来的 `"顺便确认下版本号"`，**一口气把两件事答完直接收工**。

放到真实 Coding Agent 动辄 **10～20 步** 的长任务里差距更大。假设 AI 正在按 10 步计划重构 `auth` 模块，第 2 步刚读完文件，你突然插一句“**别动 JWT 逻辑，只改登录限流**”：
- **不折叠**：AI 压根看不见你的新话，埋头跑完剩下的 Step 3～10 把 JWT 全改坏，等下一轮才看见并再花 6 步改回去；
- **折叠（盘中纠偏 / Steering）**：Step 3 开始前新话就进了 `history`，模型立刻刹车转向，**零返工**。

---

### Q3：是不是 Step 1 不会有追加消息，只有从 Step 2 开始才可能有？

**在正常节奏下是的。** 刚进 `Run()` 到迈入 `step == 1` 之间只有几行内存赋值（耗时微秒级），用户几乎不可能在这几微秒里再发出第二条消息；真正留出插嘴时间窗口的，是 Step 1 漫长的流式生成与工具执行期。因此追加的消息自然落在 `queues` 里，等进 `step >= 2` 时被折叠进来。

**那万一 Step 1 压根没调工具（一步就答完了），但期间用户确实插了一句话怎么办？**
- 极简 Demo 为了突出“步间折叠”主干省略了收尾重跑；
- 生产版 Crush 在 `Run` 彻底收尾退出前，会再检查一次队列里是否还有未消费的残留消息——如果有，就**接力开启新一轮 `Run`** 把它消化掉，保证用户消息绝不会被晾在队列里。

---

### Q4：`turnCtx, cancel := context.WithCancel(ctx)` + `a.activeCancels[sessionID] = cancel` 在干什么？

这两行代码其实一箭三雕，同时承担了 **3 个职责**：

1. **给本轮造一个“独立总电闸”**：向下把 `turnCtx` 透传给 `llm.StreamStep`、`tool.Execute`、`perm.Request` 和 `bash` 子进程，只要拉闸整条链路同时停止；向上又只影响当前回合，不会把外层 `ctx` 或其他并发会话（如 `sess-2`）一并误杀。
2. **把遥控器挂到外面**：`Run()` 运行在后台协程里，外部 UI（例如用户按了 `Esc`）拿不到局部变量 `cancel`，存进 `a.activeCancels[sessionID]` 后，`Cancel(sessionID)` 就能随时查表按下去。
3. **顺便当“房间有人”的占坑牌**：入口处只查 `activeCancels[sessionID]` 在不在就能判断会话是否忙碌；配合 `defer` 在退出前执行 `cancel()` 并 `delete(a.activeCancels, sessionID)`，保证无论正常结束、报错还是被取消，都不会把会话永久锁死在忙态。

---

### Q5：`LoopDetector` 和 `InterruptedCalls` 分别解决什么隐蔽坑？

1. **`LoopDetector`（死循环熔断，对应 [internal/agent/loop_detection.go](https://github.com/charmbracelet/crush/blob/main/internal/agent/loop_detection.go)）**：
   - 在 `Run()` 内部按回合新建局部变量 `detector`，避免上一轮读过的文件影响下一轮，也天然免锁并发安全。
   - 计算滑动窗口内每步交互的 **SHA-256 指纹**：**`工具名 + 排序后的参数 + 工具返回的输出`**（Go 的 map 遍历顺序随机，必须先 `sort.Strings(keys)`）。
   - **关键细节**：一定要把**工具输出**也算进指纹！如果模型连续 4 次跑 `go test`，每次因为改了代码导致报错内容不同，指纹就不同，不会误杀；只有参数和输出一模一样地连续原地打转（比如重复 `view` 同一个未变化文件超过 `maxRepeats` 次），才会立刻熔断返回 `ErrLoopDetected`。
2. **`InterruptedCalls`（未完成工具记账，为阶段三铺路）**：
   ```go
   if err := turnCtx.Err(); err != nil {
       for j := i; j < len(out.ToolCalls); j++ {
           res.InterruptedCalls = append(res.InterruptedCalls, out.ToolCalls[j].ID)
       }
       return res, err
   }
   ```
   当模型一步要求执行多个工具 `[tc0, tc1, tc2]` 时，`assistant` 消息已经提前写入了历史。如果 `tc0` 跑完、跑到 `tc1` 时用户取消了，这层循环会把 **`tc1`（正在跑被打断的）和 `tc2`（还没轮到跑的）** 全部记进 `InterruptedCalls`。否则下次带着历史续聊时，缺少配对 `tool_result` 会直接触发大模型接口的 **`400 Bad Request`**。

---

### Q6：是不是省略了工具鉴权？防外部冲突为什么不加内存锁或 OS 文件锁？

1. **没有省略鉴权，而是故意“下沉”到了工具内部**：
   - 翻开 `tools.go` 会发现：`ViewTool` 只读免审；`EditTool` 在所有防呆检查与内容匹配都通过、**真正 `os.WriteFile` 落盘前最后一刻**才调 `t.perm.Request(ctx, ...)`；`BashTool` 先过 `isSafeReadOnly` 白名单，其余命令才带 `GrantKey` 和 `Danger` 申请审批。
   - 这样既能避免 `old_string` 匹配失败时让用户白点一次“同意”，又让最懂语义的工具自己决定风险粒度，同时因为 `turnCtx` 一路透传进了 `t.perm.Request(ctx, ...)`，挂起审批时依然响应级联取消。
2. **防外部冲突用的是 `ModTime` 乐观锁，而不是内存锁或 OS 文件锁**：
   - **为什么不用内存锁（`sync.Mutex`）？** `sync.Mutex` 只管得住当前 Go 进程内部（`FileTracker` 已用读写锁保护自身 map），根本拦不住完全独立的外部进程（VS Code、GoLand、`git checkout`、`gofmt`）。
   - **为什么不用 OS 文件锁（`flock` / Windows 排他锁）？** 从 `view` 读完到模型思考十几秒后 `edit`，如果期间把文件锁住，Windows 上用户的 IDE 会直接无法保存、编译报错；Linux 下 `flock` 默认又是劝告锁，编辑器照写不误。
   - **乐观锁才是正解**：用 `lastRead` 记录读取版本号，落盘前发现 `info.ModTime().After(lastRead)`，主动报错让步、逼模型重新 `view` 最新文件后再改。
   - **更严谨的进阶优化**：如果审批弹窗晾了 2 分钟用户才点同意，在 **`perm.Request` 返回同意之后、落盘之前再复检一次 `ModTime`**（或比对文件 SHA-256 哈希），再配合写临时文件后原子 `os.Rename`，就能彻底堵死并发窗口。

---

## 3. 真实踩坑复盘：为什么断点单步调试 `demo=1` 时没触发 `if step > 1`？

用命令行直接运行 `go run . -demo=1` 时 `[Fold]` 分支是百分百触发的；但如果用 IDE 打断点单步跟代码，很容易发现 `if step > 1` 里的 `if len(folded) > 0` **压根没进去**！

根因在于 Demo 1 图省事用了 **`time.Sleep` 凑时间差**（协程 1 睡 `120ms`，主协程睡 `40ms`）：
1. **如果在主协程第 125 行停超过 `120ms`**：后台协程 1 早就跑完 Step 1 + Step 2 并把 `activeCancels["sess-1"]` 删掉了，主协程醒来时会话已经空闲，第二条消息直接新开了一轮（`Queued=false`），自然没有折叠；
2. **如果在协程 1 占坑之前停超过 `40ms`**：主协程反而抢先占坑跑完了，一样触发不了排队。

**确定性解法**：像单元测试 `demo-agent-loop/main_test.go`（`TestAgentQueueFoldAndLoopDetection`）那样，把 `time.Sleep` 换成**双 Channel 同步信号**（`step1Started` 通知“已占坑进入 Step 1” → 主协程入队 → `allowStep1Finish` 放行 Step 1），这样无论你在哪一行断点停十分钟，都能 100% 稳定走入折叠分支。

---

## 小结

跑通并拆透 `demo=1` 后，Agent 主循环的核心骨架已经非常清晰了：**用 `activeCancels` 兼职并发占坑与总电闸、用 `queues` + `drainQueueForStep` 实现步间折叠纠偏、用 `LoopDetector` 防止烧 Token、用乐观锁和下沉鉴权守住工具边界**。

接下来继续推进 `demo=2`～`demo=5`，重点拆解 `edit` 的三级容错空白对齐、Windows 下 `WaitDelay` 防孙进程卡死管道，以及 `PermissionService` 的 Channel 竞态仲裁。
