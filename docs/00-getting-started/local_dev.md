# Local Development

**Status:** Ready for Implementation
**Priority:** High
**Dependencies:** See document content

This document specifies local development behavior for the backend.

## Goals

- Fast feedback loops.
- Deterministic behavior that matches production.
- Easy debugging and log inspection.

## Local Runtime

- Runs gateway + runtime + storage adapter locally.
- Uses a local Postgres instance or an embedded DB (optional).
- Supports live reloading of functions.

Default ports (planned):

- Gateway: 8080
- Admin API: 8081
- Local Postgres: 5432

Persistence (planned):

- Local data persists across restarts by default.
- `icing dev --reset` wipes local DB and storage.

Seeding (planned):

- `icing dev --seed <file>` loads seed data on startup.

## Configuration (Specified)
- `icing.toml` for local config.
- Environment variables for secrets and auth providers.
- Local ports are configurable.
- The CLI validates `icing.toml` against [icing_schema.json](../12-reference/schemas/icing_schema.json).

Example `icing.toml` (planned):

```text
[deployment]
name = "local"
url = "http://localhost:8080"
admin_key = "dev-admin-key"

[auth]
provider = "jwt"
jwks_url = "http://localhost:8000/.well-known/jwks.json"

[storage]
backend = "local"
path = ".icing/storage"

[ai.providers.openai]
base_url = "https://api.openai.com"
secret_id = "openai_key"
```

## Dev vs Prod Differences

- Development returns full error messages.
- Production redacts internal errors.
- Limits may be relaxed in dev.

## Debugging

- Structured logs streamed to the console.
- Optional request tracing with ids.
- Local subscription inspector (planned).
