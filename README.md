# 你好，我是 Kris（吴鹏飞）

**AI Infra Lead @ 猿辅导（看云 / Kanyun）** · 北京
GitHub [@krislavten](https://github.com/krislavten) · X [@kris_wpf](https://x.com/kris_wpf)

**[English →](./README.en.md)**

> 让 Agent 从个人提效走进团队业务。我做底层的托管平台，也做面向团队的协作应用。

我在猿辅导负责 AI 基础设施，同时也做面向业务的 Agent 应用。最先做的是企业 AI 应用平台 **Rush**；后面把 Rush 里跑通的沙箱、有状态会话和凭据管理抽出来，做成了企业级托管 Agent 平台 **AgentHub**（Managed Agents / Agent Harness）。在这个平台之上，又做出了面向 AI 产物、人和 Agent 一起协作的平台 **Band**。

## 代表工作

### Band：面向 AI 产物的团队协作平台（2026.10 至今，负责人）

[官网](https://kanyun-ai-explore.github.io/band/) · [社区仓库](https://github.com/kanyun-ai-explore/band-community) · [官方插件](https://github.com/kanyun-ai-explore/band-official-plugins) · [官方工坊](https://github.com/kanyun-ai-explore/band-official-workshops) · [Band Design](https://kanyun-ai-explore.github.io/band-design/)

**要解决的问题：** 用上 Agent 之后，个人产出效率明显提高了，但 Agent 怎么真正进入业务、帮整个团队一起提效，一直没有好办法。文档、页面、视频很快能出初稿，可团队要一起审、一起改、最后交付时，协作往往又退回到截图发群聊。

**核心设计：**

- **一切皆插件。** 查看器、面板、协作组件和各类产物渲染全部由插件拼装，不写死具体业务形态；开发者用公开的 SDK 和 CLI 就能扩展自己的界面和能力。
- **工坊定义业务流程。** 一类工作分几个阶段、谁来审批、交付物长什么样，通过 Git 里的「工坊」定义，把 Agent 真正嵌进团队自己的流程里。
- **意见挂在内容上，人和 Agent 接力修改。** 成员直接在文档段落、图片区域或视频时间点上提意见，交给 Agent 改出新版本并附上改动回执，等提意见的人确认后再往下推进。
- **每一版都留着，随时并排对比。** 版本按内容记录，随时可以回看和对比；意见跟着内容走，新版本里同一处还能接住。底层直接复用 AgentHub 的有状态托管会话。

**进展与生态：**

- 2026 年 11 月上线生产内测，12 月正式对外发布；已覆盖分享导出、评论并入对话、资料库、GitLab MR 和检查交付、移动端、视频工坊以及 CLI。
- 配套开源了[官方插件](https://github.com/kanyun-ai-explore/band-official-plugins)、[官方工坊](https://github.com/kanyun-ai-explore/band-official-workshops)（文档写作、宣传视频、网页、教具等）和 [Band Design](https://kanyun-ai-explore.github.io/band-design/)（44 个组件），开发者用 `@kanyun-ai-infra/band-plugin-sdk` 和 `@kanyun-ai-infra/band-cli` 30 秒就能在本地跑起自定义查看器和工作流程。

### AgentHub：企业级托管 Agent 平台（2026.01 至今，负责人）

[官网](https://kanyun-ai-explore.github.io/pilot/) · [Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase)

**要解决的问题：** 跑起来一个 Agent 已经不难，难的是管理一批 Agent。改动没有版本和评审，效果好坏没有客观评估，凭据散落在各处配置里，线上出了问题也说不清是哪次改动造成的。

**关键决策：**

- **Agent 即代码，接入 GitOps。** Agent 定义以文件形式存放在 Git 仓库里，每次改动都走 commit、评审和流水线，可以追溯，也能随时回滚。
- **有状态会话与异步编排。** 请求写入 PostgreSQL 状态库即返回，后台编排负责 Kanyun Sandbox 预热池分配、会话状态持久化、健康检查和异常恢复，支撑编程、语音等长任务稳定运行。
- **评估过了再上线。** 每个版本先跑评估，再发到生产环境；平台同步模型网关价格表，按轮计费并控制评测预算，靠系统门禁而不是口头约定卡住「未经评估的版本不能上线」。
- **最小权限、零信任凭据和出网审计。** 模型服务和 MCP 的凭据统一存进 Vault，会话启动时冻结、运行时由网关注入，Agent 定义里只留引用、不存明文；MCP 走白名单代理，配置变更、每次调用和被拦截的出网请求全部记入审计日志。
- **平台与业务解耦，可观测反哺评测。** 业务方只负责角色、技能和业务工具；Agent Harness 运行时、按会话或按轮动态选模、上游限流和凭据报错归因、项目误删 7 天恢复，以及独立的会话/事件/Trace 可观测模块都由平台统一提供，不绑定单一模型厂商，线上 Trace 也直接用来补充新的评估用例。

**结果：**

- 平台已承接公司 **100% 的生产 Agent 流量**，Rush 和 Band 都跑在上面。
- 2026 年 11 月最后一周的生产数据：**2,451** 个轮次、周成功率 **98.72%**、活跃会话 **1,803** 个。
- 除了编程类任务，平台也支持语音 Agent（语音输入输出和实时语音对话），并接入了企业微信、Slack 等对话渠道。
- [AgentHub Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase) 开源了电商、在线教育、语言学习和生产值班 **4 个场景的 10 个 Agent 应用**，涵盖导购、上课、作业批改、英语实时语音对话和值班巡检，Agent 定义、业务工具和界面源码全部公开。

<details>
<summary>运行架构</summary>

```mermaid
flowchart LR
    subgraph IN["接入层"]
        UI["控制台 / 托管对话页"]
        SDK["SDK / API"]
        GIT["Repo push → Pipeline"]
        CH["定时任务 / 对话渠道"]
    end
    CP["控制层<br/>鉴权 · 校验 · 创建 Session · 入队"]
    DB[("PostgreSQL<br/>状态 · 事件 · 启动任务")]
    CW["编排层<br/>申请 / 绑定 Sandbox · 预热池"]
    subgraph SB["Kanyun Sandbox"]
        RT["运行时进程<br/>Claude Code / Codex / live"]
        PA["pod-agent<br/>Git · 模型 · 对象存储代理"]
    end
    GW["凭据网关<br/>MCP 代理 · 白名单 · Vault 注入 · 审计"]
    UP["模型服务 · MCP · 代码仓库"]
    IN --> CP --> DB --> CW --> SB
    RT --> GW --> UP
    PA --> UP
    RT -. 事件回流 .-> DB
    DB -. SSE / 状态查询 .-> IN
```

请求写入状态库后立即返回，Sandbox 的申请、启动和健康检查在后台异步完成；运行时事件写回平台，再通过 SSE 推送给页面和 API 调用方。Agent 定义里只包含凭据引用，凭据在会话启动时从 Vault 冻结、运行时由网关注入，MCP 调用和被拒出网请求全部记入审计。

</details>

### Rush：企业级 AI 应用构建平台（2025–2026，负责人）

用户用自然语言描述需求，Rush 生成带实时预览的完整 Web 应用。截至 2026 年 6 月，公司内部累计创建了 **17,000+ 个项目**、覆盖 **3,000+ 名用户**、产生 **50 万+ 条消息**、积累了 **400+ 个 Agent**，每月大约有 **1,000 人**在上面做应用。

在 Rush 里跑顺的沙箱隔离、会话流和凭据管理，后来抽出来做成了 AgentHub。这个项目入选了[火山云官方案例](https://mp.weixin.qq.com/s/Iz1qdkHW1iEIzqrEnf8Sug)，我也受邀在**火山 Force 大会**做了分享。

### 用 Agent 团队做研发和运维（2026.07 至今）

AgentHub 和 Band 的代码基本都是由一支 Agent 团队写的，发布和值班也是它们在做。团队由 Claude Code、Codex 和 opencode 的多个独立会话组成，分别负责协调、PM、开发、专用评审机代码审查、蓝绿发布和值班排障；我只负责架构设计、定规则、拍板和授权。

- **覆盖范围**：这套 AI Native 研发与运维流程已经跑在 AgentHub 和 Band 两个产品的日常迭代、蓝绿发布和线上值班上，不需要我盯着每一行改动。
- **质量门禁**：每个 PR 合并前，必须在同一个 commit 上过四道独立检查——对抗式代码审查、深度审查、变异测试和 CI。任务要部署到生产环境、回归检查通过，才算完成。
- **稳定运转**：每个角色的职责边界都写在文件里，会话重启后自动重新加载；线上排障和研发中踩过的坑直接变成角色规则或 hook，持续固化到系统里。为了把这套协作跑顺，我写了团队消息层 `kris-team`，还基于 [herdr-board](https://github.com/krislavten/herdr-board) 搭了任务看板。

### Octopus 和早期经历（2014–2025）

- **Octopus 公司级可观测平台（2021–2025，前端负责人）**：做了 4 年公司级统一可观测平台的前端架构和产品落地，覆盖 RUM、日志、Trace、告警和 LLM 可观测。后来做 AgentHub 时，追踪和评测这一块就是直接沿用了这套生产经验。同期也做过前端基建，基于 Webpack 自研 OK 构建体系替换 `vue-cli-service`，让大型 B 端项目编译提速 **50%+**，并发起公司级 Node.js 支撑小组，落地 NestJS 全栈模板。
- **团队管理与早期经历**：有最高 **9 人**研发团队管理经验。此前在**有赞**带过 5–8 人前端团队（2019–2021），负责预付卡交易主链路、自研微页面方案和小程序复杂业务 Webview 动态迭代；再之前在**白山云**（2016–2018）从 0 搭了 PB 级 S3 企业云存储管理端；早期也在**老虎证券**和**猎豹移动**做过前端研发。

## 开源项目

- **[codeontic](https://github.com/krislavten/codeontic)**：一次上线评审里，运维问：「大部分由 Agent 写的代码，你们还控制得住吗？」codeontic 就是我的回答——在代码之上维护一层机器可以核对的行为模型，每个 PR 都用确定性检查器确认代码还没偏离模型。
- **[Sparring](https://github.com/krislavten/sparring)**：跨模型对抗式代码审查工具，让另一个 AI 专门挑 Claude 写的代码里的毛病，现在是 Agent 团队合并前的必过门禁之一。
- **Agent 插件和生产系统 CLI**：[ai-sdk-provider-dsh](https://github.com/krislavten/ai-sdk-provider-dsh)、[ai-explore-review-loop-plugin](https://github.com/kanyun-inc/ai-explore-review-loop-plugin)，以及一组让 Agent 直接操作公司生产系统的 npm CLI（`octo-cli` 查可观测、`conso-cli` 做运维、`docz-cli` 读写文档、`jira-cli` 管协作）。

## 工作原则

- **从个人提效走向团队提效。** 让单个 Agent 帮个人干活只是起点，更有价值的是把 Agent 嵌进真实的业务流程里，让整个团队一起用起来。
- **靠系统门禁，不靠口头约定。** 无论是上线前的评测卡点、最小权限凭据代理，还是代码的行为校验，把「什么是对的」写成机器能核对的规则，比事后补救可靠得多。
- **一切尽量可插拔、可组合。** 平台和业务分开，流程用 Git 定义，界面和能力靠插件扩展——把变化留给业务，把稳定和治理留在平台。
- **先在自己的真实生产里跑透。** 从 Rush 抽出 AgentHub，再在 AgentHub 上做出 Band，每套工具都是先解决自己的真实问题、扛过线上流量和值班，再开放出来。

## 技术栈

- **AI & Agent**：`Claude Agent SDK` · `AI SDK` · `MCP` · `Claude Code` · `Codex` · `OpenTelemetry`
- **全栈与工程**：`TypeScript` · `Node.js` · `React` · `Next.js` · `Hono` · `PostgreSQL` · `Redis`

## 联系方式

- 邮箱：[adwerrd@hotmail.com](mailto:adwerrd@hotmail.com)
- X：[@kris_wpf](https://x.com/kris_wpf)
- 小红书：@kriiswu
