# Milestone Issues (Prioritized)

**Status:** Specified
**Priority:** Low
**Dependencies:** See document content

This list splits the implementation TODO into milestone-scoped issues with
priorities. P0 = blocking, P1 = important, P2 = nice-to-have.

## Milestone 0: Foundations

- M0-1 (P0) Define crate boundaries and internal module layout.
- M0-2 (P0) Implement Wasm ABI host registry + JSON ABI.
- M0-3 (P0) Manifest loader/validator for functions/components/cron/http.
- M0-4 (P0) Deployment artifact packaging and versioning.
- M0-5 (P1) Build pipeline hooks for schema/migration validation.

## Milestone 1: Realtime MVP

- M1-1 (P0) Sync protocol server (connect/subscribe/modify).
- M1-2 (P0) Dependency tracking and invalidation loop.
- M1-3 (P0) Module version propagation + cache invalidation.
- M1-4 (P0) Args hash canonicalization across SDKs.
- M1-5 (P1) Client SDK core (query/mutation/action/subscribe).
- M1-6 (P1) Auth scope hashing and identity propagation.
- M1-7 (P2) Journals for pagination on reconnect.

## Milestone 2: Operations and Tooling

- M2-1 (P0) HTTP API endpoints (/api/query|mutation|action).
- M2-2 (P0) Admin API endpoints (deploy, logs, usage, jobs, exports).
- M2-3 (P0) CLI `dev` and `deploy` flow with artifact upload.
- M2-4 (P0) CLI config validation via `orbit_schema.json`.
- M2-5 (P0) Limits + quotas enforcement and error mapping.
- M2-6 (P1) Logs and metrics streaming.
- M2-7 (P1) Backups/exports endpoints and signed URL delivery.
- M2-8 (P1) HTTP actions router + auth modes + idempotency.
- M2-9 (P2) CLI helper commands (schema diff, rollback, data import/export).
- M2-10 (P1) Health/readiness endpoints (`health_endpoints.md`).
- M2-11 (P1) Admin API auth scopes + token service (`token_service.md`).

## Milestone 3: Storage and Scheduling

- M3-1 (P0) Storage service with signed URLs and ACLs.
- M3-2 (P0) Staged upload finalize/abort + metadata.
- M3-3 (P1) Storage retention/GC and CDN caching semantics.
- M3-4 (P0) Durable job queue with retries/backoff.
- M3-5 (P0) Cron scheduler and manifest integration.
- M3-6 (P1) Job status APIs + cancel/dedupe keys.
- M3-7 (P2) Storage export/import bundles (`storage_exports.md`).
- M3-8 (P2) Log streaming protocol (`log_streaming.md`).

## Milestone 4: Advanced Query Features

- M4-1 (P0) Search indexes with build/backfill lifecycle.
- M4-2 (P0) Vector indexes with cosine/dot/l2.
- M4-3 (P1) ORM joins + relations via `ref`.
- M4-4 (P1) Aggregates + typed `AggregateResult`.
- M4-5 (P1) Typed projections + dynamic row maps.
- M4-6 (P2) Raw SQL escape hatch with safety checks.
- M4-7 (P2) Shape inference tooling (`shape_inference.md`).
- M4-8 (P2) Shared cursor format (`cursors.md`).

## Milestone 5: Cloud Product Features

- M5-1 (P0) Usage tracking pipeline + counters.
- M5-2 (P0) Plan enforcement and quota throttling.
- M5-3 (P1) Billing integration + webhooks.
- M5-4 (P1) Trial/credit handling and overage policy.
- M5-5 (P1) Managed AI proxy integration (`ai.md`).
- M5-6 (P1) Secret envelope format + KMS integration (`secret_envelopes.md`).
- M5-7 (P2) Performance stats collection (`performance_stats.md`).
- M5-8 (P2) UDF metrics collection (`udf_metrics.md`).

## Milestone 6: Multi-Region and Connectors

- M6-1 (P0) Primary/replica replication for Postgres.
- M6-2 (P0) Regional routing + session affinity.
- M6-3 (P1) Failover handling and client reconnect semantics.
- M6-4 (P1) Object storage replication across regions.
- M6-5 (P1) Connector config validation + secrets wiring.
- M6-6 (P1) Connector run scheduling (cron/on_mutation/manual).
- M6-7 (P2) Connector run logs + metrics UI endpoints.
- M6-8 (P1) Control plane orchestration (`control_plane.md`).
- M6-9 (P2) Fivetran-style connector protocol (`fivetran_protocol.md`).
- M6-10 (P2) Self-hosted distribution + upgrades (`self_hosted.md`).

## Milestone 7: Quality and Hardening

- M7-1 (P0) Integration test harness (runtime + sync).
- M7-2 (P0) Load testing for subscriptions/actions.
- M7-3 (P1) Failure injection for storage/replication.
- M7-4 (P1) Security reviews (auth, storage, secrets).
- M7-5 (P2) Performance benchmarks and CI gating.
- M7-6 (P2) Load generator and traffic replay (`load_testing.md`).
- M7-7 (P2) Simulation/scenario runner (`simulation.md`).
- M7-8 (P2) System UDF testing (`system_udf_testing.md`).
