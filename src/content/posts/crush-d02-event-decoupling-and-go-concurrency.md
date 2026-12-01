---
title: "d02：Event 事件解耦实战 — 从 Crush Pub/Sub 到手写 Go 并发 Demo"
date: "2026-12-01"
updated: "2026-12-01T16:55:00.000Z"
category: "crush"
categories: ["crush"]
tags: ["Crush", "Go", "Pub/Sub", "Channel", "Context", "并发编程"]
---

# d02：Event 事件解耦实战 — 从 Crush Pub/Sub 到手写 Go 并发 Demo

> **源项目地址**：[charmbracelet/crush](https://github.com/charmbracelet/crush)（重点对照源码：`internal/pubsub/broker.go` 与 `internal/app/app.go`）

在上一篇追踪 `crush` 全局骨架时，一个最核心的架构问题浮出了水面：为什么 `Agent`、`Permission`、`Session` 这些底层包一行界面代码都不写，却能同时无缝驱动 **TUI 终端、一次性 `run` 命令行和 HTTP/SSE Server** 三种形态？

答案就是 **Event 事件解耦（Pub/Sub Broker）**。这篇笔记结合 Crush 的真实设计、我从零手搓的 130 行 Go 并发 Demo，以及写代码过程中亲手踩出的死锁与读写锁深坑，彻底把这套模式吃透。

![Event 解耦与 Broker 并发机制图](/img/crush/d02-event-broker.svg)

---

## 1. Crush 是怎么做 Event 解耦的？

打开 Crush 的 [internal/pubsub/broker.go](https://github.com/charmbracelet/crush/blob/main/internal/pubsub/broker.go) 和 [internal/app/app.go](https://github.com/charmbracelet/crush/blob/main/internal/app/app.go)（`setupEvents` 函数），可以看到一套非常克制且工业级的两级分发设计：

- **各自广播、大管家扇入（Fan-in）**：`Sessions`、`Messages`、`Permissions`、`LSP`、`MCP` 各自只管向自己的通道发事件；`App` 在启动时通过 `app.setupEvents()` 把它们全部汇入统一的 `app.events` 广播站，统一转成前端消费的事件流。
- **区分“允许丢弃”与“绝不能丢”**：
  1. **`Publish`（高频中间流，允许丢失）**：用于 `messages`、`tool-progress` 等每秒刷几十上百次的流式 delta。队列满就直接丢弃并记数，绝不让慢前端拖垮模型推理；Crush 还叠加了 `NewCoalescingBroker`，同 `key` 的新事件会原地覆盖尚未消费的旧事件。
  2. **`PublishMustDeliver`（关键终态事件，有界阻塞保送）**：用于 `permissions`、`run-completions`、`pinentry` 等决定流程生死的信号。队列满时先退化为带 **50ms 硬超时** 的阻塞等待，尽量保送到位，同时又绝不永久死锁。

---

## 2. 脱稿手写：130 行零依赖 Go Event 解耦 Demo

为了真正把概念变成肌肉记忆，我用纯 Go 标准库重写了一个最小可运行版：包含消息定义 `Event`、广播站 `Broker`、**零 UI 代码的 `Agent`**，以及两个互不相干的订阅者（**CLI 打字机** + **统计审计模块**）。

```go
package main

import (
	"context"
	"fmt"
	"sync"
	"time"
)

type EventType string

type Event struct {
	Type EventType
	Text string
}

const (
	ToolEvent  EventType = "tool"  // 工具调用
	DoneEvent  EventType = "done"  // 完成（终态事件）
	DeltaEvent EventType = "delta" // 流式文字片段
)

type Broker struct {
	mu   sync.RWMutex
	subs map[chan Event]struct{}
}

func NewBroker() *Broker {
	return &Broker{subs: make(map[chan Event]struct{})}
}

// Subscribe 订阅广播：给每个订阅者发一根带缓冲的专属通道，ctx 取消时自动释放
func (b *Broker) Subscribe(ctx context.Context, bufSize int) <-chan Event {
	ch := make(chan Event, bufSize)

	b.mu.Lock()
	b.subs[ch] = struct{}{}
	b.mu.Unlock()

	go func() {
		<-ctx.Done()
		b.mu.Lock() // 注意：修改 map 与关闭通道必须用写锁！
		if _, ok := b.subs[ch]; ok {
			delete(b.subs, ch)
			close(ch)
		}
		b.mu.Unlock()
	}()

	return ch
}

// Publish 非阻塞广播：慢订阅者队列满时直接跳过，绝不拖垮 Agent
func (b *Broker) Publish(ev Event) {
	b.mu.RLock()
	defer b.mu.RUnlock()
	for ch := range b.subs {
		select {
		case ch <- ev:
		default:
		}
	}
}

// PublishMustDeliver 有界阻塞广播：终态事件最多等 50ms，取消时立即脱身
func (b *Broker) PublishMustDeliver(ctx context.Context, ev Event) {
	b.mu.RLock()
	defer b.mu.RUnlock()
	for ch := range b.subs {
		select {
		case ch <- ev:
		default:
			timer := time.NewTimer(50 * time.Millisecond)
			select {
			case ch <- ev:
			case <-timer.C:
				fmt.Println("timed out")
			case <-ctx.Done():
				timer.Stop()
				return
			}
			timer.Stop()
		}
	}
}

type Agent struct {
	broker *Broker // Agent 完全不知道 CLI 或统计模块的存在
}

func (a *Agent) Run(ctx context.Context, prompt string) {
	tokens := []string{"你好！", "我先", "读一下", "目录。", "\n"}
	for _, tok := range tokens {
		if ctx.Err() != nil {
			return
		}
		time.Sleep(120 * time.Millisecond)
		a.broker.Publish(Event{Type: DeltaEvent, Text: tok})
	}

	time.Sleep(150 * time.Millisecond)
	a.broker.Publish(Event{Type: ToolEvent, Text: "read(main.go)"})

	for _, tok := range []string{"已经", "看过了", " EZ!"} {
		if ctx.Err() != nil {
			return
		}
		time.Sleep(120 * time.Millisecond)
		a.broker.Publish(Event{Type: DeltaEvent, Text: tok})
	}

	// 终态事件必须走保送通道，防止被丢弃导致前台死等
	a.broker.PublishMustDeliver(ctx, Event{Type: DoneEvent, Text: "over!"})
}

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	broker := NewBroker()
	agent := &Agent{broker: broker}

	// 先订阅再启动 Agent，防止开头几个字丢失
	cliCh := broker.Subscribe(ctx, 16)
	statsCh := broker.Subscribe(ctx, 16)

	var wg sync.WaitGroup

	// 订阅者 1：命令行输出
	wg.Add(1)
	go func() {
		defer wg.Done()
		fmt.Print("AI 回复：")
		for ev := range cliCh {
			switch ev.Type {
			case ToolEvent:
				fmt.Printf("[工具调用] %s\nAI 回复：", ev.Text)
			case DeltaEvent:
				fmt.Print(ev.Text)
			case DoneEvent:
				fmt.Printf("\n[结束] %s\n", ev.Text)
				return
			}
		}
	}()

	// 订阅者 2：独立统计模块（新增它时，Agent 一行代码不用改）
	wg.Add(1)
	go func() {
		defer wg.Done()
		start := time.Now()
		deltaCount, toolCount := 0, 0
		for ev := range statsCh {
			switch ev.Type {
			case ToolEvent:
				toolCount++
			case DeltaEvent:
				deltaCount++
			case DoneEvent:
				fmt.Printf("[统计模块] 收到文字片段 %d 次，工具调用 %d 次，总耗时 %v\n",
					deltaCount, toolCount, time.Since(start).Round(time.Millisecond))
				return
			}
		}
	}()

	go agent.Run(ctx, "帮我看看 main.go")
	wg.Wait()
}
```

本地 `go run main.go` 输出：

```text
AI 回复：你好！我先读一下目录。
[工具调用] read(main.go)
AI 回复：已经看过了 EZ!
[结束] over!
[统计模块] 收到文字片段 8 次，工具调用 1 次，总耗时 1.114s
```

---

## 3. 手写过程中打通的 6 个 Go 并发核心问题

带着 Java 并发思维来写这段 Go 代码，很容易在下面 6 个地方产生疑问，逐一厘清后对 Go 并发模型会通透很多：

1. **同一根 `chan` 的数据，多个接收方都能拿到吗？**
   - **不能！** 多协程读同一根 `chan` 是**竞争消费**（等价 Java 多线程调同一个 `BlockingQueue.take()`），1 条消息只会被 1 个接收方抢走。
   - **能群发是因为 `Broker` 给每个订阅者建了一根专属 `chan`**，`Publish` 时 `for ch := range b.subs` 挨个拷贝塞入。
   - **唯一例外是 `close(ch)`**：关闭瞬间所有阻塞在 `<-ch` 的协程会**同时**收到零值唤醒——`<-ctx.Done()` 正是靠这个原理实现一键群发停工信号。
2. **为什么 `Subscribe` 返回 `<-chan Event` 而不是 `chan Event`？**
   - `<-chan Event` 是编译器级别的**只读通道**（箭头从 `chan` 出来代表只能读）。外部如果手滑对只读通道调用 `close(ch)` 会直接编译报错，防止破坏所有权边界、导致 `Broker` 触发 `panic: send on closed channel`。
3. **后台协程调用 `close(ch)` 时，为什么不会和 `Publish` 撞车崩溃？**
   - `Subscribe` 内部创建的是双向 `ch`，有权限关闭；更重要的是清理协程和发送方共用同一把 **`sync.RWMutex`**：清理协程必须先拿到写锁 `b.mu.Lock()`，把 `ch` 从 `b.subs` 删除后再 `close(ch)`。下一次 `Publish` 拿读锁遍历 `b.subs` 时，已经找不到这根已关闭的通道了。
4. **为什么广播不能简单写 `b.mu.Lock()` + 裸写 `ch <- ev`？**
   - 一旦某 1 个订阅者卡顿或提前退出导致队列满，裸写 `ch <- ev` 会无限阻塞：不仅排在后面的订阅者全被堵死，更致命的是**手里攥着锁去阻塞写 channel** 会把清理协程的 `Lock()` 挡在门外，演变成经典永久死锁。Go 实战铁律：**持锁期间绝不做没有 `default` / 超时 / `ctx.Done()` 兜底的阻塞发送**。
5. **`context.WithCancel`、`<-ctx.Done()` 与 `ctx.Err()` 怎么选？**
   - `ctx, cancel := context.WithCancel(context.Background())` 相当于“一键拉闸的总开关”，且必须紧跟 `defer cancel()` 防内存泄漏。
   - 在循环里“顺手看一眼取消没”（不阻塞）用 `if ctx.Err() != nil` 最简洁；但在 `PublishMustDeliver` 等**阻塞等待分支**里必须放 `case <-ctx.Done():`，否则遇到 20 个卡死订阅者会白等 `20 × 50ms`，还占用读锁拖慢清理协程退场。
6. **`sync.WaitGroup`、强类型枚举与语法糖**
   - `sync.WaitGroup` 基本等价于 Java 的 `CountDownLatch`（`Add` / `Done` / `Wait`），区别在于它可以零值复用、传参必须传指针 `*sync.WaitGroup`；另外 Go 新版（Crush 源码中常见）提供了 `wg.Go(func() { ... })` 语法糖自动托管 `Add(1)` 与 `defer Done()`。
   - `type EventType string` 在 Go 里不是起外号，而是创建了**全新的强类型**，结构体字段必须声明为 `EventType` 而非 `string`，才能享受到编译器防呆检查。

---

## 4. 真实踩坑复盘：亲手复现 Crush 的设计动机

自己在终端手敲完运行第一遍时，居然当场撞上了两个极其有价值的报错，反而比一帆风顺学得更深：

### 坑 1：亲手触发 `fatal error: all goroutines are asleep - deadlock!`

当时我粗心写错了两处：一是 `ch := make(chan Event)` 忘了传 `bufSize`（变成了容量为 0 的无缓冲通道），二是把结尾的 `DoneEvent` 也调了会丢包的 `Publish`：

```text
AI 回复你好！我先读一下目录。
read(main.go)已经看过了 EZ!fatal error: all goroutines are asleep - deadlock!
```

**发生了什么？** 发完 `" EZ!"` 后紧接着零间隔发 `DoneEvent`，此时两个订阅者还在执行 `fmt.Print`，容量为 0 的无缓冲通道瞬间被判满，`Publish` 的 `default` 分支直接把 `DoneEvent` 丢掉了。`Agent` 退出后，两个订阅者永远等不到结束信号，`main` 协程死等在 `wg.Wait()`。**这一把直接让我用 10 秒钟彻底理解了 Crush 为什么必须拆出 `PublishMustDeliver`！**

### 坑 2：读写锁配对错误 & 改 map 误用读锁

改用 `PublishMustDeliver` 后，退出瞬间又撞了一次 panic——因为加锁用了 `b.mu.RLock()`，下面却顺手写成了 `defer b.mu.Unlock()`（读锁不能解写锁）。此外在 `Subscribe` 的后台清理协程里，修改 `b.subs`（`delete` + `close`）也必须用独占写锁 `b.mu.Lock()`，否则两个订阅者共用同一个 `ctx` 在 `defer cancel()` 同时唤醒时会引发并发读写 map 竞态。

把这几处收口修干净后，`go vet` 与实际运行全部一次性丝滑通过——接下来就可以带着这套并发手感，放心迈入 **Day 3（拆解 Crush 的 Agent 主循环与级联取消）** 了。
