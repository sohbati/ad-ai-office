# Phase 3 — Coding worker

**Status:** Not started  
**Goal:** Backend, Frontend, and QA agents work on a **clone** of ads-platform inside Docker and open PRs. Nothing production is deployed.

Start only if [`02-first-working-org.md`](./02-first-working-org.md) is signed off.

## ads-platform this phase

First time agents **edit** [github.com/sohbati/ads-platform](https://github.com/sohbati/ads-platform): clone in Docker, follow `AGENTS.md` boundaries, PR to a **fork**. No host `:8092`, no `ads_platform` DSN, no `PANEL_API_TOKEN`. Mapping: [ads-platform.md](../architecture/ads-platform.md).

## Prerequisites

- [ ] Phase 2 sign-off
- [ ] `docker info` succeeds on the worker machine
- [ ] GitHub App (or bot account) with access to a **fork** of ads-platform — not the founder’s personal PAT in agent context
- [ ] Sandbox image build documented in `docs/` (created this phase)

## In scope

- Docker (or equivalent) sandbox executor
- Tools: clone, read/search/patch files, run `go test` / `npm test`, open PR on the bot fork
- Agents: Backend Engineer, Frontend Engineer, QA Engineer (enable them)
- Eng Lead review_policy on engineering tasks
- Optional: `executor=hermes` behind the same `Executor` interface — **not required** to close the phase
- Secret scanner on workspace before artifacts are stored
- `.gitignore` / sparse checkout so ads-platform `.env` files are not copied into office artifacts
- Workflows page stub: “ship-pr” as a documented skill (markdown in knowledge is enough if UI is thin)
- DevOps **role seeded** but deploy/migrate tools **absent** or hard-wired to `approval` + not implemented

## Out of scope

- Production deploy
- Database migrations against real Ruab DBs
- Ruab panel writes
- Marketing / Support / T&S live runs
- Temporal
- Host-shell on the founder laptop as a tool backend

## Work breakdown

- [ ] Sandbox image + network allowlist (LLM, GitHub, module proxies)
- [ ] `internal/tools` git + github (gateway-injected GitHub App creds)
- [ ] Workspace lifecycle (create, destroy, scan)
- [ ] Enable BE/FE/QA with instructions pointing at ads-platform `AGENTS.md` knowledge
- [ ] CI integration test with Testcontainers
- [ ] Optional Hermes adapter — only if Go sandbox is too weak; record the choice in Notes

## Acceptance criteria

- [ ] `docker info` documented as a boot check; worker refuses coding tools if Docker is down
- [ ] Sandbox **cannot** open a connection to a fixture prod DSN (test asserts timeout/deny)
- [ ] Sandbox **cannot** reach `ads-platform-back` on the host unless explicitly allowlisted for a future phase (default deny)
- [ ] A fixture repo with a planted secret is cloned; scanner fails the run; secret does not appear in `run_artifacts`
- [ ] ads-platform-style `.env` is not present in stored artifacts
- [ ] QA can run unit tests in the sandbox and comment pass/fail on the task
- [ ] PR is opened on the **bot fork**; merge requires human approval in the office **and** GitHub branch protection (document the protection)
- [ ] `go_loop` and optional `hermes` both implement `Executor` if Hermes is added; office code does not import Hermes types outside `internal/runtime/hermes`
- [ ] No `PANEL_API_TOKEN` or Ruab `DATABASE_URL` in sandbox env

## Automated tests (required)

- [ ] Testcontainers: sandbox egress allowlist
- [ ] Secret scanner fixture
- [ ] GitHub tool uses a fake HTTP server; asserts token header is added by gateway not by model args
- [ ] Unique active run still holds when a coding run is `paused` for approval
- [ ] Playwright: engineering task shows “waiting for PR review” (or equivalent) from fixture data

```bash
go test ./...
go test -tags=integration ./...
cd apps/web && npm test && npx playwright test
```

## Manual verification

- [ ] One end-to-end: Eng Lead task “add a failing test” → BE or QA in sandbox → PR on fork → human sees approval
- [ ] `docker ps` during a run shows the sandbox container; after success/fail it is removed

## Sign-off

| Field | Value |
|-------|-------|
| Signed off by | |
| Date | |
| Notes | Hermes used? yes/no |

## Handoff to Phase 4

Open [`04-operate-ruab.md`](./04-operate-ruab.md).

Read-only Ruab tools first. Writes stay behind approvals. First real problem remains pending-ad funnel and CRM dashboard zeros — now BA can use **read** APIs instead of knowledge only.
