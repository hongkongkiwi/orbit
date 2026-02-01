# Node Executor for Actions

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies the Node-based executor used for JS/TS actions.

## Goals

- Provide a compatible Node runtime for actions and HTTP actions.
- Enforce timeouts, memory limits, and auth propagation.
- Isolate user code from the host environment.

## Runtime

- Node version: 20.x LTS.
- Actions run in isolated workers.
- No filesystem access except `/tmp` (optional, size-limited).

## Environment

- `process.env` contains deployment metadata and secrets (scoped).
- `console` output is captured and forwarded to logs.
- `fetch` is available for outbound HTTP.

## Limits

- Wall time per action from `limits_quotas.md`.
- Memory limit per worker (default 256MB).
- Max outbound request body: 2MB.
- Max response body: 4MB.

## Error Mapping

- Unhandled exceptions return `internal` with redaction in prod.
- Timeouts return `timeout`.
- Auth errors return `auth`.

## Streaming

- HTTP actions do not support streaming in v1.
- Streaming for actions is reserved for AI providers only.
