# Hi, I'm Kris (Pengfei Wu)

**AI Infra Lead @ Yuanfudao (猿辅导 / Kanyun)** · Beijing
GitHub [@krislavten](https://github.com/krislavten) · X [@kris_wpf](https://x.com/kris_wpf)

**[中文版本 →](./README.md)**

> I build agent apps and the platform underneath them — and a team of agents writes, ships and operates the code.

I lead AI infrastructure at Yuanfudao around a single flywheel: start by shipping **Rush**, our enterprise AI app builder; distill its battle-tested sandboxing, session and credential patterns into **AgentHub**, our managed-agent platform; then use AgentHub to take **Band**, a collaboration workspace for AI-generated artifacts, from zero to launch solo with an agent team in one month.

I'm also a heavy agent user — **200B+ tokens a month**. Between September and November 2026, my agent team merged **5,500+ PRs** across AgentHub and Band while handling blue-green releases and production on-call for both products. I barely write code by hand anymore; my time goes into architecture, guardrails and final calls.

## Selected Work

### AgentHub — enterprise managed-agent platform (2026.01–present, founder · engineering & ops lead)

[Website](https://kanyun-ai-explore.github.io/pilot/) · [Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase)

**The problem:** Getting one agent running is easy now; running a fleet of them isn't. Changes lack versioning and review, quality has no objective bar, secrets sprawl across configs, and when production breaks nobody can trace which change caused it.

**Key design choices:**

- **Agents as code (GitOps).** Agent definitions live as files in Git; every change goes through commit, review and pipeline, fully traceable and rollbackable.
- **Evaluate before shipping.** Versions must pass evaluation before hitting production. Pricing tables sync from the model gateway for per-turn billing and eval budget caps — enforcing "no unevaluated version ships" in code, not process.
- **Zero-trust credentials & egress audit.** Model and MCP secrets live in Vault, freeze on session start and are injected by the gateway at runtime — definitions store only references. An MCP allowlist proxy audits every config change, tool call and blocked egress request.
- **Platform and business, separated.** Business teams own only roles, skills and business tools; the platform manages runtime, per-session/per-turn model routing, upstream fault attribution (rate limits, quota, credentials) and 7-day recovery for accidental project deletion, staying vendor-neutral across models.
- **Observability feeds evals.** Sessions, events and traces live in their own module — powering both debugging and the next round of eval cases.

**Production results:**

- Serves **100% of production agent traffic** — both Rush and Band run on it.
- Late November 2026 weekly production metrics: **2,451 turns**, **98.72% success rate**, **1,803 active sessions**.
- Supports coding, real-time voice agents (speech in/out and live voice conversation) and channels including WeCom and Slack.
- [AgentHub Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase) open-sources **10 agent apps across 4 scenarios** — e-commerce, online education, language learning and production on-call (shopping, live lessons, homework help, real-time English voice conversation and on-call checks), with definitions, business tools and UI source included.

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

Requests write to the state store and return immediately while background workers handle sandbox acquisition, startup and health checks. Runtime events stream back to the platform and out to web pages and API callers over SSE. Agent definitions hold only secret references; credentials freeze from Vault on session start, get injected by the gateway at runtime, and are audited across every MCP call and blocked egress attempt.

</details>

### Band — team collaboration for AI-generated artifacts (2026.10–present, founder · solo owner)

[Website](https://kanyun-ai-explore.github.io/band/) · [Community](https://github.com/kanyun-ai-explore/band-community)

**The problem:** Agents can already generate docs, web pages and videos, yet team collaboration around those outputs is still stuck in screenshots pasted into group chats.

**What it is:** A workspace where humans and agents collaborate around the same artifact — inline annotation, revision, version diffing, review and delivery. Workflows are defined in Git, renderers extend via plugins, and managed sessions run directly on AgentHub.

**Delivery:** Running product, engineering and ops solo with my agent team, I took Band from 0 to 1 in **1 month (~3,500 PRs)**. It entered production beta in November 2026 and launched publicly in December with sharing/export, comments merged into agent threads, a knowledge base, GitLab MR/check delivery, mobile web, a video studio and a CLI.

### Rush — enterprise AI app platform (2025–2026, founder · engineering & ops lead)

Describe what you want in natural language and Rush generates a complete web app with live preview. As of June 2026: **17,000+ projects**, **3,000+ users**, **500k+ messages**, **400+ agents** and **~1,000 monthly active builders** internally.

In H1 2026 I submitted **512 PRs** to Rush and distilled its proven sandbox isolation, session streaming and credential management into AgentHub. Featured as a [Volcengine official case study](https://mp.weixin.qq.com/s/Iz1qdkHW1iEIzqrEnf8Sug), and I spoke about it at **Volcengine Force**.

### Building and operating with an agent team (2026.07–present)

Almost all of AgentHub and Band is written — and operated — by a team of independent Claude Code, Codex and opencode sessions split by role: coordination, PM, implementation, dedicated review machines, blue-green deploys and on-call troubleshooting. I stick to three things: architecture, rules, and final approval/access.

- **Output** — **5,500+ PRs merged** from September to November 2026 (**~2,050** in AgentHub, **~3,500** in Band), while handling production releases and on-call for both products.
- **Quality gates** — every PR must clear four independent checks on the same commit before merge: adversarial review, deep review, mutation testing and CI. A task isn't done until deployed to production with regression checks green.
- **Stable operation** — role boundaries live in files reloaded automatically on session restart, and past incidents turn directly into role rules or hooks instead of relying on memory. Built `kris-team` (team messaging layer) and a task board forked from [herdr-board](https://github.com/krislavten/herdr-board).

### Octopus & earlier engineering (2014–2025)

- **Octopus — company-wide observability platform (2021–2025, Frontend Lead):** Spent four years building and evolving the frontend of Yuanfudao's unified observability platform (RUM, logs, traces, alerts and LLM observability), later carrying those practices directly into AgentHub's trace and eval loop. Also built the Webpack-based OK build toolchain replacing `vue-cli-service` (**50%+** faster builds on large B2B apps) and started the company Node.js support group (NestJS full-stack templates).
- **Earlier:** Led a 5–8 engineer frontend team at **Youzan** (2019–2021; prepaid-card checkout core path, custom micro-page architecture and dynamic mini-program Webview iteration), built a PB-scale S3 enterprise storage console from scratch at **BaishanCloud** (2016–2018), and earlier worked on frontend engineering at **Tiger Brokers** and **Cheetah Mobile**.

## Open Source

- **[codeontic](https://github.com/krislavten/codeontic)** — At a deploy review, ops asked: "do you still have control over code that agents mostly wrote?" codeontic is my answer: a machine-checkable behavioral model above the code, verified deterministically on every PR.
- **[Sparring](https://github.com/krislavten/sparring)** — cross-model adversarial code review: a second AI dedicated to finding flaws in Claude's code, now a required merge gate for the agent team.
- **[OpenRush](https://github.com/kanyun-rush/open-rush)** — open-source, self-hosted managed-agents platform for Claude Code.
- **[cowork-mdm](https://github.com/krislavten/cowork-mdm)** — enterprise deployment toolkit for Claude Desktop.
- **Agent plugins & production CLIs** — [ai-sdk-provider-dsh](https://github.com/krislavten/ai-sdk-provider-dsh), [ai-explore-review-loop-plugin](https://github.com/kanyun-inc/ai-explore-review-loop-plugin), and a suite of npm CLIs letting agents operate production systems directly (`octo-cli` for observability, `conso-cli` for ops, `docz-cli` for docs, `jira-cli` for collaboration).

## Working Principles

- **Agents writing code is settled.** "In control of the code" no longer means someone read every line — it means how the system should behave is written somewhere a machine can verify.
- **Define "correct" before handing work to an agent.** Acceptance criteria, merge rules and role boundaries live in files and run via scripts, not memory.
- **Every rule must trace back to a real mistake.** Constraints without a real failure behind them quickly turn into ceremony.
- **Build the tools, and use them.** AgentHub, Band and the team tooling are built by agents, and I use them every day.

## Tech

- **AI & Agent:** `Claude Agent SDK` · `AI SDK` · `MCP` · `Claude Code` · `Codex` · `OpenTelemetry`
- **Full-stack & Cloud Native:** `TypeScript` · `Node.js` · `React` · `Next.js` · `Hono` · `PostgreSQL` · `Redis` · `Docker` · `Kubernetes`

## Contact

- Email — [adwerrd@hotmail.com](mailto:adwerrd@hotmail.com)
- X — [@kris_wpf](https://x.com/kris_wpf)
- 小红书 — @kriiswu
