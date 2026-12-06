# Phase 1 — Control plane

**Status:** Not started  
**Goal:** A usable office without an LLM. The human can create agents, assign tasks, review work, and decide approvals. The company exists as data.

Start this file only if [`00-architecture.md`](./00-architecture.md) is signed off.

## ads-platform this phase

**Do not change ads-platform.** This phase builds only the office (api, worker, web, schema `office`). The product remains [github.com/sohbati/ads-platform](https://github.com/sohbati/ads-platform); see [ads-platform.md](../architecture/ads-platform.md).

## Prerequisites

- [ ] PostgreSQL 16 reachable locally
- [ ] Go 1.25 and Node 25 installed (already true on the founder machine as of 2026-12-06)
- [ ] Phase 0 sign-off

## In scope

- goose migrations for schema `office`
- `cmd/api` REST as in `docs/architecture/api-contracts.md` (Phase 1 rows)
- `cmd/worker` process that boots and processes **no** agent loop yet (health + River ping is enough)
- `apps/web`: login, overview, org, tasks, activity, approvals, settings; `fa`/`en`
- Seed: owner human, four roles, four **disabled** agents (CoS, PM, Eng Lead, BA), placeholder model_ref, built-in tool rows
- Audit log of human actions
- `.env.example` wired

## Out of scope

- Any `CompletionClient` / provider HTTP
- Hermes
- GitHub / Ruab / MCP tools
- Knowledge FTS UI (stub nav only if needed)
- Usage cost charts
- Temporal, Redis, Kubernetes

## Work breakdown

- [ ] `go mod init github.com/sohbati/ad-ai-office`
- [ ] goose install + first migrations (schema, tables, seed)
- [ ] `internal/org` session + owner bootstrap
- [ ] `internal/agent` CRUD + enable/disable
- [ ] `internal/task` state machine + DAG + delegate + review
- [ ] `internal/approval` inbox + immutable decide
- [ ] `internal/audit` hash chain
- [ ] `internal/comms` task comments (CoS chat can be a single empty thread)
- [ ] HTTP layer + OpenAPI or equivalent route table in README
- [ ] Next.js app, Ant Design, i18n `fa` default RTL
- [ ] Playwright project
- [ ] CI: `go test ./...`, web lint/test (GitHub Actions)

## Acceptance criteria

- [ ] `goose up` on an empty database creates schema `office` and seed rows
- [ ] `goose down` then `up` is clean
- [ ] Owner can log in
- [ ] Owner can enable Chief of Staff, create a task, assign it, add a comment, mark `done`
- [ ] Owner can create an approval (manually or via a fixture) and approve/reject; the row cannot be edited afterwards
- [ ] Disabled agent cannot be assigned a new task (API 409 + UI disable)
- [ ] Delegation creates a child task and an audit event `task.delegated`
- [ ] Overview shows counts: open tasks, pending approvals, failed runs (zero is OK)
- [ ] Locale switch `fa` ↔ `en` flips direction; tables/drawers remain usable
- [ ] No LLM API key required to run the stack
- [ ] `office-worker` starts and idles without error
- [ ] Secrets are not in git (`git grep` for typical key patterns is clean aside from `.env.example`)

## Automated tests (required)

- [ ] `internal/task` table-driven tests for every legal and illegal status transition
- [ ] Grant resolution tests (allow, deny, disabled agent)
- [ ] Approval immutability test
- [ ] Audit insert-only / hash-chain test
- [ ] `httptest` contracts: agents, tasks, assign, delegate, approvals, auth
- [ ] goose `up`/`down` test on a throwaway DB (Testcontainers **or** local `office_test` — document which)
- [ ] Vitest for at least one i18n helper and one task-status label mapper
- [ ] Playwright: login, create task, assign, approve, locale switch

Command the phase is not done until these pass:

```bash
go test ./...
cd apps/web && npm test && npx playwright test
```

## Manual verification

- [ ] Fresh clone, `goose up`, `go run ./cmd/api`, `go run ./cmd/worker`, `npm run dev` in `apps/web`
- [ ] Walk the six Phase 1 screens as a user in `fa`
- [ ] Repeat one flow in `en`
- [ ] Confirm `.env` is not committed

## Sign-off

| Field | Value |
|-------|-------|
| Signed off by | |
| Date | |
| Notes | |

When signing off: tick the boxes, fill this table, update [`MANAGEMENT.md`](../../MANAGEMENT.md), commit.

## Handoff to Phase 2

Open [`02-first-working-org.md`](./02-first-working-org.md).

You may now add `CompletionClient`, the Go loop, in-process tools, CoS NL, usage events, and import ads-platform `AGENTS.md`. Still no Docker sandbox, no Hermes, no Ruab HTTP, no prod writes.
