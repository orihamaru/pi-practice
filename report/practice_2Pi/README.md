# 实践课2：小组建仓与 Pi Agent 源码阅读

## 基本信息

- GitHub 登录名：orihamaru
- 小组 Organization：`sys-analysis-design-team`
- 小组仓库（任务一，组长完成）：https://github.com/sys-analysis-design-team/pi-hunnu-2026
- 本人 clone 地址（任务二实际操作）：`https://github.com/sys-analysis-design-team/pi-hunnu-2026.git`
- 本人个人作业仓库：https://github.com/orihamaru/pi-practice

## 任务二：下载课程仓库源码

### 1. 建立实验目录并下载源码

小组仓库由组长 fork 到 Organization（`sys-analysis-design-team/pi-hunnu-2026`，public，默认分支 `main`），仓库地址由组长在群里同步给全体成员。本人按文档要求在全英文路径下下载源码：

```powershell
cd D:\study\kaiyvanruanjian
git clone --branch main https://github.com/sys-analysis-design-team/pi-hunnu-2026.git
cd pi-hunnu-2026
```

说明：本机到 GitHub 的 HTTPS 传输不稳定，`schannel` 后端多次出现 `server closed abruptly (missing close_notify)`，完整克隆反复中断在 0 字节处。改用 OpenSSL 后端 + 浅克隆完成下载：

```powershell
git -c http.sslBackend=openssl clone --depth 1 --branch main https://github.com/sys-analysis-design-team/pi-hunnu-2026.git
cd pi-hunnu-2026
```

浅克隆只影响本地历史深度，不影响 `HEAD` 的真实性：克隆完成后 `HEAD` 与远端 `main` 完全一致（见下方 S1 中的完整提交编号），源码内容与构建所需的文件全部齐备。若之后需要完整提交历史，可在网络稳定时执行 `git -c http.sslBackend=openssl fetch --unshallow` 补全（本次因网络中断未能完成，不影响本报告的任何结论）。

### 2. 确认源码来源和版本

在仓库根目录执行文档要求的五条命令：

```powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

| 检查项 | 结果 |
| --- | --- |
| 当前目录 | `D:\study\kaiyvanruanjian\pi-hunnu-2026` |
| 远端地址 | `https://github.com/sys-analysis-design-team/pi-hunnu-2026.git`（fetch/push 一致，指向小组组织，不是个人账号） |
| 当前分支 | `main` |
| 提交编号 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 工作区状态 | `git status --short` 无输出，工作区干净 |

截图要求 S1（当前目录、远端地址、分支、提交编号）：仅打开 GitHub 网页不能证明源码已下载到本地，因此这里用终端里的实际 `git` 输出作为证据。

![S1 源码获取信息：当前目录、远端地址、分支与提交编号](images/s1-source-info.png)

后续所有安装和构建命令都在 `D:\study\kaiyvanruanjian\pi-hunnu-2026` 这个仓库根目录执行。

## 任务三：分析子模块功能与依赖关系

### 3.1 分析方法

本报告的所有结论都来自仓库中可核对的文本，不依赖包的简介式描述：

1. **构建顺序**：读根目录 `package.json` 的 `scripts.build`，它是一串串行的 `cd packages/<x> && npm run build`；
2. **构建行为与产物**：读每个子包的 `package.json` 的 `scripts.build`、`tsconfig.build.json`（`outDir`/`rootDir`/`include`），以及特殊包的构建脚本；
3. **内部依赖**：读每个子包 `package.json` 的 `dependencies` 里以 `@earendil-works/` 开头的项，`devDependencies` 单独标注、不混入运行时依赖；
4. **模块职责**：读各包 `README.md` 与 `src/` 目录结构、入口文件（各包 `main` 指向 `dist/index.js`）。

构建顺序（根 `package.json` 的 `build` 脚本，共 11 个包）：

`telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`

### 3.2 模块分析表

| 子文件夹 | 代码主要实现什么功能 | 本模块 build 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据文件或代码位置 |
| --- | --- | --- | --- | --- |
| telemetry | 供应商中立的遥测契约：`TelemetryContext` / `TelemetrySpan`、计数器与直方图等指标 schema、跨进程传播、内存参考实现 | `tsc -p tsconfig.build.json`，把 `src/**/*.ts` 编译到 `dist/`（ESM JS + `.d.ts`），入口 `dist/index.js` | 无 | `packages/telemetry/package.json`（build、main）、`tsconfig.build.json`、`README.md` |
| schema | JSON Schema 构建器与校验器：schema 编译成普通闭包，不使用 `eval`，支持 Draft 2020-12 / 7，错误以 JSON Pointer 报告 | `tsc -p tsconfig.build.json` → `dist/`；`src/formats/` 为可选 format 校验 | 无 | `packages/schema/package.json`、`tsconfig.build.json`、`README.md` |
| chord | 跨进程对象与插件热重载框架：对象类型契约（用 pi-schema 描述）、reference、document/derive/job、按 principal 隔离、reload | `tsc -p tsconfig.build.json` → `dist/`；`src/` 下含 `contracts`、`documents`、`jobs`、`link`、`store`、`sqlite`、`react`、`web` 等子模块 | `@earendil-works/pi-schema`、`@earendil-works/pi-telemetry` | `packages/chord/package.json` dependencies、`src/` 目录、`README.md` |
| tui | 终端 UI 框架：差分渲染、CSI 2026 同步输出、主屏/备用屏渲染器、鼠标与键盘滚动、括号粘贴 | `tsc -p tsconfig.build.json` → `dist/`；另有可选的 `build:native:win32/linux/darwin`，用 `native/*/build.*` 编译原生辅助模块 | 无（外部依赖 `marked`、`get-east-asian-width`） | `packages/tui/package.json`（build、build:native:*）、`src/components/`、`README.md` |
| codemode | 在 QuickJS（编译为 WebAssembly）沙箱里执行模型写的 JavaScript，唯一能力是调用注入的 tools，嵌套工具调用不进 LLM 上下文 | `tsc -p tsconfig.build.json` → `dist/`；`src/runtime/` 为沙箱实现 | 无（外部依赖 `quickjs-wasi`） | `packages/codemode/package.json`、`src/runtime/`、`README.md` |
| mcp | 独立实现的 Model Context Protocol 客户端：传输无关内核、stdio 与 Streamable HTTP 传输、OAuth、内存测试传输 | `tsc -p tsconfig.build.json` → `dist/` | 无（外部依赖 `cross-spawn`） | `packages/mcp/package.json`、`src/{transports,protocol,oauth,testing}`、`README.md` |
| ai | 统一 LLM API：按 provider 组织的模型集合、自动鉴权解析、token 与费用统计、上下文持久化与模型间交接 | `npm run generate-models`（`node catalog/generate.ts --strict` 生成 `src/providers/data` 模型目录数据）→ `check:model-data` → `tsc -p tsconfig.build.json` → 把 `src/providers/data` 复制到 `dist/providers`；产物 `dist/` + 模型数据 JSON + `dist/cli.js`（`pi-ai` 命令） | `@earendil-works/pi-schema`、`@earendil-works/pi-telemetry` | `packages/ai/package.json`（build、build:offline、bin）、`catalog/generate.ts`、`src/providers/`、`tsconfig.build.json` |
| durable | 可持久化的 agent harness：会话、模型回合、工具调用先落盘再展示，进程崩溃后可续跑；含 session/storage/tools/tool-search | `tsc -p tsconfig.build.json` → `dist/` | `@earendil-works/chord`、`@earendil-works/pi-ai`、`@earendil-works/pi-codemode`、`@earendil-works/pi-schema`、`@earendil-works/pi-telemetry` | `packages/durable/package.json` dependencies、`src/` 目录、`README.md` |
| env | Pi Durable 的远程执行环境：工具在远端（通常经 SSH）执行，Durable 侧保留存储与凭据；含 Rust daemon 与 `RemoteExecutionEnv` | `tsc -p tsconfig.build.json` → `dist/`；daemon 另有 `build:daemon`（`cargo build --manifest-path daemon/Cargo.toml --locked`），**不在** `npm run build` 链里 | `@earendil-works/chord`、`@earendil-works/pi-durable` | `packages/env/package.json`（build、build:daemon）、`daemon/Cargo.toml`、`src/remote-env.ts`、`README.md` |
| agent | 有状态 agent 核心（包名 `@earendil-works/pi-agent-core`）：带工具执行与事件流的状态机，供上层 CLI/服务复用 | `tsc -p tsconfig.build.json` → `dist/` | `@earendil-works/pi-ai`、`@earendil-works/pi-schema` | `packages/agent/package.json`（name、dependencies）、`README.md` |
| coding-agent | 面向用户的 CLI/TUI 应用（命令 `pi`）：组合 agent 循环、ai 模型访问、tui 渲染、mcp 客户端、codemode 沙箱，另含扩展、会话、导出等 | `build:unbundled`（`tsc -p tsconfig.build.json` → `dist/`，给 `dist/cli.js`、`dist/rpc-entry.js` 加可执行位，`copy-assets` 复制主题/资源/导出模板）→ `node ../../scripts/build-coding-agent-bundle.mjs` 用 esbuild 打包出 `dist/bundle/cli.js`（`bin.pi` 指向它） | `@earendil-works/pi-agent-core`、`@earendil-works/pi-ai`、`@earendil-works/pi-codemode`、`@earendil-works/pi-mcp`、`@earendil-works/pi-tui` | `packages/coding-agent/package.json`（build、build:unbundled、bin）、`scripts/build-coding-agent-bundle.mjs`、`src/{cli,core,modes,extensions}` |

说明：表中「直接依赖」只统计 `dependencies` 中的内部工作区包；`devDependencies`（如 `vitest`、`typescript`、`chalk`、`@types/*`）属于开发期依赖，不参与运行时依赖关系，因此在图里不画出。`coding-agent` 对 `@silvia-odwyer/photon-node`、`jiti` 等属于外部依赖或可选原生加速，同样不计入内部依赖。

### 3.3 模块层级与依赖关系图

箭头方向统一为「使用方 → 被依赖方」。图源见 [diagrams/module-deps.mmd](diagrams/module-deps.mmd)（Mermaid 源文件，可直接编辑）。

```mermaid
graph LR
    coding-agent --> agent
    coding-agent --> ai
    coding-agent --> tui
    coding-agent --> mcp
    coding-agent --> codemode

    agent --> ai
    agent --> schema

    durable --> chord
    durable --> ai
    durable --> codemode
    durable --> schema
    durable --> telemetry

    env --> durable
    env --> chord

    chord --> schema
    chord --> telemetry

    ai --> schema
    ai --> telemetry
```

层级划分依据（按「被依赖的深度」分层，而不是按目录顺序）：

| 层级 | 模块 | 划分依据 |
| --- | --- | --- |
| L0 基础契约与通用能力 | telemetry、schema、tui、codemode、mcp | `dependencies` 中没有任何内部工作区包，可独立构建与发布 |
| L1 通用组合层 | chord、ai | 只依赖 L0（chord: schema+telemetry；ai: schema+telemetry），向上提供「对象/插件运行时」与「模型访问」两类通用能力 |
| L2 运行时层 | agent、durable | 依赖 L0/L1：agent 只做回合循环与工具执行；durable 额外引入 chord 的文档状态与 codemode 沙箱，形成可持久化 harness |
| L3 远程执行层 | env | 依赖 durable 的 `ExecutionEnv` 抽象与 chord 的连接能力，把工具执行搬到远端 |
| L4 应用层 | coding-agent | 依赖 L2 的 agent、L1 的 ai、L0 的 tui/mcp/codemode，是唯一带 `bin` 的终端应用 |

### 3.4 三个问题的回答

**（1）根目录与子模块中的 `npm run build` 分别读取什么配置、执行什么工作？**

根目录的 `npm run build` 读取根 `package.json` 的 `scripts.build`，本身不编译任何 TypeScript，只按固定顺序依次进入 `packages/telemetry`、`schema`、`chord`、`tui`、`codemode`、`mcp`、`ai`、`durable`、`env`、`agent`、`coding-agent` 执行各自的 `npm run build`。它用的是 npm workspaces（根 `package.json` 的 `workspaces` 已把 `packages/*`、`apps/*` 及几个示例目录纳入），因此各包共享根 `node_modules` 与同一份 TypeScript 工具链。

子模块的 `npm run build` 读取自己的 `package.json` 与 `tsconfig.build.json`：`extends ../../tsconfig.base.json`，`outDir: ./dist`、`rootDir: ./src`、`include: ["src/**/*.ts"]`，所以大多数包的构建就是一次 `tsc`，把 `src` 编译成 `dist` 下的 ESM JS 与类型声明。三个包例外：

- `ai`：先 `node catalog/generate.ts --strict` 生成 `src/providers/data` 的模型目录数据（然后校验），再 `tsc`，最后把数据目录复制进 `dist/providers`；
- `coding-agent`：先 `tsc` 出未打包产物并补可执行位、复制主题/资源/导出模板，再用 `scripts/build-coding-agent-bundle.mjs`（esbuild）打成单文件 `dist/bundle/cli.js`；
- `tui` / `env` 还有 `build:native:*`、`build:daemon` 这类可选步骤，分别编译原生模块与 Rust daemon，但都不在根 `build` 链里。

**（2）构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？**

根 `build` 的顺序是对依赖图的**拓扑排序**：被依赖的包必须先产出 `dist/*.d.ts`，否则下游 `tsc` 解析 `@earendil-works/pi-schema` 之类的导入时会找不到类型。所以 `telemetry`、`schema` 排在最前（没有内部依赖），`chord`、`ai` 紧随其后（只依赖这两个），`durable`、`env`、`agent`、`coding-agent` 依次靠后。

但**相邻不等于依赖**：`tui` 与 `codemode` 相邻，两者之间没有任何依赖关系；`codemode` 与 `mcp` 相邻，也只是因为构建脚本把它们排在了一起。它们都是无内部依赖的 L0 包，只要排在用到它们的包（`durable`、`coding-agent`）之前即可，具体位置是作者按阅读习惯排的，不是依赖强制的。反过来，有依赖的包不一定相邻，例如 `coding-agent → ai` 之间隔着 `durable`、`env`、`agent`。所以判断依赖要看 `package.json` 的 `dependencies`，不能看构建脚本的先后位置。

**（3）选择一条涉及至少三个模块的依赖路径，说明这些模块如何分工。**

取 `coding-agent → agent（@earendil-works/pi-agent-core）→ ai（@earendil-works/pi-ai）→ schema（@earendil-works/pi-schema）` 这条四层路径：

- `schema`：最底层，提供 JSON Schema 构建能力与校验器。工具参数、消息结构这类跨包契约都用它描述，且编译成闭包校验、不依赖 `eval`，因此能在严格 CSP 下运行。
- `ai`：在 schema 之上做模型访问层，按 provider 组织模型列表、解析鉴权、处理流式响应、统计 token 与费用，并把上下文持久化以便中途换模型；它对外只暴露「请求一次模型」这类能力，不关心 UI。
- `agent`：在 ai 之上做有状态的回合循环：维护消息历史、把工具调用分派给具体工具、把事件（思考、工具开始/结束、文本增量）以事件流形式抛给上层；它依赖 schema 来定义工具入参与事件的形状。
- `coding-agent`：最上层应用，把 agent 的事件流接到 tui 渲染、把工具实现（读写文件、执行命令等）注册进 agent、用 mcp 连外部服务、用 codemode 跑沙箱脚本，最终提供 `pi` 命令与交互界面。

这条路径体现的分工是：**契约（schema）→ 模型访问（ai）→ 编排（agent）→ 呈现与集成（coding-agent）**，下层不反向依赖上层，所以任一层都可以被其他应用复用（例如 `durable` 直接复用 `ai` 与 `codemode` 而不需要 `coding-agent`）。
