# Testing Strategy and Documentation Standards

**Status:** Ready for Implementation
**Priority:** High
**Dependencies:** testing.md, testing_harness_spec.md

This document defines how testing is documented for each feature in the Orbit system, ensuring comprehensive test coverage with clear traceability.

## Testing Philosophy

Every feature in Orbit must have documented test requirements covering:
1. **Unit Tests** - Isolated component testing
2. **Integration Tests** - Component interaction testing
3. **System Tests** - End-to-end feature validation
4. **Property Tests** - Invariant-based testing
5. **Performance Tests** - Load and stress testing (where applicable)

## Documentation Structure

### 1. Feature Specification Template

Every feature specification document should include a **Testing** section:

```markdown
## Testing

### Test Coverage Requirements

| Test Type | Coverage Target | Critical Paths |
|-----------|----------------|----------------|
| Unit Tests | 90%+ | All public APIs |
| Integration Tests | 100% | Cross-component interactions |
| System Tests | 100% | End-to-end workflows |
| Property Tests | Core invariants | State machines |

### Test Categories

#### Unit Tests
- **File**: `crates/<crate>/src/<module>.test.rs`
- **Focus**: Single function/component isolation
- **Mocking**: External dependencies mocked
- **Examples**:
  - Token validation with various claim combinations
  - Rate limit bucket calculations
  - Query plan cost estimation

#### Integration Tests
- **File**: `crates/<crate>/tests/integration_<feature>.rs`
- **Focus**: Component interactions
- **Examples**:
  - Auth provider with token service
  - Scheduler with database backend
  - Gateway with rate limiter

#### System Tests
- **File**: `tests/system/<feature>_test.rs`
- **Focus**: Full feature workflows
- **Examples**:
  - Complete authentication flow
  - End-to-end query subscription
  - Migration application and rollback

#### Property Tests
- **File**: `crates/<crate>/tests/property_<feature>.rs`
- **Focus**: Invariant preservation
- **Tool**: `proptest` or `quickcheck`
- **Examples**:
  - Parser round-trip properties
  - Serialization invariance
  - Cache consistency

### Test Vectors

Document specific test cases as vectors:

```rust
/// Test vector: Rate limit burst handling
pub const RATE_LIMIT_BURST_TESTS: &[RateLimitTestCase] = &[
    RateLimitTestCase {
        name: "single_burst_within_capacity",
        requests: 10,
        window_ms: 1000,
        burst_size: 10,
        expected_allowed: 10,
    },
    RateLimitTestCase {
        name: "burst_exceeds_capacity",
        requests: 15,
        window_ms: 1000,
        burst_size: 10,
        expected_allowed: 10,
        expected_rejected: 5,
    },
];
```

### Edge Cases and Failure Modes

Document all edge cases that must be tested:

| Edge Case | Test Type | Expected Behavior |
|-----------|-----------|-------------------|
| Empty input | Unit | Graceful error handling |
| Maximum size | Unit | Resource limit enforcement |
| Concurrent access | Integration | No race conditions |
| Network partition | System | Circuit breaker activation |
| Invalid state | Property | Invariant preservation |

### Snapshot Tests (where applicable)

```rust
// Document snapshot test expectations
#[test]
fn test_query_explain_output() {
    let plan = generate_plan("SELECT * FROM users WHERE age > 18");
    insta::assert_debug_snapshot!(plan);
}
```
```

### 2. Test Documentation Levels

#### Level 1: Feature Specification (In feature docs)

Document WHAT needs testing:

```markdown
## Testing Requirements

### Functional Requirements
- [ ] TR-001: Query planner must select optimal index for equality filter
- [ ] TR-002: Query planner must estimate costs within 20% of actual
- [ ] TR-003: Query planner must handle 1000+ table joins without stack overflow

### Performance Requirements
- [ ] PR-001: Plan generation < 10ms for queries with < 50 nodes
- [ ] PR-002: Memory usage < 100MB for complex queries

### Reliability Requirements
- [ ] RR-001: Planner must not panic on malformed input
- [ ] RR-002: Statistics must be cached for 1 minute minimum
```

#### Level 2: Test Plan (Separate `testing/<feature>_test_plan.md`)

Document HOW testing is implemented:

```markdown
# Query Planner Test Plan

## Test Structure

### Unit Tests (`crates/query_planner/src/optimizer_test.rs`)

#### Index Selection Tests
```rust
#[test]
fn test_selects_primary_index_for_id_filter() {
    // Given: Table with primary key index
    let table = create_table("users");
    let query = parse("SELECT * FROM users WHERE id = 'abc'");

    // When: Plan is generated
    let plan = planner.plan(query);

    // Then: Uses primary index
    assert!(matches!(plan.scan, ScanType::Index(IndexType::Primary)));
}
```

### Integration Tests (`crates/query_planner/tests/integration_cost_model.rs`)

```rust
#[test]
fn test_cost_model_accuracy() {
    // Tests that cost estimates correlate with actual execution time
}
```

### System Tests (`tests/system/query_planner_e2e.rs`)

```rust
#[test]
fn test_complex_query_planning() {
    // End-to-end with real database
}
```

## Coverage Report

| Module | Line Coverage | Branch Coverage |
|--------|---------------|-----------------|
| optimizer.rs | 95% | 88% |
| cost_model.rs | 92% | 85% |
| statistics.rs | 90% | 82% |
```

#### Level 3: Test Implementation (In code)

Document test rationale with comments:

```rust
/// Test: rate_limiter_burst_capacity
///
/// Verifies that the token bucket correctly allows bursts up to capacity
/// while maintaining the rate limit over time.
///
/// Related Requirements:
/// - TR-001: Burst capacity enforcement
/// - RR-001: No negative token counts
#[tokio::test]
async fn test_burst_capacity() {
    let limiter = create_limiter(RateLimit {
        requests: 100,
        window: Duration::from_secs(60),
        burst: 10,
    });

    // All 10 burst requests should succeed immediately
    for i in 0..10 {
        let result = limiter.check(key).await;
        assert!(result.is_allowed(), "Request {} should be allowed", i);
    }

    // 11th request should be denied (burst exhausted)
    let result = limiter.check(key).await;
    assert!(!result.is_allowed(), "11th request should be denied");
}
```

### 3. Test Category Definitions

#### Conformance Tests

Verify feature meets specification:

```rust
/// Specification Reference: `sync_protocol.md` section 4.2
/// Test: Server must send `Transition` message after `Subscribe`
#[test]
fn test_server_sends_transition_on_subscribe() {
    let mut server = TestServer::new();
    let client = server.connect();

    client.send(Subscribe { query: "getUsers" });

    let response = client.recv_timeout(Duration::from_secs(5));
    assert!(matches!(response, Message::Transition(_)));
}
```

#### Robustness Tests

Verify graceful handling of bad input:

```rust
/// Test: Parser must not panic on malformed input
#[test]
fn test_parser_handles_malformed_json() {
    let malformed_inputs = vec![
        "{ invalid json }",
        "{ \"incomplete": }",
        "{ \"nested\": { }", // Unclosed
        "", // Empty
        "\x00\x01\x02", // Binary garbage
    ];

    for input in malformed_inputs {
        let result = parse_query(input);
        assert!(
            matches!(result, Err(ParseError::InvalidSyntax(_))),
            "Should return error, not panic, for: {:?}",
            input
        );
    }
}
```

#### Concurrency Tests

Verify thread safety:

```rust
/// Test: Connection pool is thread-safe
#[tokio::test]
async fn test_connection_pool_concurrent_access() {
    let pool = create_pool(10);
    let mut handles = vec![];

    // Spawn 100 concurrent acquires
    for _ in 0..100 {
        let pool = pool.clone();
        handles.push(tokio::spawn(async move {
            let conn = pool.acquire().await.unwrap();
            // Hold connection briefly
            tokio::time::sleep(Duration::from_millis(10)).await;
            drop(conn);
        }));
    }

    // All should complete without deadlock
    for handle in handles {
        handle.await.unwrap();
    }
}
```

#### Fuzz Tests

Discover edge cases:

```rust
/// Fuzz test: Query parser handles arbitrary input
#[cfg(fuzzing)]
fn fuzz_query_parser(data: &[u8]) {
    if let Ok(s) = std::str::from_utf8(data) {
        // Should not panic
        let _ = parse_query(s);
    }
}
```

### 4. Test Traceability Matrix

Create a mapping between requirements and tests:

```markdown
## Traceability Matrix

| Requirement ID | Description | Unit Test | Integration Test | System Test |
|----------------|-------------|-----------|------------------|-------------|
| AUTH-001 | JWT validation | `test_valid_jwt` | `test_auth_flow` | `test_e2e_login` |
| AUTH-002 | Token expiry | `test_expired_token` | - | `test_session_timeout` |
| AUTH-003 | Rate limiting | `test_rate_limit` | `test_auth_rate_limit` | `test_brute_force` |
| GATEWAY-001 | Request routing | `test_route_match` | `test_route_dispatch` | `test_end_to_end` |
```

### 5. Testing Documentation Checklist

Every feature document should include:

```markdown
## Testing Checklist

### Unit Tests
- [ ] Happy path scenarios
- [ ] Input validation
- [ ] Error conditions
- [ ] Boundary conditions
- [ ] Null/empty inputs
- [ ] Maximum size inputs

### Integration Tests
- [ ] Component interactions
- [ ] Database transactions
- [ ] External service mocks
- [ ] Failure propagation

### System Tests
- [ ] End-to-end workflow
- [ ] Performance baseline
- [ ] Resource cleanup
- [ ] State consistency

### Property Tests
- [ ] Round-trip invariants
- [ ] State machine transitions
- [ ] Concurrent access
- [ ] Resource limits
```

## Examples by Feature Type

### Example 1: Storage Backend

```markdown
## Testing: SQLite Backend

### Unit Tests
Test file: `crates/storage/tests/sqlite_backend_test.rs`

#### Connection Management
- [ ] `test_connection_pool_creation` - Pool initializes with correct size
- [ ] `test_connection_reuse` - Connections returned to pool are reused
- [ ] `test_connection_timeout` - Acquire times out after configured duration
- [ ] `test_connection_health_check` - Unhealthy connections are recreated

#### Query Execution
- [ ] `test_simple_select` - Basic query returns correct results
- [ ] `test_parameterized_query` - Parameters are properly escaped
- [ ] `test_transaction_commit` - Committed changes persist
- [ ] `test_transaction_rollback` - Rolled back changes are reverted
- [ ] `test_concurrent_transactions` - Isolation is maintained

#### Error Handling
- [ ] `test_syntax_error` - SQL syntax errors return proper error type
- [ ] `test_constraint_violation` - Unique constraint violations are detected
- [ ] `test_deadlock_detection` - Deadlocks are resolved by timeout

### Integration Tests
Test file: `crates/storage/tests/sqlite_integration_test.rs`

- [ ] `test_schema_migration` - Migrations apply correctly
- [ ] `test_backup_restore` - Backup and restore workflow
- [ ] `test_wal_mode` - Write-ahead logging functions correctly

### Performance Tests
- [ ] `test_insert_throughput` - 10k inserts/second minimum
- [ ] `test_query_latency` - Simple queries < 5ms p99
- [ ] `test_concurrent_readers` - 100 concurrent readers
```

### Example 2: Sync Protocol

```markdown
## Testing: Sync Protocol

### Unit Tests (Client)
Test file: `packages/sync/src/protocol_test.ts`

#### Message Serialization
- [ ] `testSubscribeSerialization` - Subscribe message serializes correctly
- [ ] `testTransitionDeserialization` - Transition message parses correctly
- [ ] `testUnknownMessageHandling` - Unknown message types handled gracefully

#### State Machine
- [ ] `testConnectingToConnected` - State transition on successful connect
- [ ] `testReconnectBackoff` - Exponential backoff on reconnection
- [ ] `testHeartbeatTimeout` - Timeout triggers reconnect

### Integration Tests
Test file: `crates/sync/tests/protocol_integration_test.rs`

- [ ] `test_client_server_handshake` - Full connection handshake
- [ ] `test_subscription_sync` - Query subscription and updates
- [ ] `test_reconnection_state_replay` - State replay after reconnect
- [ ] `test_concurrent_subscriptions` - Multiple subscriptions per connection

### System Tests
Test file: `tests/system/sync_e2e_test.rs`

- [ ] `test_realtime_updates` - Changes propagate in real-time
- [ ] `test_offline_reconnect` - Client reconnects after network loss
- [ ] `test_large_result_set` - Handles queries returning 100k+ rows

### Compatibility Tests
- [ ] `test_protocol_version_negotiation` - Version fallback works
- [ ] `test_backward_compatibility` - Old clients work with new server
```

### Example 3: Authentication

```markdown
## Testing: Magic Link Authentication

### Unit Tests
Test file: `crates/auth/tests/magic_link_test.rs`

#### Token Generation
- [ ] `test_token_entropy` - Tokens have 128+ bits entropy
- [ ] `test_token_uniqueness` - Generated tokens are unique
- [ ] `test_token_format` - Tokens match expected format

#### Token Validation
- [ ] `test_valid_token_accepted` - Valid token authenticates user
- [ ] `test_expired_token_rejected` - Expired token returns error
- [ ] `test_used_token_rejected` - Single-use tokens can't be reused
- [ ] `test_revoked_token_rejected` - Revoked tokens are invalid
- [ ] `test_malformed_token_rejected` - Malformed tokens return error

#### Rate Limiting
- [ ] `test_email_rate_limit` - Limits requests per email
- [ ] `test_ip_rate_limit` - Limits requests per IP
- [ ] `test_rate_limit_headers` - Returns correct retry-after

### Integration Tests
Test file: `crates/auth/tests/magic_link_integration_test.rs`

- [ ] `test_full_flow` - Request link → Click → Authenticated
- [ ] `test_email_rendering` - Email renders correctly
- [ ] `test_existing_user` - Links work for existing users
- [ ] `test_new_user` - Links create new user accounts

### Security Tests
- [ ] `test_timing_attack_resistance` - Equal timing for valid/invalid
- [ ] `test_enumeration_prevention` - Same response for exist/non-exist
- [ ] `test_csrf_protection` - State parameter validated
```

## Test Organization

### Directory Structure

```
crates/
├── auth/
│   ├── src/
│   │   ├── lib.rs
│   │   └── token.rs
│   └── tests/
│       ├── unit/                    # Unit tests
│       │   ├── token_test.rs
│       │   └── validation_test.rs
│       ├── integration/             # Integration tests
│       │   ├── provider_integration_test.rs
│       │   └── flow_integration_test.rs
│       └── fixtures/                # Test data
│           ├── tokens.json
│           └── users.sql
└── storage/
    └── tests/
        ├── property/                # Property-based tests
        │   └── consistency_test.rs
        └── benches/                 # Benchmarks
            └── query_bench.rs

tests/
├── system/                          # End-to-end tests
│   ├── auth_flow_test.rs
│   ├── query_execution_test.rs
│   └── sync_protocol_test.rs
├── fuzz/                            # Fuzz targets
│   └── parser_fuzz.rs
└── performance/                     # Load tests
    └── throughput_test.rs
```

## Testing Tools and Standards

### Required Tools

| Tool | Purpose | Configuration |
|------|---------|---------------|
| `cargo test` | Unit/integration tests | Standard |
| `cargo nextest` | Faster test runner | `nextest.toml` |
| `cargo tarpaulin` | Coverage reporting | 90% threshold |
| `proptest` | Property testing | `proptest-regressions/` |
| `criterion` | Benchmarks | `benches/` directory |
| `insta` | Snapshot testing | `.snap` files |

### Coverage Requirements

```toml
# tarpaulin.toml
[profile.default]
fail-under = 90
exclude-files = ["tests/*", "**/test*.rs"]
line-coverage = true
branch-coverage = true
```

### Test Naming Conventions

```rust
// Pattern: test_<unit>_<scenario>_<expected_result>

// Good
#[test]
fn test_rate_limiter_burst_capacity_exceeded() {}

#[test]
fn test_query_planner_selects_index_for_equality_filter() {}

#[test]
async fn test_websocket_reconnects_on_connection_lost() {}

// Bad
#[test]
fn test1() {}

#[test]
fn it_works() {}
```

## CI Integration

### Test Stages

```yaml
# .github/workflows/test.yml
stages:
  - unit-tests
  - integration-tests
  - system-tests
  - coverage-report
  - benchmark-check

unit-tests:
  script:
    - cargo nextest run --lib

integration-tests:
  script:
    - cargo nextest run --test '*'

system-tests:
  script:
    - cargo test --test system*

coverage-report:
  script:
    - cargo tarpaulin --out Xml
    - bash <(curl -s https://codecov.io/bash)

benchmark-check:
  script:
    - cargo bench -- --baseline main
```

## Related Documents

- `testing.md` - Testing overview and philosophy
- `testing_harness_spec.md` - Test harness implementation
- `testing_snapshots.md` - Snapshot testing specifics
- `load_testing.md` - Performance testing
- `system_udf_testing.md` - UDF testing
