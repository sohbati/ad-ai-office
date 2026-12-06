# Domain model

## Aggregates

### Actor

A human or an agent. Shared identity for assignment, comments, and audit.

- `kind`: `human` | `agent`
- `status`: `active` | `disabled`
- `locale`: default `fa`

Invariant: only humans may decide production-tagged tools.

### Agent

An actor with a role, instructions, model, executor, and tool grants.

- `permanence`: `permanent` | `temporary`
- `expires_at`: required for temporary specialists
- `executor`: `go_loop` | `hermes` (hermes unused until Phase 3)
- `max_tokens_day`: `0` means inherit org cap

Invariants:

- Disabled agents cannot receive new runs.
- Temporary agents are **disabled**, not deleted, when they expire (audit).
- Memory worth keeping is promoted to org knowledge before disable.

### Role

Charter for a kind of work.

- `slug` (stable): `chief_of_staff`, `product_manager`, `engineering_lead`, `business_analyst`, …
- `can_delegate_to[]`: role slugs this role may assign child tasks to
- Default tool allowlist

Effective grants: `(role defaults ∪ extra allows) − denials`.

### Task

A unit of work in a tree. Delegation **is** a child task plus an assignment, not a hidden tool side effect.

- `parent_id`, `status`, `priority`, `env`, `assignee_id`, `review_policy`

`review_policy`: `none` | `lead` | `human`

### Run

One execution attempt of one task by one agent.

MVP invariant: at most one `queued|running|paused` run per agent.

### Approval

A gate on a tool call and/or a task in `in_review`. Independent of task status so a rejected deploy does not erase engineering artifacts.

### MemoryItem

- `scope`: `org` | `agent` | `task`
- `kind`: `fact` | `preference` | `decision` | `untrusted_excerpt`

External content (ad bodies, GitHub issues, web pages) is stored as `untrusted_excerpt` and **never** copied into the system prompt.

### AuditEvent

Append-only, hash-chained for sensitive actions. Application role has `INSERT` only.

## Task state machine

```
draft → ready → assigned → running ⇄ blocked → in_review → done
                                              ↘ failed
                                              ↘ cancelled
```

| Status | Meaning |
|--------|---------|
| `draft` | Not ready to work |
| `ready` | Unblocked, no assignee yet |
| `assigned` | Assignee set, no run yet |
| `running` | Active run |
| `blocked` | Waiting on dependency, approval, or human input |
| `in_review` | Output ready; `review_policy` applies |
| `done` | Accepted |
| `failed` | Terminal error (`error_code` on the run) |
| `cancelled` | Terminal, human or policy |

Rules:

- A parent cannot become `done` while blocking children are open.
- `blocked` is used for approvals; the run is `paused`.
- Agents may not cancel a `priority=critical` task without escalation to the human.
- Re-assignment of a `running` task cancels the current run first.

## Run state machine

`queued → running ⇄ paused → succeeded | failed | cancelled`

`paused` maps to `awaiting_approval` or `awaiting_human` on the task.

## Approval state machine

`pending → approved | rejected` (optionally `expired` in Phase 5)

After decision, the row is immutable. A new tool call needs a new approval.

## Communication

| Channel | Who | Stored as |
|---------|-----|-----------|
| CoS chat | Human ↔ Chief of Staff | `threads.kind=cos_chat` |
| Task comment | Any actor on a task | `threads.kind=task_comment` |
| Escalation | Agent → human via CoS | `threads.kind=escalation` |

There is no agent-to-agent DM.

## Roles

| Slug | Live from | May delegate to | Notes |
|------|-----------|-----------------|-------|
| `human_owner` | 1 | CoS | Sole prod signer |
| `chief_of_staff` | 1 | PM, Eng Lead, BA | Only NL inbox |
| `product_manager` | 1 | BA, Eng Lead, later Marketing | |
| `engineering_lead` | 1 | BE, FE, QA, DevOps | Review policy default `lead` |
| `business_analyst` | 2 (directory in 1) | PM, later Support | Read-only analytics |
| `backend_engineer` | 3 | QA, specialists | Sandbox git |
| `frontend_engineer` | 3 | QA | Sandbox git |
| `qa_engineer` | 3 | Engineers | Tests, never prod write |
| `devops_engineer` | 3 | Engineers | Deploy/migrate = approval |
| `marketing_manager` | 4 | specialists | Publish = approval |
| `customer_support` | 4 | T&S, BA | CRM replies = approval at first |
| `trust_safety` | 4 | Support, Eng Lead | Block / take-down = approval |

## First program (Phase 2+)

Parent task: **Pending-ad review funnel and CRM dashboard zeros.**

Expected children (CoS may refine):

1. BA: measure time-in-`pending`, oldest waiting ad, volume by day (read-only / knowledge).
2. BA: confirm CRM dashboard endpoints return zeros and why.
3. PM: hypotheses and proposed product changes.
4. Eng Lead: technical approach, no prod change without later approval.
