# Multi-Region Replication

**Status:** Partially Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies multi-region replication for high availability and
low-latency access.

## Goals

- Reduce latency for global users.
- Improve availability with regional failover.
- Provide predictable consistency guarantees.

## Replication Modes (Specified)
- **Primary/Replica**: single write region, multiple read replicas.
- **Active/Active (future)**: multi-writer with conflict resolution.

## Consistency Model

- Queries are strongly consistent within the primary region.
- Read replicas are eventually consistent.
- Subscriptions are anchored to the region handling the client connection.

State version (`StateVersion.ts`) is monotonic within a session in a single
region. On failover, clients reconnect and start a new session; caches are
recomputed under the new region's version timeline.

Consistency guarantees (planned):

- Read-your-writes is guaranteed only in the primary region.
- Replicas serve eventually consistent reads with bounded staleness targets.
- If replica lag exceeds a threshold, the gateway routes reads to the primary.

Example (planned):

- A user writes in `us-east-1` and immediately reads from `eu-west-1`.
  The read may return stale data until replication catches up.

## Failover

- Automatic failover to a standby region.
- DNS or gateway routing chooses the active region.
- In-flight queries may be retried after failover.

Failover signals (planned):

- Gateway returns `unavailable` for requests during leader election.
- Clients reconnect and resubscribe with a new session id.

Failover grace window (planned):

- During failover, a 30s grace window returns `unavailable` to all requests.
- Clients should retry with backoff during this window.

## Data Distribution

- Postgres replication or logical replication for core data.
- Cache and subscription state are regional.
- Storage objects are replicated asynchronously.

## Routing (Specified)
- Edge gateway routes clients to nearest region.
- Region affinity may be configured per deployment.

Routing details (planned):

- Gateways set a `region` cookie or header on connect.
- Clients reconnect to the same region when possible.
- Admins can pin a deployment to a primary region for writes.

Fallback thresholds (planned):

- If replica lag exceeds 5s, route reads to the primary.
- If a region is unhealthy, reroute to the next closest region.

## Operational Considerations

- Cross-region latency for writes.
- Backpressure during replication lag.
- Cost increases with data duplication.
