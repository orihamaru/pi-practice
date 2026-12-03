# 实践课3（Pi03）：Pi Agent 源码获取、依赖安装与本地编译

本报告对应作业文档《03-Pi-Agent-source-build》。目标是在本机建立 Pi Agent 的本地源码开发环境：源码在哪里、依赖装在哪里、构建执行了什么、正在运行哪个版本。

**仓库与版本：** 使用第二次实践作业在小组组织内 fork 的仓库。

| 项目 | 实际值 |
| --- | --- |
| 工作目录 | `D:\study\kaiyvanruanjian\pi-hunnu-2026`（全英文路径） |
| origin | `https://github.com/sys-analysis-design-team/pi-hunnu-2026.git` |
| 分支 | `main` |
| 提交编号 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 源码版本 | `@earendil-works/pi-coding-agent` 1.5.2（见 `packages/coding-agent/package.json`） |
| 运行环境 | Node.js v24.18.0、npm 11.16.0、git 2.55.0.windows.2 |

---

## 任务一 实验准备：检查和安装开发工具

在 PowerShell 中逐条执行 `node --version`、`npm --version`、`git --version`：

```text
PS D:\study\kaiyvanruanjian> node --version
v24.18.0
PS D:\study\kaiyvanruanjian> npm --version
11.16.0
PS D:\study\kaiyvanruanjian> git --version
git version 2.55.0.windows.2
```

![S1 环境版本](images/s1-env.png)

*S1：Node.js v24.18.0、npm 11.16.0、Git 2.55.0.windows.2。*

本机已是 Node.js 24 LTS，满足根项目 `engines.node` 的 `>=22.19.0`，也满足旧分支 `@earendil-works/gondolin@0.12.0` 要求的 `>=23.6.0`（该依赖是触发 EBADENGINE 的原因）。因此本次**没有**执行安装步骤，也没有使用 fnm 切换版本，`npm` 用的是 Node.js 官方安装包自带的版本。

---

## 任务二 下载课程仓库源码（复用第二次实践）

第二次实践（Pi02）已在组长 fork 后的小组组织仓库上完成 clone，本次直接复用同一份工作副本，没有重复下载：

```text
PS D:\study\kaiyvanruanjian\pi-hunnu-2026> git remote -v
origin  https://github.com/sys-analysis-design-team/pi-hunnu-2026.git (fetch)
origin  https://github.com/sys-analysis-design-team/pi-hunnu-2026.git (push)
PS D:\study\kaiyvanruanjian\pi-hunnu-2026> git branch --show-current
main
PS D:\study\kaiyvanruanjian\pi-hunnu-2026> git rev-parse HEAD
c3cc91632d0a1950fb122605b190233f2aa0006e
```

**S2 截图**与 Pi02 的 S1 是同一张图（当前目录、远端地址、分支、提交编号），见 [../practice_2Pi/images/s1-source-info.png](../practice_2Pi/images/s1-source-info.png)，对应报告 [../practice_2Pi/README.md](../practice_2Pi/README.md)。本轮开始时 `git status --short` 为空，工作区干净，`node_modules` 尚未生成。

---

## 任务三 阅读配置，确认安装与编译的依据

打开仓库根目录后逐项核对：

| 文件或目录 | 实际内容 |
| --- | --- |
| `README.md` 的 `Development` | `npm install --ignore-scripts`、`npm run build`、`npm run build:offline`、`npm run check`、`./test.sh`、`./pi-test.sh` |
| 根 `package.json` | `engines.node >=22.19.0`；`workspaces` 为 `packages/*`、`apps/*` 及 4 个示例目录；`scripts.build` 是 11 段 `cd … && npm run build`；`devDependencies` 含 `typescript 7.0.2`、`esbuild 0.28.2`、`@biomejs/biome 2.3.5` |
| `package-lock.json` | 锁定整棵依赖树的版本与依赖关系（约 1.6 万行） |
| `packages/` | 12 个子包：telemetry、schema、chord、tui、codemode、mcp、ai、durable、env、agent、coding-agent、evals；另有 `apps/` 下的 p2、p2-mac、p3 |
| `packages/coding-agent/package.json` | `bin.pi` 指向 `dist/bundle/cli.js`；`scripts.build` = `build:unbundled`（`tsc -p tsconfig.build.json` + 拷贝资源）+ `node ../../scripts/build-coding-agent-bundle.mjs`（esbuild 打包） |

用 npm 直接读取实际生效的值（避免手抄出错）：

```text
PS D:\study\kaiyvanruanjian\pi-hunnu-2026> npm pkg get engines scripts.build
{
  "engines": {
    "node": ">=22.19.0"
  },
  "scripts.build": "cd packages/telemetry && npm run build && cd ../schema && npm run build && … && cd ../coding-agent && npm run build"
}
```

![S3 engines 与 scripts.build](images/s3-config.png)

*S3：`engines.node` 与 `scripts.build` 的定义（输出较长，`scripts.build` 一行在控制台折行显示）。*

**问题一：Node.js 版本要求在哪里？**

在根 `package.json` 的 `engines` 字段：`"node": ">=22.19.0"`。各子包（例如 `packages/coding-agent/package.json`）也各自声明了同一下限。npm 安装时会读这个字段校验当前 Node，不满足就给出 `EBADENGINE` 警告。

**问题二：`npm run build` 实际从哪里读取命令？**

不是 npm 内置的固定流程。npm 只在当前目录找 `package.json`，读出 `scripts.build` 这一项，把整条 `cd packages/telemetry && npm run build && cd ../schema && …` 交给 shell 执行；`&&` 表示前一步返回 0 才继续。每进入一个子包，又由那个子包的 `npm run build` 去读它自己的 `package.json`。真正的编译动作分散在 11 个子包里，主要是 `tsc -p tsconfig.build.json`（类型擦除后的产物）与最后一步的 esbuild 打包。

---

## 任务四 安装项目依赖

在仓库根目录执行（必须从根目录装，因为依赖由 npm workspaces 统一管理，各子包不单独建锁文件）：

```text
PS D:\study\kaiyvanruanjian\pi-hunnu-2026> npm install --ignore-scripts
npm warn Unknown project config "min-release-age-exclude". This will stop working in the next major version of npm.
npm warn deprecated prebuild-install@7.1.3: No longer maintained. Please contact the author of the relevant native addon; alternatives are available.
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead

added 326 packages, and audited 356 packages in 37s

57 packages are looking for funding
  run `npm fund` for details

6 vulnerabilities (5 high, 1 critical)

To address all issues (including breaking changes), run:
  npm audit fix --force

Run `npm audit` for details.
0
```

![S4 安装输出](images/s4-install.png)

*S4：安装结束的输出，退出码 0；上方三条 npm warn、下方审计结果。*

这条命令做的事：

- 按 `package.json` 与 `package-lock.json` 解析、下载依赖，锁文件与声明一致时用锁定版本；
- 生成根目录 `node_modules`，并把 `packages/*`、`apps/*` 中的本地包以工作区链接方式关联（所以各子包能 `import "@earendil-works/pi-ai"`）；
- 装上编译器与打包工具（typescript、esbuild、biome）；
- `--ignore-scripts` 跳过安装阶段的生命周期脚本（`postinstall`、`prepare` 等），**不影响**后面主动执行的 `npm run build`。命令没有 `-g`，装的是当前项目依赖，不会替换全局 `pi` 命令。

三类输出要分开看：

- `Unknown project config "min-release-age-exclude"`：仓库 `.npmrc` 里有一项当前 npm 11.16 还不支持的配置，只是警告；
- `deprecated`：两个上游包已弃用，属提示，不影响本次安装；
- `6 vulnerabilities (5 high, 1 critical)`：本次依赖树的审计结果，只统计已知漏洞，与"构建是否成功"无关。按作业要求**不执行** `npm audit fix --force`，它会改写锁定版本，破坏课程使用的依赖组合。

---

## 任务五 本地编译与构建产物验证

```text
PS D:\study\kaiyvanruanjian\pi-hunnu-2026> npm run build; $LASTEXITCODE
…（依次进入 telemetry、schema、chord、tui、codemode、mcp 各包）
> @earendil-works/pi-ai@1.5.2 generate-models
> node catalog/generate.ts --strict
Fetching models.dev catalog...
Fetching models.dev decision models...
Fetching NVIDIA NIM models...
Fetching OpenRouter models...
…（继续 durable、env、agent，最后进入 coding-agent）
> @earendil-works/pi-coding-agent@1.5.2 copy-assets
> node ../../scripts/package-files.mjs copy "src/modes/interactive/theme/*.json" … 

Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
0
PS D:\study\kaiyvanruanjian\pi-hunnu-2026> Test-Path .\packages\coding-agent\dist\bundle\cli.js
True
PS D:\study\kaiyvanruanjian\pi-hunnu-2026> node .\packages\coding-agent\dist\bundle\cli.js --version
1.5.2
```

![S5 构建结束与产物验证](images/s5-build.png)

*S5：构建最后一段输出（`Built … (84 files, 9.4 MiB)`）、退出码 0、`Test-Path` 返回 `True`、用本地路径运行得到的版本号 1.5.2。*

要点：

- 首次构建需要联网获取**模型目录数据**（日志里的 `Fetching models.dev catalog` / `NVIDIA NIM` / `OpenRouter`），这是 `packages/ai` 的 `generate-models` 在拉模型清单与能力配置，**不是下载大模型权重**。本地客户端构建与模型推理服务是两件事。
- 中间出现的大量 `npm warn Unknown project config` 来自 `.npmrc`，不是错误；只有末尾退出码与产物存在才能判定整棵树构建成功。任一个子包失败，`&&` 链就会中断，后面的包不会执行，`dist/bundle/cli.js` 也不会更新。
- 之后若模型目录数据仍然有效，可用 `npm run build:offline` 重新编译而不联网；它不能替代首次安装或首次数据初始化。

---

## 任务六 启动本地源码版本并完成一次会话

### 1. 验证源码入口

```text
PS D:\study\kaiyvanruanjian\pi-hunnu-2026> .\pi-test.bat --version
1.5.2
```

![S6a 源码入口版本](images/s6a-source-version.png)

*S6a：`.\pi-test.bat --version` 输出 1.5.2。*

`pi-test.bat` 名字里有 test，但它是"用源码跑 Pi"的入口，不是测试套件。它调用 `pi-test.ps1`，后者执行：

```text
node --import <仓库>/packages/coding-agent/src/experimental/source-resolver.ts <仓库>/packages/coding-agent/src/cli.ts
```

也就是由 Node.js 直接加载 TypeScript 源码（source-resolver 负责解析源码里的相对导入），**不经过 `dist/`**。

### 2. 启动交互界面

```text
PS D:\study\kaiyvanruanjian\pi-hunnu-2026> .\pi-test.bat
```

![S6b 源码版 TUI 启动](images/s6b-source-tui.png)

*S6b：本地源码版启动后的界面——`[Context] AGENTS.md`、`[Skills]`、`[Prompts]`、`[Extensions]` 都是本仓库 `.pi/` 下的资源；底部显示工作目录 `D:\study\kaiyvanruanjian\pi-hunnu-2026 (main)` 与模型 `deepseek-v4-pro`。*

### 3. 发送提示词并确认收到回复

输入（用剪贴板粘贴，避免中文输入法干扰）：

```text
请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。
```

![S6c 提问与模型回复](images/s6c-source-reply.png)

*S6c：自己的提示词、模型的思考摘要、实际回复（"源码是人类可读、用于编写和维护程序逻辑的文本，编译产物是经过编译/构建生成的机器可执行或可部署的二进制/打包文件，不能直接阅读或修改。"）以及本次调用的 token 统计。*

模型能回复说明账户与网络正常。若模型调用失败，仍应把"本地程序启动成功"和"模型调用失败"分开记录：后者不是编译失败。

**问题一：本次如何确保运行的是本地源码？**

1. 用仓库根目录的 `.\pi-test.bat`，而不是直接输入 `pi`（后者会启动第一次实践课安装的全局版本）。
2. `--version` 输出 1.5.2，与 `packages/coding-agent/package.json` 的 `version` 一致；本机全局安装的版本是 1.6.0，TUI 右上还提示 1.7.0 可用，三个版本号可互相区分。
3. 启动后 `[Context]`/`[Skills]`/`[Extensions]` 列出的正是本仓库 `.pi/` 下的资源，底部状态栏显示当前目录与分支。
4. 源码入口直接执行 `src/cli.ts`，本次没有向 `dist/` 里写过任何文件也不影响它运行。

**问题二：源码入口与 `dist/bundle/cli.js` 入口分别适合什么场景？**

| 入口 | 命令 | 适合场景 |
| --- | --- | --- |
| 源码入口 | `.\pi-test.bat` / `src/cli.ts` | 开发与阅读：改 `src` 立即生效，不需要重新构建；加日志、试扩展、跟调用链。代价是启动要现场解析 TypeScript，稍慢 |
| 构建产物 | `node .\packages\coding-agent\dist\bundle\cli.js` | 验证构建结果、发布与被其他程序调用：`bin.pi` 就指向它，体积固定（84 文件 9.4 MiB），启动快；改源码后必须重新 `npm run build` 才会更新，直接改 `dist` 会在下次构建被覆盖 |

---

## 困难与解决

1. **中文提示词打不进 Pi。** 直接在控制台敲中文，输入法把命令字符转成了候选词，命令行里出现乱码（`常德pi-hunnu-…`），回车也不生效。解决：先把命令/提示词放进剪贴板，进 Pi 后用 Ctrl+V 粘贴，输入法不参与，中文与引号都保持原样。
2. **每条 npm 命令都打印 `Unknown project config "min-release-age-exclude"`。** 仓库 `.npmrc` 里的这一项 npm 11.16 尚未支持。解决：确认它是警告、退出码仍为 0，因此不改 `.npmrc`（它是课程仓库文件，改了会混进提交）。
3. **安装报 6 个漏洞（5 high / 1 critical）。** 先用 `npm audit` 看来源，确认来自依赖树而非本次脚本；按作业要求不执行 `npm audit fix --force`，避免锁定版本被改。
4. **首次构建必须联网。** `packages/ai` 的 `generate-models` 会去 models.dev、NVIDIA NIM、OpenRouter 拉模型目录，断网就会在构建中途失败。解决：保持网络完成首次构建；之后再构建用 `npm run build:offline` 复用已有数据。
5. **源码版本比全局版旧，容易误判。** 本地源码 1.5.2，全局安装 1.6.0，TUI 又提示 1.7.0。解决：一律用 `--version` 对照 `packages/coding-agent/package.json`，不以界面提示为准。

---

## 附：源码、依赖与产物的位置

| 位置 | 作用 | 是否手改 |
| --- | --- | --- |
| `packages/*/src` | 源码 | 改这里 |
| `packages/*/dist` | 构建产物（`dist/bundle/cli.js` 为打包后的 CLI） | 不改，重新构建覆盖 |
| 根 `node_modules` | 全部依赖 + 工作区本地包链接 | 不改，由 `npm install` 管理 |
| `package-lock.json` | 锁定依赖版本 | 不手改 |
| `~/.pi/agent` | 用户级配置与凭据（本地源码版与全局版共用） | 仅登录时由 Pi 写入 |

## 截图清单

| 编号 | 文件 | 内容 |
| --- | --- | --- |
| S1 | [images/s1-env.png](images/s1-env.png) | Node.js / npm / Git 版本 |
| S2 | [../practice_2Pi/images/s1-source-info.png](../practice_2Pi/images/s1-source-info.png) | 复用 Pi02：目录、远端、分支、提交编号 |
| S3 | [images/s3-config.png](images/s3-config.png) | `engines.node` 与 `scripts.build` |
| S4 | [images/s4-install.png](images/s4-install.png) | `npm install --ignore-scripts` 结束输出与退出码 |
| S5 | [images/s5-build.png](images/s5-build.png) | 构建结束、退出码 0、产物存在、版本号 |
| S6 | [images/s6a-source-version.png](images/s6a-source-version.png)、[images/s6b-source-tui.png](images/s6b-source-tui.png)、[images/s6c-source-reply.png](images/s6c-source-reply.png) | 源码入口版本、TUI 启动、提示词与模型回复 |
