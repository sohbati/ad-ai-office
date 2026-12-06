# Service boundaries

## Deployables

| Name | Language | Entry | Phase |
|------|----------|-------|-------|
| `office-api` | Go 1.25 | `cmd/api` | 1 |
| `office-worker` | Go 1.25 | `cmd/worker` | 1 (idle until Phase 2 runs) |
| `office-web` | TypeScript, Next.js | `apps/web` | 1 |

One Go module. Packages under `internal/` are the split points if a process needs to be extracted later.

## Package rules

| Package | Responsibility | May call | Must not |
|---------|----------------|----------|----------|
| `org` | Human owner, sessions, locale | `audit` | LLM, tools, Ruab |
| `agent` | Agents, roles, grants, enablement | `org`, `audit` | Execute runs |
| `task` | DAG, assignment, delegation, review | `agent`, `audit` | LLM, HTTP to Ruab |
| `runtime` | Run lifecycle, loop, executors | `task`, `tools`, `llm`, `usage`, `audit` | Hold raw secrets |
| `tools` | Registry + gateway | `approval`, `integration`, vault refs | Skip approval for `critical`/`prod` |
| `approval` | Policy + decide | `audit` | Execute tools |
| `knowledge` | Docs, memory, FTS | `audit` | Treat tool output as instructions |
| `comms` | Threads and messages | `task`, `agent`, `audit` | Swarm/group chat |
| `usage` | Token and cost events | — | Block runs (runtime reads caps) |
| `audit` | Append-only events | — | UPDATE/DELETE |
| `integration` | Git, GitHub, Ruab, MCP, LLM config | vault refs | Domain logic |

`apps/web` talks **only** to `office-api`. It never holds LLM keys or Ruab panel tokens.

## Worker vs API

- **API** is synchronous and user-facing. Enqueue a River job to start a run. Decide approvals. Query state.
- **Worker** is the only place the agent loop runs. After an approval, the API writes the decision; the worker resumes the paused run.

Never run the loop inside an HTTP handler.

## Environments

Every task and tool call has `env`: `dev` | `staging` | `prod`. Default `dev`.

Gateway matrix:

| env | low | high | critical |
|-----|-----|------|----------|
| dev | execute | execute, audit | approval |
| staging | execute, audit | approval | approval |
| prod | approval | approval | approval + human only |

Exact slugs live in `tools` rows. Policy tests in Phase 2+ lock this table.

## Executors

`internal/runtime/executor.go`:

```go
type Executor interface {
    Execute(ctx context.Context, run Run, tools ToolGateway) (Result, error)
}
```

- `go_loop` — MVP, required from Phase 2
- `hermes` — optional from Phase 3, same interface

The rest of the office must not switch on executor internals.

## Out of bounds (all phases unless a new ADR)

- Sharing PostgreSQL with `ads_platform`
- Redis
- Agents calling ads-platform-back `/self` or using `PANEL_API_TOKEN` in prompts
- Host-shell tools outside the Phase 3 sandbox
- Kubernetes
- Folding this dashboard into `crm-ui`
