# SQLite Backend Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies SQLite-based storage backends for Icing, including local SQLite and Cloudflare D1, providing lightweight database options for development, testing, edge deployments, and single-tenant scenarios.

## Overview

SQLite-based backends complement PostgreSQL by providing:

1. **Zero Configuration** - No server setup required
2. **Single File Storage** - Entire database in one file (SQLite)
3. **Edge Deployment** - Run at the edge (D1)
4. **Fast Development Iteration** - No connection overhead
5. **Testing** - In-memory databases for tests

## Backends

| Backend | Use Case | Deployment |
|---------|----------|------------|
| **SQLite** | Local development, testing, self-hosted | Local, VPS, containers |
| **Cloudflare D1** | Edge deployments, serverless apps | Cloudflare Workers |

## Use Cases

| Scenario | Recommended Backend |
|----------|---------------------|
| Local development | SQLite (default) |
| CI/CD testing | SQLite (:memory:) |
| Single-tenant self-hosted | SQLite |
| Edge/Worker deployments | Cloudflare D1 |
| Production multi-tenant | PostgreSQL |
| High concurrency | PostgreSQL |
| Large datasets (>100GB) | PostgreSQL |

## Architecture

### Storage Abstraction Layer

```
┌─────────────────────────────────────────────────────────────┐
│                    Query Builder / ORM                       │
│              (Shared between all backends)                   │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              │         Storage Trait         │
              └───────────────┬───────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  PostgreSQL   │    │     SQLite      │    │ Cloudflare D1   │
│               │    │                 │    │                 │
│ - tokio-pg    │    │ - rusqlite      │    │ - Workers API   │
│ - Pooling     │    │ - File-based    │    │ - HTTP-based    │
│ - Replication │    │ - WAL mode      │    │ - Edge cached   │
└───────────────┘    └─────────────────┘    └─────────────────┘
```

### Storage Trait

```rust
// crates/storage/src/lib.rs
#[async_trait]
pub trait Storage: Send + Sync + 'static {
    type Transaction: Transaction;

    /// Begin a transaction
    async fn begin_transaction(&self) -> Result<Self::Transaction>;

    /// Execute a query (read-only)
    async fn query(
        &self,
        sql: &str,
        params: &[Value]
    ) -> Result<Vec<Row>>;

    /// Execute a statement (write)
    async fn execute(
        &self,
        sql: &str,
        params: &[Value]
    ) -> Result<u64>;

    /// Get connection info
    fn connection_info(&self) -> ConnectionInfo;

    /// Check health
    async fn health_check(&self) -> Result<()>;
}

#[async_trait]
pub trait Transaction: Send + Sync {
    /// Commit the transaction
    async fn commit(self) -> Result<()>;

    /// Rollback the transaction
    async fn rollback(self) -> Result<()>;

    /// Execute within transaction
    async fn query(&mut self, sql: &str, params: &[Value]) -> Result<Vec<Row>>;
    async fn execute(&mut self, sql: &str, params: &[Value]) -> Result<u64>;
}
```

## SQLite Configuration

### Connection String

```rust
// File-based database
let storage = SqliteStorage::connect("sqlite:./data/app.db").await?;

// In-memory database (for testing)
let storage = SqliteStorage::connect("sqlite::memory:").await?;

// Named shared memory
let storage = SqliteStorage::connect("sqlite:file:testdb?mode=memory&cache=shared").await?;

// With pragmas
let storage = SqliteStorage::connect(
    "sqlite:./data/app.db?_journal_mode=WAL&_synchronous=NORMAL"
).await?;
```

### TOML Configuration

```toml
# icing.toml
[storage]
backend = "sqlite"  # or "postgres"

[storage.sqlite]
path = "./data/app.db"
# or use :memory: for ephemeral

# SQLite-specific pragmas
[storage.sqlite.pragmas]
journal_mode = "WAL"
synchronous = "NORMAL"
cache_size = "-64000"        # 64MB cache
mmap_size = "268435456"      # 256MB memory map
temp_store = "memory"
busy_timeout = "5000"        # 5 seconds
```

### Environment Variables

```bash
# Development
export ICING_STORAGE_BACKEND=sqlite
export ICING_SQLITE_PATH=./dev.db

# Testing (in-memory)
export ICING_STORAGE_BACKEND=sqlite
export ICING_SQLITE_PATH=:memory:

# Production (override to PostgreSQL)
export ICING_STORAGE_BACKEND=postgres
export ICING_DATABASE_URL=postgresql://...
```

## Implementation

### SqliteStorage

```rust
// crates/sqlite/src/lib.rs
use rusqlite::{Connection, Transaction as RusqliteTransaction};
use std::path::Path;
use tokio::sync::Mutex;

pub struct SqliteStorage {
    /// Thread-safe connection wrapper
    /// SQLite requires serialized access
    connection: Mutex<Connection>,

    /// Connection configuration
    config: SqliteConfig,
}

#[derive(Clone, Debug)]
pub struct SqliteConfig {
    pub path: String,
    pub pragmas: HashMap<String, String>,
    pub busy_timeout_ms: u64,
}

impl SqliteStorage {
    pub async fn connect(url: &str) -> Result<Self> {
        let config = Self::parse_url(url)?;
        let conn = Self::open_connection(&config)?;
        Self::apply_pragmas(&conn, &config.pragmas)?;

        Ok(Self {
            connection: Mutex::new(conn),
            config,
        })
    }

    fn open_connection(config: &SqliteConfig) -> Result<Connection> {
        if config.path == ":memory:" {
            Ok(Connection::open_in_memory()?)
        } else {
            // Ensure directory exists
            if let Some(parent) = Path::new(&config.path).parent() {
                std::fs::create_dir_all(parent)?;
            }
            Ok(Connection::open(&config.path)?)
        }
    }

    fn apply_pragmas(conn: &Connection, pragmas: &HashMap<String, String>) -> Result<()> {
        for (key, value) in pragmas {
            conn.execute(&format!("PRAGMA {} = {}", key, value), [])?;
        }
        Ok(())
    }
}

#[async_trait]
impl Storage for SqliteStorage {
    type Transaction = SqliteTransaction;

    async fn begin_transaction(&self) -> Result<Self::Transaction> {
        let conn = self.connection.lock().await;
        // rusqlite transactions are synchronous
        let tx = conn.transaction()?;
        Ok(SqliteTransaction { inner: tx })
    }

    async fn query(&self, sql: &str, params: &[Value]) -> Result<Vec<Row>> {
        let conn = self.connection.lock().await;
        Self::query_internal(&conn, sql, params)
    }

    async fn execute(&self, sql: &str, params: &[Value]) -> Result<u64> {
        let conn = self.connection.lock().await;
        Ok(conn.execute(sql, Self::convert_params(params)?)? as u64)
    }

    fn connection_info(&self) -> ConnectionInfo {
        ConnectionInfo {
            backend: "sqlite",
            version: rusqlite::version(),
            path: self.config.path.clone(),
        }
    }

    async fn health_check(&self) -> Result<()> {
        self.query("SELECT 1", &[]).await?;
        Ok(())
    }
}
```

### Async Wrapper

Since rusqlite is synchronous, we use tokio's blocking task pool:

```rust
// crates/sqlite/src/async_wrapper.rs
use tokio::task;

impl SqliteStorage {
    async fn query_internal(
        conn: &Connection,
        sql: &str,
        params: &[Value]
    ) -> Result<Vec<Row>> {
        // Run on blocking thread pool
        task::spawn_blocking(move || {
            let mut stmt = conn.prepare(sql)?;
            let rows = stmt.query_map(
                Self::convert_params(params)?,
                |row| Self::convert_row(row)
            )?;

            rows.collect::<Result<Vec<_>, _>>()
        }).await?
    }
}
```

## Schema Translation

### Type Mapping

| Icing Type | SQLite Type | Notes |
|------------|-------------|-------|
| `uuid` | `TEXT` | Stores as hyphenated string |
| `text` | `TEXT` | Native SQLite type |
| `int64` | `INTEGER` | Native SQLite type |
| `float64` | `REAL` | Native SQLite type |
| `bool` | `INTEGER` | 0 or 1 |
| `timestamp` | `INTEGER` | Unix milliseconds |
| `bytes` | `BLOB` | Native SQLite type |
| `json` | `TEXT` | JSON string |
| `array<T>` | `TEXT` | JSON array |
| `vector` | `BLOB` | Binary float array |

### DDL Generation

```rust
// crates/sqlite/src/schema.rs
pub struct SqliteSchemaTranslator;

impl SchemaTranslator for SqliteSchemaTranslator {
    fn translate_table(&self, table: &TableDef) -> String {
        let columns = table.columns.iter()
            .map(|col| self.translate_column(col))
            .collect::<Vec<_>>()
            .join(", ");

        format!(
            "CREATE TABLE IF NOT EXISTS {} ({}, {})",
            table.name,
            columns,
            self.translate_constraints(table)
        )
    }

    fn translate_column(&self, col: &ColumnDef) -> String {
        let sqlite_type = match col.data_type {
            DataType::Uuid => "TEXT",
            DataType::Text => "TEXT",
            DataType::Int64 => "INTEGER",
            DataType::Float64 => "REAL",
            DataType::Bool => "INTEGER",
            DataType::Timestamp => "INTEGER",
            DataType::Bytes => "BLOB",
            DataType::Json => "TEXT",
            DataType::Vector(dim) => "BLOB",
        };

        let nullable = if col.nullable { "" } else { "NOT NULL" };
        let default = col.default.as_ref()
            .map(|d| format!("DEFAULT {}", d))
            .unwrap_or_default();

        format!("{} {} {} {}", col.name, sqlite_type, nullable, default)
    }

    fn translate_index(&self, index: &IndexDef) -> String {
        let unique = if index.unique { "UNIQUE" } else { "" };
        let columns = index.columns.join(", ");

        format!(
            "CREATE {} INDEX IF NOT EXISTS {} ON {} ({})",
            unique,
            index.name,
            index.table,
            columns
        )
    }
}
```

### Example Schema Translation

```sql
-- Icing schema definition
-- schema.db
schema app {
  table projects {
    id: uuid primary key
    owner_id: uuid not null
    name: text not null
    description: text
    status: text not null = "active"
    created_at: timestamp not null
    metadata: json

    index by_owner (owner_id, created_at desc)
    unique by_name (owner_id, name)
  }
}
```

```sql
-- Generated SQLite DDL
CREATE TABLE IF NOT EXISTS projects (
    id TEXT PRIMARY KEY,
    owner_id TEXT NOT NULL,
    name TEXT NOT NULL,
    description TEXT,
    status TEXT NOT NULL DEFAULT 'active',
    created_at INTEGER NOT NULL,
    metadata TEXT
);

CREATE INDEX idx_projects_by_owner
    ON projects (owner_id, created_at DESC);

CREATE UNIQUE INDEX idx_projects_by_name
    ON projects (owner_id, name);

-- Additional indexes for foreign keys
CREATE INDEX idx_projects_owner_id
    ON projects (owner_id);
```

## Query Translation

### SELECT Queries

```rust
// crates/sqlite/src/query.rs
impl SqliteStorage {
    pub fn build_select(&self, query: &QueryPlan) -> (String, Vec<Value>) {
        let mut sql = format!("SELECT {} FROM {}",
            query.projection.join(", "),
            query.table
        );

        let mut params = vec![];

        // WHERE clause
        if let Some(filter) = &query.filter {
            let (where_sql, where_params) = self.build_where(filter);
            sql.push_str(&format!(" WHERE {}", where_sql));
            params.extend(where_params);
        }

        // ORDER BY
        if !query.order_by.is_empty() {
            let order_sql = query.order_by.iter()
                .map(|o| format!("{} {}", o.field, o.direction))
                .collect::<Vec<_>>()
                .join(", ");
            sql.push_str(&format!(" ORDER BY {}", order_sql));
        }

        // LIMIT/OFFSET
        if let Some(limit) = query.limit {
            sql.push_str(&format!(" LIMIT {}", limit));
        }

        if let Some(offset) = query.offset {
            sql.push_str(&format!(" OFFSET {}", offset));
        }

        (sql, params)
    }

    fn build_where(&self, filter: &Filter) -> (String, Vec<Value>) {
        match filter {
            Filter::Eq(field, value) => {
                (format!("{} = ?", field), vec![value.clone()])
            }
            Filter::Lt(field, value) => {
                (format!("{} < ?", field), vec![value.clone()])
            }
            Filter::And(filters) => {
                let parts: Vec<(String, Vec<Value>)> = filters
                    .iter()
                    .map(|f| self.build_where(f))
                    .collect();

                let sql = parts.iter()
                    .map(|(s, _)| format!("({})", s))
                    .join(" AND ");

                let params = parts.into_iter()
                    .flat_map(|(_, p)| p)
                    .collect();

                (sql, params)
            }
            // ... other filters
        }
    }
}
```

### INSERT/UPDATE/DELETE

```rust
impl SqliteStorage {
    pub fn build_insert(&self, table: &str, values: &[(String, Value)]) -> (String, Vec<Value>) {
        let columns: Vec<_> = values.iter().map(|(k, _)| k.clone()).collect();
        let placeholders: Vec<_> = (1..=values.len())
            .map(|i| format!("?{}", i))
            .collect();

        let sql = format!(
            "INSERT INTO {} ({}) VALUES ({})",
            table,
            columns.join(", "),
            placeholders.join(", ")
        );

        let params: Vec<_> = values.iter().map(|(_, v)| v.clone()).collect();

        (sql, params)
    }

    pub fn build_update(
        &self,
        table: &str,
        id: &Value,
        values: &[(String, Value)]
    ) -> (String, Vec<Value>) {
        let set_clause: Vec<_> = values.iter()
            .map(|(k, _)| format!("{} = ?", k))
            .collect();

        let sql = format!(
            "UPDATE {} SET {} WHERE id = ?",
            table,
            set_clause.join(", ")
        );

        let mut params: Vec<_> = values.iter().map(|(_, v)| v.clone()).collect();
        params.push(id.clone());

        (sql, params)
    }
}
```

## Concurrency Model

### Serialized Access

SQLite with WAL mode supports multiple readers and a single writer:

```rust
// crates/sqlite/src/concurrency.rs
pub struct ConcurrentSqliteStorage {
    reader_pool: Pool<SqliteConnectionManager>,
    writer: Mutex<Connection>,
}

impl ConcurrentSqliteStorage {
    pub fn new(path: &str) -> Result<Self> {
        // Writer connection
        let writer = Connection::open(path)?;
        writer.execute_batch("
            PRAGMA journal_mode = WAL;
            PRAGMA synchronous = NORMAL;
        ")?;

        // Reader pool
        let manager = SqliteConnectionManager::file(path);
        let pool = Pool::builder()
            .max_size(10)
            .build(manager)?;

        Ok(Self {
            reader_pool: pool,
            writer: Mutex::new(writer),
        })
    }

    async fn read<F, T>(&self, f: F) -> Result<T>
    where
        F: FnOnce(&Connection) -> Result<T> + Send + 'static,
        T: Send + 'static,
    {
        let conn = self.reader_pool.get()?;
        task::spawn_blocking(move || f(&conn)).await?
    }

    async fn write<F, T>(&self, f: F) -> Result<T>
    where
        F: FnOnce(&mut Connection) -> Result<T> + Send + 'static,
        T: Send + 'static,
    {
        let mut guard = self.writer.lock().await;
        let conn = &mut *guard;
        task::spawn_blocking(move || f(conn)).await?
    }
}
```

### WAL Mode Benefits

```sql
-- Enable WAL mode for better concurrency
PRAGMA journal_mode = WAL;

-- Check WAL mode
PRAGMA journal_mode;
-- Returns: wal

-- Checkpoint (merge WAL into main database)
PRAGMA wal_checkpoint;
```

## Transactions

### ACID Compliance

SQLite provides full ACID compliance:

```rust
// crates/sqlite/src/transaction.rs
pub struct SqliteTransaction {
    inner: rusqlite::Transaction<'static>,
    committed: bool,
}

#[async_trait]
impl Transaction for SqliteTransaction {
    async fn commit(mut self) -> Result<()> {
        self.inner.commit()?;
        self.committed = true;
        Ok(())
    }

    async fn rollback(mut self) -> Result<()> {
        if !self.committed {
            self.inner.rollback()?;
        }
        Ok(())
    }

    async fn query(&mut self, sql: &str, params: &[Value]) -> Result<Vec<Row>> {
        let mut stmt = self.inner.prepare(sql)?;
        let rows = stmt.query_map(
            Self::convert_params(params)?,
            |row| Self::convert_row(row)
        )?;
        rows.collect()
    }

    async fn execute(&mut self, sql: &str, params: &[Value]) -> Result<u64> {
        Ok(self.inner.execute(sql, Self::convert_params(params)?)? as u64)
    }
}

// Auto-rollback on drop
impl Drop for SqliteTransaction {
    fn drop(&mut self) {
        if !self.committed && !std::thread::panicking() {
            let _ = self.inner.rollback();
        }
    }
}
```

### Savepoints (Nested Transactions)

```rust
impl SqliteTransaction {
    pub fn savepoint(&mut self, name: &str) -> Result<SqliteSavepoint> {
        let sp = self.inner.savepoint_with_name(name)?;
        Ok(SqliteSavepoint { inner: sp })
    }
}

pub struct SqliteSavepoint {
    inner: rusqlite::Savepoint<'static>,
}

impl SqliteSavepoint {
    pub fn commit(self) -> Result<()> {
        self.inner.commit()?;
        Ok(())
    }

    pub fn rollback(self) -> Result<()> {
        self.inner.rollback()?;
        Ok(())
    }
}
```

## Migrations

### Migration Runner

```rust
// crates/sqlite/src/migrations.rs
pub struct SqliteMigrationRunner {
    connection: Arc<Mutex<Connection>>,
}

impl MigrationRunner for SqliteMigrationRunner {
    async fn initialize_migrations_table(&self) -> Result<()> {
        let conn = self.connection.lock().await;
        conn.execute(
            "CREATE TABLE IF NOT EXISTS __icing_migrations (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                version INTEGER NOT NULL UNIQUE,
                name TEXT NOT NULL,
                applied_at INTEGER NOT NULL,
                checksum TEXT NOT NULL
            )",
            [],
        )?;
        Ok(())
    }

    async fn get_applied_migrations(&self) -> Result<Vec<MigrationRecord>> {
        let conn = self.connection.lock().await;
        let mut stmt = conn.prepare(
            "SELECT version, name, applied_at, checksum
             FROM __icing_migrations
             ORDER BY version"
        )?;

        let records = stmt.query_map([], |row| {
            Ok(MigrationRecord {
                version: row.get(0)?,
                name: row.get(1)?,
                applied_at: row.get(2)?,
                checksum: row.get(3)?,
            })
        })?;

        records.collect()
    }

    async fn apply_migration(&self, migration: &Migration) -> Result<()> {
        let mut conn = self.connection.lock().await;
        let tx = conn.transaction()?;

        // Execute migration SQL
        tx.execute_batch(&migration.sql)?;

        // Record migration
        tx.execute(
            "INSERT INTO __icing_migrations (version, name, applied_at, checksum)
             VALUES (?1, ?2, ?3, ?4)",
            params![
                migration.version,
                migration.name,
                chrono::Utc::now().timestamp_millis(),
                migration.checksum()
            ],
        )?;

        tx.commit()?;
        Ok(())
    }
}
```

### Migration Compatibility

Migrations are portable between PostgreSQL and SQLite:

```rust
// Migration validation
pub fn validate_migration_compatibility(migration: &Migration) -> Result<()> {
    // Check for SQLite-incompatible SQL
    let forbidden = vec![
        "ALTER TYPE",      -- PostgreSQL-specific
        "CREATE EXTENSION", -- PostgreSQL-specific
    ];

    for pattern in forbidden {
        if migration.sql.to_uppercase().contains(pattern) {
            return Err(anyhow!(
                "Migration {} contains PostgreSQL-specific syntax: {}",
                migration.version, pattern
            ));
        }
    }

    Ok(())
}
```

## Search Indexes

### Full-Text Search (FTS5)

```rust
// crates/sqlite/src/search.rs
pub struct SqliteSearchIndex {
    connection: Arc<Mutex<Connection>>,
    table: String,
    column: String,
}

impl SqliteSearchIndex {
    pub async fn create(&self) -> Result<()> {
        let conn = self.connection.lock().await;

        // Create FTS5 virtual table
        conn.execute(
            &format!(
                "CREATE VIRTUAL TABLE IF NOT EXISTS {}_fts
                 USING fts5({}, content='{}', content_rowid='id')",
                self.table, self.column, self.table
            ),
            [],
        )?;

        // Create triggers to keep FTS index in sync
        conn.execute_batch(&format!(
            "CREATE TRIGGER IF NOT EXISTS {table}_fts_insert
             AFTER INSERT ON {table}
             BEGIN
                 INSERT INTO {table}_fts(rowid, {column})
                 VALUES (new.id, new.{column});
             END;

             CREATE TRIGGER IF NOT EXISTS {table}_fts_delete
             AFTER DELETE ON {table}
             BEGIN
                 INSERT INTO {table}_fts({table}_fts, rowid, {column})
                 VALUES ('delete', old.id, old.{column});
             END;

             CREATE TRIGGER IF NOT EXISTS {table}_fts_update
             AFTER UPDATE ON {table}
             BEGIN
                 INSERT INTO {table}_fts({table}_fts, rowid, {column})
                 VALUES ('delete', old.id, old.{column});
                 INSERT INTO {table}_fts(rowid, {column})
                 VALUES (new.id, new.{column});
             END;",
            table = self.table,
            column = self.column
        ))?;

        Ok(())
    }

    pub async fn search(&self, query: &str, limit: usize) -> Result<Vec<SearchResult>> {
        let conn = self.connection.lock().await;
        let mut stmt = conn.prepare(&format!(
            "SELECT {table}.id, {table}.{column}, rank
             FROM {table}_fts
             JOIN {table} ON {table}.id = {table}_fts.rowid
             WHERE {table}_fts MATCH ?1
             ORDER BY rank
             LIMIT ?2",
            table = self.table,
            column = self.column
        ))?;

        let results = stmt.query_map(params![query, limit], |row| {
            Ok(SearchResult {
                id: row.get(0)?,
                content: row.get(1)?,
                score: row.get(2)?,
            })
        })?;

        results.collect()
    }
}
```

### Vector Search (sqlite-vec)

```rust
// crates/sqlite/src/vector.rs
pub struct SqliteVectorIndex {
    connection: Arc<Mutex<Connection>>,
}

impl SqliteVectorIndex {
    pub async fn create_extension(&self) -> Result<()> {
        let conn = self.connection.lock().await;

        // Load sqlite-vec extension
        #[cfg(feature = "sqlite-vec")]
        sqlite_vec::load(&conn)?;

        Ok(())
    }

    pub async fn create_index(
        &self,
        table: &str,
        column: &str,
        dimensions: usize
    ) -> Result<()> {
        let conn = self.connection.lock().await;

        // Create vector virtual table
        conn.execute(
            &format!(
                "CREATE VIRTUAL TABLE IF NOT EXISTS vec_{table}_{column}
                 USING vec0(embedding float[{dimensions}])",
                table = table,
                column = column,
                dimensions = dimensions
            ),
            [],
        )?;

        Ok(())
    }

    pub async fn search(
        &self,
        table: &str,
        column: &str,
        query_vector: &[f32],
        limit: usize
    ) -> Result<Vec<VectorResult>> {
        let conn = self.connection.lock().await;

        let vector_str = query_vector.iter()
            .map(|f| f.to_string())
            .collect::<Vec<_>>()
            .join(",");

        let mut stmt = conn.prepare(&format!(
            "SELECT {table}.id, distance
             FROM vec_{table}_{column}
             JOIN {table} ON {table}.id = vec_{table}_{column}.rowid
             WHERE embedding MATCH vec_f32('[{vector}]')
             ORDER BY distance
             LIMIT {limit}",
            table = table,
            column = column,
            vector = vector_str,
            limit = limit
        ))?;

        let results = stmt.query_map([], |row| {
            Ok(VectorResult {
                id: row.get(0)?,
                distance: row.get(1)?,
            })
        })?;

        results.collect()
    }
}
```

## Backup and Export

### Online Backup

```rust
// crates/sqlite/src/backup.rs
use rusqlite::backup::Backup;

pub async fn backup_to_file(
    source_path: &str,
    dest_path: &str
) -> Result<()> {
    task::spawn_blocking(move || {
        let source = Connection::open(source_path)?;
        let dest = Connection::open(dest_path)?;

        let backup = Backup::new(&source, &dest)?;
        backup.run_to_completion(
            100,  // Pages per step
            Duration::from_millis(100),
            Some(|progress| {
                println!("Backup: {}/{} pages", progress.pagecount, progress.remaining)
            })
        )?;

        Ok(())
    }).await?
}
```

### Export to Other Formats

```rust
pub async fn export_to_json(
    &self,
    table: &str
) -> Result<Vec<serde_json::Value>> {
    let conn = self.connection.lock().await;
    let mut stmt = conn.prepare(&format!("SELECT * FROM {}", table))?;

    let column_names: Vec<String> = stmt.column_names()
        .iter()
        .map(|s| s.to_string())
        .collect();

    let rows = stmt.query_map([], |row| {
        let mut obj = serde_json::Map::new();

        for (i, name) in column_names.iter().enumerate() {
            let value: serde_json::Value = match row.get_raw(i) {
                Ok(rusqlite::types::ValueRef::Null) => serde_json::Value::Null,
                Ok(rusqlite::types::ValueRef::Integer(i)) => json!(i),
                Ok(rusqlite::types::ValueRef::Real(f)) => json!(f),
                Ok(rusqlite::types::ValueRef::Text(s)) => json!(s),
                Ok(rusqlite::types::ValueRef::Blob(b)) => json!(base64::encode(b)),
                Err(_) => serde_json::Value::Null,
            };
            obj.insert(name.clone(), value);
        }

        Ok(serde_json::Value::Object(obj))
    })?;

    rows.collect()
}
```

## Testing

### In-Memory Testing

```rust
#[cfg(test)]
mod tests {
    use super::*;

    async fn create_test_db() -> SqliteStorage {
        SqliteStorage::connect("sqlite::memory:").await.unwrap()
    }

    #[tokio::test]
    async fn test_insert_and_query() {
        let db = create_test_db().await;

        // Create table
        db.execute(
            "CREATE TABLE users (id TEXT PRIMARY KEY, name TEXT)",
            &[]
        ).await.unwrap();

        // Insert
        db.execute(
            "INSERT INTO users (id, name) VALUES (?1, ?2)",
            &[Value::Text("user1".into()), Value::Text("Alice".into())]
        ).await.unwrap();

        // Query
        let results = db.query(
            "SELECT * FROM users WHERE id = ?1",
            &[Value::Text("user1".into())]
        ).await.unwrap();

        assert_eq!(results.len(), 1);
        assert_eq!(results[0].get::<String>("name").unwrap(), "Alice");
    }

    #[tokio::test]
    async fn test_transactions() {
        let db = create_test_db().await;

        db.execute("CREATE TABLE test (id TEXT PRIMARY KEY)", &[]).await.unwrap();

        // Test rollback
        {
            let mut tx = db.begin_transaction().await.unwrap();
            tx.execute("INSERT INTO test (id) VALUES ('a')", &[]).await.unwrap();
            // tx dropped, should rollback
        }

        let count = db.query("SELECT COUNT(*) as c FROM test", &[]).await.unwrap();
        assert_eq!(count[0].get::<i64>("c").unwrap(), 0);

        // Test commit
        {
            let mut tx = db.begin_transaction().await.unwrap();
            tx.execute("INSERT INTO test (id) VALUES ('b')", &[]).await.unwrap();
            tx.commit().await.unwrap();
        }

        let count = db.query("SELECT COUNT(*) as c FROM test", &[]).await.unwrap();
        assert_eq!(count[0].get::<i64>("c").unwrap(), 1);
    }
}
```

### Test Fixtures

```rust
pub struct TestFixture {
    storage: SqliteStorage,
}

impl TestFixture {
    pub async fn with_schema(schema: &str) -> Result<Self> {
        let storage = SqliteStorage::connect("sqlite::memory:").await?;

        // Parse and apply schema
        let ddl = SqliteSchemaTranslator::translate(schema)?;
        storage.execute_batch(&ddl).await?;

        Ok(Self { storage })
    }

    pub async fn with_seed_data(&self, table: &str, data: Vec<serde_json::Value>) -> Result<()> {
        for record in data {
            let (sql, params) = self.build_insert(table, &record)?;
            self.storage.execute(&sql, &params).await?;
        }
        Ok(())
    }

    pub fn storage(&self) -> &SqliteStorage {
        &self.storage
    }
}

// Usage
#[tokio::test]
async fn test_user_queries() {
    let fixture = TestFixture::with_schema(r#"
        schema app {
            table users {
                id: uuid primary key
                name: text not null
                email: text not null
            }
        }
    "#).await.unwrap();

    fixture.with_seed_data("users", vec![
        json!({ "id": "user-1", "name": "Alice", "email": "alice@example.com" }),
        json!({ "id": "user-2", "name": "Bob", "email": "bob@example.com" }),
    ]).await.unwrap();

    // Run tests...
}
```

## Performance Tuning

### Recommended Pragmas

```rust
pub fn apply_performance_pragmas(conn: &Connection) -> Result<()> {
    // Write-Ahead Logging for better concurrency
    conn.execute("PRAGMA journal_mode = WAL", [])?;

    // Sync less frequently (trade durability for speed)
    conn.execute("PRAGMA synchronous = NORMAL", [])?;

    // Larger cache
    conn.execute("PRAGMA cache_size = -64000", [])?;  // 64MB

    // Memory map the database
    conn.execute("PRAGMA mmap_size = 268435456", [])?;  // 256MB

    // Store temp tables in memory
    conn.execute("PRAGMA temp_store = MEMORY", [])?;

    // Foreign key enforcement
    conn.execute("PRAGMA foreign_keys = ON", [])?;

    // Busy timeout
    conn.execute("PRAGMA busy_timeout = 5000", [])?;

    Ok(())
}
```

### Connection Pool Sizing

```rust
// For SQLite, pool size is less critical due to serialized writes
// but helps with concurrent reads
pub fn recommended_pool_size() -> usize {
    let cpu_count = num_cpus::get();

    // SQLite can handle multiple readers but single writer
    // Pool size should account for this
    cpu_count * 2
}
```

## Limitations

### Compared to PostgreSQL

| Feature | SQLite | PostgreSQL |
|---------|--------|------------|
| Concurrent writes | Limited (WAL) | Excellent |
| Connection limit | Limited by file | Thousands |
| Data size | TB (theoretical) | Unlimited |
| Replication | Limited | Built-in |
| Full-text search | FTS5 (good) | Excellent |
| Vector search | Extension | pgvector |
| JSON operations | Good | Excellent |
| Stored procedures | No | Yes |
| Row-level security | No | Yes |
| Parallel queries | No | Yes |

### When to Use SQLite

✅ **Use SQLite for:**
- Development and testing
- Single-tenant applications
- Edge/IoT deployments
- Small to medium datasets (<100GB)
- Applications with read-heavy workloads
- Prototyping

❌ **Don't use SQLite for:**
- High-write-concurrency workloads
- Multi-tenant SaaS (primary store)
- Applications requiring streaming replication
- Complex analytical queries
- Large-scale production deployments

## CLI Integration

### Commands

```bash
# Initialize SQLite database
icing init --backend=sqlite

# Run migrations
icing migrate --env=local

# Backup database
icing db backup --output=./backup.db

# Export data
icing db export --format=json --output=./export.json

# Reset database
icing db reset --env=local

# Analyze and optimize
icing db analyze
icing db vacuum
```

### Configuration Migration

```bash
# Switch from SQLite to PostgreSQL for production
export ICING_STORAGE_BACKEND=postgres
export ICING_DATABASE_URL=postgresql://user:pass@localhost/db

# Or in icing.toml
[storage]
backend = "postgres"

[storage.postgres]
url = "postgresql://user:pass@localhost/db"
```
