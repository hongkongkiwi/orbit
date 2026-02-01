# Implementation TODO

**Status:** Specified
**Priority:** Low
**Dependencies:** See document content

This list captures remaining implementation work to realize the specs.

## Foundations

- [ ] Define crate boundaries and internal module layout.
- [ ] Implement Wasm ABI host function registry + JSON ABI.
- [ ] Build manifest loaders/validators (functions/components/cron/http).
- [ ] Implement deployment artifact packaging and versioning.

## Runtime and Functions

- [ ] Enforce determinism rules in queries/mutations.
- [ ] Implement action-only host APIs (http, storage, scheduler).
- [ ] Add action `run_query`/`run_mutation` bridge calls.
- [ ] Enforce resource limits (CPU, wall time, memory, payload).
- [ ] Map limit violations to `timeout`/`quota_exceeded`.
- [ ] (Optional) JS isolate compatibility runtime.
- [ ] Implement JS/TS UDF toolchain build pipeline (`js_ts_udfs.md`, `udf_toolchain.md`).
- [ ] Add Node executor for actions (`node_executor.md`).
- [ ] Implement system UDFs for control plane (`system_udfs.md`).
- [ ] JS/TS UDF tests and fixtures (`udf_testing.md`).

## Auth and Identity

- [ ] Implement JWT/OIDC validation and auth scope hashing.
- [ ] Admin auth key handling and rotation.
- [ ] Secrets manager integration.
- [ ] Add provider integrations (WorkOS/Auth0/etc) (`auth_providers.md`).
- [ ] Implement token service for admin tooling (`token_service.md`).

## Data Layer and ORM

- [ ] Implement SQLite storage backend (`sqlite_backend.md`).
- [ ] Implement PostgreSQL storage backend.
- [ ] Implement Cloudflare D1 storage backend (`cloudflare_d1_backend.md`).
- [ ] Implement MySQL storage backend.
- [ ] Implement storage abstraction trait.
- [ ] Implement schema DSL + migrations engine.
- [ ] Runtime schema validation for writes.
- [ ] Query builder with filters/order/limits.
- [ ] Joins and relations (`ref`) with typed helpers.
- [ ] Aggregates with typed `AggregateResult`.
- [ ] Pagination with `Page<T>` and journal tokens.
- [ ] Typed projections + dynamic row maps.
- [ ] Raw SQL escape hatch with safety checks.
- [ ] Implement value encoding + ID scheme (`value_encoding.md`).
- [ ] Add shape inference tooling (`shape_inference.md`).
- [ ] Implement shared cursor format (`cursors.md`).

## Search and Vector

- [ ] Full-text indexes (build/backfill/state transitions).
- [ ] Vector indexes with metrics (cosine/dot/l2).
- [ ] Query/filter support for search + vector.

## Realtime and Sync

- [ ] Sync protocol server (connect/subscribe/modify).
- [ ] Dependency tracking + invalidation.
- [ ] Module version propagation and cache invalidation.
- [ ] Args hash canonicalization in SDKs.
- [ ] Subscription reconnect and journal replay.
- [ ] Internal event bus for realtime updates (`event_bus.md`).
- [ ] Change stream export API (`change_streams.md`).

## Client SDKs

- [ ] JS/TS SDK implementation for query/mutation/action/subscribe.
- [ ] React hooks (useQuery, useMutation, useAction, etc) (`react_hooks.md`).
- [ ] WebSocket sync client with reconnect/backoff.
- [ ] Idempotency key support for actions.
- [ ] Typed response decoding for Page/AggregateResult.
- [ ] SDK packaging + release strategy (`sdk_packaging.md`).
- [ ] Local store persistence (`sdk_packaging.md`).

## HTTP API and HTTP Actions

- [ ] Implement /api/query, /api/mutation, /api/action endpoints.
- [ ] HTTP action router + auth modes (public/user/admin/hmac).
- [ ] Idempotency key cache for actions (optional).
- [ ] CORS policy config and enforcement.

## Storage

- [ ] Storage service with signed URLs and ACLs.
- [ ] Staged uploads + finalize/abort semantics.
- [ ] Metadata + retention + GC.
- [ ] CDN caching semantics and invalidation.
- [ ] Multi-region object replication.
- [ ] Storage export/import bundles (`storage_exports.md`).

## Scheduler

- [ ] Durable job queue with retries and backoff.
- [ ] Dedupe key handling and idempotency.
- [ ] Job status APIs (get/list/cancel).
- [ ] Cron scheduler and manifest integration.

## AI

- [ ] Provider adapters (managed + self-hosted).
- [ ] Embedding pipelines and backfills.
- [ ] Inference API + streaming support.
- [ ] Usage metering and quota enforcement.
- [ ] AI logs and error mapping.
- [ ] Managed AI proxy integration (`ai.md`).

## Observability

- [ ] Log capture and streaming.
- [ ] Metrics aggregation windows and cardinality limits.
- [ ] Trace propagation and request ids.
- [ ] Audit logs for admin actions.
- [ ] Tier-based retention policies.
- [ ] Log streaming protocol (`log_streaming.md`).
- [ ] Performance stats collection (`performance_stats.md`).
- [ ] Per-function UDF metrics (`udf_metrics.md`).

## Admin API and CLI

- [ ] Admin API for deployments, logs, usage, jobs, exports.
- [ ] CLI init/dev/deploy/logs/schema/migrate commands.
- [ ] CLI config (`orbit.toml`) and env var support.
- [ ] Validate `orbit.toml` against [orbit_schema.json](../12-reference/schemas/orbit_schema.json).

## Backups and Exports

- [ ] Snapshot exports (JSON/CSV).
- [ ] Restore workflows and versioned backups.
- [ ] Signed URL delivery for exports.
- [ ] Export manifest format (`export_manifest_schema.json`).

## Cloud Product

- [ ] Usage tracking system (`usage_tracking_spec.md`):
  - [ ] Core data types (UsageEvent, MetricRecord, Quota, LimitDefinition).
  - [ ] UsageCollector with buffering and time-window aggregation.
  - [ ] Collection points in Gateway, Runtime, and Storage layers.
  - [ ] QuotaEnforcer with hard/soft/rate limit strategies.
  - [ ] Token bucket rate limiter per organization.
  - [ ] UsageStorage trait and PostgreSQL implementation.
  - [ ] BillingProvider trait for Stripe integration.
  - [ ] BillingPipeline for usage-based pricing.
  - [ ] AnalyticsPipeline for product insights.
  - [ ] Admin API endpoints for usage/quotas.
  - [ ] CLI commands (usage show/history, quota get/set, reports).
- [ ] Usage counters and aggregation pipeline.
- [ ] Billing integration and webhook processing.
- [ ] Plan entitlements and enforcement.
- [ ] Trial/credit handling.

## Multi-Region

- [ ] Primary/replica replication for Postgres.
- [ ] Regional routing and session affinity.
- [ ] Failover handling and client reconnect behavior.
- [ ] Control plane orchestration (`control_plane.md`).
- [ ] Health/readiness endpoints (`health_endpoints.md`).
- [ ] Dynamic config loader + feature flags (`config_loader.md`).

## Connectors (ETL)

- [ ] Connector config validation and secrets wiring.
- [ ] Run scheduling (cron/on_mutation/manual).
- [ ] Retry/backoff policies and run state tracking.
- [ ] Run logs and metrics.
- [ ] Fivetran-style connector protocol (`fivetran_protocol.md`).

## Testing and Hardening

- [ ] Integration test harness for runtime + sync.
- [ ] Load tests for subscriptions and actions.
- [ ] Failure injection for replication and storage.
- [ ] Security reviews for auth, storage, and secrets.
- [ ] Load generator and traffic replay (`load_testing.md`).
- [ ] Scenario simulation runner (`simulation.md`).
- [ ] System UDF testing (`system_udf_testing.md`).

## Self-Hosted

- [ ] Self-hosted packaging and upgrade flow (`self_hosted.md`).
- [ ] Local backend binary distribution (`self_hosted.md`).

## Cryptography

- [ ] Secret envelope format + KMS integration (`secret_envelopes.md`).

## Analytics

- [ ] Product analytics pipeline (`product_analytics.md`).
