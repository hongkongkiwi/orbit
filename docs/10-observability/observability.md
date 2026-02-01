# Observability

**Status:** Partially Specified
**Priority:** High
**Dependencies:** See document content

This document specifies logging, metrics, and tracing support.

## Logs

- Backend functions emit logs via `ctx.log`.
- Logs are captured per invocation and retained for debugging.
- Log lines can be streamed to clients in development mode.

Sampling (planned):

- Lower tiers may sample logs (e.g. 10%).
- Sampled responses include `X-Log-Sampled: true`.

Truncation (planned):

- Max log size per invocation is enforced (see `limits_quotas.md`).
- Truncated logs include a `[truncated]` suffix.

Log schema (planned):

```text
{
  timestamp: "2026-01-01T00:00:00Z",
  request_id: "uuid",
  function_path: "projects:list",
  kind: "query" | "mutation" | "action" | "http_action",
  duration_ms: 12,
  level: "info" | "warn" | "error",
  message: "...",
  user_id: optional string
}
```

## Metrics (Specified)
Core metrics include:

- Query latency and cache hit rate.
- Mutation and action duration.
- Active subscriptions and invalidations per second.
- Scheduler queue depth and job latency.

Suggested metric names:

- `icing.query.latency_ms`
- `icing.mutation.latency_ms`
- `icing.action.latency_ms`
- `icing.subscriptions.active`
- `icing.storage.bytes`
- `icing.replication.lag_ms`

See also:

- Log streaming protocol: [log_streaming.md](log_streaming.md)
- Performance stats: [performance_stats.md](performance_stats.md)
- UDF metrics: [udf_metrics.md](udf_metrics.md)

Aggregation (planned):

- 1m, 5m, 1h windows for latency and throughput.
- Daily rollups for billing/usage reporting.
- High-cardinality labels are capped (e.g. top N function paths).

Metric labels (planned):

- `deployment_id`
- `function_path` (capped)
- `kind` (query/mutation/action/http_action)
- `status` (ok/error)

## Tracing (Specified)
- Each request has a `request_id`.
- Trace ids propagate across function calls.
- Traces include function name, type, and duration.

Trace headers (planned):

- Accept and propagate `traceparent` and `tracestate`.
- Return `X-Request-Id` for correlation.

## Audit Logs (Specified)
- Auth events (login, logout, token errors).
- Admin actions (deploys, schema changes).
- Access to sensitive storage URLs.
- Secrets actions (create/rotate/revoke).

Retention (planned):

- Default 7 days, tier-based overrides (e.g. 30/90 days).
- Metrics retention mirrors plan tier; raw logs are sampled on lower tiers.

Metric retention by tier (planned):

```text
| Tier | Raw metrics | 1h rollups |
|------|-------------|------------|
| Free | 7d          | 30d        |
| Pro  | 30d         | 180d       |
| Team | 90d         | 365d       |
| Ent  | Custom      | Custom     |
```
