# Runtime and Determinism

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** Wasm runtime, storage

This document specifies the Wasm runtime, deterministic execution rules, and
host API surface for backend functions.

## Runtime Overview

- User code is compiled to WebAssembly (wasm32-wasip1).
- Functions are executed in a sandbox with a restricted host API.
- Deterministic execution is required for queries and mutations.

## Implementation Phases

### MVP (v0.1) - Core Features

These features are required for the initial release:

- Wasm runtime with fuel-based CPU limiting
- Query/Mutation/Action function types
- Core host APIs: db, auth, log, time, env, http (actions only)
- Determinism enforcement (network, filesystem, time, random)
- Basic resource limits (CPU, memory, payload size)
- Action retry policy (3 attempts with exponential backoff)

### v0.2 - Enhanced Features

Planned for the second release:

- Action timeout budgeting with outbound request tracking
- HTTP redirect following (max 3)
- Outbound request body limits (2MB)
- Guest stdout/stderr capture
- Enhanced error redaction

### v1.0 - Production Ready

Future enhancements:

- Optional JS isolate runtime (Deno/Core)
- Advanced resource monitoring
- Custom host API extensions

## Optional JS Isolate Compatibility (v1.0+)

**Status:** Optional - Not required for initial implementation
**Priority:** Low
**Target:** v1.0 or later

Some deployments may also support a JS isolate runtime for TypeScript user
code. If enabled, it must:

- Expose the same host APIs and error model as the Wasm runtime.
- Enforce identical determinism rules for queries and mutations.
- Respect the same limits and timeouts.
- Produce wire-compatible JSON ABI payloads.

## Function Types

- **Query**: read-only, deterministic, cacheable.
- **Mutation**: read/write, deterministic, transactional.
- **Action**: side effects allowed, not cacheable.
- **HTTP Action**: inbound HTTP handler, non-deterministic, not cached.

## Raw SQL Escape Hatch (Specified)
- Allowed only in actions.
- Must be explicitly enabled per deployment.
- Parameterized queries only; no string interpolation.
- Single-statement execution; multi-statement is rejected.
- Statement timeout and max rows enforced by the runtime.

## Determinism Rules

Queries and mutations MUST be deterministic:

- No outbound network calls.
- No filesystem access.
- No wall-clock time access (except `ctx.time`).
- No unseeded randomness.

Actions MAY perform side effects using host APIs.
Actions are non-transactional; write operations should be done via mutations.

## Action Semantics and Retries

- Actions are non-transactional; there is no rollback across external IO.
- Database writes inside actions must be performed via mutations (e.g.
  `ctx.run_mutation`). Direct writes through `db.insert/update/delete` are
  rejected.
- The client SDK and scheduler may retry actions on transient failures.
- Actions should be idempotent or use idempotency keys when calling external
  services.

Mutation retry policy (MVP):

- The runtime retries serialization failures up to 3 times with backoff.
- If conflicts persist, the mutation returns `conflict`.

Action timeout budgeting (v0.2):

- Actions have a total wall-time budget (see `limits_quotas.md`).
- Outbound HTTP calls must set explicit timeouts.
- The sum of outbound request time counts against the action budget.

## Host APIs

Core host services exposed to user code:

- `db`: read/write database operations.
- `auth`: identity information and claims.
- `log`: structured logging.
- `time`: deterministic clock per request.
- `env`: environment variables and deployment metadata.
- `http`: outbound requests (actions only).
- `storage`: file storage operations.
- `scheduler`: background jobs and cron.
- `search`: full-text search queries.
- `vector`: vector similarity search.

HTTP client rules (planned):

- Allowed methods: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`.
- Redirects: max 3, only to the same scheme.
- Max outbound request body: 2MB.

## WASM ABI

- Host functions use length-prefixed JSON payloads.
- The runtime provides `alloc` and `free` for linear memory.
- Errors are returned as structured JSON payloads.

## Resource Limits (Specified)
Limits are enforced per function invocation:

- CPU time and wall time caps.
- Memory caps.
- Concurrency limits per function type.
- Request payload and response size limits.

Enforcement details:

- Queries/mutations use CPU time (fuel) for deterministic budgeting.
- Actions use wall time and total outbound request time.
- Exceeding a limit aborts execution and returns `timeout` or
  `quota_exceeded` errors depending on the limit type.
- Hard limits terminate execution immediately; soft limits may emit warnings.

Wasm memory enforcement (planned):

- Linear memory is capped per invocation (e.g. 128MB).
- Exceeding memory limits aborts with `quota_exceeded`.

Exact limits are configurable per deployment tier.

## Logging

- Logs are captured per invocation.
- Logs are streamed to the developer console and optionally returned to clients.
- Structured logs include request id and function name.

Stdout/stderr (planned):

- Guest stdout/stderr are captured and emitted as log lines.
- Output is truncated after a size limit per invocation.

## Error Semantics

- User errors should use structured error types (validation, auth, conflict).
- Internal errors are redacted in production.
- Actions may return partial failure data.

See [errors.md](../12-reference/errors.md) for the canonical error payload.

## Sandbox Guarantees

- No raw system calls from user code.
- Host functions are the only escape hatches.
- Deterministic context objects are provided by the runtime.

## Testing

### Test Coverage Requirements

| Test Type | Target | Files |
|-----------|--------|-------|
| Unit Tests | 90%+ | `crates/runtime/src/**/*.test.rs` |
| Integration Tests | 100% host APIs | `crates/runtime/tests/integration_*.rs` |
| Determinism Tests | 100% rules | `crates/runtime/tests/determinism_*.rs` |
| Wasm Tests | All function types | `crates/runtime/tests/wasm_*.rs` |

### Test Requirements

#### Wasm Execution Tests

| ID | Description | Priority | Test Type |
|----|-------------|----------|-----------|
| RT-001 | Query function executes in sandbox | Required | Unit |
| RT-002 | Mutation function executes transactionally | Required | Unit |
| RT-003 | Action function allows HTTP calls | Required | Unit |
| RT-004 | HTTP action handles request/response | Required | Unit |
| RT-005 | Memory allocation works correctly | Required | Unit |
| RT-006 | Memory deallocation works correctly | Required | Unit |
| RT-007 | Guest stdout/stderr captured | Required | Unit |
| RT-008 | Module caching improves performance | Required | Integration |

#### Determinism Enforcement Tests

| ID | Description | Priority |
|----|-------------|----------|
| DET-001 | Network calls in query are rejected | Required |
| DET-002 | Filesystem access in query is rejected | Required |
| DET-003 | Wall-clock time access in query uses deterministic clock | Required |
| DET-004 | Random without seed is rejected in query | Required |
| DET-005 | Seeded random produces deterministic sequence | Required |
| DET-006 | Same input produces same output (query) | Required |
| DET-007 | Same input may produce different output (action) | Required |
| DET-008 | ctx.time returns deterministic value | Required |

#### Resource Limit Tests

| ID | Description | Priority |
|----|-------------|----------|
| LIM-001 | CPU time limit enforced (fuel exhaustion) | Required |
| LIM-002 | Wall time limit enforced | Required |
| LIM-003 | Memory limit enforced | Required |
| LIM-004 | Request payload size limit enforced | Required |
| LIM-005 | Response size limit enforced | Required |
| LIM-006 | Concurrency limit enforced | Required |
| LIM-007 | Soft limit warnings emitted | Medium |
| LIM-008 | Hard limit aborts execution | Required |

#### Host API Tests

| ID | Description | Priority |
|----|-------------|----------|
| API-001 | db.read returns correct data | Required |
| API-002 | db.write in mutation persists | Required |
| API-003 | db.write in action is rejected | Required |
| API-004 | auth returns correct identity | Required |
| API-005 | log captures structured output | Required |
| API-006 | time returns deterministic timestamp | Required |
| API-007 | http works in actions | Required |
| API-008 | http rejected in queries/mutations | Required |
| API-009 | scheduler enqueues jobs | Required |
| API-010 | storage operations work correctly | Required |

#### Action-Specific Tests

| ID | Description | Priority |
|----|-------------|----------|
| ACT-001 | ctx.run_mutation invokes mutation | Required |
| ACT-002 | Action handles external service failure | Required |
| ACT-003 | Action timeout budget enforced | Required |
| ACT-004 | HTTP redirect following works | Required |
| ACT-005 | HTTP max redirect limit enforced | Required |
| ACT-006 | Outbound request body size limit enforced | Required |
| ACT-007 | HTTP timeout enforced | Required |

#### Error Handling Tests

| ID | Description | Priority |
|----|-------------|----------|
| ERR-001 | User errors return structured type | Required |
| ERR-002 | Internal errors redacted in production | Required |
| ERR-003 | Timeout errors return correct code | Required |
| ERR-004 | Quota exceeded errors return correct code | Required |
| ERR-005 | Panic in guest handled gracefully | Required |
| ERR-006 | Invalid Wasm rejected | Required |

### Test Vectors

```rust
/// Determinism test vectors
pub static DETERMINISM_TESTS: &[DeterminismTestCase] = &[
    DeterminismTestCase {
        name: "query_with_deterministic_clock",
        function_type: FunctionType::Query,
        code: r#"
            export function main() {
                return { time: Date.now() };
            }
        "#,
        expected: DeterminismResult::Deterministic,
    },
    DeterminismTestCase {
        name: "query_with_random_rejected",
        function_type: FunctionType::Query,
        code: r#"
            export function main() {
                return { value: Math.random() };
            }
        "#,
        expected: DeterminismResult::Violation("unseeded_random"),
    },
    DeterminismTestCase {
        name: "query_with_fetch_rejected",
        function_type: FunctionType::Query,
        code: r#"
            export async function main() {
                const resp = await fetch("https://example.com");
                return resp.text();
            }
        "#,
        expected: DeterminismResult::Violation("network_access"),
    },
];

/// Resource limit test vectors
pub static RESOURCE_LIMIT_TESTS: &[ResourceLimitTestCase] = &[
    ResourceLimitTestCase {
        name: "cpu_time_exceeded",
        function: r#"
            export function main() {
                while (true) {} // Infinite loop
            }
        "#,
        limit: ResourceLimit::CpuTime(Duration::from_millis(100)),
        expected_result: LimitResult::Exceeded,
        expected_error: "timeout",
    },
    ResourceLimitTestCase {
        name: "memory_limit_exceeded",
        function: r#"
            export function main() {
                const big = [];
                while (true) {
                    big.push(new Array(1000000).fill(0));
                }
            }
        "#,
        limit: ResourceLimit::Memory(1024 * 1024 * 10), // 10MB
        expected_result: LimitResult::Exceeded,
        expected_error: "quota_exceeded",
    },
];
```

### Example Test Implementations

#### Unit Test: Determinism Enforcement

```rust
#[cfg(test)]
mod determinism_tests {
    use super::*;

    /// Test: DET-001, DET-002 - Network and filesystem access rejected
    #[test]
    fn test_query_rejects_network_access() {
        let runtime = TestRuntime::new();
        let query = r#"
            export async function main() {
                return fetch("https://example.com");
            }
        "#;

        let result = runtime.execute_query(query, json!({}));

        assert!(result.is_err());
        assert!(matches!(
            result.unwrap_err(),
            RuntimeError::DeterminismViolation {
                violation: DeterminismViolation::NetworkAccess,
                ..
            }
        ));
    }

    /// Test: DET-005 - Seeded random is deterministic
    #[test]
    fn test_seeded_random_deterministic() {
        let runtime = TestRuntime::new();
        let query = r#"
            export function main() {
                const rng = new SeededRandom(12345);
                return {
                    a: rng.next(),
                    b: rng.next(),
                    c: rng.next(),
                };
            }
        "#;

        // Same seed produces same sequence
        let result1 = runtime.execute_query(query, json!({})).unwrap();
        let result2 = runtime.execute_query(query, json!({})).unwrap();

        assert_eq!(result1, result2);
    }

    /// Test: LIM-001 - CPU time limit enforced
    #[test]
    fn test_cpu_time_limit_enforced() {
        let runtime = TestRuntime::with_config(RuntimeConfig {
            cpu_time_limit: Duration::from_millis(100),
            ..Default::default()
        });

        let query = r#"
            export function main() {
                let sum = 0;
                for (let i = 0; i < 1000000000; i++) {
                    sum += i;
                }
                return sum;
            }
        "#;

        let result = runtime.execute_query(query, json!({}));

        assert!(result.is_err());
        assert!(matches!(
            result.unwrap_err(),
            RuntimeError::Timeout { .. }
        ));
    }
}
```

#### Integration Test: Host APIs

```rust
/// Integration test: API-001, API-002 - Database operations
#[tokio::test]
async fn test_database_host_api() {
    let (runtime, db) = TestRuntime::with_test_db().await;

    // Seed test data
    db.execute("INSERT INTO users (id, name) VALUES ('1', 'Alice')")
        .await
        .unwrap();

    let query = r#"
        export async function main(ctx) {
            const user = await ctx.db.get("users", "1");
            return user;
        }
    "#;

    let result = runtime.execute_query(query, json!({})).await.unwrap();

    assert_eq!(result["name"], "Alice");
}

/// Integration test: DET-003 - Deterministic time
#[tokio::test]
async fn test_deterministic_time() {
    let runtime = TestRuntime::new();

    let query = r#"
        export function main(ctx) {
            return {
                time1: ctx.time.now(),
                time2: ctx.time.now(),
                epoch: ctx.time.epoch(),
            };
        }
    "#;

    // Set deterministic time
    let test_time = Timestamp::from_millis(1705312800000);
    let result = runtime
        .with_time(test_time)
        .execute_query(query, json!({}))
        .await
        .unwrap();

    // Time should be deterministic within the request
    assert_eq!(result["time1"], result["time2"]);
    assert_eq!(result["epoch"], test_time.as_millis());
}
```

#### Wasm Test: Module Execution

```rust
/// Test: RT-001, RT-005 - Wasm execution and memory
#[test]
fn test_wasm_module_execution() {
    let engine = WasmEngine::new();

    // Simple add function
    let wasm = wat::parse_str(r#"
        (module
            (func $add (param i32 i32) (result i32)
                local.get 0
                local.get 1
                i32.add)
            (export "add" (func $add))
        )
    "#).unwrap();

    let module = engine.compile(&wasm).unwrap();
    let instance = engine.instantiate(&module).unwrap();

    let result: i32 = instance.call("add", (1, 2)).unwrap();
    assert_eq!(result, 3);
}

/// Test: RT-008 - Module caching
#[test]
fn test_module_caching() {
    let cache = ModuleCache::new();
    let wasm = create_test_wasm();

    // First compilation
    let start = Instant::now();
    let module1 = cache.get_or_compile(&wasm).unwrap();
    let compile_time = start.elapsed();

    // Second should be cached
    let start = Instant::now();
    let module2 = cache.get_or_compile(&wasm).unwrap();
    let cached_time = start.elapsed();

    assert!(Arc::ptr_eq(&module1, &module2));
    assert!(cached_time < compile_time / 10); // At least 10x faster
}
```

### Mock Implementations

```rust
/// Mock runtime for testing
pub struct MockRuntime {
    determinism_checker: DeterminismChecker,
    resource_monitor: ResourceMonitor,
    host_apis: MockHostApis,
}

impl MockRuntime {
    pub fn with_determinism_enforced(self) -> Self {
        self.determinism_checker.set_mode(EnforcementMode::Strict);
        self
    }

    pub fn with_time(mut self, time: Timestamp) -> Self {
        self.host_apis.time.set_fixed(time);
        self
    }
}

/// Mock host API implementations
pub struct MockHostApis {
    pub db: MockDatabase,
    pub auth: MockAuth,
    pub time: MockTime,
    pub http: MockHttpClient,
}
```

### Property Tests

```rust
use proptest::prelude::*;

/// Property: Query results are deterministic for same input
proptest! {
    #[test]
    fn prop_query_determinism(
        input in arb_json_value()
    ) {
        let runtime = TestRuntime::new();
        let query = create_identity_query();

        let result1 = runtime.execute_query(&query, input.clone()).unwrap();
        let result2 = runtime.execute_query(&query, input).unwrap();

        prop_assert_eq!(result1, result2);
    }
}

/// Property: Resource usage within limits
proptest! {
    #[test]
    fn prop_resource_limits_enforced(
        iterations in 1..1000u32
    ) {
        let runtime = TestRuntime::with_limits(ResourceLimits {
            cpu_time: Duration::from_secs(1),
            memory: 1024 * 1024 * 100, // 100MB
        });

        let query = format!(
            r#"export function main() {{
                let sum = 0;
                for (let i = 0; i < {}; i++) {{
                    sum += i;
                }}
                return sum;
            }}"#,
            iterations
        );

        let result = runtime.execute_query(&query, json!({}));

        // Should either succeed or hit resource limit gracefully
        prop_assert!(
            result.is_ok() ||
            matches!(result.unwrap_err(),
                RuntimeError::Timeout { .. } |
                RuntimeError::QuotaExceeded { .. }
            )
        );
    }
}
```

### Coverage Exclusions

- Debug/trace logging statements
- Metrics emission
- Panic messages (converted to errors)
- Test helper code

## Related Specifications

- `determinism.md` - Determinism rules (single source of truth)
- `runtime_abi.md` - Wasm host function interface
- `api.md` - User-facing API
- `errors.md` - Error model
- `sync_protocol.md` - Client/server protocol
- `transaction_semantics.md` - Transaction semantics
- `query_planner.md` - Query optimization
- `result_caching.md` - Query result caching
- `testing_strategy.md` - Testing standards
