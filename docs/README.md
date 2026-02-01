# Orbit Documentation

Complete documentation for the Orbit backend platform - a self-hostable realtime sync engine with first-class Rust support.

> **Status:** Design/specification phase. No implementation yet.

## Documentation Structure

| Category | Description | Files |
|----------|-------------|-------|
| [00-getting-started](./00-getting-started/) | Installation, quickstart, and troubleshooting | 4 |
| [01-architecture](./01-architecture/) | Core system design, runtime, and components | 22 |
| [02-storage](./02-storage/) | Storage backends, migrations, and data layer | 10 |
| [03-auth](./03-auth/) | Authentication providers, security, and RBAC | 9 |
| [04-sync-realtime](./04-sync-realtime/) | WebSocket protocol, subscriptions, caching | 6 |
| [05-api](./05-api/) | HTTP API, admin API, and external protocols | 6 |
| [06-background](./06-background/) | Scheduler, jobs, workers, and cron | 5 |
| [07-search](./07-search/) | Full-text search, vector search, and AI features | 5 |
| [08-client-sdks](./08-client-sdks/) | React, JavaScript, and Rust client SDKs | 5 |
| [09-operations](./09-operations/) | CLI tooling, Kubernetes control plane, and deployment | 5 |
| [10-observability](./10-observability/) | Monitoring, logging, and metrics | 5 |
| [11-testing](./11-testing/) | Testing strategy, harness, and snapshots | 9 |
| [12-reference](./12-reference/) | Schemas, error codes, and specifications | 21 |
| [13-planning](./13-planning/) | Roadmap, parity analysis, and specifications | 8 |
| [14-frontend](./14-frontend/) | Admin dashboard (Leptos 0.8) | - |

## Quick Links

- [Quickstart Guide](./00-getting-started/quickstart.md) - Get up and running in 5 minutes
- [Architecture Overview](./01-architecture/runtime.md) - Understand the core system
- [Storage Interface](./02-storage/storage_interface.md) - Unified storage abstraction
- [Sync Protocol](./04-sync-realtime/sync_protocol.md) - Real-time sync specification
- [Troubleshooting](./00-getting-started/troubleshooting.md) - Common issues and solutions
- [Comparisons](./comparisons/) - Competitive analysis and feature comparisons

## Implementation Status

| Phase | Status | Target |
|-------|--------|--------|
| MVP (v0.1) | 📝 Specified | Core runtime, storage, sync |
| v0.2 | 📋 Planned | Enhanced features, connectors |
| v1.0 | 📋 Planned | Production ready, multi-region |

## Documentation Statistics

- **139 markdown files** across 14 categories
- **19 JSON schema files** for validation
- **480+ test requirements** specified across core specs

## Contributing to Documentation

When adding new documentation:
1. Follow the existing naming convention (`snake_case.md`)
2. Include status header at the top of each spec
3. Add testing section with test requirement IDs
4. Update the relevant category README
5. Cross-reference related documents

## Legacy Documentation


