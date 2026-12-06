# Architecture overview

Ruab AI Office is the control plane of a small AI organization. One human founder manages specialized agents that handle product, engineering, analysis, and later marketing, support, and trust & safety for the Ruab classifieds platform.

The office is a **different bounded context** from ads-platform. It has its own repository, PostgreSQL database, and deployables. It talks to Ruab only through allowlisted HTTP/MCP tools.

## Layers

```
┌─────────────────────────────────────────────────────────────┐
│  Human owner  (CEO)                                         │
│  talks in natural language only to the Chief of Staff       │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  office-web  — Next.js, Ant Design, fa RTL / en LTR         │
│  10 dashboard surfaces; browser never calls LLMs or Ruab    │
└──────────────────────────┬──────────────────────────────────┘
                           │  /api/v1
┌──────────────────────────▼──────────────────────────────────┐
│  CONTROL PLANE  office-api (Go) + PostgreSQL schema office  │
│  agents, roles, tasks, approvals, knowledge, usage, audit   │
└──────────────────────────┬──────────────────────────────────┘
                           │  River jobs
┌──────────────────────────▼──────────────────────────────────┐
│  EXECUTION PLANE  office-worker                             │
│  one Run = one agent + one task + bounded tool loop         │
│  executor: go_loop (MVP) | hermes (Phase 3 optional)        │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  POLICY PLANE  tool gateway                                 │
│  injects secrets, tags env, pauses on sensitivity, audits   │
└──────┬─────────────┬─────────────┬─────────────┬────────────┘
       │             │             │             │
    LLM APIs     git/GitHub    Ruab APIs      MCP servers
                 (sandbox)     (read, then
                               approved write)
```

Frameworks (Hermes, LangGraph, CrewAI, Cursor subagents, Foundry) are **not** the product. They may appear later as **executors** behind the same `Run` contract.

## Processes (MVP)

| Process | Stack | Owns |
|---------|-------|------|
| `office-api` | Go 1.25, HTTP JSON | Auth, CRUD, queries, approval decisions, SSE |
| `office-worker` | Go 1.25, River | Agent runs, tool gateway, usage flush, schedules |
| `office-web` | Next.js + Ant Design | Dashboard; BFF only to `office-api` |
| PostgreSQL 16 | schema `office` | System of record |

No Redis (matches ads-platform policy). No Kubernetes. Events stay in Postgres (River + `LISTEN/NOTIFY` if the live feed needs it).

## Long-term natural-language path

Designed now, implemented from Phase 2:

1. Human: “Analyze why users abandon advertisement publishing and propose improvements.”
2. Chief of Staff creates a **program** (parent task) and child tasks.
3. BA gathers evidence with **read-only** tools and knowledge search.
4. PM turns evidence into a proposal.
5. Eng Lead (later engineers) may prototype in a **dev sandbox**.
6. Sensitive side effects pause for **human approval**.
7. CoS reports outcome on the human thread.

CoS coordinates. It does not write production code or hold production credentials.

## Target system (Ruab)

The only product this office manages is [github.com/sohbati/ads-platform](https://github.com/sohbati/ads-platform). Service ports, ROADMAP mapping, and forbidden integrations: [ads-platform.md](./ads-platform.md).

ads-platform is a Persian classifieds marketplace (`ruab.ir`), not an advertiser/campaign network.

- Public site: Go templates → BFF → backend → PostgreSQL `ads_platform`
- CRM: Next.js 16 + Ant Design 6, `fa`/`en`, panel API with IAM
- Messaging: NATS for OTP and stats
- No CI, no root compose, manual `script_*.sql` migrations
- Authoritative agent docs live in ads-platform `AGENTS.md` — ingest those into office knowledge in Phase 2

The office must never share `ads_platform` tables or receive a production `DATABASE_URL` for Ruab.

## Intended repo layout (created in Phase 1)

```
ad-ai-office/
  cmd/api/
  cmd/worker/
  internal/org/
  internal/agent/
  internal/task/
  internal/runtime/
  internal/tools/
  internal/approval/
  internal/knowledge/
  internal/comms/
  internal/usage/
  internal/audit/
  internal/integration/
  migrations/          # goose
  apps/web/
  docs/
```

Until Phase 1 starts, this repository holds documentation and phase management files only.
