# HTTP API and HTTP Actions

**Status:** Partially Specified
**Priority:** High
**Dependencies:** See document content

This document specifies the HTTP surface for one-off function calls and
HTTP-triggered actions.

## Goals

- Provide a simple request/response API for queries, mutations, and actions.
- Support server-to-server calls without WebSockets.
- Allow user-defined HTTP endpoints ("HTTP actions").

## Common Conventions

- Content type: `application/json`.
- Content negotiation: JSON only in v1; other `Accept` values return `406`.
- Auth: `Authorization: Bearer <token>` for user tokens.
- Admin auth: `X-Admin-Key: <key>` (development only).
- Errors use the payload described in `errors.md`.
- Responses include `X-Module-Version` and `X-Request-Id`.
- Responses may include `X-Server-Info: deployment_id;module_version;schema_version;protocol_version`.
- Optional `Idempotency-Key` header is supported for actions.
- Response schema: [http_api_schema.json](../12-reference/schemas/http_api_schema.json).

Status codes (planned):

- `200` success
- `400` validation error
- `401` unauthenticated
- `403` unauthorized
- `404` function not found
- `409` conflict (idempotency or journal conflict)
- `429` rate limit
- `500` internal error

## One-off Calls

### POST /api/query

Request body:

```text
{ "path": "projects:list", "args": { "limit": 10 } }
```

Response body:

```text
{ "ok": true, "value": [...] }
```

Errors (planned):

- `validation` for invalid args or journal
- `auth` for unauthorized access

Example response (planned):

```text
HTTP/1.1 200 OK
X-Module-Version: abc123
X-Request-Id: req_1

{ "ok": true, "value": [{ "id": "p1", "name": "demo" }] }
```

### Aggregates (Specified)
Aggregate queries return a typed result:

```text
{ "ok": true, "value": { "type": "count", "value": 42 } }
```

### Pagination (Specified)
Paginated queries return a `Page` shape:

```text
{ "ok": true, "value": { "items": [...], "journal": "opaque" } }
```

To resume pagination, include the last `journal` in args:

```text
{ "path": "posts:list", "args": { "limit": 20, "journal": "opaque" } }
```

### POST /api/mutation

Request body:

```text
{ "path": "projects:create", "args": { "name": "demo" } }
```

Response body:

```text
{ "ok": true, "value": { "id": "..." } }
```

Example error (planned):

```text
HTTP/1.1 400 Bad Request
X-Request-Id: req_2

{
  "ok": false,
  "error": {
    "code": "validation",
    "message": "missing field",
    "data": { "field": "name" }
  }
}
```

### POST /api/action

Request body:

```text
{ "path": "reports:send", "args": { "projectId": "..." } }
```

Response body:

```text
{ "ok": true, "value": { "status": "queued" } }
```

Idempotency (planned):

- Clients may send `Idempotency-Key: <uuid>` to dedupe retries.
- The server returns the same response for the same key within a TTL window.
- If a matching request is still in progress, the server may return `409 conflict`.
- Idempotency cache TTL default: 10 minutes; eviction is LRU per deployment.
- The SDK forwards `idempotencyKey` into `Idempotency-Key` automatically.

Example response (planned):

```text
HTTP/1.1 200 OK
X-Request-Id: req_3

{ "ok": true, "value": { "status": "queued" } }
```

## HTTP Actions (Inbound HTTP)

HTTP actions expose user-defined HTTP endpoints. They are:

- Non-deterministic.
- Able to perform external IO.
- Isolated from query/mutation caching.

## HTTP Action Contract

Request passed to the handler:

```text
{
  method: "GET" | "POST" | ...,
  path: "/webhooks/stripe",
  headers: { "Content-Type": "application/json", ... },
  query: { "foo": "bar" },
  body: <bytes>
}
```

Response returned by the handler:

```text
{
  status: 200,
  headers: { "Content-Type": "application/json" },
  body: <bytes>
}
```

Streaming responses are not supported in v1.

Schema: [http_action_envelope_schema.json](../12-reference/schemas/http_action_envelope_schema.json)

Idempotency (planned):

- `X-Idempotency-Key` is accepted by the gateway.
- When configured, the gateway caches responses per route + key for a TTL.
- If a duplicate arrives while the original is running, the gateway can return
  `409 conflict` or wait for completion based on deployment policy.
- Default TTL: 10 minutes; eviction is LRU per route.

Example HTTP action mapping (planned):

```text
Incoming request:
POST /webhooks/stripe?mode=test
Content-Type: application/json

{"type":"event"}

Handler receives:
{
  "method": "POST",
  "path": "/webhooks/stripe",
  "headers": { "content-type": "application/json" },
  "query": { "mode": "test" },
  "body": "{\"type\":\"event\"}"
}
```

Example handler response (planned):

```text
{
  "status": 200,
  "headers": { "Content-Type": "application/json" },
  "body": "{\"ok\":true}"
}
```

### Route Mapping (Specified)
Routes are defined in a manifest:

```text
http_actions:
  POST /webhooks/stripe: billing:handle_stripe
  GET  /health: system:health_check
```

Schema: [http_actions_schema.json](../12-reference/schemas/http_actions_schema.json)

### Auth Modes (Specified)
Each route declares an auth mode:

- `public`: no auth (health checks)
- `user_jwt`: require a user JWT
- `admin`: require admin token/key
- `hmac`: require HMAC signature headers

HMAC validation uses `X-Signature` and `X-Timestamp` and signs:

```
method + path + body + timestamp
```

Requests outside a 5-minute skew are rejected.

Canonicalization (planned):

- Method is uppercased.
- Path is URL-decoded and normalized.
- Body is raw bytes (no whitespace normalization).

Key rotation (planned):

- HMAC keys are versioned; the gateway accepts the current and previous key.
- Old keys expire after a configurable grace window.

Requests are mapped to action functions with:

```text
{ method, path, headers, query, body }
```

Responses include:

```text
{ status, headers, body }
```

## CORS (Specified)
- Configurable allowlist per deployment.
- Preflight handling for HTTP actions.

Example config (planned):

```text
cors:
  allow_origins: ["https://app.example.com"]
  allow_headers: ["Authorization", "Content-Type"]
  allow_methods: ["GET", "POST", "OPTIONS"]
  allow_credentials: true
  max_age_seconds: 600
```

Example CORS failure (planned):

```text
HTTP/1.1 403 Forbidden

{
  "ok": false,
  "error": {
    "code": "auth",
    "message": "CORS origin not allowed"
  }
}
```

## Limits (Specified)
- Max body size per request.
- Per-route rate limits.
- Timeout caps for actions.
- Rate limit responses may include `Retry-After`.
- HTTP action responses are capped (default 4MB); exceeding returns `validation`.

Rate limit response headers (planned):

- `Retry-After`
- `X-RateLimit-Limit`
- `X-RateLimit-Remaining`

Example rate limit response (planned):

```text
HTTP/1.1 429 Too Many Requests
Retry-After: 30
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0

{
  "ok": false,
  "error": {
    "code": "rate_limit",
    "message": "Too many requests",
    "data": { "limit": 100, "remaining": 0, "reset_seconds": 30 }
  }
}
```
