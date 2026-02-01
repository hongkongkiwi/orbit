# Orbit

Orbit is a clean-room, Rust-first full-stack platform inspired by modern realtime backend systems. This is a monorepo containing the backend, SDK, and frontend dashboard.

> **⚠️ Implementation Status:** Design/specification phase. No code implementation yet.

## Goals

- First-class Rust developer experience
- Deterministic queries and transactional mutations
- Realtime subscriptions with caching and dependency tracking
- Postgres as the primary storage engine

## Non-goals

- Drop-in compatibility with any existing product
- Copying or reusing third-party source code

## Quick Start

See the [Quickstart Guide](docs/00-getting-started/quickstart.md) for a complete walkthrough of building your first Orbit application.

## Repository Structure

This monorepo is organized into three main projects:

| Directory | Project | Description | Stack |
|-----------|---------|-------------|-------|
| `backend/` | Orbit Backend | Core runtime, storage, and sync engine | Rust, WebAssembly, Postgres |
| `sdk/` | Client SDKs | Official client libraries for various platforms | Rust, JavaScript/TypeScript, React |
| `frontend/` | Admin Dashboard | Web-based admin interface | Leptos 0.8 |

## Documentation

All documentation is organized in the [`docs/`](docs/) directory:

| Category | Description |
|----------|-------------|
| [00-getting-started](docs/00-getting-started/) | Installation, quickstart, troubleshooting |
| [01-architecture](docs/01-architecture/) | Core system design, runtime, components |
| [02-storage](docs/02-storage/) | Storage backends, migrations, data layer |
| [03-auth](docs/03-auth/) | Authentication, security, RBAC |
| [04-sync-realtime](docs/04-sync-realtime/) | WebSocket protocol, subscriptions |
| [05-api](docs/05-api/) | HTTP API, admin API, protocols |
| [06-background](docs/06-background/) | Scheduler, jobs, workers, cron |
| [07-search](docs/07-search/) | Full-text search, vector search, AI |
| [08-client-sdks](docs/08-client-sdks/) | React, JS, Rust client SDKs |
| [09-operations](docs/09-operations/) | CLI, Kubernetes, deployment |
| [10-observability](docs/10-observability/) | Monitoring, logging, metrics |
| [11-testing](docs/11-testing/) | Testing strategy, harness, snapshots |
| [12-reference](docs/12-reference/) | Schemas, error codes, limits |
| [13-planning](docs/13-planning/) | Roadmap, parity analysis |
| [14-frontend](docs/14-frontend/) | Admin dashboard (Leptos 0.8) |

### Key Specifications

- [Runtime](docs/01-architecture/runtime.md) - Wasm runtime and determinism
- [Storage Interface](docs/02-storage/storage_interface.md) - Unified storage abstraction
- [Sync Protocol](docs/04-sync-realtime/sync_protocol.md) - Real-time WebSocket protocol
- [API Surface](docs/05-api/api.md) - Rust/Wasm API for user functions
- [Auth](docs/03-auth/auth.md) - Authentication and identity
- [Testing Strategy](docs/11-testing/testing_strategy.md) - Testing standards

### JSON Schemas

Located in [`docs/12-reference/schemas/`](docs/12-reference/schemas/):

- [orbit_schema.json](docs/12-reference/schemas/orbit_schema.json) - `orbit.toml` configuration
- [sync_protocol_schema.json](docs/12-reference/schemas/sync_protocol_schema.json) - Sync protocol messages
- [error_schema.json](docs/12-reference/schemas/error_schema.json) - Error payloads
- [functions_schema.json](docs/12-reference/schemas/functions_schema.json) - Function registry
- [components_schema.json](docs/12-reference/schemas/components_schema.json) - Component registry
- [scheduler_job_schema.json](docs/12-reference/schemas/scheduler_job_schema.json) - Job definitions
- [cron_schema.json](docs/12-reference/schemas/cron_schema.json) - Cron job definitions
- [export_manifest_schema.json](docs/12-reference/schemas/export_manifest_schema.json) - Export format

## System Overview

See [docs/overview.md](docs/overview.md) for the complete system architecture and component relationships.

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │◄───►│   Gateway   │◄───►│   Runtime   │
│    SDKs     │     │  (HTTP/WS)  │     │   (Wasm)    │
└─────────────┘     └──────┬──────┘     └──────┬──────┘
                           │                     │
                           ▼                     ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Frontend   │◄────│  Scheduler  │     │   Storage   │
│  (Leptos)   │     │   (Jobs)    │     │  (Postgres) │
└─────────────┘     └─────────────┘     └─────────────┘
```

## Implementation Roadmap

| Milestone | Status | Key Deliverables |
|-----------|--------|------------------|
| v0.1 MVP | 📝 Specified | Core runtime, Postgres storage, sync protocol |
| v0.2 | 📋 Planned | Enhanced features, connectors, observability |
| v1.0 | 📋 Planned | Production features, multi-region, enterprise |

See [docs/13-planning/implementation_roadmap.md](docs/13-planning/implementation_roadmap.md) for detailed roadmap.

## Status

Design/specification phase. No implementation yet.

## Related

- All components (backend, SDK, frontend) live in this monorepo
- See individual project directories for their specific READMEs

## License

Copyright (c) 2026 Orbit Contributors. All rights reserved.

See [LICENSE](LICENSE) for details.
