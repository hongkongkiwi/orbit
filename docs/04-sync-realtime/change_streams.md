# Change Streams

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies external change stream exports.

## Goals

- Allow external systems to consume data changes.
- Provide ordered streams with cursors.

## API (Planned)

- `GET /admin/v1/deployments/{id}/streams?since=cursor`

## Stream Items

```text
{
  table: "projects",
  op: "insert" | "update" | "delete",
  row_id: "p1",
  ts: 1700000000
}
```

## Cursors

- Opaque cursor strings.
- Expire after 7 days.
