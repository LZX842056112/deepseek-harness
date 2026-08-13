# DeepSeek Harness（dsh）项目全面讲解讲义

> 定位：本文件是"老师 → 学生"的完整讲义方案。面向一位想系统理解这个仓库的读者，从"这是什么"讲到"如何扩展"，全部基于对仓库源码的真实探索，可据此直接开讲（后续也可以逐课展开答疑）。

---

## 第 0 课 课程地图：我们这一路要学什么

这是一次"从零到能上手"的仓库讲解，共 11 课，分层递进：

| 阶段 | 课 | 主题 | 回答的问题 |
|---|---|---|---|
| 入门 | 0–2 | 定位、运行、技术栈与仓库布局 | 它是什么？怎么跑起来？东西放哪？ |
| 概念 | 3 | Cordis 与"一切皆插件" | 底层哲学是什么？ |
| 机制 | 4 | 启动与组合（profile/bundle/preset） | 一个 dsh 进程是怎么拼出来的？ |
| 机制 | 5 | agent 运行时（turn/step/会话日志） | 模型是怎么被驱动着干活、记事的？ |
| 机制 | 6 | 工具管道 | 模型如何调用工具、策略在哪拦截？ |
| 机制 | 7 | 能力缝（capability seam） | 为什么换一个 provider 能带动全族？ |
| 机制 | 8 | 持久化与数据面 | 会话怎么存、怎么查？ |
| 机制 | 9 | 外部接口（Web / SDK / ACP） | 人机界面和外部程序怎么接入？ |
| 进阶 | 10 | 工程纪律与质量门禁 | 这个仓库为什么这么"重规矩"？ |
| 进阶 | 11 | 上手第一个扩展 | 新增一个工具/能力从哪下手？ |

**先修知识**：JavaScript/TypeScript 基础、Node.js 基本概念。不要求懂 Cordis——第 3 课会讲。

---

## 第 1 课 它是什么：一个"智能体框架"（agent harness）

- **一句话定位**：DeepSeek Harness（`dsh`）是 [DeepSeek AI](https://deepseek.com) 开源的 **agent harness**——即"承载智能体的运行时框架"，不是某个具体聊天应用，而是可以承载、组合、扩展 agent 的底座（见 [README.zh.md](file:///workspace/README.zh.md#L5)）。
- **核心哲学：一切皆插件**。框架由 [Cordis](https://github.com/cordiverse/cordis) 驱动，其设计有对应论文（*A Programming Paradigm for Spatiotemporal Composability*）。这句话的含义在第 3 课展开——**没有"特权核心"，连 agent 循环本身都是插件，都能从配置替换**（[architecture.md](file:///workspace/docs/architecture.md#L9-L13)）。
- **当前状态**：开发者预览（developer preview），快速迭代，**会有破坏性兼容变更**（[README.zh.md](file:///workspace/README.zh.md#L9-L11)）。仓库当前版本号 `0.1.0-rc.5`（[package.json](file:///workspace/package.json#L3)）。
- **怎么跑**：
  - 发布包：`npx @deepseek-ai/dsh web` → Web UI 默认 `http://127.0.0.1:3080`（[README.zh.md](file:///workspace/README.zh.md#L19-L23)）。
  - 源码：`pnpm install && pnpm run build && pnpm dsh web`（[README.zh.md](file:///workspace/README.zh.md#L29-L35)）。
  - 无头单任务运行：`pnpm dsh --profile headless "task"`（需要 `DEEPSEEK_API_KEY`，见 [AGENTS.md](file:///workspace/AGENTS.md#L41)）。
- **要点**：真实调用 LLM 需要 `DEEPSEEK_API_KEY`（根 `.env` 或 `~/.dsh` 凭据，见 [AGENTS.md](file:///workspace/AGENTS.md#L38-L39)）。

---

## 第 2 课 技术栈与仓库布局

- **技术栈**：TypeScript 全栈、ESM（`"type": "module"`）、pnpm workspace monorepo（`pnpm@11.7.0`，Node `^22.19 || >=24`），前端用 React/Vite，测试用 Vitest（[package.json](file:///workspace/package.json#L8-L17)）。
- **顶层目录**（[AGENTS.md](file:///workspace/AGENTS.md#L14-L27)）：
  - `vendor/`：**被 vendored 的 Cordis 源码**——把上游框架拷进仓库，全部改名为 `@deepseek-ai/cordis` 等，可审计、可打补丁、可钉版本（[vendor/README.md](file:///workspace/vendor/README.md#L1-L5)）。
  - `packages/`：所有 `@deepseek-ai/dsh-<pkg>` 工作区，按功能分组，约 60 个包（[packages/README.md](file:///workspace/packages/README.md)）。
  - `apps/`：可执行壳（`apps/cli` 的 `dsh` 命令、`apps/web` 的浏览器入口）。
  - `examples/`：**可运行的 cordis.yml 叶子**（headless-agent / acp-agent / jsonrpc-agent / web-cordis / web-schedule / mcp-memory）。
  - `native/`：`@deepseek-ai/node-addon-landlock-run`（Linux 沙箱的 Landlock 启动器）。
  - `docs/`：双语（中/英）架构文档、cookbook、生成目录（config-catalog、tool-catalog、module-graph 等）。
  - `scripts/`：大量构建/生成/门禁脚本（`run-gates.ts`、`verify-*` 系列）。
  - `website/`：VitePress 文档站。
- **packages/ 分组速览**（重点，[packages/README.md](file:///workspace/packages/README.md#L11-L59)）：
  - **核心脊柱**：`core/`（session、system-prompt、tools、agent、agent-loop）、`api/`、`typert/`。
  - **LLM**：`llm/`（抽象服务 + DeepSeek/PI-AI 适配器）。
  - **能力族**（每个 = 定义 + provider + 工具）：`shell/`、`fs/`、`subprocess/`、`terminal/`、`web/`、`sandbox/`、`subagent/`、`skill/`、`compaction/`、`workflow/`、`code-runtime/`、`jobs/`。
  - **会话数据面**：`session/`、`session-query/`、`storage/`、`settings/`、`credentials/`、`identity/`。
  - **外部接口**：`sdk/`（JSON-RPC）、`acp/`（Agent Client Protocol）、`host/`+`client/`（Web GUI 两端）。
  - **编排**：`boot/`、`bundle/`、`preset/`、`extensions/`、`interaction/`、`guard/`、`plan/`、`todo/`。
  - **支撑**：`util/`、`test-support/`、`examples/`。
- **理解检查**：看到 `packages/llm/` 时，脑子里应该冒出"这里至少有三个角色：Service Definition、Service Provider、Consumer"。这个"能力缝"模型是第 7 课的核心。

---

## 第 3 课 核心概念：Cordis 与"一切皆插件"

这课是整个项目的地基，来自 [cordis-primer.md](file:///workspace/docs/cordis-primer.md)。

**五个核心思想**：
1. **插件 = 一个实现了 Service 的对象**。可以是带 `inject`/`apply(ctx)` 的函数，也可以是 `Service` 子类（生命周期由 Cordis 挂载）。
2. **Context = 服务仓库**。服务在 context 上占据稳定的 `ctx.<key>`（如 `ctx.tools`、`ctx.llm`、`ctx.sessions`）。别的插件**按 key 找服务，而不是 import 具体实现**——这就是解耦的基础。
3. **用 `inject` 声明依赖**。插件声明"我需要哪些服务"，Cordis 会等到这些服务存在才激活它——**加载顺序由服务依赖表达，而非手工排启动顺序**。
4. **类型化事件通信**。服务通过 TypeScript 声明合并定义事件名，然后用四种分发模式派发：
   - `emit`：观察者广播，不等待、无返回值
   - `waterfall`：环绕中间件，带 `next()` 委派，可短路、可改写
   - `parallel`：并行派发并等待
   - `serial`：按序派发并等待、有返回值
5. **注册是可逆副作用**。prompt 段、工具 schema、适配器、provider、监听器都通过 `ctx.effect()` / `ctx.on()` 安装，**插件卸载时全部自动回滚**——这就是为什么"没有特权核心，卸载任何一个插件都不会留下垃圾"。

**两个关键工程语义**（写代码会踩坑）：
- **waterfall 必须调 `next()` 委派**，直接 return 会短路整个链（[cordis-primer.md](file:///workspace/docs/cordis-primer.md#L28-L34)）。
- **`!!js` 才在配置里插值**（`!js` 不行），`config`/`disabled` 字段可插值，其它元数据保持字面量（[cordis-primer.md](file:///workspace/docs/cordis-primer.md#L36-L38)）。

**vendoring**：Cordis 及其基础库是源码级拷进 `vendor/` 并 rescope 成 `@deepseek-ai/*`（`@deepseek-ai/cordis`、`@deepseek-ai/cordis-plugin-loader`、`@deepseek-ai/cordis-plugin-include` 等 9 个，[vendor/README.md](file:///workspace/vendor/README.md#L13-L23)），并记录了 18 条对上游的本地修改（生命周期加固、patch 语义导出等）。同步流程：记 commit hash → 覆盖 src → 重放/退役本地修改 → 更新清单 → 重跑测试与构建。

---

## 第 4 课 启动与组合：一个 dsh 进程是怎么拼出来的

**核心命题**：一个运行中的 dsh，是一棵**在启动时由有序图层组合出来的插件树**（[architecture.md](file:///workspace/docs/architecture.md#L17)）。

**三个组合单元**（[architecture.md](file:///workspace/docs/architecture.md#L19-L27)）：
- **profile**：命名组合，存在 `$DSH_HOME/profiles/<name>`（`$DSH_HOME` 默认 `~/.dsh`）。列出它叠的 bundles、持有用户自己的 `cordis.patch.yml`。出厂模板：`web`、`headless`。
- **bundle**：可安装的 patch 层分发格式，`package.json` 里声明 `"dsh": {"bundle": {"patch": "./cordis.patch.yml"}}`。出厂三个：`dsh-base`（每个 profile 的第一层：模型适配器、工具、持久化、沙箱/审批策略等）、`dsh-web-app`（浏览器应用层）、`dsh-headless`（单次运行器）。
- **preset**：**会话级**组合（`agent.cordis.yml`），挂到某 agent 的 scope 下，让不同会话有不同工具/提示段，互不影响（[preset/README.md](file:///workspace/packages/preset/README.md#L5-L15)）。第 4 课先记住存在，机制在第 11 课扩展时再讲。

**图层叠加顺序**（后层覆盖前层，[architecture.md](file:///workspace/docs/architecture.md#L27)）：
1. 每个 bundle 按 profile 声明的顺序的 patch；
2. profile 自己的 `cordis.patch.yml`；
3. home 级 `$DSH_HOME/cordis.patch.yml`（机器级偏好）；
4. `--patch <file>` 覆盖（argv 顺序）。

**patch 语义**：按 id 定位 → **整体替换**该行的 `config`（不做深合并，未变字段要重述）；`insert` 新增行；命中的 id 不存在 → stderr 警告（[app-boot/README.md](file:///workspace/packages/boot/app-boot/README.md#L43)）。

**启动序列（`dsh web`）**（[apps/cli/src/profile-boot.ts](file:///workspace/apps/cli/src/profile-boot.ts#L207-L298)）：
1. `composeProfile` 离线算出完整 patch 栈与行索引；
2. 安装优雅关闭（5s 有界）、SIGTERM/SIGINT、fail-loud；
3. `boot()`：`new Context()` → 装 vendored Loader → 挂根 Include（`id:'include'`，携带全部 patch）→ `await loader.await()` 等整棵树 settle → `assertEntriesActivated` 做失败审计（[app-boot/src/index.ts](file:///workspace/packages/boot/app-boot/src/index.ts#L757-L802)）；
4. 之后：若无 HMR 服务则补挂 timer + watch-only HMR，对 profile/home 级 `cordis.patch.yml` 各起一个 watcher → **热重载**（改配置即生效）。

**`web` 别名**：`dsh web` == `dsh --profile web`，模板即 `[dsh-base, dsh-web-app]`，首次使用自动初始化 profile 目录（[apps/cli/src/args.ts](file:///workspace/apps/cli/src/args.ts#L156-L169)）。

**理解检查**：想给某一行改配置，`dsh --profile web --dump-config` 打出整棵树，任意一行都能用你自己的 patch 覆盖。

---

## 第 5 课 agent 运行时：turn、step 与会话日志（本仓库的心脏）

### 5.1 四个概念
- **step（步）**：一次模型请求 + 它触发的工具执行（[agent-loop/src/agent.ts](file:///workspace/packages/core/agent-loop/src/agent.ts#L332-L401)）。
- **turn（轮）**：零或多个 step，从首个输入被认领前打开，到"无事可做"关闭（[agent-loop/src/agent.ts](file:///workspace/packages/core/agent-loop/src/agent.ts#L246-L330)）。
- **Agent**：一个活 agent 的公共句柄（`id`=SessionId、inbox、status、`ctx` 作用域、`send/followup/steer/inject/cancel` 等方法），实现在 `ReactLoopAgent`（[core/agent/src/runtime-types.ts](file:///workspace/packages/core/agent/src/runtime-types.ts#L64-L144)）。
- **AgentLoop**：默认驱动，作为 `AgentFactory` 注册，负责创建/发布/驱动/拆除 agent（[core/agent-loop/src/index.ts](file:///workspace/packages/core/agent-loop/src/index.ts#L296-L711)）。

**关键 ctx 键**：`ctx.agents`（活 agent 注册表）、`ctx.sessions`（会话存储）、`ctx.tools`（工具运行时）、`ctx.systemPrompt`（提示词装配）、`ctx.agentLoop`（驱动）、`ctx.agent`（当前 agent，默认 undefined）。

### 5.2 一次完整回合的时序（[docs/agent-lifecycle.md](file:///workspace/docs/agent-lifecycle.md#L8-L72)）
```
followup(content) → 写入 inbox（持久化 agent/inbox/spliced）→ 唤醒驱动
turn/start
  pre-step：claim 输入 → 装配 prompt 段 + 工具 schema → agent/pre-step（可 reject/enter）
  step/start
    把认领的消息 append 为 user/message
    从日志派生模型历史（deriveMessages）
    agent/request（waterfall）→ llm/stream → assistant/chunk* → assistant/message
    tool/call* → tools/pre-execute → tools/execute → tools/post-execute → tool/result*
  step/end
  （若工具还要请求，或 next-step 输入到达 → 再走一步）
agent/turn-stopping
turn/end（记录结束原因：completed/aborted/blocked/error/max-tokens/interrupted）
```

### 5.3 会话日志：一切模型的"记忆"都来自日志
- **`SessionEvent` 是持久化最小单元**：`type + seq(单调) + time + data + surface 字段`，追加即不可变（`deepFreeze`），`Session.append()` 在热路径上无同步 I/O（[core/session/src/index.ts](file:///workspace/packages/core/session/src/index.ts#L604-L655)）。
- **事件分两类**：
  - **持久转录事件**（写日志）：`turn/*`、`step/*`、`user/message`、`assistant/chunk`、`assistant/message`、`tool/call`、`tool/result`、`request/header`、`request/context`、`todo/write`（[core/session/src/types.ts](file:///workspace/packages/core/session/src/types.ts#L236-L333)）。
  - **实时扩展事件**（不落盘）：`agent/*`（pre-step/request/request-error/turn-stopping 是机器扩展点）、`tools/*`、`session/event`（追加广播）等。
- **铁律："模型可见 ⇔ 已记录"**：任何进入模型请求的内容必须能从日志重建；新增模型可见输入 = 新增 session 事件（[AGENTS.md](file:///workspace/AGENTS.md#L44)）。有运行时不变量在 `llm/stream` 上校验请求与 `deriveMessages()` 完全一致（[agent-loop/src/invariant.ts](file:///workspace/packages/core/agent-loop/src/invariant.ts#L19-L55)）。
- **surface（表面）**：只有 `user/message`、`assistant/message`、`tool/result` 能上表面；`deriveMessages()` 从 surface 折叠出模型历史；`replace` 操作用于压缩（compaction）。`assistant/chunk` 的 delta 游程会被 `packChunkRuns` 压缩存储（约省 60%），但**绝不进入事件流**（[core/session/src/chunk-rows.ts](file:///workspace/packages/core/session/src/chunk-rows.ts#L192-L221)）。

### 5.4 输入怎么到达 agent：Inbox
- 两条待处理队列：`next-turn`（普通提示，一次认领一条）与 `next-step`（step 边界的 steering/inject 上下文）（[core/agent/src/inbox.ts](file:///workspace/packages/core/agent/src/inbox.ts#L25-L220)）。
- 三个入口：`followup`→next-turn+唤醒；`steer`→next-step+唤醒；`inject`→next-step 不唤醒（注入上下文等下次唤醒）。
- inbox 的每次变更都持久化为 `agent/inbox/spliced`，重启可从日志重放重建。

### 5.5 作用域（scope）：每个 agent 一方天地
- `createScope(ctx, key)` 铸造子 fiber；在 `agent.ctx` 上注册的工具/提示段/监听器归该 agent 层，`scope.dispose()` 全部撤销（[core/scope/src/index.ts](file:///workspace/packages/core/scope/src/index.ts#L137-L156)）。
- 注册视图沿 parent 链向下合并（子看到祖先），事件沿链向上接受。

**理解检查**：为什么"换掉 agent-loop"不改任何 UI 插件？因为 UI 只面向 `ctx.agents` 和 `session/event` 编程（见 [architecture.md](file:///workspace/docs/architecture.md#L108-L127) 的"Where new behavior goes"表）。

---

## 第 6 课 工具管道：模型如何调工具、策略在哪拦截

- **注册**：`ctx.tools.register(...)` 校验 output schema/render/timeout，注册进当前 ctx 的作用域层（agent 作用域工具遮蔽全局同名工具）（[core/tools/src/index.ts](file:///workspace/packages/core/tools/src/index.ts#L1037-L1062)）。
- **展示模式**：`native | code | both`。code 模式只暴露保留的 `run_code` 传输 + 生成 SDK 提示。
- **执行管道（事件顺序）**（[core/tools/src/index.ts](file:///workspace/packages/core/tools/src/index.ts#L142-L208)）：
  1. `tools/pre-execute`（waterfall）：allow/deny/ask 审批 + 单调 guard（只能否决不能放行）；
  2. `tools/execute`（waterfall，around）：真正调用 `tool.execute`，校验 output schema + render；
  3. `tools/post-execute`（waterfall）：接受 / 阻止（转 isError+纠正反馈）/ 替换值，可附 `additionalContexts`；
  4. `tools/result`（emit）：只读观察冻结的最终结果。
- **与 agent-loop 的衔接**：`executeToolCalls` 解析参数（非法 JSON 保留原文），按 executionMode 分类，`runGroup` 用**有界滚动池**（默认 `maxParallelToolCalls=10`）保持模型顺序提交 `tool/call`→`tool/result`，支持取消（取消前未派发的调用记合成结果）（[agent-loop/src/tool-calls.ts](file:///workspace/packages/core/agent-loop/src/tool-calls.ts#L59-L101)）。
- **策略插件全挂在这些钩子上**：审批（approval）、超时/重试、spill（工具结果溢出策略）都是 `tools/*` 的监听器。

---

## 第 7 课 能力缝（capability seam）：为什么换一个 provider 能带动全族

**这是整个项目最优雅的设计**，详见 [docs/capability-seams.md](file:///workspace/docs/capability-seams.md) 与 [能力缝设计 note](file:///workspace/.agents/notes/implemented/architecture/2026-06-13-capability-seams.md)。

**三种角色（一个完整的能力 = 三者的整体）**：
1. **Service Definition**：拥有 `ctx.<key>` 的 Cordis `Service` 及其词汇类型（抽象类，**绝不是** TS interface）。
2. **Service Provider**：提供/注册实现的插件（沙箱/远程提供方是同一定义上的"兄弟包"）。
3. **Consumer**：模型与其它插件面向编程的一侧（常见是模型工具）。

**为什么分包**：契约（是什么）、实现（怎么跑）、消费方 API（模型看到什么）三个关注点变化速率不同。把三者捆一起，换一次实现就会牵动模型看到的工具 schema。

**各能力的快速对照表**（来源：各组 README 与 src）：

| 能力 | ctx 键 | Service Definition | 关键 Provider | 模型工具/Consumer |
|---|---|---|---|---|
| LLM | `ctx.llm` | `LlmRuntime` + 抽象 `LlmAdapter.stream()` | `llm-deepseek`、`llm-pi-ai`、`llm-replay` | agent-loop、compaction |
| shell | `ctx.shell` | `ShellExecutor`（resolve/run/start） | `bash-local`、`bash-sandbox`、`pwsh-local` | `tool-bash` 的 `bash` |
| fs | `ctx.fs` | `FileSystem`（read/write/edit/stat…） | `fs-local`、`fs-sandbox`、`fs-e2b` | `tool-fs` 的 read/write/edit/read_image |
| subprocess | `ctx.subprocess` | `SubprocessRuntime`（spawn/spawnTerminal） | `subprocess-local`、`subprocess-e2b` | bash/terminal/lsp/subagent 全都经它派生进程 |
| terminal | `ctx.terminals` | `TerminalSessionService` | `terminal-bash` | `tool-terminal`（open/read/send/…） |
| web | `ctx.web` | `WebRuntime`（search/fetch provider 注册表） | `web-search-exa/perplexity/deepseek`、`web-fetch-http` | `tool-web` 的 web_search/web_fetch |
| sandbox | `ctx.sandbox` | 抽象 `SandboxProvider.confine(argv, policy)` | `sandbox-local`（bwrap/Landlock/Seatbelt/Windows-ACL） | bash-sandbox、terminal-bash、fs-sandbox |
| subagent | `ctx.subagents` | `SubagentRuntime`（命名 provider 注册表） | `subagent-spawn-in-process`、`subagent-fork-in-process`、`subagent-acp/codex/claude-code/dsh-sdk` | `tool-subagent`、`tool-subagent-control` |
| skill | `ctx.skills` | `SkillRegistry` | `skill-filesystem` | `tool-skill` 的 `skill` |
| compaction | `ctx.compaction` | 抽象 `CompactionEngine` | `compaction-basic` | `command-compact`、剪枝器 |

**"换一个 provider 带动全族"的两个机制**（重点！）：
1. **`ctx.subprocess` 是唯一的进程基座**：bash 执行器、PTY 后端、LSP 主机、进程外 subagent 后端都不直接 `child_process`，而是注入 `ctx.subprocess` 调 `spawn`/`spawnTerminal`（[bash-local](file:///workspace/packages/shell/bash-local/src/index.ts#L103)、[terminal-bash](file:///workspace/packages/terminal/terminal-bash/src/index.ts#L25)、[lsp-stdio](file:///workspace/packages/lsp/lsp-stdio/src/index.ts#L146-L157)）。所以在 cordis.yml 里把 `subprocess-local` 换成 `subprocess-e2b`，**bash/PTY/LSP 自动一起进入同一个远程执行世界**，零代码改动。
2. **`ctx.sandbox` + `ctx.sandboxPolicy` 是共享围栏**：bash-sandbox 和 terminal-bash 都把"即将 spawn 的精确 argv"交给 `ctx.sandbox.confine()` 取回包裹后的 argv 再交给 subprocess（[bash-sandbox](file:///workspace/packages/shell/bash-sandbox/src/index.ts#L177-L179)）。换沙箱后端或调策略，两类执行器同时跟随。

**沙箱怎么限制进程**（[sandbox-local/src/profiles.ts](file:///workspace/packages/sandbox/sandbox-local/src/profiles.ts)）：
- Linux：`bwrap` 优先，其次 Landlock launcher；macOS：seatbelt（sandbox-exec）；Windows：ACL restricted-token。
- 模式：`read-only | workspace-write | danger-full-access`；`confine` 返回包裹后 argv + enforcement（full/partial）+ 各后端 denial 方言 + runner 失败规则（防止把"runner 启动失败"误判成"命令失败"）。
- **fail-closed**：没有可用后端时抛 `SandboxUnavailableError`，绝不无限制直通。

**理解检查**：`ctx.settings`、`ctx.credentials` 也都是"缝"（定义 + 文件 provider），UI 只通过 `describe`（脱敏）读它们——这解释了为什么 UI 从不见到密钥明文。

---

## 第 8 课 会话持久化与数据面

- **会话日志是唯一事实源**：没有并行的"持久化消息"类型；不可重放的非会话元数据（格式版本、cwd、lineage、seed 边界、origin、delegation depth）单独走 `SessionHeader`（[session-persistence/README.md](file:///workspace/packages/session/session-persistence/README.md#L7)）。
- **`ctx.sessionPersistence` 也是能力缝**：抽象 `SessionPersistence`（locate/create/append/load/list…），所有一等后端都组合同一个 `PersistenceCoordinator`（写串行化、惰性物化、崩溃尾巴修复、会话收养）。关键语义：**append-only**（已刷盘事件永不重写，崩溃留下的未闭合回合用合成 closers 闭合为 `interrupted`）、**连续 seq**、**JSON 可序列化**、**持久后才 resolve**（[coordinator.ts](file:///workspace/packages/session/session-persistence/src/coordinator.ts#L588-L1361)）。
- **两个后端**：
  - **JSONL**（默认）：`<root>/--<cwd>--/<id>/session.jsonl.zstd`（默认 zstd 压缩，每批一帧）；首行不可变 SessionHeader；POSIX 用临时文件 + `link()` 无覆盖发布 + 父目录 fsync（[session-persistence-jsonl/src/index.ts](file:///workspace/packages/session/session-persistence-jsonl/src/index.ts#L121-L965)）。
  - **SQLite**：每个事件一行 `(session_id, seq, type, time, data, …)`，`SCHEMA_VERSION=15`、`PRAGMA application_id=0x44534850`；非当前版本库拒绝打开（无迁移，符合"后端拒绝旧格式"的立场）（[session-persistence-sqlite/src/schema.ts](file:///workspace/packages/session/session-persistence-sqlite/src/schema.ts#L122-L147)）。
- **写路径**：`session/event` 把冻结事件复制进 per-session 的 write-behind 控制器（固定批量窗口 `writeBatchMaxDelayMs`，首个事件启动定时器）；`session/flush` 是即时静默屏障；`session-checkpoint-policy` 在模型请求前/工具副作用前/每个 pre-step 前把会话刷到 durable。
- **投影缝**：`ctx.sessionProjections` 订阅一次 `session/event`，把每个已提交事件喂给纯同步 `apply` 的单元（"整个值事件规则"：带状态的事件携带完整状态而非增量）；`session-stats` 用它折出回合/步数/耗时统计。
- **标题生成**：标题是纯日志事件 `session/title`，只从人类 `user/message` 的文本生成；provider 结果进日志前规范化校验。
- **session-query（检索）**：逻辑语料库 `SessionCorpus`（"live 优先"：已知活会话绝不查持久化）、谱系 `SessionLineageTrace`（祖先+递归后代）、事件关系、SQLite FTS5 全文搜索（`session-query-sqlite`），过滤器编译成参数化 SQL，snippet 高亮。
- **settings / credentials / identity**：
  - `ctx.settings`：分层解析（schema 默认 → base → 用户文档），`update/replace/mutate` 走每 namespace 串行写队列 + `expectedRevision` 冲突检测；文件 provider 监视外部编辑（`$DSH_HOME/settings.yaml`）。
  - `ctx.credentials`：配置只携带**引用**（如 `DEEPSEEK_API_KEY`）而非秘密值，`resolve` 每次解析；提供方分层：环境 > `~/.dsh/.credentials.yaml` > `.env`；UI 只走脱敏 `describe`。
  - `ctx.identity`：匿名 UUID（`$DSH_HOME/.anonymous-user-id`），用于遥测/反馈相关性，不是认证账户。

---

## 第 9 课 外部接口：Web GUI、JSON-RPC SDK、ACP

### 9.1 Web GUI（host 半边 + client 半边）
- **Host 半边**（`packages/host/`）：`webserver`（node:http 路由载体）、`apiproxy`（共享 API 网关 + wire 契约，`ctx.apiProxy`，分面：sessions/subagents/workspace/host/goals/skills/settings/credentials/llm/events/…）、`frontend-static`（SPA dist 服务 + 防目录穿越 + index taps）。
- **Client 半边**（`packages/client/`），四层架构（[client/README.md](file:///workspace/packages/client/README.md#L9-L46)）：
  1. **Shell/boot**：`AppWebEntry` 安装 React 渲染器。
  2. **Wire**：`ConnectionController` 打开两条事件流（mux + host）+ 严格握手 + 断线指数退避重连。
  3. **Object services**：`SessionRuntime`（list store、Agent scope 树、breadcrumb 投影）、`WorkspaceRuntime`、`SlotRegistry`。
  4. **Slots + ui-\*** 插件：`ui-slots` 是零依赖槽位注册表（kind: single/list/keyed/chain；scope: root/session-maybe/session；shadowing 优先级）；`ui-conversation`、`ui-sidebar`、`ui-settings*`、`ui-plan`、`ui-goal`、`ui-trajectory` 等全是注册进槽位的功能插件。
- **通信协议**：Host/Client 通过 `/api` 的 RPC 通道 + WebSocket 下行流；`Typert` 提供类型化 RPC。

### 9.2 Typert：类型图 + RPC 网关
- 三个角色分开（[typert/README.md](file:///workspace/packages/typert/README.md#L5-L12)）：`generator`（构建时：`WorkspaceAnalyzer` 分析源码 → 编译器无关类型模型）、`registry`（运行时：Zod schema + 生成包反射元数据）、`loader`（LoadEntry 挂载时导入包导出的 `./typert` 清单注册进 `ctx.typert`，卸载时撤下）。
- RPC 网关：`TypertGatewayService` 拦截 `/api`，`invoke` 解析描述符 → 校验参数 → 解析接收者 Context → 解析 lookup 参数 → 调用 → 用结果 codec 校验；所有边界值过 `decode/assertJsonValue`，失败映射为闭合的错误码联合（[api/gateway/src/index.ts](file:///workspace/packages/api/gateway/src/index.ts#L90-L469)）。

### 9.3 JSON-RPC SDK（进程外 runtime）
- 三个包：`protocol`（wire 协议：initialize / session/prompt / shutdown + session.event / session.status / subagent.* 通知）、`client`（TS 客户端：spawn runtime 子进程、stdio 换行分隔 transport、timeout 放弃、关闭走 shutdown→EOF→SIGTERM→SIGKILL 梯子）、`server`（stdio JSON-RPC 服务端：订阅 session/event/agent/status，prompt 走 `createUserMessage`+`agent.followup` 排队，未知 sessionId 惰性创建）（[sdk/README.md](file:///workspace/packages/sdk/README.md#L5-L11)）。

### 9.4 ACP 服务器（自动化）
- `@agentclientprotocol/sdk` 的 AgentSideConnection + NDJSON stdio；`newSession` 校验 cwd 绝对路径、拒绝 additionalDirectories/mcpServers；`prompt` 只用 `whenIdle()` 等到 agent 静默，把 `turn/end` 的 reason 映射为 ACP StopReason；事件流只把已提交的 `assistant/message` 文本块作为 `agent_message_chunk` 上 wire（reasoning/tool/plan 都不上）；`approval/request` 只提供一次性 allow-once/reject-once，绝不推断持久授权（[acp/src/index.ts](file:///workspace/packages/acp/src/index.ts#L105-L415)）。
- 对应的进程外 subagent *客户端*在 `subagent/subagent-acp`。

---

## 第 10 课 工程纪律与质量门禁：这个仓库为什么这么"重规矩"

- **测试分层**（[docs/testing.md](file:///workspace/docs/testing.md)）：单元（`pnpm test`，CI 覆盖率门禁是 `test:coverage` **per-file 100%**）、e2e（真 API，无 key 自跳）、snapshot（keyless 回放 vs 期望输出）。**任何模型可见或产品用户可见的行为变更，都要在同一 PR 里加/改 keyless snapshot**——"测试描述行为，不是正确性"。
- **大量生成 + verify 脚本**：config-catalog、tool-catalog、module-graph、cordis-api、client-catalog 等都是**生成的**（`gen-*`），并有 `verify-*` 检查漂移；`doc-sync` 汇总所有文档门禁。
- **约 40 个 `verify-*` 门禁**：export JSDoc、md 链接、双语文档配对、package README 必须有 "Known Limitations" 节、Agent Notes 格式与归档、workspace 约束、knip/publint、rescale vendor 等（[package.json](file:///workspace/package.json#L79-L128)）。
- **AGENTS.md 是契约**：注册必须是可逆效果；运行时不变量断言"拥有关系"；品牌化跨边界 id；`switch` 判别的联合要 `assertNever`；waterfall 监听器必须 `next()`；"模型可见 ⇔ 已记录"；pre-release 立场（prefer correct foundation over compatibility shims——所以后端拒绝旧格式、不写兼容层）。
- **双语文档**：几乎所有文档都是 `x.md` + `x.zh.md` + `x.i18n.yaml` 配对，由脚本机械校验同步；翻译有固定 prompt 与术语表。
- **Agent Notes**：`.agents/notes/` 记录实现决策（implemented/process/architecture/feature…），"非平凡的变更必须带 Agent Note"；已归档的 note 冻结，不可再当权威。
- **发布**：npm 包基线 `publish-npm-baseline`、release 家族（dsh / vendor）、verify-packed-install 等（[scripts/release/](file:///workspace/scripts/release/)）。

---

## 第 11 课 上手第一个扩展：从哪下手

**找路索引**（[architecture.md](file:///workspace/docs/architecture.md#L108-L127) 的 "Where new behavior goes" 表）：

| 你想做的 | 挂到哪 |
|---|---|
| 加一个模型 provider | 在 `ctx.llm` 注册适配器 |
| 加一个模型可用能力 | 在 `ctx.tools` 注册；schema 自动进提示词 |
| 加 shell 执行 | 注册 `ctx.shell` 后端（local 经 `ctx.subprocess` spawn） |
| 加文件系统/策略 | 注册 `ctx.fs` provider 或监听 `fs/*` 事件 |
| 拦截请求/工具/回合 | 用 `agent/*` 或 `tools/*` 事件 |
| 加模型可见上下文 | `agent.inject()`，落在下一次被接纳的请求 |
| 加 UI 集成 | 驱动 `ctx.agents`、渲染 `session/event` |
| 加会话级组合 | 写一个 agent preset（`agent.cordis.yml`） |

**三类典型扩展的 cookbook**：
- **新增一个工具**：看 [docs/cookbook/adding-a-tool.md](file:///workspace/docs/cookbook/adding-a-tool.md)——注册 `ctx.tools`，定义 input/output schema + 纯函数的 render（UI 渲染意图是设计的一部分，`generic/terminal/diff/locations` 前置决定）。
- **新增一个能力（缝）**：同时设计 Service Definition / Provider / Consumer 三角色；provider 放兄弟包；Consumer 注入服务 key 而非 import 具体实现。
- **新增一个包**：看 [docs/cookbook/adding-a-package.md](file:///workspace/docs/cookbook/adding-a-package.md)——加入对应分组、写 README（含 Model Experience 与 Known Limitations）、接 JSDoc/门禁、补测试与 snapshot。

**最快见效的实践路径**：跑 `pnpm dsh --profile web`（或用示例 `examples/headless-agent/cordis.yml`），用 `--dump-config` 看整棵插件树，然后用 `--patch` 加一行自己的插件试试热重载。

---

## 总复习：用一句话串起全项目

> **DeepSeek Harness 是一个"Cordis 一切皆插件"的智能体框架：启动时由 profile/bundle/preset 按有序图层拼出插件树；agent-loop 用「回合(turn)/步(step)」驱动模型，每一步都从会话事件日志派生历史、经工具管道执行工具；能力以「定义/提供方/消费方」的缝来切分，换一个 provider 就能让 bash/PTY/LSP 一起换执行世界；会话以事件溯源持久化（JSONL/SQLite）；Web GUI、JSON-RPC SDK、ACP 三种接口都以事件日志为事实源对外暴露；整个仓库用大量生成器 + verify 门禁 + 双语文档 + Agent Notes 维持极高的工程纪律。**

---

## 讲解方式与验证

- **讲解方式**：以上述 11 课为纲，按"概念 → 机制 → 上手"顺序口头讲解；每课附"理解检查"问题，可随讲随答；涉及代码时给出可点击的 file 链接。
- **验证"讲得准"**：所有关键论断都已对照源码核实（上文每处标注了 file 路径与行号）；讲解时如需进一步确认细节，可随时回查对应包/文件。
- **后续可选项**：若学生想深入某课（如 agent-loop、能力缝、Typert、Web client slots），可以逐课展开成专题问答。
