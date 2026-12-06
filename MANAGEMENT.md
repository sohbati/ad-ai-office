# How to manage this project

This file is the operating guide for the human owner. After each phase, open that phase’s markdown file, tick every acceptance and test box, sign it off, then start the next file. Do not skip ahead.

## Rules

1. **One phase at a time.** Phase N is closed only when its file is signed off.
2. **Acceptance before features.** If a checklist item is not true, the phase is not done — even if code exists.
3. **Tests are part of the phase**, not a follow-up. A phase without the listed automated tests is incomplete.
4. **Do not widen scope.** Temporary specialists, Hermes, Temporal, Ruab writes, and the full twelve-role roster are assigned to later phases on purpose.
5. **Security is not optional.** Production Ruab credentials never enter agent context. Prod-tagged tools never execute without an approval row.
6. **ads-platform stays a separate repo and database.** Integrate through allowlisted tools only.

## Board

Update the Status column when you sign a phase file.

| Phase | File | Status | Signed off |
|-------|------|--------|------------|
| 0 Architecture | [docs/phases/00-architecture.md](./docs/phases/00-architecture.md) | Complete | 2026-12-06 |
| 1 Control plane | [docs/phases/01-control-plane.md](./docs/phases/01-control-plane.md) | Not started | |
| 2 First working org | [docs/phases/02-first-working-org.md](./docs/phases/02-first-working-org.md) | Not started | |
| 3 Coding worker | [docs/phases/03-coding-worker.md](./docs/phases/03-coding-worker.md) | Not started | |
| 4 Operate Ruab | [docs/phases/04-operate-ruab.md](./docs/phases/04-operate-ruab.md) | Not started | |
| 5 Continuous operation | [docs/phases/05-continuous-operation.md](./docs/phases/05-continuous-operation.md) | Not started | |

## After you complete a phase

1. Run every automated test listed in that phase file.
2. Perform the manual verification steps.
3. Tick the boxes in the phase file (commit the file so git records the sign-off).
4. Fill **Signed off by**, **Date**, and **Notes**.
5. Update this board.
6. Read **Handoff to next phase** at the bottom of the phase file before writing any new code.

## Approved constraints (do not reopen without a new ADR)

Recorded in [docs/architecture/decisions.md](./docs/architecture/decisions.md):

1. Custom Go control plane and thin Go agent loop for MVP.
2. Hermes Agent only as a later coding worker (Phase 3+), not the org runtime.
3. Modular monolith: `office-api` + `office-worker` + `office-web`.
4. PostgreSQL task machine + River jobs now; Temporal later.
5. Separate database and repository from ads-platform.
6. First live agents: Chief of Staff, Product Manager, Engineering Lead, Business Analyst.
7. First real Ruab problem after Phase 2: pending-ad review funnel and CRM dashboard zeros.

## Where to look things up

| Question | Document |
|----------|----------|
| How does this relate to ads-platform? | [docs/architecture/ads-platform.md](./docs/architecture/ads-platform.md) |
| Why this shape? | [docs/architecture/decisions.md](./docs/architecture/decisions.md) |
| What is a Task vs a Run? | [docs/architecture/domain-model.md](./docs/architecture/domain-model.md) |
| Which package may call which? | [docs/architecture/service-boundaries.md](./docs/architecture/service-boundaries.md) |
| Schema / migrations | [docs/architecture/database-schema.md](./docs/architecture/database-schema.md) |
| HTTP and tool contracts | [docs/architecture/api-contracts.md](./docs/architecture/api-contracts.md) |
| What is forbidden? | [docs/architecture/security.md](./docs/architecture/security.md) |
| Which dashboard screen in which phase? | [docs/architecture/dashboard.md](./docs/architecture/dashboard.md) |
