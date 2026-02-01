# Storage

Database backends, storage interface, and data persistence layer.

## Storage Interface

| File | Purpose |
|------|---------|
| [storage_interface.md](./storage_interface.md) | Abstract storage interface specification |
| [db_backends.md](./db_backends.md) | Backend comparison and selection |

## Database Backends

| File | Backend | Status |
|------|---------|--------|
| [backends/postgres_backend.md](./backends/postgres_backend.md) | PostgreSQL | Primary |
| [backends/sqlite_backend.md](./backends/sqlite_backend.md) | SQLite | Supported |
| [backends/mysql_backend.md](./backends/mysql_backend.md) | MySQL | Supported |
| [backends/cloudflare_d1_backend.md](./backends/cloudflare_d1_backend.md) | Cloudflare D1 | Supported |

## Data Management

| File | Purpose |
|------|---------|
| [schema_migrations.md](./schema_migrations.md) | Database migrations |
| [storage.md](./storage.md) | Storage layer overview |
| [storage_exports.md](./storage_exports.md) | Data export functionality |
| [backups_exports.md](./backups_exports.md) | Backup and restore |
