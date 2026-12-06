# Phase 2 — First working org

**Status:** Not started  
**Goal:** Four agents actually work. The human talks to the Chief of Staff in natural language and gets a task DAG plus a report. No production side effects.

Start only if [`01-control-plane.md`](./01-control-plane.md) is signed off.

## ads-platform this phase

Still **no** HTTP to running Ruab and **no** git writes. Import ads-platform `AGENTS.md` (and architecture notes) as knowledge. First CoS program is pending-ad funnel + CRM dashboard zeros — open ROADMAP items, analysed from docs only. Mapping: [ads-platform.md](../architecture/ads-platform.md).

## Prerequisites

- [ ] Phase 1 sign-off
- [ ] LLM provider key in `.env` (`LLM_API_KEY`) — never committed
- [ ] ads-platform `AGENTS.md` available on disk for import (read-only)

## In scope

- `CompletionClient` + `openai_compat` adapter (Anthropic adapter if time)
- `go_loop` executor with iteration budget
- Gateway for in-process tools only: knowledge, memory, create/delegate/comment, escalate, request_approval, attach_artifact
- CoS chat thread as the NL inbox
- Enable CoS, PM, Eng Lead, BA with role instructions
- Import ads-platform `AGENTS.md` (and architecture notes) into `knowledge_docs`
- `usage_events` + daily rollup + `/usage` page
- `/knowledge` search
- `/integrations` for LLM provider pointer (secret_ref only)
- Org daily token cap and per-agent cap; `budget_exceeded` fails the run
- Policy: any tool with `sensitivity=critical` or `env=prod` pauses for approval (even if no such tool exists yet — the engine must be real)
- Golden-path eval fixture: pending-ad funnel prompt → DAG + report (fake provider in CI, live provider optional locally)

## Out of scope

- Hermes
- Docker / git / GitHub tools
- Ruab panel or stats HTTP
- Marketing, Support, T&S, Backend, Frontend, QA as live runners
- Temporal

## Work breakdown

- [ ] `internal/llm` interface + adapter + redacted logging
- [ ] `internal/runtime` loop, pause/resume on approval
- [ ] `internal/tools` registry + gateway
- [ ] River job `run.execute` / `run.resume`
- [ ] Knowledge import command (one-shot CLI is fine)
- [ ] CoS UI inbox
- [ ] Usage API + page
- [ ] Fake provider for tests
- [ ] Eval JSON under `testdata/evals/pending-ad-funnel.json`

## Acceptance criteria

- [ ] Human sends CoS: break down why pending ads sit too long and CRM dashboard numbers are zeros; CoS creates a parent task and children for BA and PM (and optionally Eng Lead)
- [ ] BA run can `knowledge_search` and `comment_on_task` without any Ruab credential
- [ ] `delegate_task` to a role not in `can_delegate_to` returns a tool error, not a child task
- [ ] Escalation blocks the task and appears in the human inbox
- [ ] A scripted “prod write” tool (test double) pauses the run until approval; reject leaves no side effect
- [ ] Iteration budget stops a loop that keeps calling tools; `error_code` set
- [ ] Daily cap exceeded → no further provider calls that UTC day
- [ ] Usage daily totals equal `sum(usage_events)`
- [ ] Untrusted envelope is used if any imported doc is marked external (AGENTS.md may be trusted source=`imported_agents_md`)
- [ ] Worker crash mid-run: restart either resumes from DB state or fails cleanly (document which); no duplicate active run (unique index)

## Automated tests (required)

- [ ] Loop unit tests with fake provider (tool call → result → final text)
- [ ] Pause/resume around approval
- [ ] Delegation policy test
- [ ] Budget tests (iteration + daily cap)
- [ ] Usage rollup test
- [ ] Knowledge FTS test with seeded docs
- [ ] Golden-path eval against fake provider (assert child roles include BA and PM)
- [ ] Playwright: send CoS a message, see a task appear (can stub worker with a fixture run)

```bash
go test ./...
cd apps/web && npm test && npx playwright test
```

## Manual verification

- [ ] Live provider (optional but recommended once): one short CoS conversation
- [ ] Confirm API keys never appear in `run_turns` or logs
- [ ] Overview spend today is non-zero after a live run (or zero with fake-only)

## Sign-off

| Field | Value |
|-------|-------|
| Signed off by | |
| Date | |
| Notes | |

## Handoff to Phase 3

Open [`03-coding-worker.md`](./03-coding-worker.md).

Before writing sandbox code, verify `docker info` works. Coding agents still **must not** receive a production `DATABASE_URL` or `PANEL_API_TOKEN`.
