---
title: "d06：崩溃、强杀与并发插嘴后的“问答配对体检”"
date: "2026-12-03"
updated: "2026-12-03T00:52:00.000Z"
category: "crush"
categories: ["crush"]
tags: ["Crush", "Go", "Agent", "Tool Call", "上下文工程", "异常处理"]
---

# d06：崩溃、强杀与并发插嘴后的“问答配对体检”

> **源项目地址**：[charmbracelet/crush](https://github.com/charmbracelet/crush)（重点对照源码：`internal/agent/agent.go` 的 `preparePrompt`、`internal/agent/settle.go` 与 `internal/agent/agent_test.go`）

在[上一篇（d05）](/posts/crush-d05-dirlock-storepool-and-sqlite-concurrency)里，我们用门牌锁、连接复用池和单窗口排队写盘，保证了多个进程/协程不会把本地账本（SQLite / `ledger.json`）写花。但**文件没写花，不代表聊天记录发给大模型就不会炸**。

想象一个日常用 Coding Agent 时再普通不过的画面：AI 刚刚一口气派发了两个工具任务（`view` 看文件 + `bash` 跑测试），结果你突然按了 `Ctrl+C` 强杀、半路断网，或者趁着工具还在跑，又顺手发了一句新需求插嘴。等下次你重新打开这个会话想继续聊时，大模型接口却直接甩给你一个 `HTTP 400 Bad Request`，而且**从此以后每次续聊都报 400，整个会话直接“死掉”**。

今天跑完了阶段三的教学 Demo（`demo-persist-lsp`）中的 **场景 2（`runDemo2HistoryRepair`：断电/强杀/并发插嘴后的“问答配对体检”）**。为了让没看过源码的读者也能顺畅读懂，这篇文章会先把“灾难现场”完整还原出来，再把逐行看代码时冒出的 **7 个核心追问**一次性讲透。

![崩溃、强杀与并发插嘴后的“问答配对体检”全景](/img/crush/d06-tool-pairing-history-repair.svg)

---

## 1. 先看现场：一次崩溃/插嘴能把聊天账本弄成什么样？

在 Coding Agent 的数据结构里，除了普通的“用户说话（`RoleUser`）”和“助手回复（`RoleAssistant`）”，工具调用其实是一对严格绑定的票据：
- **派活单（`ToolCall`）**：挂在助手消息上，带着唯一单号 `ID`、工具名 `Name` 和参数 `Args`（例如“编号 `call-1`，去用 `view` 看 `main.go`”）。
- **回执单（`ToolResult`）**：作为工具消息（`RoleTool`）存在，必须带着对应的 `ToolCallID`、执行输出 `Output`，以及一个关键布尔字段 `IsError`（标明这活是正常干完，还是出错/被中断了）。

Demo 在 `runDemo2HistoryRepair` 里故意造了一段“千疮百孔”的破损聊天记录，一共 7 条消息（在真实程序遭遇断电、`Ctrl+C` 或并发写盘乱序时完全可能出现）：

```text
m1 [RoleTool]      ToolCallID="call-ghost", Output="幽灵输出"           <-- 病症 A：无头回执（前面压根没人派过 call-ghost）
m2 [RoleUser]      "帮我检查 main.go 并运行测试"
m3 [RoleAssistant] "好的，我先看文件再跑测试。" + 派活 call-1(view), call-2(bash)
m4 [RoleUser]      "顺便帮我看看配置"                                 <-- 病症 B：中间被用户插嘴打断
m5 [RoleTool]      ToolCallID="call-1", IsError=true,  Output="临时超时" <-- 病症 C：重复交卷（先收到一条出错占位）
m6 [RoleTool]      ToolCallID="call-1", IsError=false, Output="package main..." <-- 真结果后来又写进来了（且 call-2 断电丢了！）
m7 [RoleAssistant] Text="" (无正文、无派活)                             <-- 病症 D：刚张嘴就被掐断的纯空白半截消息
```

如果把这 7 条原始记录直接发给大模型，接口当场报 400。运行 `go run . -demo=2` 过一遍 `PrepareHistoryForLLM`“问答配对体检”后，输出是这样的：

```text
体检前原始消息共 7 条（存在无头回执、插嘴打断、重复交卷、丢回执、空壳消息）
体检报告：
  - 删掉空白半截消息: 1 条
  - 扔掉无头回执:     1 条
  - 去重保留真结果:   1 条
  - 纠正插嘴顺序:     1 条
  - 补齐断电丢回执:   1 条

体检后发给大模型的干净对话流：
  [0] 用户: "帮我检查 main.go 并运行测试"
  [1] 助手: "好的，我先看文件再跑测试。" (派活 2 个)
  [2] 工具回执(紧贴助手下方): call-1(err=false):"package main // 真实文件内容" | call-2(err=true):"[工具执行被中断，未拿到结果]"
  [3] 用户: "顺便帮我看看配置"
```

注意一个关键原则：**体检函数不会改写硬盘上的原始账本，只在每次准备发请求给大模型前，临时整理出一份 100% 合法的切片送出去。**

---

## 2. `PrepareHistoryForLLM` 的三步流水线（先建全局心智图）

在 Crush 真实源码 [internal/agent/agent.go](https://github.com/charmbracelet/crush/blob/main/internal/agent/agent.go) 的 `preparePrompt` 函数（Demo 对应 `demo-persist-lsp/storage.go` 的 `PrepareHistoryForLLM`）中，整套体检就干三件事：

1. **第 1 步：建一张“派活花名册”（`knownCallIDs`）**  
   遍历所有 `RoleAssistant` 消息，把历史上合法派发出去过的 `ToolCall.ID` 全收起来。
2. **第 2 步：收集并清洗所有“回执单”（`resultsByCall`）**  
   遍历所有 `RoleTool` 消息：不在花名册里的直接扔掉；同一个 ID 收到多份回执时按规则去重；同时记下每条胜出回执原本躺在原切片的哪个下标 `origIdx`。
3. **第 3 步：按合法顺序重新装盘**  
   跳过纯空白的半截助手消息，也暂时跳过原本散落各处的 `RoleTool`。每当放入一条带 `ToolCalls` 的助手消息，**立刻**紧贴着它下面把所有回执按派活顺序打包补齐；如果有哪张派活单找不到回执，现场合成一条 `"[工具执行被中断，未拿到结果]"`（`IsError: true`）补上。

骨架非常清晰，但真正把代码逐行抠下去，一连串非常有意思的追问就冒出来了。

---

## 3. 逐行深挖：7 个关键追问把底层原理彻底打通

### Q1：为什么只要助手发过一张派活单，紧接着下一条就必须跟上对应的回执单？

因为主流大模型 API（OpenAI、Anthropic Claude、DeepSeek、Kimi 等）把带工具调用的对话当成了一个**严格配对的状态机**，而不是普通的闲聊列表：
- **有发必有回**：某条 `assistant` 只要声明了 `tool_calls: [call-1, call-2]`，上下文协议就要求紧随其后的消息必须把 `call-1` 和 `call-2` 的结果全部交齐。少一个 ID，报 `400`。
- **中间绝不能插队（Strict Adjacency）**：从模型底层的对话模板（Chat Template）来看，模型吐出 `tool_calls` 后处于“挂起等待外部结果”的状态，必须先把这次调用闭环，才能处理下一句用户的话。如果中间夹了一句 `RoleUser`（比如 `m4`），包括 DeepSeek、Kimi、OpenAI、Anthropic 在内的校验层都会直接打回 `HTTP 400`。
- **不能有无头回执**：出现一个前面没人派过的 `ToolCallID`（比如 `m1` 的 `call-ghost`），API 同样认为历史损坏直接拒收。

正如 Crush 源码 `preparePrompt` 注释里写的：如果这种残缺顺序存进了数据库而不做发前修复，严格相邻校验的服务商就会直接拒绝请求，从而**永久锁死这个会话（permanently locking the session）**。

---

### Q2：大模型不是无状态的吗？它怎么知道有没有配对？难道每次都从第一条挨个比对？

**是的，你猜得完全正确！**

主流的 Chat Completions / Messages 接口确实是**无状态的（Stateless）**：服务端并不替你记着上一轮派了什么活，你对历史的一切状态都在**每一次发请求时全量打包送过去的 `messages` 数组**里。

请求到达模型厂商的 API 网关后，**还没轮到 GPU 上的模型开始算推理，接口网关的参数校验器（Validator）就会把你这次传过去的整个 `messages` 数组，从第 0 条到最后一条挨个扫一遍**：
1. 扫到 `assistant` 带着 `tool_calls: [call-1, call-2]`，校验器就在内存里记下“待兑现清单：`{call-1, call-2}`”；
2. 紧接着往下扫，必须把清单里的 ID 全收齐才能清空；
3. 如果清单还没清完就突然扫到 `user`，或者扫到数组末尾还没集齐，或者冒出一个清单里没见过的 `tool_call_id`——**当场拦截返回 `400`**。

这也直接解释了为什么会“永久锁死”：只要数据库第 3 轮存了一条坏记录，哪怕到了第 100 轮用户重新发新问题，你的程序每次全量捞历史发过去，网关每次从第 0 条往后扫，就每次都在第 3 轮那个位置一头撞死。

---

### Q3：如果必须严格配对，那上下文太长做“压缩/截断”时，岂不是很容易把配对劈碎、丢一半报错？

**完全会！如果你采用的压缩方式是“按条数保留最近 N 条”或者“按 Token 上限从中间硬砍一刀”，就极易一刀劈在 `assistant(ToolCall)` 和 `tool(ToolResult)` 中间——丢了派活单、留了回执单，直接变无头回执报 400。**

为了避免“切碎配对”，工业界和本仓库（`demo-persist-lsp/context_engineer.go` 与 Crush）用了三套专门的保配对策略：

1. **抄重点换新本（Summary Compaction）——不在半截下刀，而是另起炉灶**  
   在 `CompactSession` 与 `LoadActiveMessages` 中，压缩是在一轮对话彻底跑完后触发的：先让模型生成一条**纯文本的交接备忘录**（`IsSummary = true`，里面既没有 `ToolCalls` 也没有 `ToolResults`），并把会话的 `SummaryMessageID` 指向它。  
   下次加载历史时，直接从这条纯文本备忘录往后切（同时把它的角色临时改成 `RoleUser` 当作新起点）。前面所有的旧派活单和旧回执单被**整锅端走**，根本不存在“留了一半”的可能。
2. **旧工具输出剪枝（Tool Output Pruning）——只掏空“信纸”，不拆散“信封”**  
   在 `PruneOldToolOutputs` 中，为了省 Token，代码**绝不会删掉 `RoleTool` 消息本身，也不动它的 `ToolCallID`**，而是保留 `assistant(ToolCall) -> tool(ToolResult)` 这对骨架，仅仅把早期几轮里几万字节的超长输出文本，替换成一句短短的占位符：`[旧工具输出已略去，原文约 12000 字节]`。这样网关检查配对时依然严丝合缝。
3. **兜底防线：对齐边界 + 发前体检**  
   即便某个框架用滑动窗口裁剪老消息，也必须把切点对齐在干净的 `user` 消息边界上；而且切完后在发给大模型前再过一遍 `PrepareHistoryForLLM`，万一切口处真残余了孤儿 `RoleTool`，第 2 步也会顺手把它清理掉。

---

### Q4：花名册校验 `if _, known := knownCallIDs[tr.ToolCallID]; !known` 这段到底在做什么？

贴出这几行源码来看：

```go
// 第 1 步：先把所有助手消息发过的“派活单编号（ToolCall.ID）”全收起来建张花名册。
knownCallIDs := make(map[string]struct{})
for _, m := range msgs {
	if m.Role != RoleAssistant {
		continue
	}
	for _, tc := range m.ToolCalls {
		knownCallIDs[tc.ID] = struct{}{}
	}
}

// 第 2 步内部：拿每张回执单去花名册里查
if _, known := knownCallIDs[tr.ToolCallID]; !known {
	report.DroppedOrphanResults++
	continue
}
```

它干的事情就一句话：**拿回执单上的 `ToolCallID` 去花名册里查账，如果历史上根本没有任何助手派过这张活（`!known`），说明它是“无头回执”（比如 `m1` 的 `call-ghost`），在报告里记一笔 `DroppedOrphanResults++` 后直接 `continue` 扔掉，不收进合法结果集 `resultsByCall`。**

*(顺带一提 Go 写法：`map[string]struct{}` 里的空结构体 `struct{}` 占 0 字节内存，是 Go 里实现“集合 Set”的标准惯用法；`_, known := map[key]` 则是经典的 comma-ok 存在性判断。)*

---

### Q5：遇到重复回执（`if !prev.res.IsError { continue }`），代码怎么判断哪条是正确的、哪条是错误的？

先把这段去重代码摊开看：

```go
if prev, seen := resultsByCall[tr.ToolCallID]; seen {
	report.DeduplicatedResults++
	// 保真舍假：如果之前留的是“出错/中断回执”，而后来收到了“正常干完的结果”，用真结果覆盖它！
	if !prev.res.IsError {
		continue
	}
}
resultsByCall[tr.ToolCallID] = indexedResult{res: tr, origIdx: idx}
```

**代码其实没法通过语义去“读懂哪条内容更合理”，它判断的依据非常朴素，靠的是 `IsError` 布尔标记 + 出现顺序。**

在 Crush 真实测试用例 [internal/agent/agent_test.go](https://github.com/charmbracelet/crush/blob/main/internal/agent/agent_test.go)（`TestPreparePrompt_DuplicateResultsKeepTheRealOne`）里，特意解释了为什么会有一真一假两条重复回执：
- 最常见的现场是：用户按取消或超时的瞬间，主循环先往账本里塞了一张 `"interrupted"` 的错误占位回执（`IsError: true`）；但后台那个工具协程没立刻刹住，一秒后干完活把真实输出（`IsError: false`）也写进了数据库；
- 如果有多个进程共享同一个数据库，写入顺序还可能反过来（先写进真结果，另一个延迟落盘的中断错误排在后面）。

因此这几行代码面对 4 种组合的裁决规则非常明确：

| 已有 (`prev`) | 新来 (`tr`) | 代码路径 | 最终保留谁 |
| :--- | :--- | :--- | :--- |
| `IsError: true`（错） | `IsError: false`（对） | `!prev.res.IsError` 为假 → **覆盖** | **后来的真结果**（比如用 `m6` 覆盖 `m5`） |
| `IsError: false`（对） | `IsError: true`（错） | `!prev.res.IsError` 为真 → **`continue` 跳过** | **原来的真结果**（真结果不被假错盖掉） |
| `IsError: true`（旧错） | `IsError: true`（新错） | `!prev.res.IsError` 为假 → **覆盖** | **后来的新错**（比如用真实退出码 `exit status 1` 覆盖早先的中断占位） |
| `IsError: false`（先对） | `IsError: false`（后对） | `!prev.res.IsError` 为真 → **`continue` 跳过** | **最先落盘的那条成功结果** |

一句话总结就是：**非错误永远赢过错误；同级别下，真结果保先到的，错误保留后到的。**

---

### Q6：一个派活里有多个工具调用，返回顺序有要求吗？`isBlockingMsg` 那段循环是在查什么？

先看结果：**多个工具并发干活时，写进账本的返回顺序完全不要求！**

比如助手在 `m3` 同时派了 `call-1`（跑耗时测试）和 `call-2`（读小文件），现实里几乎总是 `call-2` 先跑完先写进账本。大模型接口靠 `ToolCallID` 对账，只要这些回执紧跟在 `m3` 后面、中间没有被别的消息打断，先交 `call-2` 还是先交 `call-1` 都合法。

那第 3 步里这段经常让人看岔的循环到底在查什么呢？

```go
// 检查原本的回执是不是没紧跟在后面（比如中间插了用户消息，甚至跑到前面去了）
interleaved := found.origIdx < idx
if !interleaved {
	for k := idx + 1; k < found.origIdx; k++ {
		if isBlockingMsg(msgs[k]) {
			interleaved = true
			break
		}
	}
}
if interleaved {
	report.ReorderedResults++
}
```

**这段不是在“查重”，而是在“检测有没有被插队”**，用来精确统计 `report.ReorderedResults++`：
- 实际的“重新排队”在外面已经无条件完成了——第 3 步跳过所有散落的 `RoleTool`，然后在遇到 `RoleAssistant` 时，**按 `m.ToolCalls` 当初派活的顺序**把回执一条条从 `resultsByCall` 里捞出来码齐（所以发给大模型时甚至连顺序都是整整齐齐的 `call-1, call-2`）。
- 而上面这段循环只是回头核对一下：在原本的 `msgs` 切片里，派活单（`idx`）和回执（`found.origIdx`）之间，有没有被人“插了一脚”：
  - `found.origIdx < idx`：回执跑到派活单前面去了，铁定错位；
  - `found.origIdx > idx`：扫描两者中间夹着的所有消息 `msgs[k]`，看看有没有 `isBlockingMsg(msgs[k]) == true`。
- 看看 `isBlockingMsg` 的定义：对 **`RoleTool`** 和**纯空白半截 `RoleAssistant`** 都返回 `false`！这意味着如果 `call-1` 和 `call-2` 只是互相挨着换了前后顺序，**根本不算插队**；只有像 Demo 里 `k = 3` 撞见了用户插嘴消息 `m4`（`RoleUser`），才会判定为 `interleaved = true`，把 `ReorderedResults` 加 1。

---

### Q7：既然工具中途被终止了拿不到结果，干嘛不直接把“派活单”删掉，反正也不报 400？

从纯协议校验来讲，如果真的把整条派活单连根删掉，确实也不会报 400。（实际上，如果那条 `assistant` 消息既没有正文也没派活，代码确实会直接删掉。）但只要它已经派出了 `ToolCall`，工程上（包括 Crush）**宁可现场补写一张“中断回执”，也绝不把派活单删掉**，原因有四条：

1. **一条消息里往往“既有话又有活”，或“一次派了好几个活”**：  
   就像 `m3` 里既有 `"好的，我先看文件再跑测试。"`，又同时派了已经成功的 `call-1` 和丢掉的 `call-2`。如果整条删掉 `m3`，连同已经拿到手的 `call-1` 成果也全抹没了；如果只悄悄抠掉 `call-2`，历史记录就会变成“嘴上说着要看文件并跑测试，实际上压根没派过测试”。
2. **让大模型知道“刚才尝试过但失败/被截断了”，方便下一轮决策**：  
   看看 Crush 源码 [internal/agent/settle.go](https://github.com/charmbracelet/crush/blob/main/internal/agent/settle.go) 里的几种真实补写文案：
   - 用户取消：`Error: user cancelled assistant tool calling`
   - 中途断电中断：`tool call was interrupted and did not produce a result, you may retry this call if the result is still needed`
   - 输出超长被截断：`the model ran out of output tokens before it finished writing this tool call... retry with smaller arguments`  
   如果把派活单删了，模型下一轮就会“失忆”。尤其遇到输出超长截断时，不告诉它失败原因，模型下一轮极可能写出完全相同的超长参数再次撞墙；补上一张原因回执，模型才知道要重试或把参数拆小。
3. **留着派活单，才能接回“晚到一秒的真结果”**：  
   如果工具其实在后台没刹住、过了一秒把真结果写进了库，只有当原始 `ToolCall` 还留在历史里时，下次体检的“真结果赢错误”逻辑才能把它接回来；当初要是把 `ToolCall` 删了，这条晚到的真结果反而会变成“无头回执”被扔掉。
4. **人类视角和模型视角的历史一致**：  
   用户在界面上明明看到 AI 刚发起命令自己才按了 `Ctrl+C`，保留派活记录 + 一条被中断回执，既忠实还原了现场，也避免删完 `assistant` 后出现两段 `user` 消息硬贴在一起的别扭对话结构。

---

## 小结

回看整个场景 2，所有看似繁琐的边界代码，其实都指向同一个工程现实：**大模型本身无状态，但 API 网关每一次都在全量严格安检；而本地进程随时可能崩溃、强杀或并发插嘴。**

因此，Crush 选择了一种非常稳健的“**写时尽量落盘、读时绝不删原账、发前全量做体检**”策略：
- **对无头回执**：查花名册直接扔掉；
- **对重复回执**：靠 `IsError` 标记“保真舍假”；
- **对并发插嘴与乱序**：跳过阻挡消息把回执强行掰回派活单正下方，并按派活原序码齐；
- **对断电丢回执**：不删派活单，而是合成中断回执补齐闭环；
- **对长对话压缩**：要么用纯文本备忘录整段替换，要么只掏空旧工具输出内容而保住配对骨架。

下一篇笔记会继续进入阶段三的最后一个场景：**场景 3（后台常驻 LSP 代码质检员：寿命隔离与改完自动带回报错让 AI 自救的闭环）**。
