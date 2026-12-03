# 实践课4：Pi Agent 的模型调用与运行流程

在实践课 3 已构建的 Pi 源码中加两行日志，重新编译，再用「直接问答」和「读取文件」两次会话观察 Agent 循环何时请求模型、工具结果如何进入下一轮。

| 项目 | 实际值 |
| --- | --- |
| 工作目录 | `D:\study\kaiyvanruanjian\pi-hunnu-2026`（小组仓库，main） |
| 源码版本 | `@earendil-works/pi-coding-agent` 1.5.2 |
| 改动的文件 | `packages/agent/src/agent-loop.ts`（新增 2 行，无其它改动） |
| 构建 | `npm run build` 退出码 0，产物 `dist/bundle` 84 个文件 9.4 MiB |
| 模型 | deepseek-v4-pro（两次会话相同） |
| 实验代号 | `P4-LJ-7Q2M`（写在仓库根目录 `practice4.txt`） |

---

## 任务一 给 Agent 循环加两行日志

教师版行号与本小组仓库一致：`currentContext.messages.push(result)` 在原第 284 行，`const response = await streamFunction(...)` 在原第 412 行。插入后分别变成第 285、413 行。

### 1. 模型调用前

```ts
	console.error("[P4] Agent 即将请求模型"); // 新增
	const response = await streamFunction(config.model, llmContext, {
```

![S1 模型调用前的日志](images/s1-editor-request.png)

*S1：`agent-loop.ts` 第 413 行新增的 `[P4] Agent 即将请求模型`，下面第 414 行就是 `await streamFunction(config.model, llmContext, {`。*

### 2. 工具结果写入上下文后

```ts
				for (const result of toolResults) {
					currentContext.messages.push(result);
					console.error("[P4] 工具结果已加入上下文"); // 新增
					newMessages.push(result);
				}
```

![S2 工具结果入上下文后的日志](images/s2-editor-tool-result.png)

*S2：第 283 行 `for (const result of toolResults)`、第 284 行 `currentContext.messages.push(result)`、第 285 行新增日志、第 286 行 `newMessages.push(result)`。*

### 3. 代码差异

```diff
@@ -282,6 +282,7 @@ async function runLoop(
 				for (const result of toolResults) {
 					currentContext.messages.push(result);
+					console.error("[P4] 工具结果已加入上下文"); // 新增
 					newMessages.push(result);
 				}
@@ -409,6 +410,7 @@ async function streamAssistantResponse(
 		(config.getApiKey ? await config.getApiKey(config.model.provider) : undefined) || config.apiKey;
 
+	console.error("[P4] Agent 即将请求模型"); // 新增
 	const response = await streamFunction(config.model, llmContext, {
```

两处都写在 `packages/agent`，因此只要重新构建 agent 与 coding-agent 就会带上；`dist` 里不需要手改。

---

## 任务二 重新编译并启动

### 1. 重新构建

```powershell
npm run build; $LASTEXITCODE
```

![S3a 构建命令](images/s3a-build-command.png)

*S3a：根目录下的 `npm run build; $LASTEXITCODE`。*

![S3b 构建结束与退出码](images/s3b-build-end.png)

*S3b：构建最后一段输出 `Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)`，返回命令提示符，紧接着的 `0` 是 `$LASTEXITCODE`。*

中间那些 `npm warn Unknown project config "min-release-age-exclude"` 来自仓库 `.npmrc`，仍是警告；判断构建成功看最后的退出码与产物。

### 2. 启动编译产物

```powershell
node .\packages\coding-agent\dist\cli.js
```

![S4a 启动命令](images/s4a-start-command.png)

*S4a：在项目根目录执行 `node .\packages\coding-agent\dist\cli.js`。*

![S4b Pi 交互界面](images/s4b-tui.png)

*S4b：成功打开的 Pi 交互界面，版本 v1.5.2，底部是 `D:\study\kaiyvanruanjian\pi-hunnu-2026 (main)`。*

> 说明：Pi 的交互界面默认是 **fullscreen 渲染（占用终端的备用屏幕）**，`console.error` 写到 stderr 的日志会被每帧重绘覆盖，退出后也不会留在窗口里（老师截图里的日志是直接混在界面中的）。为了让 `[P4]` 的顺序可核对，两次会话都用 `cmd /c "node .\packages\coding-agent\dist\cli.js 2> p4-A.log"` 的形式把 stderr 同时落到文件，退出后用 `Get-Content -Encoding UTF8` 回放，顺序与实时打印一致。

---

## 任务三 对比两次运行

仓库根目录新建 `practice4.txt`，内容只有一行：

```text
P4-LJ-7Q2M
```

两次都用同一模型（deepseek-v4-pro）、各开一个新会话。

| 会话 | 输入给 Pi 的指令 |
| --- | --- |
| A：直接问答 | 请直接用一句话解释什么是 Git 分支。 |
| B：读取文件 | 请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。 |

### 会话 A：直接问答

![S5 会话 A](images/s5-session-a.png)

*S5：提示词、模型回复「Git 分支是指向某个提交对象的轻量级可移动指针，让你能在不影响主线的同时并行开发、试验或修复代码。」、token 统计，以及回放的日志。*

```text
[P4] Agent 即将请求模型
```

- 是否调用工具：**没有**。回复里没有 `read` 之类的工具块。
- 模型调用轮数：**1 轮**。整段对话只有一条「即将请求模型」，没有「工具结果已加入上下文」。
- token：`in 42, out 30`，cache r/w 6,272/0。

### 会话 B：读取文件

![S6a 会话 B 的指令与工具调用](images/s6a-session-b.png)

*S6a：指令、`read D:/study/kaiyvanruanjian/pi-hunnu-2026/practice4.txt` 工具块、返回的代号 `P4-LJ-7Q2M`。*

![S6b 会话 B 的日志顺序](images/s6b-session-b-log.png)

*S6b：同一屏的下半部分，回放出的三条 `[P4]` 日志。*

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

- 是否调用工具：**调用了 `read`**，参数是 `D:/study/kaiyvanruanjian/pi-hunnu-2026/practice4.txt`，读到 `P4-LJ-7Q2M`。
- 模型调用轮数：**2 轮**。第一轮决定调用 `read`，工具执行完把结果写回上下文后，第二轮才生成最终回复。
- token：`in 237, out 127`，cache r/w 12,544/0 —— 输入从 A 的 42 涨到 237。

### 两次的差别

| 观察项 | A 直接问答 | B 读取文件 |
| --- | --- | --- |
| 是否调用工具 | 否 | 是（`read` 一次） |
| 「即将请求模型」条数 | 1 | 2 |
| 「工具结果已加入上下文」条数 | 0 | 1 |
| 进入的模型调用轮数 | 1 轮 | 2 轮 |
| 输入 token | 42 | 237 |

日志的分工很清楚：`[P4] Agent 即将请求模型` 记录「走到一轮模型调用的位置」，`[P4] 工具结果已加入上下文` 记录「一条工具结果被 `currentContext.messages.push(result)` 写进上下文」。B 的三行是 `请求 → 工具结果入上下文 → 再请求`，正好是循环的后半段。

### 运行流程

```text
coding-agent（CLI/TUI）
  └─ agent-loop.runLoop
       ├─ [P4] Agent 即将请求模型        ← streamAssistantResponse 里调 streamFunction
       │    └─ ai.streamFunction → HTTPS → 远程模型服务（DeepSeek）
       │         └─ 流式 token 回来，拼成 AssistantMessage
       ├─ AssistantMessage 里带 toolCall(read) → coding-agent 执行工具，读磁盘上的 practice4.txt
       ├─ [P4] 工具结果已加入上下文      ← for (const result of toolResults) 循环内
       └─ 回到 while 循环顶部 → [P4] Agent 即将请求模型（第 2 轮）→ 最终回复
```

![模块调用简图](images/flow.png)

*简图：`coding-agent` 负责界面与工具执行，`agent` 的 agent-loop 负责循环与上下文，`ai` 的 streamFunction 负责 HTTP 请求与流式解析，箭头末端是远程模型服务。*

**谁实际读了文件？** 是 `coding-agent` 里的 `read` 工具实现读的，不是模型。模型只输出一个 `toolCall`（工具名 + 路径参数），本地进程按参数读磁盘、把文件内容作为工具结果返回；模型在后一轮才看到这段内容。

**下一轮模型请求多带了什么？** 多了两条消息：一是上一轮助手那条带 `toolCall(read)` 的 `AssistantMessage`，二是这次工具执行的结果消息（写进 `currentContext.messages` 的那条 `result`，内容就是 `practice4.txt` 的一行 `P4-LJ-7Q2M`）。所以输入 token 从 42 变成 237，模型第二轮才有依据说出代号。

---

## 困难与解决

1. **全屏 TUI 把 `[P4]` 日志吃掉。** `packages/coding-agent/src/core/output-guard.ts` 的 `takeOverStdout()` 把 stdout 改道到 stderr，而交互界面默认 fullscreen（`tuiMode: "fullscreen"`，`interactive-mode.ts` 注释写明 fullscreen 用备用屏幕）—— 备用屏幕每次重绘都会把 stderr 写的内容盖掉，退出时屏幕恢复，日志也就不在了。解决：把 stderr 用 `cmd /c "... 2> p4-A.log"` 落到文件，会话结束用 `Get-Content -Encoding UTF8` 回放，顺序与实时输出一致。
2. **试过 `--tui-mode regular`（非全屏）想让日志直接混在界面里**，结果该渲染模式在当前终端出现重绘残影（重复的 `Working` 分隔线、被截断的半行），不利于截图，于是回到全屏 + 日志文件的做法。
3. **PowerShell 5.1 的 `2>` 会把 stderr 包成 ErrorRecord。** 直接 `node ... 2> p4-A.log` 写出来的文件里混着「所在位置 / CategoryInfo」，中文还因两次编码变成乱码。解决：用 `cmd /c` 承接重定向，读取时显式 `-Encoding UTF8`。
4. **截图被其它窗口遮挡。** 终端窗口被别的窗口盖住时截到的是别人的画面；截图前先把终端提到最前再抓。

---

## 附：命令清单

```powershell
# 1. 源码：packages/agent/src/agent-loop.ts 增加两行 console.error

# 2. 重新编译（退出码 0）
npm run build; $LASTEXITCODE

# 3. 启动编译产物
node .\packages\coding-agent\dist\cli.js

# 4. 两次会话（把 stderr 另存，便于按顺序核对）
cmd /c "node .\packages\coding-agent\dist\cli.js 2> p4-A.log"
cmd /c "node .\packages\coding-agent\dist\cli.js 2> p4-B.log"
Get-Content -Encoding UTF8 p4-A.log
Get-Content -Encoding UTF8 p4-B.log
```
