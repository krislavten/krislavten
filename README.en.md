# Hi, I'm Kris (Pengfei Wu)

**AI Infra Lead @ Yuanfudao (猿辅导 / Kanyun)** · Beijing
GitHub [@krislavten](https://github.com/krislavten) · X [@kris_wpf](https://x.com/kris_wpf)

**[中文版本 →](./README.md)**

> I build agent apps and the platform under them; coding, releases and on-call are now mostly handled by a team of agents.

I lead AI infrastructure at Yuanfudao and also build business-facing agent apps. I started with **Rush**, an enterprise AI app builder, then pulled the sandbox, stateful session and credential pieces that worked in Rush into **AgentHub**, our enterprise managed-agent platform (Managed Agents / Agent Harness). Built on top of AgentHub, I worked solo with my agent team to ship **Band**, a human-in-the-loop collaboration platform for AI-generated artifacts, in a month.

I rarely write code by hand now; most of my time goes into product definition, system architecture, setting rules and making calls, while figuring out how to keep coding, review, releases and production troubleshooting running reliably with agents.

## Selected Work

### Band — human-in-the-loop collaboration for AI-generated artifacts (2026.10–present, founder · solo owner)

[Website](https://kanyun-ai-explore.github.io/band/) · [Community](https://github.com/kanyun-ai-explore/band-community) · [Official Plugins](https://github.com/kanyun-ai-explore/band-official-plugins) · [Official Workshops](https://github.com/kanyun-ai-explore/band-official-workshops) · [Band Design](https://kanyun-ai-explore.github.io/band-design/)

**The problem:** AI can produce a first draft of a doc, web page or video in minutes; the hard part is getting a team to iterate on it until it's ready to ship. Collaboration today still falls back to pasting screenshots into group chats or writing separate notes explaining "page 3, paragraph 2."

**Core design:**

- **Comments anchored to content.** Comment directly on a paragraph, an image region or a video timestamp — no explaining where to look.
- **Human-in-the-loop revisions with receipts.** Hand one or more comments to an agent; it generates a new version and replies under each comment with what changed and in which revision, waiting for sign-off before moving to the next stage.
- **Every version preserved for side-by-side comparison.** Revisions are tracked by content so you can inspect and compare any version; comments travel with the content and stay anchored in newer revisions.
- **Workshops define workflows, plugins compose the UI.** Stages, approval gates and artifact shapes are defined in Git as "workshops," while viewers, panels and collaboration components are assembled from plugins running directly on AgentHub stateful sessions.

**Progress & ecosystem:**

- Started in October 2026 and built solo (product, engineering and ops) with my agent team; entered production beta in November and launched publicly in December.
- Supports sharing/export, merging comments into agent threads, a knowledge base, GitLab MR and check delivery, mobile web, a video studio and a CLI.
- Open-sourced [official plugins](https://github.com/kanyun-ai-explore/band-official-plugins), [official workshops](https://github.com/kanyun-ai-explore/band-official-workshops) (docs, promo videos, web pages, teaching tools, etc.) and [Band Design](https://kanyun-ai-explore.github.io/band-design/) (44 components); developers can spin up custom viewers and workflows locally in 30 seconds with `@kanyun-ai-infra/band-plugin-sdk` and `@kanyun-ai-infra/band-cli`.

### AgentHub — enterprise managed-agent platform (2026.01–present, founder · engineering & ops lead)

[Website](https://kanyun-ai-explore.github.io/pilot/) · [Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase)

**The problem:** Getting one agent running is no longer hard; managing a fleet of them is. Changes have no versions or review, quality has no objective measure, credentials sprawl across configs, and when production breaks nobody can say which change caused it.

**Key decisions:**

- **Agents as code (GitOps).** Agent definitions live as files in Git; every change goes through commit, review and a pipeline, so it can be traced and rolled back.
- **Stateful sessions & async orchestration.** Requests write to PostgreSQL and return immediately while background workers manage Kanyun Sandbox warm-pool allocation, durable session state, health checks and failure recovery for long-running coding and voice tasks.
- **Evaluate before shipping.** Every version runs through evaluation before going to production. Pricing syncs from the model gateway for per-turn billing and eval budget caps — enforcing "no unevaluated version ships" in the system, not by process.
- **Least-privilege, zero-trust credentials & egress audit.** Model and MCP secrets live in Vault, freeze on session start and are injected by the gateway at runtime — definitions keep only references. An MCP allowlist proxy logs every config change, call and blocked egress request.
- **Platform and business separated; observability feeds evals.** Business teams own only roles, skills and business tools; the platform provides the Agent Harness runtime, per-session/per-turn model routing, upstream rate-limit and credential error attribution, 7-day recovery for accidental project deletion, and an independent session/event/trace observability module. Models stay vendor-neutral, and production traces feed directly into new eval cases.

**Results:**

- Serves **100% of production agent traffic** — both Rush and Band run on it.
- Late November 2026 weekly production numbers: **2,451 turns**, **98.72% success rate**, **1,803 active sessions**.
- Beyond coding tasks, supports voice agents (speech in/out and real-time voice conversation) and chat channels like WeCom and Slack.
- [AgentHub Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase) open-sources **10 agent apps across 4 scenarios** — e-commerce, online education, language learning and production on-call (shopping, live lessons, homework help, real-time English voice conversation and on-call checks), with agent definitions, business tools and UI source all included.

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

Requests write to the state store and return immediately, while sandbox acquisition, startup and health checks run asynchronously in the background. Runtime events write back to the platform and stream to pages and API callers over SSE. Agent definitions hold only credential references; secrets freeze from Vault on session start, get injected by the gateway at runtime, and all MCP calls and blocked egress requests are audited.

</details>

### Rush — enterprise AI app platform (2025–2026, founder · engineering & ops lead)

Users describe what they want in natural language, and Rush generates a full web app with live preview. As of June 2026: **17,000+ projects**, **3,000+ users**, **500k+ messages**, **400+ agents** and **~1,000 monthly active builders** internally.

The sandbox isolation, session streaming and credential management proven in Rush were later extracted into AgentHub. Featured as a [Volcengine official case study](https://mp.weixin.qq.com/s/Iz1qdkHW1iEIzqrEnf8Sug), and I was invited to speak about it at **Volcengine Force**.

### Building and operating with an agent team (2026.07–present)

Almost all of AgentHub and Band's code is written by a team of agents, and they handle releases and on-call too. The team is split across independent Claude Code, Codex and opencode sessions covering coordination, PM, development, dedicated review machines, blue-green deploys and on-call troubleshooting. I stick to architecture, rules, final calls and access control.

- **Scope** — this AI-native engineering and ops workflow now runs day-to-day development, blue-green releases and production on-call for both AgentHub and Band without me watching every line of code.
- **Quality gates** — before merge, every PR must pass four independent checks on the same commit: adversarial code review, deep review, mutation testing and CI. A task is done only when deployed to production with regression checks passing.
- **Stable operation** — each role's boundaries live in a file reloaded automatically on session restart, and lessons from production incidents and bugs turn directly into durable role rules or hooks. To keep this running smoothly, I built the team messaging layer `kris-team` and a task board forked from [herdr-board](https://github.com/krislavten/herdr-board).

### Octopus & earlier work (2014–2025)

- **Octopus — company-wide observability platform (2021–2025, Frontend Lead):** Spent 4 years leading frontend architecture and delivery for Yuanfudao's unified observability platform (RUM, logs, traces, alerts and LLM observability). When building AgentHub later, its trace and eval loop drew directly from that production experience. Also worked on frontend build infra — built the Webpack-based OK toolchain replacing `vue-cli-service` (**50%+** faster builds on large B2B apps) and started the company Node.js support group (NestJS full-stack templates).
- **Management & earlier roles:** Experience managing teams of up to **9 engineers**. Previously Frontend TL at **Youzan** (2019–2021, 5–8 engineers; prepaid-card checkout core path, custom micro-page architecture and dynamic Webview iteration in mini-programs) and **BaishanCloud** (2016–2018; 0→1 PB-scale S3 enterprise storage console), plus frontend engineering at **Tiger Brokers** and **Cheetah Mobile**.

## Open Source

- **[codeontic](https://github.com/krislavten/codeontic)** — At a deploy review, ops asked: "do you still have control over code that agents mostly wrote?" codeontic is my answer: a machine-checkable behavioral model above the code, with a deterministic checker verifying on every PR that the code hasn't drifted from it.
- **[Sparring](https://github.com/krislavten/sparring)** — cross-model adversarial code review: a second AI dedicated to finding flaws in Claude's code; one of the agent team's required merge gates.
- **[OpenRush](https://github.com/kanyun-rush/open-rush)** — open-source, self-hosted managed-agents platform for Claude Code.
- **[cowork-mdm](https://github.com/krislavten/cowork-mdm)** — enterprise deployment toolkit for Claude Desktop.
- **Agent plugins & production CLIs** — [ai-sdk-provider-dsh](https://github.com/krislavten/ai-sdk-provider-dsh), [ai-explore-review-loop-plugin](https://github.com/kanyun-inc/ai-explore-review-loop-plugin), and a set of npm CLIs that let agents operate our production systems directly (`octo-cli` for observability, `conso-cli` for ops, `docz-cli` for docs, `jira-cli` for collaboration).

## Working Principles

- **Agents writing code is settled.** So "in control of the code" no longer means "someone has read every line"; it means "how the system should behave is written somewhere a machine can check."
- **Define "correct" before handing work to an agent.** Acceptance criteria, merge rules and role boundaries are written as files and enforced by scripts, not by memory.
- **Rules come from real mistakes.** Every rule should be able to name the mistake that led to it.
- **Build the tools, and use them.** AgentHub, Band and the team tooling are written by agents, and I use them every day.

## Tech

- **AI & Agent:** `Claude Agent SDK` · `AI SDK` · `MCP` · `Claude Code` · `Codex` · `OpenTelemetry`
- **Full-stack & Cloud Native:** `TypeScript` · `Node.js` · `React` · `Next.js` · `Hono` · `PostgreSQL` · `Redis` · `Docker` · `Kubernetes`

## Contact

- Email — [adwerrd@hotmail.com](mailto:adwerrd@hotmail.com)
- X — [@kris_wpf](https://x.com/kris_wpf)
- 小红书 — @kriiswu
