# Architectural decisions

Approved by the human owner on **2026-12-06**. Changing one of these requires a new ADR in this file and an update to `MANAGEMENT.md`.

## ADR-1 — Custom Go control plane; thin Go agent loop for MVP

**Status:** Accepted

The product is organization state: agents, roles, task DAG, delegation, human approval, knowledge, cost, audit, dashboard. Agent frameworks solve a different problem (model ↔ tools loop).

MVP execution is a small Go loop in `internal/runtime`, in the same style as `~/source/agentic-ai-sample`. Business logic does not import LangGraph, CrewAI, Hermes, or Cursor APIs.

**Consequences:** we do not inherit 70 tools on day one. We own contracts, PostgreSQL as source of truth, and the ability to swap executors later.

## ADR-2 — Hermes Agent is an optional coding worker, not the org runtime

**Status:** Accepted

Hermes (Nous Research, MIT) is a strong coding harness: MCP, sandboxes, skills, subagents, provider abstraction. Persistence is SQLite conversations. That is a worker, not a company.

Phase 3 may add `executor=hermes` for Engineering/QA runs. The office still assigns a `Run` and still routes tools through the gateway.

**Rejected as org OS:** LangGraph, CrewAI, AutoGen, Microsoft Agent Framework / Foundry, Cursor subagents.

**Watch:** Google ADK (Go) if the custom loop becomes painful. Spike only; not the default.

## ADR-3 — Modular monolith: api + worker + web

**Status:** Accepted

The founder already runs ~10 Ruab processes by hand. MVP is **three** new processes plus PostgreSQL. Internal packages (`task`, `runtime`, `tools`, …) are the future service seams.

**Rejected:** starting with a fleet of office microservices.

## ADR-4 — PostgreSQL task machine + River; Temporal later

**Status:** Accepted

Approvals that wait overnight are rows in `approvals`, not RAM. River (Postgres-native jobs, no Redis) retries worker work. Temporal is the right engine for multi-day crash-proof workflows; it is extra cluster cost. Revisit in Phase 5 if paused runs are lost across deploys.

**Rejected for MVP:** Redis/Asynq, LangGraph checkpointers as org state.

## ADR-5 — Tool gateway holds secrets; agents never see production credentials

**Status:** Accepted

The model sees tool schemas, redacted arguments, and redacted results. The gateway injects tokens from env/vault, enforces `dev|staging|prod`, and refuses `prod` / `critical` execution without an `approvals` decision.

There is no general SQL tool against `ads_platform`.

## ADR-6 — Separate repository and database from ads-platform

**Status:** Accepted

Different bounded context. Integrate only through allowlisted HTTP/MCP tools. Seed knowledge from ads-platform `AGENTS.md`; do not share tables.

## ADR-7 — Structured agent communication, not a swarm chat

**Status:** Accepted

Agents do not DM each other. They create child tasks (delegation), write task comments, or escalate to the human via the Chief of Staff. The only free-form NL channel is **Human ↔ Chief of Staff**.

## ADR-8 — Next.js + Ant Design + fa/en, copied from CRM, not inside CRM

**Status:** Accepted

Same stack as `crm-ui` (Next.js 16, Ant Design 6, RTL-first). Separate app. Browser talks only to `office-api`. Default locale `fa`.

## ADR-9 — First live agents are four roles

**Status:** Accepted

Phase 1–2: Chief of Staff, Product Manager, Engineering Lead, Business Analyst.

Backend, Frontend, QA: Phase 3. DevOps: Phase 3 (no prod deploy tool until Phase 4/5 with approval). Marketing, Support, Trust & Safety: Phase 4. Temporary specialists: Phase 5.

## ADR-10 — First Ruab problem after Phase 2

**Status:** Accepted

Pending-ad review funnel (ads sitting in `pending` too long) and CRM dashboard numbers that return zeros. Both are unfinished on the ads-platform ROADMAP and match BA + Eng + QA.

## ADR-11 — Provider abstraction at the control plane

**Status:** Accepted

`model_providers` + `model_refs` + a `CompletionClient` interface. Agent records store provider and model IDs, not SDK types. OpenAI-compatible and Anthropic adapters are in scope for Phase 2. Azure/Foundry is optional later and must not leak into domain packages.

## Rejected alternatives (summary)

| Option | Why not |
|--------|---------|
| Hermes as the office | SQLite personal-agent topology; we would still build org/policy/dashboard around it |
| LangGraph as the office | Best graph+interrupt story; still not org CRUD/cost; Python |
| CrewAI role crews | Fast demos; expensive, hard to audit |
| Temporal in Phase 1 | Extra cluster before we have a durability problem |
| Cursor subagents in production | No durable company state |
| Folding dashboard into crm-ui | Different audience, security domain, and release cycle |
| Redis | ads-platform policy: do not add unless a human asks |
| Unrestricted prod DB access | First-class security requirement |
