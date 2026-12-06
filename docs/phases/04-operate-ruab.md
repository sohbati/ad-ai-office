# Phase 4 — Operate Ruab

**Status:** Not started  
**Goal:** The office can observe Ruab and draft operational actions. Production writes only happen after the human approves. Full role roster exists. First real problem is executed with real (read) data.

Start only if [`03-coding-worker.md`](./03-coding-worker.md) is signed off.

## ads-platform this phase

First time the office **operates a running Ruab**: read panel (`:8092/api/v1/panel`), stats, catalog (`:4000`). Writes (block, review, publish) wait for your approval. Dedicated staff user, never `script_8` super-admin. Re-run the pending-ad program with **read APIs**. Mapping: [ads-platform.md](../architecture/ads-platform.md).

## Prerequisites

- [ ] Phase 3 sign-off
- [ ] Dedicated Ruab **staff** user for the office (not super-admin), with a tiny IAM role
- [ ] `RUAB_PANEL_API_TOKEN` and related secrets only in worker env as `secret_ref`
- [ ] Agreement on which Ruab environment is allowed: **dev/UAT first**, production read-only until a later sign-off note in this file

## In scope

- Tools: `ruab.panel.read`, `ruab.stats.read`, catalog read
- Optional later in this phase, still gated: `ruab.customer.block`, `ruab.ad.review`, marketing publish — **all `critical` + approval**
- Agents: Marketing, Support, Trust & Safety enabled (draft-first)
- Daily CoS brief job (River schedule) — read office state + optional Ruab reads
- First program executed: pending-ad review funnel + CRM dashboard zeros
- Usage page includes Ruab-tool call counts (not just tokens)
- Integrations page shows Ruab base URL (not the token)

## Out of scope

- Unrestricted SQL on `ads_platform`
- SMS send to real customers
- Changing security policies without approval
- Temporal (unless a spike is recorded as not-default)
- Hermes Cloud / Foundry as the office

## Work breakdown

- [ ] Gateway HTTP client for panel/stats/catalog with injected `X-Panel-Token` + dedicated `X-Staff-Id`
- [ ] Redact tokens in `tool_calls.result_redacted` and `args`
- [ ] Policy matrix tests for every new tool × env
- [ ] T&S / Support / Marketing instructions and default grants (read + draft)
- [ ] Daily brief
- [ ] Run the pending-ad program and store the report as a knowledge doc

## Acceptance criteria

- [ ] BA can read pending counts / oldest waiting ad **without** a prod DB URL
- [ ] A T&S draft `customer.block` creates `approvals` and **does not** call Ruab until approved
- [ ] After **reject**, no Ruab write is observed (assert against a fake panel server)
- [ ] After **approve**, fake panel server sees the dedicated staff id, never a model-invented id
- [ ] Super-admin credentials are not in this repo or sandbox env
- [ ] Daily CoS brief appears as a task or message without human prompting
- [ ] Marketing publish tool cannot run in `prod` without approval
- [ ] First program report is attached to the parent task and copied to knowledge
- [ ] Audit chain includes `tool.executed` for the approved write (fake or UAT)

## Automated tests (required)

- [ ] Policy matrix: every `sensitivity=critical` × `env=prod` → `awaiting_approval`
- [ ] Fake panel server: unapproved write count stays 0
- [ ] Approved write uses gateway identity
- [ ] Read tools never send bodies of ads into the system prompt (untrusted envelope test)
- [ ] Replay fixture of panel HTTP (no live prod in CI)

```bash
go test ./...
go test -tags=integration ./...
cd apps/web && npm test && npx playwright test
```

## Manual verification

- [ ] Against **UAT/local** Ruab only: BA read of pending queue
- [ ] One approval of a **harmless** UAT write **or** skip live write and rely on fake server — say which in Notes
- [ ] Confirm production Ruab was not targeted (log base URL)

## Sign-off

| Field | Value |
|-------|-------|
| Signed off by | |
| Date | |
| Notes | Live writes? UAT / none. Base URL used: |

## Handoff to Phase 5

Open [`05-continuous-operation.md`](./05-continuous-operation.md).

Add specialists, hard cost stops, weekly executive report. Introduce Temporal **only** if paused runs are lost across deploys in practice.
