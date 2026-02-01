# Internal Event Bus

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies the internal event bus for realtime updates.

## Goals

- Deliver change events to subscription workers.
- Support fanout across nodes.
- Provide ordering guarantees per table.

## Event Types

- `table_change` events for mutations.
- `index_update` events for backfills.

## Delivery

- Events are published to a durable queue.
- Consumers acknowledge events after processing.
- Retries on transient failures.
