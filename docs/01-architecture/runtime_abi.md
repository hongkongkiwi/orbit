# Runtime ABI

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** Runtime, Wasm sandbox

This document specifies the complete Wasm ABI between the host runtime and
guest modules, including memory management, host function signatures, and
the JSON envelope protocol.

## Overview

The ABI defines how the host (Rust runtime) communicates with the guest
(user's Wasm module compiled from Rust or other languages).

```
┌─────────────┐         ┌─────────────────┐
│ Host Runtime│ ──────► │   Guest Wasm    │
│   (Rust)    │  WASM   │  (User Code)    │
│             │ ◄────── │                 │
└─────────────┘  ABI    └─────────────────┘
```

## Memory Management

### Guest-Provided Functions

The guest must export two functions for linear memory management:

```wat
;; Allocate memory in the guest
;; Returns: pointer to allocated memory (or 0 on failure)
(func $alloc (param $size i32) (result i32))

;; Free previously allocated memory
(func $free (param $ptr i32))
```

### Memory Layout

```
┌─────────────────────────────────────┐
│  Stack (grows down)                 │
├─────────────────────────────────────┤
│  Heap (grows up)                    │
├─────────────────────────────────────┤
│  Data / Static                      │
├─────────────────────────────────────┤
│  Guest-Reserved (if any)            │
└─────────────────────────────────────┘
```

- Linear memory maximum: 128MB (configurable per deployment)
- Page size: 64KB
- Alignment: 8-byte for host buffers

## Host Functions (WASI + Custom)

### Standard WASI Functions

The runtime provides a restricted WASI subset:

```wat
;; Clock (returns deterministic time for queries/mutations)
(func $clock_time_get
  (param $id i32)        ;; Clock ID (0=realtime for actions, 1=monotonic)
  (param $precision i64) ;; Desired precision
  (result i32)           ;; Pointer to timestamp (ns)
)

;; Random (seeded deterministically for queries/mutations)
(func $random_get
  (param $buf i32)       ;; Buffer pointer
  (param $buf_len i32)   ;; Buffer length
  (result i32)           ;; Error code (0=success)
)

;; Environment variables
(func $environ_get
  (param $environ i32)   ;; Array of pointers
  (param $environ_buf i32) ;; Buffer for strings
  (result i32)
)

;; Write to stdout/stderr (captured as logs)
(func $fd_write
  (param $fd i32)        ;; File descriptor (1=stdout, 2=stderr)
  (param $iovs i32)      ;; IO vectors
  (param $iovs_len i32)  ;; Number of vectors
  (param $nwritten i32)  ;; Pointer to bytes written
  (result i32)
)
```

### Custom Host Functions

All database and service operations go through custom host imports:

```wat
(module
  ;; Database operations
  (import "icing" "db_query"
    (func $db_query
      (param $request_ptr i32)  ;; JSON request pointer
      (param $request_len i32)  ;; Request length
      (param $response_ptr i32) ;; Response buffer pointer
      (param $response_len i32) ;; Response buffer length
      (param $written_ptr i32)  ;; Pointer to write actual response length
      (result i32)              ;; Error code (0=success)
    ))

  (import "icing" "db_get"
    (func $db_get (param i32 i32 i32 i32 i32) (result i32)))

  (import "icing" "db_insert"
    (func $db_insert (param i32 i32 i32 i32 i32) (result i32)))

  (import "icing" "db_update"
    (func $db_update (param i32 i32 i32 i32 i32) (result i32)))

  (import "icing" "db_delete"
    (func $db_delete (param i32 i32 i32 i32 i32) (result i32)))

  ;; Auth operations
  (import "icing" "auth_get_user_id"
    (func $auth_get_user_id
      (param $buf_ptr i32)
      (param $buf_len i32)
      (param $written_ptr i32)
      (result i32)))

  (import "icing" "auth_get_claim"
    (func $auth_get_claim
      (param $name_ptr i32)
      (param $name_len i32)
      (param $buf_ptr i32)
      (param $buf_len i32)
      (param $written_ptr i32)
      (result i32)))

  ;; Time (deterministic for queries/mutations)
  (import "icing" "time_now"
    (func $time_now (result i64)))  ;; Returns microseconds since epoch

  ;; Logging
  (import "icing" "log_write"
    (func $log_write
      (param $level i32)        ;; 0=debug, 1=info, 2=warn, 3=error
      (param $msg_ptr i32)
      (param $msg_len i32)
      (result i32)))

  ;; HTTP (actions only)
  (import "icing" "http_request"
    (func $http_request
      (param $request_ptr i32)
      (param $request_len i32)
      (param $response_ptr i32)
      (param $response_len i32)
      (param $written_ptr i32)
      (result i32)))

  ;; Scheduler (actions only)
  (import "icing" "scheduler_run_mutation"
    (func $scheduler_run_mutation
      (param $path_ptr i32)
      (param $path_len i32)
      (param $args_ptr i32)
      (param $args_len i32)
      (param $response_ptr i32)
      (param $response_len i32)
      (param $written_ptr i32)
      (result i32)))

  ;; Storage (actions only)
  (import "icing" "storage_generate_url"
    (func $storage_generate_url
      (param $key_ptr i32)
      (param $key_len i32)
      (param $method i32)       ;; 0=GET, 1=PUT
      (param $buf_ptr i32)
      (param $buf_len i32)
      (param $written_ptr i32)
      (result i32)))

  ;; Environment
  (import "icing" "env_get"
    (func $env_get
      (param $name_ptr i32)
      (param $name_len i32)
      (param $buf_ptr i32)
      (param $buf_len i32)
      (param $written_ptr i32)
      (result i32)))

  ;; Search
  (import "icing" "search_query"
    (func $search_query
      (param $query_ptr i32)
      (param $query_len i32)
      (param $results_ptr i32)
      (param $results_len i32)
      (param $written_ptr i32)
      (result i32)))

  ;; Vector search
  (import "icing" "vector_search"
    (func $vector_search
      (param $vector_ptr i32)   ;; Serialized vector
      (param $vector_len i32)
      (param $k i32)            ;; Number of results
      (param $results_ptr i32)
      (param $results_len i32)
      (param $written_ptr i32)
      (result i32)))
)
```

## JSON ABI Envelope

### Request Format (Host → Guest)

Requests are length-prefixed JSON payloads:

```text
[4 bytes: payload length (little-endian u32)][JSON payload]
```

JSON structure:

```typescript
interface GuestRequest {
  // Function identification
  path: string;           // e.g., "projects:list"
  kind: "query" | "mutation" | "action" | "http_action";

  // Arguments
  args: Record<string, unknown>;  // JSON-serialized arguments

  // Request context
  request_id: string;     // Unique request identifier
  auth: {
    token_identifier: string;  // "issuer|sub" or null
    claims: Record<string, unknown>;  // JWT claims
  } | null;

  // Deterministic context
  time: number;           // Microseconds since epoch (fixed for duration)
  request_started_at: number;  // When request began

  // Resource limits
  fuel_limit: number;     // CPU instructions allowed (queries/mutations)
  memory_limit: number;   // Max linear memory bytes

  // ABI version
  abi_version: { major: number; minor: number };
}
```

Example:
```json
{
  "path": "projects:list",
  "kind": "query",
  "args": { "limit": 10 },
  "request_id": "req_abc123",
  "auth": {
    "token_identifier": "auth0|user_123",
    "claims": { "sub": "user_123", "email": "user@example.com" }
  },
  "time": 1234567890000000,
  "request_started_at": 1234567890000000,
  "fuel_limit": 100000000,
  "memory_limit": 134217728,
  "abi_version": { "major": 1, "minor": 0 }
}
```

### Response Format (Guest → Host)

Success:
```json
{
  "ok": true,
  "value": { ... },           // User-defined return value
  "logs": [                    // Structured logs from this invocation
    { "level": "info", "message": "...", "timestamp": 1234567890 }
  ]
}
```

Error:
```json
{
  "ok": false,
  "error": {
    "code": "validation" | "not_found" | "auth" | "conflict" | "internal" | "rate_limit" | "quota_exceeded" | "timeout" | "unavailable",
    "message": "human readable description",
    "data": { ... },           // Optional structured data
    "retryable": false         // Hint to caller
  }
}
```

## Host Function JSON Payloads

### Database Operations

#### db_query
Request:
```json
{
  "table": "projects",
  "operation": "query",
  "filter": { "op": "eq", "field": "status", "value": "active" },
  "order_by": [{ "field": "created_at", "dir": "desc" }],
  "limit": 100,
  "offset": 0
}
```

Response:
```json
{
  "rows": [
    { "id": "p1", "name": "Project One", "status": "active" }
  ],
  "journal": "opaque_cursor_token"  // For pagination
}
```

#### db_get
Request:
```json
{
  "table": "projects",
  "id": "p1"
}
```

#### db_insert (mutations only)
Request:
```json
{
  "table": "projects",
  "value": { "name": "New Project", "status": "active" }
}
```
Response:
```json
{
  "id": "p2"
}
```

### HTTP Request (actions only)

Request:
```json
{
  "method": "POST",
  "url": "https://api.example.com/webhook",
  "headers": { "Content-Type": "application/json" },
  "body": "base64encoded...",
  "timeout_ms": 30000
}
```

Response:
```json
{
  "status": 200,
  "headers": { "content-type": "application/json" },
  "body": "base64encoded..."
}
```

## Error Codes

Host function errors use the canonical error model:

| Error Code | Meaning | Retryable |
|------------|---------|-----------|
| `validation` | Invalid arguments | No |
| `not_found` | Resource doesn't exist | No |
| `auth` | Authentication/authorization failed | No |
| `conflict` | Write conflict | Yes (for mutations) |
| `rate_limit` | Rate limit exceeded | Yes |
| `quota_exceeded` | Resource limit exceeded | No |
| `timeout` | Operation timed out | Yes |
| `unavailable` | Service temporarily unavailable | Yes |
| `internal` | Internal server error | Maybe |

See `errors.md` for complete error specification.

## Memory Safety

### Buffer Management
1. Host allocates guest memory via `alloc`
2. Host writes request to guest memory
3. Guest processes request
4. Guest writes response to its own memory
5. Guest returns pointer and length to host
6. Host reads response
7. Host calls `free` to release memory

### Size Limits
- Max request size: 1MB
- Max response size: 8MB
- Max host function payload: 4MB
- Exceeding limits returns `quota_exceeded` error

## ABI Versioning

See `versioning.md` for complete versioning specification.

### Current Version
```rust
pub const CURRENT_ABI_VERSION: AbiVersion = AbiVersion { major: 1, minor: 0 };
```

### Version Compatibility
- Host rejects modules with unsupported major versions
- Host accepts modules with same major, lower or equal minor
- Guests must ignore unknown fields in requests

## Implementation Notes

### Rust SDK Implementation

```rust
// Generated by #[query] macro
#[no_mangle]
pub extern "C" fn _icing_entry(ptr: i32, len: i32) -> i32 {
    // Read request from memory
    let request = unsafe { read_request(ptr, len) };

    // Parse JSON
    let req: GuestRequest = serde_json::from_slice(&request).unwrap();

    // Set up deterministic context
    TIME.with(|t| *t.borrow_mut() = req.time);

    // Call user function
    let result = std::panic::catch_unwind(|| {
        list_projects(Ctx::new(&req), req.args.limit)
    });

    // Serialize response
    let response = match result {
        Ok(Ok(value)) => json!({ "ok": true, "value": value }),
        Ok(Err(e)) => json!({ "ok": false, "error": e }),
        Err(_) => json!({ "ok": false, "error": { "code": "internal", "message": "panic" } }),
    };

    // Allocate response buffer
    let bytes = serde_json::to_vec(&response).unwrap();
    let resp_ptr = unsafe { alloc(bytes.len() as i32) };

    // Write response
    unsafe { write_memory(resp_ptr, &bytes) };

    // Return packed pointer+length
    pack_ptr_len(resp_ptr, bytes.len() as i32)
}
```

### Fuel Metering

Queries and mutations use deterministic fuel metering:

```rust
pub struct FuelConfig {
    pub initial_fuel: u64,
    pub fuel_per_instruction: u64,
    pub fuel_per_host_call: u64,
    pub fuel_per_byte_allocated: u64,
}

// Out of fuel returns Error::QuotaExceeded with code "quota_exceeded"
```

## Security Considerations

1. **No raw WASI**: All syscalls filtered except allowlisted
2. **Capability-based**: Host functions check caller permissions
3. **Resource limits**: Enforced at multiple levels
4. **Input validation**: All JSON payloads validated before processing
5. **Panic isolation**: Guest panics don't crash host

## Related Specifications

- `errors.md` - Canonical error model
- `versioning.md` - ABI version management
- `runtime.md` - Runtime behavior and sandboxing
- `determinism.md` - Determinism rules
- `api.md` - User-facing API

