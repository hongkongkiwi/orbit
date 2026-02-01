# Reference

Schemas, error codes, specifications, and technical reference.

## Error Reference

| File | Purpose |
|------|---------|
| [errors.md](./errors.md) | Error codes and handling |
| [versioning.md](./versioning.md) | API versioning strategy |
| [limits_quotas.md](./limits_quotas.md) | Resource limits and quotas |

## Schemas

| Directory | Contents |
|-----------|----------|
| [schemas/](./schemas/) | JSON schemas for validation |

### Core Schemas

| File | Purpose |
|------|---------|
| [schemas/error_schema.json](./schemas/error_schema.json) | Error payload schema |
| [schemas/functions_schema.json](./schemas/functions_schema.json) | Function registry schema |
| [schemas/components_schema.json](./schemas/components_schema.json) | Component registry schema |
| [schemas/sync_protocol_schema.json](./schemas/sync_protocol_schema.json) | Sync protocol schema |
| [schemas/http_api_schema.json](./schemas/http_api_schema.json) | HTTP API schema |
| [schemas/orbit_schema.json](./schemas/orbit_schema.json) | Main configuration schema |

### Data Schemas

| File | Purpose |
|------|---------|
| [schemas/value_encoding_schema.json](./schemas/value_encoding_schema.json) | Value encoding for cross-language compatibility |
| [schemas/journal_token_schema.json](./schemas/journal_token_schema.json) | Pagination journal token schema |

### Deployment Schemas

| File | Purpose |
|------|---------|
| [schemas/deployment_artifact_schema.json](./schemas/deployment_artifact_schema.json) | Deployment artifact manifest schema |
| [schemas/scheduler_job_schema.json](./schemas/scheduler_job_schema.json) | Job definition schema |
| [schemas/cron_schema.json](./schemas/cron_schema.json) | Cron job definition schema |
| [schemas/http_actions_schema.json](./schemas/http_actions_schema.json) | HTTP actions routing schema |
| [schemas/export_manifest_schema.json](./schemas/export_manifest_schema.json) | Data export manifest schema |

### Admin Schemas

| File | Purpose |
|------|---------|
| [schemas/admin_api_schema.json](./schemas/admin_api_schema.json) | Admin API schema |

## Technical Reference

| File | Purpose |
|------|---------|
| [orm_inspiration.md](./orm_inspiration.md) | ORM design inspiration |
