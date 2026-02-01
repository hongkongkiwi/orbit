# CLI and Tooling

**Status:** Ready for Implementation
**Priority:** High
**Dependencies:** See document content

This document specifies the developer CLI and local tooling used to build,
run, and deploy backends.

## Goals

- Fast local development loop.
- Safe deployments with schema checks.
- Easy inspection of logs and data.

## CLI Commands (Specified)
```text
orbit init                # initialize a project
orbit dev                 # run local backend with live reload
orbit deploy              # deploy to a target environment
orbit logs                # tail logs for a deployment
orbit schema validate     # validate schema files
orbit schema diff         # show DB vs schema differences
orbit migrate             # apply migrations
orbit rollback            # rollback latest migration
orbit data export         # export tables to JSON/CSV
orbit data import         # import data into tables
orbit auth configure      # set OIDC/JWT settings
orbit env list            # list deployments/environments
orbit config validate     # validate orbit.toml
orbit admin schema validate  # validate admin API schema
orbit http schema validate   # validate HTTP API schema
orbit sync schema validate   # validate sync protocol schemas
```

Dev flags (planned):

- `orbit dev --reset` wipes local DB/storage.
- `orbit dev --seed <file>` loads seed data.

## Configuration (Specified)
- Default config file: `orbit.toml` in project root.
- CLI flags override env vars; env vars override config file.
- The CLI parses TOML into JSON and validates it against
  [orbit_schema.json](../../12-reference/schemas/orbit_schema.json).
- Validation runs for `orbit dev`, `orbit deploy`, and `orbit config validate`.
- Unknown keys are rejected by default (strict schema).

Config validation workflow (planned):

1. Load config from `ORBIT_CONFIG` or `./orbit.toml`.
2. Parse TOML -> JSON.
3. Validate JSON against `orbit_schema.json`.
4. Resolve env var overrides (if provided) and re-validate.
5. Print a summary and exit code.

Exit codes (planned):

- `0` validation success
- `2` validation failure (schema or parse errors)
- `3` missing config file

Example error output (planned):

```text
error: orbit.toml validation failed (2 errors)
  - deployment.url: expected URI, got "localhost:8080"
  - storage.backend: expected one of [local, s3], got "minio"
```

Schema validation (planned):

- `orbit admin schema validate --schema schemas/admin_api_schema.json`
- `orbit http schema validate --schema schemas/http_api_schema.json`
- `orbit sync schema validate --schema schemas/sync_protocol_client_schema.json`
- `orbit sync schema validate --schema schemas/sync_protocol_server_schema.json`

Environment variables:

- `ORBIT_CONFIG` - path to config file (default: `./orbit.toml`)
- `ORBIT_DEPLOYMENT` - deployment URL
- `ORBIT_ADMIN_KEY` - admin key for control plane
- `ORBIT_AUTH_TOKEN` - user JWT for authenticated calls
- `ORBIT_LOG_LEVEL` - log verbosity for CLI

## Artifacts

- Builds produce a deployment artifact containing `module.wasm` and metadata.
- The CLI uploads artifacts and monitors deploy progress.
- The CLI validates manifests against schemas before upload.

## Local Dev Workflow

- `orbit dev` runs a local gateway and runtime.
- Schema changes are validated on save.
- Functions are rebuilt and reloaded on change.
