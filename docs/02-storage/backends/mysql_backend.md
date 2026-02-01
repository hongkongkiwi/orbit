# MySQL Backend Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies MySQL as a production storage backend for Icing, providing an alternative to PostgreSQL for organizations with existing MySQL infrastructure.

## Overview

MySQL complements PostgreSQL by providing:

1. **Familiar Ecosystem** - Widely used, extensive tooling
2. **Existing Infrastructure** - Many organizations already run MySQL
3. **Performance** - Excellent read performance, replication
4. **Compatibility** - Drop-in alternatives (MariaDB, Percona)

## Use Cases

| Scenario | Recommended Backend |
|----------|---------------------|
| Existing MySQL infrastructure | MySQL |
| Read-heavy workloads | MySQL |
| Master-slave replication | MySQL |
| Need MariaDB/Percona | MySQL compatible |
| Complex queries/CTEs | PostgreSQL |
| Full ACID compliance | PostgreSQL |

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
│  PostgreSQL   │    │     MySQL       │    │     SQLite      │
│               │    │                 │    │                 │
│ - tokio-pg    │    │ - mysql_async   │    │ - rusqlite      │
│ - Complex SQL │    │ - Read replicas │    │ - File-based    │
│ - CTEs        │    │ - Group commit  │    │ - WAL mode      │
└───────────────┘    └─────────────────┘    └─────────────────┘
```

## MySQL Configuration

### Connection String

```rust
// Standard TCP connection
let storage = MySqlStorage::connect(
    "mysql://user:password@localhost:3306/dbname"
).await?;

// With options
let storage = MySqlStorage::connect(
    "mysql://user:password@localhost/dbname?ssl_mode=REQUIRED&pool_size=10"
).await?;

// Unix socket
let storage = MySqlStorage::connect(
    "mysql://user:password@/dbname?socket=/var/run/mysqld/mysqld.sock"
).await?;
```

### TOML Configuration

```toml
# icing.toml
[storage]
backend = "mysql"

[storage.mysql]
host = "localhost"
port = 3306
user = "icing_user"
password = "${MYSQL_PASSWORD}"  # From env var
database = "icing_db"

# SSL configuration
[storage.mysql.ssl]
mode = "REQUIRED"  # DISABLED, PREFERRED, REQUIRED, VERIFY_CA, VERIFY_IDENTITY
ca_cert = "/path/to/ca.pem"
client_cert = "/path/to/client-cert.pem"
client_key = "/path/to/client-key.pem"

# Connection pool
[storage.mysql.pool]
min_size = 5
max_size = 20
max_lifetime = 1800  # seconds
idle_timeout = 600   # seconds
connection_timeout = 30  # seconds

# Query timeouts
[storage.mysql.timeouts]
query = 30  # seconds
execute = 30  # seconds
```

### Environment Variables

```bash
# Basic configuration
export ICING_STORAGE_BACKEND=mysql
export ICING_MYSQL_HOST=localhost
export ICING_MYSQL_PORT=3306
export ICING_MYSQL_USER=icing_user
export ICING_MYSQL_PASSWORD=secret
export ICING_MYSQL_DATABASE=icing_db

# Or URL format
export ICING_MYSQL_URL="mysql://user:password@localhost/dbname"
```

## Implementation

### MySqlStorage

```rust
// crates/mysql/src/lib.rs
use mysql_async::{Conn, Opts, OptsBuilder, Pool, Transaction as MysqlTransaction};

pub struct MySqlStorage {
    pool: Pool,
    config: MySqlConfig,
}

#[derive(Clone, Debug)]
pub struct MySqlConfig {
    pub host: String,
    pub port: u16,
    pub user: String,
    pub password: String,
    pub database: String,
    pub ssl_mode: SslMode,
    pub pool: PoolConfig,
}

#[derive(Clone, Debug)]
pub struct PoolConfig {
    pub min_size: usize,
    pub max_size: usize,
    pub max_lifetime: Duration,
    pub idle_timeout: Duration,
    pub connection_timeout: Duration,
}

impl MySqlStorage {
    pub async fn connect(url: &str) -> Result<Self> {
        let config = Self::parse_url(url)?;
        Self::connect_with_config(config).await
    }

    pub async fn connect_with_config(config: MySqlConfig) -> Result<Self> {
        let opts = OptsBuilder::default()
            .ip_or_hostname(config.host.clone())
            .tcp_port(config.port)
            .user(Some(config.user.clone()))
            .pass(Some(config.password.clone()))
            .db_name(Some(config.database.clone()))
            .ssl_opts(Self::build_ssl_opts(&config.ssl_mode)?)
            .pool_min(config.pool.min_size as usize)
            .pool_max(config.pool.max_size as usize)
            .conn_ttl(Duration::from_secs(config.pool.max_lifetime as u64))
            .wait_timeout(Some(config.pool.connection_timeout as u32 * 1000));

        let pool = Pool::new(opts);

        // Test connection
        let mut conn = pool.get_conn().await?;
        conn.query_drop("SELECT 1").await?;

        Ok(Self { pool, config })
    }

    fn build_ssl_opts(ssl_mode: &SslMode) -> Result<Option<SslOpts>> {
        match ssl_mode {
            SslMode::Disabled => Ok(None),
            SslMode::Preferred => Ok(Some(SslOpts::default())),
            SslMode::Required => {
                let opts = SslOpts::default()
                    .with_danger_accept_invalid_certs(false);
                Ok(Some(opts))
            }
            SslMode::VerifyCa => {
                let opts = SslOpts::default()
                    .with_danger_accept_invalid_certs(false)
                    .with_danger_skip_domain_validation(true);
                Ok(Some(opts))
            }
            SslMode::VerifyIdentity => {
                let opts = SslOpts::default()
                    .with_danger_accept_invalid_certs(false)
                    .with_danger_skip_domain_validation(false);
                Ok(Some(opts))
            }
        }
    }
}

#[async_trait]
impl Storage for MySqlStorage {
    type Transaction = MySqlTransaction;

    async fn begin_transaction(&self) -> Result<Self::Transaction> {
        let mut conn = self.pool.get_conn().await?;
        conn.start_transaction(TxOpts::default()).await
            .map_err(|e| e.into())
    }

    async fn query(&self, sql: &str, params: &[Value]) -> Result<Vec<Row>> {
        let mut conn = self.pool.get_conn().await?;
        Self::query_internal(&mut conn, sql, params).await
    }

    async fn execute(&self, sql: &str, params: &[Value]) -> Result<u64> {
        let mut conn = self.pool.get_conn().await?;
        let result = conn
            .exec_iter(sql, Self::convert_params(params)?)
            .await?;
        Ok(result.affected_rows())
    }

    fn connection_info(&self) -> ConnectionInfo {
        ConnectionInfo {
            backend: "mysql",
            version: "8.0",
            path: format!("mysql://{}:{}/{}",
                self.config.host,
                self.config.port,
                self.config.database
            ),
        }
    }

    async fn health_check(&self) -> Result<()> {
        self.query("SELECT 1", &[]).await?;
        Ok(())
    }
}
```

### Parameter Conversion

```rust
impl MySqlStorage {
    fn convert_params(params: &[Value]) -> Result<Vec<MySqlValue>> {
        params
            .iter()
            .map(|p| match p {
                Value::Null => Ok(MySqlValue::NULL),
                Value::Bool(b) => Ok(MySqlValue::Int(*b as i64)),
                Value::Int64(i) => Ok(MySqlValue::Int(*i)),
                Value::Float64(f) => Ok(MySqlValue::Float(*f)),
                Value::Text(s) => Ok(MySqlValue::Bytes(s.clone().into_bytes())),
                Value::Bytes(b) => Ok(MySqlValue::Bytes(b.clone())),
                Value::Timestamp(ts) => {
                    let dt = DateTime::from_timestamp_millis(*ts)
                        .ok_or("Invalid timestamp")?;
                    Ok(MySqlValue::DateTime(dt.naive_utc()))
                }
                Value::Json(j) => Ok(MySqlValue::Bytes(j.to_string().into_bytes())),
            })
            .collect()
    }

    fn convert_row(row: mysql_async::Row) -> Result<Row> {
        let mut result = Row::new();

        for (i, column) in row.columns().iter().enumerate() {
            let name = column.name_str().to_string();
            let value: Value = match row.get_opt::<MySqlValue, _>(i) {
                Some(Ok(MySqlValue::NULL)) => Value::Null,
                Some(Ok(MySqlValue::Int(i))) => Value::Int64(i),
                Some(Ok(MySqlValue::UInt(u))) => Value::Int64(u as i64),
                Some(Ok(MySqlValue::Float(f))) => Value::Float64(f),
                Some(Ok(MySqlValue::Double(d))) => Value::Float64(d),
                Some(Ok(MySqlValue::Bytes(b))) => {
                    // Try to parse as UTF-8 string
                    match String::from_utf8(b.clone()) {
                        Ok(s) => Value::Text(s),
                        Err(_) => Value::Bytes(b),
                    }
                }
                Some(Ok(MySqlValue::DateTime(dt))) => {
                    Value::Timestamp(dt.timestamp_millis())
                }
                _ => Value::Null,
            };
            result.insert(name, value);
        }

        Ok(result)
    }
}
```

## Schema Translation

### Type Mapping

| Icing Type | MySQL Type | Notes |
|------------|------------|-------|
| `uuid` | `CHAR(36)` | Stored as string |
| `text` | `VARCHAR(255)` / `TEXT` | With length limit |
| `int64` | `BIGINT` | Native type |
| `float64` | `DOUBLE` | Native type |
| `bool` | `BOOLEAN` / `TINYINT(1)` | Stored as 0/1 |
| `timestamp` | `DATETIME(3)` | Millisecond precision |
| `bytes` | `BLOB` | Binary data |
| `json` | `JSON` | MySQL 5.7+ |
| `array<T>` | `JSON` | Stored as JSON array |
| `vector` | `BLOB` / `JSON` | Binary or JSON array |

### DDL Generation

```rust
// crates/mysql/src/schema.rs

pub struct MySqlSchemaTranslator;

impl SchemaTranslator for MySqlSchemaTranslator {
    fn translate_table(&self, table: &TableDef) -> String {
        let columns = table.columns.iter()
            .map(|col| self.translate_column(col))
            .collect::<Vec<_>>()
            .join(", ");

        let constraints = self.translate_constraints(table);

        format!(
            "CREATE TABLE IF NOT EXISTS {} ({}, {}) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4",
            table.name,
            columns,
            constraints
        )
    }

    fn translate_column(&self, col: &ColumnDef) -> String {
        let mysql_type = match col.data_type {
            DataType::Uuid => "CHAR(36)".to_string(),
            DataType::Text => {
                if let Some(max_len) = col.max_length {
                    format!("VARCHAR({})", max_len)
                } else {
                    "TEXT".to_string()
                }
            }
            DataType::Int64 => "BIGINT".to_string(),
            DataType::Float64 => "DOUBLE".to_string(),
            DataType::Bool => "BOOLEAN".to_string(),
            DataType::Timestamp => "DATETIME(3)".to_string(),
            DataType::Bytes => {
                if let Some(max_len) = col.max_length {
                    format!("VARBINARY({})", max_len)
                } else {
                    "BLOB".to_string()
                }
            }
            DataType::Json => "JSON".to_string(),
            DataType::Vector(dim) => format!("JSON"), // Store as JSON array
        };

        let nullable = if col.nullable { "" } else { "NOT NULL" };
        let default = col.default.as_ref()
            .map(|d| format!("DEFAULT {}", d))
            .unwrap_or_default();

        let auto_increment = if col.auto_increment {
            "AUTO_INCREMENT"
        } else {
            ""
        };

        format!(
            "{} {} {} {} {}",
            col.name,
            mysql_type,
            nullable,
            default,
            auto_increment
        )
    }

    fn translate_index(&self, index: &IndexDef) -> String {
        let index_type = if index.unique {
            "UNIQUE INDEX"
        } else {
            "INDEX"
        };

        let columns = index.columns.join(", ");

        format!(
            "CREATE {} {} ON {} ({})",
            index_type,
            index.name,
            index.table,
            columns
        )
    }

    fn translate_constraints(&self, table: &TableDef) -> String {
        let mut constraints = vec![];

        // Primary key
        if let Some(pk) = &table.primary_key {
            constraints.push(format!("PRIMARY KEY ({})", pk.join(", ")));
        }

        // Foreign keys
        for fk in &table.foreign_keys {
            constraints.push(format!(
                "CONSTRAINT {} FOREIGN KEY ({}) REFERENCES {}({}) ON DELETE {} ON UPDATE {}",
                fk.name,
                fk.column,
                fk.referenced_table,
                fk.referenced_column,
                fk.on_delete.as_deref().unwrap_or("RESTRICT"),
                fk.on_update.as_deref().unwrap_or("RESTRICT")
            ));
        }

        constraints.join(", ")
    }
}
```

## Transactions

### ACID Compliance

MySQL with InnoDB provides full ACID compliance:

```rust
// crates/mysql/src/transaction.rs

pub struct MySqlTransaction {
    tx: mysql_async::Transaction<'static>,
    committed: bool,
}

#[async_trait]
impl Transaction for MySqlTransaction {
    async fn commit(mut self) -> Result<()> {
        self.tx.commit().await?;
        self.committed = true;
        Ok(())
    }

    async fn rollback(mut self) -> Result<()> {
        if !self.committed {
            self.tx.rollback().await?;
        }
        Ok(())
    }

    async fn query(&mut self, sql: &str, params: &[Value]) -> Result<Vec<Row>> {
        let result = self.tx
            .exec_iter(sql, Self::convert_params(params)?)
            .await?;

        let rows: Vec<Row> = result
            .collect_and_drop::<mysql_async::Row>()
            .await?
            .into_iter()
            .map(Self::convert_row)
            .collect::<Result<Vec<_>>>()?;

        Ok(rows)
    }

    async fn execute(&mut self, sql: &str, params: &[Value]) -> Result<u64> {
        let result = self.tx
            .exec_iter(sql, Self::convert_params(params)?)
            .await?;
        Ok(result.affected_rows())
    }
}

// Auto-rollback on drop
impl Drop for MySqlTransaction {
    fn drop(&mut self) {
        if !self.committed && !std::thread::panicking() {
            // MySQL doesn't have async drop, so we can't rollback here
            // Log a warning instead
            log::warn!("MySQL transaction dropped without commit/rollback");
        }
    }
}
```

### Transaction Isolation Levels

```rust
#[derive(Clone, Copy, Debug)]
pub enum IsolationLevel {
    ReadUncommitted,
    ReadCommitted,
    RepeatableRead,  // MySQL default
    Serializable,
}

impl MySqlStorage {
    pub async fn begin_transaction_with_isolation(
        &self,
        isolation: IsolationLevel,
    ) -> Result<MySqlTransaction> {
        let mut conn = self.pool.get_conn().await?;

        let isolation_sql = match isolation {
            IsolationLevel::ReadUncommitted => "READ UNCOMMITTED",
            IsolationLevel::ReadCommitted => "READ COMMITTED",
            IsolationLevel::RepeatableRead => "REPEATABLE READ",
            IsolationLevel::Serializable => "SERIALIZABLE",
        };

        conn.query_drop(format!(
            "SET SESSION TRANSACTION ISOLATION LEVEL {}",
            isolation_sql
        )).await?;

        let tx = conn.start_transaction(TxOpts::default()).await?;

        Ok(MySqlTransaction {
            tx,
            committed: false,
        })
    }
}
```

## Migrations

### Migration Runner

```rust
// crates/mysql/src/migrations.rs

pub struct MySqlMigrationRunner {
    pool: Pool,
}

impl MigrationRunner for MySqlMigrationRunner {
    async fn initialize_migrations_table(&self) -> Result<()> {
        let mut conn = self.pool.get_conn().await?;

        conn.query_drop(r#"
            CREATE TABLE IF NOT EXISTS __icing_migrations (
                id INT AUTO_INCREMENT PRIMARY KEY,
                version INT NOT NULL UNIQUE,
                name VARCHAR(255) NOT NULL,
                applied_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
                checksum VARCHAR(64) NOT NULL,
                execution_time_ms INT,
                INDEX idx_version (version)
            ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4
        "#).await?;

        Ok(())
    }

    async fn get_applied_migrations(&self) -> Result<Vec<MigrationRecord>> {
        let mut conn = self.pool.get_conn().await?;

        let records: Vec<MigrationRecord> = conn
            .query_map(
                "SELECT version, name, applied_at, checksum FROM __icing_migrations ORDER BY version",
                |(version, name, applied_at, checksum)| MigrationRecord {
                    version,
                    name,
                    applied_at,
                    checksum,
                },
            )
            .await?;

        Ok(records)
    }

    async fn apply_migration(&self, migration: &Migration) -> Result<()> {
        let start = Instant::now();

        // Execute migration in transaction
        let mut conn = self.pool.get_conn().await?;
        let mut tx = conn.start_transaction(TxOpts::default()).await?;

        // Split migration into statements and execute
        for statement in migration.sql.split(';').filter(|s| !s.trim().is_empty()) {
            tx.query_drop(statement).await?;
        }

        // Record migration
        tx.exec_drop(
            "INSERT INTO __icing_migrations (version, name, checksum, execution_time_ms)
             VALUES (?, ?, ?, ?)",
            params!(
                migration.version,
                &migration.name,
                migration.checksum(),
                start.elapsed().as_millis() as i32
            ),
        ).await?;

        tx.commit().await?;

        Ok(())
    }

    async fn rollback_migration(&self, migration: &Migration) -> Result<()> {
        if let Some(down_sql) = &migration.down_sql {
            let mut conn = self.pool.get_conn().await?;
            let mut tx = conn.start_transaction(TxOpts::default()).await?;

            // Execute rollback
            for statement in down_sql.split(';').filter(|s| !s.trim().is_empty()) {
                tx.query_drop(statement).await?;
            }

            // Remove migration record
            tx.exec_drop(
                "DELETE FROM __icing_migrations WHERE version = ?",
                params!(migration.version),
            ).await?;

            tx.commit().await?;
        }

        Ok(())
    }
}
```

## Replication

### Read Replica Support

```rust
// crates/mysql/src/replication.rs

pub struct MySqlReplicationManager {
    /// Primary (write) pool
    primary: Pool,

    /// Replica (read) pools
    replicas: Vec<Pool>,

    /// Round-robin counter for load balancing
    replica_counter: AtomicUsize,
}

impl MySqlReplicationManager {
    pub fn new(primary_url: &str, replica_urls: &[String]) -> Result<Self> {
        let primary = Pool::new(Opts::from_url(primary_url)?);

        let replicas: Result<Vec<Pool>> = replica_urls
            .iter()
            .map(|url| Ok(Pool::new(Opts::from_url(url)?)))
            .collect();

        Ok(Self {
            primary,
            replicas: replicas?,
            replica_counter: AtomicUsize::new(0),
        })
    }

    /// Get connection for writes (primary)
    pub async fn get_write_conn(&self) -> Result<Conn> {
        Ok(self.primary.get_conn().await?)
    }

    /// Get connection for reads (replica with load balancing)
    pub async fn get_read_conn(&self) -> Result<Conn> {
        if self.replicas.is_empty() {
            // No replicas, use primary
            return self.get_write_conn().await;
        }

        // Round-robin selection
        let idx = self.replica_counter.fetch_add(1, Ordering::SeqCst)
            % self.replicas.len();

        Ok(self.replicas[idx].get_conn().await?)
    }
}

#[async_trait]
impl Storage for MySqlReplicationManager {
    type Transaction = MySqlTransaction;

    async fn query(&self, sql: &str, params: &[Value]) -> Result<Vec<Row>> {
        // Queries go to replicas
        let mut conn = self.get_read_conn().await?;
        MySqlStorage::query_internal(&mut conn, sql, params).await
    }

    async fn execute(&self, sql: &str, params: &[Value]) -> Result<u64> {
        // Writes go to primary
        let mut conn = self.get_write_conn().await?;
        MySqlStorage::execute_internal(&mut conn, sql, params).await
    }

    async fn begin_transaction(&self) -> Result<Self::Transaction> {
        // Transactions always on primary
        let mut conn = self.get_write_conn().await?;
        let tx = conn.start_transaction(TxOpts::default()).await?;
        Ok(MySqlTransaction { tx, committed: false })
    }
}
```

## Search Indexes

### Full-Text Search with MySQL

```rust
// crates/mysql/src/search.rs

pub struct MySqlSearchIndex {
    pool: Pool,
    table: String,
    column: String,
}

impl MySqlSearchIndex {
    pub async fn create(&self) -> Result<()> {
        let mut conn = self.pool.get_conn().await?;

        // MySQL full-text index
        conn.query_drop(format!(
            "ALTER TABLE {} ADD FULLTEXT INDEX idx_{}_ft ({})",
            self.table,
            self.column,
            self.column
        )).await?;

        Ok(())
    }

    pub async fn search(
        &self,
        query: &str,
        limit: usize,
    ) -> Result<Vec<SearchResult>> {
        let mut conn = self.pool.get_conn().await?;

        // Use MATCH AGAINST for full-text search
        let results: Vec<SearchResult> = conn
            .exec_map(
                format!(
                    "SELECT id, {}, MATCH({}) AGAINST(? IN BOOLEAN MODE) as relevance
                     FROM {}
                     WHERE MATCH({}) AGAINST(? IN BOOLEAN MODE)
                     ORDER BY relevance DESC
                     LIMIT {}",
                    self.column,
                    self.column,
                    self.table,
                    self.column,
                    limit
                ),
                params!(query, query),
                |(id, content, relevance)| SearchResult {
                    doc_id: DocumentId::parse(id),
                    score: relevance,
                    content,
                },
            )
            .await?;

        Ok(results)
    }
}
```

## Testing

### MySQL Test Container

```rust
#[cfg(test)]
mod tests {
    use testcontainers::clients::Cli;
    use testcontainers::images::mysql::Mysql;
    use testcontainers::Container;

    struct MySqlTestContainer {
        container: Container<'static, Mysql>,
        storage: MySqlStorage,
    }

    impl MySqlTestContainer {
        async fn new() -> Result<Self> {
            let docker = Cli::default();
            let container = docker.run(Mysql::default());

            let port = container.get_host_port_ipv4(3306);
            let url = format!(
                "mysql://root@127.0.0.1:{}/test",
                port
            );

            // Wait for MySQL to be ready
            tokio::time::sleep(Duration::from_secs(5)).await;

            let storage = MySqlStorage::connect(&url).await?;

            Ok(Self {
                container,
                storage,
            })
        }
    }

    #[tokio::test]
    async fn test_insert_and_query() {
        let test_db = MySqlTestContainer::new().await.unwrap();

        // Create table
        test_db.storage.execute(
            "CREATE TABLE users (id CHAR(36) PRIMARY KEY, name VARCHAR(255))",
            &[]
        ).await.unwrap();

        // Insert
        test_db.storage.execute(
            "INSERT INTO users (id, name) VALUES (?, ?)",
            &[Value::Text("user1".into()), Value::Text("Alice".into())]
        ).await.unwrap();

        // Query
        let results = test_db.storage.query(
            "SELECT * FROM users WHERE id = ?",
            &[Value::Text("user1".into())]
        ).await.unwrap();

        assert_eq!(results.len(), 1);
        assert_eq!(results[0].get::<String>("name").unwrap(), "Alice");
    }
}
```

## Performance Tuning

### Connection Pool Settings

```rust
pub fn optimized_pool_config() -> PoolConfig {
    PoolConfig {
        // Start with small pool, grow as needed
        min_size: 5,

        // Max connections based on workload
        // Formula: (core_count * 2) + effective_spindle_count
        max_size: 20,

        // Recycle connections periodically
        max_lifetime: Duration::from_secs(1800),

        // Close idle connections
        idle_timeout: Duration::from_secs(600),

        // Fail fast if pool is exhausted
        connection_timeout: Duration::from_secs(30),
    }
}
```

### Query Optimization

```rust
// Enable query cache (MySQL 5.7, removed in 8.0)
pub async fn enable_query_cache(conn: &mut Conn) -> Result<()> {
    conn.query_drop("SET GLOBAL query_cache_type = ON").await?;
    conn.query_drop("SET GLOBAL query_cache_size = 67108864").await?; // 64MB
    Ok(())
}

// Prepare statements for repeated queries
pub struct PreparedStatementCache {
    cache: LruCache<String, Stmt>,
}

impl PreparedStatementCache {
    pub async fn prepare(&mut self, conn: &mut Conn, sql: &str) -> Result<Stmt> {
        if let Some(stmt) = self.cache.get(sql) {
            return Ok(stmt.clone());
        }

        let stmt = conn.prepare(sql).await?;
        self.cache.put(sql.to_string(), stmt.clone());

        Ok(stmt)
    }
}
```

## CLI Integration

```bash
# Initialize MySQL database
icing init --backend=mysql

# Create database and user
mysql -u root -p -e "CREATE DATABASE icing_db;"
mysql -u root -p -e "CREATE USER 'icing_user'@'%' IDENTIFIED BY 'password';"
mysql -u root -p -e "GRANT ALL PRIVILEGES ON icing_db.* TO 'icing_user'@'%';"

# Run migrations
icing migrate --env=production

# Backup database
mysqldump -u icing_user -p icing_db > backup.sql

# Restore database
mysql -u icing_user -p icing_db < backup.sql

# Analyze and optimize
icing db analyze
icing db optimize
```

## When to Use MySQL

✅ **Use MySQL for:**
- Existing MySQL infrastructure
- Read-heavy workloads with replication
- Master-slave setups
- MariaDB/Percona compatibility needs
- Simple queries without complex CTEs
- Applications requiring query cache (5.7)

❌ **Don't use MySQL for:**
- Complex analytical queries
- Recursive CTEs
- Advanced JSON operations
- Strict ACID requirements with complex transactions
- Full-text search with advanced ranking

## MySQL vs PostgreSQL Comparison

| Feature | MySQL | PostgreSQL |
|---------|-------|------------|
| **License** | GPL/Commercial | PostgreSQL License |
| **Replication** | Built-in, async | Streaming, logical |
| **CTEs** | Limited | Full support |
| **JSON** | Basic JSON functions | Advanced JSONB |
| **Full-text search** | Basic MATCH | Advanced with ranking |
| **Window functions** | Limited | Extensive |
| **Extensions** | Few | Rich ecosystem |
| **Concurrency** | MVCC with gap locks | MVCC |
| **GIS** | Basic | PostGIS |
| **Performance** | Fast reads | Balanced |
