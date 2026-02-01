# Result Caching Specification

**Status:** Ready for Implementation
**Priority:** High
**Dependencies:** Query engine, storage, sync protocol

This document specifies the result caching layer for query optimization and subscription performance.

## Overview

Result caching stores query results to avoid recomputation. It is critical for:
- **Performance**: Avoid repeated database queries
- **Scalability**: Reduce load on primary storage
- **Consistency**: Ensure all clients see the same results
- **Efficiency**: Share results between identical subscriptions

## Cache Levels

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT CACHE (L3)                        │
│  - In-memory, per-client                                    │
│  - Subscription results                                     │
│  - Invalidated on module/schema change                      │
├─────────────────────────────────────────────────────────────┤
│                   GATEWAY CACHE (L2)                        │
│  - Redis/Memcached                                          │
│  - Query results by key                                     │
│  - TTL-based expiration                                     │
├─────────────────────────────────────────────────────────────┤
│                  QUERY ENGINE CACHE (L1)                    │
│  - In-memory, per-instance                                  │
│  - Parsed query plans                                       │
│  - Hot query results                                        │
└─────────────────────────────────────────────────────────────┘
```

## Cache Key Structure

### Query Cache Key

```rust
pub struct CacheKey {
    /// Function path (e.g., "projects:list")
    pub path: String,
    /// Hash of canonicalized arguments (RFC 8785 + SHA-256)
    pub args_hash: [u8; 32],
    /// Auth scope (affects visibility)
    pub auth_scope: AuthScope,
    /// Module version (invalidates on deploy)
    pub module_version: String,
    /// Schema version (invalidates on migration)
    pub schema_version: u32,
}

pub struct AuthScope {
    /// User ID for user-scoped queries
    pub user_id: Option<String>,
    /// Role/permission hash
    pub role_hash: [u8; 16],
    /// Whether query is public (no auth)
    pub is_public: bool,
}

impl CacheKey {
    pub fn to_string(&self) -> String {
        format!(
            "q:{}:{:?}:{}:{}",
            self.path,
            &self.args_hash[..8],
            self.module_version,
            self.schema_version
        )
    }
}
```

### Canonical Argument Hashing

```rust
pub fn canonicalize_and_hash(args: &Value) -> [u8; 32] {
    // 1. RFC 8785 JSON Canonicalization (JCS)
    let canonical = jcs_canonicalize(args);

    // 2. SHA-256 hash
    let mut hasher = Sha256::new();
    hasher.update(canonical.as_bytes());
    hasher.finalize().into()
}
```

## Cache Entry Structure

```rust
pub struct CacheEntry {
    /// Cached value
    pub value: Value,
    /// When entry was created
    pub created_at: Timestamp,
    /// When entry expires
    pub expires_at: Timestamp,
    /// Query dependencies (tables, indexes)
    pub dependencies: Vec<CacheDependency>,
    /// Result size in bytes
    pub size_bytes: usize,
    /// Cache hit count
    pub hits: AtomicU64,
}

pub enum CacheDependency {
    /// Whole table dependency
    Table { name: String },
    /// Specific row dependency
    Row { table: String, id: String },
    /// Index dependency
    Index { name: String },
    /// Custom dependency (for computed values)
    Custom { key: String },
}
```

## L1: Query Engine Cache

### Implementation

```rust
pub struct L1Cache {
    /// LRU cache with size limit
    inner: RwLock<LruCache<CacheKey, CacheEntry>>,
    /// Maximum size in bytes
    max_size: usize,
    /// Current size
    current_size: AtomicUsize,
    /// Hit/miss metrics
    metrics: CacheMetrics,
}

impl L1Cache {
    pub fn new(max_size_mb: usize) -> Self {
        Self {
            inner: RwLock::new(LruCache::new(NonZeroUsize::new(10000).unwrap())),
            max_size: max_size_mb * 1024 * 1024,
            current_size: AtomicUsize::new(0),
            metrics: CacheMetrics::default(),
        }
    }

    pub async fn get(&self, key: &CacheKey) -> Option<CacheEntry> {
        let entry = self.inner.read().get(key).cloned()?;

        // Check expiration
        if entry.expires_at < now() {
            return None;
        }

        // Update metrics
        entry.hits.fetch_add(1, Ordering::Relaxed);
        self.metrics.hits.inc();

        Some(entry)
    }

    pub async fn put(&self, key: CacheKey, entry: CacheEntry) {
        // Evict if necessary
        while self.current_size.load(Ordering::Relaxed) + entry.size_bytes > self.max_size {
            self.evict_lru().await;
        }

        self.current_size.fetch_add(entry.size_bytes, Ordering::Relaxed);
        self.inner.write().put(key, entry);
    }

    async fn evict_lru(&self) {
        if let Some((key, entry)) = self.inner.write().pop_lru() {
            self.current_size.fetch_sub(entry.size_bytes, Ordering::Relaxed);
            self.metrics.evictions.inc();
        }
    }
}
```

### Configuration

```rust
pub struct L1Config {
    /// Max cache size in MB
    pub max_size_mb: usize,      // default: 256
    /// Max entries
    pub max_entries: usize,      // default: 10000
    /// Default TTL for query results
    pub default_ttl: Duration,   // default: 5 minutes
    /// TTL for static queries (no tables)
    pub static_ttl: Duration,    // default: 1 hour
}
```

## L2: Gateway Cache (Redis)

### Implementation

```rust
pub struct L2Cache {
    /// Redis connection pool
    redis: Pool<RedisConnection>,
    /// Serialization format
    format: SerializationFormat,
}

impl L2Cache {
    pub async fn get(&self, key: &CacheKey) -> Result<Option<CacheEntry>, Error> {
        let key_str = key.to_string();
        let data: Option<Vec<u8>> = redis::cmd("GET")
            .arg(&key_str)
            .query_async(&mut self.redis.get().await?)
            .await?;

        match data {
            Some(bytes) => {
                let entry: CacheEntry = self.format.deserialize(&bytes)?;
                Ok(Some(entry))
            }
            None => Ok(None),
        }
    }

    pub async fn put(&self, key: &CacheKey, entry: &CacheEntry) -> Result<(), Error> {
        let key_str = key.to_string();
        let data = self.format.serialize(entry)?;
        let ttl_secs = (entry.expires_at - now()).as_secs();

        redis::cmd("SETEX")
            .arg(&key_str)
            .arg(ttl_secs)
            .arg(data)
            .query_async(&mut self.redis.get().await?)
            .await?;

        Ok(())
    }

    /// Invalidate by pattern (e.g., on table change)
    pub async fn invalidate_pattern(&self, pattern: &str) -> Result<u64, Error> {
        let mut conn = self.redis.get().await?;
        let keys: Vec<String> = redis::cmd("KEYS")
            .arg(pattern)
            .query_async(&mut conn)
            .await?;

        if !keys.is_empty() {
            redis::cmd("DEL")
                .arg(&keys)
                .query_async(&mut conn)
                .await?;
        }

        Ok(keys.len() as u64)
    }
}
```

### Configuration

```rust
pub struct L2Config {
    /// Redis URL
    pub redis_url: String,
    /// Connection pool size
    pub pool_size: usize,        // default: 10
    /// Default TTL
    pub default_ttl: Duration,   // default: 10 minutes
    /// Max entry size (larger entries not cached)
    pub max_entry_size: usize,   // default: 1MB
}
```

## L3: Client Cache

### Implementation

The client cache is part of the client SDK. See `client_sdk.md` for details.

```typescript
interface ClientCache {
  // Map from query key to cached result
  entries: Map<string, CacheEntry>;

  // Maximum entries
  maxEntries: number;

  // Current module version (invalidates on change)
  moduleVersion: string;
}
```

## Cache Invalidation

### Strategies

1. **TTL Expiration**: Entries expire automatically
2. **Dependency Tracking**: Invalidate when dependencies change
3. **Version Bumping**: Module/schema changes invalidate all
4. **Manual Invalidation**: Admin API for clearing

### Dependency Tracking

```rust
pub struct InvalidationTracker {
    /// Map from dependency to cache keys
    dependency_index: DashMap<CacheDependency, Vec<CacheKey>>,
}

impl InvalidationTracker {
    /// Register a cache entry's dependencies
    pub fn register(&self, key: &CacheKey, dependencies: &[CacheDependency]) {
        for dep in dependencies {
            self.dependency_index
                .entry(dep.clone())
                .or_insert_with(Vec::new)
                .push(key.clone());
        }
    }

    /// Invalidate all entries depending on a changed resource
    pub async fn invalidate(&self, dependency: &CacheDependency) {
        if let Some(keys) = self.dependency_index.remove(dependency) {
            for key in keys.1 {
                // Remove from L1
                L1_CACHE.remove(&key).await;
                // Remove from L2
                L2_CACHE.remove(&key).await;
            }
        }
    }
}
```

### Invalidation Events

| Event | Action | Scope |
|-------|--------|-------|
| Row inserted | Invalidate row + table queries | Targeted |
| Row updated | Invalidate row + table queries | Targeted |
| Row deleted | Invalidate row + table queries | Targeted |
| Table dropped | Invalidate all table queries | Broad |
| Schema migrated | Invalidate all queries | Global |
| Module deployed | Invalidate all queries | Global |
| Index changed | Invalidate index queries | Targeted |

## Cache Warming

### Pre-computation

```rust
pub struct CacheWarmer {
    /// Queries to warm
    warmup_queries: Vec<WarmupQuery>,
}

pub struct WarmupQuery {
    pub path: String,
    pub args: Value,
    pub schedule: WarmupSchedule,
}

pub enum WarmupSchedule {
    /// Run on startup
    OnStartup,
    /// Run periodically
    Interval(Duration),
    /// Run after invalidation
    AfterInvalidation,
}
```

## Consistency Guarantees

### Read-Through

```
Client -> Cache -> DB (on miss) -> Cache (store) -> Client
```

### Write-Through

```
Mutation -> DB -> Invalidate Cache -> Client (update)
```

### Consistency Levels

| Level | Description | Use Case |
|-------|-------------|----------|
| **Strong** | No stale reads | Financial data |
| **Eventual** | May see stale data for TTL | Analytics |
| **Session** | Consistent within session | User state |

## Performance Characteristics

### Target Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| L1 Hit Rate | > 80% | Percentage |
| L2 Hit Rate | > 50% | Percentage |
| L1 Latency | < 1ms | P99 |
| L2 Latency | < 5ms | P99 |
| Miss Penalty | Variable | Query time |

### Monitoring

```rust
pub struct CacheMetrics {
    /// L1 hits
    pub l1_hits: Counter,
    /// L1 misses
    pub l1_misses: Counter,
    /// L2 hits
    pub l2_hits: Counter,
    /// L2 misses
    pub l2_misses: Counter,
    /// Evictions
    pub evictions: Counter,
    /// Invalidations
    pub invalidations: Counter,
    /// Cache size
    pub size_bytes: Gauge,
    /// Entry count
    pub entry_count: Gauge,
}
```

## Security

### Auth Scope Isolation

```rust
/// Ensure users can't see other users' cached data
fn check_auth_scope(entry: &CacheEntry, auth: &Auth) -> bool {
    match &entry.key.auth_scope {
        AuthScope { is_public: true, .. } => true,
        AuthScope { user_id: Some(uid), .. } => {
            auth.user_id() == Some(uid)
        }
        _ => false,
    }
}
```

### Sensitive Data

- Never cache queries with `auth.token_claim()` calls
- Never cache queries using row-level security
- Use encryption at rest for L2 cache

## Configuration Example

```yaml
caching:
  l1:
    enabled: true
    max_size_mb: 256
    max_entries: 10000
    default_ttl: 300s

  l2:
    enabled: true
    redis_url: "redis://localhost:6379"
    pool_size: 10
    default_ttl: 600s
    max_entry_size: 1048576

  invalidation:
    dependency_tracking: true
    async_invalidation: true

  warming:
    enabled: true
    queries:
      - path: "projects:list"
        args: { "limit": 100 }
        schedule: "on_startup"
```

## Related Specifications

- `query_planner.md` - Query planning and optimization
- `sync_protocol.md` - Subscription invalidation
- `client_sdk.md` - Client-side caching
- `storage.md` - Storage backend integration
