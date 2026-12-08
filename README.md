# 你好，我是 Kris（吴鹏飞）

**AI Infra Lead @ 猿辅导（看云 / Kanyun）** · 北京
GitHub [@krislavten](https://github.com/krislavten) · X [@kris_wpf](https://x.com/kris_wpf)

**[English →](./README.en.md)**

> 我做 Agent 应用，也做支撑它们的底座；写代码、发版本和值班的，是一支 Agent 团队。

我在猿辅导负责 AI 基础设施，做的事围绕一条闭环展开：先落地企业级 AI 应用平台 **Rush**，把里面跑通的沙箱、会话和凭据能力沉淀成托管 Agent 平台 **AgentHub**；再用 AgentHub，一个人带着 Agent 团队用一个月把 AI 产物协作平台 **Band** 从 0 做到上线。

我也是重度 Agent 用户，每月消耗超过 **2,000 亿 token**。2026 年 9 到 11 月，我的 Agent 团队在 AgentHub 和 Band 共合入 **5,500+ 个 PR**，同时扛起了双产品的蓝绿发布和线上值班。我现在几乎不手写代码，重心放在系统架构、规则约束和最终拍板。

## 代表工作

### AgentHub：企业级托管 Agent 平台（2026.01 至今，产品发起人 · 研发/运维负责人）

[官网](https://kanyun-ai-explore.github.io/pilot/) · [Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase)

**要解决的问题：** 跑起一个 Agent 已经不难，难的是管理一批 Agent——改动没有版本和评审，效果好坏缺少客观度量，凭据散落在各处配置里，线上出了问题也说不清是哪次变更造成的。

**关键设计：**

- **Agent 即代码（GitOps）。** Agent 定义以文件形式存在 Git 仓库里，每次改动都经过 commit、评审和流水线，可追溯、可回滚。
- **先评估，再上线。** 版本发布前必须经过评测；平台同步模型网关价格表，支持按轮精确计费与评测预算上限，用系统门禁而非口头约定守住「未经评估不上线」。
- **零信任凭据与出网审计。** 模型和 MCP 凭据统一入 Vault，会话启动时冻结、运行时由网关注入，Agent 定义里只留引用、不落明文；MCP 白名单代理对配置变更、每次调用和被拒出网全量留痕审计。
- **平台与业务解耦。** 业务方只关心角色、技能和业务工具；运行时、按会话/按轮路由选模、上游限流与凭据故障归因、项目误删 7 天恢复等底座能力全部由平台统一托管，不绑定模型厂商。
- **可观测反哺评测。** 会话、事件和 Trace 独立成模块——不只拿来排障，更直接沉淀为下一轮评测用例。

**生产结果：**

- 已承接 **100% 生产 Agent 流量**，Rush 和 Band 均运行在其之上。
- 2026 年 11 月末周生产数据：**2,451** 生产轮次、**98.72%** 周成功率、**1,803** 活跃会话。
- 除编程任务外，支持语音 Agent（语音输入输出与实时语音对话），并接入企业微信、Slack 等对话渠道。
- [AgentHub Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase) 开源了电商、在线教育、语言学习与生产值班 **4 个场景的 10 个 Agent 应用**（导购、上课、作业批改、英语实时语音对话、值班巡检），定义、业务工具与前端源码全部公开。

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

请求写入状态库后立即返回，Sandbox 的申请、启动与健康检查交由后台编排完成；运行时事件持续写回平台，并通过 SSE 推送给页面和 API 调用方。Agent 定义仅保存凭据引用，凭据在会话启动时从 Vault 冻结、运行时由网关注入，所有 MCP 调用与被拒出网全量留痕审计。

</details>

### Band：面向 AI 产出物的团队协作平台（2026.10 至今，产品发起人 · 个人 Solo）

[官网](https://kanyun-ai-explore.github.io/band/) · [社区仓库](https://github.com/kanyun-ai-explore/band-community)

**要解决的问题：** Agent 已经能直接产出文档、页面和视频，但团队围绕这些产物的协作还停留在「截图发群聊」。

**产品形态：** 一个「人 + Agent 围绕同一产物协作」的工作台——支持在线标注、修订、版本对比与审批交付。流程用 Git 定义，产物渲染靠插件扩展，底层直接复用 AgentHub 托管会话。

**交付结果：** 我一个人负责产品、研发和运维，带着多 Agent 团队用 **1 个月从 0 做到 1（约 3,500 个 PR）**；2026 年 11 月上线生产内测、12 月正式对外发布，完整交付分享导出、评论并入对话、资料库、GitLab MR / 检查交付、移动端、视频工坊与 CLI。

### Rush：企业级 AI 应用构建平台（2025–2026，产品发起人 · 研发/运维整体负责人）

用自然语言描述需求，直接生成带实时预览的完整 Web 应用。截至 2026 年 6 月，公司内部累计生成 **17,000+ 个项目**、服务 **3,000+ 名用户**、产生 **50 万+ 条消息**、沉淀 **400+ 个 Agent**，月活建站约 **1,000 人**。

2026 年上半年我在 Rush 提交了 **512 个 PR**，并把跑通的沙箱隔离、会话流和凭据管理抽离沉淀为 AgentHub 底座。项目入选[火山云官方案例](https://mp.weixin.qq.com/s/Iz1qdkHW1iEIzqrEnf8Sug)，我也受邀在**火山 Force 大会**做了分享。

### 用 Agent 团队做研发与运维（2026.07 至今）

AgentHub 和 Band 的代码几乎全由一支 Agent 团队完成，连发布和值班也是。我把 Claude Code、Codex 和 opencode 拆成多个独立会话，各司其职——协调、PM、执行、专用评审机代码审查、蓝绿发布和值班排障；我自己只做三件事：定架构、立规矩、做拍板与授权。

- **产出**：2026 年 9 到 11 月共合入 **5,500+ 个 PR**（AgentHub 约 **2,050** 个、Band 约 **3,500** 个），同期承担双产品的线上发布与值班。
- **质量门禁**：每个 PR 合并前必须在同一 commit 上连过四关——对抗式代码审查、深度审查、变异测试和 CI；部署到生产且回归通过，才算交付完成。
- **稳定运转**：角色边界写成文件，会话重启自动重载；团队踩过的坑直接沉淀成角色规则或 hook，不靠记忆。为此自研了团队消息层 `kris-team`，并基于 [herdr-board](https://github.com/krislavten/herdr-board) 搭建了任务看板。

### Octopus 与早期经历（2014–2025）

- **Octopus 公司级可观测平台（2021–2025，前端负责人）**：用 4 年搭建并演进公司级统一可观测平台前端，覆盖 RUM、日志、Trace、告警与 LLM 可观测；后来这套生产可观测实践也直接带进了 AgentHub 的追踪与评测闭环。同期基于 Webpack 自研 OK 构建体系替代 `vue-cli-service`（大型 B 端编译提速 **50%+**），并发起公司级 Node.js 支撑小组，落地 NestJS 全栈模板。
- **更早之前**：在**有赞**带 5–8 人前端团队（2019–2021，负责预付卡交易主链路、自研微页面方案与小程序 Webview 动态迭代），在**白山云**从 0 搭建 PB 级 S3 企业云存储管理端（2016–2018），早期也曾在**老虎证券**和**猎豹移动**做前端研发。

## 开源项目

- **[codeontic](https://github.com/krislavten/codeontic)**：一次上线评审中，运维问：「大部分由 Agent 写的代码，你们还控制得住吗？」codeontic 是我的回答——在代码之上维护一层机器可核对的行为模型，每个 PR 都由确定性检查器核验实现是否仍符合模型。
- **[Sparring](https://github.com/krislavten/sparring)**：跨模型对抗式代码审查工具，让另一个 AI 专门给 Claude 写的代码挑刺，现已是 Agent 团队合并前的必过门禁。
- **[OpenRush](https://github.com/kanyun-rush/open-rush)**：开源、可自部署的 Claude Code 托管 Agent 平台。
- **[cowork-mdm](https://github.com/krislavten/cowork-mdm)**：Claude Desktop 的企业批量部署工具。
- **Agent 插件与生产系统 CLI**：[ai-sdk-provider-dsh](https://github.com/krislavten/ai-sdk-provider-dsh)、[ai-explore-review-loop-plugin](https://github.com/kanyun-inc/ai-explore-review-loop-plugin)，以及一组让 Agent 直接操作生产系统的 npm CLI（`octo-cli` 可观测、`conso-cli` 运维、`docz-cli` 文档、`jira-cli` 协作）。

## 工作原则

- **Agent 写代码已成定局。** 「控制住代码」不再意味着「有人读过每一行」，而是「系统该怎么运转，写在机器能核对的地方」。
- **先定义怎样算对，再交给 Agent。** 验收标准、合并规则和角色边界全写成文件、靠脚本执行，不依赖人的记忆。
- **每条规则都要能追溯到真实踩过的坑。** 没有真实故障背书的约束，迟早沦为形式。
- **工具自己造，也自己用。** AgentHub、Band 和团队工具都由 Agent 编写，我自己每天都在用。

## 技术栈

- **AI & Agent**：`Claude Agent SDK` · `AI SDK` · `MCP` · `Claude Code` · `Codex` · `OpenTelemetry`
- **全栈与云原生**：`TypeScript` · `Node.js` · `React` · `Next.js` · `Hono` · `PostgreSQL` · `Redis` · `Docker` · `Kubernetes`

## 联系方式

- 邮箱：[adwerrd@hotmail.com](mailto:adwerrd@hotmail.com)
- X：[@kris_wpf](https://x.com/kris_wpf)
- 小红书：@kriiswu
