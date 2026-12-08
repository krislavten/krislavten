# 你好，我是 Kris（吴鹏飞）

**AI Infra Lead @ 猿辅导（看云 / Kanyun）** · 北京
GitHub [@krislavten](https://github.com/krislavten) · X [@kris_wpf](https://x.com/kris_wpf)

**[English →](./README.md)**

> 我做 Agent 应用，也做支撑它们的平台；写代码和运维的是一支 Agent 团队。

我在猿辅导负责 AI 基础设施，兼顾平台架构、产品定义与生产运维。应用侧是企业级 AI 应用构建平台 **Rush**，以及面向 AI 产出物的团队协作平台 **Band**；平台侧是企业级托管 Agent 平台 **AgentHub**。Rush 中验证成熟的经验沉淀为 AgentHub 底座能力，AgentHub 又支撑我个人 Solo 带着 Agent 团队在一个月内把 Band 从 0 到 1 交付上线。

我也是 Agent 的重度用户，每月消耗超过 **2,000 亿 token**。2026 年 9 至 11 月，我的 Agent 团队在 AgentHub 和 Band 共合入 **5,500+ 个 PR**，并承担双产品的发布与线上值班。我的工作重心转向架构设计、规则制定、最终决策与授权。

## 代表工作

### AgentHub：企业级托管 Agent 平台（2026.01 至今，产品发起人 · 研发/运维负责人）

[官网](https://kanyun-ai-explore.github.io/pilot/) · [Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase)

**要解决的问题：** 跑起来一个 Agent 已经不难，难的是管理一批 Agent。改动没有版本和评审，效果好坏没有客观评估，凭据散落在各处配置中，生产环境出了问题也说不清是哪次改动造成的。

**关键决策：**

- **Agent 即代码（GitOps）。** Agent 定义以文件形式存放在 Git 仓库中，每次改动都经过 commit、评审和流水线，可以追溯和回滚。
- **评估是上线的前提。** 每个版本先评估，再部署到生产环境；对接模型网关同步价格表，实现按轮精确计费与评测预算上限。目标是由系统强制执行「未经评估的版本不能上线」，而不是依靠流程约定。
- **零信任凭据与出网审计。** 模型服务与 MCP 凭据统一存入 Vault，会话启动冻结、运行时由网关注入，Agent 定义中只保存引用。MCP 白名单代理对配置变更、调用和被拒出网全量留痕审计。
- **平台与业务分离。** 业务方只负责角色、技能和业务工具；运行环境、按会话/按轮动态选模与凭证签发、上游限流/额度/凭据失败归因、项目误删 7 天恢复和会话管理由平台统一提供。模型不绑定厂商。
- **可观测是独立模块。** 会话、事件和 Trace 不只用于排障，也是新评估用例的来源。

**结果：**

- 平台已承接 **100% 生产 Agent 流量**，Rush 与 Band 均运行在其之上。
- 2026 年 11 月末周生产数据：**2,451** 生产轮次、周成功率 **98.72%**、活跃会话 **1,803**。
- 除编程类任务外，平台还支持语音 Agent（语音输入输出和实时语音对话），并可接入企业微信、Slack 等对话渠道。
- [AgentHub Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase) 开源了电商、在线教育、语言学习和生产值班 **4 个场景的 10 个 Agent 应用**，覆盖导购、上课、作业批改、英语实时语音对话和值班巡检，Agent 定义、业务工具和界面源码全部公开。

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

请求写入状态库后立即返回。Sandbox 的申请、启动和健康检查由后台编排完成；运行时事件写回平台，再通过 SSE 推送给页面和 API 调用方。Agent 定义中只包含凭据引用，凭据从 Vault 在会话启动时冻结、运行时由网关注入，并对 MCP 调用与被拒出网全量审计。

</details>

### Band：面向 AI 产出物的团队协作平台（2026.10 至今，产品发起人 · 个人 Solo）

[官网](https://kanyun-ai-explore.github.io/band/) · [社区仓库](https://github.com/kanyun-ai-explore/band-community)

**要解决的问题：** Agent 已经能产出文档、页面和视频，但团队围绕这些产物的协作依然停留在截图和群聊里。

**产品形态：** 「人 + Agent 围绕同一产物」的标注、修订、版本对比与审批交付工作台。Git 定义流程，插件扩展产物渲染，底层完全复用 AgentHub 托管会话。

**交付进展：** 个人 Solo 负责产品、研发与运维，驱动多 Agent 团队 **1 个月从 0 到 1 交付约 3,500 个 PR**；2026 年 11 月上线生产内测、12 月正式对外发布，覆盖分享导出、评论并入对话、资料库、GitLab MR / 检查交付、移动端、视频工坊及 CLI。

### Rush：企业级 AI 应用构建平台（2025–2026，产品发起人 · 研发/运维整体负责人）

用户用自然语言描述需求，Rush 生成带实时预览的完整 Web 应用。截至 2026 年 6 月，公司内部累计超过 **17,000 个项目**、**3,000 名用户**、**50 万+ 消息**，沉淀 **400+ Agent**，每月约 **1,000 人**在平台上创建项目。2026 年上半年，我在 Rush 仓库提交了 **512 个 PR**，并将验证成熟的沙箱隔离、会话流与凭据管理经验沉淀为 AgentHub 底座。项目入选[火山云官方案例](https://mp.weixin.qq.com/s/Iz1qdkHW1iEIzqrEnf8Sug)，我也作为演讲嘉宾出席了**火山 Force 大会**。

### 用 Agent 团队做研发与运维（2026.07 至今）

AgentHub 和 Band 的代码几乎都由一支 Agent 团队编写并参与运维。团队由独立的 Claude Code、Codex 和 opencode 会话组成，分别承担协调、PM、执行、专用评审机代码审查、蓝绿发布与值班排障；我负责架构设计、规则制定、最终决策与授权。

- **产出**：2026 年 9 至 11 月，这支团队共合入 **5,500+ 个 PR**（AgentHub 约 **2,050** 个、Band 约 **3,500** 个），并承担双产品的线上发布与值班。
- **质量**：每个 PR 合并前，必须在同一个 commit 上通过四道独立检查——对抗式代码审查、深度审查、变异测试和 CI。任务部署到生产环境且回归检查通过，才算完成。
- **稳定运转**：每个角色的职责边界写在文件中，会话重启后自动重新加载；团队犯过的错记录为规则，写入角色文件或 hook。为此，我编写了团队消息层 `kris-team`，并基于 [herdr-board](https://github.com/krislavten/herdr-board) 的 fork 搭建了任务看板。

### Octopus 与早期经历（2014–2025）

- **Octopus 公司级可观测平台（2021–2025，前端负责人）**：全面负责覆盖 RUM、日志、Trace、告警与 LLM 可观测的公司级统一可观测平台前端架构与产品落地，并将生产级可观测实践迁移至 AgentHub 追踪与评测闭环。同期主导自研 Webpack 构建体系 OK 替换 `vue-cli-service`（大型 B 端编译提速 **50%+**），并发起公司级 Node.js 支撑小组，落地 NestJS 全栈模板。
- **早期经历**：曾任**有赞**前端 TL（2019–2021，带 5–8 人团队负责预付卡交易主链路、自研微页面方案与小程序 Webview 动态迭代）与**白山云**前端 TL（2016–2018，主导 PB 级 S3 企业云存储管理端 0→1 建设），早期就职于**老虎证券**与**猎豹移动**。

## 开源项目

- **[codeontic](https://github.com/krislavten/codeontic)**：一次上线评审中，运维问：「大部分由 Agent 写的代码，你们还控制得住吗？」codeontic 是我的回答：在代码之上维护一层机器可核对的行为模型，每个 PR 都由确定性检查器核对代码是否仍然符合模型。
- **[Sparring](https://github.com/krislavten/sparring)**：跨模型对抗式代码审查工具，让另一个 AI 专门审查 Claude 写的代码并找出缺陷，是 Agent 团队的合并必过门禁之一。
- **[OpenRush](https://github.com/kanyun-rush/open-rush)**：开源、可自部署的 Claude Code 托管 Agent 平台。
- **[cowork-mdm](https://github.com/krislavten/cowork-mdm)**：Claude Desktop 的企业批量部署工具。
- **Agent 插件与生产系统 CLI**：[ai-sdk-provider-dsh](https://github.com/krislavten/ai-sdk-provider-dsh)、[ai-explore-review-loop-plugin](https://github.com/kanyun-inc/ai-explore-review-loop-plugin)，以及一组让 Agent 操作公司生产系统的 npm CLI（`octo-cli` 可观测、`conso-cli` 运维、`docz-cli` 文档、`jira-cli` 协作）。

## 工作原则

- **Agent 写代码已成定局。** 因此「控制住代码」不再意味着「有人读过每一行」，而是「系统应该如何运转，写在机器可核对的地方」。
- **先定义怎样算对，再交给 Agent。** 验收标准、合并规则和角色边界都写成文件，由脚本执行，不依赖记忆。
- **规则来自真实的错误。** 每条规则都应能说明是哪一次错误促成的。
- **工具自己造，也自己用。** AgentHub、Band 和团队工具都由 Agent 编写，我每天都在使用。

## 技术栈

- **AI & Agent**：`Claude Agent SDK` · `AI SDK` · `MCP` · `Claude Code` · `Codex` · `OpenTelemetry`
- **全栈与云原生**：`TypeScript` · `Node.js` · `React` · `Next.js` · `Hono` · `PostgreSQL` · `Redis` · `Docker` · `Kubernetes`

## 联系方式

- 邮箱：[adwerrd@hotmail.com](mailto:adwerrd@hotmail.com)
- X：[@kris_wpf](https://x.com/kris_wpf)
- 小红书：@kriiswu
