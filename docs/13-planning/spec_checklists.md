# Spec Implementation Checklists

**Status:** Specified
**Priority:** Low
**Dependencies:** See document content

This document summarizes implementation checklists per new spec area.

## UDF Toolchain

- [ ] Build JS/TS bundler with deterministic output (`udf_toolchain.md`) — 5d — owner: runtime — deps: artifact packaging, function registry schema — critical: no
- [ ] Emit `functions.json` from JS/TS exports — 3d — owner: runtime — deps: JS bundler output — critical: no
- [ ] Generate sourcemaps and integrate stack trace mapping — 2d — owner: runtime — deps: JS bundler output — critical: no

## Node Executor

- [ ] Implement Node worker pool with limits (`node_executor.md`) — 5d — owner: runtime — deps: JS toolchain output, limits enforcement — critical: no
- [ ] Enforce action timeouts and memory caps — 3d — owner: runtime — deps: worker pool, limits enforcement — critical: no
- [ ] Capture stdout/stderr into logs — 2d — owner: runtime — deps: worker pool, log pipeline — critical: no
- [ ] Add Node executor integration tests — 2d — owner: runtime — deps: worker pool — critical: no

## Value Encoding

- [ ] Implement JSON tagged encoding for bytes/int64/timestamp (`value_encoding.md`) — 3d — owner: db — deps: schema types — critical: yes
- [ ] Implement packed value encoding for storage — 4d — owner: db — deps: JSON tagged encoding — critical: no
- [ ] Validate IDs against table names — 1d — owner: db — deps: schema validation — critical: yes
- [ ] Add value encoding conformance tests — 2d — owner: db — deps: JSON tagged encoding — critical: yes

## Cursors

- [ ] Implement base64url cursor encoding (`cursors.md`) — 2d — owner: realtime — deps: sync protocol, query key hashing — critical: no
- [ ] Validate cursor TTL and query key hash — 1d — owner: realtime — deps: cursor encoding — critical: no
- [ ] Cursor interoperability tests — 1d — owner: realtime — deps: cursor encoding — critical: no

## Auth Providers

- [ ] Provider config mapping (WorkOS/Auth0/etc) — 4d — owner: auth — deps: auth model — critical: no
- [ ] Claim normalization into identity model — 2d — owner: auth — deps: provider mapping — critical: no
- [ ] Provider integration tests — 2d — owner: auth — deps: provider mapping — critical: no

## Token Service

- [ ] Issue/refresh/revoke admin tokens — 3d — owner: control-plane — deps: admin API auth scopes — critical: yes
- [ ] Add audit log entries for token operations — 2d — owner: control-plane — deps: audit log pipeline — critical: no
- [ ] Token revocation tests — 1d — owner: control-plane — deps: token service — critical: no

## Control Plane + Config Loader

- [ ] Node registration + heartbeat — 4d — owner: control-plane — deps: control plane API — critical: yes
- [ ] Dynamic config cache + feature flags — 3d — owner: control-plane — deps: config loader — critical: no
- [ ] Leader election for migrations/index builds — 3d — owner: control-plane — deps: migrations engine — critical: yes
- [ ] Control plane failover tests — 2d — owner: control-plane — deps: leader election — critical: no

## Self-Hosted

- [ ] Docker packaging + binary distribution — 4d — owner: ops — deps: deployment artifacts — critical: no
- [ ] Upgrade and migration strategy — 3d — owner: ops — deps: migrations engine — critical: no
- [ ] Self-hosted upgrade tests — 2d — owner: ops — deps: upgrade strategy — critical: no

## Observability Internals

- [ ] Log streaming endpoint + protocol — 3d — owner: platform — deps: log pipeline, admin API — critical: no
- [ ] Performance stats aggregation — 3d — owner: platform — deps: metrics pipeline — critical: no
- [ ] Per-function metrics — 2d — owner: platform — deps: metrics pipeline — critical: no
- [ ] Observability integration tests — 2d — owner: platform — deps: log streaming — critical: no

## Event Bus + Change Streams

- [ ] Internal event queue for invalidations — 4d — owner: realtime — deps: subscriptions invalidation — critical: yes
- [ ] Change stream export endpoint + cursors — 3d — owner: realtime — deps: event bus, admin API — critical: no
- [ ] Change stream tests — 2d — owner: realtime — deps: change stream endpoint — critical: no

## Storage Export/Import

- [ ] Zip bundle export + manifest — 3d — owner: storage — deps: storage metadata — critical: no
- [ ] Import validation + conflict handling — 2d — owner: storage — deps: export bundle format — critical: no
- [ ] Storage export/import tests — 2d — owner: storage — deps: export/import — critical: no

## Load Testing + Simulation

- [ ] Load generator tool — 3d — owner: platform — deps: HTTP API, sync protocol — critical: no
- [ ] Scenario runner with fault injection — 4d — owner: platform — deps: load generator, multi-region failover — critical: no
- [ ] Load test baseline report — 2d — owner: platform — deps: load generator — critical: no

## Secrets/KMS

- [ ] Envelope encryption for secrets — 3d — owner: security — deps: secrets manager — critical: no
- [ ] KMS integration and rotation — 4d — owner: security — deps: envelope encryption — critical: no
- [ ] Secret rotation tests — 2d — owner: security — deps: KMS integration — critical: no

## Analytics

- [ ] Event pipeline with opt-out — 3d — owner: platform — deps: analytics config flag — critical: no

## SDK Packaging

- [ ] JS SDK packaging + release automation — 3d — owner: sdk — deps: client SDK core — critical: yes
- [ ] Rust SDK crate packaging — 2d — owner: sdk — deps: Rust SDK core — critical: no
- [ ] SDK versioning policy enforcement — 1d — owner: sdk — deps: release automation — critical: yes
- [ ] Local store persistence adapter — 3d — owner: sdk — deps: client SDK cache — critical: no

## DB Backends

- [ ] MySQL backend feasibility prototype — 4d — owner: db — deps: migrations engine — critical: no
- [ ] SQLite backend feasibility prototype — 3d — owner: db — deps: migrations engine — critical: no
- [ ] Cloudflare D1 feasibility prototype — 3d — owner: db — deps: sqlite adapter — critical: no

## Fivetran Connectors

- [ ] Implement Fivetran source protocol adapter — 4d — owner: connectors — deps: connector runtime — critical: no
- [ ] Implement Fivetran destination protocol adapter — 3d — owner: connectors — deps: connector runtime — critical: no
- [ ] Connector protocol tests — 2d — owner: connectors — deps: protocol adapters — critical: no

## System UDF Testing

- [ ] Build system UDF test harness — 3d — owner: control-plane — deps: system UDFs — critical: no
- [ ] Add coverage for schema/index/usage UDFs — 2d — owner: control-plane — deps: test harness — critical: no
