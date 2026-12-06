# Phase 5 — Continuous operation

**Status:** Not started  
**Goal:** The office runs without the founder coordinating every task. Specialists can spawn and expire. Cost cannot runaway. Weekly report is automatic. Durability is proven.

Start only if [`04-operate-ruab.md`](./04-operate-ruab.md) is signed off.

## ads-platform this phase

Still one product: ads-platform. Specialists, weekly briefs, and kill-switch wrap the same git + panel + approval gates. No auto-merge to ads-platform `main` without you. Mapping: [ads-platform.md](../architecture/ads-platform.md).

## Prerequisites

- [ ] Phase 4 sign-off
- [ ] At least one week of usage_events in a non-prod environment, or a generated fixture of that shape
- [ ] Documented cost caps the founder is willing to enforce

## In scope

- Temporary specialist agents (`permanence=temporary`, `expires_at`) with GC job
- Memory promotion: on disable, selected `memory_items` copied to `knowledge_docs` / org memory
- Hard kill-switch: org cap reached → all new runs `failed` with `budget_exceeded`; in-flight runs cancelled
- Weekly executive report (River) to CoS thread + knowledge
- Approval expiry (optional but recommended)
- Chaos: kill worker mid-run, assert resume or clean fail, never two active runs
- 7-day soak in a durable environment (can be the founder’s always-on machine or a small VM)
- **Spike Temporal** only if soak shows lost paused runs; default remains River + Postgres
- Workflows UI for two real skills: e.g. `review-funnel-report`, `ship-pr`

## Out of scope

- Replacing the control plane with Hermes/LangGraph/Foundry
- Unrestricted prod DB
- Auto-merge to ads-platform `main` without human approval
- Kubernetes unless the soak environment already needs it (not a goal)

## Work breakdown

- [ ] Specialist create API + CoS tool `spawn_specialist`
- [ ] Expiry job + memory promotion
- [ ] Kill-switch in `runtime` before every provider call
- [ ] Weekly report job
- [ ] Chaos test in CI or a documented script
- [ ] Soak runbook in this file’s Notes after the fact
- [ ] ADR addendum in `decisions.md` if Temporal is adopted

## Acceptance criteria

- [ ] CoS can spawn a specialist for a child task; after `expires_at` the actor is `disabled` and cannot run
- [ ] Promoted memories survive specialist disable
- [ ] Kill-switch: injecting a cap of 0 tokens prevents provider HTTP (fake client call count = 0)
- [ ] Weekly report lands without a human prompt
- [ ] Worker SIGKILL during `running`: on restart, unique index holds and the task is `running`, `paused`, or `failed` — never duplicated
- [ ] 7-day soak: no secret in logs (scanner), no unbounded spend, CoS still reachable
- [ ] Human is still the only prod signer
- [ ] Cursor subagents still not used as production runtime

## Automated tests (required)

- [ ] Specialist GC
- [ ] Memory promotion
- [ ] Kill-switch
- [ ] Chaos/restart (can be a Go test that closes the worker mid-job with River)
- [ ] Weekly report snapshot (golden markdown/json)

```bash
go test ./...
go test -tags=integration ./...
cd apps/web && npm test && npx playwright test
```

## Manual verification

- [ ] Soak started: date ______
- [ ] Soak ended: date ______
- [ ] Kill-switch drill performed
- [ ] Temporal adopted? yes/no (if yes, ADR id ______)

## Sign-off

| Field | Value |
|-------|-------|
| Signed off by | |
| Date | |
| Notes | |

## After Phase 5

The architecture’s long-term vision is in play: talk to the Chief of Staff, let the graph run, approve the dangerous steps, read the report.

New work is **product iterations** (better evals, more skills, better Ruab tools), not a new org OS. If a framework looks tempting, add it as an `Executor`, not as a replacement for `office-api`.
