# Phase 0 — Architecture

**Status:** Complete  
**Goal:** Lock the system shape before writing product code.

## Prerequisites

- [x] Inspect ads-platform, local toolchain, and related repos
- [x] Evaluate Hermes Agent and other runtimes
- [x] Human owner reviews the proposal

## In scope

- Architecture, ADRs, domain model, service boundaries, schema, APIs, security, dashboard map, roadmap
- This documentation set in `github.com/sohbati/ad-ai-office`
- Phase management files for 0–5

## ads-platform this phase

No product code. The mapping of this office onto [github.com/sohbati/ads-platform](https://github.com/sohbati/ads-platform) is [docs/architecture/ads-platform.md](../architecture/ads-platform.md).

## Out of scope

- Application code (`cmd/`, `apps/web/`, migrations)
- LLM calls
- Ruab integrations

## Owner approvals (2026-12-06)

- [x] 1. Custom Go control plane and thin Go agent loop for MVP
- [x] 2. Hermes Agent only as a later coding worker, not the org runtime
- [x] 3. Modular monolith: `office-api` + `office-worker` + `office-web`
- [x] 4. PostgreSQL + River now; Temporal later
- [x] 5. Separate database and repository from ads-platform
- [x] 6. First live agents: Chief of Staff, Product Manager, Engineering Lead, Business Analyst
- [x] 7. First Ruab problem after Phase 2: pending-ad review funnel and CRM dashboard zeros

## Deliverables

- [x] `docs/architecture/ads-platform.md`
- [x] `docs/architecture/overview.md`
- [x] `docs/architecture/decisions.md`
- [x] `docs/architecture/domain-model.md`
- [x] `docs/architecture/service-boundaries.md`
- [x] `docs/architecture/database-schema.md`
- [x] `docs/architecture/api-contracts.md`
- [x] `docs/architecture/security.md`
- [x] `docs/architecture/dashboard.md`
- [x] `docs/roadmap.md`
- [x] `MANAGEMENT.md` and phase files 0–5
- [x] GitHub remote `https://github.com/sohbati/ad-ai-office.git`

## Acceptance criteria

- [x] Owner can explain control plane vs execution plane vs tool gateway
- [x] Hermes, LangGraph, Cursor subagents, and Foundry are documented as non-runtimes for the org
- [x] Schema and API contracts are specific enough to implement Phase 1 without re-litigating the model
- [x] Each later phase has a follow-along markdown file with tests and a sign-off block

## Automated tests

None in Phase 0 (documentation only).

## Manual verification

- [x] Clone of `ad-ai-office` is this working tree
- [x] `git log` on `main` contains this documentation (tick after first push)

## Sign-off

| Field | Value |
|-------|-------|
| Signed off by | r.sohbati (owner approvals 1–7) |
| Date | 2026-12-06 |
| Notes | Implementation must not start until this file is signed off. It is. Next: Phase 1. |

## Handoff to Phase 1

Open [`01-control-plane.md`](./01-control-plane.md).

Build **only** the control plane: schema, API, dashboard CRUD, human login, seed four roles. **Do not** wire an LLM, Hermes, Docker sandbox, or Ruab HTTP tools.
