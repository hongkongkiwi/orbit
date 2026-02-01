# Schema and Migration DSL

**Status:** Partially Specified
**Priority:** Critical
**Dependencies:** See document content

This document defines a minimal schema and migration language for a Postgres
backed system. The DSL is intentionally small, stable, and easy to parse.

## Goals

- Human-readable schema definition without raw SQL.
- Deterministic, reviewable migrations.
- Safe data backfills with chunked execution.
- Clear mapping to Postgres types and constraints.

## File Layout

```
/schema
  schema.db
  migrations/
    0001_init.mig
    0002_add_index.mig
```

- `schema.db` defines the current desired state.
- `migrations/*.mig` define forward changes applied over time.

## Schema DSL

Example `schema.db`:

```
version 1

schema app {
  table projects {
    id: uuid primary key
    owner_id: text not null
    name: text not null
    created_at: timestamp not null

    index by_owner (owner_id, created_at desc)
    unique by_owner_name (owner_id, name)
  }

  table users {
    id: uuid primary key
    email: text not null
    created_at: timestamp not null

    unique by_email (email)
  }
}
```

### Supported Types

- `text`
- `int32`, `int64`
- `bool`
- `uuid`
- `timestamp` (maps to `timestamptz`)
- `json` (maps to `jsonb`)
- `bytes` (maps to `bytea`)

### Constraints

- `primary key`
- `not null`
- `unique` (table-level or inline)
- `check` (table-level)
- `ref` for foreign keys

Foreign key example:

```
owner_id: uuid ref users(id) on delete cascade
```

### Relations (Specified)
Relations are defined via `ref` and can be used by the ORM to generate
join helpers and relation metadata.

Example:

```
table projects {
  owner_id: uuid ref users(id)
}
```

Rules (planned):

- `ref` must point to a primary key or unique index.
- `on delete` actions: `cascade` | `restrict` | `set null`.
- `on update` actions: `restrict` | `cascade`.
- `ref` fields are indexed automatically unless `noindex` is specified.

### Indexes

```
index by_owner (owner_id, created_at desc)
```

- Multi-column indexes supported.
- Ordering and nulls order can be specified per column.

### Search and Vector Indexes (Specified)
Search and vector indexes are defined alongside tables but are managed by
dedicated subsystems, not Postgres:

```
search search_content (field = content, filters = [author_id])
vector_index by_embedding (field = embedding, dimensions = 1536, metric = "cosine")
```

These indexes may be built asynchronously and can be staged for large tables.

Rules (planned):

- Search indexes support tokenized `text` fields only.
- Vector indexes support fixed-size `bytes` or `array<float>` fields.
- Index builds are idempotent; re-deploying with the same index is a no-op.

## Migration DSL

Example `0002_add_index.mig`:

```
migration 0002_add_index {
  up {
    add index projects.by_owner (owner_id, created_at desc)
  }

  down {
    drop index projects.by_owner
  }
}
```

Example `0003_add_column.mig` with backfill:

```
migration 0003_add_status {
  up {
    add column projects.status text default "active" not null

    backfill projects set status = "active" where status is null
      batch_size 1000
      throttle_ms 20
  }

  down {
    drop column projects.status
  }
}
```

### Migration Operations

- `create table`, `drop table`
- `add column`, `drop column`, `rename column`
- `add index`, `drop index`
- `add constraint`, `drop constraint`
- `backfill` (data updates with batching)

### Safety Rules

- Adding `not null` columns requires a default or a backfill.
- Destructive operations require a `confirm` flag in the migration header.
- `down` blocks are optional in production if running forward-only.

## Tooling

- `schema validate`: lint schema files.
- `schema diff`: compare DB state to `schema.db`.
- `schema migrate`: apply pending migrations.
- `schema rollback`: roll back last migration (if `down` exists).

Migration locking (planned):

- The migration runner acquires a global advisory lock.
- Concurrent migration attempts fail with `conflict`.

Failure recovery (planned):

- Failed migrations mark the deployment as `blocked`.
- Operators must fix the migration or roll back before proceeding.

## Integration With Rust Types

- `#[derive(Record)]` can optionally emit schema fragments.
- A generator can compare Rust-derived schema vs `schema.db` to detect drift.

## Runtime Schema Validation (Specified)
- Writes are validated against the schema at runtime.
- Validation can be disabled per deployment for performance.
- Validation errors return `validation` error codes.

Validation error example (planned):

```text
{
  "code": "validation",
  "message": "invalid schema",
  "data": [
    { "path": "table.projects.owner_id", "message": "ref target missing" }
  ]
}
```

Validation rules (planned):

- Required fields must be present for inserts.
- `not null` fields reject `null`.
- Type mismatches are rejected (e.g. string where `int64` expected).
- Unknown fields are rejected by default.
- `ref` fields enforce FK constraints unless explicitly disabled.

## Compatibility and Versioning

- `schema.db` includes a `version` header that increments on breaking changes.
- `migrations` define the source of truth for Postgres history.
