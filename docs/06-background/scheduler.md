# Scheduler and Cron

**Status:** Specified
**Priority:** High
**Dependencies:** Varies by section


This document specifies background job scheduling for actions and maintenance
work.

## Goals

- Schedule delayed and recurring work.
- Provide at-least-once execution with retries.
- Allow cancellations and status inspection.

## Job Types

- **One-off job**: execute after delay or at a specific timestamp.
- **Cron job**: recurring schedules in UTC.

## Scheduling API (Specified)
From backend functions:

```rust
use backend_sdk::scheduler::{schedule_job, ScheduleOptions};

schedule_job("reports:send", args, ScheduleOptions::new().delay_ms(60000))?;
```

Options:

- `delay_ms`: run after a delay.
- `execute_at_ms`: run at a specific time.
- `max_retries`: retry attempts.
- `name`: optional label.
- `dedupe_key`: optional idempotency key to prevent duplicates.
- `timeout_ms`: optional action timeout override.
- `priority`: optional queue priority.

Priority semantics (planned):

- Higher `priority` executes first; default is `0`.
- Equal priority preserves FIFO order.

## Job States

- `pending`
- `running`
- `completed`
- `failed`
- `cancelled`

Job payload (planned):

```text
{
  id: "job_...",
  name: "nightly_cleanup",
  handler: "maintenance:cleanup",
  args: {...},
  status: "pending",
  scheduled_at: "...",
  attempts: 0
}
```

## State Transitions (Specified)
- `pending` -> `running` -> `completed`
- `pending` -> `running` -> `failed` -> `pending` (retry)
- `pending` -> `cancelled`
- `running` -> `cancelled` (best-effort)

Cancellation semantics (planned):

- Cancelling a running job is best-effort; the handler may still complete.
- Cancelled jobs do not retry.

## Dedupe and Idempotency (Specified)
- If `dedupe_key` is provided, only one pending/running job may exist per
  `(handler, dedupe_key)`.
- Scheduling a duplicate returns the existing job id (no-op).
- Dedupe keys expire after the job completes or after a TTL window.

## Retries and Idempotency

- Jobs are retried with exponential backoff.
- Jobs may run more than once; handlers should be idempotent.
- The scheduler records attempt count and error information.

Visibility timeout (planned):

- Running jobs must heartbeat within a visibility window.
- If the window expires, the job is marked failed and retried.

## Job Inspection (Specified)
```rust
let job = ctx.scheduler.get_job(job_id)?;
let jobs = ctx.scheduler.list_jobs(JobFilter::new().status("failed"))?;
```

Job visibility:

- Actions can query job status via scheduler APIs.
- The admin API can list and inspect jobs for a deployment.

Schema: [scheduler_job_schema.json](../12-reference/schemas/scheduler_job_schema.json)

Example job inspection response (planned):

```text
{
  "id": "job_1",
  "status": "failed",
  "attempts": 3,
  "last_error": "timeout",
  "scheduled_at": "...",
  "handler": "maintenance:cleanup"
}
```

## Cron Definitions

Cron jobs are defined in a manifest or module entry:

```text
cron:
  nightly_cleanup:
    schedule: "0 3 * * *"
    handler: "maintenance:cleanup"
```

Schema: [cron_schema.json](../12-reference/schemas/cron_schema.json)

Labels (optional):

- `labels` can be attached to cron jobs for grouping or filtering in admin APIs.

Time zones (planned):

- Cron schedules are interpreted in UTC only.

## Limits (Specified)
- Max scheduled jobs per deployment.
- Max payload size per job.
- Concurrency limits to avoid overload.

Suggested defaults:

- Max payload size: 256KB
- Max retries: 10

## Testing

### Test Coverage Requirements

| Test Type | Target | Files |
|-----------|--------|-------|
| Unit Tests | 90%+ | `crates/scheduler/src/**/*.test.rs` |
| Integration Tests | 100% | `crates/scheduler/tests/integration_*.rs` |
| Cron Tests | All schedules | `crates/scheduler/tests/cron_*.rs` |
| Recovery Tests | Failure scenarios | `crates/scheduler/tests/recovery_*.rs` |

### Test Requirements

#### Job Scheduling Tests

| ID | Description | Priority |
|----|-------------|----------|
| SCH-001 | Job scheduled with delay executes at correct time | Required |
| SCH-002 | Job scheduled for specific timestamp executes correctly | Required |
| SCH-003 | Job with past timestamp executes immediately | Required |
| SCH-004 | Job payload stored correctly | Required |
| SCH-005 | Large payload rejected | Required |
| SCH-006 | Priority ordering respected | Required |
| SCH-007 | FIFO order for equal priority | Required |

#### Job State Tests

| ID | Description | Priority |
|----|-------------|----------|
| STATE-001 | Pending job transitions to running | Required |
| STATE-002 | Running job transitions to completed | Required |
| STATE-003 | Failed job transitions to pending for retry | Required |
| STATE-004 | Cancelled job doesn't execute | Required |
| STATE-005 | Running job can be cancelled (best-effort) | Required |
| STATE-006 | Job attempt count incremented on retry | Required |
| STATE-007 | Job error recorded on failure | Required |

#### Retry Tests

| ID | Description | Priority |
|----|-------------|----------|
| RETRY-001 | Exponential backoff applied | Required |
| RETRY-002 | Max retry limit enforced | Required |
| RETRY-003 | Retry delay increases exponentially | Required |
| RETRY-004 | Manual retry works after max retries | Required |
| RETRY-005 | Cancelled jobs don't retry | Required |

#### Dedupe Tests

| ID | Description | Priority |
|----|-------------|----------|
| DEDUP-001 | Duplicate with same key returns existing job | Required |
| DEDUP-002 | Different keys create separate jobs | Required |
| DEDUP-003 | Dedupe key expires after completion | Required |
| DEDUP-004 | Dedupe works across job states | Required |

#### Visibility Timeout Tests

| ID | Description | Priority |
|----|-------------|----------|
| VIS-001 | Heartbeat extends visibility | Required |
| VIS-002 | Missing heartbeat marks job failed | Required |
| VIS-003 | Job retried after visibility timeout | Required |

#### Cron Tests

| ID | Description | Priority |
|----|-------------|----------|
| CRON-001 | Cron schedule parsed correctly | Required |
| CRON-002 | Job created at scheduled time | Required |
| CRON-003 | Missed schedules handled (catch-up) | Required |
| CRON-004 | Cron job has correct labels | Required |
| CRON-005 | UTC timezone enforced | Required |

#### Job Inspection Tests

| ID | Description | Priority |
|----|-------------|----------|
| INSP-001 | Job status returned correctly | Required |
| INSP-002 | Job list filtered by status | Required |
| INSP-003 | Job list filtered by handler | Required |
| INSP-004 | Job details include attempts/errors | Required |

#### Concurrency Tests

| ID | Description | Priority |
|----|-------------|----------|
| CONC-001 | Multiple jobs execute concurrently | Required |
| CONC-002 | Concurrency limit enforced | Required |
| CONC-003 | Queue depth limit enforced | Required |

### Test Vectors

```rust
/// Scheduling test vectors
pub static SCHEDULE_TEST_VECTORS: &[ScheduleTestCase] = &[
    ScheduleTestCase {
        name: "immediate_execution",
        delay_ms: 0,
        expected_delay: Duration::ZERO,
    },
    ScheduleTestCase {
        name: "delayed_execution",
        delay_ms: 60000,
        expected_delay: Duration::from_millis(60000),
    },
    ScheduleTestCase {
        name: "past_timestamp",
        execute_at: now() - Duration::from_secs(3600),
        expected_behavior: ExecuteImmediately,
    },
];

/// Retry test vectors
pub static RETRY_TEST_VECTORS: &[RetryTestCase] = &[
    RetryTestCase {
        name: "exponential_backoff",
        attempt: 3,
        base_delay: Duration::from_secs(1),
        max_delay: Duration::from_secs(300),
        expected_delay: Duration::from_secs(4), // 1 * 2^2
    },
    RetryTestCase {
        name: "max_backoff_cap",
        attempt: 10,
        base_delay: Duration::from_secs(1),
        max_delay: Duration::from_secs(60),
        expected_delay: Duration::from_secs(60),
    },
];

/// Cron test vectors (UTC)
pub static CRON_TEST_VECTORS: &[CronTestCase] = &[
    CronTestCase {
        name: "daily_3am",
        schedule: "0 3 * * *",
        current: "2024-01-15T02:59:00Z",
        expected_next: "2024-01-15T03:00:00Z",
    },
    CronTestCase {
        name: "hourly",
        schedule: "0 * * * *",
        current: "2024-01-15T14:30:00Z",
        expected_next: "2024-01-15T15:00:00Z",
    },
    CronTestCase {
        name: "weekly_sunday",
        schedule: "0 0 * * 0",
        current: "2024-01-15T00:00:00Z", // Monday
        expected_next: "2024-01-21T00:00:00Z", // Next Sunday
    },
];
```

### Example Test Implementations

#### Unit Test: Job Scheduling

```rust
#[cfg(test)]
mod scheduler_tests {
    use super::*;

    /// Test: SCH-001 - Job scheduled with delay
    #[tokio::test]
    async fn test_job_scheduled_with_delay() {
        let scheduler = TestScheduler::new().await;
        let delay = Duration::from_millis(100);

        let job_id = scheduler.schedule(
            "reports::send",
            json!({"email": "test@example.com"}),
            ScheduleOptions::new().delay(delay)
        ).await.unwrap();

        // Job should be pending
        let job = scheduler.get_job(&job_id).await.unwrap();
        assert_eq!(job.status, JobStatus::Pending);

        // Wait for execution
        tokio::time::sleep(delay + Duration::from_millis(50)).await;

        // Job should be completed
        let job = scheduler.get_job(&job_id).await.unwrap();
        assert_eq!(job.status, JobStatus::Completed);
    }

    /// Test: DEDUP-001 - Duplicate job returns existing
    #[tokio::test]
    async fn test_dedupe_returns_existing() {
        let scheduler = TestScheduler::new().await;

        let job1 = scheduler.schedule(
            "reports::send",
            json!({}),
            ScheduleOptions::new()
                .dedupe_key("daily_report")
        ).await.unwrap();

        let job2 = scheduler.schedule(
            "reports::send",
            json!({}),
            ScheduleOptions::new()
                .dedupe_key("daily_report")
        ).await.unwrap();

        assert_eq!(job1, job2);
    }

    /// Test: RETRY-001 - Exponential backoff
    #[test]
    fn test_exponential_backoff() {
        let config = RetryConfig {
            max_attempts: 5,
            base_delay: Duration::from_secs(1),
            max_delay: Duration::from_secs(300),
            backoff_multiplier: 2.0,
        };

        assert_eq!(config.delay_for_attempt(1), Duration::from_secs(1));
        assert_eq!(config.delay_for_attempt(2), Duration::from_secs(2));
        assert_eq!(config.delay_for_attempt(3), Duration::from_secs(4));
        assert_eq!(config.delay_for_attempt(4), Duration::from_secs(8));
    }

    /// Test: VIS-002 - Visibility timeout marks job failed
    #[tokio::test]
    async fn test_visibility_timeout() {
        let scheduler = TestScheduler::new()
            .with_visibility_timeout(Duration::from_millis(100))
            .await;

        let job_id = scheduler.schedule(
            "slow::task",
            json!({}),
            ScheduleOptions::new()
        ).await.unwrap();

        // Don't heartbeat
        tokio::time::sleep(Duration::from_millis(200)).await;

        let job = scheduler.get_job(&job_id).await.unwrap();
        assert_eq!(job.status, JobStatus::Failed);
        assert!(job.last_error.contains("visibility timeout"));
    }
}
```

#### Integration Test: Full Job Lifecycle

```rust
/// Integration test: Full job lifecycle
#[tokio::test]
async fn test_job_lifecycle() {
    let (scheduler, executor) = TestScheduler::with_executor().await;

    // Schedule job
    let job_id = scheduler.schedule(
        "test::handler",
        json!({"data": "test"}),
        ScheduleOptions::new()
            .max_retries(2)
    ).await.unwrap();

    // Execute job (will fail first 2 times)
    executor.register_handler("test::handler", |args, attempt| {
        if attempt < 2 {
            Err("Temporary failure")
        } else {
            Ok(json!({"result": "success"}))
        }
    });

    // Wait for all retries
    tokio::time::sleep(Duration::from_secs(10)).await;

    // Verify final state
    let job = scheduler.get_job(&job_id).await.unwrap();
    assert_eq!(job.status, JobStatus::Completed);
    assert_eq!(job.attempts, 3);
}

/// Test: CRON-002 - Cron job creation
#[tokio::test]
async fn test_cron_job_execution() {
    let scheduler = TestScheduler::with_cron().await;

    // Register cron job
    scheduler.register_cron(CronJob {
        name: "test_cron".to_string(),
        schedule: "*/1 * * * *".to_string(), // Every minute
        handler: "cron::handler".to_string(),
    }).await;

    // Advance time by 2 minutes
    scheduler.advance_time(Duration::from_secs(120)).await;

    // Should have created 2 jobs
    let jobs = scheduler.list_jobs(
        JobFilter::new().handler("cron::handler")
    ).await;

    assert_eq!(jobs.len(), 2);
}
```

#### Cron Schedule Tests

```rust
#[cfg(test)]
mod cron_tests {
    use super::*;

    /// Test: CRON-001 - Cron schedule parsing
    #[test]
    fn test_cron_schedule_parsing() {
        let cases = vec![
            ("0 3 * * *", "Daily at 3am"),
            ("*/5 * * * *", "Every 5 minutes"),
            ("0 0 * * 0", "Weekly on Sunday"),
            ("0 0 1 * *", "Monthly on 1st"),
        ];

        for (schedule, description) in cases {
            let parsed = CronSchedule::parse(schedule);
            assert!(parsed.is_ok(), "Failed to parse: {} - {}", schedule, description);
        }
    }

    /// Test: CRON-001 - Invalid cron rejected
    #[test]
    fn test_invalid_cron_rejected() {
        let invalid = vec![
            "invalid",
            "60 * * * *", // Invalid minute
            "* *", // Too few fields
            "* * * * * *", // Too many fields
        ];

        for schedule in invalid {
            assert!(CronSchedule::parse(schedule).is_err());
        }
    }

    /// Test: CRON-002 - Next execution calculation
    #[test]
    fn test_cron_next_execution() {
        let schedule = CronSchedule::parse("0 3 * * *").unwrap();

        let current = parse_datetime("2024-01-15T02:00:00Z");
        let next = schedule.next_after(current);

        assert_eq!(next, parse_datetime("2024-01-15T03:00:00Z"));
    }
}
```

### Mock Implementations

```rust
/// Mock scheduler backend for testing
pub struct MockSchedulerBackend {
    jobs: Arc<Mutex<HashMap<JobId, Job>>>,
    queue: Arc<Mutex<VecDeque<JobId>>>,
}

impl SchedulerBackend for MockSchedulerBackend {
    async fn schedule(&self, job: Job) -> Result<JobId, Error> {
        let id = generate_job_id();
        self.jobs.lock().await.insert(id.clone(), job);
        self.queue.lock().await.push_back(id.clone());
        Ok(id)
    }

    async fn get_job(&self, id: &JobId) -> Result<Option<Job>, Error> {
        Ok(self.jobs.lock().await.get(id).cloned())
    }

    async fn update_status(&self, id: &JobId, status: JobStatus) -> Result<(), Error> {
        if let Some(job) = self.jobs.lock().await.get_mut(id) {
            job.status = status;
        }
        Ok(())
    }
}

/// Test job executor
pub struct TestExecutor {
    handlers: HashMap<String, Box<dyn Fn(Value, u32) -> Result<Value, String>>>,
}

impl TestExecutor {
    pub fn register_handler<F>(&mut self, name: &str, handler: F)
    where
        F: Fn(Value, u32) -> Result<Value, String> + 'static,
    {
        self.handlers.insert(name.to_string(), Box::new(handler));
    }
}
```

### Property Tests

```rust
use proptest::prelude::*;

/// Property: Scheduled jobs execute in order
proptest! {
    #[test]
    fn prop_jobs_execute_in_scheduled_order(
        delays in prop::collection::vec(1..1000u64, 1..100)
    ) {
        let scheduler = TestScheduler::new();
        let mut jobs = Vec::new();

        // Schedule jobs with random delays
        for delay in &delays {
            let id = scheduler.schedule(
                "test::noop",
                json!({}),
                ScheduleOptions::new().delay_ms(*delay)
            ).unwrap();
            jobs.push((id, *delay));
        }

        // Sort by delay
        jobs.sort_by_key(|(_, delay)| *delay);

        // Verify execution order matches schedule order
        let execution_order = scheduler.execution_order();
        prop_assert_eq!(
            jobs.iter().map(|(id, _)| id).collect::<Vec<_>>(),
            execution_order
        );
    }
}

/// Property: Dedupe key prevents duplicates
proptest! {
    #[test]
    fn prop_dedupe_prevents_duplicates(
        dedupe_key in "[a-z]{1,20}",
        count in 2..10usize
    ) {
        let scheduler = TestScheduler::new();
        let mut job_ids = HashSet::new();

        // Schedule same dedupe key multiple times
        for _ in 0..count {
            let id = scheduler.schedule(
                "test::handler",
                json!({}),
                ScheduleOptions::new().dedupe_key(&dedupe_key)
            ).unwrap();
            job_ids.insert(id);
        }

        // Should only have one unique job ID
        prop_assert_eq!(job_ids.len(), 1);
    }
}
```

### Coverage Exclusions

- Debug logging of job execution
- Metrics emission (job count, latency)
- Test helper utilities
- Cron schedule validation (tested separately)

## Related Specifications

- `scheduler_job_schema.json` - Job JSON schema
- `cron_schema.json` - Cron job JSON schema
- `scheduler_priorities.md` - Job priority specification
- `api.md` - Scheduling API
- `testing_strategy.md` - Testing standards
