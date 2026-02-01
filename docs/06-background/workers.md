# Worker Pool Management

**Status:** Specified  
**Priority:** High  
**Dependencies:** Scheduler, Jobs

Worker pools execute background jobs with configurable concurrency, resource limits, and scaling policies.

## Overview

Workers consume jobs from queues and execute them in isolated environments. The worker pool manages:
- **Concurrency**: Number of simultaneous job executions
- **Scaling**: Dynamic worker count based on queue depth
- **Resource Management**: Memory, CPU, and connection limits
- **Health Monitoring**: Worker liveness and recovery

```
┌──────────────────────────────────────────────────────────────┐
│                     Worker Pool                               │
├──────────────────────────────────────────────────────────────┤
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐         │
│  │ Worker  │  │ Worker  │  │ Worker  │  │ Worker  │  ...     │
│  │   #1    │  │   #2    │  │   #3    │  │   #4    │         │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘         │
│       │            │            │            │               │
│       └────────────┴────────────┴────────────┘               │
│                         │                                    │
│                    ┌────┴────┐                               │
│                    │  Queue  │                               │
│                    │ Consumer│                               │
│                    └────┬────┘                               │
│                         │                                    │
│                    ┌────┴────┐                               │
│                    │  Jobs   │                               │
│                    │  Queue  │                               │
│                    └─────────┘                               │
└──────────────────────────────────────────────────────────────┘
```

## Worker Configuration

### Default Worker Pool

```toml
# orbit.toml
[workers]
min_workers = 2
max_workers = 20
concurrency_per_worker = 5
queue_poll_interval_ms = 1000
```

### Dedicated Queues

```toml
# Separate pools for different job types
[[workers.queues]]
name = "default"
min_workers = 2
max_workers = 10
concurrency = 5

[[workers.queues]]
name = "high_priority"
min_workers = 1
max_workers = 5
concurrency = 10
priority = 100

[[workers.queues]]
name = "batch_processing"
min_workers = 0
max_workers = 50
concurrency = 2
autoscaling = { scale_up_threshold = 100, scale_down_threshold = 10 }
```

### Queue Assignment

```typescript
// Assign job to specific queue
export default job({
  queue: 'high_priority',
  handler: async (ctx, args) => {
    // Process high priority task
  },
});
```

## Worker Lifecycle

### States

```rust
enum WorkerState {
    Starting,      // Initializing worker
    Idle,          // Waiting for job
    Claiming,      // Acquiring job from queue
    Running,       // Executing job
    Draining,      // Completing in-flight jobs
    Stopping,      // Graceful shutdown
    Error,         // Worker encountered error
}
```

### Startup

1. Establish database connection pool
2. Subscribe to job queue
3. Report health to control plane
4. Begin polling for jobs

### Job Execution

```
┌─────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────┐
│Poll │───▶│ Claim   │───▶│ Execute │───▶│ Record  │───▶│Idle │
│     │    │ Job     │    │ Job     │    │ Result  │    │     │
└─────┘    └────┬────┘    └────┬────┘    └────┬────┘    └─────┘
                │              │              │
                ▼              ▼              ▼
           No jobs         Timeout       Store result
           available       exceeded      Update metrics
```

### Graceful Shutdown

```rust
impl Worker {
    async fn graceful_shutdown(&mut self) {
        // Stop accepting new jobs
        self.state = WorkerState::Draining;
        
        // Wait for in-flight jobs (with timeout)
        let timeout = Duration::from_secs(30);
        tokio::time::timeout(timeout, self.wait_for_jobs()).await;
        
        // Release claimed jobs back to queue
        self.release_claimed_jobs().await;
        
        self.state = WorkerState::Stopped;
    }
}
```

## Autoscaling

### Metrics-Based Scaling

```toml
[workers.autoscaling]
enabled = true
scale_up_threshold = 100      # Queue depth to trigger scale up
scale_down_threshold = 10     # Queue depth to trigger scale down
cooldown_seconds = 60         # Min time between scaling events
max_scale_up_step = 5         # Max workers to add at once
max_scale_down_step = 2       # Max workers to remove at once
```

### Schedule-Based Scaling

```toml
[[workers.schedules]]
cron = "0 9 * * 1-5"          # 9 AM weekdays
min_workers = 10
max_workers = 50

[[workers.schedules]]
cron = "0 18 * * 1-5"         # 6 PM weekdays
min_workers = 2
max_workers = 10
```

### Scaling Decision

```rust
fn evaluate_scaling(pool: &WorkerPool, metrics: &Metrics) -> ScalingAction {
    let queue_depth = metrics.queue_depth;
    let active_workers = pool.active_workers.len();
    let avg_wait_time = metrics.avg_wait_time_ms;
    
    // Scale up if queue is backing up
    if queue_depth > pool.config.scale_up_threshold 
        && active_workers < pool.config.max_workers {
        let needed = (queue_depth / pool.concurrency_per_worker).min(
            pool.config.max_scale_up_step
        );
        return ScalingAction::ScaleUp(needed);
    }
    
    // Scale down if underutilized
    if queue_depth < pool.config.scale_down_threshold 
        && active_workers > pool.config.min_workers
        && pool.idle_workers.len() > pool.config.min_workers {
        return ScalingAction::ScaleDown(pool.config.max_scale_down_step);
    }
    
    ScalingAction::NoChange
}
```

## Resource Management

### Memory Limits

```toml
[workers.resources]
max_memory_mb = 512           # Per worker process
oom_action = "restart_worker" # or "kill_job"
memory_check_interval_ms = 5000
```

### CPU Limits

```toml
[workers.resources]
cpu_shares = 1024             # Docker-style CPU shares
cpu_quota_percent = 50        # Max CPU % per worker
```

### Connection Pooling

```rust
struct WorkerResources {
    db_pool: Pool<Postgres>,
    http_client: reqwest::Client,
    storage_client: StorageClient,
}

impl WorkerResources {
    fn new(config: &WorkerConfig) -> Self {
        Self {
            db_pool: Pool::builder()
                .max_size(config.db_pool_size)
                .build(),
            http_client: reqwest::Client::builder()
                .timeout(Duration::from_secs(30))
                .pool_max_idle_per_host(10)
                .build(),
            storage_client: StorageClient::new(),
        }
    }
}
```

## Health Monitoring

### Health Checks

```rust
struct WorkerHealth {
    worker_id: String,
    state: WorkerState,
    current_job: Option<JobId>,
    jobs_processed: u64,
    jobs_failed: u64,
    avg_job_duration_ms: f64,
    memory_usage_mb: f64,
    cpu_usage_percent: f64,
    last_heartbeat: Timestamp,
}
```

### Heartbeat Protocol

```
Worker                    Control Plane
  │                            │
  ├────── Heartbeat ──────────▶│
  │  (every 10s)               │
  │                            │
  │◀──── Ack + Config ─────────┤
  │                            │
```

### Unhealthy Worker Detection

```rust
fn is_worker_healthy(health: &WorkerHealth) -> bool {
    let heartbeat_age = now() - health.last_heartbeat;
    
    // Check heartbeat freshness
    if heartbeat_age > Duration::from_secs(30) {
        return false;
    }
    
    // Check memory usage
    if health.memory_usage_mb > MAX_MEMORY_MB * 0.95 {
        return false;
    }
    
    // Check failure rate
    let total_jobs = health.jobs_processed + health.jobs_failed;
    if total_jobs > 10 {
        let failure_rate = health.jobs_failed as f64 / total_jobs as f64;
        if failure_rate > 0.5 {
            return false;
        }
    }
    
    true
}
```

## Worker Types

### Standard Workers

General-purpose workers for most jobs:

```toml
[[workers.pools]]
name = "standard"
queue = "default"
concurrency = 5
```

### GPU Workers

Specialized workers for ML/AI jobs:

```toml
[[workers.pools]]
name = "gpu"
queue = "ml_inference"
concurrency = 1
required_resources = ["gpu:1"]
min_workers = 0
max_workers = 4
```

### Memory-Optimized Workers

For jobs requiring large memory:

```toml
[[workers.pools]]
name = "memory_optimized"
queue = "data_processing"
concurrency = 2
resources = { max_memory_mb = 8192 }
```

## Job Isolation

### Process Isolation

Each job runs in separate process:

```rust
async fn execute_job_isolated(job: Job) -> JobResult {
    let mut child = Command::new("orbit-worker")
        .arg("--job-id", &job.id)
        .arg("--sandbox")
        .spawn();
    
    let timeout = Duration::from_millis(job.timeout_ms);
    match tokio::time::timeout(timeout, child.wait()).await {
        Ok(Ok(exit_status)) => {
            if exit_status.success() {
                JobResult::Success
            } else {
                JobResult::Failed(exit_status.code())
            }
        }
        Ok(Err(e)) => JobResult::Failed(format!("Process error: {}", e)),
        Err(_) => JobResult::Timeout,
    }
}
```

### Resource Sandboxing

```rust
fn apply_sandbox_limits() {
    // Limit file descriptors
    setrlimit(RLIMIT_NOFILE, 1024, 1024);
    
    // Limit process count
    setrlimit(RLIMIT_NPROC, 50, 50);
    
    // Limit core dump size
    setrlimit(RLIMIT_CORE, 0, 0);
    
    // Create isolated temp directory
    let temp_dir = TempDir::new().unwrap();
    env::set_var("TMPDIR", temp_dir.path());
}
```

## Operational Commands

### CLI Management

```bash
# View worker pool status
orbit workers status

# Scale pool manually
orbit workers scale default --min 5 --max 20

# Drain pool (stop accepting new jobs)
orbit workers drain default

# Restart workers gracefully
orbit workers restart default

# View worker logs
orbit logs --workers --follow
```

### Admin API

```typescript
// Get pool status
const status = await admin.workers.getStatus('default');
console.log(status.activeWorkers); // 5
console.log(status.queuedJobs);    // 23

// Scale pool
await admin.workers.scale('default', {
  minWorkers: 10,
  maxWorkers: 50,
});

// List workers
const workers = await admin.workers.list({
  pool: 'default',
  state: 'running',
});
```

## Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `workers.active` | Gauge | `pool` | Current active workers |
| `workers.idle` | Gauge | `pool` | Current idle workers |
| `workers.jobs_processing` | Gauge | `pool`, `worker_id` | Jobs per worker |
| `workers.jobs_completed_total` | Counter | `pool` | Total completed jobs |
| `workers.jobs_failed_total` | Counter | `pool`, `error_type` | Failed jobs |
| `workers.job_duration_seconds` | Histogram | `pool` | Job execution time |
| `workers.scale_events_total` | Counter | `pool`, `direction` | Scale up/down events |

## Testing

```rust
#[tokio::test]
async fn test_worker_pool_scaling() {
    let pool = WorkerPool::new(test_config());
    
    // Add jobs to queue
    for i in 0..100 {
        pool.queue.enqueue(test_job(i)).await;
    }
    
    // Wait for scaling decision
    sleep(Duration::from_secs(2)).await;
    
    // Verify workers scaled up
    assert!(pool.active_workers.len() > 2);
    
    // Process all jobs
    pool.drain().await;
    
    // Verify all jobs completed
    assert_eq!(pool.queue.depth().await, 0);
}
```
