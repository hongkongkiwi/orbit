# Testing and Validation

**Status:** Ready for Implementation
**Priority:** High
**Dependencies:** See document content

This document specifies testing utilities for backend functions and protocols.

## Goals

- Deterministic tests for queries and mutations.
- Isolated integration tests for runtime and sync.
- Fixtures for schema and data setup.

## Function Testing (Specified)
- Local test harness to run queries/mutations against an in-memory DB.
- Deterministic time and seeded randomness.
- Snapshot assertions for serialized results.

Harness API (planned):

```rust
let harness = TestHarness::new()
  .with_schema("schema.db")
  .with_time("2026-01-01T00:00:00Z");

let ctx = harness.ctx();
let result = list_projects(ctx, 10)?;
```

Fixtures (planned):

- Fixtures can load `schema.db` and JSON seed data.
- Seed files define tables and rows in a deterministic order.

## Protocol Testing

- Sync protocol JSON schema validation.
- Test vectors for client/server message parsing.
- Replay tests for reconnect flows.

## Integration Tests

- End-to-end tests with the gateway and runtime.
- Schema migration tests with real Postgres.
- Subscription invalidation tests.

Load and failure tests (planned):

- Synthetic load for subscriptions and actions.
- Fault injection for storage and replication.

See also:

- Simulation runner: [simulation.md](../01-architecture/simulation.md)
- System UDF testing: [system_udf_testing.md](system_udf_testing.md)
