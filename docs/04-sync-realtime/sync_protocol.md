# Sync Protocol (Realtime)

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** Gateway, subscription manager

This document specifies the realtime sync protocol used by clients for
subscriptions, queries, mutations, and actions. The protocol is designed for
low-latency updates, deterministic consistency, and efficient reconnection.

## Transport

- WebSocket endpoint: `/api/sync`
- Messages are UTF-8 JSON frames.
- Large responses may be chunked into multiple frames.
- Heartbeats are exchanged every 15s; connections are considered dead after
  45s without a heartbeat.

Companion files:

- JSON schema: [sync_protocol_schema.json](../12-reference/schemas/sync_protocol_schema.json)
- Error schema: [error_schema.json](../12-reference/schemas/error_schema.json)
- Client schema: [sync_protocol_client_schema.json](../12-reference/schemas/sync_protocol_client_schema.json)
- Server schema: [sync_protocol_server_schema.json](../12-reference/schemas/sync_protocol_server_schema.json)
- Test vectors: [sync_protocol_test_vectors.json](../12-reference/schemas/sync_protocol_test_vectors.json)

Schema validation (planned):

```text
orbit schema validate --schema schemas/sync_protocol_client_schema.json
orbit schema validate --schema schemas/sync_protocol_server_schema.json
```

Example transition payload (planned):

```text
{
  "type": "transition",
  "state_version": "sv_100",
  "results": {
    "q1": { "status": "ok", "value": [{ "id": "p1", "name": "demo" }] },
    "q2": { "status": "error", "error": { "code": "auth", "message": "unauthorized" } }
  }
}
```

Example modify_query_set payload (planned):

```text
{
  "type": "modify_query_set",
  "add": [
    {
      "query_id": "q1",
      "path": "projects:list",
      "args": { "limit": 10 },
      "args_hash": "sha256:...",
      "journal": null
    }
  ],
  "remove": []
}
```

Example mutation request/response (planned):

```text
Client -> Server:
{ "type": "mutation", "path": "projects:create", "args": { "name": "demo" }, "request_id": "m1" }

Server -> Client:
{ "type": "mutation_response", "request_id": "m1", "result": { "ok": true, "value": { "id": "p1" } } }
```

Example action request/response (planned):

```text
Client -> Server:
{ "type": "action", "path": "reports:send", "args": { "projectId": "p1" }, "request_id": "a1" }

Server -> Client:
{ "type": "action_response", "request_id": "a1", "result": { "ok": true, "value": { "status": "queued" } } }
```

Error recovery (planned):

- On reconnect, the client re-authenticates and replays its query set.
- The server sends `server_info`; if `module_version` differs, the client
  drops cached results and resubscribes.
- `query_error` messages are delivered per query id without closing the
  connection.

Example server_info message (planned):

```text
{ "type": "server_info", "deployment_id": "dep_1", "module_version": "abc123", "schema_version": 12, "protocol_version": 1 }
```

Example query_error message (planned):

```text
{ "type": "query_error", "query_id": "q1", "error": { "code": "auth", "message": "unauthorized" } }
```

Client retry/backoff (planned):

- Use exponential backoff with jitter (e.g. 250ms -> 5s).
- Reset backoff on successful `server_info`.

Schema conformance checklist (planned):

- `args_hash` uses RFC 8785 JSON canonicalization + SHA-256.
- `journal` is opaque, URL-safe, max 4KB, TTL ~24h.
- Clients drop cache and resubscribe when `module_version` changes.

## Function Paths

Function paths use the same format as client SDKs:

- `module:function`
- `component.module:function`

See [components.md](../01-architecture/components.md) for details.

### Canonicalization

When forming wire protocol messages, the client MUST use the canonical path
from the function registry (`functions.json`). If the SDK derives paths from
code, it must follow:

- Rust module path segments joined by `.`
- function name as the suffix after `:`
- component roots prefixed as `component.`

Args hash canonicalization (planned):

- Canonicalize args using RFC 8785 JSON Canonicalization (JCS).
- Hash with SHA-256 to produce `args_hash`.
- The `journal` participates in the hash.

## Versioning Model

The client and server track a state version:

```text
StateVersion = {
  query_set: u32,
  identity: u32,
  ts: i64
}
```

- `query_set` increments when the client adds/removes subscriptions.
- `identity` increments when auth changes.
- `ts` is a server timestamp for ordering.

Protocol negotiation (planned):

- Client sends `protocol_version` in `connect`.
- Server replies with `server_info.protocol_version`.
- If versions are incompatible, the server closes the connection with `unavailable`.

## Client Messages

All client messages use the shape:

```text
{ "type": "<name>", ... }
```

### connect

Initial handshake and reconnect information.

```text
{
  "type": "connect",
  "session_id": "uuid",
  "connection_count": 1,
  "last_close_reason": "string",
  "max_observed_ts": 123456789,
  "client_ts": 123456789,
  "protocol_version": 1
}
```

### modify_query_set

Add or remove subscriptions.

```text
{
  "type": "modify_query_set",
  "base_version": 3,
  "new_version": 4,
  "modifications": [
    { "op": "add", "query_id": 12, "path": "projects:list", "args": {"limit":10}, "journal": null },
    { "op": "remove", "query_id": 9 }
  ]
}
```

### mutation

```text
{
  "type": "mutation",
  "request_id": 42,
  "path": "projects:create",
  "args": {"name":"demo"}
}
```

### action

```text
{
  "type": "action",
  "request_id": 43,
  "path": "reports:send",
  "args": {"projectId":"..."}
}
```

### authenticate

```text
{
  "type": "authenticate",
  "base_version": 2,
  "token": { "kind": "user", "value": "<jwt>" }
}
```

Token kinds:

- `user`: OIDC JWT
- `admin`: admin key with optional acting identity
- `none`: logged out

### event (optional)

```text
{
  "type": "event",
  "event_type": "client_telemetry",
  "event": {"key":"value"}
}
```

## Server Messages

### server_info

Sent after a successful `connect` to convey deployment metadata.

```text
{
  "type": "server_info",
  "deployment_id": "proj_123",
  "module_version": "hash",
  "schema_version": 3,
  "protocol_version": 1,
  "instance_id": "node-7"
}
```

### transition

Applies a batch of state changes.

```text
{
  "type": "transition",
  "start_version": {"query_set":3,"identity":2,"ts":100},
  "end_version": {"query_set":4,"identity":2,"ts":101},
  "modifications": [
    { "kind": "query_updated", "query_id": 12, "value": {...}, "log_lines": [], "journal": null },
    { "kind": "query_failed", "query_id": 7, "error": {"code":"auth","message":"..."} }
  ],
  "client_clock_skew": -12,
  "server_ts": 101
}
```

### transition_chunk

Used when a transition is large.

```text
{
  "type": "transition_chunk",
  "transition_id": "uuid",
  "part_number": 0,
  "total_parts": 3,
  "chunk": "<string>"
}
```

### mutation_response

```text
{
  "type": "mutation_response",
  "request_id": 42,
  "result": { "ok": true, "value": {...} },
  "ts": 102,
  "log_lines": []
}
```

Failure case:

```text
{
  "type": "mutation_response",
  "request_id": 42,
  "result": { "ok": false, "error": { "code": "validation", "message": "..." } },
  "ts": 102,
  "log_lines": []
}
```

### action_response

```text
{
  "type": "action_response",
  "request_id": 43,
  "result": { "ok": true, "value": {...} },
  "log_lines": []
}
```

Failure case:

```text
{
  "type": "action_response",
  "request_id": 43,
  "result": { "ok": false, "error": { "code": "internal", "message": "..." } },
  "log_lines": []
}
```

### auth_error

```text
{
  "type": "auth_error",
  "message": "token expired",
  "base_version": 2,
  "auth_update_attempted": true
}
```

### fatal_error

```text
{ "type": "fatal_error", "message": "protocol violation" }
```

### ping

```text
{ "type": "ping" }
```

## State Modifications

- `query_updated`: new value for a query id.
- `query_failed`: error for a query id (includes optional data).
- `query_removed`: server acknowledges removal.

Aggregate results are represented as:

```text
{ "type": "count" | "sum" | "min" | "max" | "avg", "value": <number> }
```

## Query Journals (Pagination)

### Journal Token Format

Journal tokens are opaque, URL-safe strings encoding pagination state. They are
returned by paginated queries and can be used to resume pagination or
subscription replays.

**Schema:** [journal_token_schema.json](../12-reference/schemas/journal_token_schema.json)  
**Example:** [journal_token_example.json](../12-reference/schemas/journal_token_example.json)

#### Structure (Internal)

```rust
pub struct JournalToken {
    /// Token version for migration
    pub version: u8,           // Current: 1
    /// Query identifier
    pub query_id: String,
    /// Pagination cursor
    pub cursor: Cursor,
    /// Snapshot timestamp for consistency
    pub snapshot_ts: i64,
    /// Expiration timestamp
    pub expires_at: i64,
    /// HMAC for integrity
    pub signature: [u8; 32],
}

pub enum Cursor {
    /// Offset-based (for simple pagination)
    Offset { offset: u64, limit: u32 },
    /// Cursor-based (for efficient deep pagination)
    Cursor {
        /// Encoded cursor value
        value: String,
        /// Sort fields
        sort_fields: Vec<String>,
        /// Last seen values for continuation
        last_values: Vec<Value>,
    },
    /// Search cursor (for full-text search)
    Search {
        /// Search query ID
        search_id: String,
        /// Doc offset in results
        doc_offset: u32,
    },
}
```

#### Wire Format

```
journal_token = base64url(json({
  "v": 1,                    // Version
  "q": "query_id",           // Query identifier
  "c": { ... },              // Cursor (encrypted)
  "t": 1234567890,           // Snapshot timestamp
  "e": 1234571490,           // Expiration (24h default)
  "s": "base64_signature"    // HMAC-SHA256 signature
}))
```

#### Properties

- **Opaque**: Clients treat as opaque strings
- **Tamper-proof**: Signed with server secret
- **Time-bounded**: Default 24-hour TTL
- **URL-safe**: Base64url encoded
- **Size-limited**: Max 4KB

### Usage in Protocol

#### Initial Query
```text
Client -> Server:
{ "type": "modify_query_set", "add": [{ "query_id": "q1", "path": "items:list", "args": {"limit": 10}, "journal": null }] }

Server -> Client:
{ "type": "transition", "modifications": [
  { "kind": "query_updated", "query_id": "q1", "value": [...], "journal": "eyJ2IjoxLCJxIjoicTEi..." }
]}
```

#### Next Page
```text
Client -> Server:
{ "type": "modify_query_set", "add": [{ "query_id": "q1", "path": "items:list", "args": {"limit": 10}, "journal": "eyJ2IjoxLCJxIjoicTEi..." }] }
```

#### Reconnect with Journal
```text
Client -> Server:
{ "type": "connect", ... }
{ "type": "modify_query_set", "add": [{ "query_id": "q1", "path": "items:list", "args": {"limit": 10}, "journal": "eyJ2IjoxLCJxIjoicTEi..." }] }

Server resumes from journal position.
```

### Validation

```rust
impl JournalToken {
    /// Validate and decode a journal token
    pub fn validate(token: &str, secret: &[u8]) -> Result<Self, JournalError> {
        // Check size limit
        if token.len() > 4096 {
            return Err(JournalError::TooLarge);
        }

        // Decode base64url
        let bytes = base64url::decode(token)?;

        // Parse JSON
        let json: serde_json::Value = serde_json::from_slice(&bytes)?;

        // Check version
        let version = json["v"].as_u64().ok_or(JournalError::InvalidFormat)?;
        if version != 1 {
            return Err(JournalError::UnsupportedVersion);
        }

        // Verify signature
        let signature = base64url::decode(json["s"].as_str().unwrap())?;
        let mut mac = HmacSha256::new_from_slice(secret)?;
        mac.update(&bytes[..bytes.len() - signature.len() - 10]); // Exclude signature field
        mac.verify_slice(&signature)?;

        // Check expiration
        let expires_at = json["e"].as_i64().unwrap();
        if expires_at < now() {
            return Err(JournalError::Expired);
        }

        // Decrypt cursor
        let cursor = decrypt_cursor(&json["c"], secret)?;

        Ok(JournalToken {
            version: version as u8,
            query_id: json["q"].as_str().unwrap().to_string(),
            cursor,
            snapshot_ts: json["t"].as_i64().unwrap(),
            expires_at,
            signature: signature.try_into().unwrap(),
        })
    }
}
```

### Error Handling

| Error | Code | Retryable |
|-------|------|-----------|
| Invalid format | `validation` | No |
| Expired | `validation` | No (restart pagination) |
| Tampered | `validation` | No |
| Wrong query | `validation` | No |
| Too large | `validation` | No |

### Security Considerations

1. **Signed**: HMAC-SHA256 prevents tampering
2. **Encrypted**: Cursor values encrypted at rest
3. **Time-bound**: TTL prevents replay attacks
4. **Query-bound**: Token tied to specific query path
5. **Size-limited**: Prevents DoS via large tokens

## Reconnect Flow

1. Client opens socket and sends `connect` with last known state version.
2. Client replays its current query set and auth state.
3. Server replies with a transition from the last version or asks the client
   to resubscribe if too far behind.
4. If `module_version` changes, the client drops cache and resubscribes.

## Errors and Redaction

- Errors include `code`, `message`, and optional `data` (see `errors.md`).
- Internal errors may be redacted in production.

## Determinism Guarantees

- Query results in transitions are deterministic for a given snapshot.
- Transitions are ordered by commit timestamp.

## Testing

### Test Coverage Requirements

| Test Type | Target | Files |
|-----------|--------|-------|
| Unit Tests | 90%+ | `crates/sync/src/**/*.test.rs` |
| Integration Tests | 100% | `crates/sync/tests/integration_*.rs` |
| Protocol Tests | All message types | `crates/sync/tests/protocol_*.rs` |
| Fuzz Tests | Parser/serializer | `tests/fuzz/sync_*.rs` |

### Test Requirements

#### Connection Tests

| ID | Description | Priority |
|----|-------------|----------|
| CON-001 | WebSocket connection establishes | Required |
| CON-002 | Heartbeat keeps connection alive | Required |
| CON-003 | Missing heartbeat triggers reconnect | Required |
| CON-004 | Server responds to ping | Required |
| CON-005 | Connection closes cleanly | Required |
| CON-006 | Reconnection with state version works | Required |
| CON-007 | Module version change triggers resubscribe | Required |

#### Message Tests

| ID | Description | Priority |
|----|-------------|----------|
| MSG-001 | Connect message parsed correctly | Required |
| MSG-002 | Authenticate message validates token | Required |
| MSG-003 | Subscribe registers query | Required |
| MSG-004 | Unsubscribe removes query | Required |
| MSG-005 | Transition sent on data change | Required |
| MSG-006 | Mutation request executes | Required |
| MSG-007 | Action request executes | Required |
| MSG-008 | Error message format correct | Required |

#### Subscription Tests

| ID | Description | Priority |
|----|-------------|----------|
| SUB-001 | Query subscription receives initial result | Required |
| SUB-002 | Query receives transition on change | Required |
| SUB-003 | Multiple subscriptions per connection work | Required |
| SUB-004 | Subscription deduplication works | Required |
| SUB-005 | Auth scope change invalidates | Required |
| SUB-006 | Module version change invalidates | Required |
| SUB-007 | Unsubscribe stops updates | Required |

#### Pagination Tests

| ID | Description | Priority |
|----|-------------|----------|
| PAG-001 | PaginatedQuery subscribes correctly | Required |
| PAG-002 | LoadMore fetches next page | Required |
| PAG-003 | Journal token validates integrity | Required |
| PAG-004 | Tampered journal rejected | Required |
| PAG-005 | Expired journal triggers refresh | Required |
| PAG-006 | Consistent pagination across transitions | Required |

#### Reconnection Tests

| ID | Description | Priority |
|----|-------------|----------|
| REC-001 | Client reconnects on connection loss | Required |
| REC-002 | State replay on reconnect | Required |
| REC-003 | Missed transitions fetched | Required |
| REC-004 | Too far behind triggers resubscribe | Required |
| REC-005 | Query set restored after reconnect | Required |

#### Args Hashing Tests

| ID | Description | Priority |
|----|-------------|----------|
| HASH-001 | Same args produce same hash | Required |
| HASH-002 | Different args produce different hashes | Required |
| HASH-003 | Key order doesn't affect hash | Required |
| HASH-004 | Float canonicalization works | Required |

### Test Vectors

```rust
/// Protocol message test vectors
pub static MESSAGE_TEST_VECTORS: &[MessageTestCase] = &[
    MessageTestCase {
        name: "valid_connect",
        raw: r#"{"type":"Connect","timestamp":1705312800}"#,
        expected: Ok(Message::Connect {
            timestamp: 1705312800,
        }),
    },
    MessageTestCase {
        name: "valid_subscribe",
        raw: r#"{"type":"Subscribe","request_id":1,"path":"users/list","args":{}}"#,
        expected: Ok(Message::Subscribe {
            request_id: 1,
            path: "users/list".to_string(),
            args: json!({}),
        }),
    },
    MessageTestCase {
        name: "invalid_message_type",
        raw: r#"{"type":"Unknown","data":{}}"#,
        expected: Err(ParseError::UnknownMessageType),
    },
];

/// Args hashing test vectors (RFC 8785 + SHA-256)
pub static HASH_TEST_VECTORS: &[HashTestCase] = &[
    HashTestCase {
        name: "empty_object",
        input: json!({}),
        expected: "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    },
    HashTestCase {
        name: "key_order_invariant",
        input_a: json!({"a":1,"b":2}),
        input_b: json!({"b":2,"a":1}),
        expected_same: true,
    },
];
```

### Example Test Implementations

#### Unit Test: Message Parsing

```rust
#[cfg(test)]
mod message_tests {
    use super::*;

    /// Test: MSG-001 - Connect message parsed
    #[test]
    fn test_parse_connect_message() {
        let raw = r#"{"type":"Connect","timestamp":1705312800}"#;

        let msg: Message = serde_json::from_str(raw).unwrap();

        assert!(matches!(msg, Message::Connect { timestamp } if timestamp == 1705312800));
    }

    /// Test: HASH-001, HASH-002 - Args hashing
    #[test]
    fn test_args_hashing() {
        let args1 = json!({"limit": 10, "offset": 0});
        let args2 = json!({"limit": 10, "offset": 0});
        let args3 = json!({"limit": 20, "offset": 0});

        let hash1 = hash_args(&args1);
        let hash2 = hash_args(&args2);
        let hash3 = hash_args(&args3);

        // Same args = same hash
        assert_eq!(hash1, hash2);

        // Different args = different hash
        assert_ne!(hash1, hash3);
    }

    /// Test: HASH-003 - Key order doesn't matter
    #[test]
    fn test_hash_key_order_invariant() {
        let args_a = json!({"a": 1, "b": 2, "c": 3});
        let args_b = json!({"c": 3, "a": 1, "b": 2});

        let hash_a = hash_args(&args_a);
        let hash_b = hash_args(&args_b);

        assert_eq!(hash_a, hash_b);
    }
}
```

#### Integration Test: Subscription Flow

```rust
/// Integration test: SUB-001, SUB-002 - Subscription and updates
#[tokio::test]
async fn test_subscription_receives_updates() {
    let (server, client) = TestSyncPair::new().await;

    // Connect
    client.send(Message::Connect {
        timestamp: now(),
    }).await;

    // Subscribe to query
    client.send(Message::Subscribe {
        request_id: 1,
        path: "users/list".to_string(),
        args: json!({"limit": 10}),
    }).await;

    // Should receive initial result
    let msg = client.recv_timeout(Duration::from_secs(5)).await;
    assert!(matches!(msg, Message::Transition { .. }));

    // Modify data
    server.mutate("users::create", json!({"name": "Alice"})).await;

    // Should receive transition
    let msg = client.recv_timeout(Duration::from_secs(5)).await;
    assert!(matches!(msg, Message::Transition { .. }));
}

/// Test: CON-003 - Heartbeat timeout
#[tokio::test]
async fn test_heartbeat_timeout_triggers_reconnect() {
    let (server, mut client) = TestSyncPair::new().await;

    client.connect().await;

    // Don't send any messages
    tokio::time::sleep(Duration::from_secs(50)).await;

    // Server should close connection
    assert!(client.is_closed());
}
```

#### Property Test: Transition Ordering

```rust
use proptest::prelude::*;

/// Property: Transitions ordered by timestamp
proptest! {
    #[test]
    fn prop_transitions_ordered(
        transitions in prop::collection::vec(arb_transition(), 1..100)
    ) {
        let mut conn = TestConnection::new();

        // Send transitions in random order
        for t in &transitions {
            conn.send(t.clone());
        }

        // Received transitions should be sorted by timestamp
        let received: Vec<_> = conn.received_transitions()
            .into_iter()
            .map(|t| t.timestamp)
            .collect();

        let mut sorted = received.clone();
        sorted.sort();

        prop_assert_eq!(received, sorted);
    }
}
```

### Mock Implementations

```rust
/// Mock sync server for testing
pub struct MockSyncServer {
    connections: Arc<Mutex<Vec<TestConnection>>>,
    transitions: Arc<Mutex<Vec<Transition>>>,
}

impl MockSyncServer {
    pub async fn broadcast(&self, transition: Transition) {
        for conn in self.connections.lock().await.iter() {
            conn.send(Message::Transition(transition.clone())).await;
        }
    }
}

/// Test connection helper
pub struct TestConnection {
    sent: Vec<Message>,
    received: Vec<Message>,
}

impl TestConnection {
    pub async fn send(&mut self, msg: Message) {
        self.sent.push(msg);
    }

    pub async fn recv(&mut self) -> Option<Message> {
        // Pop from received queue
        self.received.pop()
    }
}
```

### Coverage Exclusions

- Debug logging of messages
- Metrics emission
- Test helper utilities
- Protocol version negotiation (covered by compatibility tests)

## Related Specifications

- `connection_lifecycle.md` - Connection state management
- `errors.md` - Error model and codes
- `versioning.md` - Protocol versioning
- `result_caching.md` - Client cache invalidation
- `api.md` - Function paths and arguments
- `auth.md` - Authentication in protocol
- `testing_strategy.md` - Testing standards
- `subscriptions.md` - Subscription semantics
