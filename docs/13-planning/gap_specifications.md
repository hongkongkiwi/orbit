# Gap Specifications (Draft)

**Status:** Specified
**Priority:** Low
**Dependencies:** See document content

This document provides concrete specification decisions for gaps identified in
parity analysis. Each section should be treated as a draft spec to be folded
into the primary documents over time.

## Runtime Execution Modes

- Primary runtime: Rust/Wasm (wasm32-wasip1).
- Optional compatibility runtime (future): JS isolate with a reduced syscall
  surface. If added, it must share the same host APIs and determinism rules.
- Resource limits are enforced via wasm fuel (queries/mutations) and wall time
  (actions); limit violations return `timeout` or `quota_exceeded`.

## Version Propagation and Cache Invalidation

- Server sends `server_info` after sync connect with `module_version`.
- HTTP responses include `X-Module-Version` and `X-Server-Info`.
- Clients drop cache and resubscribe when `module_version` changes.

## Args Hash Canonicalization

- Canonicalize args using RFC 8785 JSON Canonicalization (JCS).
- Hash with SHA-256 to compute `args_hash`.
- Pagination `journal` participates in the args hash.

## Manifest Semantics

### functions.json

- Source of truth for callable functions and their kinds.
- Runtime rejects requests to paths not present in the registry.
- Registry is versioned; `module_version` is propagated to clients.

### components.json

- Defines exported surface per component.
- Only exported functions are callable by external clients.

### cron.json

- Defines scheduled jobs at deploy time.
- Scheduler validates handler paths against functions.json.

### http_actions.json

- Defines HTTP routes, auth modes, and handler paths.
- Gateway validates route + auth before calling handler.

## HTTP Action Auth

- Auth modes: public/user_jwt/admin/hmac.
- HMAC uses `X-Signature` + `X-Timestamp` with 5-minute skew tolerance.
- Signature covers method + path + body + timestamp.

## HTTP Actions Contract

- Request passed to handler:
  - `method`, `path`, `headers`, `query`, `body` (raw bytes + content type)
- Response from handler:
  - `status`, `headers`, `body` (bytes)
- Streaming is not supported in v1.
- Auth modes: public/user_jwt/admin/hmac (see http_api.md).

## Object Storage

- Signed URL format: `?expires=<ts>&method=GET&signature=<hmac>`
- Upload flow: generate_upload_url -> client upload -> finalize metadata.
- Finalization is idempotent; abort deletes staged uploads.
- Provider abstraction:
  - S3-compatible in production
  - local filesystem in dev
- Retention/GC:
  - periodic scan for unreferenced StorageId values
  - configurable retention window
- CDN semantics:
  - cache headers per URL; optional CDN integration.
- ACL: private by default; optional public objects via explicit allowlist.

## AI / Embeddings / Inference

- Provider config via deployment config (provider name, secret id, base URL).
- Embedding pipelines:
  - trigger on insert/update
  - batch backfill job
- Inference:
  - non-deterministic, actions-only
  - optional streaming with delta + done events
- Usage metering:
  - tokens and requests count toward plan quotas
  - usage records aggregate per minute/hour/day

## Usage Tracking and Limits

- Counters:
  - invocations, storage bytes, bandwidth, AI tokens
- Windows:
  - per-minute and per-day rolling windows
- Enforcement:
  - hard limit -> `quota_exceeded`
  - rate limit -> `rate_limit`

## Error Codes and Retry Semantics

- Add error codes: `rate_limit`, `quota_exceeded`, `timeout`, `unavailable`.
- Retry guidance:
  - retryable: `rate_limit`, `timeout`, `unavailable`
  - not retryable: `quota_exceeded`, `validation`, `auth`, `conflict`

## Search and Vector Indexes

- Vector type: `Vec<f32>` with fixed dimensions.
- Metrics: `cosine` | `dot` | `l2`.
- Index states: `building` | `ready` | `failed`.
- Filters: equality only in v1.

## ORM / Data Access

- Relations declared via `ref` in schema.
- Join API:
  - `join(kind, on_expr)` returning typed `(L, R)` tuples.
- Projections:
  - `select::<Projection>()` for typed projections.
  - `select_fields(fields)` for dynamic row maps.
- Aggregates:
  - `count/sum/min/max/avg` returning `AggregateResult`.
- Raw SQL escape hatch (optional): only in actions, parameterized only,
  single-statement, read-only by default.

## Migrations: confirm syntax

- Destructive migrations require:

```text
migration 0004_drop_table {
  confirm true
  up { drop table ... }
}
```

## Observability

- Log schema fields:
  - `request_id`, `function_path`, `kind`, `duration_ms`, `level`, `message`
- Metrics naming:
  - `icing.query.latency_ms`, `icing.mutation.latency_ms`,
    `icing.subscriptions.active`, `icing.storage.bytes`
- Retention:
  - default 7 days; tier-based overrides.
- Metrics windows:
  - 1m/5m/1h aggregation; cardinality caps on labels.

## Scheduler Semantics

- Job payload schema includes `id`, `name`, `handler`, `args`, `status`.
- Dedupe key optional; prevents duplicate scheduled jobs.
- Retry backoff: exponential with jitter.
- Job inspection APIs for status and filtering.

## CLI and Config

- `icing.toml` schema includes:
  - deployment URL, auth providers, storage backend, AI providers.
- Env vars:
  - `ICING_DEPLOYMENT`, `ICING_ADMIN_KEY`.
- JSON schema: [icing_schema.json](../12-reference/schemas/icing_schema.json).

## Multi-Region

- Session affinity to region based on gateway routing.
- Failover forces reconnect and cache reset.
- Writes go to primary region; replicas are read-only.

## Connectors

- Config schema:
  - provider, credentials, tables, schedule.
- Run states: `pending`, `running`, `failed`, `completed`.
- Triggers: schedule, on_mutation, manual.
- Retry policy: max attempts, backoff, jitter.
