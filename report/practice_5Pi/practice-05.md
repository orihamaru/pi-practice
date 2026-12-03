# 实践 05：Pi Agent 源码泛读与功能定位

从一次真实的 Pi 操作回到源码，弄清功能入口、调用路径和适合修改的位置。

| 项目 | 实际值 |
| --- | --- |
| 工作目录 | `D:\study\kaiyvanruanjian\pi-hunnu-2026`（小组仓库，main，源码版本 1.5.2） |
| 本地启动 | `node .\packages\coding-agent\dist\cli.js` |
| 模型 | deepseek-v4-pro（全程都是鱼） |
| 交接单 | `handoff.txt`，本组随机标识 `cobalt-4821` |

`handoff.txt` 内容：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile cobalt-4821
```

---

## A. 单轮交互与工具调用

新会话里输入：

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

![A 阶段的读取与回复](images/a-read-handoff.png)

*Pi 调用了 `read handoff.txt`，回复「待办：补充 README 的启动说明 / 启动命令：npm run demo -- --profile cobalt-4821」；统计 `out 136, in 247, 3.3s`。*

同一轮的 `[P4]` 日志（实践 04 加的两行，stderr 另存为文件后回放）：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

该轮交互里：工具实际执行 1 次，模型被调用 2 次 —— 第一次决定调用 `read`，工具结果写回上下文后再请求一次，才生成对用户可见的回复。

### 图 1：单轮工具调用的代码级时序图

![图1 单轮工具调用时序图](images/fig1-sequence.png)

图注（按源码核对，行号为当前小组仓库 `packages/` 下）：

| 环节 | 真实函数 / 语句 | 位置 |
| --- | --- | --- |
| 输入入口 | `this.defaultEditor.onSubmit = async (text: string) => {...}` | `coding-agent/src/modes/interactive/interactive-mode.ts:3325` |
| 交给会话层 | `await this.session.prompt(text)` | `interactive-mode.ts:3494` |
| 会话层 | `AgentSession.prompt()` | `coding-agent/src/core/agent-session.ts:2175` |
| 启动循环 | `Agent.prompt()` → `runPromptMessages()` → `runLoop()` | `agent/src/agent.ts:382` |
| 请求模型 | `console.error("[P4] Agent 即将请求模型")` + `const response = await streamFunction(config.model, llmContext, {...})` | `agent/src/agent-loop.ts:413-414` |
| 模型边界 | `streamFunction` 由 coding-agent 注入（`streamSimple`/`ModelRuntime`），`pi-ai` 的适配器把消息编成 HTTP 请求发往远端 | `coding-agent/src/core/agent-session.ts:625`、`ai/src/compat.ts` |
| 显示增量 | `case "message_update":` | `interactive-mode.ts:3649` |
| 结束本轮 | `case "message_end":` | `interactive-mode.ts:3685` |
| 执行工具 | `executeToolCalls()` → `prepared.tool.execute(...)` | `agent-loop.ts:520` / `:837` |
| 读文件 | `fsOpen(path,"r")` + `handle.createReadStream(...)`，分块读取、逐行解码 | `coding-agent/src/core/tools/read.ts:81` |
| 工具结果入上下文 | `currentContext.messages.push(result)` + `console.error("[P4] 工具结果已加入上下文")` | `agent-loop.ts:284-285` |

**文件系统调用是流式还是缓冲区读取？** 
走流式分块：本地默认的 `ReadOperations` 里 `createReadStream: readLocalFileChunks`，实现是 `fsOpen` 拿到 `FileHandle` 后 `handle.createReadStream({end, autoClose:false})`，`TextDecoder` 逐段解码、只保留要展示的行（`read.ts:81-92`、`truncateHead`）。整文件读进 `Buffer` 的 `readFile` 只是可替换实现（远程系统等场景），本地文本默认不使用。

**回复在哪一步出现？** 
模型流式返回时，`agent-loop` 不断 `emit` 事件，交互层在 `message_update` 分支渲染增量片段；`message_end` 到后结束这一轮，文本就留在会话视图里。

---

## B. 恢复上次会话，继续写 README

### 1. 恢复原会话（`-c`）

退出 Pi 后用原命令加上 `-c`：

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

启动后能在终端看到 A 阶段的聊天记录（同一会话 ID `01a23b3d-…-4bcaff93d44d`）。输入：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

![B1 恢复旧会话后的回答](images/b1-continue-session.png)

*回答里给出了完整命令 `npm run demo -- --profile cobalt-4821`，并说明「命令来自 handoff.txt 的『启动命令』字段」。*

同一进程的日志：

```text
[P4] Agent 即将请求模型
```

只有 1 条「即将请求模型」，没有「工具结果已加入上下文」——>未重新读文件，命令来自恢复出的历史消息。

### 2. 新建会话（`/new`）问同一句话

![B2 新会话的回答](images/b2-new-session.png)

*回答：「本次会话中并没有『上次的待办』或『交接单』的内容。当前上下文里只有项目规则（AGENTS.md）、当前目录和技能列表，其中不含任何面向 README 的启动命令……」*

同一进程的日志也只有 1 条：

```text
[P4] Agent 即将请求模型
```

### 3. 两次对照

| 观察项 | 恢复旧会话（`-c`） | 新建会话（`/new`） |
| --- | --- | --- |
| 会话历史 | 从 `01a23b3d-…` 的会话文件恢复，含 A 阶段 `read` 的结果 | 空 |
| 是否调用工具 | 否 | 否 |
| 「即将请求模型」条数 | 1 | 1 |
| 回答是否含完整命令 | 含 `npm run demo -- --profile cobalt-4821` | 不含，明确说缺少交接单 |
| 输入 token | 145 | 74 |

两次请求的差别只在发给模型的消息：恢复会话时把 A 阶段的历史（包括 `read` 的工具结果）一起放进 `llmContext`，新会话只有本次一条用户消息。

### 图 2：恢复旧会话与新建会话的对照

![图2 恢复与新建对照](images/fig2-restore-vs-new.png)

对应源码：`-c` / `--continue` 由 CLI 解析后让 `AgentSession` 打开当前目录最近的会话文件，把其中保存的消息恢复成 `Agent` 的 `_state.messages`；随后 `Agent.prompt()` 走到 `runLoop()`，`config.convertToLlm(messages)` 会把恢复出的历史连同这次提问一起转成 `llmMessages` 交给 `streamFunction`。`/new` 则是新建一个 `messages` 为空（只有 system）的会话，`prompt()` 只带这一条用户消息。

---
