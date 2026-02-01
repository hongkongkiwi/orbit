# PostgreSQL Backend Specification

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** storage_interface.md

This document specifies the PostgreSQL storage backend implementation, including connection pooling, query translation, JSONB storage, and LISTEN/NOTIFY for real-time subscriptions.

## Overview

PostgreSQL is the primary supported storage backend for production deployments. It provides:

- Full ACID transactions with configurable isolation levels
- JSONB for flexible document storage with indexing
- LISTEN/NOTIFY for real-time change notifications
- Robust connection pooling via deadpool
- Advanced query capabilities (CTEs, window functions, etc.)

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Storage Interface                        │
│                     (trait Storage)                         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 PostgresStorage                             │
├─────────────────────────────────────────────────────────────┤
│  Connection Pool    Query Translator    Notify Listener     │
│  (deadpool)         (Filter → SQL)      (LISTEN/NOTIFY)     │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     PostgreSQL                              │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────┐    │
│  │  Users  │  │ Orders  │  │ Products│  │ _subscriptions│   │
│  │ (JSONB) │  │ (JSONB) │  │ (JSONB) │  │ (metadata)  │    │
│  └─────────┘  └─────────┘  └─────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

## Connection Pooling

### Pool Configuration

```rust
pub struct PostgresPoolConfig {
    /// Connection string
    pub connection_string: String,
    /// Minimum connections
    pub min_connections: usize,
    /// Maximum connections
    pub max_connections: usize,
    /// Connection timeout
    pub connection_timeout: Duration,
    /// Maximum connection lifetime
    pub max_lifetime: Duration,
    /// Idle timeout
    pub idle_timeout: Duration,
    /// Statement cache size per connection
    pub statement_cache_capacity: usize,
}

impl Default for PostgresPoolConfig {
    fn default() -> Self {
        Self {
            connection_string: String::new(),
            min_connections: 2,
            max_connections: 100,
            connection_timeout: Duration::from_secs(30),
            max_lifetime: Duration::from_secs(30 * 60),
            idle_timeout: Duration::from_secs(10 * 60),
            statement_cache_capacity: 256,
        }
    }
}
```

### Pool Implementation

```rust
use deadpool_postgres::{Config, Manager, ManagerConfig, Pool, RecyclingMethod};
use tokio_postgres::NoTls;

pub struct PostgresStorage {
    pool: Pool,
    config: PostgresConfig,
    notify_listener: Option<NotifyListener>,
}

impl PostgresStorage {
    pub async fn new(config: PostgresConfig) -> Result<Self, StorageError> {
        let pg_config = config.connection_string.parse()
            .map_err(|e| StorageError::ConnectionError(e.to_string()))?;

        let manager_config = ManagerConfig {
            recycling_method: RecyclingMethod::Verified,
        };

        let manager = Manager::from_config(pg_config, NoTls, manager_config);
        let pool = Pool::builder(manager)
            .max_size(config.pool.max_connections)
            .build()
            .map_err(|e| StorageError::ConnectionError(e.to_string()))?;

        // Verify connectivity
        let _ = pool.get().await
            .map_err(|e| StorageError::ConnectionError(e.to_string()))?;

        let mut storage = Self {
            pool,
            config,
            notify_listener: None,
        };

        // Start LISTEN/NOTIFY listener if enabled
        if config.enable_notifications {
            storage.start_notify_listener().await?;
        }

        Ok(storage)
    }

    async fn get_conn(&self) -> Result<deadpool_postgres::Client, StorageError> {
        self.pool.get().await
            .map_err(|e| StorageError::PoolExhausted)
    }
}
```

## Schema Design

### Table Structure

```sql
-- Main document tables use JSONB for flexibility
CREATE TABLE IF NOT EXISTS {table_name} (
    id TEXT PRIMARY KEY,
    data JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    version INTEGER NOT NULL DEFAULT 1
);

-- Internal table for subscription notifications
CREATE TABLE IF NOT EXISTS _subscriptions (
    id SERIAL PRIMARY KEY,
    channel TEXT NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_subscriptions_channel ON _subscriptions(channel);
CREATE INDEX idx_subscriptions_created ON _subscriptions(created_at);

-- Function to emit notifications
CREATE OR REPLACE FUNCTION notify_change()
RETURNS TRIGGER AS $$
BEGIN
    PERFORM pg_notify(
        TG_TABLE_NAME,
        json_build_object(
            'op', TG_OP,
            'id', COALESCE(NEW.id, OLD.id),
            'data', CASE WHEN TG_OP = 'DELETE' THEN OLD.data ELSE NEW.data END
        )::text
    );
    RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;
```

### Index Management

```rust
pub struct IndexManager {
    pool: Pool,
}

impl IndexManager {
    /// Create a B-tree index on a JSONB field
    pub async fn create_btree_index(
        &self,
        table: &str,
        field: &str,
    ) -> Result<(), StorageError> {
        let index_name = format!("idx_{}_{}", table, field.replace('.', "_"));
        let sql = format!(
            "CREATE INDEX IF NOT EXISTS {} ON {} USING BTREE ((data->>{}))",
            index_name, table, field
        );

        let client = self.pool.get().await?;
        client.execute(&sql, &[]).await?;

        Ok(())
    }

    /// Create a GIN index for JSONB containment queries
    pub async fn create_gin_index(
        &self,
        table: &str,
    ) -> Result<(), StorageError> {
        let index_name = format!("idx_{}_gin", table);
        let sql = format!(
            "CREATE INDEX IF NOT EXISTS {} ON {} USING GIN (data)",
            index_name, table
        );

        let client = self.pool.get().await?;
        client.execute(&sql, &[]).await?;

        Ok(())
    }

    /// Create a composite index on multiple fields
    pub async fn create_composite_index(
        &self,
        table: &str,
        fields: &[&str],
    ) -> Result<(), StorageError> {
        let field_names: Vec<String> = fields
            .iter()
            .map(|f| format!("(data->>'{}')", f))
            .collect();

        let index_name = format!(
            "idx_{}_{}",
            table,
            fields.join("_").replace('.', "_")
        );

        let sql = format!(
            "CREATE INDEX IF NOT EXISTS {} ON {} USING BTREE ({})",
            index_name,
            table,
            field_names.join(", ")
        );

        let client = self.pool.get().await?;
        client.execute(&sql, &[]).await?;

        Ok(())
    }
}
```

## Query Translation

### Filter to SQL

```rust
pub struct FilterTranslator;

impl FilterTranslator {
    pub fn translate(filter: &Filter, param_offset: usize) -> (String, Vec<Value>) {
        let mut params = Vec::new();
        let sql = Self::translate_filter(filter, &mut params, param_offset);
        (sql, params)
    }

    fn translate_filter(
        filter: &Filter,
        params: &mut Vec<Value>,
        offset: usize,
    ) -> String {
        match filter {
            Filter::Eq { field, value } => {
                params.push(value.clone());
                format!("(data->>'{}') = ${}", field, offset + params.len())
            }
            Filter::Ne { field, value } => {
                params.push(value.clone());
                format!("(data->>'{}') != ${}", field, offset + params.len())
            }
            Filter::Lt { field, value } => {
                params.push(value.clone());
                format!("(data->>'{}') < ${}", field, offset + params.len())
            }
            Filter::Lte { field, value } => {
                params.push(value.clone());
                format!("(data->>'{}') <= ${}", field, offset + params.len())
            }
            Filter::Gt { field, value } => {
                params.push(value.clone());
                format!("(data->>'{}') > ${}", field, offset + params.len())
            }
            Filter::Gte { field, value } => {
                params.push(value.clone());
                format!("(data->>'{}') >= ${}", field, offset + params.len())
            }
            Filter::In { field, values } => {
                let placeholders: Vec<String> = values
                    .iter()
                    .map(|v| {
                        params.push(v.clone());
                        format!("${}", offset + params.len())
                    })
                    .collect();
                format!(
                    "(data->>'{}') IN ({})",
                    field,
                    placeholders.join(", ")
                )
            }
            Filter::And(filters) => {
                let parts: Vec<String> = filters
                    .iter()
                    .map(|f| Self::translate_filter(f, params, offset))
                    .collect();
                format!("({})", parts.join(" AND "))
            }
            Filter::Or(filters) => {
                let parts: Vec<String> = filters
                    .iter()
                    .map(|f| Self::translate_filter(f, params, offset))
                    .collect();
                format!("({})", parts.join(" OR "))
            }
            Filter::Not(filter) => {
                let inner = Self::translate_filter(filter, params, offset);
                format!("(NOT {})", inner)
            }
        }
    }
}
```

### Order By Translation

```rust
pub struct OrderTranslator;

impl OrderTranslator {
    pub fn translate(clauses: &[OrderClause]) -> String {
        if clauses.is_empty() {
            return String::new();
        }

        let parts: Vec<String> = clauses
            .iter()
            .map(|c| {
                let dir = match c.direction {
                    OrderDirection::Asc => "ASC",
                    OrderDirection::Desc => "DESC",
                };
                format!("(data->>'{}') {}", c.field, dir)
            })
            .collect();

        format!("ORDER BY {}", parts.join(", "))
    }
}
```

## Query Operations

### Implementation

```rust
#[async_trait]
impl Storage for PostgresStorage {
    async fn query(&self, request: QueryRequest) -> Result<QueryResult, StorageError> {
        let client = self.get_conn().await?;

        // Build query
        let mut params: Vec<Value> = Vec::new();
        let mut sql = format!("SELECT id, data FROM {}", request.table);

        // WHERE clause
        if let Some(filter) = &request.filter {
            let (filter_sql, filter_params) = FilterTranslator::translate(filter, 0);
            sql.push_str(" WHERE ");
            sql.push_str(&filter_sql);
            params.extend(filter_params);
        }

        // ORDER BY
        let order_sql = OrderTranslator::translate(&request.order_by);
        if !order_sql.is_empty() {
            sql.push(' ');
            sql.push_str(&order_sql);
        }

        // LIMIT and OFFSET
        if let Some(limit) = request.limit {
            sql.push_str(&format!(" LIMIT {}", limit));
        }
        if let Some(offset) = request.offset {
            sql.push_str(&format!(" OFFSET {}", offset));
        }

        // Execute
        let rows = client.query(&sql, &[]).await?;

        let results: Vec<Row> = rows
            .iter()
            .map(|row| Row {
                id: row.get(0),
                data: row.get::<_, serde_json::Value>(1)
                    .as_object()
                    .map(|o| o.iter().map(|(k, v)| (k.clone(), v.clone().into())).collect())
                    .unwrap_or_default(),
            })
            .collect();

        Ok(QueryResult {
            rows: results,
            columns: vec![], // Would be populated from schema
            total_count: None,
        })
    }

    async fn get(&self, table: &str, id: &str) -> Result<Option<Row>, StorageError> {
        let client = self.get_conn().await?;

        let sql = format!("SELECT id, data FROM {} WHERE id = $1", table);
        let row = client.query_opt(&sql, &[&id]).await?;

        Ok(row.map(|r| Row {
            id: r.get(0),
            data: r.get::<_, serde_json::Value>(1)
                .as_object()
                .map(|o| o.iter().map(|(k, v)| (k.clone(), v.clone().into())).collect())
                .unwrap_or_default(),
        }))
    }

    async fn insert(&self, request: InsertRequest) -> Result<InsertResult, StorageError> {
        let client = self.get_conn().await?;

        let id = if request.generate_id {
            Uuid::new_v4().to_string()
        } else {
            request.values.get("id")
                .and_then(|v| v.as_str().map(|s| s.to_string()))
                .ok_or(StorageError::ConstraintViolation("id required".into()))?
        };

        let data: serde_json::Value = request.values.into();

        let sql = format!(
            "INSERT INTO {} (id, data, created_at, updated_at) VALUES ($1, $2, NOW(), NOW()) RETURNING created_at",
            request.table
        );

        let row = client.query_one(&sql, &[&id, &data]).await
            .map_err(|e| match e {
                tokio_postgres::Error::Db(db_err) if db_err.code() == &SqlState::UNIQUE_VIOLATION => {
                    StorageError::UniqueViolation {
                        table: request.table,
                        column: "id".into(),
                    }
                }
                _ => StorageError::QueryError(e.to_string()),
            })?;

        let created_at: chrono::DateTime<chrono::Utc> = row.get(0);

        Ok(InsertResult {
            id,
            created_at: created_at.into(),
        })
    }

    async fn update(&self, request: UpdateRequest) -> Result<UpdateResult, StorageError> {
        let client = self.get_conn().await?;

        // Get existing row for optimistic locking
        let existing = self.get(&request.table, &request.id).await?;
        if existing.is_none() {
            return Err(StorageError::NotFound);
        }

        let existing_data = existing.unwrap().data;
        let previous_version: u64 = existing_data
            .get("_version")
            .and_then(|v| v.as_u64())
            .unwrap_or(1);

        // Merge or replace
        let new_data: serde_json::Value = if request.patch {
            let mut merged = existing_data.clone();
            for (k, v) in request.values {
                merged.insert(k, v);
            }
            merged.into()
        } else {
            request.values.into()
        };

        let sql = format!(
            "UPDATE {} SET data = $1, version = version + 1, updated_at = NOW() WHERE id = $2 RETURNING updated_at, version",
            request.table
        );

        let row = client.query_one(&sql, &[&new_data, &request.id]).await
            .map_err(|e| StorageError::QueryError(e.to_string()))?;

        let updated_at: chrono::DateTime<chrono::Utc> = row.get(0);
        let new_version: i32 = row.get(1);

        Ok(UpdateResult {
            id: request.id,
            updated_at: updated_at.into(),
            previous_version: Some(previous_version),
        })
    }

    async fn delete(&self, table: &str, id: &str) -> Result<bool, StorageError> {
        let client = self.get_conn().await?;

        let sql = format!("DELETE FROM {} WHERE id = $1", table);
        let result = client.execute(&sql, &[&id]).await?;

        Ok(result > 0)
    }
}
```

## Transaction Support

```rust
pub struct PostgresTransaction {
    client: deadpool_postgres::Object,
    transaction: Option<tokio_postgres::Transaction<'static>>,
    isolation_level: IsolationLevel,
}

#[async_trait]
impl Transaction for PostgresTransaction {
    async fn query(&self, request: QueryRequest) -> Result<QueryResult, StorageError> {
        // Same as PostgresStorage::query but uses transaction client
        todo!()
    }

    async fn commit(mut self: Box<Self>) -> Result<(), StorageError> {
        if let Some(tx) = self.transaction.take() {
            tx.commit().await?;
        }
        Ok(())
    }

    async fn rollback(mut self: Box<Self>) -> Result<(), StorageError> {
        if let Some(tx) = self.transaction.take() {
            tx.rollback().await?;
        }
        Ok(())
    }
}

impl PostgresStorage {
    async fn begin_transaction(
        &self,
        config: TransactionConfig,
    ) -> Result<Box<dyn Transaction>, StorageError> {
        let client = self.get_conn().await?;

        let isolation_sql = match config.isolation_level {
            IsolationLevel::ReadUncommitted => "READ UNCOMMITTED",
            IsolationLevel::ReadCommitted => "READ COMMITTED",
            IsolationLevel::RepeatableRead => "REPEATABLE READ",
            IsolationLevel::Snapshot => "REPEATABLE READ", // PostgreSQL doesn't have Snapshot
            IsolationLevel::Serializable => "SERIALIZABLE",
        };

        let tx = client
            .build_transaction()
            .isolation_level(isolation_sql.parse().unwrap())
            .read_only(config.read_only)
            .start()
            .await?;

        Ok(Box::new(PostgresTransaction {
            client,
            transaction: Some(tx),
            isolation_level: config.isolation_level,
        }))
    }
}
```

## LISTEN/NOTIFY for Real-time

```rust
pub struct NotifyListener {
    config: tokio_postgres::Config,
    channels: Vec<String>,
    sender: mpsc::Sender<ChangeNotification>,
}

impl NotifyListener {
    pub async fn start(
        config: tokio_postgres::Config,
        channels: Vec<String>,
    ) -> Result<mpsc::Receiver<ChangeNotification>, StorageError> {
        let (tx, rx) = mpsc::channel(1000);

        let (client, mut connection) = config.connect(NoTls).await?;

        // Spawn connection handler
        tokio::spawn(async move {
            if let Err(e) = connection.await {
                eprintln!("LISTEN connection error: {}", e);
            }
        });

        // Subscribe to channels
        for channel in &channels {
            client.execute(&format!("LISTEN {}", channel), &[]).await?;
        }

        // Spawn listener task
        tokio::spawn(async move {
            let notifications = client.notifications();
            let mut stream = notifications;

            while let Some(notification) = stream.next().await {
                let payload: ChangeNotification = match serde_json::from_str(&notification.payload) {
                    Ok(p) => p,
                    Err(e) => {
                        eprintln!("Failed to parse notification: {}", e);
                        continue;
                    }
                };

                if tx.send(payload).await.is_err() {
                    break;
                }
            }
        });

        Ok(rx)
    }
}

#[derive(Debug, Clone, Deserialize)]
pub struct ChangeNotification {
    pub op: String,      // INSERT, UPDATE, DELETE
    pub id: String,
    pub data: serde_json::Value,
}
```

## Performance Optimizations

### Prepared Statement Caching

```rust
pub struct PreparedStatementCache {
    cache: Arc<RwLock<HashMap<String, Statement>>>,
    max_size: usize,
}

impl PreparedStatementCache {
    pub async fn prepare(
        &self,
        client: &Client,
        sql: &str,
    ) -> Result<Statement, tokio_postgres::Error> {
        // Check cache
        {
            let cache = self.cache.read().await;
            if let Some(stmt) = cache.get(sql) {
                return Ok(stmt.clone());
            }
        }

        // Prepare new statement
        let stmt = client.prepare(sql).await?;

        // Cache it
        {
            let mut cache = self.cache.write().await;
            if cache.len() >= self.max_size {
                // Simple LRU: clear half the cache
                let keys: Vec<String> = cache.keys().take(cache.len() / 2).cloned().collect();
                for k in keys {
                    cache.remove(&k);
                }
            }
            cache.insert(sql.to_string(), stmt.clone());
        }

        Ok(stmt)
    }
}
```

### Batch Operations

```rust
impl PostgresStorage {
    pub async fn batch_insert(
        &self,
        table: &str,
        rows: Vec<HashMap<String, Value>>,
    ) -> Result<Vec<InsertResult>, StorageError> {
        let client = self.get_conn().await?;

        // Use COPY for large batches
        if rows.len() > 100 {
            return self.copy_insert(table, rows).await;
        }

        // Use INSERT ... VALUES for smaller batches
        let mut results = Vec::new();
        for row in rows {
            let result = self.insert(InsertRequest {
                table: table.to_string(),
                values: row,
                generate_id: true,
            }).await?;
            results.push(result);
        }

        Ok(results)
    }

    async fn copy_insert(
        &self,
        table: &str,
        rows: Vec<HashMap<String, Value>>,
    ) -> Result<Vec<InsertResult>, StorageError> {
        let client = self.get_conn().await?;

        let mut writer = client.copy_in(
            &format!("COPY {} (id, data) FROM STDIN WITH (FORMAT csv)", table)
        ).await?;

        for row in rows {
            let id = Uuid::new_v4().to_string();
            let data = serde_json::to_string(&row)?;
            let line = format!("{},\"{}\"\n", id, data.replace('"', "\"\""));
            writer.write_all(line.as_bytes()).await?;
        }

        writer.finish().await?;

        // Return dummy results - in practice, you'd query for the inserted IDs
        Ok(Vec::new())
    }
}
```

## Error Mapping

```rust
impl From<tokio_postgres::Error> for StorageError {
    fn from(err: tokio_postgres::Error) -> Self {
        match err {
            tokio_postgres::Error::Db(db_err) => {
                match db_err.code() {
                    &SqlState::UNIQUE_VIOLATION => StorageError::UniqueViolation {
                        table: String::new(),
                        column: String::new(),
                    },
                    &SqlState::FOREIGN_KEY_VIOLATION => StorageError::ForeignKeyViolation {
                        table: String::new(),
                        column: String::new(),
                    },
                    &SqlState::SERIALIZATION_FAILURE => StorageError::SerializationFailure,
                    &SqlState::DEADLOCK_DETECTED => StorageError::Deadlock,
                    &SqlState::QUERY_CANCELED => StorageError::Timeout,
                    _ => StorageError::BackendError(db_err.to_string()),
                }
            }
            tokio_postgres::Error::Connect(_) => {
                StorageError::ConnectionError(err.to_string())
            }
            _ => StorageError::BackendError(err.to_string()),
        }
    }
}
```

## Configuration

```yaml
storage:
  backend: postgres
  postgres:
    host: localhost
    port: 5432
    database: orbit
    user: ${DB_USER}
    password: ${DB_PASSWORD}
    ssl_mode: prefer  # disable, prefer, require, verify-ca, verify-full
    pool:
      min_connections: 5
      max_connections: 100
      connection_timeout: 30s
      max_lifetime: 30m
      idle_timeout: 10m
    notifications:
      enabled: true
      channels:
        - users
        - orders
        - products
```

## Testing

### Test Coverage Requirements

| Test Type | Target | Files |
|-----------|--------|-------|
| Unit Tests | 90%+ | `crates/postgres/src/**/*.test.rs` |
| Integration Tests | 100% operations | `crates/postgres/tests/integration_*.rs` |
| Performance Tests | All queries | `crates/postgres/tests/perf_*.rs` |

### Test Requirements

| ID | Description | Priority |
|----|-------------|----------|
| PG-001 | Connection pool creates connections | Required |
| PG-002 | Query translation produces valid SQL | Required |
| PG-003 | Filter operators work correctly | Required |
| PG-004 | JSONB storage and retrieval | Required |
| PG-005 | Transaction commit/rollback | Required |
| PG-006 | Isolation levels applied correctly | Required |
| PG-007 | LISTEN/NOTIFY receives changes | Required |
| PG-008 | Index creation works | Required |
| PG-009 | Batch insert performs well | Required |
| PG-010 | Error mapping correct | Required |

## Related Specifications

- `storage_interface.md` - Unified storage interface
- `db_backends.md` - Backend comparison
- `sqlite_backend.md` - SQLite implementation
- `mysql_backend.md` - MySQL implementation
- `cloudflare_d1_backend.md` - D1 implementation
- `sync_protocol.md` - Real-time sync using LISTEN/NOTIFY
