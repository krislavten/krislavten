# 你好，我是 Kris（吴鹏飞）

**Agent Infra Lead @ 猿辅导** · 北京
GitHub [@krislavten](https://github.com/krislavten) · X [@kris_wpf](https://x.com/kris_wpf)

**[English →](./README.en.md)**

> 让 Agent 从个人提效走进团队业务。我做底层的托管平台，也做面向团队的协作应用。

我在猿辅导负责 Agent 基础设施，同时也做面向业务的 Agent 应用。从最早的 **Rush**，到抽出来的托管平台 **AgentHub**，再到最近对外发布的团队协作平台 **Band**，一直在往「怎么让 Agent 真正进入业务和团队」这条路上探。

## 在做什么

### Band — 面向 AI 产物的团队协作平台

[官网](https://kanyun-ai-explore.github.io/band/) · [社区](https://github.com/kanyun-ai-explore/band-community) · [官方插件](https://github.com/kanyun-ai-explore/band-official-plugins) · [官方工坊](https://github.com/kanyun-ai-explore/band-official-workshops) · [Band Design](https://kanyun-ai-explore.github.io/band-design/)

用上 Agent 之后，个人产出效率明显提高了，但 Agent 怎么真正进入业务、帮整个团队一起提效，一直没有好办法。文档、页面、视频很快能出初稿，可团队要一起审、一起改、最后交付时，协作往往又退回到截图发群聊。

Band 是我对这个问题的尝试：

- **一切皆插件。** 查看器、面板、协作组件和产物渲染全部由插件拼装，不写死业务形态；用公开的 SDK 和 CLI 就能扩展自己的界面和能力。
- **工坊定义业务流程。** 一类工作分几个阶段、谁来审批、交付物长什么样，通过 Git 里的「工坊」配置，把 Agent 嵌进团队自己的流程里。
- **意见挂在内容上，人和 Agent 接力修改。** 直接在文档段落、图片区域或视频时间点提意见，交给 Agent 改出新版本并附改动回执，每一版都保留、随时并排对比。
- **基于托管式 Agent 平台。** 底层直接构建在 AgentHub 上，应用层专注协作体验和业务流程。

目前已对外发布，并开源了[官方插件](https://github.com/kanyun-ai-explore/band-official-plugins)、[官方工坊](https://github.com/kanyun-ai-explore/band-official-workshops)和 [Band Design](https://kanyun-ai-explore.github.io/band-design/)（44 个组件）。

### AgentHub — 企业级托管 Agent 平台

[官网](https://kanyun-ai-explore.github.io/pilot/) · [Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase)

跑起来一个 Agent 已经不难，难的是管理一批 Agent：改动没有版本和评审，效果缺少客观评估，凭据散在各处配置里，线上出了问题也说不清是哪次改动造成的。

- **Agent 即代码。** 定义以文件存在 Git 仓库里，改动走 commit、评审和流水线，可追溯、可回滚。
- **评估过了再上线。** 发布前先跑评估，同时对接模型网关做按轮计费和预算控制，靠系统卡住未经评估的版本。
- **凭据不落配置。** 模型和 MCP 凭据统一入 Vault，会话启动时冻结、运行时由网关注入；MCP 走白名单代理，调用和被拦出网全部记入审计。
- **平台与业务分开，可观测反哺评测。** 业务方只关心角色、技能和工具；沙箱预热、会话编排、多模型路由、故障归因和 Trace 可观测由平台统一提供，线上 Trace 也直接用来补充新的评估用例。

目前承接公司全部生产 Agent 流量，Rush 和 Band 都跑在上面；除编程任务外，也支持语音 Agent 以及企业微信、Slack 等渠道。[AgentHub Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase) 开源了 4 个场景的 10 个 Agent 应用。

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

请求写入状态库后立即返回，Sandbox 的申请、启动和健康检查在后台异步完成；运行时事件写回平台，通过 SSE 推给页面和 API 调用方。Agent 定义只含凭据引用，凭据在会话启动时从 Vault 冻结、运行时由网关注入。

</details>

### Rush — 企业级 AI 应用构建平台

用自然语言描述需求，直接生成带实时预览的完整 Web 应用。内部已累计 17,000+ 个项目、3,000+ 名用户；里面跑顺的沙箱隔离、会话流和凭据管理，后来抽出来做成了 AgentHub。项目入选过[火山云官方案例](https://mp.weixin.qq.com/s/Iz1qdkHW1iEIzqrEnf8Sug)，我也在火山 Force 大会做过分享。

### 用 Agent 团队做研发

AgentHub 和 Band 的日常开发、发布和值班，现在大部分由一支 Agent 团队在做。把 Claude Code、Codex 和 opencode 拆成多个独立会话，分别负责协调、PM、开发、专用评审机代码审查、蓝绿发布和值班排障；我自己负责架构设计、定规则和拍板。

- **质量门禁**：每个 PR 合并前在同一 commit 上过四道检查——对抗式代码审查、深度审查、变异测试和 CI；部署到生产且回归通过才算完成。
- **稳定运转**：角色边界和踩过的坑直接写成文件规则或 hook，会话重启自动重载。为此写了团队消息层 `kris-team`，并基于 [herdr-board](https://github.com/krislavten/herdr-board) 搭了任务看板。

### 之前：Octopus

转做 Agent 之前，花了四年负责公司级统一可观测平台 **Octopus**（覆盖 RUM、日志、Trace、告警和 LLM 可观测）。后来做 AgentHub 时，追踪和评测这一块直接沿用了这套生产里的经验。

## 开源项目

- **[codeontic](https://github.com/krislavten/codeontic)**：一次上线评审里，运维问：「大部分由 Agent 写的代码，你们还控制得住吗？」codeontic 是我的回答——在代码之上维护一层机器可核对的行为模型，每个 PR 用确定性检查器确认代码没有偏离。
- **[Sparring](https://github.com/krislavten/sparring)**：跨模型对抗式代码审查工具，让另一个 AI 专门挑 Claude 写的代码里的毛病，也是我们合并前的必过门禁之一。
- **Agent 插件与生产 CLI**：[ai-sdk-provider-dsh](https://github.com/krislavten/ai-sdk-provider-dsh)、[ai-explore-review-loop-plugin](https://github.com/kanyun-inc/ai-explore-review-loop-plugin)，以及一组让 Agent 操作生产系统的 npm CLI（`octo-cli`、`conso-cli`、`docz-cli`、`jira-cli`）。

## 一些原则

- **从个人提效走向团队提效。** 让单个 Agent 帮个人干活只是起点，更有价值的是把 Agent 嵌进真实业务流程里，让整个团队一起用起来。
- **靠系统门禁，不靠口头约定。** 无论是上线前的评测卡点、凭据代理，还是代码的行为校验，把「什么是对的」写成机器能核对的规则，比事后补救可靠得多。
- **一切尽量可插拔、可组合。** 平台和业务分开，流程用 Git 定义，界面和能力靠插件扩展——把变化留给业务，把稳定和治理留在平台。
- **先在自己的真实生产里跑透。** 从 Rush 抽出 AgentHub，再在 AgentHub 上做出 Band，每套工具都是先解决自己的真实问题、扛过线上流量和值班，再开放出来。

## 常用技术

`TypeScript` · `Node.js` · `React` · `Next.js` · `Hono` · `PostgreSQL` · `Redis`
`Claude Agent SDK` · `AI SDK` · `MCP` · `Claude Code` · `Codex` · `OpenTelemetry`

## 找我

- 邮箱：[adwerrd@hotmail.com](mailto:adwerrd@hotmail.com)
- X：[@kris_wpf](https://x.com/kris_wpf)
- 小红书：@kriiswu
