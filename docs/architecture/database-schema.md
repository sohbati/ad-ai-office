# Database schema

Engine: **PostgreSQL 16**. Schema: **`office`**. Migrations: **goose** from Phase 1 (do not copy ads-platform’s manual `script_N.sql` practice).

Application role: `office_user`. That role must **not** have `UPDATE` or `DELETE` on `audit_events`.

## DDL (target)

Apply via goose, not by pasting in production. This is the canonical shape.

```sql
CREATE SCHEMA IF NOT EXISTS office;
SET search_path TO office;

CREATE EXTENSION IF NOT EXISTS citext;
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TABLE actors (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  kind          text NOT NULL CHECK (kind IN ('human','agent')),
  display_name  text NOT NULL,
  locale        text NOT NULL DEFAULT 'fa',
  status        text NOT NULL CHECK (status IN ('active','disabled')),
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE humans (
  actor_id uuid PRIMARY KEY REFERENCES actors(id),
  email    citext UNIQUE NOT NULL
);

CREATE TABLE roles (
  id               uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  slug             text UNIQUE NOT NULL,
  title            jsonb NOT NULL,
  responsibilities text NOT NULL,
  can_delegate_to  text[] NOT NULL DEFAULT '{}',
  default_tools    text[] NOT NULL DEFAULT '{}'
);

CREATE TABLE model_providers (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  slug       text UNIQUE NOT NULL,
  base_url   text NOT NULL,
  secret_ref text NOT NULL
);

CREATE TABLE model_refs (
  id                 uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  provider_id        uuid NOT NULL REFERENCES model_providers(id),
  model_id           text NOT NULL,
  input_cost_micros  bigint,
  output_cost_micros bigint,
  UNIQUE (provider_id, model_id)
);

CREATE TABLE agents (
  actor_id       uuid PRIMARY KEY REFERENCES actors(id),
  role_id        uuid NOT NULL REFERENCES roles(id),
  permanence     text NOT NULL CHECK (permanence IN ('permanent','temporary')),
  expires_at     timestamptz,
  instructions   text NOT NULL,
  model_ref_id   uuid NOT NULL REFERENCES model_refs(id),
  max_tokens_day bigint NOT NULL DEFAULT 0,
  executor       text NOT NULL DEFAULT 'go_loop'
);

CREATE TABLE tools (
  slug         text PRIMARY KEY,
  env_scope    text NOT NULL CHECK (env_scope IN ('none','dev','staging','prod')),
  sensitivity  text NOT NULL CHECK (sensitivity IN ('low','high','critical')),
  description  text NOT NULL
);

CREATE TABLE agent_tool_grants (
  agent_id uuid NOT NULL REFERENCES agents(actor_id),
  tool     text NOT NULL REFERENCES tools(slug),
  effect   text NOT NULL CHECK (effect IN ('allow','deny')),
  PRIMARY KEY (agent_id, tool)
);

CREATE TABLE tasks (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  parent_id     uuid REFERENCES tasks(id),
  title         text NOT NULL,
  brief         text NOT NULL,
  status        text NOT NULL,
  priority      text NOT NULL CHECK (priority IN ('low','normal','high','critical')),
  env           text NOT NULL DEFAULT 'dev',
  assignee_id   uuid REFERENCES actors(id),
  created_by    uuid NOT NULL REFERENCES actors(id),
  review_policy text NOT NULL DEFAULT 'none',
  created_at    timestamptz NOT NULL DEFAULT now(),
  updated_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE task_deps (
  task_id uuid NOT NULL REFERENCES tasks(id),
  blocks  uuid NOT NULL REFERENCES tasks(id),
  PRIMARY KEY (task_id, blocks),
  CHECK (task_id <> blocks)
);

CREATE TABLE runs (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  task_id       uuid NOT NULL REFERENCES tasks(id),
  agent_id      uuid NOT NULL REFERENCES agents(actor_id),
  status        text NOT NULL,
  pause_reason  text,
  error_code    text,
  started_at    timestamptz,
  ended_at      timestamptz,
  input_tokens  bigint NOT NULL DEFAULT 0,
  output_tokens bigint NOT NULL DEFAULT 0
);

CREATE UNIQUE INDEX runs_one_active_per_agent
  ON runs (agent_id) WHERE status IN ('queued','running','paused');

CREATE TABLE run_turns (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  run_id     uuid NOT NULL REFERENCES runs(id) ON DELETE CASCADE,
  seq        int NOT NULL,
  role       text NOT NULL,
  content    jsonb NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (run_id, seq)
);

CREATE TABLE tool_calls (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  run_id          uuid NOT NULL REFERENCES runs(id),
  turn_id         uuid NOT NULL REFERENCES run_turns(id),
  tool            text NOT NULL REFERENCES tools(slug),
  args            jsonb NOT NULL,
  result_redacted jsonb,
  status          text NOT NULL
);

CREATE TABLE approvals (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tool_call_id uuid REFERENCES tool_calls(id),
  task_id      uuid REFERENCES tasks(id),
  policy       text NOT NULL,
  env          text NOT NULL,
  requested_at timestamptz NOT NULL DEFAULT now(),
  decided_at   timestamptz,
  decided_by   uuid REFERENCES humans(actor_id),
  decision     text CHECK (decision IN ('approved','rejected')),
  reason       text,
  CHECK (tool_call_id IS NOT NULL OR task_id IS NOT NULL)
);

CREATE TABLE threads (
  id      uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  kind    text NOT NULL CHECK (kind IN ('cos_chat','task_comment','escalation')),
  task_id uuid REFERENCES tasks(id)
);

CREATE TABLE messages (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  thread_id  uuid NOT NULL REFERENCES threads(id),
  actor_id   uuid NOT NULL REFERENCES actors(id),
  body       text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE knowledge_docs (
  id     uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  slug   text UNIQUE NOT NULL,
  title  text NOT NULL,
  body   text NOT NULL,
  source text NOT NULL,
  fts    tsvector GENERATED ALWAYS AS (to_tsvector('simple', title || ' ' || body)) STORED
);

CREATE INDEX knowledge_docs_fts_idx ON knowledge_docs USING gin (fts);

CREATE TABLE memory_items (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  scope      text NOT NULL CHECK (scope IN ('org','agent','task')),
  agent_id   uuid REFERENCES agents(actor_id),
  task_id    uuid REFERENCES tasks(id),
  kind       text NOT NULL,
  content    text NOT NULL,
  source_run uuid REFERENCES runs(id),
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE usage_events (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  run_id        uuid NOT NULL REFERENCES runs(id),
  model_ref_id  uuid NOT NULL REFERENCES model_refs(id),
  input_tokens  bigint NOT NULL,
  output_tokens bigint NOT NULL,
  cost_micros   bigint NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE usage_daily (
  day           date NOT NULL,
  agent_id      uuid NOT NULL REFERENCES agents(actor_id),
  input_tokens  bigint NOT NULL DEFAULT 0,
  output_tokens bigint NOT NULL DEFAULT 0,
  cost_micros   bigint NOT NULL DEFAULT 0,
  PRIMARY KEY (day, agent_id)
);

CREATE TABLE integrations (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  kind       text NOT NULL,
  name       text NOT NULL,
  config     jsonb NOT NULL,
  secret_ref text,
  enabled    boolean NOT NULL DEFAULT false
);

CREATE TABLE audit_events (
  id        bigserial PRIMARY KEY,
  at        timestamptz NOT NULL DEFAULT now(),
  actor_id  uuid REFERENCES actors(id),
  action    text NOT NULL,
  entity    text NOT NULL,
  entity_id uuid,
  payload   jsonb NOT NULL,
  prev_hash bytea,
  hash      bytea NOT NULL
);

-- River tables are created by the River migrator in Phase 1/2.
```

## Seed (Phase 1)

- One `humans` row for the owner (email from env).
- Roles: at least `chief_of_staff`, `product_manager`, `engineering_lead`, `business_analyst` (other slugs may be seeded disabled).
- One placeholder `model_providers` / `model_refs` row even before LLM is wired (so agents can be created).
- Built-in tools: `knowledge_search`, `memory_read`, `memory_write`, `create_task`, `delegate_task`, `comment_on_task`, `escalate_to_human`, `request_approval`, `attach_artifact`.

## Indexes (beyond PK)

- `tasks (status, priority, updated_at DESC)`
- `tasks (assignee_id, status)`
- `approvals (decision) WHERE decision IS NULL`
- `runs (task_id, started_at DESC)`
- `messages (thread_id, created_at)`
