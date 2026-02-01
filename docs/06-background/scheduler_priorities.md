# Scheduler Job Priorities

**Status:** Ready for Implementation
**Priority:** Medium
**Dependencies:** scheduler.md

This document specifies job priority and queue management for the Icing scheduler, enabling fine-grained control over job execution order and resource allocation.

## Overview

Job priorities allow developers to control the relative importance of scheduled jobs. Higher priority jobs are dequeued and executed before lower priority jobs, ensuring critical work is processed promptly.

## Priority Levels

### Built-in Priority Levels

| Level | Value | Use Case | SLA Target |
|-------|-------|----------|------------|
| **Critical** | 100 | System maintenance, alerts | < 1s |
| **High** | 75 | User-initiated actions | < 5s |
| **Normal** | 50 | Default background jobs | < 30s |
| **Low** | 25 | Batch processing, analytics | < 5m |
| **Background** | 10 | Cleanup, maintenance | Best effort |

### Custom Priorities

```rust
pub enum JobPriority {
    BuiltIn(BuiltInPriority),
    Custom(u8),  // 0-255
}

pub enum BuiltInPriority {
    Critical = 100,
    High = 75,
    Normal = 50,
    Low = 25,
    Background = 10,
}

impl JobPriority {
    pub fn to_u8(&self) -> u8 {
        match self {
            JobPriority::BuiltIn(b) => *b as u8,
            JobPriority::Custom(v) => *v,
        }
    }
}
```

## Priority Queue Architecture

### Multi-Queue Design

```
┌─────────────────────────────────────────────────────────────┐
│                    Priority Queue Manager                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│  │  Critical   │ │    High     │ │   Normal    │           │
│  │    Queue    │ │    Queue    │ │    Queue    │           │
│  │   (FIFO)    │ │   (FIFO)    │ │   (FIFO)    │           │
│  └──────┬──────┘ └──────┬──────┘ └──────┬──────┘           │
│         │               │               │                  │
│         └───────────────┼───────────────┘                  │
│                         │                                  │
│                         ▼                                  │
│              ┌─────────────────────┐                       │
│              │   Priority Selector │                       │
│              │                     │                       │
│              │ - Weighted round    │                       │
│              │   robin             │                       │
│              │ - Priority aging    │                       │
│              │ - Resource quotas   │                       │
│              └──────────┬──────────┘                       │
│                         │                                  │
│                         ▼                                  │
│              ┌─────────────────────┐                       │
│              │    Job Executor     │                       │
│              └─────────────────────┘                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Queue Configuration

```rust
pub struct PriorityQueueConfig {
    /// Number of priority levels
    pub priority_levels: usize,
    /// Weight for each level (controls selection frequency)
    pub level_weights: Vec<u32>,
    /// Maximum queue depth per level
    pub max_depth_per_level: Vec<usize>,
    /// Aging configuration to prevent starvation
    pub aging_config: AgingConfig,
    /// Resource quotas per level
    pub resource_quotas: ResourceQuotas,
}

pub struct AgingConfig {
    /// Time before job priority is increased
    pub aging_threshold: Duration,
    /// Priority increment amount
    pub aging_increment: u8,
    /// Maximum priority from aging
    pub max_aged_priority: u8,
}

pub struct ResourceQuotas {
    /// Max concurrent jobs per priority level
    pub concurrent_jobs: Vec<u32>,
    /// Max CPU percentage per level
    pub cpu_percentage: Vec<f32>,
    /// Max memory percentage per level
    pub memory_percentage: Vec<f32>,
}
```

## API Design

### Scheduling with Priority

```typescript
// Schedule with built-in priority
await scheduler.runAfter(0, api.jobs.processPayment, {
  priority: "high"
});

// Schedule with custom priority (0-255)
await scheduler.runAfter(0, api.jobs.batchAnalytics, {
  priority: 15  // Lower than background
});

// Cron with priority
export default cron({
  schedule: "0 * * * *",
  priority: "low",
  handler: async (ctx) => {
    // Hourly analytics at low priority
  }
});
```

### Rust SDK

```rust
use icing::scheduler::{Scheduler, JobPriority};

// Schedule high priority job
scheduler.schedule(
    ScheduleRequest {
        function: "payments::process".to_string(),
        args: json!({"order_id": order_id}),
        delay: Duration::zero(),
        priority: JobPriority::High,
        dedupe_key: Some(format!("payment:{}", order_id)),
    }
).await?;

// Schedule background job with custom priority
scheduler.schedule(
    ScheduleRequest {
        function: "analytics::aggregate".to_string(),
        args: json!({}),
        delay: Duration::from_secs(3600),
        priority: JobPriority::Custom(20),
        dedupe_key: None,
    }
).await?;
```

### Priority Inheritance

Jobs can inherit priority from parent jobs or user context:

```rust
pub struct JobContext {
    pub priority: JobPriority,
    pub inherited_from: Option<String>,
    pub user_id: Option<String>,
}

impl Scheduler {
    /// Schedule with inherited priority from current job
    pub async fn schedule_inherited(
        &self,
        request: ScheduleRequest,
    ) -> Result<JobId, Error> {
        let current_priority = self.current_context().priority;

        // Optionally boost or reduce priority
        let adjusted_priority = match request.priority_boost {
            Some(boost) => current_priority.adjust(boost),
            None => current_priority,
        };

        self.schedule(ScheduleRequest {
            priority: adjusted_priority,
            ..request
        }).await
    }
}
```

## Priority Selection Algorithm

### Weighted Round Robin

```rust
pub struct PrioritySelector {
    config: PriorityQueueConfig,
    /// Current selection cursor
    cursor: AtomicUsize,
    /// Jobs selected from each level
    selection_counts: Vec<AtomicUsize>,
}

impl PrioritySelector {
    /// Select next job to execute
    pub fn select_job(
        &self,
        queues: &[Queue],
    ) -> Option<Job> {
        let levels = queues.len();

        // Try each level starting from highest priority
        for level in (0..levels).rev() {
            let weight = self.config.level_weights[level];
            let selected = self.selection_counts[level].load(Ordering::Relaxed);

            // Check if this level has quota remaining
            if selected < weight {
                if let Some(job) = queues[level].dequeue() {
                    self.selection_counts[level].fetch_add(1, Ordering::Relaxed);
                    return Some(job);
                }
            }
        }

        // Reset counters and try again
        self.reset_counters();
        self.select_job(queues)
    }

    fn reset_counters(&self) {
        for count in &self.selection_counts {
            count.store(0, Ordering::Relaxed);
        }
    }
}
```

### Priority Aging

Prevent starvation of low-priority jobs:

```rust
pub struct PriorityAging {
    config: AgingConfig,
    /// Job entry timestamps
    job_timestamps: DashMap<JobId, Instant>,
}

impl PriorityAging {
    /// Apply aging to job priority
    pub fn apply_aging(
        &self,
        job: &mut Job,
    ) {
        let entry_time = self.job_timestamps
            .get(&job.id)
            .map(|t| *t)
            .unwrap_or_else(Instant::now);

        let wait_time = entry_time.elapsed();

        if wait_time > self.config.aging_threshold {
            let age_increments = (wait_time.as_secs() /
                self.config.aging_threshold.as_secs()) as u8;

            let new_priority = (job.priority +
                age_increments * self.config.aging_increment)
                .min(self.config.max_aged_priority);

            if new_priority != job.priority {
                job.priority = new_priority;
                job.aged = true;

                trace!(
                    job_id = %job.id,
                    new_priority = new_priority,
                    "Job priority increased due to aging"
                );
            }
        }
    }

    /// Move aged jobs to appropriate queues
    pub async fn rebalance_queues(
        &self,
        queues: &mut [Queue],
    ) {
        for level in 0..queues.len() {
            let aged_jobs: Vec<Job> = queues[level]
                .drain_filter(|job| {
                    if let Some(entry) = self.job_timestamps.get(&job.id) {
                        entry.elapsed() > self.config.aging_threshold
                    } else {
                        false
                    }
                })
                .collect();

            for mut job in aged_jobs {
                self.apply_aging(&mut job);
                let new_level = self.priority_to_level(job.priority);
                queues[new_level].enqueue(job);
            }
        }
    }
}
```

## Resource Quotas

### Per-Priority Resource Limits

```rust
pub struct ResourceGovernor {
    config: ResourceQuotas,
    /// Current usage per level
    usage: Vec<ResourceUsage>,
}

pub struct ResourceUsage {
    pub concurrent_jobs: AtomicU32,
    pub cpu_time: AtomicU64,
    pub memory_bytes: AtomicUsize,
}

impl ResourceGovernor {
    /// Check if job can be executed given resource quotas
    pub fn can_execute(
        &self,
        priority_level: usize,
    ) -> bool {
        let usage = &self.usage[priority_level];
        let quota = &self.config.concurrent_jobs[priority_level];

        usage.concurrent_jobs.load(Ordering::Relaxed) < *quota
    }

    /// Reserve resources for job execution
    pub fn reserve(&self,
        priority_level: usize,
        estimated_resources: ResourceEstimate,
    ) -> Reservation {
        let usage = &self.usage[priority_level];

        usage.concurrent_jobs.fetch_add(1, Ordering::Relaxed);

        Reservation {
            level: priority_level,
            resources: estimated_resources,
        }
    }

    /// Release resources after job completion
    pub fn release(&self,
        reservation: Reservation,
        actual_resources: ResourceUsage,
    ) {
        let usage = &self.usage[reservation.level];

        usage.concurrent_jobs.fetch_sub(1, Ordering::Relaxed);
        usage.cpu_time.fetch_add(
            actual_resources.cpu_time.load(Ordering::Relaxed),
            Ordering::Relaxed
        );
    }
}
```

## Priority Escalation

### Automatic Escalation Rules

```rust
pub struct EscalationRule {
    /// Condition that triggers escalation
    pub condition: EscalationCondition,
    /// Target priority when triggered
    pub target_priority: JobPriority,
    /// Whether to notify on escalation
    pub notify: bool,
}

pub enum EscalationCondition {
    /// Job has been pending too long
    PendingDuration(Duration),
    /// Queue depth exceeds threshold
    QueueDepth { level: usize, threshold: usize },
    /// Time of day (e.g., business hours)
    TimeRange { start: Time, end: Time },
    /// Manual trigger
    Manual { triggered_by: String },
}

impl Scheduler {
    /// Evaluate and apply escalation rules
    pub async fn evaluate_escalations(
        &self,
    ) -> Result<Vec<Escalation>, Error> {
        let mut escalations = Vec::new();

        for job in self.pending_jobs().await? {
            for rule in &self.config.escalation_rules {
                if self.matches_condition(&job, &rule.condition).await? {
                    let escalation = self.escalate_job(&job, rule).await?;
                    escalations.push(escalation);
                    break;
                }
            }
        }

        Ok(escalations)
    }
}
```

## Queue Monitoring

### Metrics

```rust
pub struct PriorityQueueMetrics {
    /// Jobs queued per priority level
    pub jobs_queued: GaugeVec<["priority_level"]>,
    /// Jobs executed per priority level
    pub jobs_executed: CounterVec<["priority_level", "status"]>,
    /// Wait time per priority level
    pub wait_time_seconds: HistogramVec<["priority_level"]>,
    /// Processing time per priority level
    pub processing_time_seconds: HistogramVec<["priority_level"]>,
    /// Priority escalations
    pub escalations_total: CounterVec<["from_priority", "to_priority"]>,
    /// Starvation prevention (aging events)
    pub aging_events_total: Counter,
    /// Resource quota rejections
    pub quota_rejections_total: CounterVec<["priority_level", "resource_type"]>,
}
```

### Queue Depth Alerts

```yaml
alerts:
  - alert: HighPriorityQueueDepth
    expr: icing_scheduler_jobs_queued{priority="critical"} > 100
    for: 30s
    severity: warning
    annotations:
      summary: "Critical priority queue has {{ $value }} pending jobs"

  - alert: JobStarvation
    expr: rate(icing_scheduler_aging_events_total[5m]) > 10
    for: 1m
    severity: warning
    annotations:
      summary: "Jobs are being aged due to starvation"
```

## Best Practices

### 1. Priority Selection

```typescript
// Critical: System health, alerts
await scheduler.runAfter(0, api.alerts.send, {
  priority: "critical"
});

// High: User-initiated, time-sensitive
await scheduler.runAfter(0, api.emails.sendConfirmation, {
  priority: "high"
});

// Normal: Default background work
await scheduler.runAfter(0, api.workflows.process, {
  priority: "normal"  // or omit (default)
});

// Low: Batch processing, analytics
await scheduler.runAfter(0, api.analytics.aggregate, {
  priority: "low"
});

// Background: Cleanup, maintenance
await scheduler.runAfter(0, api.maintenance.purgeOldData, {
  priority: "background"
});
```

### 2. Avoid Priority Inversion

```rust
// BAD: Low priority job holding lock needed by high priority
async fn low_priority_job() {
    let lock = acquire_lock().await;  // Holds for long time
    // ... slow work
}

// GOOD: Use priority inheritance
async fn high_priority_job() {
    let lock = acquire_lock_with_inheritance().await;
    // Lock temporarily boosts holder to high priority
}
```

### 3. Monitor and Tune

```bash
# View queue statistics
icing scheduler stats --priority-breakdown

# View priority distribution
icing scheduler stats --histogram

# Adjust quotas based on usage
icing config set scheduler.quotas.high.concurrent_jobs=50
```

## Related Specifications

- `scheduler.md` - Job scheduling system
- `metrics_schema.md` - Queue metrics
- `observability.md` - Monitoring and alerting
