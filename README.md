# Hi, I'm Kris

**AI Infra Lead @ Yuanfudao (猿辅导 / Kanyun)** · Beijing
GitHub [@krislavten](https://github.com/krislavten) · X [@kris_wpf](https://x.com/kris_wpf)

**[中文版本 →](./README.zh-CN.md)**

> I build agent apps and the platform under them — and a team of agents writes and runs the code.

I lead AI infrastructure at Yuanfudao, spanning platform architecture, product definition and production operations. On the app side: **Rush**, our enterprise AI app builder, and **Band**, a collaboration workspace for AI-generated artifacts. On the platform side: **AgentHub**, our enterprise managed-agent platform. Patterns proven in Rush became AgentHub capabilities, and AgentHub let me ship Band solo with an agent team in a month.

I'm also a heavy agent user — **200B+ tokens a month**. Between September and November 2026, my agent team merged **5,500+ PRs** across AgentHub and Band while handling releases and production on-call. My focus has shifted to architecture, rules, final calls and access control.

## Selected Work

### AgentHub — enterprise managed-agent platform (2026.01–present, founder · engineering & ops lead)

[Website](https://kanyun-ai-explore.github.io/pilot/) · [Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase)

**The problem:** Getting one agent running is no longer hard; managing a fleet of them is. Changes have no versions or review, quality has no objective measure, secrets sprawl across configs, and when production breaks nobody can say which change caused it.

**Key decisions:**

- **Agents as code (GitOps).** Agent definitions live as files in a Git repo; every change goes through commit, review and a pipeline, so it can be traced and rolled back.
- **Evaluation before release.** Every version is evaluated before it deploys to production, with per-turn billing and eval budget caps synced from the model gateway. The goal is for "no unevaluated version ships" to be enforced by the system, not by process.
- **Zero-trust credentials & egress audit.** Model and MCP secrets live in Vault, freeze on session start and are injected by the gateway at runtime — definitions hold only references. An MCP allowlist proxy audits every config change, call and blocked egress request.
- **Platform and business, separated.** Business teams own only the role, skills and business tools; the platform handles runtime, per-session/per-turn model routing and token issuance, upstream fault attribution (rate limits, quota, credentials), 7-day recovery for accidental project deletion and session management. Models are vendor-neutral.
- **Observability as its own module.** Sessions, events and traces aren't only for debugging — they're also where new eval cases come from.

**Results:**

- Serves **100% of production agent traffic** — both Rush and Band run on it.
- Late November 2026 weekly production metrics: **2,451 turns**, **98.72% success rate**, **1,803 active sessions**.
- Beyond coding tasks, supports voice agents (speech in/out and real-time voice conversation) and chat channels such as WeCom and Slack.
- [AgentHub Showcase](https://github.com/kanyun-ai-explore/agenthub-showcase) open-sources **10 agent apps across 4 scenarios** — e-commerce, online education, language learning and production on-call — covering shopping, live lessons, homework help, real-time English voice conversation and on-call checks (agent definitions, business tools and UI source all included).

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

Requests are written to the state store and return immediately. Sandbox acquisition, startup and health checks run in background orchestration; runtime events are written back to the platform and pushed to pages and API callers over SSE. Agent definitions contain only credential references; secrets are frozen from Vault on session start, injected at runtime by the gateway, and audited across every MCP call and blocked egress attempt.

</details>

### Band — team collaboration for AI-generated artifacts (2026.10–present, founder · solo owner)

[Website](https://kanyun-ai-explore.github.io/band/) · [Community](https://github.com/kanyun-ai-explore/band-community)

**The problem:** Agents can already generate docs, web pages and videos, yet team collaboration around those outputs is still stuck in screenshots and group chats.

**How it works:** A workspace where humans and agents collaborate around the same artifact — inline annotation, revision, version diffing, review and delivery. Workflows are defined in Git, artifact renderers extend via plugins, and managed sessions run directly on AgentHub.

**Delivery:** As solo owner across product, engineering and ops, I drove my agent team from 0 to 1 in one month (**~3,500 PRs**). Entered production beta in November 2026 and launched publicly in December, with sharing/export, comments merged into agent threads, a knowledge base, GitLab MR/check delivery, mobile web, a video studio and a CLI.

### Rush — enterprise AI app platform (2025–2026, founder · engineering & ops lead)

Users describe what they want in natural language, and Rush generates a full web app with live preview. As of June 2026: **17,000+ projects**, **3,000+ users**, **500k+ messages**, **400+ agents** and **~1,000 monthly active builders** internally. In H1 2026 I submitted **512 PRs** to Rush and distilled its proven sandbox isolation, session streaming and credential patterns into AgentHub. Featured as a [Volcengine official case study](https://mp.weixin.qq.com/s/Iz1qdkHW1iEIzqrEnf8Sug) and presented as a guest speaker at **Volcengine Force**.

### Building and operating with an agent team (2026.07–present)

Almost all of AgentHub and Band's code is written — and operated — by a team of independent Claude Code, Codex and opencode sessions covering coordination, PM, execution, dedicated review machines, blue-green deploys and production on-call. I focus on architecture, rules, final calls and access control.

- **Output** — September to November 2026, the team merged **5,500+ PRs** (**~2,050** in AgentHub, **~3,500** in Band) while handling releases and on-call for both products.
- **Quality** — before merge, every PR must pass four independent checks on the same commit: adversarial code review, deep review, mutation testing and CI. A task is done only when it's deployed to production and regression checks pass.
- **Stable operation** — each role's boundaries live in a file reloaded automatically when a session restarts, and mistakes the team has made become rules in role files or hooks. For this I wrote the team's messaging layer, `kris-team`, and built a task board on a fork of [herdr-board](https://github.com/krislavten/herdr-board).

### Octopus & earlier engineering (2014–2025)

- **Octopus — company-wide observability platform (2021–2025, Frontend Lead):** Owned frontend architecture and product delivery across RUM, logs, traces, alerts and LLM observability, later carrying those patterns into AgentHub's trace and eval loop. Also built the Webpack-based OK build toolchain replacing `vue-cli-service` (**50%+** faster builds on large B2B apps) and started the company Node.js support group (NestJS full-stack templates).
- **Earlier:** Frontend TL at **Youzan** (2019–2021, 5–8 engineers; prepaid-card checkout core path, micro-page architecture and dynamic mini-program Webview iteration) and **BaishanCloud** (2016–2018; 0→1 PB-scale S3 enterprise storage console), plus frontend engineering at **Tiger Brokers** and **Cheetah Mobile**.

## Open Source

- **[codeontic](https://github.com/krislavten/codeontic)** — At a deploy review, ops asked: "do you still have control over code that agents mostly wrote?" codeontic is my answer: a machine-checkable behavioral model above the code, with a deterministic checker verifying on every PR that the code still conforms to it.
- **[Sparring](https://github.com/krislavten/sparring)** — cross-model adversarial code review: a second AI specifically reviews Claude's code to find defects; one of the agent team's required merge gates.
- **[OpenRush](https://github.com/kanyun-rush/open-rush)** — open-source, self-hosted managed-agents platform for Claude Code.
- **[cowork-mdm](https://github.com/krislavten/cowork-mdm)** — enterprise deployment toolkit for Claude Desktop.
- **Agent plugins & production CLIs** — [ai-sdk-provider-dsh](https://github.com/krislavten/ai-sdk-provider-dsh), [ai-explore-review-loop-plugin](https://github.com/kanyun-inc/ai-explore-review-loop-plugin), and a suite of npm CLIs letting agents operate production systems (`octo-cli` for observability, `conso-cli` for ops, `docz-cli` for docs, `jira-cli` for collaboration).

## Working Principles

- **Agents writing code is settled.** So "in control of the code" no longer means "someone has read every line"; it means "how the system should behave is written somewhere a machine can check."
- **Define "correct" before handing work to an agent.** Acceptance criteria, merge rules and role boundaries are written as files and enforced by scripts, not by memory.
- **Rules come from real mistakes.** Every rule should be able to name the mistake that led to it.
- **Build the tools, and use them.** AgentHub, Band and the team tooling are built by agents, and I use them every day.

## Tech

- **AI & Agent:** `Claude Agent SDK` · `AI SDK` · `MCP` · `Claude Code` · `Codex` · `OpenTelemetry`
- **Full-stack & Cloud Native:** `TypeScript` · `Node.js` · `React` · `Next.js` · `Hono` · `PostgreSQL` · `Redis` · `Docker` · `Kubernetes`

## Contact

- Email — [adwerrd@hotmail.com](mailto:adwerrd@hotmail.com)
- X — [@kris_wpf](https://x.com/kris_wpf)
- 小红书 — @kriiswu
