# Backups, Snapshots, and Data Export

**Status:** Partially Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies backup, restore, and data export behavior.

## Goals

- Reliable recovery from failures.
- Data portability for users.
- Safe migration between environments.

## Snapshots (Specified)
- Periodic snapshots of the Postgres datastore.
- Configurable retention policies.
- Snapshot metadata includes schema version and module version.

Retention by tier (planned):

```text
| Tier | Snapshot retention |
|------|--------------------|
| Free | 7 days             |
| Pro  | 30 days            |
| Team | 90 days            |
| Ent  | Custom             |
```

Snapshot states (planned):

- `pending`, `running`, `completed`, `failed`, `expired`.

Snapshot metadata (planned):

```text
{
  snapshot_id: "snap_...",
  created_at: "...",
  schema_version: 12,
  module_version: "abc123",
  size_bytes: 123456,
  status: "completed"
}
```

## Restore (Specified)
- Restore from the latest snapshot or a selected snapshot.
- Restore validates schema compatibility.
- Restore can be scoped to a subset of tables.

Restore semantics (planned):

- Restores are offline operations for a deployment.
- Restore can target a new deployment (clone) or replace the current one.
- Incompatible schema versions require a migration or restore to a new deployment.

## Point-in-time Recovery (Specified)
- Optional PITR using write-ahead logs.
- Recovery time objective depends on tier.

PITR inputs (planned):

- `target_timestamp` (UTC)
- `snapshot_id` (optional base snapshot)

## Data Export / Import

- Export tables to JSON or CSV.
- Import supports idempotent upserts.
- Large exports are chunked and resumable.

Export job states (planned):

- `pending`, `running`, `completed`, `failed`, `cancelled`.

Export outputs (planned):

- Signed URL per table chunk.
- Manifest file describing tables, chunks, and schema version.

Manifest schema: [export_manifest_schema.json](../12-reference/schemas/export_manifest_schema.json)

## Safety

- Backups are encrypted at rest.
- Access is restricted to admins.
- Export jobs are audited.
