# Roadmap

Detailed checklists live in `docs/phases/`. This page is the map.

The only product under management is [ads-platform](https://github.com/sohbati/ads-platform). See [architecture/ads-platform.md](./architecture/ads-platform.md) so office phases are not confused with ads-platform ROADMAP phases.

## Phases

| Phase | Outcome | Agents live | Exit test |
|-------|---------|-------------|-----------|
| 0 Architecture | This documentation set, approved ADRs | None | Owner approved 1–7 |
| 1 Control plane | Dashboard + CRUD; humans can assign and close tasks; no LLM required | Directory only (four roles seeded) | API contract tests + Playwright on core screens |
| 2 First working org | CoS NL + PM + BA + Eng Lead with in-process tools | 4 permanent | Golden-path eval: NL request becomes DAG + report |
| 3 Coding worker | BE/FE/QA in Docker sandbox vs ads-platform clone; PRs not prod | +3 engineers | Sandbox cannot reach prod DSN |
| 4 Operate Ruab | Read-only Ruab tools; T&S/Support/Marketing drafts; gated writes | Full roster | Every prod write blocked without approval |
| 5 Continuous | Schedules, specialists, cost hard-stop, weekly brief; Temporal only if needed | Permanent + ephemeral | Budget kill-switch + 7-day soak |

## Tests by layer (all implementation phases)

| Layer | Tool |
|-------|------|
| Go unit | `go test ./...` next to code |
| API contract | `httptest` against `office-api` |
| Migrations | goose `up` / `down` on a throwaway DB in CI |
| Web unit | Vitest (crm-ui pattern) |
| Web e2e | Playwright, `fa` and `en` |
| Agent loop | Fake `CompletionClient` with scripted tool calls |
| Policy | Table tests: tool × env × sensitivity → execute / pause / deny |
| Sandbox (Phase 3) | Testcontainers, egress allowlist |

## Risks

| Risk | Mitigation |
|------|------------|
| Prompt injection from ads / issues / web | Untrusted envelope, allowlists, approvals on writes |
| Cost runaway | Per-agent daily cap, run iteration budget, kill switch |
| Too many agents | Four live agents until one measured Ruab win |
| Docker daemon unavailable | Phase 3 blocked; no host-shell tool |
| Ruab has no CI | Office runs unit tests in sandbox; do not invent Ruab CI unless asked |
| Tracked `.env` in ads-platform | Exclude from clone; scan artifacts |
| Founder bottleneck | CoS is the only NL inbox |

## Infrastructure

**Now (Phase 1):** PostgreSQL 16, Go 1.25, Node 25.

**Phase 2:** one OpenAI-compatible or Anthropic API key.

**Phase 3:** Docker Desktop actually running, GitHub App, sandbox image.

**Not for MVP:** Kubernetes, Redis, Temporal, Hermes Cloud, Foundry, Elasticsearch.
