# Log Streaming Protocol

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies log streaming to clients and the admin console.

## Goals

- Stream logs in near real time.
- Preserve ordering as much as possible.
- Allow filtering by deployment and function.

## Transport

- WebSocket endpoint: `/admin/v1/logs/stream`.
- Messages are JSON frames.

## Message Shape

```text
{
  request_id: "req_1",
  timestamp: "...",
  level: "info",
  message: "...",
  function_path: "projects:list"
}
```

## Ordering

- Logs are ordered per request id.
- Interleaving across requests is allowed.
- Clients should not assume global ordering.

## Filtering

- Query params: `level`, `since`, `function_path`.
