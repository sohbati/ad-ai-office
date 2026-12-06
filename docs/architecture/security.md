# Security

Security is a first-class requirement, not a Phase 5 add-on. If a phase cannot meet the rules below, that phase is not done.

## Secrets

- Production credentials never appear in agent instructions, tool arguments as seen by the model, `run_turns`, or `run_artifacts`.
- Store **pointers** (`secret_ref`, e.g. `env:RUAB_PANEL_API_TOKEN`) in Postgres. Material lives in environment or a vault.
- `.env` is gitignored. `.env.example` has empty keys.
- ads-platform has git-tracked `.env` files. Phase 3 clones **must** exclude them and run a secret scanner before indexing artifacts.

## Least privilege

- Tool grants = `(role defaults ∪ extra allows) − denials`.
- Disabled or expired agents cannot start runs.
- Ruab panel writes (Phase 4) impersonate a **dedicated staff user** with a tiny IAM role — never the super-admin from ads-platform `script_8`.
- No `sql_query` tool against `ads_platform`. Analytics go through a read API or a reporting view the gateway owns.

## Environments

Default task `env` is `dev`. `prod` is deny-by-default.

Must require a human approval before execute:

- Production deployments
- Database migrations
- Financial operations (when they exist)
- Publishing marketing content
- Security policy changes
- Customer block / ad take-down

## Isolation

- Phase 1–2: no host shell. Tools are in-process (knowledge, tasks, memory).
- Phase 3: coding runs in Docker. No host mounts except a throwaway workspace. Network allowlist: LLM provider, GitHub, package proxies. **Not** `localhost:8092` or the prod DSN.
- Phase 3 is **blocked** until `docker info` succeeds on the machine that will run workers.

## Prompt injection

- External content is wrapped as `{ "untrusted": true, "source": "...", "data": "..." }`.
- System prompt is stable and does not include retrieved ad bodies or GitHub issue text.
- HTML/script stripped from tool results before persistence.
- Tool names and JSON schemas are the only extra instruction channel besides the role prompt.

## Audit

- `audit_events` is insert-only for the app role.
- Hash chain: `hash = SHA-256(prev_hash || canonical_payload)` for approvals, tool executes, agent enablement, `secret_ref` changes.
- Dashboard can read audit; it cannot edit it.

## Authn / authz (MVP)

- One human owner.
- Session cookie, HttpOnly, Secure in non-local, SameSite=Lax.
- CSRF on cookie-authenticated POST (or same-site BFF pattern like crm-ui).
- No public unauthenticated API except `/healthz`.

## What this repo must never do

- Log `Authorization`, `X-Panel-Token`, or LLM API keys.
- Give an agent unrestricted production database access.
- Run `go_loop` or Hermes with the founder’s personal GitHub credentials; use a GitHub App (Phase 3).
- Treat Cursor / Claude / Codex sessions as production agents.
