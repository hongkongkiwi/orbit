# Deployments and Versioning

**Status:** Specified
**Priority:** High
**Dependencies:** See document content

This document describes how function code and schema changes are packaged,
versioned, and deployed.

## Artifact Layout

A deployment artifact contains a manifest file and supporting files.

**Schema:** [deployment_artifact_schema.json](../../12-reference/schemas/deployment_artifact_schema.json)  
**Example:** [deployment_artifact_example.json](../../12-reference/schemas/deployment_artifact_example.json)

### Files

- `module.wasm`: compiled user functions.
- `functions.json`: registry of functions and metadata.
- `schema.db`: desired schema state.
- `migrations/`: ordered migration files.
- `components.json`: component exports and wiring (optional).
- `cron.json`: scheduled jobs (optional).
- `http_actions.json`: HTTP route manifest (optional).

Schemas:

- [functions_schema.json](../../12-reference/schemas/functions_schema.json)
- [components_schema.json](../../12-reference/schemas/components_schema.json)
- [cron_schema.json](../../12-reference/schemas/cron_schema.json)
- [http_actions_schema.json](../../12-reference/schemas/http_actions_schema.json)

## Manifest Semantics

- `functions.json` is the source of truth for callable functions.
- Requests to unregistered function paths are rejected.
- `components.json` defines exported surface; non-exported functions are internal.
- `cron.json` is validated against `functions.json` at deploy time.
- `http_actions.json` is validated against `functions.json` and `components.json`.

Function registry canonicalization (planned):

- `functions.json` entries are sorted by `path` then `kind`.
- JSON keys are emitted in stable order.
- The canonicalized JSON is used for hashing and diffing.

## Build Pipeline

1. Compile user code to Wasm.
2. Generate the function registry from macros.
3. Validate schema and migration files.
4. Package into a deployable artifact.

## Versioning

- **Module version**: unique hash for the function bundle.
- **ABI version**: protocol version for host <-> guest communication.
- **Schema version**: version header from `schema.db`.

The runtime rejects modules with incompatible ABI versions.

Module version hashing (planned):

- Hash includes `module.wasm`, `functions.json`, and component manifests.
- JSON files are canonicalized (stable key ordering, no whitespace).
- Hash algorithm: SHA-256, encoded as hex.

## Deploy Flow

1. Upload artifact.
2. Validate schema diff and migration safety.
3. Apply migrations (if any).
4. Build or backfill indexes.
5. Activate the new module version.

Canary deploys (planned):

- Optionally route a small percentage of traffic to the new module.
- If error rate exceeds a threshold, roll back automatically.

Rollback criteria (planned):

- High error rate, failed health checks, or explicit admin trigger.

## Rollbacks

- Rollback reactivates a previous module version.
- Schema rollbacks require explicit down migrations.
- Data is preserved; only module and routing change.

## Environments

- Development deployments are fast and permissive.
- Production deployments enforce safety checks and staging.
- Preview deployments can be created for feature branches.

Safety flags (planned):

- `allow_destructive_migrations` (prod default: false)
- `allow_raw_sql` (prod default: false)
- `relaxed_limits` (dev only)
