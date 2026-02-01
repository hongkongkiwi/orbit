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
icing init                # initialize a project
icing dev                 # run local backend with live reload
icing deploy              # deploy to a target environment
icing logs                # tail logs for a deployment
icing schema validate     # validate schema files
icing schema diff         # show DB vs schema differences
icing migrate             # apply migrations
icing rollback            # rollback latest migration
icing data export         # export tables to JSON/CSV
icing data import         # import data into tables
icing auth configure      # set OIDC/JWT settings
icing env list            # list deployments/environments
icing config validate     # validate icing.toml
icing admin schema validate  # validate admin API schema
icing http schema validate   # validate HTTP API schema
icing sync schema validate   # validate sync protocol schemas
```

Dev flags (planned):

- `icing dev --reset` wipes local DB/storage.
- `icing dev --seed <file>` loads seed data.

## Configuration (Specified)
- Default config file: `icing.toml` in project root.
- CLI flags override env vars; env vars override config file.
- The CLI parses TOML into JSON and validates it against
  [icing_schema.json](../../12-reference/schemas/icing_schema.json).
- Validation runs for `icing dev`, `icing deploy`, and `icing config validate`.
- Unknown keys are rejected by default (strict schema).

Config validation workflow (planned):

1. Load config from `ICING_CONFIG` or `./icing.toml`.
2. Parse TOML -> JSON.
3. Validate JSON against `icing_schema.json`.
4. Resolve env var overrides (if provided) and re-validate.
5. Print a summary and exit code.

Exit codes (planned):

- `0` validation success
- `2` validation failure (schema or parse errors)
- `3` missing config file

Example error output (planned):

```text
error: icing.toml validation failed (2 errors)
  - deployment.url: expected URI, got "localhost:8080"
  - storage.backend: expected one of [local, s3], got "minio"
```

Schema validation (planned):

- `icing admin schema validate --schema schemas/admin_api_schema.json`
- `icing http schema validate --schema schemas/http_api_schema.json`
- `icing sync schema validate --schema schemas/sync_protocol_client_schema.json`
- `icing sync schema validate --schema schemas/sync_protocol_server_schema.json`

Environment variables:

- `ICING_CONFIG` - path to config file (default: `./icing.toml`)
- `ICING_DEPLOYMENT` - deployment URL
- `ICING_ADMIN_KEY` - admin key for control plane
- `ICING_AUTH_TOKEN` - user JWT for authenticated calls
- `ICING_LOG_LEVEL` - log verbosity for CLI

## Artifacts

- Builds produce a deployment artifact containing `module.wasm` and metadata.
- The CLI uploads artifacts and monitors deploy progress.
- The CLI validates manifests against schemas before upload.

## Local Dev Workflow

- `icing dev` runs a local gateway and runtime.
- Schema changes are validated on save.
- Functions are rebuilt and reloaded on change.
