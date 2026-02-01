# Determinism Specification

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** Runtime, API surface

This document is the **authoritative source** for determinism rules in the Orbit system. All other documents reference this specification.

## Overview

Determinism ensures that queries and mutations produce the same results given the same inputs and database state. This enables:
- **Caching**: Query results can be safely cached
- **Consistency**: All clients see the same state
- **Reproducibility**: Bugs can be replayed and debugged
- **Testing**: Deterministic tests are reliable

## Function Types and Determinism

| Function Type | Deterministic | Can Cache | Has Side Effects |
|---------------|---------------|-----------|------------------|
| `Query` | ✅ Yes | ✅ Yes | ❌ No |
| `Mutation` | ✅ Yes | ❌ No (writes) | ✅ Yes (db only) |
| `Action` | ❌ No | ❌ No | ✅ Yes (any) |
| `HttpAction` | ❌ No | ❌ No | ✅ Yes (any) |

## Determinism Rules (Queries and Mutations)

The following operations are **FORBIDDEN** in queries and mutations:

### 1. Network Operations
- ❌ Outbound HTTP/HTTPS requests
- ❌ Raw socket connections
- ❌ DNS lookups (use pre-resolved addresses)
- ❌ WebSocket client connections

### 2. File System Access
- ❌ Reading files (use `env` for config)
- ❌ Writing files
- ❌ Directory traversal
- ❌ File metadata queries

### 3. Time and Randomness
- ❌ Wall-clock time (`std::time::SystemTime::now()`)
- ❌ Monotonic time (`std::time::Instant::now()`)
- ❌ Unseeded random number generation
- ❌ UUID generation (use `ctx.time` + deterministic ID)

**Allowed**: `ctx.time` returns a deterministic timestamp fixed at request start

### 4. Environment and System
- ❌ Environment variable access (use `ctx.env`)
- ❌ Process information
- ❌ System calls
- ❌ Hardware queries

### 5. External Services
- ❌ Database connections outside `ctx.db`
- ❌ Cache access outside host APIs
- ❌ Message queue access
- ❌ Email sending

## Allowed Operations (Queries and Mutations)

The following operations are **PERMITTED**:

### Database Operations
- ✅ `ctx.db.table::<T>()` - Read from tables
- ✅ `ctx.db.get(id)` - Fetch by ID
- ✅ `ctx.db.insert(value)` - Insert records (mutations only)
- ✅ `ctx.db.update(id, value)` - Update records (mutations only)
- ✅ `ctx.db.delete(id)` - Delete records (mutations only)

### Host-Provided Context
- ✅ `ctx.time.now()` - Deterministic timestamp
- ✅ `ctx.auth.user_id()` - Current user identity
- ✅ `ctx.auth.token_claim(name)` - JWT claims
- ✅ `ctx.env.var(name)` - Environment variables
- ✅ `ctx.log.info(msg)` - Structured logging

### Pure Computations
- ✅ Mathematical operations
- ✅ String manipulation
- ✅ Data structure operations
- ✅ JSON serialization/deserialization

## Action Non-Determinism

Actions **MAY** perform non-deterministic operations:

```rust
#[action]
pub async fn send_webhook(ctx: Ctx, url: String, data: Value) -> Result<()> {
    // Allowed: HTTP request
    let response = ctx.http.post(&url, &data).await?;

    // Allowed: Current time
    let now = std::time::SystemTime::now();

    // Allowed: Random numbers
    let random_id = rand::random::<u64>();

    // Allowed: Write via mutation (not direct db write)
    ctx.run_mutation("logs:record_webhook", json!({
        "url": url,
        "status": response.status(),
        "timestamp": now,
        "random_id": random_id
    })).await?;

    Ok(())
}
```

## Enforcement

### Compile-Time (Planned)
- `#[query]` and `#[mutation]` macros reject async functions
- Type system prevents `ctx.http` access in queries/mutations
- Lint rules for forbidden imports (`std::net`, `std::fs`, etc.)

### Runtime (Required)
- WASI syscalls filtered by capability
- Network access blocked at sandbox level
- File system access blocked
- Clock access intercepted and rejected

### Host API Design
All host APIs that could be non-deterministic are gated:

```rust
impl Ctx<'_> {
    // Available in all function types
    pub fn db(&self) -> &Db;
    pub fn auth(&self) -> &Auth;
    pub fn time(&self) -> &Clock;  // Deterministic
    pub fn env(&self) -> &Env;
    pub fn log(&self) -> &Logger;

    // Only available in actions
    #[action_only]
    pub fn http(&self) -> &Http;

    #[action_only]
    pub fn storage(&self) -> &Storage;

    #[action_only]
    pub fn scheduler(&self) -> &Scheduler;
}
```

## Testing for Determinism

### Property-Based Tests
```rust
#[test]
fn query_is_deterministic() {
    let ctx = TestCtx::new()
        .with_seed_data(seed_projects())
        .at_time(1234567890);  // Fixed timestamp

    // Same inputs should produce same outputs
    let result1 = list_projects(ctx.clone(), 10);
    let result2 = list_projects(ctx.clone(), 10);

    assert_eq!(result1, result2);
}
```

### Fuzzing
- Random inputs with fixed seed
- Verify output consistency across runs
- Detect sources of non-determinism

## Debugging Non-Determinism

When a query produces different results:

1. **Check for**: `std::time::SystemTime::now()`
2. **Check for**: `rand::random()` or `thread_rng()`
3. **Check for**: `std::collections::HashMap` iteration order
4. **Check for**: `async` operations
5. **Check for**: External crate dependencies

### Tools
- Determinism checker: Records all host calls
- Replay debugger: Re-executes with same inputs
- Diff viewer: Compares execution traces

## Related Specifications

- `api.md` - Function types and context API
- `runtime.md` - Wasm runtime and sandboxing
- `runtime_abi.md` - Host function signatures
- `testing.md` - Testing harness for determinism

---

**Note**: This document is the single source of truth. If other documents contradict this specification, this document takes precedence.
