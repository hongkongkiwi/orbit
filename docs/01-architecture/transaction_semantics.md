# Transaction Semantics Specification

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** Storage backend abstraction, runtime

This document specifies transaction semantics for mutations, including isolation levels, deadlock handling, timeouts, and consistency guarantees.

## Overview

Transactions in Orbit provide ACID guarantees for mutations. All mutations run within a transaction boundary. Queries do not use transactions (they see committed state at query start).

## Transaction Properties

### ACID Guarantees

| Property | Guarantee | Implementation |
|----------|-----------|----------------|
| **Atomicity** | All operations succeed or all rollback | Write-ahead logging with rollback segments |
| **Consistency** | Schema constraints enforced | Validation at write time |
| **Isolation** | Configurable per-mutation (default: Serializable) | MVCC with predicate locking |
| **Durability** | Committed transactions survive crashes | WAL fsync before commit acknowledgment |

### Default Behavior

```rust
/// Default transaction configuration
pub const DEFAULT_TRANSACTION_CONFIG: TransactionConfig = TransactionConfig {
    isolation_level: IsolationLevel::Serializable,
    timeout: Duration::from_secs(30),
    max_retries: 3,
    retry_backoff: Duration::from_millis(100),
    read_only: false,
};
```

## Isolation Levels

### 1. Serializable (Default)

Strongest isolation. Transactions appear to execute sequentially.

```rust
#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum IsolationLevel {
    /// Full serializability with predicate locking
    Serializable,
    /// Snapshot isolation (may have write skew)
    Snapshot,
    /// Read committed with locking
    ReadCommitted,
}
```

**Behavior:**
- Reads see snapshot of database at transaction start
- Writes acquire row-level locks
- Predicate locks prevent phantom reads
- Serializable failures retry automatically (configurable)

**Use case:** Financial transactions, inventory management

### 2. Snapshot Isolation

Transactions see consistent snapshot but may have write skew.

**Behavior:**
- Reads see snapshot at transaction start
- First-committer-wins for write conflicts
- No predicate locking (phantom reads possible)
- Automatic retry on conflict

**Use case:** Analytics, reporting, non-critical updates

### 3. Read Committed

Standard read committed with immediate visibility.

**Behavior:**
- Each query sees latest committed data
- Write locks held until commit
- Non-repeatable reads possible

**Use case:** Simple updates, low contention scenarios

## Conflict Detection

### Conflict Types

```rust
#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum ConflictType {
    /// Write-write conflict on same row
    WriteWrite { table: String, row_id: String },
    /// Read-write conflict (serializable only)
    ReadWrite { table: String, row_id: String },
    /// Predicate lock conflict (phantom protection)
    Predicate { table: String, predicate: String },
    /// Foreign key constraint violation
    ForeignKey { table: String, constraint: String },
    /// Unique constraint violation
    Unique { table: String, columns: Vec<String> },
}
```

### Detection Strategy by Isolation Level

| Conflict Type | Serializable | Snapshot | ReadCommitted |
|---------------|--------------|----------|---------------|
| Write-Write | Lock wait/timeout | First-committer-wins | Lock wait/timeout |
| Read-Write | Predicate lock | Not detected | Not detected |
| Phantom | Predicate lock | Not detected | Not detected |

## Deadlock Handling

### Deadlock Detection

```rust
/// Deadlock detector configuration
pub struct DeadlockConfig {
    /// Check interval for deadlocks
    pub check_interval: Duration,
    /// Maximum wait time before deadlock check
    pub wait_threshold: Duration,
    /// Victim selection strategy
    pub victim_strategy: VictimStrategy,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum VictimStrategy {
    /// Abort youngest transaction
    Youngest,
    /// Abort transaction with fewest locks
    FewestLocks,
    /// Abort transaction with least work
    LeastWork,
}
```

**Algorithm:**
1. Build wait-for graph from lock manager
2. Detect cycles using DFS
3. Select victim based on strategy
4. Abort victim with `Error::Deadlock`
5. Victim retries automatically (up to max_retries)

### Timeout-Based Deadlock Prevention

Alternative to detection for high-contention workloads:

```rust
pub struct TimeoutConfig {
    /// Max time to wait for lock
    pub lock_timeout: Duration,
    /// Error on timeout vs retry
    pub timeout_behavior: TimeoutBehavior,
}

pub enum TimeoutBehavior {
    /// Retry transaction
    Retry,
    /// Return error to caller
    Error,
}
```

## Transaction Lifecycle

### State Machine

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum TransactionState {
    /// Building operations
    Active,
    /// Validating constraints
    Validating,
    /// Committing (WAL write)
    Committing,
    /// Committed successfully
    Committed,
    /// Rolling back
    RollingBack,
    /// Aborted
    Aborted,
}
```

### Lifecycle Flow

```
Active -> Validating -> Committing -> Committed
   |           |            |
   v           v            v
Abort()   Constraint    Rollback()
          Violation
```

### Implementation

```rust
pub struct Transaction {
    id: TransactionId,
    state: TransactionState,
    isolation: IsolationLevel,
    start_time: Instant,
    deadline: Instant,
    read_set: ReadSet,
    write_set: WriteSet,
    predicate_locks: Vec<PredicateLock>,
    savepoints: Vec<Savepoint>,
}

impl Transaction {
    /// Begin transaction
    pub async fn begin(config: TransactionConfig) -> Result<Self, Error> {
        let id = TransactionId::generate();
        let now = Instant::now();

        Ok(Self {
            id,
            state: TransactionState::Active,
            isolation: config.isolation_level,
            start_time: now,
            deadline: now + config.timeout,
            read_set: ReadSet::new(),
            write_set: WriteSet::new(),
            predicate_locks: Vec::new(),
            savepoints: Vec::new(),
        })
    }

    /// Commit transaction
    pub async fn commit(&mut self) -> Result<(), Error> {
        self.check_timeout()?;

        // Phase 1: Validation
        self.state = TransactionState::Validating;
        self.validate_constraints().await?;
        self.check_conflicts().await?;

        // Phase 2: Commit
        self.state = TransactionState::Committing;
        self.write_wal().await?;
        self.apply_changes().await?;
        self.release_locks().await?;

        self.state = TransactionState::Committed;
        Ok(())
    }

    /// Rollback transaction
    pub async fn rollback(&mut self) -> Result<(), Error> {
        self.state = TransactionState::RollingBack;
        self.undo_changes().await?;
        self.release_locks().await?;
        self.state = TransactionState::Aborted;
        Ok(())
    }

    fn check_timeout(&self) -> Result<(), Error> {
        if Instant::now() > self.deadline {
            return Err(Error::TransactionTimeout);
        }
        Ok(())
    }
}
```

## Savepoints

Nested rollback points within a transaction:

```rust
pub struct Savepoint {
    id: SavepointId,
    write_set_marker: usize,
    wal_position: Lsn,
}

impl Transaction {
    /// Create savepoint
    pub fn savepoint(&mut self, name: &str) -> SavepointId {
        let id = SavepointId::generate();
        self.savepoints.push(Savepoint {
            id: id.clone(),
            write_set_marker: self.write_set.len(),
            wal_position: self.current_lsn(),
        });
        id
    }

    /// Rollback to savepoint
    pub async fn rollback_to(&mut self, savepoint_id: &SavepointId) -> Result<(), Error> {
        let savepoint = self.savepoints
            .iter()
            .find(|sp| sp.id == *savepoint_id)
            .ok_or(Error::SavepointNotFound)?;

        // Truncate write set
        self.write_set.truncate(savepoint.write_set_marker);

        // Undo to WAL position
        self.undo_to(savepoint.wal_position).await?;

        // Remove subsequent savepoints
        self.savepoints.retain(|sp| sp.id != *savepoint_id);

        Ok(())
    }
}
```

## Automatic Retry

### Retryable Errors

```rust
impl Error {
    pub fn is_retryable(&self) -> bool {
        matches!(self,
            Error::Deadlock |
            Error::TransactionTimeout |
            Error::Conflict { .. } |
            Error::SerializableViolation
        )
    }
}
```

### Retry Logic

```rust
pub async fn with_transaction<F, Fut, T>(
    config: TransactionConfig,
    f: F,
) -> Result<T, Error>
where
    F: FnMut(&mut Transaction) -> Fut,
    Fut: Future<Output = Result<T, Error>>,
{
    let mut attempt = 0;
    let mut backoff = config.retry_backoff;

    loop {
        let mut tx = Transaction::begin(config.clone()).await?;

        match f(&mut tx).await {
            Ok(result) => {
                tx.commit().await?;
                return Ok(result);
            }
            Err(e) if e.is_retryable() && attempt < config.max_retries => {
                tx.rollback().await?;
                attempt += 1;
                tokio::time::sleep(backoff).await;
                backoff *= 2;
            }
            Err(e) => {
                tx.rollback().await?;
                return Err(e);
            }
        }
    }
}
```

## Error Model

```rust
#[derive(Debug, thiserror::Error)]
pub enum Error {
    #[error("Transaction timeout after {0:?}")]
    TransactionTimeout(Duration),

    #[error("Deadlock detected, transaction aborted")]
    Deadlock,

    #[error("Conflict detected: {conflict:?}")]
    Conflict { conflict: ConflictType },

    #[error("Serializable isolation violation")]
    SerializableViolation,

    #[error("Savepoint not found: {0}")]
    SavepointNotFound(SavepointId),

    #[error("Transaction already committed")]
    AlreadyCommitted,

    #[error("Transaction already aborted")]
    AlreadyAborted,

    #[error("Constraint violation: {0}")]
    ConstraintViolation(String),

    #[error("Storage error: {0}")]
    Storage(#[from] StorageError),
}
```

## Per-Mutation Configuration

```rust
#[derive(Debug, Clone)]
pub struct TransactionConfig {
    pub isolation_level: IsolationLevel,
    pub timeout: Duration,
    pub max_retries: u32,
    pub retry_backoff: Duration,
    pub read_only: bool,
}

// Usage in mutation macro
#[mutation(transaction = TransactionConfig {
    isolation_level: IsolationLevel::Snapshot,
    timeout: Duration::from_secs(10),
    max_retries: 5,
})]
async fn update_stats(ctx: &mut Ctx, args: Args) -> Result<Output, Error> {
    // ...
}
```

## Storage Backend Mapping

### PostgreSQL

| Orbit Concept | PostgreSQL |
|---------------|------------|
| Serializable | `SERIALIZABLE` with predicate locks |
| Snapshot | `REPEATABLE READ` |
| Read Committed | `READ COMMITTED` |
| Deadlock detection | Built-in deadlock detector |
| Savepoints | Native `SAVEPOINT` |

### SQLite

| Orbit Concept | SQLite |
|---------------|--------|
| Serializable | `SERIALIZABLE` (WAL mode) |
| Snapshot | `SERIALIZABLE` with snapshot |
| Read Committed | `READ COMMITTED` |
| Deadlock detection | Timeout-based (no detector) |
| Savepoints | Native `SAVEPOINT` |

### MySQL

| Orbit Concept | MySQL (InnoDB) |
|---------------|----------------|
| Serializable | `SERIALIZABLE` |
| Snapshot | `REPEATABLE READ` (MVCC) |
| Read Committed | `READ COMMITTED` |
| Deadlock detection | Built-in detector |
| Savepoints | Native `SAVEPOINT` |

## Monitoring

```rust
pub struct TransactionMetrics {
    /// Total transactions started
    pub started: Counter,
    /// Total committed
    pub committed: Counter,
    /// Total aborted
    pub aborted: Counter,
    /// Total retries
    pub retries: Counter,
    /// Deadlocks detected
    pub deadlocks: Counter,
    /// Timeout errors
    pub timeouts: Counter,
    /// Conflict errors by type
    pub conflicts: CounterVec<ConflictType>,
    /// Transaction duration histogram
    pub duration: Histogram,
    /// Time waiting for locks
    pub lock_wait_time: Histogram,
}
```

## Best Practices

1. **Use Serializable for critical operations** - Financial, inventory, user state changes
2. **Keep transactions short** - Minimize time between first read and commit
3. **Access resources in consistent order** - Prevents deadlocks
4. **Use Snapshot for read-heavy analytics** - Better concurrency
5. **Set appropriate timeouts** - Default 30s may be too long for user-facing operations
6. **Handle retryable errors** - Always wrap mutations in retry logic

## Testing

### Test Coverage Requirements

| Test Type | Target | Files |
|-----------|--------|-------|
| Unit Tests | 90%+ | `crates/transaction/src/**/*.test.rs` |
| Integration Tests | 100% | `crates/transaction/tests/integration_*.rs` |
| Concurrency Tests | All conflict types | `crates/transaction/tests/concurrency_*.rs` |
| Isolation Tests | All levels | `crates/transaction/tests/isolation_*.rs` |

### Test Requirements

#### ACID Tests

| ID | Description | Priority |
|----|-------------|----------|
| ACID-001 | Atomicity: All operations commit or none | Required |
| ACID-002 | Consistency: Valid state before and after | Required |
| ACID-003 | Isolation: Concurrent tx don't interfere | Required |
| ACID-004 | Durability: Committed tx survive crash | Required |

#### Isolation Level Tests

| ID | Description | Priority |
|----|-------------|----------|
| ISO-001 | Read Uncommitted allows dirty reads | Required |
| ISO-002 | Read Committed prevents dirty reads | Required |
| ISO-003 | Snapshot Isolation prevents non-repeatable reads | Required |
| ISO-004 | Snapshot Isolation prevents phantom reads | Required |
| ISO-005 | Serializable prevents all anomalies | Required |
| ISO-006 | Write skew detected in Serializable | Required |

#### Conflict Detection Tests

| ID | Description | Priority |
|----|-------------|----------|
| CONF-001 | Write-write conflict detected | Required |
| CONF-002 | Read-write conflict detected | Required |
| CONF-003 | Phantom conflict detected | Required |
| CONF-004 | Foreign key conflict detected | Required |
| CONF-005 | Unique constraint conflict detected | Required |

#### Deadlock Tests

| ID | Description | Priority |
|----|-------------|----------|
| DL-001 | Deadlock detected with cycle | Required |
| DL-002 | Victim selection works | Required |
| DL-003 | Timeout prevents infinite wait | Required |
| DL-004 | Wait-for graph built correctly | Required |

#### Retry Tests

| ID | Description | Priority |
|----|-------------|----------|
| RETRY-001 | Serialization failure triggers retry | Required |
| RETRY-002 | Max retries enforced | Required |
| RETRY-003 | Exponential backoff between retries | Required |
| RETRY-004 | Non-retryable errors fail fast | Required |

#### Savepoint Tests

| ID | Description | Priority |
|----|-------------|----------|
| SAVE-001 | Savepoint created successfully | Required |
| SAVE-002 | Rollback to savepoint works | Required |
| SAVE-003 | Nested savepoints handled | Required |
| SAVE-004 | Savepoint released on commit | Required |

### Test Vectors

```rust
/// Isolation anomaly test vectors
pub static ISOLATION_TESTS: &[IsolationTestCase] = &[
    IsolationTestCase {
        name: "dirty_read_blocked",
        level: IsolationLevel::ReadCommitted,
        anomaly: Anomaly::DirtyRead,
        expected: Blocked,
    },
    IsolationTestCase {
        name: "non_repeatable_read_blocked",
        level: IsolationLevel::SnapshotIsolation,
        anomaly: Anomaly::NonRepeatableRead,
        expected: Blocked,
    },
    IsolationTestCase {
        name: "write_skew_blocked",
        level: IsolationLevel::Serializable,
        anomaly: Anomaly::WriteSkew,
        expected: Blocked,
    },
];

/// Conflict test scenarios
pub static CONFLICT_SCENARIOS: &[ConflictScenario] = &[
    ConflictScenario {
        name: "concurrent_update_same_row",
        tx1: vec![Read("users", "1"), Write("users", "1")],
        tx2: vec![Read("users", "1"), Write("users", "1")],
        expected: Conflict(WriteWrite),
    },
    ConflictScenario {
        name: "read_skew",
        tx1: vec![Read("accounts", "1")],
        tx2: vec![Write("accounts", "1"), Write("accounts", "2"), Commit],
        tx1_continues: vec![Read("accounts", "2")],
        expected: InconsistentRead,
    },
];
```

### Example Test Implementations

#### Unit Test: Conflict Detection

```rust
#[cfg(test)]
mod conflict_tests {
    use super::*;

    /// Test: CONF-001 - Write-write conflict
    #[tokio::test]
    async fn test_write_write_conflict() {
        let db = TestDatabase::new().await;

        // Insert initial row
        db.execute("INSERT INTO users (id, name) VALUES ('1', 'Alice')").await;

        // Start two transactions
        let mut tx1 = db.begin_transaction().await;
        let mut tx2 = db.begin_transaction().await;

        // Both read
        tx1.query("SELECT * FROM users WHERE id = '1'").await.unwrap();
        tx2.query("SELECT * FROM users WHERE id = '1'").await.unwrap();

        // tx1 writes and commits
        tx1.execute("UPDATE users SET name = 'Bob' WHERE id = '1'").await.unwrap();
        tx1.commit().await.unwrap();

        // tx2 write should conflict
        let result = tx2.execute("UPDATE users SET name = 'Charlie' WHERE id = '1'").await;
        assert!(matches!(result, Err(Error::Conflict(_))));
    }

    /// Test: DL-001 - Deadlock detection
    #[tokio::test]
    async fn test_deadlock_detection() {
        let db = TestDatabase::new().await;

        db.execute("INSERT INTO users (id) VALUES ('1'), ('2')").await;

        let mut tx1 = db.begin_transaction().await;
        let mut tx2 = db.begin_transaction().await;

        // tx1 locks row 1
        tx1.execute("UPDATE users SET name = 'x' WHERE id = '1'").await.unwrap();

        // tx2 locks row 2
        tx2.execute("UPDATE users SET name = 'y' WHERE id = '2'").await.unwrap();

        // tx1 tries to lock row 2 (will wait)
        let tx1_future = tokio::spawn(async move {
            tx1.execute("UPDATE users SET name = 'z' WHERE id = '2'").await
        });

        // tx2 tries to lock row 1 (creates cycle, deadlock)
        let result = tx2.execute("UPDATE users SET name = 'w' WHERE id = '1'").await;

        // One should fail with deadlock
        assert!(matches!(result, Err(Error::Deadlock)));
    }
}
```

#### Integration Test: Isolation Levels

```rust
/// Test: ISO-003 - Snapshot Isolation
#[tokio::test]
async fn test_snapshot_isolation() {
    let db = TestDatabase::new().await;

    db.execute("INSERT INTO counters (id, value) VALUES ('1', 100)").await;

    let mut tx1 = db.begin_transaction()
        .isolation_level(IsolationLevel::SnapshotIsolation)
        .await;

    let mut tx2 = db.begin_transaction().await;

    // tx1 reads
    let val1: i64 = tx1.query("SELECT value FROM counters WHERE id = '1'")
        .await.unwrap()
        .get(0, "value");
    assert_eq!(val1, 100);

    // tx2 updates and commits
    tx2.execute("UPDATE counters SET value = 200 WHERE id = '1'").await.unwrap();
    tx2.commit().await.unwrap();

    // tx1 reads again - should see same value (snapshot)
    let val2: i64 = tx1.query("SELECT value FROM counters WHERE id = '1'")
        .await.unwrap()
        .get(0, "value");
    assert_eq!(val2, 100); // Snapshot isolation
}
```

### Mock Implementations

```rust
/// Mock transaction manager
pub struct MockTransactionManager {
    active: Arc<Mutex<HashMap<TxId, MockTransaction>>>,
    conflicts: Arc<Mutex<Vec<Conflict>>>,
}

impl TransactionManager for MockTransactionManager {
    async fn begin(&self, options: TransactionOptions) -> Result<Transaction, Error> {
        let tx = MockTransaction::new(options);
        let id = tx.id.clone();
        self.active.lock().await.insert(id, tx);
        Ok(Transaction::new(id, self))
    }

    async fn commit(&self, tx_id: TxId) -> Result<(), Error> {
        if let Some(tx) = self.active.lock().await.remove(&tx_id) {
            tx.commit().await
        } else {
            Err(Error::InvalidTransaction)
        }
    }
}
```

### Coverage Exclusions

- Metrics emission
- Debug logging
- Test utilities

## Related Specifications

- `runtime.md` - Transaction enforcement in runtime
- `api.md` - Mutation API
- `errors.md` - Error model (conflict codes)
- `sync_protocol.md` - Mutation responses
- `query_planner.md` - Query execution within transactions
- `testing_strategy.md` - Testing standards
- `schema_migrations.md` - Schema version affecting transactions
- `db_backends.md` - Backend-specific transaction mapping
