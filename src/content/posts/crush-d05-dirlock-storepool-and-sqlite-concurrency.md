---
title: "d05：目录门牌锁、连接复用池与 SQLite 并发写盘深挖"
date: "2026-12-02"
updated: "2026-12-02T19:05:00.000Z"
category: "crush"
categories: ["crush"]
tags: ["Crush", "Go", "SQLite", "并发编程", "文件锁", "持久化"]
---

# d05：目录门牌锁、连接复用池与 SQLite 并发写盘深挖

> **源项目地址**：[charmbracelet/crush](https://github.com/charmbracelet/crush)（重点对照源码：`internal/db/connect.go`、`internal/db/datadirlock.go`、`internal/lock/lock_unix.go` 与 `internal/lock/lock_windows.go`）

告别阶段二后，正式进入**阶段三（Day 6～8）：持久化、LSP 诊断回喂与上下文工程**。为了把这几块偏底层的工程机制跑成可交互验证的代码，我做了一套零外部依赖的纯标准库教学 Demo（`demo-persist-lsp`）。

今天先跑完了 **场景 1（`runDemo1StoreAndLock` 第 1～5 步：记账本门牌锁、同进程共享窗口与多协程排队写盘）**。别看代码不长，逐行抠下来连续挖出了 **6 个非常扎实的底层追问**——从“内存 `map` 和硬盘文件到底有没有存两份”，一路追到“操作系统文件锁原子性、多 Agent 防改花代码，以及 SQLite 到底有没有线程池”。下面用大白话完整整理成笔记。

![目录门牌锁、连接复用池与 SQLite 并发写盘全景图](/img/crush/d05-dirlock-storepool-sqlite.svg)

---

## 1. 从场景 1（第 1～5 步）看 `OpenStore` 的三层防撞车骨架

在 Crush 的 [internal/db/connect.go](https://github.com/charmbracelet/crush/blob/main/internal/db/connect.go) 与 [internal/db/datadirlock.go](https://github.com/charmbracelet/crush/blob/main/internal/db/datadirlock.go) 中，打开本地数据目录时要同时防住两类撞车：
- **屋外面**：两个终端窗口同时启动 `crush`，争抢同一个本地数据库目录；
- **屋里面**：同一个程序里主 Agent 和多个子 Agent 同时往数据库记账。

Demo `demo-persist-lsp/storage.go` 用纯标准库还原了这套“门牌锁 + 同进程连接复用池 + 单窗口排队写盘”骨架：

```go
func OpenStore(dataDir string) (*SessionStore, error) {
	absDir, err := filepath.Abs(dataDir)
	if err != nil {
		absDir = dataDir
	}

	storePoolMu.Lock()
	defer storePoolMu.Unlock()

	// 1. 同进程内复用：已经在池子里，直接计数 +1 返回同一份账本指针
	if entry, ok := storePool[absDir]; ok {
		entry.refCount++
		return entry.store, nil
	}

	// 2. 跨进程抢门牌：用操作系统原子参数 O_CREATE|O_EXCL 建锁文件
	lock, err := TryAcquireDirLock(absDir)
	if err != nil {
		return nil, err
	}

	// 3. 读账本文件，若失败立刻摘锁回滚
	dbPath := filepath.Join(absDir, "ledger.json")
	data, err := loadLedgerFile(dbPath)
	if err != nil {
		_ = lock.Release()
		return nil, err
	}

	// 4. 全部成功后再入池登记 refCount = 1
	s := &SessionStore{absDir: absDir, dbPath: dbPath, lock: lock, data: data}
	storePool[absDir] = &storePoolEntry{store: s, refCount: 1}
	return s, nil
}
```

运行 `go run . -demo=1`（对应第 1～5 步核心输出）：

```text
[1. 主程序打开账本] 成功！当前进程内引用计数 = 1
[2. 子代理复用账本] 同一个实例？true，当前引用计数 = 2
[3. 第二个程序抢目录] 被拦截？true -> 数据目录已被另一个程序占用: ... (当前占坑者 pid=6900)
[4. 8个协程并发写盘] 最终账本共完整存下 8 条记录（预期 8 条）
[5. 子代理归还连接] 剩余引用计数 = 1（锁还在门上）
```

把硬盘和内存里的东西摆在一张表里，分工一目了然：

| 存放位置 | 名字 | 在管什么事 |
| :--- | :--- | :--- |
| **硬盘上** | `ledger.json`（对应 `crush.db`） | **真账本**：持久化存储所有会话和聊天流水，关机重启都在 |
| **硬盘上** | `agent.lock`（对应 `crush.lock`） | **大门门牌**：专门拦住**另一个独立程序**闯进来抢同一本账 |
| **内存里** | `storePool`（`store` + `refCount`） | **在岗人数牌**：只服务**当前这一个进程内部**，数清几个协程在共用这本账 |

---

## 2. 场景 1 挖出的 6 个核心追问

### Q1：`TryAcquireDirLock` 建了几个文件夹？`storePool` 为什么不放进账本里，是不是存了两份？

先看目录结构——`TryAcquireDirLock` **并没有建两个文件夹**，它只是用 `os.MkdirAll` 确保有 **1 个数据文件夹**，然后在里面平级放了 **2 个普通文件**：

```text
tmpDir/
├── agent.lock    <-- 门口“有人占用”门牌（记录占坑者 PID 和启动时间）
└── ledger.json   <-- 屋里的真账本（存会话与消息记录）
```

至于内存里的 `storePool[absDir] = &storePoolEntry{store: s, refCount: 1}`，**既不是存了两份，也绝对不能写进 `ledger.json`**：
1. **里面装的是活对象，序列化不了**：`store: s` 是内存指针，指向的 `SessionStore` 里装着正在运转的互斥锁 `mu sync.Mutex` 和门牌锁句柄 `lock *DirLock`，没法存成 JSON。
2. **计数一旦落盘，崩掉就成“死账”**：`refCount` 只用来数“当前这个进程里有几个模块在共用这本账”。要是写进硬盘，万一 `refCount = 2` 时断电，下次重启程序读出个 `2`，其实屋里一个人都没有，门锁就再也摘不掉了。放在内存里，进程退出自然归零。
3. **并没有多存一份数据**：`store1` 和 `store2` 拿到的是同一个内存指针（`store1 == store2` 为 `true`），共同读写同一份 `s.data`，再统一刷回唯一的 `ledger.json`。

---

### Q2：抢锁失败时 `refCount` 要不要扣回？既然已经被占用了，为什么还要给计数加 1？

这里最容易把两条完全不相干的路径看串成一条，把“屋里自己人”和“屋外陌生进程”拆开就瞬间通了：

| 谁来打开路径 | 内存里的 `storePool` | 走哪条分支 | 干不干活？`refCount` 变不变？ |
| :--- | :--- | :--- | :--- |
| **同程序里的子代理**（第 2 步 `store2`） | 与主程序**共享同一份内存** | 命中 `storePool[absDir]` → `refCount++` → **直接 `return`**（根本不会走到 `TryAcquireDirLock`） | **要一起干活！** 第 4 步就是拿 `store2` 并发写盘，所以必须 `+1` |
| **外面新开的第二个程序**（第 3 步） | 操作系统隔离进程内存，它的 `storePool` **是一张白纸（空的）** | 查不到池子 → 走 `TryAcquireDirLock` → 撞见 `agent.lock` → **直接报错 `return nil, err`** | **不干活！** 从头到尾压根没加过 `1`，自然也不需要扣回 |

**那为什么同进程子代理命中池子后，一定要把 `refCount` 从 `1` 加到 `2`？**  
为了一个最朴素的规矩：**谁最后走，谁才关灯锁门。**

看 `demo-persist-lsp/storage.go` 里 `CloseStore` 的判断：

```go
entry.refCount--
if entry.refCount > 0 {
	return nil // 屋里还有人干活，绝不能关门！
}
delete(storePool, s.absDir)
s.closed = true
return s.lock.Release()
```

如果子代理进来不 `+1`（一直停在 `1`），它查完数据 3 秒钟下班调 `CloseStore(store2)` 时，`1` 减完直接变 `0`——它会顺手把 `s.closed` 置为 `true` 并把 `agent.lock` 摘掉，结果还在屋里干活的主程序下一秒写账直接报错！加上 `+1` 后，子代理走时 `2 -> 1`（留着门继续亮灯），等主程序最后走 `1 -> 0` 才关账本摘锁。

*(顺带一提：真正的失败回滚逻辑写在 `TryAcquireDirLock` 之后——如果挂锁成功了但 `loadLedgerFile` 读账本失败，代码会立刻调 `lock.Release()` 摘掉刚挂的门牌，并且把 `storePool[absDir] = ...` 放在全函数最后一行，确保中间任何一步报错都不会留下脏计数。)*

---

### Q3：不同进程是怎么通过 `s.mu` 或 SQLite 来共享锁的？有操作系统保证吗？是原子操作吗？

先给一句硬结论：**`s.mu`（`sync.Mutex`）根本不能跨进程共享！** 它只是 Go 放在当前进程自己内存里的锁，进程 A 和进程 B 内存互相隔离谁也看不见谁；所以 `s.mu` 只管**同一个进程内的多个协程排队**。

**不同进程之间抢锁，全靠操作系统内核当裁判，而且由内核保证原子性：**

1. **教学 Demo 里的门牌锁（`O_CREATE | O_EXCL`）**：  
   就算两个进程同一纳秒同时喊系统建 `agent.lock`，文件系统层做原子裁决：只放行第一个，第二个直接收到 `ErrExist`。缺点是进程被强杀后文件还在硬盘上。
2. **Crush 生产版 `crush.lock`（内核级文件锁）**：  
   Crush 直接让内核在句柄表上登记独占锁：
   - **Unix / macOS**（[lock_unix.go](https://github.com/charmbracelet/crush/blob/main/internal/lock/lock_unix.go)）：调用 `unix.Flock(fd, unix.LOCK_EX|unix.LOCK_NB)`；
   - **Windows**（[lock_windows.go](https://github.com/charmbracelet/crush/blob/main/internal/lock/lock_windows.go)）：调用 `windows.LockFileEx(...)`，并且非常有巧思地只锁文件末尾极远的 `math.MaxInt64 - 1` 那 1 个字节——因为在 Windows 下字节范围锁是强制性的，这样既拦住了第二个进程，又不耽误对方去读文件开头记录占坑者的 `PID` JSON！  
   **两个杀手级优点**：内核保证同一瞬间只有一个进程抢赢（绝对原子），而且哪怕持锁进程被 `kill -9` 或崩溃，操作系统回收文件句柄时**自动解锁**，绝不会留下死门牌。
3. **SQLite 自己的跨进程锁**：  
   SQLite 底层同样不靠 `s.mu`，而是直接调用操作系统的文件字节区间锁（Linux/macOS 用 `fcntl`，Windows 用 `LockFileEx`）锁住 `.db` / `-shm` 文件的约定偏移字节；另一个进程撞锁拿到 `SQLITE_BUSY` 后，配合 `busy_timeout = 30000` 轮询等待最多 30 秒。

| 锁的名字 | 谁做裁判 | 管谁和谁不打架 | 原子性来源 |
| :--- | :--- | :--- | :--- |
| **`s.mu` / `SetMaxOpenConns(1)`** | Go 运行时（进程内内存） | **同一进程内**的多个协程 | CPU 原子指令 |
| **`agent.lock` / `crush.lock`** | **操作系统内核**（`O_EXCL` / `flock` / `LockFileEx`） | **不同进程**一进门先拦住（防双开） | **操作系统内核保证** |
| **SQLite 文件区间锁** | **操作系统内核**（`fcntl` / `LockFileEx`） | **不同进程**读写同一 `.db` 文件时排单队 | **操作系统内核保证** |

---

### Q4：如果其他程序不认这把约定锁，是不是就失效了？多 Agent 协作怎么保证不改花同一份文件？

**完全正确！文件锁本质上是“防君子，不防小人”的劝告锁（Advisory Lock）**（Windows 强锁也只锁得了约定范围或特定文件）。如果另一个脚本或你在 VS Code 里压根不看 `agent.lock`，它一样能直接改写文件。

因此当一个主 Agent 调度多个 Agent 协作写代码时，工业级 Coding Agent 靠的是下面 **4 招组合拳**：

1. **各发一间独立办公室（`git worktree` 工作区隔离）——最主流**：  
   不要让多个写手挤在同一份目录里，而是给 Agent A、Agent B 各自用 `git worktree` 切出独立的本地工作目录副本，改完跑通测试再统一 `git merge` 合并。
2. **工头提前划地盘 / 权限降级**：  
   主 Agent 派活前划清修改边界（A 只改 `auth/`、B 只改 `ui/`），其余排查型子 Agent 直接砍掉写工具，只给只读权限。
3. **落笔前做乐观冲突检查（阶段二的 `FileTracker`）**：  
   就算两个完全互不认识的程序（比如**你在编辑器手动改** + **AI 也在改**）挤在同一份目录里，AI 写文件前会核对两件事：**文件的 `ModTime` 是否等于上次读取时刻**，以及 **`old_string` 能否精确匹配原文**——只要期间被人动过立刻刹车报错，完全不需要外部程序配合任何锁。
4. **共享状态账本收口给唯一管家**：  
   如果多个独立进程必须写同一份状态数据库，不让它们各自摸磁盘，而是由唯一的管家服务（Server）独占打开数据库，其余 Agent 通过接口发消息让管家统一排单队写入。

---

### Q5：第 4 步 8 个协程并发写盘，`AppendMessage` 里不就是调了个 `s.mu.Lock()`，有什么玄妙的？

**表面上看确实没有玄妙，就是一把朴实无华的 `s.mu.Lock()`。**

真正值钱的工程经验不在“锁写法多花哨”，而在于以下两件很容易在生产环境踩爆的事：

1. **为什么换上 SQLite 反而容易翻车（Crush 的 `SetMaxOpenConns(1)` 血坑）**：  
   写纯内存结构体时，人人都知道加把 `sync.Mutex`；但一换上 Go 的 `database/sql` + SQLite，很多人会误以为“数据库连接池开大点并发写更快”。  
   结果在 Crush 真实场景（主代理 + 多个子代理同时狂写消息与文件历史）下，**多个连接同时交错写入与触发 WAL 合并（checkpoint）直接导致 WAL 账本头损坏**，下次启动报 `SQLITE_NOTADB (26)`！所以 Crush 在 [connect.go](https://github.com/charmbracelet/crush/blob/main/internal/db/connect.go#L145-L150) 显式写死 `conn.SetMaxOpenConns(1)`——本质就是把连接池强行降级成和你看到的 `s.mu.Lock()` 一样的**单窗口排队写**。
2. **锁里面还藏着一层“原子换文件”防半截坏账**：  
   看 Demo 里锁内的 `flushLocked`（`demo-persist-lsp/storage.go`），它故意不直接 `os.WriteFile(dbPath, ...)`（因为直接覆写会先截断原文件，写一半断电就直接变成半截破 JSON），而是走三步：**`os.CreateTemp` 写临时文件 → `tmpFile.Close()`（Windows 下不先关句柄不让 Rename）→ `os.Rename` 整本瞬时替换**。

---

### Q6：SQLite 没有自带线程池吗？它到底能不能多线程（多协程）用？

把概念拆开就很清楚：

1. **SQLite 不是独立数据库服务，也没有自带线程池**：  
   MySQL / PostgreSQL 是独立后台服务，自己养着线程池等连接；而 SQLite 只是**嵌在你程序进程里的本地库**（像读写本地文件的工具包），谁调它就借用谁的线程/协程执行，自己不养线程。
2. **SQLite 支持多线程并发调用，但铁律是“多读并发、写永远单排”**：  
   开启 `journal_mode = WAL` 后，10 个协程同时读完全不打架，甚至边写边读也不卡；但**同一瞬间全宇宙只允许 1 个写事务落盘**。
3. **连接池是 Go 标准库 `database/sql` 管的**：  
   设 `SetMaxOpenConns(1)` **并不是禁用 Go 多协程**！外面的 8 个协程依然可以并发调数据库，只是 Go 在内存里让它们排好队轮流走这 1 条连接，从而彻底消灭多个 SQLite 连接在文件锁上打架报 `SQLITE_BUSY` 或搞坏 WAL 头的隐患。  
   *(小补充：如果是读特别重的高并发后端，常会拆成读池开多连接 + 写池设 `1`；像 Coding Agent 这类本地单机工具，统一 1 条连接最稳妥省心。)*

---

## 小结

走完场景 1 的第 1～5 步，Day 6 持久化防撞车的三道防线已经全部立住了：
- **防跨进程双开**：靠操作系统内核原子保证的门牌锁（`O_EXCL` / `flock` / `LockFileEx`）；
- **管同进程共用**：靠内存连接池 `storePool` + 引用计数 `refCount`（最后退出的才关门摘锁）；
- **保写盘不花不坏**：靠 `s.mu` / `SetMaxOpenConns(1)` 单窗口排队 + 原子替盘（或 SQLite WAL）。

接下来会继续运行并拆解阶段三剩下的两个硬骨头：**场景 2（崩溃断电后的“问答配对体检”防 400）** 与 **场景 3（长寿命后台 LSP 质检员与报错自救闭环）**。
