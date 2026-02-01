# System Overview

This document ties together the core specs and outlines the intended structure
for an original, Rust-first backend system with Wasm-hosted functions and a
Postgres datastore.

This monorepo contains three main projects:

- **Backend** (`backend/`): Core runtime, storage engine, and sync protocol
- **SDK** (`sdk/`): Official client libraries (Rust, JavaScript, React)
- **Frontend** (`frontend/`): Admin dashboard built with Leptos 0.8

## Core Ideas

- Functions are categorized as queries, mutations, or actions.
- Queries and mutations are deterministic; actions allow side effects.
- Postgres is the source of truth, with transactional writes.
- Subscriptions provide realtime updates based on query dependencies.

## Architecture (Planned)

- **Gateway**: HTTP + WebSocket endpoints, auth, routing
- **Runtime**: Wasm execution with deterministic host APIs
- **Storage**: Postgres adapter + migration engine
- **Query Engine**: Rust query builder compiled to SQL
- **Realtime**: subscription registry + dependency tracking
- **Scheduler**: durable job queue for actions and background work
- **Observability**: logs, traces, metrics
- **Client SDK**: queries, mutations, actions, and subscriptions
- **Frontend Dashboard**: Admin UI built with Leptos 0.8
- **Tooling**: CLI, admin APIs, local dev

## Project Structure

| Component | Location | Stack | Description |
|-----------|----------|-------|-------------|
| Backend | `backend/` | Rust, Wasm, Postgres | Core sync engine and runtime |
| SDK | `sdk/` | Rust, TypeScript | Client libraries |
| Frontend | `frontend/` | Leptos 0.8 | Admin dashboard UI |

## Key Specs

### Core Architecture (Foundational)

| Document | Description |
|----------|-------------|
| `api.md` | User-facing API surface |
| `runtime.md` | Wasm runtime and sandboxing |
| `runtime_abi.md` | Wasm host/guest interface |
| `determinism.md` | **Single source of truth for determinism rules** |
| `versioning.md` | **Single source of truth for versioning strategy** |
| `transaction_semantics.md` | Transaction isolation and retry |
| `query_planner.md` | Query optimization |
| `errors.md` | **Canonical error model** |

### Client and Sync

| Document | Description |
|----------|-------------|
| `client_sdk.md` | Client SDK behavior |
| `sync_protocol.md` | WebSocket protocol specification |
| `connection_lifecycle.md` | Connection state management |
| `result_caching.md` | **Query result caching (L1/L2/L3)** |
| `metrics_schema.md` | **Unified metrics schema** |
| `react_hooks.md` | React integration |
| `tanstack_query_integration_spec.md` | TanStack Query integration |
| `rust_sdk_spec.md` | Rust client SDK |

### Protocols and Schemas

| Document | Description |
|----------|-------------|
| `sync_protocol_schema.json` | Sync protocol JSON schema |
| `sync_protocol_client_schema.json` | Client message schema |
| `sync_protocol_server_schema.json` | Server message schema |
| `error_schema.json` | Error payload schema |
| `functions_schema.json` | Function registry schema |
| `components_schema.json` | Component registry schema |

### Auth and Security

| Document | Description |
|----------|-------------|
| `auth.md` | Authentication and identity |
| `authorization_rbac.md` | Authorization and RBAC |
| `security.md` | Security policies |
| `auth_providers.md` | OIDC/JWKS provider config |
| `auth_providers_spec.md` | Auth provider specification |
| `auth_advanced.md` | **Magic links, anonymous auth, device flow** |
| `token_service.md` | Token lifecycle |

### Gateway and Routing

| Document | Description |
|----------|-------------|
| `gateway.md` | HTTP/WebSocket gateway, rate limiting, connection pooling |
| `http_api.md` | HTTP API endpoints |
| `health_endpoints.md` | **Comprehensive health checks (liveness/ready/deep)** |

### Storage and Data

| Document | Description |
|----------|-------------|
| `storage_interface.md` | **Unified storage interface (SSOT)** |
| `schema_migrations.md` | Database migrations |
| `db_backends.md` | Storage backend details |
| `sqlite_backend.md` | SQLite backend |
| `cloudflare_d1_backend.md` | Cloudflare D1 backend |
| `mysql_backend.md` | MySQL backend |
| `storage.md` | File storage |
| `storage_exports.md` | Storage exports |
| `image_transformations.md` | **Image transformations** |
| `value_encoding.md` | Data serialization |
| `cursors.md` | Pagination cursors |

### Search and Vector

| Document | Description |
|----------|-------------|
| `search_vector.md` | Search/vector indexes |
| `search_vector_spec.md` | Search infrastructure spec |
| `search_infrastructure_spec.md` | Tantivy-based search |
| `vector_index_spec.md` | HNSW/Plain vector indexes |

### Background Processing

| Document | Description |
|----------|-------------|
| `scheduler.md` | Cron and job scheduling |
| `scheduler_priorities.md` | **Job priority queues** |
| `subscriptions.md` | Realtime subscription engine |
| `event_bus.md` | Internal event bus |

### Components

| Document | Description |
|----------|-------------|
| `components.md` | Component system |
| `component_system_spec.md` | Component specification |

### JS/TS Support

| Document | Description |
|----------|-------------|
| `js_ts_udfs.md` | JavaScript/TypeScript UDFs |
| `js_runtime_spec.md` | Deno Core runtime |
| `udf_toolchain.md` | UDF build toolchain |
| `udf_testing.md` | UDF testing |
| `system_udfs.md` | System UDFs |
| `node_executor.md` | Node.js executor |

### Observability

| Document | Description |
|----------|-------------|
| `observability.md` | Logs, metrics, traces |
| `log_streaming.md` | Log streaming |
| `performance_stats.md` | Performance stats |
| `udf_metrics.md` | UDF metrics |

### Operations

| Document | Description |
|----------|-------------|
| `cli_tooling.md` | CLI commands |
| `local_dev.md` | Local development |
| `admin_api.md` | Admin API |
| `control_plane.md` | Control plane |
| `deployments.md` | Deployment management |
| `limits_quotas.md` | Resource limits |
| `backups_exports.md` | Backups and exports |
| `multi_region.md` | Multi-region replication |
| `self_hosted.md` | Self-hosted distribution |

### Testing

| Document | Description |
|----------|-------------|
| `testing.md` | Testing strategy |
| `testing_strategy.md` | **Testing standards & documentation** |
| `testing_harness_spec.md` | Testing harness |
| `testing_snapshots.md` | **Snapshot testing** |
| `system_udf_testing.md` | System UDF testing |
| `load_testing.md` | Load testing |
| `simulation.md` | Scenario simulation |
| `templates/testing_section_template.md` | **Test section template** |

### Product and Cloud

| Document | Description |
|----------|-------------|
| `cloud_product.md` | Cloud product features |
| `usage_tracking_spec.md` | Usage tracking |
| `connectors.md` | External connectors |
| `fivetran_protocol.md` | Fivetran integration |

### Planning

| Document | Description |
|----------|-------------|
| `feature_parity.md` | Feature parity checklist |
| `implementation_roadmap.md` | Implementation roadmap |
| `critical_path.md` | Critical path analysis |
| `gap_specifications.md` | Gap analysis |

## Next Steps

- Define internal module layout and crate boundaries
- Specify the Wasm ABI and host function registry
- Implement a minimal Postgres adapter and schema tool
- Build a prototype sync server (query subscriptions + transitions)
- Implement auth validation and identity propagation
- Add a minimal scheduler and storage subsystem
- Define CLI commands for local dev and deployment
