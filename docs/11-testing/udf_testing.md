# JS/TS UDF Testing

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies testing tools for JS/TS user-defined functions.

## Goals

- Deterministic unit tests for queries and mutations.
- Integration tests for actions and HTTP actions.
- Fixtures for schema and data setup.

## Test Harness

- Runs against an in-memory DB or local Postgres.
- Provides deterministic time and seeded randomness.
- Supports loading `schema.db` and seed data.

## Example

```text
const harness = new TestHarness()
  .withSchema("schema.db")
  .withSeed("seed.json");

const ctx = harness.ctx();
const result = await listProjects(ctx, { limit: 10 });
```

## Actions

- Actions can be tested with mocked HTTP clients.
- Idempotency keys can be injected in test contexts.
