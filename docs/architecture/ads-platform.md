# Relationship to ads-platform

The **only product** this office manages is [github.com/sohbati/ads-platform](https://github.com/sohbati/ads-platform) — the Ruab classifieds marketplace (`ruab.ir`).

`ad-ai-office` is the one-human company. `ads-platform` is the product that company operates. They stay **separate repositories and separate PostgreSQL databases**. The office never becomes a service inside the ads-platform monorepo, and it never shares `ads_platform` tables.

Authoritative product rules live in ads-platform `AGENTS.md`. Do not treat ads-platform `ROADMAP.md` as source of truth without checking routers, `config.example`, and SQL scripts.

## What Ruab actually is

Persian-first **classifieds**, not an advertiser/campaign network.

| Concept | In ads-platform |
|---------|-----------------|
| Listing | `ads_platform_schema.ads` (`draft`, `pending`, `active`, `sold`, `expired`, `deleted`) |
| Seller | `customer` (OTP login, owns ads) |
| Staff | `staff` + IAM (`staff_role` → `role_action` → `action.code`) |
| Catalog | JSON on **ads-platform-cdn**, not Postgres |
| CRM | `crm-ui` (Next.js 16, Ant Design 6, `fa` RTL) → `/api/v1/panel` |
| Billing / campaigns | **Not built** (ROADMAP Phase 3) |

Office tools must talk about ads, customers, review queue, and catalog — not campaigns or advertisers.

## Services the office must know

Local layout (from ads-platform `AGENTS.md`). Verify ports against each service `config.example`.

| Path | Port | Role | Office interest |
|------|------|------|-----------------|
| `ads-platform-back/` | 8092 | Domain API, Postgres, `/api/v1` + `/panel` | Panel tools (Phase 4); never call `/self` from the office |
| `ads-platform-cache-service/` | 8093 | OTP + customer sessions | Do not touch; internal token |
| `ads-platform-cdn/` | 4000 | Categories, cities, attr schemas | Read-only catalog (Phase 4) |
| `ads-platform-ui/` | 8094 | Public site (Gin templates) | Frontend engineer sandbox (Phase 3) |
| `message-broker/` | 8095 / NATS 4222 | Events | Observe only; do not reuse as office bus |
| `ads-platform-notification/` | 8096 | OTP SMS | Launch blocker: SMS often log-only |
| `ads-bff/` | 8097 | Customer sessions, public proxy | Frontend/BFF work; office is not a customer |
| `ads-media-cdn/` | 8098 | nginx → MinIO | Ops/backups later |
| `ads-platform-stats/` | 8099 | View/contact rollups | BA read tools (Phase 4) |
| `crm-ui/` | 8100 | Staff CRM | Pattern for office-web; IAM map for panel tools |
| `integration-test/` | — | Testcontainers | QA may run targeted make goals in sandbox |
| `script_*.sql` | — | Manual migrations | DevOps; office DB uses goose, **this** repo stays manual until humans ask otherwise |

Public path: **UI → BFF → back → Postgres**. CRM: **crm-ui → back `/panel`**. The office must not invent a third path (for example calling back `/self` with a guessed customer id).

## How office phases touch ads-platform

These names are **office** phases. ads-platform `ROADMAP.md` has its own Phase 1/2/3 (marketplace launch). Do not confuse them.

| Office phase | Writes ads-platform code? | Talks to running Ruab? | What the office does for this repo |
|--------------|---------------------------|------------------------|--------------------------------------|
| 0 Architecture | No | No | This mapping; ADRs |
| 1 Control plane | No | No | Build the office only |
| 2 First working org | No | No | Import `AGENTS.md` + architecture docs. CoS/BA/PM analyse **pending funnel + CRM dashboard zeros** from knowledge |
| 3 Coding worker | Yes, via PR on a **fork** | No prod, no host `:8092` by default | BE/FE/QA in Docker against a clone; follow `AGENTS.md` boundaries; run `go test` / `npm test` |
| 4 Operate Ruab | Yes, still via PR | **Read** panel/stats/catalog; **writes** only after human approval | Dedicated staff user, never `script_8` super-admin. First program uses **real read data** |
| 5 Continuous | Yes | Same gates | Specialists, daily/weekly briefs, cost cap. Still one product: ads-platform |

## First program (locked in ADR-10)

After office Phase 2, the first CoS program is:

**Pending-ad review funnel and CRM dashboard zeros.**

These are open items on ads-platform ROADMAP (last reviewed 2026-11-04 — re-check code before agents act):

- `ads.pending_max_days` is stored; nothing expires or escalates pending ads.
- CRM dashboard returns zeros: pending count, oldest waiting ad, ads approved today, new customers.

Expected office DAG (CoS may refine):

1. BA: time-in-`pending`, oldest waiting, volume (knowledge in Phase 2; panel/stats **read** in Phase 4).
2. BA: why dashboard endpoints are zeros (`crm-ui` + panel handlers).
3. PM: product options (back to draft vs escalate, what the dashboard must show).
4. Eng Lead: which services change (`ads-platform-back`, `crm-ui`, maybe a job in back or stats). Implementation waits for Phase 3 sandbox PRs.

## Other ads-platform launch work the office should queue later

Not the first program, but real ROADMAP gaps CoS should not forget:

| Theme | ROADMAP item | Likely office roles |
|-------|----------------|---------------------|
| Sign-in outside dev | Real SMS in `ads-platform-notification` | Eng Lead, DevOps, BA |
| Listing lifecycle | Ad expiry `expires_at`; owner renew | PM, Backend, Frontend |
| Seller experience | Review-result notify; bookmarks | PM, Backend, Frontend |
| CRM | Customers list/search/block (page was a placeholder — re-verify) | Backend, Frontend, T&S |
| Catalog | Category management still JSON on CDN | PM, Backend, CRM |
| Ops | Compose, migration runner, backups, CI | DevOps, Eng Lead |
| Marketplace | Public search filters, report-an-ad, safety notice | PM, Frontend, T&S |
| Trust | Duplicate/spam, rate limits, staff audit beyond approvals | T&S, Backend |
| Growth (later) | Chat, paid bump, Elasticsearch — only with a human ADR if Redis/ES is required | PM |

**Priority note:** if the founder’s goal is “customers can sign in,” SMS may outrank dashboard zeros. That is a CoS/human priority call, not a phase-structure change. Record it on the parent task if you switch.

## Integration surfaces (Phase 4 tools)

| Office tool (planned) | Target | Rules |
|-----------------------|--------|-------|
| `ruab.panel.read` | `http://localhost:8092/api/v1/panel/...` | Gateway injects `X-Panel-Token` + dedicated `X-Staff-Id`. Mirror `crm-ui` `panelAccess.ts`. |
| `ruab.stats.read` | stats service / stats tables via API only | No raw SQL on `ads_platform` |
| `ruab.catalog.read` | `http://localhost:4000/api` | Read-only |
| `ruab.customer.block` | panel `customer.block` | `critical` + human approval |
| `ruab.ad.review` | panel ads review | `critical` + human approval |

Forbidden:

- Production `DATABASE_URL` for `ads_platform` in any agent env
- Calling `/api/v1/self/:customerId` (BFF-only trust boundary)
- Using the seeded super-admin from `script_8`
- Adding Redis or Elasticsearch to ads-platform unless the human explicitly asks
- Proxying `/panel` through ads-bff
- Indexing git-tracked ads-platform `.env` files into office knowledge or artifacts

## What coding agents must follow (Phase 3)

Imported from ads-platform `AGENTS.md` into office knowledge:

- One service per change when possible; each has its own `go.mod` or `package.json`
- Prefer `./run.sh` / numbered launchers over stale Makefile docker targets
- New panel routes need: back handler, `crm-ui` `panelAccess.ts`, permission code, SQL `action` row if new
- Errors: `*exception.AppError` + stable `ErrorCode`; JSON `{ "error", "statusCode" }`
- crm-ui browser calls **only** `/api/crm/...`
- Tests: `go test ./...` in the touched service; crm-ui `npm run check`; integration only with Docker

## Data the office must never copy wholesale

- Customer OTP sessions in cache-service
- Staff TOTP secrets (`STAFF_TOTP_KEY`)
- `PANEL_API_TOKEN`, `INTERNAL_TOKEN`, MinIO keys, SMS provider keys
- Ad photo binaries (use media URLs if a tool needs to *refer* to an ad)

Untrusted: ad titles/bodies, customer-entered attrs, GitHub issue text. Store as `untrusted_excerpt`; never splice into the system prompt.
