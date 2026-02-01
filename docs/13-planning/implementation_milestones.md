# Implementation Milestones

**Status:** Specified
**Priority:** Low
**Dependencies:** See document content

This document translates the planned specs into implementation milestones.

## Priority Focus (Next)

These items are the top priorities to flesh out and implement:

1. HTTP API and HTTP actions (`http_api.md`)
2. Admin API and control plane (`admin_api.md`)
3. CLI and tooling (`cli_tooling.md`)
4. Limits and quotas (`limits_quotas.md`)
5. Backups and data export (`backups_exports.md`)

See [milestone_issues.md](milestone_issues.md) for a prioritized issue
breakdown per milestone.

## Milestone 0: Foundations

- Module layout and crate boundaries.
- Wasm ABI and host function registry.
- Postgres adapter + schema tooling.
- Function registry and artifact packaging.
- Define manifest semantics (functions/components/cron/http actions).

## Milestone 1: Realtime MVP

- Sync protocol server implementation.
- Subscription registry and invalidation loop.
- Client SDK with query/mutation/action/subscribe.
- Basic auth validation and identity propagation.
- Module version propagation and cache invalidation rules.
- Args hash canonicalization across SDKs.

## Milestone 2: Operations and Tooling

- HTTP API endpoints.
- Admin API endpoints.
- CLI for dev and deploy.
- Logs and metrics streaming.
- Limits and quotas enforcement.
- Backup/export support.
- HTTP actions auth + request/response contract.

## Milestone 3: Storage and Scheduling

- File storage service and signed URLs.
- Scheduler for delayed jobs and cron.
- Job status and retries.
- Storage GC/retention and provider abstraction.

## Milestone 4: Advanced Query Features

- Search indexes.
- Vector indexes.
- Index lifecycle (staging/backfill).
- ORM joins, projections, and aggregates.

## Milestone 5: Cloud Product Features

- Billing + plan enforcement.
- Usage tracking.
- Deployment-level quotas.
- AI usage metering.

## Milestone 6: Multi-Region and Connectors

- Primary/replica replication.
- Regional routing.
- External connectors and ETL pipelines.
- Multi-region failover semantics for sync.

## Milestone 7: Quality and Hardening

- Comprehensive test harnesses.
- Chaos/failure testing.
- Performance benchmarks.
- Security hardening and audits.
