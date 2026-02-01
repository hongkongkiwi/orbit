# Unified Storage Interface

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** None (foundational)

This document is the **single source of truth** for the storage interface abstraction. All storage backends (PostgreSQL, SQLite, MySQL, Cloudflare D1) implement this interface.

## Overview

The storage interface provides a unified API for database operations across all supported backends. It abstracts away backend-specific details while exposing necessary capabilities.

```
┌─────────────────────────────────────────────────────────────┐
│                    Storage Interface                        │
├─────────────────────────────────────────────────────────────┤
│  Query Layer          │  Transaction Layer    │  Admin      │
│  - query()            │  - begin()            │  - migrate()│
│  - get()              │  - commit()           │  - backup() │
│  - insert()           │  - rollback()         │  - restore()│
│  - update()           │  - savepoint()        │             │
│  - delete()           │                       │             │
│  - aggregate()        │                       │             │
├─────────────────────────────────────────────────────────────┤
│              Backend Implementations                        │
│  PostgreSQL    SQLite    MySQL    Cloudflare D1            │
└─────────────────────────────────────────────────────────────┘
```

## Core Interface

```rust
/// The primary storage interface
#[async_trait]
pub trait Storage: Send + Sync {
    /// Query operations
    async fn query(&self, request: QueryRequest) -> Result<QueryResult, StorageError>;
    async fn get(&self, table: &str, id: &str) -> Result<Option<Row>, StorageError>;

    /// Write operations
    async fn insert(&self, request: InsertRequest) -> Result<InsertResult, StorageError>;
    async fn update(&self, request: UpdateRequest) -> Result<UpdateResult, StorageError>;
    async fn delete(&self, table: &str, id: &str) -> Result<bool, StorageError>;

    /// Transaction operations
    async fn begin_transaction(&self, config: TransactionConfig) -> Result<Box<dyn Transaction>, StorageError>;

    /// Schema operations
    async fn apply_migration(&self, migration: &Migration) -> Result<(), StorageError>;
    async fn get_schema_version(&self) -> Result<u32, StorageError>;

    /// Connection management
    async fn ping(&self) -> Result<Duration, StorageError>;
    fn connection_pool_status(&self) -> PoolStatus;

    /// Health check
    async fn health_check(&self) -> HealthStatus;
}

/// Transaction interface
#[async_trait]
pub trait Transaction: Send + Sync {
    async fn query(&self, request: QueryRequest) -> Result<QueryResult, StorageError>;
    async fn get(&self, table: &str, id: &str) -> Result<Option<Row>, StorageError>;
    async fn insert(&self, request: InsertRequest) -> Result<InsertResult, StorageError>;
    async fn update(&self, request: UpdateRequest) -> Result<UpdateResult, StorageError>;
    async fn delete(&self, table: &str, id: &str) -> Result<bool, StorageError>;

    async fn commit(self: Box<Self>) -> Result<(), StorageError>;
    async fn rollback(self: Box<Self>) -> Result<(), StorageError>;

    async fn savepoint(&self, name: &str) -> Result<(), StorageError>;
    async fn rollback_to_savepoint(&self, name: &str) -> Result<(), StorageError>;

    fn transaction_id(&self) -> TransactionId;
    fn isolation_level(&self) -> IsolationLevel;
}
```

## Connection Pooling

### Pool Configuration

```rust
pub struct PoolConfig {
    /// Minimum connections to maintain
    pub min_connections: usize,           // default: 2
    /// Maximum connections allowed
    pub max_connections: usize,           // default: 100
    /// Timeout for acquiring a connection
    pub connection_timeout: Duration,     // default: 30s
    /// Maximum lifetime of a connection
    pub max_lifetime: Duration,           // default: 30m
    /// Idle timeout before connection closed
    pub idle_timeout: Duration,           // default: 10m
    /// Health check interval
    pub health_check_interval: Duration,  // default: 30s
    /// Test query for health checks
    pub health_check_query: String,       // default: "SELECT 1"
}

pub struct PoolStatus {
    pub size: usize,
    pub idle: usize,
    pub active: usize,
    pub waiting: usize,
    pub max_size: usize,
}
```

### Pool Implementation

```rust
pub struct ConnectionPool {
    config: PoolConfig,
    inner: PoolInner,
}

impl ConnectionPool {
    pub async fn acquire(&self) -> Result<PooledConnection, PoolError> {
        // Try to get idle connection
        if let Some(conn) = self.try_get_idle().await {
            if self.is_healthy(&conn).await {
                return Ok(conn);
            }
        }

        // Create new connection if under limit
        if self.status().active < self.config.max_connections {
            return self.create_connection().await;
        }

        // Wait for available connection with timeout
        self.wait_for_connection().await
    }

    pub fn status(&self) -> PoolStatus {
        PoolStatus {
            size: self.inner.total(),
            idle: self.inner.idle(),
            active: self.inner.active(),
            waiting: self.inner.waiting(),
            max_size: self.config.max_connections,
        }
    }
}

pub struct PooledConnection {
    inner: Connection,
    pool: Weak<PoolInner>,
}

impl Drop for PooledConnection {
    fn drop(&mut self) {
        // Return to pool or close if unhealthy
        if let Some(pool) = self.pool.upgrade() {
            pool.return_connection(self.inner.take());
        }
    }
}
```

### Backend-Specific Pool Notes

| Backend | Pool Library | Notes |
|---------|--------------|-------|
| PostgreSQL | deadpool/deadpool-postgres | Full async support |
| SQLite | r2d2/sqlx | Limited concurrent writes |
| MySQL | deadpool/deadpool-mysql | Similar to PostgreSQL |
| Cloudflare D1 | Custom | HTTP-based, connection-less |

## Query Operations

### Query Request

```rust
pub struct QueryRequest {
    pub table: String,
    pub filter: Option<Filter>,
    pub order_by: Vec<OrderClause>,
    pub limit: Option<usize>,
    pub offset: Option<usize>,
    pub projection: Projection,
}

pub enum Filter {
    Eq { field: String, value: Value },
    Ne { field: String, value: Value },
    Lt { field: String, value: Value },
    Lte { field: String, value: Value },
    Gt { field: String, value: Value },
    Gte { field: String, value: Value },
    In { field: String, values: Vec<Value> },
    And(Vec<Filter>),
    Or(Vec<Filter>),
    Not(Box<Filter>),
}

pub struct OrderClause {
    pub field: String,
    pub direction: OrderDirection,
}

pub enum OrderDirection {
    Asc,
    Desc,
}

pub enum Projection {
    All,
    Fields(Vec<String>),
}
```

### Query Result

```rust
pub struct QueryResult {
    pub rows: Vec<Row>,
    pub columns: Vec<ColumnInfo>,
    pub total_count: Option<usize>, // For pagination
}

pub struct Row {
    pub id: String,
    pub data: HashMap<String, Value>,
}

pub struct ColumnInfo {
    pub name: String,
    pub data_type: DataType,
    pub nullable: bool,
}
```

## Write Operations

### Insert

```rust
pub struct InsertRequest {
    pub table: String,
    pub values: HashMap<String, Value>,
    pub generate_id: bool, // If true, storage generates UUID
}

pub struct InsertResult {
    pub id: String,
    pub created_at: Timestamp,
}
```

### Update

```rust
pub struct UpdateRequest {
    pub table: String,
    pub id: String,
    pub values: HashMap<String, Value>,
    pub patch: bool, // If true, merge with existing; if false, replace
}

pub struct UpdateResult {
    pub id: String,
    pub updated_at: Timestamp,
    pub previous_version: Option<u64>, // For optimistic locking
}
```

## Transaction Support

### Transaction Configuration

```rust
pub struct TransactionConfig {
    pub isolation_level: IsolationLevel,
    pub read_only: bool,
    pub timeout: Duration,
}

pub enum IsolationLevel {
    ReadUncommitted,
    ReadCommitted,
    RepeatableRead,
    Snapshot,
    Serializable,
}
```

### Backend Mapping

| Orbit Level | PostgreSQL | SQLite | MySQL | D1 |
|-------------|------------|--------|-------|-----|
| ReadUncommitted | READ UNCOMMITTED | N/A (READ COMMITTED) | READ UNCOMMITTED | READ UNCOMMITTED |
| ReadCommitted | READ COMMITTED | READ COMMITTED | READ COMMITTED | READ COMMITTED |
| RepeatableRead | REPEATABLE READ | SERIALIZABLE | REPEATABLE READ | REPEATABLE READ |
| Snapshot | REPEATABLE READ | N/A | REPEATABLE READ | N/A |
| Serializable | SERIALIZABLE | SERIALIZABLE | SERIALIZABLE | SERIALIZABLE |

## Schema Operations

### Migration

```rust
pub struct Migration {
    pub version: u32,
    pub name: String,
    pub up_sql: String,
    pub down_sql: String,
    pub created_at: Timestamp,
}

pub struct SchemaChange {
    pub table_changes: Vec<TableChange>,
    pub index_changes: Vec<IndexChange>,
}

pub enum TableChange {
    CreateTable { name: String, columns: Vec<ColumnDef> },
    DropTable { name: String },
    AddColumn { table: String, column: ColumnDef },
    DropColumn { table: String, column: String },
    AlterColumn { table: String, column: String, new_type: DataType },
}
```

## Error Handling

```rust
#[derive(Error, Debug)]
pub enum StorageError {
    #[error("Connection failed: {0}")]
    ConnectionError(String),

    #[error("Query failed: {0}")]
    QueryError(String),

    #[error("Unique constraint violation: {table}.{column}")]
    UniqueViolation { table: String, column: String },

    #[error("Foreign key violation: {table}.{column}")]
    ForeignKeyViolation { table: String, column: String },

    #[error("Constraint violation: {0}")]
    ConstraintViolation(String),

    #[error("Serialization failure (retryable)")]
    SerializationFailure,

    #[error("Deadlock detected")]
    Deadlock,

    #[error("Timeout")]
    Timeout,

    #[error("Pool exhausted")]
    PoolExhausted,

    #[error("Not found")]
    NotFound,

    #[error("Migration error: {0}")]
    MigrationError(String),

    #[error("Backend error: {0}")]
    BackendError(String),
}

impl StorageError {
    pub fn is_retryable(&self) -> bool {
        matches!(self,
            StorageError::SerializationFailure |
            StorageError::Deadlock |
            StorageError::Timeout |
            StorageError::PoolExhausted
        )
    }
}
```

## Backend Factory

```rust
pub struct StorageBackend;

impl StorageBackend {
    pub async fn create_postgres(config: PostgresConfig) -> Result<Arc<dyn Storage>, StorageError> {
        let pool = create_postgres_pool(config.pool).await?;
        Ok(Arc::new(PostgresStorage::new(pool, config)))
    }

    pub async fn create_sqlite(config: SqliteConfig) -> Result<Arc<dyn Storage>, StorageError> {
        let pool = create_sqlite_pool(config.pool).await?;
        Ok(Arc::new(SqliteStorage::new(pool, config)))
    }

    pub async fn create_mysql(config: MysqlConfig) -> Result<Arc<dyn Storage>, StorageError> {
        let pool = create_mysql_pool(config.pool).await?;
        Ok(Arc::new(MysqlStorage::new(pool, config)))
    }

    pub async fn create_d1(config: D1Config) -> Result<Arc<dyn Storage>, StorageError> {
        let client = create_d1_client(config).await?;
        Ok(Arc::new(D1Storage::new(client, config)))
    }
}
```

## Configuration

```yaml
storage:
  backend: postgres  # postgres | sqlite | mysql | d1

  postgres:
    host: localhost
    port: 5432
    database: orbit
    user: ${DB_USER}
    password: ${DB_PASSWORD}
    pool:
      min_connections: 5
      max_connections: 100
      connection_timeout: 30s

  sqlite:
    path: ./data/orbit.db
    pool:
      max_connections: 10  # SQLite write limitation

  mysql:
    host: localhost
    port: 3306
    database: orbit
    user: ${DB_USER}
    password: ${DB_PASSWORD}
    pool:
      max_connections: 100

  d1:
    account_id: ${CF_ACCOUNT_ID}
    database_id: ${CF_DATABASE_ID}
    api_token: ${CF_API_TOKEN}
```

## Metrics

```rust
pub struct StorageMetrics {
    /// Query counts by operation
    pub queries_total: CounterVec<["operation", "table"]>,
    /// Query latency
    pub query_duration: HistogramVec<["operation"]>,
    /// Connection pool metrics
    pub pool_size: Gauge,
    pub pool_active: Gauge,
    pub pool_waiting: Gauge,
    /// Transaction metrics
    pub transactions_active: Gauge,
    pub transactions_total: Counter,
    pub transaction_rollbacks: CounterVec<["reason"]>,
    /// Error counts
    pub errors_total: CounterVec<["type"]>,
}
```

## Testing

### Test Coverage Requirements

| Test Type | Target | Files |
|-----------|--------|-------|
| Unit Tests | 90%+ | `crates/storage/src/**/*.test.rs` |
| Integration Tests | 100% operations | `crates/storage/tests/integration_*.rs` |
| Backend Tests | All backends | `crates/storage/tests/backend_*.rs` |
| Pool Tests | All scenarios | `crates/storage/tests/pool_*.rs` |

### Test Requirements

#### Connection Pool Tests

| ID | Description | Priority |
|----|-------------|----------|
| POOL-001 | Pool creates connections up to min | Required |
| POOL-002 | Pool reuses idle connections | Required |
| POOL-003 | Pool creates new connections when needed | Required |
| POOL-004 | Pool respects max_connections limit | Required |
| POOL-005 | Connection timeout enforced | Required |
| POOL-006 | Unhealthy connections are replaced | Required |
| POOL-007 | Connection returned to pool on drop | Required |
| POOL-008 | Pool status reported correctly | Required |
| POOL-009 | Pool exhausted error returned when full | Required |
| POOL-010 | Health check interval works | Required |

#### Query Operation Tests

| ID | Description | Priority |
|----|-------------|----------|
| QUERY-001 | Simple query returns correct rows | Required |
| QUERY-002 | Query with filter returns filtered rows | Required |
| QUERY-003 | Query with Eq filter works | Required |
| QUERY-004 | Query with Lt/Lte/Gt/Gte filters work | Required |
| QUERY-005 | Query with In filter works | Required |
| QUERY-006 | Query with And/Or/Not filters work | Required |
| QUERY-007 | Query with order_by returns sorted results | Required |
| QUERY-008 | Query with limit restricts results | Required |
| QUERY-009 | Query with offset skips rows | Required |
| QUERY-010 | Query with projection returns only selected fields | Required |
| QUERY-011 | Query returns correct total_count for pagination | Required |
| QUERY-012 | Get by id returns correct row | Required |
| QUERY-013 | Get by non-existent id returns None | Required |

#### Write Operation Tests

| ID | Description | Priority |
|----|-------------|----------|
| WRITE-001 | Insert creates row with correct data | Required |
| WRITE-002 | Insert with generate_id creates UUID | Required |
| WRITE-003 | Insert returns created_at timestamp | Required |
| WRITE-004 | Update modifies row correctly | Required |
| WRITE-005 | Update with patch=true merges data | Required |
| WRITE-006 | Update with patch=false replaces data | Required |
| WRITE-007 | Update returns updated_at timestamp | Required |
| WRITE-008 | Update returns previous_version for optimistic locking | Required |
| WRITE-009 | Delete removes row and returns true | Required |
| WRITE-010 | Delete on non-existent row returns false | Required |
| WRITE-011 | Insert with duplicate id returns UniqueViolation | Required |

#### Transaction Tests

| ID | Description | Priority |
|----|-------------|----------|
| TX-001 | Begin transaction returns transaction object | Required |
| TX-002 | Transaction query sees uncommitted changes | Required |
| TX-003 | Other connections don't see uncommitted changes | Required |
| TX-004 | Commit persists changes | Required |
| TX-005 | Rollback discards changes | Required |
| TX-006 | Transaction isolation level set correctly | Required |
| TX-007 | Read-only transaction rejects writes | Required |
| TX-008 | Transaction timeout enforced | Required |
| TX-009 | Savepoint created successfully | Required |
| TX-010 | Rollback to savepoint works | Required |

#### Error Handling Tests

| ID | Description | Priority |
|----|-------------|----------|
| ERR-001 | Connection error returned correctly | Required |
| ERR-002 | UniqueViolation contains table and column | Required |
| ERR-003 | ForeignKeyViolation contains table and column | Required |
| ERR-004 | SerializationFailure marked as retryable | Required |
| ERR-005 | Deadlock marked as retryable | Required |
| ERR-006 | Timeout marked as retryable | Required |
| ERR-007 | PoolExhausted marked as retryable | Required |
| ERR-008 | NotFound error returned correctly | Required |

#### Backend Compatibility Tests

| ID | Description | Priority |
|----|-------------|----------|
| BACK-001 | PostgreSQL backend passes all tests | Required |
| BACK-002 | SQLite backend passes all tests | Required |
| BACK-003 | MySQL backend passes all tests | Required |
| BACK-004 | D1 backend passes all tests | Required |
| BACK-005 | All backends return equivalent results | Required |
| BACK-006 | Backend-specific isolation levels mapped correctly | Required |

#### Migration Tests

| ID | Description | Priority |
|----|-------------|----------|
| MIG-001 | Apply migration updates schema | Required |
| MIG-002 | Schema version tracked correctly | Required |
| MIG-003 | Migration error returns descriptive message | Required |
| MIG-004 | Concurrent migrations handled safely | Required |

#### Health Check Tests

| ID | Description | Priority |
|----|-------------|----------|
| HEALTH-001 | Ping returns latency | Required |
| HEALTH-002 | Health check returns status | Required |
| HEALTH-003 | Unhealthy connection detected | Required |
| HEALTH-004 | Connection pool status accurate | Required |

### Test Vectors

```rust
/// Filter test vectors
pub static FILTER_TEST_VECTORS: &[FilterTestCase] = &[
    FilterTestCase {
        name: "eq_string",
        filter: Filter::Eq { field: "name".into(), value: Value::String("Alice".into()) },
        expected_sql: "WHERE name = $1",
        expected_params: vec![Value::String("Alice".into())],
    },
    FilterTestCase {
        name: "and_combination",
        filter: Filter::And(vec![
            Filter::Eq { field: "status".into(), value: Value::String("active".into()) },
            Filter::Gte { field: "age".into(), value: Value::Number(18.into()) },
        ]),
        expected_sql: "WHERE (status = $1 AND age >= $2)",
        expected_params: vec![
            Value::String("active".into()),
            Value::Number(18.into()),
        ],
    },
    FilterTestCase {
        name: "in_list",
        filter: Filter::In { field: "role".into(), values: vec![
            Value::String("admin".into()),
            Value::String("moderator".into()),
        ]},
        expected_sql: "WHERE role IN ($1, $2)",
        expected_params: vec![
            Value::String("admin".into()),
            Value::String("moderator".into()),
        ],
    },
];

/// Pool test vectors
pub static POOL_TEST_VECTORS: &[PoolTestCase] = &[
    PoolTestCase {
        name: "min_connections_created",
        min_connections: 2,
        max_connections: 10,
        expected_initial: 2,
    },
    PoolTestCase {
        name: "max_connections_enforced",
        min_connections: 1,
        max_connections: 3,
        concurrent_requests: 5,
        expected_waiting: 2,
    },
];

/// Transaction isolation test vectors
pub static ISOLATION_TEST_VECTORS: &[IsolationTestCase] = &[
    IsolationTestCase {
        name: "read_committed_sees_committed",
        level: IsolationLevel::ReadCommitted,
        scenario: IsolationScenario::CommittedVisibility,
        expected: Visibility::Visible,
    },
    IsolationTestCase {
        name: "read_committed_no_dirty_read",
        level: IsolationLevel::ReadCommitted,
        scenario: IsolationScenario::DirtyRead,
        expected: Visibility::NotVisible,
    },
    IsolationTestCase {
        name: "repeatable_read_consistent",
        level: IsolationLevel::RepeatableRead,
        scenario: IsolationScenario::RepeatableRead,
        expected: Visibility::Consistent,
    },
];
```

### Example Test Implementations

#### Unit Test: Connection Pool

```rust
#[cfg(test)]
mod pool_tests {
    use super::*;

    /// Test: POOL-001, POOL-002 - Pool creates and reuses connections
    #[tokio::test]
    async fn test_pool_creates_and_reuses_connections() {
        let config = PoolConfig {
            min_connections: 2,
            max_connections: 5,
            connection_timeout: Duration::from_secs(5),
            max_lifetime: Duration::from_secs(60),
            idle_timeout: Duration::from_secs(30),
            health_check_interval: Duration::from_secs(10),
            health_check_query: "SELECT 1".to_string(),
        };

        let pool = ConnectionPool::new(config).await.unwrap();

        // Initial state should have min connections
        let status = pool.status();
        assert_eq!(status.idle, 2);
        assert_eq!(status.active, 0);

        // Acquire a connection
        let conn1 = pool.acquire().await.unwrap();
        let status = pool.status();
        assert_eq!(status.idle, 1);
        assert_eq!(status.active, 1);

        // Drop connection (returns to pool)
        drop(conn1);
        tokio::time::sleep(Duration::from_millis(10)).await;

        let status = pool.status();
        assert_eq!(status.idle, 2);
        assert_eq!(status.active, 0);
    }

    /// Test: POOL-005 - Connection timeout enforced
    #[tokio::test]
    async fn test_pool_timeout() {
        let config = PoolConfig {
            min_connections: 0,
            max_connections: 1,
            connection_timeout: Duration::from_millis(100),
            ..Default::default()
        };

        let pool = ConnectionPool::new(config).await.unwrap();

        // Hold the only connection
        let _conn = pool.acquire().await.unwrap();

        // Second acquire should timeout
        let result = pool.acquire().await;
        assert!(matches!(result, Err(PoolError::Timeout)));
    }

    /// Test: POOL-006 - Unhealthy connections replaced
    #[tokio::test]
    async fn test_unhealthy_connection_replaced() {
        let pool = TestPool::new()
            .with_health_check(|_| false) // Always unhealthy
            .await;

        let conn = pool.acquire().await.unwrap();
        drop(conn);

        // Connection should be closed, not returned
        assert_eq!(pool.closed_count(), 1);
    }
}
```

#### Integration Test: Query Operations

```rust
/// Test: QUERY-002, QUERY-005 - Query with filter
#[tokio::test]
async fn test_query_with_filters() {
    let storage = TestStorage::new().await;

    // Seed data
    storage.insert(InsertRequest {
        table: "users".into(),
        values: HashMap::from([
            ("name".into(), Value::String("Alice".into())),
            ("age".into(), Value::Number(30.into())),
        ]),
        generate_id: true,
    }).await.unwrap();

    storage.insert(InsertRequest {
        table: "users".into(),
        values: HashMap::from([
            ("name".into(), Value::String("Bob".into())),
            ("age".into(), Value::Number(25.into())),
        ]),
        generate_id: true,
    }).await.unwrap();

    // Query with Eq filter
    let result = storage.query(QueryRequest {
        table: "users".into(),
        filter: Some(Filter::Eq { field: "name".into(), value: Value::String("Alice".into()) }),
        order_by: vec![],
        limit: None,
        offset: None,
        projection: Projection::All,
    }).await.unwrap();

    assert_eq!(result.rows.len(), 1);
    assert_eq!(result.rows[0].data.get("name"), Some(&Value::String("Alice".into())));

    // Query with Gte filter
    let result = storage.query(QueryRequest {
        table: "users".into(),
        filter: Some(Filter::Gte { field: "age".into(), value: Value::Number(28.into()) }),
        order_by: vec![],
        limit: None,
        offset: None,
        projection: Projection::All,
    }).await.unwrap();

    assert_eq!(result.rows.len(), 1);
    assert_eq!(result.rows[0].data.get("name"), Some(&Value::String("Alice".into())));
}

/// Test: TX-002, TX-003 - Transaction isolation
#[tokio::test]
async fn test_transaction_isolation() {
    let storage = TestStorage::new().await;

    // Start transaction
    let mut tx = storage.begin_transaction(TransactionConfig {
        isolation_level: IsolationLevel::ReadCommitted,
        read_only: false,
        timeout: Duration::from_secs(30),
    }).await.unwrap();

    // Insert in transaction
    tx.insert(InsertRequest {
        table: "users".into(),
        values: HashMap::from([
            ("name".into(), Value::String("Test".into())),
        ]),
        generate_id: true,
    }).await.unwrap();

    // Query within transaction should see the row
    let result = tx.query(QueryRequest {
        table: "users".into(),
        filter: None,
        order_by: vec![],
        limit: None,
        offset: None,
        projection: Projection::All,
    }).await.unwrap();
    assert_eq!(result.rows.len(), 1);

    // Query outside transaction should not see uncommitted row
    let result = storage.query(QueryRequest {
        table: "users".into(),
        filter: None,
        order_by: vec![],
        limit: None,
        offset: None,
        projection: Projection::All,
    }).await.unwrap();
    assert_eq!(result.rows.len(), 0);

    // Commit and verify visibility
    tx.commit().await.unwrap();

    let result = storage.query(QueryRequest {
        table: "users".into(),
        filter: None,
        order_by: vec![],
        limit: None,
        offset: None,
        projection: Projection::All,
    }).await.unwrap();
    assert_eq!(result.rows.len(), 1);
}
```

#### Backend Compatibility Test

```rust
/// Test: BACK-005 - All backends return equivalent results
#[tokio::test]
async fn test_backend_compatibility() {
    let backends: Vec<Box<dyn Storage>> = vec![
        Box::new(TestStorage::postgres().await),
        Box::new(TestStorage::sqlite().await),
        Box::new(TestStorage::mysql().await),
    ];

    for backend in backends {
        // Same operations on each backend
        let id = backend.insert(InsertRequest {
            table: "test".into(),
            values: HashMap::from([
                ("name".into(), Value::String("Test".into())),
                ("count".into(), Value::Number(42.into())),
            ]),
            generate_id: true,
        }).await.unwrap().id;

        let row = backend.get("test", &id).await.unwrap();
        assert!(row.is_some());

        let data = row.unwrap().data;
        assert_eq!(data.get("name"), Some(&Value::String("Test".into())));
        assert_eq!(data.get("count"), Some(&Value::Number(42.into())));
    }
}
```

### Mock Implementations

```rust
/// Mock storage backend for testing
pub struct MockStorage {
    data: Arc<Mutex<HashMap<String, HashMap<String, Row>>>>,
    transactions: Arc<Mutex<HashMap<TransactionId, MockTransaction>>>,
    pool_status: PoolStatus,
}

impl MockStorage {
    pub fn new() -> Self {
        Self {
            data: Arc::new(Mutex::new(HashMap::new())),
            transactions: Arc::new(Mutex::new(HashMap::new())),
            pool_status: PoolStatus {
                size: 5,
                idle: 3,
                active: 2,
                waiting: 0,
                max_size: 10,
            },
        }
    }

    pub fn with_data(mut self, table: &str, rows: Vec<Row>) -> Self {
        let mut data = self.data.blocking_lock();
        let table_data: HashMap<String, Row> = rows.into_iter()
            .map(|r| (r.id.clone(), r))
            .collect();
        data.insert(table.to_string(), table_data);
        self
    }
}

#[async_trait]
impl Storage for MockStorage {
    async fn query(&self, request: QueryRequest) -> Result<QueryResult, StorageError> {
        let data = self.data.lock().await;
        let table = data.get(&request.table).ok_or(StorageError::NotFound)?;

        let rows: Vec<Row> = table.values()
            .filter(|r| apply_filter(r, request.filter.as_ref()))
            .cloned()
            .collect();

        Ok(QueryResult {
            rows,
            columns: vec![],
            total_count: None,
        })
    }

    async fn get(&self, table: &str, id: &str) -> Result<Option<Row>, StorageError> {
        let data = self.data.lock().await;
        Ok(data.get(table).and_then(|t| t.get(id).cloned()))
    }

    async fn insert(&self, request: InsertRequest) -> Result<InsertResult, StorageError> {
        let id = if request.generate_id {
            Uuid::new_v4().to_string()
        } else {
            request.values.get("id")
                .and_then(|v| v.as_str().map(|s| s.to_string()))
                .ok_or_else(|| StorageError::ConstraintViolation("id required".into()))?
        };

        let mut data = self.data.lock().await;
        let table = data.entry(request.table).or_default();

        if table.contains_key(&id) {
            return Err(StorageError::UniqueViolation {
                table: request.table,
                column: "id".into(),
            });
        }

        let row = Row {
            id: id.clone(),
            data: request.values,
        };
        table.insert(id.clone(), row);

        Ok(InsertResult {
            id,
            created_at: Timestamp::now(),
        })
    }

    async fn health_check(&self) -> HealthStatus {
        HealthStatus::Healthy
    }

    fn connection_pool_status(&self) -> PoolStatus {
        self.pool_status.clone()
    }

    // ... other trait methods
}

/// Mock connection pool for testing
pub struct MockPool {
    connections: Arc<Semaphore>,
    max_connections: usize,
}

impl MockPool {
    pub fn new(max_connections: usize) -> Self {
        Self {
            connections: Arc::new(Semaphore::new(max_connections)),
            max_connections,
        }
    }

    pub async fn acquire(&self) -> Result<MockConnection, PoolError> {
        let permit = self.connections.try_acquire()
            .map_err(|_| PoolError::Exhausted)?;

        Ok(MockConnection {
            _permit: permit,
            healthy: true,
        })
    }
}

pub struct MockConnection {
    _permit: OwnedSemaphorePermit,
    healthy: bool,
}
```

### Property Tests

```rust
use proptest::prelude::*;

/// Property: Pool never exceeds max connections
proptest! {
    #[test]
    fn prop_pool_respects_max_connections(
        max_connections in 1..100usize,
        concurrent_requests in 1..200usize,
    ) {
        let runtime = tokio::runtime::Runtime::new().unwrap();
        runtime.block_on(async {
            let pool = MockPool::new(max_connections);
            let active = Arc::new(AtomicUsize::new(0));
            let max_observed = Arc::new(AtomicUsize::new(0));

            let handles: Vec<_> = (0..concurrent_requests)
                .map(|_| {
                    let pool = pool.clone();
                    let active = active.clone();
                    let max_observed = max_observed.clone();

                    tokio::spawn(async move {
                        if let Ok(_conn) = pool.acquire().await {
                            let current = active.fetch_add(1, Ordering::SeqCst) + 1;
                            max_observed.fetch_max(current, Ordering::SeqCst);
                            tokio::time::sleep(Duration::from_millis(1)).await;
                            active.fetch_sub(1, Ordering::SeqCst);
                        }
                    })
                })
                .collect();

            for h in handles {
                h.await.unwrap();
            }

            prop_assert!(max_observed.load(Ordering::SeqCst) <= max_connections);
        });
    }
}

/// Property: Insert followed by get returns the same data
proptest! {
    #[test]
    fn prop_insert_get_roundtrip(
        table in "[a-z]{1,20}",
        data in prop::collection::hash_map(
            "[a-z]{1,20}",
            prop::option::of(arb_json_value()),
            1..10
        ),
    ) {
        let runtime = tokio::runtime::Runtime::new().unwrap();
        runtime.block_on(async {
            let storage = MockStorage::new();

            let values: HashMap<String, Value> = data.into_iter()
                .map(|(k, v)| (k, v.unwrap_or(Value::Null)))
                .collect();

            let result = storage.insert(InsertRequest {
                table: table.clone(),
                values: values.clone(),
                generate_id: true,
            }).await;

            prop_assert!(result.is_ok());

            let id = result.unwrap().id;
            let row = storage.get(&table, &id).await.unwrap();

            prop_assert!(row.is_some());
            prop_assert_eq!(row.unwrap().data, values);
        });
    }
}
```

### Coverage Exclusions

- Metrics emission
- Debug logging
- Backend-specific SQL generation
- Test utilities

## Related Specifications

- `db_backends.md` - Backend-specific details
- `postgres_backend.md` - PostgreSQL implementation
- `sqlite_backend.md` - SQLite implementation
- `mysql_backend.md` - MySQL implementation
- `cloudflare_d1_backend.md` - D1 implementation
- `schema_migrations.md` - Migration system
- `transaction_semantics.md` - Transaction behavior
- `query_planner.md` - Query optimization
- `result_caching.md` - Caching layer
