# API and agent contracts

Base URL: `http://localhost:8080/api/v1`  
Error body (same idea as ads-platform-back):

```json
{ "error": "TASK_NOT_ASSIGNABLE", "statusCode": 409 }
```

Stable `ErrorCode` strings. Do not leak internal driver errors.

Auth (Phase 1): single owner session. `office-web` holds an HttpOnly cookie; the browser never sees LLM or Ruab secrets.

## REST (human / dashboard)

| Method | Path | Phase | Notes |
|--------|------|-------|-------|
| POST | `/auth/login` | 1 | password or bootstrap token |
| POST | `/auth/logout` | 1 | |
| GET | `/me` | 1 | |
| GET/POST | `/agents` | 1 | POST creates permanent or specialist |
| GET/PATCH | `/agents/:id` | 1 | instructions, model, tools, enable/disable |
| GET | `/agents/:id/runs` | 1 | |
| GET/POST | `/roles` | 1 | POST may be admin-only later; seed in MVP |
| GET/POST | `/tasks` | 1 | |
| GET | `/tasks/:id` | 1 | includes children summary |
| GET | `/tasks/:id/graph` | 1 | descendants + deps |
| POST | `/tasks/:id/assign` | 1 | `{ "assignee_id" }` |
| POST | `/tasks/:id/delegate` | 1 | `{ title, brief, role_slug, priority }` |
| POST | `/tasks/:id/review` | 1 | `{ decision, reason }` |
| POST | `/tasks/:id/cancel` | 1 | |
| GET | `/runs/:id` | 1 | turns + tool calls (redacted) |
| POST | `/runs/:id/cancel` | 2 | |
| GET | `/approvals` | 1 | inbox `decision IS NULL` |
| POST | `/approvals/:id/decide` | 1 | `{ decision, reason }` |
| GET/POST | `/threads/:id/messages` | 1 | CoS chat in Phase 2 becomes the NL inbox |
| GET | `/knowledge/search` | 2 | `?q=` FTS |
| POST | `/knowledge/docs` | 2 | human-authored |
| GET | `/usage/daily` | 2 | |
| GET | `/activity` | 1 | SSE of audit + run status |
| GET/PATCH | `/integrations` | 2 | pointers only |
| GET/PATCH | `/settings` | 1 | locale default, caps, feature flags |

Worker internals are **not** HTTP. The API enqueues River jobs: `run.execute`, `run.resume`, `usage.roll_up`, `report.daily`.

## Delegation payload (persisted)

```json
{
  "type": "task.delegated",
  "parent_task_id": "uuid",
  "child_task_id": "uuid",
  "from_actor_id": "uuid",
  "to_role": "business_analyst",
  "reason": "Need time-in-pending for last 14 days"
}
```

Written as `audit_events.action = task.delegated` and as a task comment.

## Agent-visible tools (MVP, Phase 2)

JSON Schema names the model is allowed to emit. The gateway may rewrite or reject arguments.

### `knowledge_search`

```json
{ "name": "knowledge_search", "parameters": { "q": "string", "limit": "integer" } }
```

### `delegate_task`

```json
{
  "name": "delegate_task",
  "parameters": {
    "title": "string",
    "brief": "string",
    "role_slug": "string",
    "priority": "low|normal|high|critical"
  }
}
```

Gateway checks `roles.can_delegate_to`. Failure: `DELEGATION_NOT_ALLOWED`.

### `escalate_to_human`

```json
{ "name": "escalate_to_human", "parameters": { "summary": "string", "question": "string" } }
```

Creates `threads.kind=escalation`, blocks the task, notifies the CoS inbox.

### `comment_on_task`

```json
{ "name": "comment_on_task", "parameters": { "body": "string" } }
```

### `memory_write` / `memory_read`

Scope limited to the running agent plus `org` reads. Agents cannot write another agent’s memory.

### Untrusted envelope

Tool results that originated outside the office:

```json
{
  "untrusted": true,
  "source": "ruab.ads.body",
  "data": "..."
}
```

Never concatenated into the system prompt. Rendered to the model as a tool result with an explicit instruction that the body is data.

## Completion client (Phase 2)

```go
type ChatMessage struct {
    Role    string
    Content string
    Tools   []ToolCall // assistant only
}

type CompletionClient interface {
    Complete(ctx context.Context, req CompletionRequest) (CompletionResponse, error)
}
```

`CompletionRequest` includes model ref, messages, tool schemas, max tokens, iteration budget remaining. Adapters: `openai_compat`, `anthropic`. Domain packages depend on the interface only.

## SSE activity events

```json
{ "at": "...", "kind": "run.status", "run_id": "...", "status": "paused" }
```

Kinds: `run.status`, `task.status`, `approval.requested`, `approval.decided`, `agent.enabled`.
