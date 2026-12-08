# Hi, I'm Kris (Pengfei Wu)

**Agent Infra Lead @ Yuanfudao (猿辅导)** · Beijing
GitHub [@krislavten](https://github.com/krislavten) · X [@kris_wpf](https://x.com/kris_wpf)

**[中文版本 →](./README.md)**

> Bringing agents from individual productivity into team workflows. I build the managed platform underneath and the collaboration apps on top.

I lead agent infrastructure at Yuanfudao and also build business-facing agent apps. From **Rush**, to the managed platform **AgentHub** extracted out of it, to **Band** — our team collaboration platform for AI-generated artifacts — most of my work has been around one question: how agents actually fit into real team workflows.

## What I'm Working On

### Band — team collaboration for AI-generated artifacts

[Website](https://kanyun-ai-explore.github.io/band/) · [Community](https://github.com/kanyun-ai-explore/band-community) · [Official Plugins](https://github.com/kanyun-ai-explore/band-official-plugins) · [Official Workshops](https://github.com/kanyun-ai-explore/band-official-workshops) · [Band Design](https://kanyun-ai-explore.github.io/band-design/)

Agents have made individuals much faster, yet bringing agents into real business workflows so a whole team moves faster together is still an unsolved problem. Docs, pages and videos get drafted in minutes, but the moment a team needs to review, iterate and ship them, collaboration falls back to screenshots in group chats.

Band is my take on this:

- **Everything is a plugin.** Viewers, panels, collaboration widgets and artifact renderers are all composed from plugins rather than hardcoded; anyone can extend UI and capabilities with the public SDK and CLI.
- **Workshops define workflows.** Stages, approvals and deliverable formats live in Git as "workshops," embedding agents into a team's actual process.
- **Comments anchored to content, iterated by humans and agents.** Comment directly on a paragraph, image region or video timestamp, hand changes to an agent that returns a new version with receipts, and compare any saved revision side by side.
- **Built on a managed-agent platform.** Runs directly on AgentHub so the app layer stays focused on collaboration and workflows.

Band is now publicly released alongside open-source [official plugins](https://github.com/kanyun-ai-explore/band-official-plugins), [official workshops](https://github.com/kanyun-ai-explore/band-official-workshops) and [Band Design](https://kanyun-ai-explore.github.io/band-design/) (44 components).

### AgentHub — enterprise managed-agent platform

[Website](https://kanyun-ai-explore.github.io/pilot/) · [Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase)

Getting one agent running is no longer hard; managing a fleet of them is. Changes lack versioning and review, quality has no objective bar, secrets sprawl across configs, and when production breaks nobody can trace which change caused it.

- **Agents as code.** Definitions live as files in Git; every change goes through commit, review and a pipeline, traceable and rollbackable.
- **Evaluate before shipping.** Versions pass evaluation before production, with per-turn billing and budget limits synced from the model gateway so the system blocks unevaluated releases.
- **No secrets in configs.** Model and MCP credentials live in Vault, freeze on session start and get injected by the gateway at runtime; an MCP allowlist proxy audits calls and blocked egress.
- **Platform and business separated; observability feeds evals.** Business teams own roles, skills and tools; the platform handles sandbox warm pools, session orchestration, multi-model routing, error attribution and traces that feed directly back into new eval cases.

AgentHub serves 100% of our production agent traffic — both Rush and Band run on it — and supports voice agents as well as WeCom and Slack channels. [AgentHub Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase) open-sources 10 agent apps across 4 scenarios.

<details>
<summary>Runtime architecture</summary>

```mermaid
flowchart LR
    subgraph IN["Entry"]
        UI["Console / hosted chat"]
        SDK["SDK / API"]
        GIT["Repo push → Pipeline"]
        CH["Schedules / chat channels"]
    end
    CP["Control plane<br/>auth · validate · create Session · enqueue"]
    DB[("PostgreSQL<br/>state · events · startup jobs")]
    CW["Control worker<br/>acquire / bind Sandbox · warm pool"]
    subgraph SB["Kanyun Sandbox"]
        RT["Runtime<br/>Claude Code / Codex / live"]
        PA["pod-agent<br/>Git · model · object-storage proxy"]
    end
    GW["Credential gateway<br/>MCP proxy · allowlist · Vault injection · audit"]
    UP["Model services · MCP · repos"]
    IN --> CP --> DB --> CW --> SB
    RT --> GW --> UP
    PA --> UP
    RT -. events .-> DB
    DB -. SSE / status .-> IN
```

Requests write to the state store and return immediately while sandbox acquisition, startup and health checks run asynchronously in the background. Runtime events write back to the platform and stream to pages and API callers over SSE. Agent definitions hold only credential references; secrets freeze from Vault on session start and get injected at runtime by the gateway.

</details>

### Rush — enterprise AI app platform

Describe what you want in natural language and Rush generates a complete web app with live preview. Internally it has grown to 17,000+ projects and 3,000+ users; the sandboxing, session streaming and credential patterns proven in Rush were later extracted into AgentHub. Featured as a [Volcengine official case study](https://mp.weixin.qq.com/s/Iz1qdkHW1iEIzqrEnf8Sug), and I shared the story at Volcengine Force.

### Building with an agent team

Day-to-day development, releases and on-call for AgentHub and Band are mostly handled by a team of agents — independent Claude Code, Codex and opencode sessions split across coordination, PM, coding, dedicated review machines, blue-green deploys and troubleshooting, while I focus on architecture, rules and final calls.

- **Quality gates:** every PR must pass four checks on the same commit before merge — adversarial review, deep review, mutation testing and CI — and a task is only done once deployed with regression checks green.
- **Stable operation:** role boundaries and past mistakes live as files and hooks reloaded automatically on restart. Built `kris-team` (messaging layer) and a task board forked from [herdr-board](https://github.com/krislavten/herdr-board).

### Before this: Octopus

Before moving into agents, I spent four years leading the frontend of **Octopus**, our company-wide observability platform (RUM, logs, traces, alerts and LLM observability). When building AgentHub later, its tracing and evaluation setup grew straight out of that production experience.

## Open Source

- **[codeontic](https://github.com/krislavten/codeontic)** — At a deploy review, ops asked: "do you still have control over code that agents mostly wrote?" codeontic is my answer: a machine-checkable behavioral model above the code, verified deterministically on every PR.
- **[Sparring](https://github.com/krislavten/sparring)** — cross-model adversarial code review: a second AI dedicated to finding flaws in Claude's code, now one of our required merge gates.
- **Agent plugins & production CLIs** — [ai-sdk-provider-dsh](https://github.com/krislavten/ai-sdk-provider-dsh), [ai-explore-review-loop-plugin](https://github.com/kanyun-inc/ai-explore-review-loop-plugin), and a set of npm CLIs for operating production systems (`octo-cli`, `conso-cli`, `docz-cli`, `jira-cli`).

## Principles

- **From individual productivity to team workflows.** Helping one person work faster is only the start; the real value is embedding agents into real workflows so the whole team moves faster together.
- **System gates over verbal agreements.** Whether it's pre-release evals, credential proxies or behavioral code checks, encoding "what's right" into machine-checked rules beats cleaning up afterward.
- **Keep everything pluggable and composable.** Separate platform from business, define workflows in Git, and build UI and capabilities as plugins — leaving change to the business and stability to the platform.
- **Prove it in your own production first.** AgentHub came out of Rush, and Band was built on AgentHub — every tool solves our own real problems and survives production before opening up.

## Stack

`TypeScript` · `Node.js` · `React` · `Next.js` · `Hono` · `PostgreSQL` · `Redis`
`Claude Agent SDK` · `AI SDK` · `MCP` · `Claude Code` · `Codex` · `OpenTelemetry`

## Contact

- Email — [adwerrd@hotmail.com](mailto:adwerrd@hotmail.com)
- X — [@kris_wpf](https://x.com/kris_wpf)
- 小红书 — @kriiswu
