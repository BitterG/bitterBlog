---
title: "d01：Crush 选型避坑、启动链路与全局分层架构"
date: "2026-12-01"
updated: "2026-12-01T16:50:00.000Z"
category: "crush"
categories: ["crush"]
tags: ["Crush", "Go", "Coding Agent", "Cobra", "架构分层"]
---

# d01：Crush 选型避坑、启动链路与全局分层架构

> **源项目地址**：[charmbracelet/crush](https://github.com/charmbracelet/crush)（原 Go 语言实现的 OpenCode 归档后，由 Charmbracelet 团队接手演进的现行主仓库）

在学过 `claude-code-learn` 并了解 `pi` / `OpenCode` 的基本原理后，我决定找一个工程化程度高、单二进制的 Go 语言 Coding Agent 项目，花 14 天做一次系统性的源码拆解与脱稿复刻。

第一篇记录阶段一（Day 1～2）的完整推进：**怎么避开空壳玩具项目、怎么在 Windows 上配置跑通 Crush，以及如何跳过庞杂的 UI，只用一条 `run` 命令摸清整套全局分层骨架。**

![Crush 核心架构白话图](/img/crush/d01-arch-overview.svg)

---

## 1. 选型踩坑与技术栈盘点

最开始我找过一个名为 `gocode` 的 Go 仓库，文档写得天花乱坠，但实际去读源码和 `go build ./...` 才发现它是一个严重烂尾的空壳：没有 `cmd/` 入口、Tool 接口签名不统一直接编译报错、没有真正的 Agent Loop 和 Tool Calling 闭环，甚至连 SQLite 和 LSP 都是空白。

果断切换为 **[charmbracelet/crush](https://github.com/charmbracelet/crush)** 后，它的 `go.mod` 瞬间能看出“生产级 Coding Agent”的技术选型：

- **LLM 抽象与模型目录**：`charm.land/fantasy` + `charm.land/catwalk/v3`
- **SQLite 持久化生态**：`modernc.org/sqlite` / `github.com/ncruces/go-sqlite3` + `pressly/goose/v3`（迁移）+ `sqlc` 生成层
- **Shell 解析与跨平台隔离**：`mvdan.cc/sh/v3`
- **LSP 与 MCP 协议栈**：`charmbracelet/x/powernap`、`sourcegraph/jsonrpc2`、`modelcontextprotocol/go-sdk`
- **CLI 与终端渲染**：`spf13/cobra` + `charm.land/fang/v2` + `bubbletea/v2`

### 本地编译与 Provider 配置（Windows 避坑）

在 `crush/` 根目录直接构建单二进制：

```powershell
cd crush
go build -o crush.exe .
./crush.exe run "检查当前目录结构并说明 main.go 的作用"
```

如果直接报 `No providers configured - please run 'crush' to set up a provider interactively`，可以通过以下 **3 种方式**之一配置模型：

1. **环境变量（最快）**：在 PowerShell 中设置 `$env:OPENAI_API_KEY`、`$env:ANTHROPIC_API_KEY`、`$env:GEMINI_API_KEY` 或 `$env:OPENROUTER_API_KEY` 后直接运行。
2. **交互式初始化**：直接执行 `./crush.exe` 进入 TUI 按引导选模型并粘贴 Key（状态保存在 `%LOCALAPPDATA%\crush\crush.json`）。
3. **手写 `crushrc`（适合自定义中转站 / DeepSeek / Ollama）**：在 `.\.crushrc` 或 `%USERPROFILE%\.config\crush\crushrc` 使用类 Bash 语法声明：

```bash
provider add deepseek \
  --type completions \
  --base-url "https://api.deepseek.com/v1" \
  --api-key "$DEEPSEEK_API_KEY"

model add deepseek/deepseek-chat --name "DeepSeek Chat" --context-window 64000
model large deepseek/deepseek-chat
model small deepseek/deepseek-chat
```

---

## 2. 入口层拆解：`main.go` 是如何启动 `internal/` 的？

`crush/internal/` 下有 50 多个子包，如果按字母顺序读立刻会迷失。首先必须搞清楚 Go 的两个基础启动机制：**`internal/` 目录权限规则** 和 **包级 `init()` 初始化机制**。

### 为什么 `main.go` 只有 26 行，却能拉起整个 `internal/cmd/run.go`？

`internal/` 并不是什么特殊框架，而是 Go 编译器的**包可见性硬规则**——只有同一个 module 内部的代码才能 `import` 它。程序真正的启动链路如下：

1. **`main.go` 显式导入入口**：根目录 `main.go` 通过 `import "github.com/charmbracelet/crush/internal/cmd"` 触发 `cmd` 包加载，并调用 `cmd.Execute()`。
2. **`root.go` 与 `run.go` 同属 `package cmd`**：在 Go 里，同一个目录下的所有 `.go` 文件编译时会合并成同一个命名空间，因此它们可以直接互相引用包级变量 `rootCmd` 与 `runCmd`。
3. **`init()` 自动拼装子命令树**：在 `main()` 执行之前，Go 会先跑完 `package cmd` 里的所有 `init()`：
   - `internal/cmd/root.go` 的 `init()` 调用 `rootCmd.AddCommand(runCmd, ...)`，把 `runCmd` 挂到根命令上；
   - `internal/cmd/run.go` 的 `init()` 给 `runCmd` 绑定 `-m`、`-v`、`-s`、`-C` 等命令行参数。
4. **`fang.Execute(ctx, rootCmd, ...)` 分发执行**：`main()` 调起 `cmd.Execute()` 后，先用 `notifyContext` 监听 `Ctrl+C` 等终止信号，再把参数交给 Cobra 解析。命中 `run` 子命令时，最终跳进 `runCmd.RunE`。

> **一个常见困惑：为什么 `cmd.Execute()` 调用的一定是 `root.go` 里的那个？**
> 因为同属 `package cmd` 的文件共享同一个顶层命名空间——**导出的普通函数名 `Execute()` 全包只能有一个**（写两个会直接编译报错 `redeclared`），放到 `root.go` 只是 Cobra 项目的约定俗成；唯一允许在同包不同文件里出现多次的，只有 Go 语言特例 `func init()`。

---

## 3. 跳过 `internal/ui/`，先看懂“大管家”组装模式

Day 2 阅读源码的核心技巧是**先彻底屏蔽 `ui/`、`server/`、`client/`、`oauth/`、`pinentry/`**，只盯住本地非交互模式经过的 **4 层共 8 个包**：

1. **入口层**：`main.go` → `internal/cmd/root.go` + `internal/cmd/run.go`
2. **组装与广播层**：`internal/app/app.go` + `internal/pubsub/broker.go`
3. **编排层**：`internal/agent/coordinator.go`
4. **基础服务层**：`session/`、`message/`、`filetracker/`、`permission/`、`lsp/`、`skills/`、`db/`

顺着 `internal/cmd/run.go` 的本地分支（`setupLocalWorkspace`）往下追，就能看到整个 Crush 的**依赖注入中心（Composition Root）**：

1. **`setupLocalWorkspace()`（`internal/cmd/root.go`）**：读配置 → 调 `db.Connect()` 连上 SQLite（`crush.db`）→ 扫描加载 `skills` → 调 `app.New(ctx, conn, store, skillsMgr)`。
2. **`app.New()`（`internal/app/app.go`）**：扮演“大管家”角色：
   - 把底层的 `*sql.DB` 包装成 `q := db.New(conn)`，分别交给 **对话档案部 `Sessions`**、**聊天记录部 `Messages`**、**文件防误改部 `FileTracker` / `History`**；
   - 创建 **保安审批部 `Permissions`**、**代码体检部 `LSPManager`** 和各类事件 `Broker`；
   - 调用 `app.setupEvents()` 把各部门的事件扇入聚合。
3. **`initCoderAgent()`（`internal/app/app.go`）**：当真正需要执行编码任务时，大管家把手里这 6 个部门一次性打包进 `agent.CoordinatorOptions`，调用 `agent.NewCoordinator(...)` 交给**项目总指挥 `Coordinator`**。

关键的设计边界在于：**底层的 6 个服务以及 `Coordinator` 本身，完全不 `import internal/ui`**，它们只管把状态变化丢进各自的事件广播器。

---

## 4. 追踪 `RunNonInteractive` 的 6 步执行流水线

最后看一次 `./crush.exe run "..."` 在 `internal/app/app.go`（`RunNonInteractive`）里是如何跑完一轮对话的：

1. **① 叫醒总指挥（`InitCoderAgentNonInteractive`）**：按无头模式构建 `Coordinator`，特意剔除需要弹窗互动的 `question` 工具，避免命令行模式永久卡死。
2. **② 等插件就位（`mcp.WaitForInitBudget`）**：MCP 客户端是在 `app.New` 时异步拉起的，这里在有界超时预算内等待它们初始化完成；万一某个外部 MCP 握手卡死，超时后直接跳过，绝不无限阻塞主流程。
3. **③ 建档 + 开绿灯（`resolveSession` + `AutoApproveSession`）**：新建或恢复指定会话，同时通知保安部 `Permissions`：本次非交互运行全自动放行，不弹阻塞确认。
4. **④ 先竖耳朵听广播（`app.Messages.Subscribe(subCtx)`）**：**极其关键的先后顺序**——必须在启动 Agent 之前先拿到订阅 channel，否则如果后台协程吐字太快，开头几个 token 就会漏掉。
5. **⑤ 开协程派活（`go coord.Run(ctx, sess.ID, prompt)`）**：另起一个 goroutine 让总指挥去调大模型和本地工具，结束或出错后往 `done` channel 塞一个结果。
6. **⑥ 边收边打字（`answer.printUntilDone`）**：主协程守在消息通道上，一边把新收到的文字增量打印到 `stdout`，一边等待 `done` 信号到来后优雅收尾。

把“派活（第 5 步）”和“打印（第 6 步）”拆成两路协程、中间用事件通道连接，正是下一篇要重点手搓拆解的 **Event 事件解耦机制**。
