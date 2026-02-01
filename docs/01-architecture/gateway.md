# Gateway

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** Sync protocol, auth system, runtime

This document specifies the gateway responsibilities for HTTP and WebSocket
traffic, auth enforcement, routing, rate limiting, and connection pooling.

## Goals

- Provide a stable edge surface for clients and admin tools.
- Enforce auth, rate limits, and request validation.
- Route requests to the correct deployment/runtime region.
- Add request tracing and consistent error handling.

## Routing

- HTTP API routes: `/api/query`, `/api/mutation`, `/api/action`.
- Sync protocol WebSocket: `/api/sync`.
- HTTP actions: routes defined in `http_actions.json`.
- Admin API: `/admin/v1/*` (control plane).

## Auth and Middleware

- User auth via `Authorization: Bearer <token>`.
- Admin auth via `X-Admin-Key` or admin bearer token.
- HMAC validation for HTTP actions in `hmac` mode.
- CORS and preflight handling for HTTP actions.

## Rate Limiting

- Per-IP and per-user limits for client APIs.
- Separate limits for admin endpoints.
- Rate limit errors return `rate_limit` with `Retry-After`.

## Retry Logic (Specified)

- Queries (idempotent) may be retried once on upstream `unavailable` or
  network errors, within the request timeout budget.
- Mutations and actions are not retried automatically by the gateway.
- HTTP actions are never retried by default; users can implement retries
  within their own handlers or clients.

## Timeouts

- Gateway enforces per-endpoint timeouts derived from `limits_quotas.md`.
- Sync connections have heartbeat timeouts (see `sync_protocol.md`).

## Error Mapping

- Upstream errors are mapped to the canonical error payload in `errors.md`.
- Validation errors are returned with `400`.
- Auth errors are returned with `401/403`.
- Rate limits return `429` and include `Retry-After`.

## Rate Limiting Specification

### Rate Limit Types

| Type | Scope | Default Limit | Window |
|------|-------|---------------|--------|
| **Per-IP** | Source IP | 100 req/s | 1 second |
| **Per-User** | Authenticated user | 1000 req/min | 1 minute |
| **Per-Org** | Organization | 10000 req/min | 1 minute |
| **Global** | All requests | 50000 req/s | 1 second |
| **Admin** | Admin endpoints | 100 req/min | 1 minute |
| **WebSocket** | Per connection | 100 msg/s | 1 second |

### Implementation

```rust
pub struct RateLimiter {
    /// Storage backend (Redis or in-memory)
    backend: Arc<dyn RateLimitBackend>,
    /// Default quotas
    default_quotas: QuotaConfig,
}

pub struct QuotaConfig {
    pub per_ip: RateLimit,
    pub per_user: RateLimit,
    pub per_org: RateLimit,
    pub global: RateLimit,
    pub admin: RateLimit,
    pub websocket: RateLimit,
}

pub struct RateLimit {
    pub requests: u64,
    pub window: Duration,
    pub burst: u64,  // Token bucket burst capacity
}

impl RateLimiter {
    /// Check if request is allowed
    pub async fn check(&self, key: RateLimitKey) -> Result<RateLimitDecision, Error> {
        let quota = self.quota_for_key(&key);
        self.backend.check_and_consume(key, quota).await
    }
}

pub enum RateLimitKey {
    Ip(IpAddr),
    User(String),  // User ID
    Org(String),   // Organization ID
    Global,
    Admin(String), // Admin key ID
    WebSocket(String), // Connection ID
}

pub struct RateLimitDecision {
    pub allowed: bool,
    pub remaining: u64,
    pub reset_at: Timestamp,
    pub retry_after: Option<Duration>,  // Only if denied
}
```

### Rate Limit Headers

All responses include rate limit headers:

```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1234567890
X-RateLimit-Policy: user;limit=1000;window=60
```

When rate limited:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 45
X-RateLimit-Remaining: 0

{ "code": "rate_limit", "message": "Rate limit exceeded", "retry_after": 45 }
```

### Burst Handling

Token bucket algorithm allows short bursts:

```rust
pub struct TokenBucket {
    capacity: u64,
    tokens: f64,
    refill_rate: f64,  // tokens per second
    last_refill: Instant,
}

impl TokenBucket {
    pub fn consume(&mut self, tokens: u64) -> bool {
        self.refill();
        if self.tokens >= tokens as f64 {
            self.tokens -= tokens as f64;
            true
        } else {
            false
        }
    }
}
```

## Connection Pooling

### Database Connection Pool

```rust
pub struct ConnectionPool {
    /// Pool configuration
    config: PoolConfig,
    /// Available connections
    idle: ArrayQueue<DatabaseConnection>,
    /// Active connection count
    active: AtomicUsize,
    /// Wait queue for connections
    waiters: Mutex<Vec<Waker>>,
}

pub struct PoolConfig {
    /// Minimum idle connections
    pub min_idle: usize,      // default: 5
    /// Maximum connections
    pub max_size: usize,      // default: 100
    /// Connection timeout
    pub connection_timeout: Duration,  // default: 30s
    /// Idle timeout
    pub idle_timeout: Duration,        // default: 10m
    /// Max connection lifetime
    pub max_lifetime: Duration,        // default: 30m
    /// Health check interval
    pub health_check_interval: Duration,  // default: 30s
}

impl ConnectionPool {
    /// Get a connection from the pool
    pub async fn acquire(&self) -> Result<PooledConnection, Error> {
        // Try to get idle connection
        if let Some(conn) = self.idle.pop() {
            if self.is_healthy(&conn).await {
                self.active.fetch_add(1, Ordering::SeqCst);
                return Ok(PooledConnection::new(conn, self));
            }
        }

        // Try to create new connection
        let active = self.active.load(Ordering::SeqCst);
        if active < self.config.max_size {
            let conn = self.create_connection().await?;
            self.active.fetch_add(1, Ordering::SeqCst);
            return Ok(PooledConnection::new(conn, self));
        }

        // Wait for available connection
        self.wait_for_connection().await
    }
}
```

### HTTP Client Pool (for actions)

```rust
pub struct HttpClientPool {
    /// Per-destination connection pools
    pools: DashMap<String, Pool<HyperConnection>>,
    /// Global limits
    config: HttpPoolConfig,
}

pub struct HttpPoolConfig {
    /// Max connections per destination
    pub max_per_destination: usize,  // default: 100
    /// Connection keep-alive timeout
    pub keep_alive_timeout: Duration,  // default: 90s
    /// Connection idle timeout
    pub idle_timeout: Duration,        // default: 60s
    /// Max idle connections per destination
    pub max_idle_per_destination: usize,  // default: 10
}
```

## Circuit Breaker

### Circuit Breaker Pattern

```rust
pub struct CircuitBreaker {
    state: RwLock<CircuitState>,
    config: CircuitBreakerConfig,
    metrics: Arc<Metrics>,
}

pub enum CircuitState {
    /// Normal operation
    Closed {
        failures: AtomicU32,
    },
    /// Checking if service recovered
    HalfOpen {
        trial_successes: AtomicU32,
    },
    /// Service considered down
    Open {
        opens_at: Instant,
    },
}

pub struct CircuitBreakerConfig {
    /// Failures before opening
    pub failure_threshold: u32,     // default: 5
    /// Successes to close from half-open
    pub success_threshold: u32,     // default: 3
    /// Time before attempting half-open
    pub timeout: Duration,          // default: 30s
    /// Which errors count as failures
    pub failure_predicate: fn(&Error) -> bool,
}

impl CircuitBreaker {
    pub async fn call<F, Fut, T>(&self, f: F) -> Result<T, Error>
    where
        F: FnOnce() -> Fut,
        Fut: Future<Output = Result<T, Error>>,
    {
        match *self.state.read() {
            CircuitState::Open { opens_at } => {
                if opens_at.elapsed() > self.config.timeout {
                    self.transition_to_half_open();
                } else {
                    return Err(Error::CircuitOpen);
                }
            }
            _ => {}
        }

        match f().await {
            Ok(result) => {
                self.on_success();
                Ok(result)
            }
            Err(e) => {
                if (self.config.failure_predicate)(&e) {
                    self.on_failure();
                }
                Err(e)
            }
        }
    }
}
```

### Circuit Breaker Destinations

Circuit breakers are applied to:
- External HTTP endpoints (actions)
- Database connections
- Storage backends
- Search index queries
- Vector search queries

## Observability

- Every request receives a `request_id`.
- Gateway logs include route, status, latency, and request id.
- `X-Request-Id` is propagated to the runtime and returned to clients.

### Gateway Metrics

```rust
pub struct GatewayMetrics {
    /// Request count by route and status
    pub requests_total: CounterVec<["route", "status"]>,
    /// Request latency histogram
    pub request_duration: HistogramVec<["route"]>,
    /// Active connections
    pub active_connections: Gauge,
    /// Rate limit hits
    pub rate_limit_hits: CounterVec<["type"]>,
    /// Circuit breaker state
    pub circuit_breaker_state: GaugeVec<["destination"]>,
    /// Pool utilization
    pub pool_utilization: GaugeVec<["pool_type"]>,
}
```

## Testing

### Test Coverage Requirements

| Test Type | Target | Files |
|-----------|--------|-------|
| Unit Tests | 90%+ | `crates/gateway/src/**/*.test.rs` |
| Integration Tests | 100% | `crates/gateway/tests/integration_*.rs` |
| Load Tests | Critical paths | `tests/load/gateway_*.rs` |

### Test Requirements

#### Rate Limiter Tests

| ID | Description | Priority | Test Type |
|----|-------------|----------|-----------|
| RL-001 | Token bucket allows requests within capacity | Required | Unit |
| RL-002 | Token bucket rejects requests when empty | Required | Unit |
| RL-003 | Token bucket refills at configured rate | Required | Unit |
| RL-004 | Per-IP rate limiting works correctly | Required | Unit |
| RL-005 | Per-user rate limiting works correctly | Required | Unit |
| RL-006 | Rate limit headers are returned | Required | Unit |
| RL-007 | Concurrent requests don't cause races | Required | Integration |
| RL-008 | Redis backend handles failures gracefully | Required | Integration |

#### Circuit Breaker Tests

| ID | Description | Priority |
|----|-------------|----------|
| CB-001 | Opens after threshold failures | Required |
| CB-002 | Closes after success threshold in half-open | Required |
| CB-003 | Fast-fails when open | Required |
| CB-004 | Transitions to half-open after timeout | Required |
| CB-005 | Thread-safe state transitions | Required |

#### Connection Pool Tests

| ID | Description | Priority |
|----|-------------|----------|
| CP-001 | Returns idle connection when available | Required |
| CP-002 | Creates new connection when under max | Required |
| CP-003 | Waits when pool exhausted | Required |
| CP-004 | Health checks remove bad connections | Required |
| CP-005 | Timeout returns error | Required |

### Test Vectors

```rust
/// Rate limiter test vectors
pub static RATE_LIMIT_TESTS: &[RateLimitTestVector] = &[
    RateLimitTestVector {
        name: "burst_within_capacity",
        requests: 10,
        burst_size: 10,
        expected_allowed: 10,
        expected_rejected: 0,
    },
    RateLimitTestVector {
        name: "burst_exceeds_capacity",
        requests: 15,
        burst_size: 10,
        expected_allowed: 10,
        expected_rejected: 5,
    },
    RateLimitTestVector {
        name: "refill_allows_more_requests",
        requests: 15,
        burst_size: 10,
        refill_delay: Duration::from_secs(1),
        expected_allowed: 11, // 10 burst + 1 refilled
        expected_rejected: 4,
    },
];
```

### Example Test Implementations

#### Unit Test: Token Bucket

```rust
#[cfg(test)]
mod rate_limiter_tests {
    use super::*;

    /// Test: RL-001, RL-002 - Token bucket basic operation
    #[test]
    fn test_token_bucket_allows_within_capacity() {
        let mut bucket = TokenBucket::new(10, 1.0);

        // First 10 requests succeed
        for i in 0..10 {
            assert!(
                bucket.consume(1),
                "Request {} should be allowed",
                i
            );
        }

        // 11th request fails
        assert!(!bucket.consume(1), "11th request should be rejected");
    }

    /// Test: RL-003 - Token refill over time
    #[tokio::test]
    async fn test_token_bucket_refills() {
        let bucket = Arc::new(Mutex::new(TokenBucket::new(10, 10.0)));

        // Exhaust bucket
        {
            let mut b = bucket.lock().await;
            for _ in 0..10 {
                assert!(b.consume(1));
            }
            assert!(!b.consume(1));
        }

        // Wait for refill
        tokio::time::sleep(Duration::from_millis(200)).await;

        // Should have ~2 tokens refilled
        let b = bucket.lock().await;
        assert!(b.consume(1));
        assert!(b.consume(1));
    }

    /// Test: RL-007 - Concurrent access safety
    #[tokio::test]
    async fn test_rate_limiter_thread_safety() {
        let limiter = Arc::new(RateLimiter::new(InMemoryBackend::new(),
            QuotaConfig::default()));

        let mut handles = vec![];
        for _ in 0..100 {
            let limiter = limiter.clone();
            handles.push(tokio::spawn(async move {
                let key = RateLimitKey::Global;
                limiter.check(key).await
            }));
        }

        // All should complete without panics
        for handle in handles {
            handle.await.unwrap();
        }
    }
}
```

#### Integration Test: Rate Limiting

```rust
/// Integration test: RL-007, RL-008
/// Verifies rate limiting works end-to-end with Redis backend
#[tokio::test]
async fn test_rate_limiting_with_redis() {
    let redis = TestRedis::start().await;
    let backend = RedisRateLimitBackend::new(redis.url());
    let limiter = RateLimiter::new(backend, QuotaConfig::default());

    let key = RateLimitKey::Ip("192.168.1.1".parse().unwrap());

    // Make requests up to limit
    for _ in 0..100 {
        let result = limiter.check(key.clone()).await.unwrap();
        assert!(result.allowed);
    }

    // Next request should be rate limited
    let result = limiter.check(key.clone()).await.unwrap();
    assert!(!result.allowed);
    assert!(result.retry_after.is_some());
}
```

#### Load Test: Gateway Throughput

```rust
/// Load test: Gateway request throughput
/// Target: 10k req/s with p99 latency < 10ms
#[tokio::test]
async fn test_gateway_throughput() {
    let gateway = TestGateway::new().await;

    let stats = run_load_test(LoadTestConfig {
        duration: Duration::from_secs(60),
        concurrency: 100,
        request_fn: || async {
            gateway.send_request(Request::new(Method::GET, "/api/query")).await
        },
    }).await;

    assert!(stats.requests_per_second > 10_000);
    assert!(stats.latency_p99 < Duration::from_millis(10));
}
```

### Mock Implementations

```rust
/// Mock rate limit backend for testing
pub struct MockRateLimitBackend {
    results: Mutex<HashMap<RateLimitKey, Vec<RateLimitDecision>>>,
}

impl RateLimitBackend for MockRateLimitBackend {
    async fn check_and_consume(
        &self,
        key: RateLimitKey,
        _quota: RateLimit,
    ) -> Result<RateLimitDecision, Error> {
        let mut results = self.results.lock().await;
        let key_results = results.entry(key).or_default();

        if key_results.is_empty() {
            Ok(RateLimitDecision {
                allowed: true,
                remaining: 100,
                reset_at: now() + Duration::from_secs(60),
                retry_after: None,
            })
        } else {
            Ok(key_results.remove(0))
        }
    }
}
```

### Coverage Exclusions

- Debug/trace logging statements
- Metrics emission calls
- Defensive panic! statements for unreachable code

## Related Specifications

- `sync_protocol.md` - WebSocket protocol
- `auth.md` - Authentication
- `runtime.md` - Runtime behavior
- `errors.md` - Error model
- `storage_interface.md` - Connection pooling
- `metrics_schema.md` - Gateway metrics
- `health_endpoints.md` - Health checks
- `testing_strategy.md` - Testing standards
