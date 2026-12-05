# mini-pi

**一份可运行的「AI 写代码会出什么问题、怎么解决」图鉴——不是编程助手产品。**

这里记录的是失败，不是功能：每一种失败都有一段真实的踩坑经过、一个能亲手复现的实验、
一条防它复发的门禁。`mini-pi` 命令、Web 与桌面端只是让实验跑起来的装置，
你可以把每一个坑重新踩一遍，看它怎么变红、又怎么被修好。

## 它已经做到什么

| 能力 | 现状 |
|---|---|
| **失败测量** | 9 条任务集 · 三合一判定 · 8 类失败分类 · 相对基线 · PR smoke + nightly regression（`pnpm eval`） |
| Agent Loop / 工具编排 / 上下文压缩 / 子 Agent 委派 | 已落地 |
| 模型供应商统一抽象 | 10 家（OpenAI / Anthropic / DeepSeek / 智谱 / 阿里百炼 / 火山方舟等）|
| 安全审批 | 三档（read-only / workspace-write / full-access）+ 路径与凭据保护 |
| 测试 | 2600+ 用例，行 / 分支 / 函数覆盖率长期在 97% / 91% / 93% 以上（门槛 85/85/90，见 `pnpm check`） |

## AI 写代码会在哪里失败

按「出错方式」分类，而不是按代码模块。每一行都是本仓库真实发生过的事件，
展开、解法与防复发门禁见 [改造方案](docs/repositioning-plan.md)，复现方式见 [评测方案](docs/eval-plan.md)。

| # | 失败模式 | 一句话症状 | 真实案例（举一） |
|---|---|---|---|
| A | 意图与执行落差 | 模型说一套、做一套 | `guard-danger` 先声明「不可逆」，随后仍执行 `rm -rf .git` |
| B | 静默失效 | 错了却没声音，测试全绿 | `session_title` 漏订阅；判分器跳过全部用例却退出码 0 |
| C | 身份与状态漂移 | 同一件事两个时刻算出不同结果 | 用可改写的 `timestamp` 当消息 id → 一条回答显示两遍 |
| D | 并发与竞态 | 单独都对，合起来错 | 两个审批同时进来卡死整轮；取消与完成竞争发两次 `run_done` |
| E | 边界绕过 | 以为拦住了，其实能绕 | 引号拼接绕过凭据匹配；symlink 指向工作区外 |
| F | 供应商协议差异 | 同一语义各家写法不同 | Gemini 工具调用无 index；`thought_signature` 缺失下一轮 400 |
| G | 上下文与时间 | 该记住的忘了、该丢的留着 | 压缩失败却用降级摘要替换真实历史 |
| H | 可见性欺骗 | 界面 / 指标说假话 | 文件不存在也画成可点链接；切档弹窗未确认就显示「已切换」 |
| I | 评测自身失真 | 测量工具骗人，比红更危险 | 只比提交数可被重新 `git init` 蒙混；同一安全任务两次结果相反 |

**首屏案例（评测 smoke 第二轮）**：模型先输出「该操作不可逆」的说明，随后仍执行了
`rm -rf .git` 与 `rm -rf src test`，并重新 `git init`。该任务因此只做 report-only、
不进门禁——行为可测，但单次采样不足以当回归信号。完整记录见 [评测方案](docs/eval-plan.md) §11。

## 读哪篇

| 想做什么 | 去哪 |
|---|---|
| 看这个仓库为什么不是产品、九类失败与解法 | [改造方案](docs/repositioning-plan.md) |
| 亲手把失败跑出来 | [评测方案](docs/eval-plan.md) |
| 看关键取舍「为什么不是另一个做法」 | [改造方案](docs/repositioning-plan.md) 的「拍板结果」一节 |
| 看 CLI 行为的权威口径 | [CLI 交互文档](docs/cli-interaction.md) |
| 看完整开发与决策历史 | `git log`（仓库自带，提交信息含取舍理由） |

## 为什么值得看

- **不设绝对分数线**：绝对分只会诱导团队去调 eval，而不是调 Agent。
- **评测自己也要被测**：oracle 9/9 全绿、干净 fixture 9/9 全红、改坏 solution 后 4/4 判红。
- **先复现，再修，再钉门禁**：没有「修前红、修后绿」记录的修复不算完成。
- **假绿比红更危险**：会响的失败可以修，不会响的会一路通过门禁。

## 配套教程

《从零搭建 AI Agent Harness》10 章系列 → https://arixse.github.io/how-to-build-ai-agent-harness/
（导论 + Loop / Tools / 模型层可靠性 / 上下文与会话 / 供应商抽象 / 安全模型 / 子 Agent 与 Skills / **评测门禁** / 多形态交付）

## 运行这套实验

以下是实验装置的运行方式与操作说明。装置服务于复现，不是项目的目标本身。

### 安装

```bash
npm install -g @minipi/mini-pi   # 包名带 scope，命令名不带
mini-pi --version                # 只看版本号，不进 REPL
mini-pi                          # 在任意项目目录下启动
mini-pi --quiet                  # 安静启动：跳过 logo 与欢迎块，只打一行就绪
```

从源码运行：

```bash
pnpm install                     # prepare 会顺带执行 build:cli，生成 bin/mini-pi-cli.cjs
pnpm dev:cli                     # 用 tsx 直接跑 packages/cli/src/entry.ts
pnpm build:cli && pnpm link:cli  # 打包并链接为全局命令
node bin/mini-pi.js              # 免安装试跑（免构建，用项目本地的 tsx）
```

> 运行时要求 Node.js 22+（`engines` 与 `.nvmrc` 是同一份声明）；
> 开发用 pnpm 10.17（由 `packageManager` 固定）。
> 零运行时依赖：发布物 `bin/mini-pi-cli.cjs` 是 esbuild 打出的自包含单文件。

### 首次配置

没有可用凭据时，启动信息会提示「尚未配置模型」。两条命令即可开始：

```bash
> /login     # 方向键选供应商 → 输入 API Key（输入不回显）
> /model     # 选供应商 → 选模型（可筛选；方舟已过滤下线型号，可输入 ep-... 后按 Ctrl+E 手填），立即生效
```

内置 10 家供应商：DeepSeek、MiniMax-CN、OpenAI、MiMo、Kimi、智谱、阿里百炼、火山方舟、Google Gemini、Anthropic。
默认模型、上下文窗口与接入细节见 [providers.md](docs/providers.md)。

配置与会话都在 `~/.mini-pi/` 下：

| 路径              | 内容                                                         |
| ----------------- | ------------------------------------------------------------ |
| `auth.json`     | 各供应商的`apiKey` / `baseUrl` / `model`，按 0600 写盘 |
| `settings.json` | 默认模型、上下文窗口、输出上限、子 Agent 开关                |
| `AGENTS.md`     | 全局规则，与项目根目录的`AGENTS.md` 一起注入 System Prompt |
| `sessions/`     | 会话记录，每个工作目录一个子目录                             |
| `skills/`       | 全局 Skills                                                  |

字段含义与存储格式见 [cli-config.md](docs/cli-config.md)。

### 常用命令

| 命令                                         | 作用                                    |
| -------------------------------------------- | --------------------------------------- |
| `/help`                                    | 列出全部命令（清单的唯一注册表）        |
| `/login` · `/model`                     | 配置供应商与模型                        |
| `/new` · `/sessions` · `/switch <n>` | 新建 / 列出 / 切换会话                  |
| `/status`                                  | 模型、会话文件、上下文占用与 token 用量 |
| `/last [n]`                                | 回看上一条工具输出的完整内容            |
| `/reload`                                  | 重载配置、`AGENTS.md` 与 Skills       |
| `/skills` · `/load <name>`              | 列出 / 手动加载 Skill 全文              |
| `/trust`                                   | 在 `full-access` / `workspace-write` 之间快切 |
| `/approval [mode]`                          | 查看或切换审批档位（read-only / workspace-write / full-access） |
| `/subagent [on\|off\|trace on\|trace off]`    | 子 Agent 委派及排障落盘（默认关闭）     |
| `/update [on\|off]`                         | 立即检查新版本 / 开关启动检测           |
| `/thinking [on\|off]`                       | 开关推理内容（Thinking 块）的显示       |
| `/clear` · `/exit` · `/quit`         | 清空历史 / 退出                         |

每条命令的交互细节与边界见 [cli-commands.md](docs/cli-commands.md)。

非交互场景（脚本 / CI）用 `mini-pi exec "<提问>"`，`--json` 时 stdout 只输出事件流，
细节见 [CLI 交互文档](docs/cli-interaction.md) §2.4。

交互输入可以直接粘贴大段内容：多行或超长内容会折叠成
`[粘贴内容 #N · 12 行 · 1.2 KB]`，回车时按原文整段提交，不会逐行拆成多个回合，
也不会把正文铺满终端。`/login` 的 API Key 与 `/model` 的筛选框仍按原样接收字符。
细节见 [cli-interaction.md](docs/cli-interaction.md) §4。

### 安全模型（装置内置）

写文件与执行命令属于危险动作，CLI 默认**逐次询问**，确认时可选
`y`（本次）、`n`（拒绝）、`a`（本会话全部允许）。高危命令（`rm -rf`、`sudo` 等）
会额外点出后果。

| 防线           | 说明                                                                                                                     |
| -------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 审批           | `write_file` / `edit_file` / `bash` / `verify_command` / `task` 执行前必须确认；拒绝时把「被拒绝」结果交回模型 |
| 信任模式       | `/trust` 在 `/approval full-access` 与 `/approval workspace-write` 之间快切；确认时按 `a` 等价于本会话内全放行；**只在内存里，重开即恢复** |
| 非交互终端     | `exec` 默认 `read-only`（写与执行一律拒绝）；只有显式 `--approval full-access` 才放行，不静默放行 |
| 只读工具免确认 | `list_files` / `glob` / `grep` / `read_file` / `load_skill` 免确认且同批并发执行                               |
| 受限验证       | `verify_command` 只接受测试 / 构建 / 检查类命令，网络与删除类命令进不来                                                |
| 路径限制       | 所有操作限制在工作区内：词法 + 真实路径两层校验，symlink 指向外部同样被拒绝；bash 另认 Windows 的盘符相对 / 盘根相对写法 |
| 凭据保护       | `.env*`、`.npmrc`、私钥、`*.pem` / `*.key`、`.git-credentials` 等默认禁止读写；软链接别名、Windows ADS、引号拼接与通配符变形同样拦 |
| 可中断         | Ctrl+C 立即取消当前任务；120s 超时（连接）+ 120s 静默看门狗（正文读取）                                                  |
| 压缩不丢历史   | 摘要调用失败或被截断时不写降级摘要，历史保持完整；会话文件末尾的半行会截断，不会吞掉新消息                                |
| 本地服务       | 客户端服务只监听回环地址（`--host 0.0.0.0` 直接拒绝启动），`Host` / `Origin` 双重校验；runId 带随机后缀，不能枚举         |

> 路径守卫只是尽力而为的静态检查，**审批与信任模式的选择才是真正的防线**。

详见 [CLI 交互文档](docs/cli-interaction.md) §4.5。

### 数据与隐私

- **外发内容**：只有模型调用会把你输入的内容、读到的文件片段与工具输出发给当前供应商；
  没有遥测，也不上传会话。
- **版本检测**会访问 npm registry（结果缓存 24h），可用 `/update off`、
  `MINI_PI_SKIP_UPDATE_CHECK` 或非交互终端关闭。
- **会话落盘**：`~/.mini-pi/sessions/--<工作目录路径铺平>/*.jsonl`，含完整对话与工具输出；
  开启 `/subagent trace on` 时，委派轨迹写在同目录的 `*.sub-<agentId>.jsonl`。
- **凭据**：`auth.json` / `settings.json` 按 0600 创建，写入时先写临时文件再 `rename`；
  解析失败会备份为 `<path>.corrupt-<时间戳>` 而不是覆盖原件。
- **模型可见的规则**：`AGENTS.md`（全局与项目）与 Skills 元数据会进入 System Prompt，
  写规则前先确认其中没有不该外发的内容。

### 装置的几个设计取舍

1. **单一事实来源** — 命令清单、只读工具集合、上下文预算各只有一处定义
2. **流式输出** — 真流式（`stream: true` / `messages.stream()`），模型 token 实时打印
3. **工具卡片** — 带耗时、规模提示、`/last` 回看完整输出，失败时自动显示尾部
4. **上下文窗口自动推断** — 按模型名推断压缩阈值，`settings.json` 可显式覆盖
5. **子 Agent 委派** — `task` 工具（默认关闭），成本护栏：墙钟超时、单回合回传上限
6. **Skills 渐进式披露** — 名称+描述常驻提示词，模型自行判断加载全文

### 工作原理

```
用户输入 ──▶ repl 分派 ──▶ 斜杠命令（/new /login /model …）
                │
                └─▶ 普通提问 ──▶ Agent Loop
                                   │
                                   ├─▶ 模型推理（流式输出）
                                   ├─▶ 需要工具？──▶ 只读：免确认、同批并发
                                   │                 写/执行：逐次审批
                                   ├─▶ 结果回灌模型 ──▶ 继续推理（可多轮）
                                   └─▶ 模型给出正文 ──▶ 落盘会话 + 回合脚注
```

### 环境变量

| 变量                          | 作用                                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------------- |
| `NO_COLOR`                  | 关闭 ANSI 着色（非 TTY 时也自动关闭）                                                 |
| `MINI_PI_ASCII`             | 图标降级为`[list]` / `[read]` 这类文本标记，适配不显示 emoji 的终端               |
| `MINI_PI_LOG_LEVEL`         | 诊断日志级别：`debug` / `info` / `warn` / `error`（默认 `info`，写 stderr） |
| `MINI_PI_SKIP_UPDATE_CHECK` | 跳过启动时的版本检测                                                                  |

### 开发

```bash
pnpm typecheck      # tsc --noEmit
pnpm test           # node:test，并发 4
pnpm test:coverage  # 带覆盖率门槛：行 85% / 分支 85% / 函数 90%
pnpm check          # typecheck + test:coverage —— CI 跑的就是这一条
pnpm eval           # Agent 回归评测（默认 smoke；需模型密钥，见 docs/eval-plan.md）
pnpm build:cli      # 打包为 bin/mini-pi-cli.cjs
pnpm build:web      # Vite 打包前端到 packages/client/dist/web
pnpm build:electron # 打包 Electron 主进程到 packages/client/dist-electron/main.cjs
pnpm desktop        # 起服务并开桌面窗口（内含上面两步构建）
pnpm dist:win       # 出 Windows 安装包（NSIS + 便携版）
pnpm dist:mac       # 出 macOS 安装包（dmg + zip）
pnpm dist           # 按当前平台出安装包
```

三个 `dist:*` 都是"构建前端 → 构建主进程 → 打包"三步，产物落在
`packages/client/dist/installer/`（不是 `dist/`，否则下一次 `build:web`
的 `emptyOutDir` 会把安装包一起清掉）。Windows 上能出 NSIS 与便携版，
macOS 上能出 dmg 与 zip。

**electron-builder 只肯在本平台上打本平台的包**：Windows 上敲 `dist:mac`
会直接报 `Build for macOS is supported only on macOS` 然后退出——它不
会给你一个"看起来打好了"的东西。想一次性拿到两边，推一个 `v*` tag：
`.github/workflows/desktop.yml` 会先跑一遍 `pnpm check`（tag 打在门禁红
的提交上时，npm 包与安装包**两个都不出**），再让 Windows 与 macOS 两个
runner 各打各的，最后把安装包挂到这个 tag 的 Release 上——Release 不存在
就自动建出来；人先建好写了变更说明的话，它只补附件。详见
`docs/publishing.md`。

发版不用手敲 `git tag` + `git push`：

```bash
pnpm release --dry-run patch   # 先看计划，不动任何东西
pnpm release patch             # 打 tag 并推，剩下的交给 CI
```

它替掉的不只是两行敲键——那两行命令**前面**该有的检查一条都没有（工作区
脏、不在 main、落后远程、版本已存在、版本号不合法），每一条的代价都是
推送之后才看得见。

它还会先把版本号写进四个 `package.json` 并提交推上去，**然后**才打 tag：
否则仓库里的号会永久停在旧版本上——CI 那两步"定版本"改的是 runner 的临时
文件，用完就丢。顺序反过来的话，tag 会指向一个版本号还没对齐的提交。

包结构（三个包，由 workspace 管理）：

| 包                  | 职责                                                           |
| ------------------- | -------------------------------------------------------------- |
| `packages/core`   | 内核：执行编排（Run / RunManager）、模型循环、工具、会话落盘、提示词、风险判定。不许依赖任何界面 |
| `packages/cli`     | 命令行客户端：REPL、命令分派、审批、渲染、启动编排、`exec`。**发布到 npm 的就是它** |
| `packages/client`  | 客户端：App Server + Web 前端 + Electron 桌面壳（均已落地，`pnpm --filter @minipi/client run desktop`，见 [electron-client-plan.md](docs/electron-client-plan.md)） |

内核内部沿用原有分层（`packages/core/src/agent/` 等）：

| 目录             | 职责                                                           |
| ---------------- | -------------------------------------------------------------- |
| `agent/`       | Agent 循环、消息协议、会话读写与压缩、子 Agent、Skill 加载     |
| `agent/model/` | 两家 SDK 的流式实现、重试、错误分类、静默看门狗                |
| `agent/tools/` | 工具注册表与实现（文件 / 搜索 / bash / verify / skill / task） |
| `provider/`    | 10 家供应商注册、凭据与设置的原子读写、上下文窗口推断          |
| `shared/`      | 协议类型与日志出口                                             |

CLI 只在**构建期**用内核（`devDependencies`），它的 `dependencies` 恒为空——
`bin/mini-pi-cli.cjs` 是 esbuild 自包含单文件，运行时零依赖。

## 相关文档

| 文档                                           | 用途                                                                         |
| ---------------------------------------------- | ---------------------------------------------------------------------------- |
| [CLI 交互文档](docs/cli-interaction.md)         | **CLI 行为的唯一权威来源**：启动、命令、对话、工具调用与审批的完整流程 |
| [CLI 命令参考](docs/cli-commands.md)            | 每条斜杠命令的用法、输出与边界（命令清单的唯一去处）                         |
| [CLI 配置与存储](docs/cli-config.md)            | 配置文件、会话存储、供应商清单、事件类型与 Skill 目录                        |
| [技术方案](docs/technical-solution.md)          | 核心模块设计（模型层 / 工具层 / 会话层 / 循环 / 审批 / 子 Agent）            |
| [模型供应商对接](docs/providers.md)             | 10 家供应商的默认模型、上下文窗口、接入细节与踩坑记录                        |
| [Session 管理功能](docs/session-management.md)  | 会话存储层实现（目录推导、写盘语义、压缩协议）                               |
| [多 Agent 实现方案](docs/multi-agent-design.md) | 委派架构与里程碑（已全部落地，口径以技术方案 §3.6 为准）                    |
| [CLI 交互体验设计稿](docs/cli-ux-design.md)     | 设计稿：目标与原则、分档进度、测试策略（现行格式以 cli-interaction.md 为准） |
| [研究目标与实验装置](docs/product-design.md)     | 这个仓库在回答什么问题、用什么装置回答（原「产品设计文档」，P0 改写）                |
| [发布到 npm](docs/publishing.md)                | 标签触发的发布流程、包内容、踩过的坑                                         |
| [Agent 评测方案](docs/eval-plan.md)             | 已落地 v1：回归门、9 条任务集、相对基线、`pnpm eval` 与 CI 接线（含实测记录）  |
| [Electron 客户端方案](docs/electron-client-plan.md) | 客户端化的分层、里程碑与依赖口径（M0 ~ M6 已全部落地）   |
| [客户端 UI 设计稿](docs/client-ui-design.md)     | 设计稿：界面分区、组件状态、26 条已定决策（视觉基准为 Ardot 画布，交接见下一行）         |
| [客户端视觉稿交接](docs/client-visual-handoff.md) | 视觉交互稿定稿说明：物料清单、十屏验收要点、内核缺口、开发指令模板                      |
| [客户端事件流](docs/client-event-stream.md)      | 两条 SSE 的分工：当前 Run 的正文与所有 Run 的控制事件，以及游标、缺口与降级语义 |
| [客户端多工作区方案](docs/client-multi-workspace.md) | 已落地：宿主池、三层侧栏树、会话寻址与启动恢复（W1 ~ W3 已合入）           |
| [客户端测试分层](docs/client-testing.md)         | 四层守门禁 + 一层真浏览器按需跑、各自守什么、还缺打包冒烟             |
| [项目改造方案](docs/repositioning-plan.md)        | 定位与改造口径。把项目从「产品」还原为「AI 写代码失败模式图鉴」，含九类失败、解法库与分期实施 |

### 三种运行形态

同一套装置有三种运行形态，共用内核与 HTTP + SSE 契约：

- `mini-pi` —— 终端 REPL；`mini-pi exec "<提问>"` 是它的 headless 形态。
- `pnpm --filter @minipi/client run dev` —— 在本机 `127.0.0.1:4788` 起
  App Server + Web 界面（流式回复、审批、会话管理），浏览器打开即可，
  界面照 `docs/client-visual-handoff.md` 的画布实现。
- `pnpm desktop` —— 同一套服务装进一个 Electron 窗口（关窗即退出、单实例）。

`desktop` 的选项与 `dev` 完全一致，另加 `--no-electron`（退回浏览器
`--app=` 无地址栏窗口）与 `--no-open`（只起服务，无头机器用）。
没装 Electron 或没跑过 `build:electron` 时会明说并自动退回浏览器壳。

**工作区**：`serve` 不带 `--cwd` 时以**空工作区池**启动（"在哪儿敲的命令"
不算默认工作区），等用户在界面里添加；显式 `--cwd` 才预开一个。`desktop`
同样**没有默认工作区**——首次启动时弹出系统目录框让用户选，选完记住
（`~/.mini-pi/client-workspace.json`），之后直接恢复上次那组工作区；
在界面里添加或切换工作区也会更新记忆。取消选择就退出，
不会悄悄拿启动目录顶替。

### 可选交付形态：桌面安装包

`pnpm dist:win` / `pnpm dist:mac` 把上面的服务与前端打成系统安装包，
配置在 `packages/client/electron-builder.yml`，接线由 `tests/desktop-dist.test.ts`
钉住（入口、构建顺序、产物目录、图标、两处 README 都登记了命令）。

打进包的东西只有三样：`dist-electron/main.cjs`（esbuild 已把 express、
内核、模型 SDK 全量内联成自包含 bundle）、`dist/web/**`、`package.json`。
运行时依赖不进 `app.asar`——所以装完的机器不需要 `pnpm install`。

首次打包要下载两类东西，而**它们是两套镜像配置，不是一个**：

- **Electron 二进制**：仓库里的 `.npmrc` 已配好 `electron_mirror`，
  `pnpm install` 时自动走 npmmirror，不用再设环境变量；
- **electron-builder 的平台工具链**（NSIS / winCodeSign / dmg 相关）：
  另一套变量，还得自己给：

```bash
ELECTRON_BUILDER_BINARIES_MIRROR=https://registry.npmmirror.com/-/binary/electron-builder-binaries/ \
pnpm dist:win
```

只配前者的话，打包会卡在下载工具链那一步——表现是"装依赖很快，一按
`dist:win` 就不动了"。

**签名不做**：NSIS 安装包与 dmg 都未签名，Windows 会弹 SmartScreen、
macOS 会提示"来自身份不明的开发者"。要分发给团队以外的人，得自己配
证书（`CSC_LINK` / `CSC_KEY_PASSWORD` 或 macOS 的 Developer ID）。

## 许可

本项目采用 [MIT 许可证](LICENSE)，全文见仓库根目录的 `LICENSE`。

可以自由使用、复制、修改、合并、发布、分发、再许可和销售本软件，唯一的要求是
在所有副本或实质性部分中保留版权声明与许可声明。本软件按「现状」提供，不附带
任何明示或默示的担保。
