# Feature Parity Checklist

**Status:** Ready for Implementation
**Priority:** Low
**Dependencies:** See document content

This document tracks feature parity for comparison purposes. It is a planning
checklist to ensure the system is comprehensive.

> **Note:** For detailed comparisons with specific platforms, see [comparisons/](../comparisons/). Icing is an original implementation.

## Core Runtime

- Functions (queries, mutations, actions): Specified (`api.md`, `runtime.md`)
- Determinism + sandboxing: Specified (`runtime.md`)
- Wasm ABI: Specified (`runtime.md` + `api.md`)
- JS/TS UDFs: Specified (`js_ts_udfs.md`)
- Transaction semantics: Specified (`transaction_semantics.md`)
- Query planner/optimizer: Specified (`query_planner.md`)

## Data and Storage

- Postgres storage + migrations: Specified (`schema_migrations.md`)
- SQLite backend: Specified (`sqlite_backend.md`)
- Cloudflare D1 backend: Specified (`cloudflare_d1_backend.md`)
- MySQL backend: Specified (`mysql_backend.md`)
- File storage: Specified (`storage.md`)
- Search indexes: Specified (`search_vector.md`, `search_vector_spec.md`)
- Vector indexes: Specified (`search_vector.md`, `search_vector_spec.md`)

## Realtime

- Subscriptions + dependency tracking: Specified (`subscriptions.md`)
- Sync protocol + versioning: Specified (`sync_protocol.md`)
- Client SDK subscription API: Specified (`client_sdk.md`)
- Connection lifecycle: Specified (`connection_lifecycle.md`)
- Backpressure handling: Specified (`connection_lifecycle.md`)
- Subscription retention: Specified (`connection_lifecycle.md`)

## Auth and Identity

- JWT/OIDC validation: Specified (`auth.md`)
- Auth scope in caching: Specified (`auth.md`, `client_sdk.md`)
- Admin auth: Specified (`auth.md`, `admin_api.md`)
- Authorization/RBAC: Specified (`authorization_rbac.md`)
- Row-level security: Specified (`authorization_rbac.md`)

## SDKs and Client APIs

- Client SDK (TypeScript): Specified (`client_sdk.md`)
- Rust Client SDK: Specified (`rust_sdk_spec.md`)
- React hooks (useQuery, useMutation, etc.): Specified (`react_hooks.md`)
- TanStack Query integration: Specified (`tanstack_query_integration_spec.md`)
- HTTP API (one-off calls): Specified (`http_api.md`)
- HTTP actions (inbound): Specified (`http_api.md`)

## Scheduling

- One-off jobs: Specified (`scheduler.md`)
- Cron jobs: Specified (`scheduler.md`)

## Components and Exports

- Component system: Specified (`components.md`, `component_system_spec.md`)
- Exported function registry: Specified (`components.md`)
- Component lifecycle: Specified (`components.md`)

## Observability

- Logs: Specified (`observability.md`)
- Metrics: Specified (`observability.md`)
- Tracing: Specified (`observability.md`)

## Deployments and Tooling

- Deployments + versioning: Specified (`deployments.md`)
- CLI: Specified (`cli_tooling.md`)
- Local dev: Specified (`local_dev.md`)
- Admin control plane: Specified (`admin_api.md`)

## Reliability and Ops

- Backups + restore: Specified (`backups_exports.md`)
- Limits + quotas: Specified (`limits_quotas.md`)
- Security + secrets: Specified (`security.md`)
- Testing harnesses: Specified (`testing.md`, `testing_harness_spec.md`)

## Cloud Product Features

- Billing and plan enforcement: Specified (`cloud_product.md`)
- Usage tracking: Specified (`usage_tracking_spec.md`, `granular_usage_tracking_spec.md`, `cloud_product.md`)

## Multi-Region

- Primary/replica replication: Specified (`multi_region.md`)
- Regional routing and failover: Specified (`multi_region.md`)

## External Connectors

- ETL and integrations: Specified (`connectors.md`)
