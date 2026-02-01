# Cursors and Shared Pagination

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies cursor/journal formats and shared cursor strategies.

## Goals

- Stable pagination across reconnects.
- Reusable cursors across identical queries.
- Opaque, URL-safe cursor values.

## Cursor Format

- Base64url-encoded JSON.
- Includes query key hash and last seen sort key.

Example (decoded):

```text
{ "q": "hash", "k": ["created_at", "id"], "v": [1700000000, "p1"] }
```

## Shared Cursors

- Cursors can be shared across clients for identical query keys.
- If the query changes (args, auth, module_version), cursors are invalid.

## Errors

- Invalid cursor -> `validation`.
- Expired cursor -> `validation` with `data.field = "journal"`.
