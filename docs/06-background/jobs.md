# Job Processing System

**Status:** Specified  
**Priority:** High  
**Dependencies:** Scheduler, Storage

The job processing system handles durable, reliable execution of background tasks with at-least-once delivery semantics.

## Overview

Jobs are units of work that run asynchronously outside of request/response cycles. They are:
- **Durable**: Survive process restarts
- **Reliable**: Retried on failure with exponential backoff
- **Traceable**: Full audit trail of execution attempts
- **Scalable**: Distributed across worker pools

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│   Queue     │────▶│   Worker    │
│  (schedules)│     │  (durable)  │     │  (executes) │
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                                               ▼
                                        ┌─────────────┐
                                        │   Result    │
                                        │   Store     │
                                        └─────────────┘
```

## Job Lifecycle

### 1. Enqueue

Jobs are queued via the scheduler or action context:

```typescript
// From an action
export default action({
  handler: async (ctx, args) => {
    const jobId = await ctx.scheduler.runAfter(
      0, // delay in ms
      'jobs:processPayment',
      { orderId: args.orderId }
    );
    return { jobId };
  },
});
```

### 2. Pending

Job waits in queue, ordered by priority and scheduled time.

### 3. Claimed

Worker claims job for execution (prevents duplicate processing).

### 4. Running

Job executes within sandbox with resource limits.

### 5. Complete/Failed

Job result recorded. On failure, retry scheduled if attempts remain.

## Job Structure

```typescript
interface Job {
  // Identity
  id: string;                    // Unique job ID
  dedupeKey?: string;           // Optional deduplication key
  
  // Routing
  functionPath: string;         // Function to execute
  args: Record<string, unknown>; // Function arguments
  
  // Scheduling
  scheduledTime: number;        // Unix timestamp (ms)
  priority: number;             // 0 (highest) to 100 (lowest)
  
  // Execution
  attempts: number;             // Number of attempts made
  maxAttempts: number;          // Maximum retry attempts
  timeoutMs: number;            // Execution timeout
  
  // State
  status: 'pending' | 'running' | 'completed' | 'failed' | 'cancelled';
  result?: unknown;             // Success result (if completed)
  error?: JobError;             // Error details (if failed)
  
  // Metadata
  createdAt: number;
  createdBy: string;            // User ID or 'system'
}
```

## Scheduling Jobs

### Immediate Execution

```typescript
// Run as soon as possible
await ctx.scheduler.runAfter(0, 'jobs:sendEmail', { to: 'user@example.com' });
```

### Delayed Execution

```typescript
// Run after delay
await ctx.scheduler.runAfter(
  60 * 60 * 1000, // 1 hour
  'jobs:sendReminder',
  { appointmentId }
);
```

### At Specific Time

```typescript
// Run at specific timestamp
await ctx.scheduler.runAt(
  new Date('2026-01-15T09:00:00Z'),
  'jobs:publishPost',
  { postId }
);
```

### With Deduplication

```typescript
// Only one job with this dedupe key will exist
await ctx.scheduler.runAfter(
  0,
  'jobs:syncData',
  { source },
  { dedupeKey: `sync:${source}`, maxAttempts: 3 }
);
```

## Job Functions

Job functions are similar to actions but run in background:

```typescript
// functions/jobs/processPayment.ts
import { job } from '@icing/sdk';

export default job({
  args: {
    orderId: { type: 'string' },
  },
  handler: async (ctx, args) => {
    // Can call other actions/mutations
    const order = await ctx.runQuery('orders:get', { id: args.orderId });
    
    // Can make HTTP requests
    const result = await ctx.http.post('https://api.stripe.com/v1/charges', {
      amount: order.amount,
      currency: order.currency,
    });
    
    // Can schedule follow-up jobs
    if (result.status === 'succeeded') {
      await ctx.scheduler.runAfter(0, 'jobs:sendReceipt', { 
        orderId: args.orderId 
      });
    }
    
    return { chargeId: result.id };
  },
});
```

**Job Context APIs:**
- `ctx.db` - Read-only database access
- `ctx.runQuery()` - Execute queries
- `ctx.runMutation()` - Execute mutations
- `ctx.http` - HTTP client
- `ctx.scheduler` - Schedule follow-up jobs
- `ctx.storage` - File storage
- `ctx.logger` - Structured logging

## Retry Configuration

### Default Retry Policy

```typescript
{
  maxAttempts: 3,
  initialBackoffMs: 1000,
  maxBackoffMs: 60000,
  backoffMultiplier: 2,
  retryableErrors: ['Timeout', 'TransientError']
}
```

### Custom Retry Policy

```typescript
export default job({
  args: { url: { type: 'string' } },
  retries: {
    maxAttempts: 5,
    initialBackoffMs: 5000,
    maxBackoffMs: 300000, // 5 minutes
    backoffMultiplier: 2,
    retryableErrors: ['NetworkError', 'RateLimited'],
    shouldRetry: (error, attempt) => {
      // Custom logic
      return error.code !== 'InvalidInput';
    }
  },
  handler: async (ctx, args) => {
    // Job implementation
  },
});
```

## Job Management API

### Get Job Status

```typescript
const job = await client.jobs.get(jobId);
console.log(job.status); // 'pending' | 'running' | 'completed' | 'failed'
console.log(job.attempts); // Number of attempts
```

### List Jobs

```typescript
const jobs = await client.jobs.list({
  status: 'failed',
  functionPath: 'jobs:processPayment',
  limit: 100,
});
```

### Cancel Job

```typescript
await client.jobs.cancel(jobId);
// Status changes to 'cancelled', won't be retried
```

### Retry Failed Job

```typescript
await client.jobs.retry(jobId);
// Resets attempt counter and schedules immediately
```

## Error Handling

### Transient vs Permanent Errors

```typescript
import { JobError } from '@icing/sdk';

export default job({
  handler: async (ctx, args) => {
    try {
      await processData(args.data);
    } catch (err) {
      if (err.code === 'VALIDATION_ERROR') {
        // Permanent error - don't retry
        throw new JobError.Permanent(err.message);
      }
      // Transient error - will retry
      throw err;
    }
  },
});
```

### Dead Letter Queue

Jobs exceeding max attempts go to dead letter queue:

```typescript
// Admin API to inspect dead letters
const deadLetters = await admin.jobs.listDeadLetters({
  since: Date.now() - 24 * 60 * 60 * 1000,
});

// Retry with new parameters
await admin.jobs.retryFromDeadLetter(jobId, {
  maxAttempts: 10,
});
```

## Observability

### Job Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `jobs.enqueued` | Counter | Jobs added to queue |
| `jobs.started` | Counter | Jobs started execution |
| `jobs.completed` | Counter | Jobs completed successfully |
| `jobs.failed` | Counter | Jobs failed (may retry) |
| `jobs.dead_lettered` | Counter | Jobs exceeded max retries |
| `jobs.duration_ms` | Histogram | Job execution time |
| `jobs.wait_time_ms` | Histogram | Time from scheduled to start |

### Job Logs

```json
{
  "timestamp": "2026-01-15T10:30:00Z",
  "level": "info",
  "job_id": "job_123",
  "function_path": "jobs:processPayment",
  "attempt": 1,
  "message": "Job started",
  "trace_id": "trace_abc"
}
```

## Testing

### Unit Testing

```typescript
import { testJob } from '@icing/testing';

test('processPayment job', async () => {
  const result = await testJob('jobs:processPayment', {
    orderId: 'order_123',
  });
  
  expect(result.status).toBe('completed');
  expect(result.output.chargeId).toBeDefined();
});
```

### Integration Testing

```typescript
import { setupTestEnvironment } from '@icing/testing';

const { client, scheduler } = setupTestEnvironment();

test('job executes asynchronously', async () => {
  const jobId = await scheduler.runAfter(0, 'jobs:syncData', { source: 'api' });
  
  // Wait for job completion
  const job = await client.jobs.waitForCompletion(jobId, { timeout: 5000 });
  
  expect(job.status).toBe('completed');
});
```

## Limits

| Limit | Default | Description |
|-------|---------|-------------|
| Max job payload | 1MB | Size of serialized args |
| Max execution time | 5 minutes | Per attempt |
| Max retry attempts | 10 | Configurable per job |
| Max queue depth | 100,000 | Per deployment |
| Scheduling window | 1 year | Max future schedule time |
