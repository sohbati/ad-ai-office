# Management dashboard

Stack: **Next.js** (App Router) + **TypeScript** + **Ant Design**, default locale **`fa` (RTL)**, English LTR toggle. Pattern after ads-platform `crm-ui`, but this is a **separate application**.

Browser calls only `office-api` (or same-origin `/api` BFF that proxies to it). Never ads-platform-back, never the LLM provider.

Feel: a modern AI-native company OS — dense, bilingual, agent status first-class — not a generic admin CRUD skin.

## Surfaces

| # | Surface | Route (suggested) | Phase | Job |
|---|---------|-------------------|-------|-----|
| 1 | Executive overview | `/` | 1 | Open tasks, approvals waiting, failed runs, spend today (spend from Phase 2) |
| 2 | AI organization / agent directory | `/org` | 1 | Create, configure, enable/disable, model, tools, history |
| 3 | Task management | `/tasks` | 1 | List, DAG, assign, review, comments |
| 4 | Agent activity monitor | `/activity` | 1 | Live runs, tool calls (redacted), logs |
| 5 | Approval center | `/approvals` | 1 | Approve/reject with reason; SLA clock later |
| 6 | Knowledge base | `/knowledge` | 2 | Docs, AGENTS.md import, memory search |
| 7 | Workflows | `/workflows` | 3 | Reusable skills (e.g. ship-pr, review-funnel) |
| 8 | Usage and cost | `/usage` | 2 | Tokens, estimated cost, per agent/model |
| 9 | Integrations | `/integrations` | 2 | Git, GitHub, Ruab, MCP, LLM provider pointers |
| 10 | System configuration | `/settings` | 1 | Locale, policies, environments, caps, flags |

## UX rules

- Copy lives in an i18n module (`fa` + `en`), not hardcoded in components.
- Persian digits allowed at input boundaries; store Latin digits internally where identifiers are numeric.
- Agent status and run status use the same vocabulary as the domain model (`running`, `paused`, `blocked`, …) — do not invent a second set of labels.
- Approval center is one click from the overview when `pending > 0`.
- CoS chat (Phase 2) is a persistent thread on the overview or `/inbox`, not a throwaway modal.

## Phase 1 screens that must exist

Overview, Org, Tasks (including graph for a parent), Activity, Approvals, Settings, plus login.

Knowledge, Usage, Integrations may render “available in Phase 2” **only** if the nav is already wired; prefer hiding them until the API exists.

## Accessibility and direction

- `ConfigProvider` direction follows locale.
- Layout must not break Ant Design tables, drawers, or forms in RTL (Playwright covers this in Phase 1).
