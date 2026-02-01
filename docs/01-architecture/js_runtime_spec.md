# JavaScript/TypeScript Runtime Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

Production-grade JS/TS UDF execution using Deno Core with V8 snapshots for fast startup.

## Overview

The JavaScript runtime executes user-defined functions using Deno Core (V8 bindings), not the full Deno runtime. It uses V8 snapshots for sub-100ms cold start times.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      JavaScript Runtime Architecture                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                        Isolate Pool                                 │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │   │
│  │  │  Isolate 1  │  │  Isolate 2  │  │  Isolate 3  │  │  Isolate N  │ │   │
│  │  │             │  │             │  │             │  │             │ │   │
│  │  │ - V8 Engine │  │ - V8 Engine │  │ - V8 Engine │  │ - V8 Engine │ │   │
│  │  │ - Snapshot  │  │ - Snapshot  │  │ - Snapshot  │  │ - Snapshot  │ │   │
│  │  │ - Syscalls  │  │ - Syscalls  │  │ - Syscalls  │  │ - Syscalls  │ │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘ │   │
│  │                                                                     │   │
│  │  Concurrency Limiter (per-client permits)                          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                              │                                               │
│           ┌──────────────────┼──────────────────┐                           │
│           ▼                  ▼                  ▼                           │
│    ┌────────────┐    ┌────────────┐    ┌────────────┐                      │
│    │  Syscall   │    │  Console   │    │   Crypto   │                      │
│    │  Router    │    │  Handler   │    │   (Web)    │                      │
│    └────────────┘    └────────────┘    └────────────┘                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## V8 Snapshot System

### Snapshot Creation

```rust
use deno_core::{JsRuntime, RuntimeOptions, SnapshotCreator};

/// Creates a V8 snapshot with the UDF runtime pre-loaded
pub struct UdfSnapshotBuilder {
    creator: SnapshotCreator,
    runtime: JsRuntime,
}

impl UdfSnapshotBuilder {
    /// Build base snapshot with runtime
    pub fn build() -> Result<Vec<u8>, SnapshotError> {
        let mut runtime = JsRuntime::new(RuntimeOptions {
            will_snapshot: true,
            ..Default::default()
        });

        // Execute runtime bootstrap code
        runtime.execute_script(
            "<bootstrap>",
            include_str!("./udf_runtime.js"),
        )?;

        // Create global.Icing object
        runtime.execute_script(
            "<init_icing>",
            r#"
                globalThis.Icing = {
                    _syscalls: new Map(),
                    _asyncOps: new Map(),
                };
            "#,
        )?;

        // Initialize crypto key support
        runtime.execute_script(
            "<init_crypto>",
            r#"
                globalThis.CryptoKey = class CryptoKey {
                    constructor(algorithm, extractable, usages, data) {
                        this.algorithm = algorithm;
                        this.extractable = extractable;
                        this.usages = usages;
                        this._data = data;
                    }
                };
            "#,
        )?;

        // Take snapshot
        let snapshot = runtime.snapshot();

        Ok(snapshot)
    }
}

/// Cache snapshot to disk
pub fn cache_snapshot(snapshot: &[u8], path: &Path) -> Result<(), std::io::Error> {
    std::fs::write(path, snapshot)
}

/// Load cached snapshot
pub fn load_cached_snapshot(path: &Path) -> Result<Vec<u8>, std::io::Error> {
    std::fs::read(path)
}
```

### Snapshot-based Isolate Creation

```rust
use deno_core::{JsRuntime, RuntimeOptions, CreateSnapshotOptions};

/// Configuration for isolate creation
#[derive(Clone, Debug)]
pub struct IsolateConfig {
    /// Maximum heap size in MB
    pub max_heap_size_mb: usize,
    /// Maximum ArrayBuffer allocation in MB
    pub max_array_buffer_mb: usize,
    /// Enable op sanitizers (for testing)
    pub enable_op_sanitizers: bool,
    /// Module loader configuration
    pub module_loader: Arc<dyn ModuleLoader>,
}

impl Default for IsolateConfig {
    fn default() -> Self {
        Self {
            max_heap_size_mb: 128,
            max_array_buffer_mb: 64,
            enable_op_sanitizers: false,
            module_loader: Arc::new(DefaultModuleLoader),
        }
    }
}

/// Creates a new V8 isolate from snapshot
pub fn create_isolate(
    snapshot: &[U8],
    config: IsolateConfig,
) -> Result<JsRuntime, IsolateError> {
    let max_heap_size = config.max_heap_size_mb * 1024 * 1024;
    let max_array_buffer = config.max_array_buffer_mb * 1024 * 1024;

    let runtime = JsRuntime::new(RuntimeOptions {
        // Load from snapshot
        startup_snapshot: Some(deno_core::Snapshot::Just(snapshot)),

        // Memory limits
        create_params: Some(
            v8::CreateParams::default()
                .heap_limits(0, max_heap_size)
                .array_buffer_allocator(
                    LimitedArrayBufferAllocator::new(max_array_buffer)
                ),
        ),

        // Module loader
        module_loader: Some(config.module_loader),

        // Extensions with syscalls
        extensions: vec![
            icing_syscalls::init_ops(),
        ],

        // Op sanitizers for testing
        op_sanitizers: config.enable_op_sanitizers,

        ..Default::default()
    });

    Ok(runtime)
}

/// ArrayBuffer allocator with memory limits
pub struct LimitedArrayBufferAllocator {
    inner: v8::UniqueRef<v8::ArrayBuffer::Allocator>,
    limit: AtomicUsize,
    current: AtomicUsize,
}

impl LimitedArrayBufferAllocator {
    pub fn new(limit_bytes: usize) -> Self {
        Self {
            inner: v8::new_default_allocator(),
            limit: AtomicUsize::new(limit_bytes),
            current: AtomicUsize::new(0),
        }
    }

    fn track_allocation(&self, size: usize) -> Result<(), IsolateError> {
        let current = self.current.fetch_add(size, Ordering::SeqCst);
        if current + size > self.limit.load(Ordering::SeqCst) {
            self.current.fetch_sub(size, Ordering::SeqCst);
            return Err(IsolateError::ArrayBufferLimitExceeded {
                limit: self.limit.load(Ordering::SeqCst),
                requested: size,
                current,
            });
        }
        Ok(())
    }
}

impl v8::ArrayBuffer::Allocator for LimitedArrayBufferAllocator {
    fn allocate(&self, length: usize) -> *mut c_void {
        if let Err(e) = self.track_allocation(length) {
            // Log but don't panic - V8 will handle OOM
            tracing::error!("ArrayBuffer allocation failed: {}", e);
        }
        self.inner.allocate(length)
    }

    fn free(&self, data: *mut c_void, length: usize) {
        self.current.fetch_sub(length, Ordering::SeqCst);
        self.inner.free(data, length);
    }

    fn reallocate(
        &self,
        data: *mut c_void,
        old_length: usize,
        new_length: usize,
    ) -> *mut c_void {
        self.current.fetch_sub(old_length, Ordering::SeqCst);
        if let Err(e) = self.track_allocation(new_length) {
            tracing::error!("ArrayBuffer reallocation failed: {}", e);
        }
        self.inner.reallocate(data, old_length, new_length)
    }
}
```

## Isolate Pool

```rust
/// Pool of pre-warmed isolates for fast execution
pub struct IsolatePool {
    /// Available isolates (pre-warmed)
    available: ArrayQueue<PooledIsolate>,
    /// Total capacity
    capacity: usize,
    /// Snapshot data (shared)
    snapshot: Arc<Vec<u8>>,
    /// Configuration
    config: IsolateConfig,
    /// Concurrency limiter per organization
    concurrency_limiter: Arc<ConcurrencyLimiter>,
}

/// A pooled isolate ready for execution
pub struct PooledIsolate {
    runtime: JsRuntime,
    last_used: Instant,
    execution_count: u32,
}

impl IsolatePool {
    pub fn new(
        capacity: usize,
        snapshot: Arc<Vec<u8>>,
        config: IsolateConfig,
    ) -> Self {
        let pool = Self {
            available: ArrayQueue::new(capacity),
            capacity,
            snapshot,
            config,
            concurrency_limiter: Arc::new(ConcurrencyLimiter::new()),
        };

        // Pre-warm isolates
        pool.pre_warm();

        pool
    }

    /// Pre-warm isolates to reduce cold start time
    fn pre_warm(&self) {
        for _ in 0..self.capacity {
            match create_isolate(&self.snapshot,
                self.config.clone()
            ) {
                Ok(runtime) => {
                    let isolate = PooledIsolate {
                        runtime,
                        last_used: Instant::now(),
                        execution_count: 0,
                    };
                    let _ = self.available.push(isolate);
                }
                Err(e) => {
                    tracing::error!("Failed to pre-warm isolate: {}", e);
                }
            }
        }
    }

    /// Acquire an isolate from the pool
    pub async fn acquire(
        &self,
        organization_id: &str,
    ) -> Result<IsolateHandle, PoolError> {
        // Check concurrency limit
        let permit = self.concurrency_limiter
            .acquire(organization_id)
            .await?;

        // Try to get from pool
        if let Some(isolate) = self.available.pop() {
            // Check if isolate needs recycling
            if isolate.execution_count > 1000 ||
               isolate.last_used.elapsed() > Duration::from_secs(300) {
                // Recreate isolate
                drop(isolate);
                let runtime = create_isolate(&self.snapshot,
                    self.config.clone()
                )?;

                return Ok(IsolateHandle {
                    runtime,
                    permit,
                    pool: self,
                });
            }

            return Ok(IsolateHandle {
                runtime: isolate.runtime,
                permit,
                pool: self,
            });
        }

        // Pool empty - create new isolate (cold start)
        let runtime = create_isolate(&self.snapshot,
            self.config.clone()
        )?;

        Ok(IsolateHandle {
            runtime,
            permit,
            pool: self,
        })
    }
}

/// Handle to an acquired isolate
pub struct IsolateHandle {
    runtime: JsRuntime,
    permit: ConcurrencyPermit,
    pool: &IsolatePool,
}

impl Drop for IsolateHandle {
    fn drop(&mut self) {
        // Return isolate to pool if healthy
        // In real impl, would check health before returning
    }
}
```

## Concurrency Limiter

```rust
/// Per-client concurrency limiter
pub struct ConcurrencyLimiter {
    /// Maps organization ID to current permits
    permits: RwLock<HashMap<String, Arc<Semaphore>>>,
    /// Default max concurrent executions per organization
    default_limit: usize,
}

impl ConcurrencyLimiter {
    pub fn new() -> Self {
        Self {
            permits: RwLock::new(HashMap::new()),
            default_limit: 10,
        }
    }

    /// Acquire a concurrency permit
    pub async fn acquire(
        &self,
        organization_id: &str,
    ) -> Result<ConcurrencyPermit, ConcurrencyError> {
        let permits = self.permits.read().await;

        let semaphore = permits.get(organization_id)
            .cloned()
            .unwrap_or_else(|| {
                Arc::new(Semaphore::new(self.default_limit))
            });

        drop(permits);

        match timeout(
            Duration::from_secs(30),
            semaphore.acquire()
        ).await {
            Ok(Ok(permit)) => {
                Ok(ConcurrencyPermit {
                    _permit: permit,
                    organization_id: organization_id.to_string(),
                })
            }
            Ok(Err(_)) => Err(ConcurrencyError::LimitExceeded),
            Err(_) => Err(ConcurrencyError::Timeout),
        }
    }

    /// Set limit for organization
    pub async fn set_limit(
        &self,
        organization_id: String,
        limit: usize,
    ) {
        let mut permits = self.permits.write().await;
        permits.insert(organization_id, Arc::new(Semaphore::new(limit)));
    }
}

pub struct ConcurrencyPermit {
    _permit: SemaphorePermit,
    organization_id: String,
}
```

## Syscall System

```rust
/// Syscall extension for Deno Core
#[op2(fast)]
pub fn op_icing_syscall(
    state: &mut OpState,
    #[string] name: String,
    #[buffer] args: &[u8],
) -> Result<Vec<u8>, SyscallError> {
    let syscall_handler = state
        .borrow::<SyscallHandler>()
        .clone();

    syscall_handler.call(&name, args)
}

/// Syscall handler trait
#[async_trait]
pub trait SyscallHandler: Send + Sync {
    async fn call(
        &self,
        name: &str,
        args: &[u8],
    ) -> Result<Vec<u8>, SyscallError>;
}

/// Deno extension initialization
pub fn init_ops() -> Extension {
    Extension {
        name: "icing_syscalls",
        ops: vec![
            op_icing_syscall::decl(),
            op_icing_console_log::decl(),
            op_icing_crypto_random::decl(),
            op_icing_db_query::decl(),
            op_icing_db_mutation::decl(),
            op_icing_http_fetch::decl(),
            op_icing_storage_get::decl(),
            op_icing_storage_put::decl(),
        ],
        ..Default::default()
    }
}

/// Console log syscall
#[op2(fast)]
#[string]
pub fn op_icing_console_log(
    state: &mut OpState,
    #[string] level: String,
    #[string] message: String,
) -> Result<(), SyscallError> {
    let function_path = state
        .borrow::<FunctionContext>()
        .function_path
        .clone();

    match level.as_str() {
        "debug" => tracing::debug!(%function_path, "{}", message),
        "info" => tracing::info!(%function_path, "{}", message),
        "warn" => tracing::warn!(%function_path, "{}", message),
        "error" => tracing::error!(%function_path, "{}", message),
        _ => tracing::info!(%function_path, "{}", message),
    }

    Ok(())
}

/// Crypto random bytes syscall
#[op2]
#[buffer]
pub fn op_icing_crypto_random(
    size: u32,
) -> Result<Vec<u8>, SyscallError> {
    let mut bytes = vec![0u8; size as usize];
    rand::thread_rng().fill_bytes(&mut bytes);
    Ok(bytes)
}
```

## UDF Runtime JavaScript

```javascript
// udf_runtime.js - Executed during snapshot creation

// Global Icing namespace
globalThis.Icing = {
  // Syscall registration
  _syscalls: new Map(),

  // Register a syscall
  _registerSyscall(name, handler) {
    this._syscalls.set(name, handler);
  },

  // Invoke syscall
  async _syscall(name, args) {
    const encoded = new TextEncoder().encode(JSON.stringify(args));
    const result = Deno.core.ops.op_icing_syscall(name, encoded);
    return JSON.parse(new TextDecoder().decode(result));
  },

  // Console proxy
  console: {
    debug: (...args) => {
      const message = args.map(a =>
        typeof a === 'object' ? JSON.stringify(a) : String(a)
      ).join(' ');
      Deno.core.ops.op_icing_console_log('debug', message);
    },
    log: (...args) => {
      const message = args.map(a =>
        typeof a === 'object' ? JSON.stringify(a) : String(a)
      ).join(' ');
      Deno.core.ops.op_icing_console_log('info', message);
    },
    warn: (...args) => {
      const message = args.map(a =>
        typeof a === 'object' ? JSON.stringify(a) : String(a)
      ).join(' ');
      Deno.core.ops.op_icing_console_log('warn', message);
    },
    error: (...args) => {
      const message = args.map(a =>
        typeof a === 'object' ? JSON.stringify(a) : String(a)
      ).join(' ');
      Deno.core.ops.op_icing_console_log('error', message);
    },
  },

  // Crypto API (subset of Web Crypto)
  crypto: {
    getRandomValues: (buffer) => {
      const bytes = Deno.core.ops.op_icing_crypto_random(buffer.length);
      buffer.set(bytes);
      return buffer;
    },

    subtle: {
      digest: async (algorithm, data) => {
        return Icing._syscall('crypto.digest', { algorithm, data });
      },

      sign: async (algorithm, key, data) => {
        return Icing._syscall('crypto.sign', { algorithm, key, data });
      },

      verify: async (algorithm, key, signature, data) => {
        return Icing._syscall('crypto.verify', {
          algorithm, key, signature, data
        });
      },
    },
  },

  // Database API
  db: {
    query: async (table, filter) => {
      return Icing._syscall('db.query', { table, filter });
    },

    get: async (table, id) => {
      return Icing._syscall('db.get', { table, id });
    },

    insert: async (table, document) => {
      return Icing._syscall('db.insert', { table, document });
    },

    patch: async (table, id, updates) => {
      return Icing._syscall('db.patch', { table, id, updates });
    },

    delete: async (table, id) => {
      return Icing._syscall('db.delete', { table, id });
    },
  },

  // HTTP API (actions only)
  http: {
    fetch: async (url, options = {}) => {
      return Icing._syscall('http.fetch', { url, options });
    },
  },

  // Storage API
  storage: {
    get: async (id) => {
      return Icing._syscall('storage.get', { id });
    },

    put: async (data, options) => {
      return Icing._syscall('storage.put', { data, options });
    },

    delete: async (id) => {
      return Icing._syscall('storage.delete', { id });
    },

    generateUploadUrl: async () => {
      return Icing._syscall('storage.generateUploadUrl', {});
    },
  },

  // Scheduler API (actions only)
  scheduler: {
    runAfter: async (delayMs, functionReference, args) => {
      return Icing._syscall('scheduler.runAfter', {
        delayMs, functionReference, args
      });
    },

    runAt: async (timestamp, functionReference, args) => {
      return Icing._syscall('scheduler.runAt', {
        timestamp, functionReference, args
      });
    },
  },
};

// Override global console
globalThis.console = Icing.console;

// Polyfill for setTimeout/clearTimeout
let timeoutId = 0;
const timeouts = new Map();

globalThis.setTimeout = (callback, delay, ...args) => {
  const id = ++timeoutId;
  // In real impl, would use actual timer
  timeouts.set(id, { callback, args, scheduled: Date.now() + delay });
  return id;
};

globalThis.clearTimeout = (id) => {
  timeouts.delete(id);
};

// Freeze Icing object to prevent modifications
Object.freeze(Icing);
Object.freeze(Icing.console);
Object.freeze(Icing.crypto);
Object.freeze(Icing.db);
Object.freeze(Icing.http);
Object.freeze(Icing.storage);
Object.freeze(Icing.scheduler);
```

## Error Types

```rust
#[derive(Debug, thiserror::Error)]
pub enum IsolateError {
    #[error("Snapshot creation failed: {0}")]
    SnapshotCreation(String),

    #[error("Isolate creation failed: {0}")]
    Creation(String),

    #[error("ArrayBuffer limit exceeded: limit={limit}, requested={requested}, current={current}")]
    ArrayBufferLimitExceeded {
        limit: usize,
        requested: usize,
        current: usize,
    },

    #[error("Heap limit exceeded")]
    HeapLimitExceeded,

    #[error("Execution timeout")]
    ExecutionTimeout,

    #[error("Syscall error: {0}")]
    Syscall(String),

    #[error("V8 error: {0}")]
    V8(String),
}

#[derive(Debug, thiserror::Error)]
pub enum PoolError {
    #[error("Pool exhausted")]
    Exhausted,

    #[error("Isolate creation failed: {0}")]
    IsolateCreation(#[from] IsolateError),

    #[error("Concurrency limit exceeded for organization: {0}")]
    ConcurrencyLimitExceeded(String),
}

#[derive(Debug, thiserror::Error)]
pub enum ConcurrencyError {
    #[error("Concurrency limit exceeded")]
    LimitExceeded,

    #[error("Timeout acquiring permit")]
    Timeout,
}
```

## Performance Metrics

```rust
/// Isolate performance metrics
#[derive(Clone, Debug, Default)]
pub struct IsolateMetrics {
    /// Cold start time in milliseconds
    pub cold_start_ms: f64,
    /// Warm start time in milliseconds
    pub warm_start_ms: f64,
    /// Average execution time
    pub avg_execution_ms: f64,
    /// Memory usage in bytes
    pub memory_bytes: usize,
    /// Number of executions
    pub execution_count: u64,
}

impl IsolatePool {
    /// Get pool metrics
    pub fn metrics(&self) -> PoolMetrics {
        PoolMetrics {
            available_isolates: self.available.len(),
            total_capacity: self.capacity,
            utilization_pct: (1.0 - (self.available.len() as f64 /
                self.capacity as f64)) * 100.0,
        }
    }
}

#[derive(Clone, Debug)]
pub struct PoolMetrics {
    pub available_isolates: usize,
    pub total_capacity: usize,
    pub utilization_pct: f64,
}
```

## Configuration

```toml
# icing.toml - JavaScript runtime configuration

[js_runtime]
# Isolate pool configuration
isolate_pool_size = 50
pre_warm_isolates = true

# Memory limits (MB)
max_heap_size_mb = 128
max_array_buffer_mb = 64

# Concurrency limits
max_concurrent_per_organization = 10
concurrency_acquire_timeout_secs = 30

# Snapshot configuration
snapshot_path = "./snapshots/udf_base.bin"
recreate_snapshot_on_startup = false

# Execution limits
max_execution_time_ms = 5000
max_startup_time_ms = 100

# Module loading
module_cache_size = 1000
```
