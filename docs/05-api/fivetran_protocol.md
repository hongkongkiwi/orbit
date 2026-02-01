# Fivetran-Style Connector Protocol

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies connector protocols compatible with Fivetran-style
sources and destinations.

## Source Protocol (Planned)

- `spec` -> returns supported configuration fields.
- `check` -> validates credentials.
- `discover` -> returns table schema.
- `read` -> streams incremental updates with cursor.

## Destination Protocol (Planned)

- `write` -> receives batches of rows.
- `state` -> checkpoints per table.

## Error Handling

- `retryable` errors trigger backoff.
- `fatal` errors stop the connector until manual action.
