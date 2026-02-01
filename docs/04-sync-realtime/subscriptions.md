# Subscriptions, Dependency Tracking, and Caching

**Status:** Specified
**Priority:** High
**Dependencies:** See document content

This document specifies the realtime subscription system, including dependency
tracking, cache invalidation, and update delivery.

## Goals

- Automatic updates when underlying data changes.
- Deterministic query results and cache correctness.
- Scalable invalidation strategy that can evolve from MVP to production scale.

## Vocabulary

- **Query Key**: `(function_path, args_hash, auth_scope, module_version)`
- **Args Hash**: SHA-256 of RFC 8785 canonical JSON for arguments.
- **Dependency Set**: structured description of data read by a query.
- **Change Event**: record of a write that may invalidate cached queries.
- **Subscription**: client interest in a query key.
- **Module Version**: provided by `server_info` in the sync protocol.

## Subscription Lifecycle

1. Client sends `modify_query_set` with an `add` for function + args.
2. Server executes query if cache miss, else uses cached value.
3. Server returns initial result in a `transition` with a state version.
4. Server registers the subscription to the query key.
5. On change events, server invalidates and recomputes queries, sending updates.

Note: pagination journals participate in args hashing; changing a journal
produces a distinct query key.

## Cache Model

- **Primary cache**: in-memory per node; stores query result + dependency set.
- **Key**: query key (includes module version).
- **TTL**: optional; defaults to infinite while subscriptions exist.
- **Eviction**: LRU for non-subscribed entries.

## Dependency Tracking

During query execution, the DB layer records read dependencies.

### Dependency Types

- `TableRead(table)`
- `RowRead(table, row_id)`
- `IndexRange(table, index, start, end)`
- `FullScan(table)`

MVP only needs `TableRead` and `FullScan`. Later phases add `RowRead` and
`IndexRange` for precise invalidation.

### How Dependencies Are Captured

- The query planner emits a plan with index usage information.
- The executor records dependency primitives as it reads rows.
- The dependency set is serialized with the cached result.

## Change Events

Each committed mutation emits change events:

```
change {
  table: "projects"
  row_id: "..."
  op: "insert" | "update" | "delete"
  changed_columns: ["name", "owner_id"]
  commit_ts: 123456
}
```

### Event Sources (Postgres)

- MVP: application-level change log table written inside the mutation
  transaction.
- Scale: logical replication slot + decoder to stream row-level changes.

## Invalidation Algorithm

Given a change event, determine which cached queries to invalidate:

1. If any dependency is `TableRead(table)` or `FullScan(table)` for the changed
   table, mark query dirty.
2. If dependency is `RowRead(table, row_id)` and row matches, mark dirty.
3. If dependency is `IndexRange` and row change falls within range, mark dirty.

Dirty queries are recomputed, and their caches + subscriptions are updated.

## Update Delivery

### Default Strategy (Simple)

- Recompute the query and send the full new payload.
- Include a state version (`StateVersion`) so clients can de-duplicate.

### Optional Diff Strategy (Advanced)

- Compute a stable key for each row in the result.
- Send `added`, `removed`, `modified` lists.
- Client applies diff to local cache.

Diff update mode (planned):

- Clients can opt in via a subscription option (e.g. `diff=true`).
- Transitions include `{ patches: { added, removed, modified } }` instead of
  full `value`.

## Consistency Guarantees

- Each query execution sees a consistent snapshot of the database.
- Subscription updates are delivered in commit order (monotonic state version).
- Clients may see brief staleness under load but will converge.

## Failure and Retry

- If a query recomputation fails, keep last good value and send an error event.
- If update delivery fails, the client replays its query set on reconnect.

## Scaling Notes

- Subscriptions are sharded by query key hash across nodes.
- Dependency sets can be stored in a distributed cache for horizontal scaling.
- Logical replication feeds can be partitioned per table.

## Metrics

- Cache hit rate
- Average query recompute time
- Active subscriptions
- Invalidations per second
