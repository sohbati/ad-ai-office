# Ruab AI Office

An AI-native organization that helps one human founder operate [Ruab](https://ruab.ir) — a Persian classifieds marketplace — through persistent agents, tasks, approvals, knowledge, and measurable performance.

This is not a chatbot. It is the control plane of a small company whose staff are specialized agents.

**Repository:** [github.com/sohbati/ad-ai-office](https://github.com/sohbati/ad-ai-office)  
**Target system:** [github.com/sohbati/ads-platform](https://github.com/sohbati/ads-platform) (separate repo and database)

## Current status

| Phase | Name | Status |
|-------|------|--------|
| 0 | Architecture | Complete — approved 2026-12-06 |
| 1 | Control plane | Not started |
| 2 | First working org | Not started |
| 3 | Coding worker | Not started |
| 4 | Operate Ruab | Not started |
| 5 | Continuous operation | Not started |

Follow progress in [`MANAGEMENT.md`](./MANAGEMENT.md). Each phase has a checklist you sign off before starting the next one:

- [`docs/phases/00-architecture.md`](./docs/phases/00-architecture.md)
- [`docs/phases/01-control-plane.md`](./docs/phases/01-control-plane.md)
- [`docs/phases/02-first-working-org.md`](./docs/phases/02-first-working-org.md)
- [`docs/phases/03-coding-worker.md`](./docs/phases/03-coding-worker.md)
- [`docs/phases/04-operate-ruab.md`](./docs/phases/04-operate-ruab.md)
- [`docs/phases/05-continuous-operation.md`](./docs/phases/05-continuous-operation.md)

## Architecture in one paragraph

A **custom Go + PostgreSQL control plane** owns agents, roles, tasks, approvals, knowledge, usage, and audit. A **thin Go agent loop** (MVP) executes one run at a time through a **tool gateway that holds secrets**. **Hermes Agent** may be added in Phase 3 as an isolated coding worker — it is not the organization OS. **Temporal** is deferred until long-running waits actually hurt. Cursor subagents are for developing this repo, not for running the company.

Approved decisions: [`docs/architecture/decisions.md`](./docs/architecture/decisions.md)

## MVP process topology

```
Human owner
    └── office-web     Next.js + Ant Design, fa RTL / en LTR
            └── office-api      Go HTTP JSON
                    ├── PostgreSQL (schema office)   system of record
                    └── office-worker (River)        agent runs, tools, usage
                            └── tool gateway         secrets, env tags, approvals
```

Three long-running processes plus PostgreSQL. No Redis. No Kubernetes in MVP.

## First live agents

Chief of Staff, Product Manager, Engineering Lead, Business Analyst.

The human talks to the Chief of Staff. Everyone else receives structured tasks. Full roster (Backend, Frontend, QA, DevOps, Marketing, Support, Trust & Safety, plus temporary specialists) comes in later phases.

## First Ruab problem (after Phase 2)

Analyze why ads sit in pending review too long, and why CRM dashboard numbers are zeros — then propose a DAG of work. These are unfinished items on the ads-platform ROADMAP and match BA + Eng + QA.

## Documentation

| Document | Contents |
|----------|----------|
| [ads-platform mapping](./docs/architecture/ads-platform.md) | The only product this office manages; services, ROADMAP, tools |
| [Architecture overview](./docs/architecture/overview.md) | System context, layers, long-term NL path |
| [Decisions (ADRs)](./docs/architecture/decisions.md) | Approved trade-offs |
| [Domain model](./docs/architecture/domain-model.md) | Aggregates, state machines, roles |
| [Service boundaries](./docs/architecture/service-boundaries.md) | Packages, processes, what may call what |
| [Database schema](./docs/architecture/database-schema.md) | PostgreSQL `office` |
| [API and agent contracts](./docs/architecture/api-contracts.md) | REST, tools, events |
| [Security](./docs/architecture/security.md) | Secrets, environments, injection, audit |
| [Dashboard](./docs/architecture/dashboard.md) | Ten surfaces and phase mapping |
| [Roadmap](./docs/roadmap.md) | Phases, tests, risks, infrastructure |

## Local toolchain (inspected 2026-12-06)

- Go 1.25.4
- Node 25.x
- PostgreSQL 16.10 (Homebrew)
- Docker client present; daemon must be verified before Phase 3 sandboxes

## Implementation

Do not start Phase 1 until [`docs/phases/00-architecture.md`](./docs/phases/00-architecture.md) is signed off (it is). Then open [`docs/phases/01-control-plane.md`](./docs/phases/01-control-plane.md) and work only that checklist.
