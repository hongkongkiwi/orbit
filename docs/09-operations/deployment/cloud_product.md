# Cloud Product, Billing, and Plans

**Status:** Partially Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies cloud product features such as billing, plans, and
usage enforcement.

## Goals

- Provide predictable pricing tiers.
- Enforce resource limits based on plan.
- Track usage for billing and product analytics.

## Plans and Tiers (Specified)
Typical tiers:

- Free
- Pro
- Team
- Enterprise

Each tier defines limits for:

- Storage
- Bandwidth
- Function invocation count
- Concurrent actions
- Scheduled jobs
- Log retention

Suggested plan matrix (planned):

```text
| Tier        | Storage | Bandwidth | Action wall time | Concurrency | Logs |
|-------------|---------|-----------|------------------|-------------|------|
| Free        | 5 GB    | 50 GB/mo  | 5s               | 50          | 7d   |
| Pro         | 100 GB  | 1 TB/mo   | 10s              | 200         | 30d  |
| Team        | 1 TB    | 10 TB/mo  | 30s              | 1000        | 90d  |
| Enterprise  | Custom  | Custom    | Custom           | Custom      | 365d |
```

Additional limits (planned):

- Function invocations per day
- Scheduled jobs per day
- AI token usage per day

See [limits_quotas.md](../../12-reference/limits_quotas.md) for numeric defaults by tier.

Plan definition shape (planned):

```text
plan:
  name: "pro"
  limits:
    max_storage_bytes: 100000000000
    max_action_ms: 5000
  entitlements:
    multi_region: true
    connectors: true
  pricing:
    monthly_usd: 49
```

## Usage Tracking

- Track per-deployment usage counters and rolling windows.
- Usage is aggregated hourly and daily.
- Usage data is queryable via the admin API.

Usage counters (planned):

- Function invocations (queries/mutations/actions)
- Storage bytes and bandwidth
- Active subscriptions and realtime fanout
- AI requests and token usage
- Scheduled jobs executed

Usage counters schema (planned):

```text
| Counter               | Unit        | Window  |
|-----------------------|-------------|---------|
| invocations           | count       | 1m/1h/1d |
| bandwidth_bytes       | bytes       | 1h/1d    |
| storage_bytes         | bytes       | 1h/1d    |
| active_subscriptions  | count       | 1m/1h    |
| ai_tokens             | tokens      | 1m/1h/1d |
| scheduler_jobs        | count       | 1h/1d    |
```

## Enforcement

- Hard limits reject requests beyond plan limits.
- Soft limits emit warnings and can throttle.
- Overages may be billed or blocked depending on plan.

Plan change behavior (planned):

- Upgrades take effect immediately.
- Downgrades apply at the next billing cycle unless usage exceeds new limits.
- Plan changes trigger a recalculation of quotas and entitlements.

Overage policy (planned):

- Free/Pro: throttle once over limit (no overage billing).
- Team/Enterprise: allow overages with billing or contract terms.

## Entitlements (Specified)
Plans may gate specific capabilities:

- Multi-region replication
- External connectors (ETL)
- AI streaming and premium models
- Extended log/metric retention
- Higher concurrency limits

Entitlement matrix (planned):

```text
| Feature                     | Free | Pro | Team | Enterprise |
|----------------------------|------|-----|------|------------|
| Multi-region               |  no  |  no | yes  | yes        |
| External connectors (ETL)  |  no  | yes | yes  | yes        |
| AI streaming               |  no  | yes | yes  | yes        |
| Premium AI models          |  no  |  no | yes  | yes        |
| Extended log retention     |  no  | yes | yes  | yes        |
| Raw SQL escape hatch       |  no  |  no | yes  | yes        |
| Dedicated support          |  no  |  no |  no  | yes        |
```

## Billing Integration (Specified)
- External billing provider integration for invoicing.
- Webhook processing for payment status changes.
- Support for trial periods and credits.

Billing events (planned):

- `invoice.paid`, `invoice.failed`
- `subscription.created`, `subscription.updated`, `subscription.cancelled`
- `credit.applied`

Trial states (planned):

- `trialing` -> `active` on successful payment.
- `trialing` -> `grace` on payment failure.
- `grace` -> `suspended` if unresolved after grace window.

Grace periods (planned):

- Failed payments enter a grace window before enforcement.
- Overages may be billed or throttled based on plan.

Webhook payload (planned):

```text
{
  "event": "invoice.paid",
  "customer_id": "cus_123",
  "subscription_id": "sub_456",
  "amount_due": 4900,
  "currency": "usd",
  "timestamp": 1700000000
}
```

Webhook validation (planned):

- Webhooks include a signature header (HMAC).
- The gateway verifies the signature and timestamp before processing.

## Audit and Transparency

- Usage reports available to deployment admins.
- Retention and billing events are logged.
