# External Connectors (ETL and Integrations)

**Status:** Partially Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies external connectors and ETL pipelines.

## Goals

- Sync data to and from third-party systems.
- Provide secure, managed connections.
- Support scheduled and event-driven pipelines.

## Connector Types (Specified)
- **Outbound**: export data to warehouses or APIs.
- **Inbound**: ingest data from third-party sources.
- **Bi-directional**: keep systems in sync.

Connector sources (planned):

- Warehouses (Snowflake, BigQuery, Redshift)
- SaaS (Stripe, Shopify, HubSpot)
- Custom HTTP endpoints

Fivetran-style protocol reference: [fivetran_protocol.md](fivetran_protocol.md).

## Connector Lifecycle

1. Configure credentials and target.
2. Validate permissions.
3. Run initial backfill.
4. Stream incremental updates.

Incremental sync (planned):

- Connectors store a `cursor` checkpoint per table or stream.
- Cursors are persisted and used to resume after failures.

Checkpoint schema (planned):

```text
{
  connector_id: "snowflake",
  table: "orders",
  cursor: "opaque",
  updated_at: "..."
}
```

## Scheduling

- Manual runs for ad-hoc exports.
- Scheduled runs via cron.
- Event-triggered syncs from mutations.

## Connector Config Schema (Specified)
```text
connectors:
  - id: "snowflake"
    mode: "outbound"
    provider: "snowflake"
    tables: ["orders", "users"]
    schedule: "0 * * * *"
    credentials:
      secret_id: "snowflake_creds"
    mapping:
      orders:
        fields: ["id", "total", "created_at"]
    retry:
      max_attempts: 5
      backoff_ms: 1000
      max_backoff_ms: 30000
```

Secrets are referenced by `secret_id` and stored in the secrets manager.

## Triggers (Specified)
- `schedule`: cron-driven runs.
- `on_mutation`: trigger when specific functions run.
- `manual`: ad-hoc runs via admin API or CLI.

## Data Formats

- JSON or CSV for exports.
- Optional schema mapping and transformations.

Transformations (planned):

- Field renames and type coercion.
- Row filters on export.
- Derived fields (simple expressions only in v1).

## Security

- Secrets stored encrypted at rest.
- Least-privilege credentials.
- Connector actions audited.

## Observability

- Per-run status and logs.
- Metrics for throughput and error rate.
- Retry policies with backoff.

Run states (planned):

- `pending`, `running`, `failed`, `completed`, `cancelled`.

Retry policies apply per run; failures record error codes and last error
message for inspection in the admin API.

Run log schema (planned):

```text
{
  run_id: "run_123",
  timestamp: "...",
  level: "info",
  message: "exported 100 rows"
}
```

Error classification (planned):

- `retryable`: network errors, rate limits, timeouts
- `fatal`: auth failures, schema mismatches

Throttling (planned):

- Max concurrent runs per connector (default 1).
- Backoff defaults: 1s -> 30s exponential with jitter.
