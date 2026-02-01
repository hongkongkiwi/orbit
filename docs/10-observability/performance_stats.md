# Performance Stats

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies performance stats collection.

## Metrics

- Per-function latency percentiles (p50/p95/p99).
- CPU time per invocation.
- Cache hit rate.

## Collection

- Stats are sampled to reduce overhead.
- Aggregated in 1m/5m windows.

## Admin API

- `GET /admin/v1/deployments/{id}/perf?window=1m`
