# Admin API and Control Plane

**Status:** Partially Specified
**Priority:** High
**Dependencies:** See document content

This document specifies admin-only APIs for deployment management and
operational tooling.

## Goals

- Secure management of deployments and secrets.
- Access to logs, metrics, and usage data.
- Safe schema and migration control.
- Provide an API surface for external tools and dashboards.

## Auth

- Admin APIs require a privileged admin token or short-lived control-plane key.
- Admin keys are scoped to deployments/environments and can be rotated.
- Admin keys are never exposed to untrusted clients.

Scope mapping (planned):

- `deployments:read` -> list/get deployments
- `deployments:write` -> create/rollback/activate
- `schema:write` -> validate/apply migrations
- `logs:read` -> logs and metrics
- `usage:read` -> usage and billing
- `secrets:write` -> create/rotate/revoke secrets

## Conventions

- Base path: `/admin/v1`.
- Content type: `application/json`.
- Auth: `Authorization: Bearer <admin_token>` or `X-Admin-Key: <key>`.
- Responses use `{ ok: true, value: ... }` or `{ ok: false, error: ... }`.
- Pagination uses `limit` + `cursor`; responses include `next_cursor`.
- Response schema: [admin_api_schema.json](../12-reference/schemas/admin_api_schema.json).

Pagination ordering (planned):

- Default sort is by `created_at` descending.
- Cursors are opaque and stable for a given sort order.

Rate limits (planned):

- Admin API has separate, stricter rate limits from client APIs.

## Core Endpoints (Specified)
- Deployments: create, list, update, rollback.
- Artifacts: upload module bundles.
- Schema: validate, apply migrations.
- Logs: stream and query logs.
- Metrics: query recent metrics and counters.
- Usage: quota usage and billing data.
- Auth config: issuer, JWKS, allowed audiences.

## Endpoint Catalog (Specified)
### Deployments

- `POST /admin/v1/deployments`
  - Body: `{ name, environment, region }`
  - Response: `{ deployment_id, url, admin_key }`
- `GET /admin/v1/deployments?limit&cursor`
  - Response: `{ items: [...], next_cursor }`
- `GET /admin/v1/deployments/{id}`
  - Response: deployment metadata + current module_version
- `POST /admin/v1/deployments/{id}/rollback`
  - Body: `{ module_version }`
  - Response: `{ status: "rolled_back" }`

Example list response (planned):

```text
HTTP/1.1 200 OK

{
  "ok": true,
  "value": {
    "items": [{ "id": "dep_1", "name": "prod", "region": "us-east-1" }],
    "next_cursor": null
  }
}
```

Example get response (planned):

```text
{
  "ok": true,
  "value": {
    "id": "dep_1",
    "name": "prod",
    "environment": "prod",
    "region": "us-east-1",
    "module_version": "abc123"
  }
}
```

Example rollback response (planned):

```text
{
  "ok": true,
  "value": { "status": "rolled_back", "module_version": "abc122" }
}
```

Example error (planned):

```text
HTTP/1.1 400 Bad Request

{
  "ok": false,
  "error": { "code": "validation", "message": "missing field", "data": [{ "field": "name" }] }
}
```

### Artifacts and Deploy

- `POST /admin/v1/deployments/{id}/artifacts`
  - Body: `{ artifact_url | artifact_bytes }`
  - Response: `{ artifact_id }`
- `POST /admin/v1/deployments/{id}/activate`
  - Body: `{ artifact_id }`
  - Response: `{ module_version, schema_version }`

Example activate response (planned):

```text
{
  "ok": true,
  "value": { "module_version": "abc123", "schema_version": 12 }
}
```

Example artifact upload response (planned):

```text
{
  "ok": true,
  "value": { "artifact_id": "art_123" }
}
```

Example error (planned):

```text
HTTP/1.1 413 Payload Too Large

{
  "ok": false,
  "error": { "code": "validation", "message": "artifact too large" }
}
```

### Schema and Migrations

- `POST /admin/v1/deployments/{id}/schema/validate`
  - Body: `{ schema_db, migrations }`
  - Response: `{ ok, warnings: [...] }`
- `POST /admin/v1/deployments/{id}/schema/apply`
  - Body: `{ migrations }`
  - Response: `{ applied: [...], status: "ok" }`

Example schema validate response (planned):

```text
{
  "ok": true,
  "value": { "ok": true, "warnings": [] }
}
```

Example schema apply response (planned):

```text
{
  "ok": true,
  "value": { "applied": ["0004_add_index"], "status": "ok" }
}
```

### Indexes

- `GET /admin/v1/deployments/{id}/indexes/{name}/progress`
  - Response: `{ progress_pct, state }`
- `POST /admin/v1/deployments/{id}/indexes/{name}/cancel`
  - Response: `{ status: "cancelled" }`

Example index progress response (planned):

```text
{
  "ok": true,
  "value": { "state": "building", "progress_pct": 42 }
}
```

Example index cancel response (planned):

```text
{
  "ok": true,
  "value": { "status": "cancelled" }
}
```

Example error (planned):

```text
HTTP/1.1 409 Conflict

{
  "ok": false,
  "error": { "code": "conflict", "message": "migration already applied" }
}
```

### Logs and Metrics

- `GET /admin/v1/deployments/{id}/logs?limit&cursor&level&since`
  - Response: `{ items: [log_line...], next_cursor }`
- `GET /admin/v1/deployments/{id}/metrics?window=1m&since`
  - Response: `{ series: [...] }`
- `GET /admin/v1/deployments/{id}/audit_logs/export?from&to&format=csv`
  - Response: `{ export_url }`

Example logs response (planned):

```text
{
  "ok": true,
  "value": {
    "items": [
      { "timestamp": "...", "level": "info", "message": "ok" }
    ],
    "next_cursor": null
  }
}
```

Example metrics response (planned):

```text
{
  "ok": true,
  "value": {
    "series": [
      { "name": "orbit.query.latency_ms", "points": [[1700000000, 12]] }
    ]
  }
}
```

Example audit export response (planned):

```text
{
  "ok": true,
  "value": { "export_url": "https://..." }
}
```

Example error (planned):

```text
HTTP/1.1 400 Bad Request

{
  "ok": false,
  "error": { "code": "validation", "message": "invalid window" }
}
```

### Usage and Billing

- `GET /admin/v1/deployments/{id}/usage?from&to`
  - Response: `{ counters: {...}, window: "1h" }`
- `GET /admin/v1/deployments/{id}/usage/export?from&to&format=csv`
  - Response: `{ export_url }`
- `GET /admin/v1/deployments/{id}/billing`
  - Response: `{ plan, status, invoices: [...] }`

Example usage response (planned):

```text
{
  "ok": true,
  "value": {
    "window": "1h",
    "counters": { "invocations": 1200, "storage_bytes": 12345 }
  }
}
```

Example usage export response (planned):

```text
{
  "ok": true,
  "value": { "export_url": "https://..." }
}
```

Example error (planned):

```text
HTTP/1.1 403 Forbidden

{
  "ok": false,
  "error": { "code": "auth", "message": "insufficient scope" }
}
```

### Auth and Secrets

- `PUT /admin/v1/deployments/{id}/auth`
  - Body: `{ provider, issuer, jwks_url, audience }`
- `POST /admin/v1/deployments/{id}/secrets`
  - Body: `{ name, value }`
- `DELETE /admin/v1/deployments/{id}/secrets/{name}`
- `GET /admin/v1/deployments/{id}/secrets`
  - Response: `{ items: [name...] }`
- `POST /admin/v1/deployments/{id}/secrets/{name}/rotate`
  - Response: `{ name, version }`
- `POST /admin/v1/deployments/{id}/secrets/{name}/revoke`
  - Response: `{ name, revoked: true }`

Example secrets response (planned):

```text
{
  "ok": true,
  "value": { "name": "openai_key", "version": 3 }
}
```

Example secrets list response (planned):

```text
{
  "ok": true,
  "value": { "items": ["openai_key", "stripe_key"] }
}
```

Example error (planned):

```text
HTTP/1.1 400 Bad Request

{
  "ok": false,
  "error": { "code": "validation", "message": "secret name invalid" }
}
```

### Jobs, Exports, and Connectors

- `GET /admin/v1/deployments/{id}/jobs?status&limit&cursor`
- `POST /admin/v1/deployments/{id}/exports`
  - Body: `{ tables, format, since }`
- `GET /admin/v1/exports/{export_id}`
- `POST /admin/v1/deployments/{id}/connectors/run`
  - Body: `{ connector_id }`

Example export response (planned):

```text
{
  "ok": true,
  "value": { "export_id": "exp_123", "status": "pending" }
}
```

Example jobs list response (planned):

```text
{
  "ok": true,
  "value": {
    "items": [{ "id": "job_1", "status": "failed", "attempts": 3 }],
    "next_cursor": null
  }
}
```

Example export fetch response (planned):

```text
{
  "ok": true,
  "value": {
    "export_id": "exp_123",
    "status": "completed",
    "manifest_url": "https://..."
  }
}
```

Example error (planned):

```text
HTTP/1.1 404 Not Found

{
  "ok": false,
  "error": { "code": "not_found", "message": "export not found" }
}
```

Example connectors run response (planned):

```text
{
  "ok": true,
  "value": { "run_id": "run_456", "status": "running" }
}
```

## Manifest Validation (Specified)
- Validate `functions.json` against `functions_schema.json`.
- Validate `components.json`, `cron.json`, and `http_actions.json`.
- Reject deploys that reference unknown function paths.

Validation response (planned):

```text
{
  ok: false,
  error: {
    code: "validation",
    message: "manifest validation failed",
    data: [
      { path: "functions[3].path", message: "duplicate function path" },
      { path: "http_actions[0].handler", message: "unknown function" }
    ]
  }
}
```

Example error response (planned):

```text
HTTP/1.1 400 Bad Request

{
  "ok": false,
  "error": {
    "code": "validation",
    "message": "manifest validation failed",
    "data": [{ "path": "functions[0].path", "message": "unknown module" }]
  }
}
```

## Safety

- All admin actions are audited.
- Destructive operations require confirmation flags.
- Rate limits protect control plane stability.
