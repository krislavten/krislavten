# 你好，我是 Kris（吴鹏飞）

**AI Infra Lead @ 猿辅导（看云 / Kanyun）** · 北京
GitHub [@krislavten](https://github.com/krislavten) · X [@kris_wpf](https://x.com/kris_wpf)

**[English →](./README.en.md)**

> 我做 Agent 应用，也做底层平台；开发、发布和值班，现在主要由一支 Agent 团队来做。

我在猿辅导负责 AI 基础设施，同时也做面向业务的 Agent 应用。最先做的是企业 AI 应用平台 **Rush**；后面把 Rush 里跑通的沙箱、会话和凭据管理抽出来，做成了企业级托管 Agent 平台 **AgentHub**。有了这个平台之后，我一个人带着 Agent 团队，用一个月做出了面向 AI 产物的协作平台 **Band**。

我也是 Agent 的重度用户，每月消耗超过 **2,000 亿 token**。2026 年 9 到 11 月，我的 Agent 团队在 AgentHub 和 Band 两个仓库共合入 **5,500+ 个 PR**，同时负责两个产品的发布和线上值班。我现在很少自己写代码，主要精力放在架构设计、定规则和做决策。

## 代表工作

### AgentHub：企业级托管 Agent 平台（2026.01 至今，产品发起人 · 研发/运维负责人）

[官网](https://kanyun-ai-explore.github.io/pilot/) · [Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase)

**要解决的问题：** 跑起来一个 Agent 已经不难，难的是管理一批 Agent。改动没有版本和评审，效果好坏没有客观评估，凭据散落在各处配置里，线上出了问题也说不清是哪次改动造成的。

**关键决策：**

- **Agent 即代码。** Agent 定义以文件形式存放在 Git 仓库里，每次改动都走 commit、评审和流水线，可以追溯，也能随时回滚。
- **评估过了再上线。** 每个版本先跑评估，再发到生产环境；平台同步模型网关价格表，按轮计费并控制评测预算，靠系统而不是口头约定来卡住「未经评估的版本不能上线」。
- **零信任凭据和出网审计。** 模型服务和 MCP 的凭据统一存进 Vault，会话启动时冻结、运行时由网关注入，Agent 定义里只留引用、不存明文。MCP 走白名单代理，配置变更、每次调用和被拦截的出网请求都会记入审计日志。
- **平台和业务分开。** 业务方只负责角色、技能和业务工具；运行环境、按会话或按轮选模型、上游限流和凭据报错归因、项目误删 7 天恢复这些通用能力，全由平台提供。模型也不绑定单一厂商。
- **可观测独立成模块。** 会话、事件和 Trace 不只用来排障，也是持续补充评估用例的来源。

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

### Band：面向 AI 产物的团队协作平台（2026.10 至今，产品发起人 · 个人 Solo）

[官网](https://kanyun-ai-explore.github.io/band/) · [社区仓库](https://github.com/kanyun-ai-explore/band-community)

**要解决的问题：** Agent 已经能直接产出文档、页面和视频，但大家拿到这些产物之后，协作方式还是截图发群聊。

**怎么做的：** 做一个「人和 Agent 围绕同一份产物协作」的工作台，支持直接标注、修改、看版本差异和审批交付。流程用 Git 定义，产物渲染通过插件扩展，底层直接跑在 AgentHub 的托管会话上。

**结果：** 产品、研发和运维都由我一个人带着 Agent 团队来做，**1 个月从 0 做到 1，合入约 3,500 个 PR**。2026 年 11 月上线生产内测，12 月正式对外发布，功能包括分享导出、评论并入对话、资料库、GitLab MR 和检查交付、移动端、视频工坊以及 CLI。

### Rush：企业级 AI 应用构建平台（2025–2026，产品发起人 · 研发/运维负责人）

用户用自然语言描述需求，Rush 生成带实时预览的完整 Web 应用。截至 2026 年 6 月，公司内部累计创建了 **17,000+ 个项目**、覆盖 **3,000+ 名用户**、产生 **50 万+ 条消息**、积累了 **400+ 个 Agent**，每月大约有 **1,000 人**在上面做应用。

2026 年上半年我在 Rush 仓库提了 **512 个 PR**，也把里面跑顺的沙箱隔离、会话流和凭据管理抽出来，做成了后面的 AgentHub。这个项目入选了[火山云官方案例](https://mp.weixin.qq.com/s/Iz1qdkHW1iEIzqrEnf8Sug)，我也受邀在**火山 Force 大会**做了分享。

### 用 Agent 团队做研发和运维（2026.07 至今）

AgentHub 和 Band 的代码基本都是由一支 Agent 团队写的，发布和值班也是它们在做。团队由 Claude Code、Codex 和 opencode 的多个独立会话组成，分别负责协调、PM、开发、专用评审机代码审查、蓝绿发布和值班排障；我只负责架构设计、定规则、拍板和授权。

- **产出**：2026 年 9 到 11 月，团队共合入 **5,500+ 个 PR**（AgentHub 约 **2,050** 个，Band 约 **3,500** 个），同时承担两个产品的线上发布和值班。
- **质量**：每个 PR 合并前，必须在同一个 commit 上过四道独立检查——对抗式代码审查、深度审查、变异测试和 CI。任务要部署到生产环境、回归检查通过，才算完成。
- **稳定运转**：每个角色的职责边界都写在文件里，会话重启后自动重新加载；团队犯过的错直接记成规则，写进角色文件或 hook。为了把这套协作跑顺，我写了团队消息层 `kris-team`，还基于 [herdr-board](https://github.com/krislavten/herdr-board) 搭了任务看板。

### Octopus 和早期经历（2014–2025）

- **Octopus 公司级可观测平台（2021–2025，前端负责人）**：做了 4 年公司级统一可观测平台的前端架构和产品落地，覆盖 RUM、日志、Trace、告警和 LLM 可观测。后来做 AgentHub 时，追踪和评测这一块就是直接沿用了这套生产经验。同期也做过前端基建，基于 Webpack 自研 OK 构建体系替换 `vue-cli-service`，让大型 B 端项目编译提速 **50%+**，并发起公司级 Node.js 支撑小组，落地 NestJS 全栈模板。
- **更早之前**：在**有赞**带过 5–8 人的前端团队（2019–2021），负责预付卡交易主链路，自研了微页面方案，也在小程序里落了复杂业务的 Webview 动态迭代；再之前在**白山云**（2016–2018）从 0 搭了 PB 级 S3 企业云存储管理端；早期也在**老虎证券**和**猎豹移动**做过前端研发。

## 开源项目

- **[codeontic](https://github.com/krislavten/codeontic)**：一次上线评审里，运维问：「大部分由 Agent 写的代码，你们还控制得住吗？」codeontic 就是我的回答——在代码之上维护一层机器可以核对的行为模型，每个 PR 都用确定性检查器确认代码还没偏离模型。
- **[Sparring](https://github.com/krislavten/sparring)**：跨模型对抗式代码审查工具，让另一个 AI 专门挑 Claude 写的代码里的毛病，现在是 Agent 团队合并前的必过门禁之一。
- **[OpenRush](https://github.com/kanyun-rush/open-rush)**：开源、可自部署的 Claude Code 托管 Agent 平台。
- **[cowork-mdm](https://github.com/krislavten/cowork-mdm)**：Claude Desktop 的企业批量部署工具。
- **Agent 插件和生产系统 CLI**：[ai-sdk-provider-dsh](https://github.com/krislavten/ai-sdk-provider-dsh)、[ai-explore-review-loop-plugin](https://github.com/kanyun-inc/ai-explore-review-loop-plugin)，以及一组让 Agent 直接操作公司生产系统的 npm CLI（`octo-cli` 查可观测、`conso-cli` 做运维、`docz-cli` 读写文档、`jira-cli` 管协作）。

## 工作原则

- **Agent 写代码已成定局。** 所以「控制住代码」不再意味着「有人读过每一行」，而是「系统该怎么运转，写在机器能核对的地方」。
- **先定义怎样算对，再交给 Agent。** 验收标准、合并规则和角色边界都写成文件、由脚本执行，不靠人记。
- **规则来自真实的错误。** 每条规则都应该能说清楚，是哪一次出错促成的。
- **工具自己造，也自己用。** AgentHub、Band 和这套团队工具都由 Agent 编写，我自己每天都在用。

## 技术栈

- **AI & Agent**：`Claude Agent SDK` · `AI SDK` · `MCP` · `Claude Code` · `Codex` · `OpenTelemetry`
- **全栈与云原生**：`TypeScript` · `Node.js` · `React` · `Next.js` · `Hono` · `PostgreSQL` · `Redis` · `Docker` · `Kubernetes`

## 联系方式

- 邮箱：[adwerrd@hotmail.com](mailto:adwerrd@hotmail.com)
- X：[@kris_wpf](https://x.com/kris_wpf)
- 小红书：@kriiswu
