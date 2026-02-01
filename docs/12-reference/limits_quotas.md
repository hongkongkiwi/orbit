# Limits and Quotas

**Status:** Partially Specified
**Priority:** High
**Dependencies:** See document content

This document specifies resource limits and quotas enforced by the runtime.

## Goals

- Protect system stability and fairness.
- Provide predictable performance characteristics.
- Make limits configurable per deployment tier.

## Function Limits (Specified)
- **Query**: max CPU time, max response size, max rows.
- **Mutation**: max CPU time, max write size.
- **Action**: max wall time, max outbound requests.

Result size behavior (planned):

- Queries exceeding max rows return `validation`.
- Responses exceeding max bytes return `validation`.

Suggested defaults (plan-specific):

- Query CPU: 200ms (dev), 100ms (prod)
- Mutation CPU: 400ms (dev), 200ms (prod)
- Action wall time: 15s (dev), 5s (prod)

Plan defaults (planned):

```text
| Tier | Query CPU | Mutation CPU | Action wall time |
|------|-----------|--------------|------------------|
| Free | 100ms     | 200ms        | 5s               |
| Pro  | 200ms     | 400ms        | 10s              |
| Team | 500ms     | 1000ms       | 30s              |
| Ent  | Custom    | Custom       | Custom           |
```

## Payload Limits (Specified)
- Max request body size.
- Max response size.
- Max log lines per invocation.

Suggested defaults (plan-specific):

- Max request body: 1MB
- Max response body: 4MB
- Max log lines: 200

Plan defaults (planned):

```text
| Tier | Max request | Max response | Max log lines |
|------|-------------|--------------|---------------|
| Free | 1MB         | 4MB          | 200           |
| Pro  | 4MB         | 8MB          | 500           |
| Team | 16MB        | 32MB         | 2000          |
| Ent  | Custom      | Custom       | Custom        |
```

## Concurrency Limits (Specified)
- Max concurrent queries per deployment.
- Max concurrent mutations per partition.
- Max concurrent actions per deployment.

Concurrency limits are enforced at the gateway; excess requests return
`rate_limit` with `Retry-After`.

Plan defaults (planned):

```text
| Tier | Max concurrent queries | Max concurrent actions |
|------|------------------------|------------------------|
| Free | 50                     | 10                     |
| Pro  | 200                    | 50                     |
| Team | 1000                   | 200                    |
| Ent  | Custom                 | Custom                 |
```

## Subscription Limits (Specified)
- Max active subscriptions per client.
- Max subscription fanout per query key.

Fanout limits apply per deployment; excess subscribers share a single server
subscription when possible.

## Storage Limits (Specified)
- Max file size per upload.
- Max total storage per deployment.
- Signed URL TTL caps.

Suggested defaults:

- Max file size: 50MB
- Max total storage: plan-specific (e.g. 5GB free, 100GB pro)

Plan defaults (planned):

```text
| Tier | Max file size | Max total storage |
|------|---------------|-------------------|
| Free | 50MB          | 5GB               |
| Pro  | 200MB         | 100GB             |
| Team | 1GB           | 1TB               |
| Ent  | Custom        | Custom            |
```

## Scheduler Limits (Specified)
- Max scheduled jobs per deployment.
- Max queue depth.
- Retry caps.

Suggested defaults:

- Max scheduled jobs: 100k per deployment
- Max payload size: 256KB

Plan defaults (planned):

```text
| Tier | Max scheduled jobs | Max job payload |
|------|--------------------|----------------|
| Free | 10k                | 128KB          |
| Pro  | 100k               | 256KB          |
| Team | 1M                 | 512KB          |
| Ent  | Custom             | Custom         |
```

## AI Limits (Specified)
- Max tokens per request.
- Requests per minute per deployment.
- Embedding batch size limits.
- Provider-specific limits may apply.

Suggested defaults:

- Max tokens per request: 4k
- Requests per minute: plan-specific

Plan defaults (planned):

```text
| Tier | Max tokens/request | Requests/min |
|------|--------------------|--------------|
| Free | 4k                 | 20           |
| Pro  | 8k                 | 200          |
| Team | 16k                | 1000         |
| Ent  | Custom             | Custom       |
```

## Rate Limiting (Specified)
- Per-IP and per-user rate limits for HTTP endpoints.
- Burst + sustained limits with backoff.

Rate limit headers (planned):

- `X-RateLimit-Limit`
- `X-RateLimit-Remaining`
- `X-RateLimit-Reset`

Plan defaults (planned):

```text
| Tier | Queries/min | Mutations/min | Actions/min | HTTP actions/min |
|------|-------------|---------------|-------------|------------------|
| Free | 300         | 120           | 60          | 60               |
| Pro  | 3000        | 1200          | 600         | 600              |
| Team | 20000       | 8000          | 4000        | 4000             |
| Ent  | Custom      | Custom        | Custom      | Custom           |
```

Rate limit categories (planned):

- Client API (query/mutation/action)
- HTTP actions (webhooks)
- Admin API (control plane)

## Enforcement Semantics (Specified)
- Exceeding a rate limit returns `rate_limit` with a `Retry-After` hint.
- Exceeding a plan quota returns `quota_exceeded` and is not retryable until
  limits reset or the plan is upgraded.
- Per-request hard limits (payload size, max rows) return `validation`.
- The gateway may include `X-RateLimit-Remaining` and `X-Usage-*` headers.

Error payloads include limit details:

```text
{
  code: "rate_limit",
  message: "Too many requests",
  data: { limit: 100, remaining: 0, reset_seconds: 42 }
}
```

Enterprise overrides (planned):

- Enterprise plans can override any limit in `icing.toml`.
- Overrides are validated by the control plane and audited.
