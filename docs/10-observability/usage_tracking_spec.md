# Usage Tracking and Analytics Specification

**Status:** Ready for Implementation
**Priority:** Medium
**Dependencies:** See document content

This document provides a comprehensive specification for usage tracking, analytics, billing integration, and quota enforcement.

## Overview

The usage tracking system provides:

1. **Resource Monitoring** - Track storage, bandwidth, compute
2. **Billing Integration** - Connect to payment providers
3. **Quota Enforcement** - Prevent abuse and manage limits
4. **Product Analytics** - Understand user behavior
5. **Cost Attribution** - Break down costs by deployment/function

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Usage Pipeline                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                 │
│   │   Gateway    │    │   Runtime    │    │   Storage    │                 │
│   │              │    │              │    │              │                 │
│   │ - Bandwidth  │───▶│ - CPU time   │───▶│ - Data size  │                 │
│   │ - Requests   │    │ - Memory     │    │ - Ops/sec    │                 │
│   └──────────────┘    └──────────────┘    └──────────────┘                 │
│          │                   │                   │                          │
│          └───────────────────┼───────────────────┘                          │
│                              ▼                                               │
│                    ┌──────────────────┐                                     │
│                    │  Usage Collector │                                     │
│                    │                  │                                     │
│                    │ - Aggregate      │                                     │
│                    │ - Windowing      │                                     │
│                    │ - Sampling       │                                     │
│                    └────────┬─────────┘                                     │
│                             │                                                │
│              ┌──────────────┼──────────────┐                                │
│              ▼              ▼              ▼                                │
│      ┌────────────┐ ┌────────────┐ ┌────────────┐                          │
│      │   Billing  │ │   Quota    │ │ Analytics  │                          │
│      │  Pipeline  │ │ Enforcer   │ │  Pipeline  │                          │
│      └────────────┘ └────────────┘ └────────────┘                          │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Data Types

### Core Enums

```rust
/// Direction for bandwidth metrics
#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum Direction {
    Inbound,
    Outbound,
}

/// Function types for invocation tracking
#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum FunctionType {
    Query,
    Mutation,
    Action,
    HttpAction,
}

/// Metric types for usage tracking
#[derive(Clone, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum MetricType {
    /// Storage usage in bytes
    StorageBytes,
    /// Bandwidth usage
    BandwidthBytes { direction: Direction },
    /// Function invocations
    Invocations { function_type: FunctionType },
    /// Compute time in milliseconds
    ComputeTime { function_type: FunctionType },
    /// AI tokens consumed
    AiTokens { model: String, token_type: TokenType },
    /// Search queries executed
    SearchQueries,
    /// Vector search queries
    VectorQueries,
    /// Database operations
    DatabaseOps { operation: DbOperation },
    /// File storage operations
    FileStorageOps { operation: FileOperation },
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum TokenType {
    Input,
    Output,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum DbOperation {
    Read,
    Write,
    Delete,
    Scan,
    Index,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum FileOperation {
    Upload,
    Download,
    Delete,
    List,
}

/// Limit enforcement strategy
#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum LimitStrategy {
    /// Hard limit - reject requests when exceeded
    Hard,
    /// Soft limit - allow with warning/throttling
    Soft,
    /// Rate limit - throttle requests
    RateLimit,
}

/// Billing interval
#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum BillingInterval {
    Monthly,
    Yearly,
}
```

### Usage Event

```rust
/// A single usage event emitted by any component
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct UsageEvent {
    /// Unique event ID
    pub event_id: Uuid,
    /// Timestamp when event occurred
    pub timestamp: DateTime<Utc>,
    /// Deployment ID
    pub deployment_id: String,
    /// Organization/account ID
    pub organization_id: String,
    /// Metric type
    pub metric_type: MetricType,
    /// Metric value (quantity consumed)
    pub value: u64,
    /// Resource identifier (function name, table name, etc.)
    pub resource_id: Option<String>,
    /// Additional context/metadata
    pub metadata: Option<serde_json::Value>,
    /// Cost attribution tags
    pub tags: HashMap<String, String>,
}

/// Aggregated metric record for storage
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct MetricRecord {
    /// Organization ID
    pub organization_id: String,
    /// Deployment ID
    pub deployment_id: String,
    /// Metric type (serialized as string)
    pub metric_type: String,
    /// Aggregation window start
    pub window_start: DateTime<Utc>,
    /// Aggregation window duration
    pub window_duration: Duration,
    /// Total value in window
    pub total_value: u64,
    /// Sample count
    pub sample_count: u32,
    /// Min value in window
    pub min_value: u64,
    /// Max value in window
    pub max_value: u64,
    /// Resource breakdown
    pub resource_breakdown: HashMap<String, u64>,
}
```

### Quota and Limits

```rust
/// Quota definition for an organization
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Quota {
    /// Unique quota ID
    pub quota_id: Uuid,
    /// Organization ID
    pub organization_id: String,
    /// Plan tier
    pub plan_tier: PlanTier,
    /// Limit definitions
    pub limits: Vec<LimitDefinition>,
    /// Effective date
    pub effective_from: DateTime<Utc>,
    /// Expiration date (optional)
    pub effective_until: Option<DateTime<Utc>>,
}

/// Individual limit definition
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct LimitDefinition {
    /// Metric type this limit applies to
    pub metric_type: MetricType,
    /// Limit value
    pub limit: u64,
    /// Time window for the limit (e.g., per day, per month)
    pub window: Duration,
    /// Enforcement strategy
    pub strategy: LimitStrategy,
    /// Burst allowance for rate limiting
    pub burst_allowance: Option<u64>,
    /// Action when limit exceeded (for soft limits)
    pub soft_limit_action: Option<SoftLimitAction>,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
#[serde(tag = "action", rename_all = "snake_case")]
pub enum SoftLimitAction {
    /// Send notification to user
    Notify { channels: Vec<NotificationChannel> },
    /// Throttle with reduced rate
    Throttle { reduction_factor: f64 },
    /// Add warning header
    AddWarningHeader,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum NotificationChannel {
    Email,
    Dashboard,
    Webhook,
    Slack,
}

/// Plan tiers
#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum PlanTier {
    Free,
    Starter,
    Pro,
    Enterprise,
    Custom,
}

/// Current usage snapshot
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct UsageSnapshot {
    /// Organization ID
    pub organization_id: String,
    /// Snapshot timestamp
    pub timestamp: DateTime<Utc>,
    /// Window start
    pub window_start: DateTime<Utc>,
    /// Window end
    pub window_end: DateTime<Utc>,
    /// Usage by metric type
    pub usage_by_metric: HashMap<String, u64>,
    /// Remaining quotas
    pub remaining_quotas: HashMap<String, u64>,
    /// Whether any limits are exceeded
    pub limits_exceeded: Vec<String>,
}
```

## Collection Pipeline

### Usage Collector

```rust
/// Configuration for the usage collector
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct UsageCollectorConfig {
    /// Buffer size before flush
    pub buffer_size: usize,
    /// Maximum time between flushes
    pub flush_interval: Duration,
    /// Aggregation window size
    pub aggregation_window: Duration,
    /// Enable sampling for high-volume metrics
    pub sampling_enabled: bool,
    /// Sampling rate (1.0 = no sampling)
    pub sampling_rate: f64,
    /// Retention period for raw events
    pub raw_event_retention: Duration,
}

impl Default for UsageCollectorConfig {
    fn default() -> Self {
        Self {
            buffer_size: 10000,
            flush_interval: Duration::from_secs(60),
            aggregation_window: Duration::from_secs(300), // 5 minutes
            sampling_enabled: true,
            sampling_rate: 1.0,
            raw_event_retention: Duration::from_secs(86400 * 7), // 7 days
        }
    }
}

/// Main usage collector service
pub struct UsageCollector {
    config: UsageCollectorConfig,
    event_buffer: Arc<RwLock<Vec<UsageEvent>>>,
    storage: Arc<dyn UsageStorage>,
    quota_enforcer: Arc<QuotaEnforcer>,
    billing_pipeline: Arc<BillingPipeline>,
    analytics_pipeline: Arc<AnalyticsPipeline>,
    shutdown_tx: Option<mpsc::Sender<()>>,
}

impl UsageCollector {
    pub fn new(
        config: UsageCollectorConfig,
        storage: Arc<dyn UsageStorage>,
        quota_enforcer: Arc<QuotaEnforcer>,
        billing_pipeline: Arc<BillingPipeline>,
        analytics_pipeline: Arc<AnalyticsPipeline>,
    ) -> Self {
        Self {
            config,
            event_buffer: Arc::new(RwLock::new(Vec::new())),
            storage,
            quota_enforcer,
            billing_pipeline,
            analytics_pipeline,
            shutdown_tx: None,
        }
    }

    /// Record a usage event
    pub async fn record_event(&self, event: UsageEvent) -> Result<(), UsageError> {
        // Apply sampling if enabled
        if self.config.sampling_enabled && self.config.sampling_rate < 1.0 {
            let should_sample: f64 = rand::random();
            if should_sample > self.config.sampling_rate {
                return Ok(());
            }
        }

        // Check quota before accepting
        self.quota_enforcer.check_quota(&event).await?;

        // Buffer the event
        let mut buffer = self.event_buffer.write().await;
        buffer.push(event);

        // Flush if buffer is full
        if buffer.len() >= self.config.buffer_size {
            drop(buffer);
            self.flush().await?;
        }

        Ok(())
    }

    /// Flush buffered events to storage
    pub async fn flush(&self) -> Result<(), UsageError> {
        let mut buffer = self.event_buffer.write().await;
        if buffer.is_empty() {
            return Ok(());
        }

        let events: Vec<UsageEvent> = buffer.drain(..).collect();
        drop(buffer);

        // Aggregate events
        let aggregated = self.aggregate_events(events);

        // Store aggregated metrics
        self.storage.store_metrics(aggregated.clone()).await?;

        // Send to billing pipeline
        self.billing_pipeline.process(aggregated.clone()).await?;

        // Send to analytics pipeline
        self.analytics_pipeline.process(aggregated).await?;

        Ok(())
    }

    /// Aggregate events into time windows
    fn aggregate_events(&self, events: Vec<UsageEvent>) -> Vec<MetricRecord> {
        let window_size = self.config.aggregation_window.as_secs() as i64;
        let mut buckets: HashMap<(String, String, String, i64), MetricRecord> = HashMap::new();

        for event in events {
            let window_ts = event.timestamp.timestamp() / window_size * window_size;
            let key = (
                event.organization_id.clone(),
                event.deployment_id.clone(),
                serde_json::to_string(&event.metric_type).unwrap(),
                window_ts,
            );

            buckets
                .entry(key)
                .and_modify(|record| {
                    record.total_value += event.value;
                    record.sample_count += 1;
                    record.min_value = record.min_value.min(event.value);
                    record.max_value = record.max_value.max(event.value);
                    if let Some(ref resource_id) = event.resource_id {
                        *record.resource_breakdown.entry(resource_id.clone()).or_insert(0) += event.value;
                    }
                })
                .or_insert_with(|| MetricRecord {
                    organization_id: event.organization_id.clone(),
                    deployment_id: event.deployment_id.clone(),
                    metric_type: serde_json::to_string(&event.metric_type).unwrap(),
                    window_start: DateTime::from_timestamp(window_ts, 0).unwrap(),
                    window_duration: self.config.aggregation_window,
                    total_value: event.value,
                    sample_count: 1,
                    min_value: event.value,
                    max_value: event.value,
                    resource_breakdown: event
                        .resource_id
                        .map(|id| [(id, event.value)].into_iter().collect())
                        .unwrap_or_default(),
                });
        }

        buckets.into_values().collect()
    }

    /// Start background flush task
    pub async fn start(&mut self) {
        let (tx, mut rx) = mpsc::channel(1);
        self.shutdown_tx = Some(tx);

        let flush_interval = self.config.flush_interval;
        let collector = Arc::new(self.clone_for_task());

        tokio::spawn(async move {
            let mut interval = tokio::time::interval(flush_interval);
            loop {
                tokio::select! {
                    _ = interval.tick() => {
                        if let Err(e) = collector.flush().await {
                            tracing::error!("Failed to flush usage events: {}", e);
                        }
                    }
                    _ = rx.recv() => {
                        // Shutdown signal
                        break;
                    }
                }
            }
        });
    }

    /// Shutdown the collector
    pub async fn shutdown(&mut self) {
        if let Some(tx) = self.shutdown_tx.take() {
            let _ = tx.send(()).await;
        }
        // Final flush
        if let Err(e) = self.flush().await {
            tracing::error!("Failed final flush: {}", e);
        }
    }
}
```

### Collection Points

```rust
/// Gateway usage tracker
pub struct GatewayUsageTracker {
    collector: Arc<UsageCollector>,
}

impl GatewayUsageTracker {
    pub fn new(collector: Arc<UsageCollector>) -> Self {
        Self { collector }
    }

    /// Track inbound bandwidth
    pub async fn track_inbound(&self, organization_id: &str, bytes: u64) -> Result<(), UsageError> {
        self.collector.record_event(UsageEvent {
            event_id: Uuid::new_v4(),
            timestamp: Utc::now(),
            deployment_id: String::new(),
            organization_id: organization_id.to_string(),
            metric_type: MetricType::BandwidthBytes {
                direction: Direction::Inbound,
            },
            value: bytes,
            resource_id: None,
            metadata: None,
            tags: HashMap::new(),
        }).await
    }

    /// Track outbound bandwidth
    pub async fn track_outbound(
        &self,
        organization_id: &str,
        deployment_id: &str,
        bytes: u64,
    ) -> Result<(), UsageError> {
        self.collector.record_event(UsageEvent {
            event_id: Uuid::new_v4(),
            timestamp: Utc::now(),
            deployment_id: deployment_id.to_string(),
            organization_id: organization_id.to_string(),
            metric_type: MetricType::BandwidthBytes {
                direction: Direction::Outbound,
            },
            value: bytes,
            resource_id: None,
            metadata: None,
            tags: HashMap::new(),
        }).await
    }
}

/// Runtime usage tracker
pub struct RuntimeUsageTracker {
    collector: Arc<UsageCollector>,
}

impl RuntimeUsageTracker {
    pub fn new(collector: Arc<UsageCollector>) -> Self {
        Self { collector }
    }

    /// Track function invocation
    pub async fn track_invocation(
        &self,
        organization_id: &str,
        deployment_id: &str,
        function_name: &str,
        function_type: FunctionType,
        compute_ms: u64,
    ) -> Result<(), UsageError> {
        // Track invocation count
        self.collector.record_event(UsageEvent {
            event_id: Uuid::new_v4(),
            timestamp: Utc::now(),
            deployment_id: deployment_id.to_string(),
            organization_id: organization_id.to_string(),
            metric_type: MetricType::Invocations { function_type },
            value: 1,
            resource_id: Some(function_name.to_string()),
            metadata: None,
            tags: HashMap::new(),
        }).await?;

        // Track compute time
        self.collector.record_event(UsageEvent {
            event_id: Uuid::new_v4(),
            timestamp: Utc::now(),
            deployment_id: deployment_id.to_string(),
            organization_id: organization_id.to_string(),
            metric_type: MetricType::ComputeTime { function_type },
            value: compute_ms,
            resource_id: Some(function_name.to_string()),
            metadata: None,
            tags: HashMap::new(),
        }).await
    }
}

/// Storage usage tracker
pub struct StorageUsageTracker {
    collector: Arc<UsageCollector>,
}

impl StorageUsageTracker {
    pub fn new(collector: Arc<UsageCollector>) -> Self {
        Self { collector }
    }

    /// Track storage operation
    pub async fn track_operation(
        &self,
        organization_id: &str,
        deployment_id: &str,
        table: &str,
        operation: DbOperation,
        bytes: u64,
    ) -> Result<(), UsageError> {
        self.collector.record_event(UsageEvent {
            event_id: Uuid::new_v4(),
            timestamp: Utc::now(),
            deployment_id: deployment_id.to_string(),
            organization_id: organization_id.to_string(),
            metric_type: MetricType::DatabaseOps { operation },
            value: bytes,
            resource_id: Some(table.to_string()),
            metadata: None,
            tags: HashMap::new(),
        }).await
    }

    /// Track storage size change
    pub async fn track_storage_size(
        &self,
        organization_id: &str,
        deployment_id: &str,
        total_bytes: u64,
    ) -> Result<(), UsageError> {
        self.collector.record_event(UsageEvent {
            event_id: Uuid::new_v4(),
            timestamp: Utc::now(),
            deployment_id: deployment_id.to_string(),
            organization_id: organization_id.to_string(),
            metric_type: MetricType::StorageBytes,
            value: total_bytes,
            resource_id: None,
            metadata: None,
            tags: HashMap::new(),
        }).await
    }
}
```

## Quota Enforcement

### Quota Enforcer

```rust
/// Quota enforcer configuration
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct QuotaEnforcerConfig {
    /// Cache TTL for quota lookups
    pub quota_cache_ttl: Duration,
    /// Enable rate limiting
    pub rate_limiting_enabled: bool,
    /// Default rate limit (requests per second)
    pub default_rate_limit: u32,
}

impl Default for QuotaEnforcerConfig {
    fn default() -> Self {
        Self {
            quota_cache_ttl: Duration::from_secs(60),
            rate_limiting_enabled: true,
            default_rate_limit: 100,
        }
    }
}

/// Quota enforcement service
pub struct QuotaEnforcer {
    config: QuotaEnforcerConfig,
    storage: Arc<dyn UsageStorage>,
    quota_cache: Arc<RwLock<HashMap<String, (Quota, Instant)>>>,
    rate_limiters: Arc<RwLock<HashMap<String, RateLimiter>>>,
}

impl QuotaEnforcer {
    pub fn new(config: QuotaEnforcerConfig, storage: Arc<dyn UsageStorage>) -> Self {
        Self {
            config,
            storage,
            quota_cache: Arc::new(RwLock::new(HashMap::new())),
            rate_limiters: Arc::new(RwLock::new(HashMap::new())),
        }
    }

    /// Check if event is within quota
    pub async fn check_quota(&self, event: &UsageEvent) -> Result<(), QuotaError> {
        let quota = self.get_quota(&event.organization_id).await?;

        for limit in &quota.limits {
            if !self.metric_matches(&event.metric_type, &limit.metric_type) {
                continue;
            }

            let current_usage = self
                .storage
                .get_usage_in_window(
                    &event.organization_id,
                    &limit.metric_type,
                    limit.window,
                )
                .await?;

            match limit.strategy {
                LimitStrategy::Hard => {
                    if current_usage + event.value > limit.limit {
                        return Err(QuotaError::LimitExceeded {
                            metric: format!("{:?}", limit.metric_type),
                            limit: limit.limit,
                            current: current_usage,
                            requested: event.value,
                        });
                    }
                }
                LimitStrategy::Soft => {
                    // Allow but log/monitor
                    if current_usage + event.value > limit.limit {
                        tracing::warn!(
                            "Soft limit exceeded for {}: {} > {}",
                            event.organization_id,
                            current_usage + event.value,
                            limit.limit
                        );
                    }
                }
                LimitStrategy::RateLimit => {
                    self.check_rate_limit(&event.organization_id, limit).await?;
                }
            }
        }

        Ok(())
    }

    /// Check rate limit
    async fn check_rate_limit(
        &self,
        organization_id: &str,
        limit: &LimitDefinition,
    ) -> Result<(), QuotaError> {
        let mut rate_limiters = self.rate_limiters.write().await;
        let limiter = rate_limiters
            .entry(organization_id.to_string())
            .or_insert_with(|| RateLimiter::new(limit.limit, limit.window));

        if !limiter.allow() {
            return Err(QuotaError::RateLimited {
                retry_after: limiter.retry_after(),
            });
        }

        Ok(())
    }

    /// Get cached quota or fetch from storage
    async fn get_quota(&self, organization_id: &str) -> Result<Quota, UsageError> {
        // Check cache
        {
            let cache = self.quota_cache.read().await;
            if let Some((quota, timestamp)) = cache.get(organization_id) {
                if timestamp.elapsed() < self.config.quota_cache_ttl {
                    return Ok(quota.clone());
                }
            }
        }

        // Fetch from storage
        let quota = self.storage.get_quota(organization_id).await?;

        // Update cache
        let mut cache = self.quota_cache.write().await;
        cache.insert(
            organization_id.to_string(),
            (quota.clone(), Instant::now()),
        );

        Ok(quota)
    }

    /// Check if metric types match
    fn metric_matches(&self, event_metric: &MetricType, limit_metric: &MetricType) -> bool {
        // Simplified matching - could be more sophisticated
        std::mem::discriminant(event_metric) == std::mem::discriminant(limit_metric)
    }

    /// Get current usage snapshot
    pub async fn get_usage_snapshot(
        &self,
        organization_id: &str,
    ) -> Result<UsageSnapshot, UsageError> {
        let quota = self.get_quota(organization_id).await?;
        let now = Utc::now();
        let window_start = now - Duration::from_secs(86400 * 30); // 30 days

        let usage_by_metric = self
            .storage
            .get_usage_breakdown(organization_id, window_start, now)
            .await?;

        let mut remaining_quotas = HashMap::new();
        let mut limits_exceeded = Vec::new();

        for limit in &quota.limits {
            let metric_key = format!("{:?}", limit.metric_type);
            let used = usage_by_metric.get(&metric_key).copied().unwrap_or(0);
            let remaining = limit.limit.saturating_sub(used);
            remaining_quotas.insert(metric_key.clone(), remaining);

            if used >= limit.limit {
                limits_exceeded.push(metric_key);
            }
        }

        Ok(UsageSnapshot {
            organization_id: organization_id.to_string(),
            timestamp: now,
            window_start,
            window_end: now,
            usage_by_metric,
            remaining_quotas,
            limits_exceeded,
        })
    }
}

/// Token bucket rate limiter
pub struct RateLimiter {
    tokens: f64,
    capacity: f64,
    refill_rate: f64,
    last_refill: Instant,
}

impl RateLimiter {
    pub fn new(limit: u64, window: Duration) -> Self {
        let capacity = limit as f64;
        let refill_rate = capacity / window.as_secs_f64();

        Self {
            tokens: capacity,
            capacity,
            refill_rate,
            last_refill: Instant::now(),
        }
    }

    pub fn allow(&mut self) -> bool {
        self.refill();

        if self.tokens >= 1.0 {
            self.tokens -= 1.0;
            true
        } else {
            false
        }
    }

    pub fn retry_after(&self) -> Duration {
        let needed = 1.0 - self.tokens;
        Duration::from_secs_f64(needed / self.refill_rate)
    }

    fn refill(&mut self) {
        let now = Instant::now();
        let elapsed = now.duration_since(self.last_refill).as_secs_f64();
        self.tokens = (self.tokens + elapsed * self.refill_rate).min(self.capacity);
        self.last_refill = now;
    }
}
```

### Quota Errors

```rust
#[derive(Debug, thiserror::Error)]
pub enum QuotaError {
    #[error("Quota limit exceeded for {metric}: limit={limit}, current={current}, requested={requested}")]
    LimitExceeded {
        metric: String,
        limit: u64,
        current: u64,
        requested: u64,
    },

    #[error("Rate limit exceeded. Retry after {retry_after:?}")]
    RateLimited { retry_after: Duration },

    #[error("Storage error: {0}")]
    Storage(#[from] UsageStorageError),
}
```

## Billing Integration

### Billing Pipeline

```rust
/// Billing provider trait
#[async_trait]
pub trait BillingProvider: Send + Sync {
    /// Record usage for billing
    async fn record_usage(&self, record: &BillingRecord) -> Result<(), BillingError>;

    /// Create invoice for period
    async fn create_invoice(
        &self,
        organization_id: &str,
        period_start: DateTime<Utc>,
        period_end: DateTime<Utc>,
    ) -> Result<Invoice, BillingError>;

    /// Get subscription details
    async fn get_subscription(&self, organization_id: &str) -> Result<Subscription, BillingError>;

    /// Update subscription
    async fn update_subscription(
        &self,
        organization_id: &str,
        plan_id: &str,
    ) -> Result<Subscription, BillingError>;
}

/// Billing record for external provider
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct BillingRecord {
    /// Organization ID
    pub organization_id: String,
    /// Timestamp
    pub timestamp: DateTime<Utc>,
    /// Metric type
    pub metric_type: String,
    /// Quantity
    pub quantity: u64,
    /// Unit price (if usage-based)
    pub unit_price: Option<Decimal>,
    /// Currency
    pub currency: String,
    /// Metadata
    pub metadata: serde_json::Value,
}

/// Subscription information
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Subscription {
    /// Subscription ID
    pub id: String,
    /// Organization ID
    pub organization_id: String,
    /// Plan ID
    pub plan_id: String,
    /// Status
    pub status: SubscriptionStatus,
    /// Current period start
    pub current_period_start: DateTime<Utc>,
    /// Current period end
    pub current_period_end: DateTime<Utc>,
    /// Cancel at period end
    pub cancel_at_period_end: bool,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum SubscriptionStatus {
    Active,
    PastDue,
    Canceled,
    Unpaid,
    Incomplete,
}

/// Invoice information
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Invoice {
    /// Invoice ID
    pub id: String,
    /// Organization ID
    pub organization_id: String,
    /// Status
    pub status: InvoiceStatus,
    /// Amount due
    pub amount_due: Decimal,
    /// Currency
    pub currency: String,
    /// Period start
    pub period_start: DateTime<Utc>,
    /// Period end
    pub period_end: DateTime<Utc>,
    /// Line items
    pub line_items: Vec<InvoiceLineItem>,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct InvoiceLineItem {
    pub description: String,
    pub quantity: u64,
    pub unit_price: Decimal,
    pub amount: Decimal,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum InvoiceStatus {
    Draft,
    Open,
    Paid,
    Uncollectible,
    Void,
}

/// Billing pipeline configuration
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct BillingPipelineConfig {
    /// Provider type
    pub provider: BillingProviderType,
    /// Stripe configuration (if using Stripe)
    pub stripe: Option<StripeConfig>,
    /// Webhook URL (for custom provider)
    pub webhook_url: Option<String>,
    /// Invoice generation day of month
    pub invoice_day: u8,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum BillingProviderType {
    Stripe,
    Webhook,
    None,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct StripeConfig {
    pub api_key: String,
    pub webhook_secret: String,
    pub price_ids: StripePriceIds,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct StripePriceIds {
    pub starter_monthly: String,
    pub starter_yearly: String,
    pub pro_monthly: String,
    pub pro_yearly: String,
    pub compute_per_ms: String,
    pub storage_per_gb: String,
    pub bandwidth_per_gb: String,
}
```

### Stripe Provider Implementation

```rust
/// Stripe billing provider
pub struct StripeProvider {
    client: stripe::Client,
    config: StripeConfig,
}

impl StripeProvider {
    pub fn new(config: StripeConfig) -> Self {
        let client = stripe::Client::new(&config.api_key);
        Self { client, config }
    }
}

#[async_trait]
impl BillingProvider for StripeProvider {
    async fn record_usage(&self, record: &BillingRecord) -> Result<(), BillingError> {
        use stripe::{CreateUsageRecord, UsageRecord}

        // Find Stripe subscription item for this metric
        let price_id = self.get_price_id(&record.metric_type)?;

        // Create usage record
        let params = CreateUsageRecord {
            quantity: record.quantity as i64,
            timestamp: Some(record.timestamp.timestamp()),
            action: None, // Default is "increment"
        };

        // UsageRecord::create(&self.client, &subscription_item_id, params).await?;

        Ok(())
    }

    async fn create_invoice(
        &self,
        organization_id: &str,
        period_start: DateTime<Utc>,
        period_end: DateTime<Utc>,
    ) -> Result<Invoice, BillingError> {
        // Implementation would create final invoice through Stripe API
        todo!()
    }

    async fn get_subscription(&self, organization_id: &str) -> Result<Subscription, BillingError> {
        // Query Stripe for subscription by customer metadata
        todo!()
    }

    async fn update_subscription(
        &self,
        organization_id: &str,
        plan_id: &str,
    ) -> Result<Subscription, BillingError> {
        // Update Stripe subscription
        todo!()
    }
}

impl StripeProvider {
    fn get_price_id(&self, metric_type: &str) -> Result<&str, BillingError> {
        match metric_type {
            "compute" => Ok(&self.config.price_ids.compute_per_ms),
            "storage" => Ok(&self.config.price_ids.storage_per_gb),
            "bandwidth" => Ok(&self.config.price_ids.bandwidth_per_gb),
            _ => Err(BillingError::UnknownMetric(metric_type.to_string())),
        }
    }
}
```

### Billing Pipeline Service

```rust
/// Billing pipeline service
pub struct BillingPipeline {
    config: BillingPipelineConfig,
    provider: Arc<dyn BillingProvider>,
    storage: Arc<dyn UsageStorage>,
}

impl BillingPipeline {
    pub fn new(
        config: BillingPipelineConfig,
        provider: Arc<dyn BillingProvider>,
        storage: Arc<dyn UsageStorage>,
    ) -> Self {
        Self {
            config,
            provider,
            storage,
        }
    }

    /// Process aggregated metrics for billing
    pub async fn process(&self, records: Vec<MetricRecord>) -> Result<(), BillingError> {
        for record in records {
            let billing_record = self.to_billing_record(&record)?;
            self.provider.record_usage(&billing_record).await?;
        }

        Ok(())
    }

    /// Generate invoice for organization
    pub async fn generate_invoice(
        &self,
        organization_id: &str,
        period_start: DateTime<Utc>,
        period_end: DateTime<Utc>,
    ) -> Result<Invoice, BillingError> {
        self.provider
            .create_invoice(organization_id, period_start, period_end)
            .await
    }

    /// Convert metric record to billing record
    fn to_billing_record(&self, record: &MetricRecord) -> Result<BillingRecord, BillingError> {
        // Calculate price based on plan and metric type
        let unit_price = self.calculate_unit_price(&record.metric_type)?;

        Ok(BillingRecord {
            organization_id: record.organization_id.clone(),
            timestamp: record.window_start,
            metric_type: record.metric_type.clone(),
            quantity: record.total_value,
            unit_price,
            currency: "USD".to_string(),
            metadata: serde_json::to_value(&record.resource_breakdown)?,
        })
    }

    fn calculate_unit_price(
        &self,
        metric_type: &str,
    ) -> Result<Option<Decimal>, BillingError> {
        // Lookup pricing from configuration
        let price = match metric_type {
            "compute" => Some(Decimal::from_str("0.0001")?), // $0.0001 per ms
            "storage" => Some(Decimal::from_str("0.10")?),   // $0.10 per GB
            "bandwidth" => Some(Decimal::from_str("0.05")?), // $0.05 per GB
            _ => None,
        };

        Ok(price)
    }
}

#[derive(Debug, thiserror::Error)]
pub enum BillingError {
    #[error("Stripe API error: {0}")]
    Stripe(#[from] stripe::StripeError),

    #[error("Unknown metric type: {0}")]
    UnknownMetric(String),

    #[error("Decimal parse error: {0}")]
    Decimal(#[from] rust_decimal::Error),

    #[error("Serialization error: {0}")]
    Serialization(#[from] serde_json::Error),
}
```

## Analytics Pipeline

```rust
/// Analytics pipeline for product insights
pub struct AnalyticsPipeline {
    storage: Arc<dyn AnalyticsStorage>,
}

impl AnalyticsPipeline {
    pub fn new(storage: Arc<dyn AnalyticsStorage>) -> Self {
        Self { storage }
    }

    /// Process metrics for analytics
    pub async fn process(&self, records: Vec<MetricRecord>) -> Result<(), AnalyticsError> {
        for record in records {
            // Transform to analytics event
            let event = AnalyticsEvent {
                timestamp: record.window_start,
                organization_id: record.organization_id.clone(),
                deployment_id: record.deployment_id.clone(),
                event_type: self.metric_to_event_type(&record.metric_type),
                properties: serde_json::json!({
                    "total_value": record.total_value,
                    "sample_count": record.sample_count,
                    "min_value": record.min_value,
                    "max_value": record.max_value,
                    "resource_breakdown": record.resource_breakdown,
                }),
            };

            self.storage.store_event(event).await?;
        }

        Ok(())
    }

    fn metric_to_event_type(&self, metric_type: &str) -> String {
        format!("usage.{}_consumed", metric_type.replace("_", "."))
    }
}

/// Analytics event
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct AnalyticsEvent {
    pub timestamp: DateTime<Utc>,
    pub organization_id: String,
    pub deployment_id: String,
    pub event_type: String,
    pub properties: serde_json::Value,
}

/// Analytics storage trait
#[async_trait]
pub trait AnalyticsStorage: Send + Sync {
    async fn store_event(&self, event: AnalyticsEvent) -> Result<(), AnalyticsError>;
    async fn query_events(
        &self,
        filter: AnalyticsFilter,
    ) -> Result<Vec<AnalyticsEvent>, AnalyticsError>;
}

/// Filter for analytics queries
#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct AnalyticsFilter {
    pub organization_id: Option<String>,
    pub deployment_id: Option<String>,
    pub event_types: Vec<String>,
    pub start_time: Option<DateTime<Utc>>,
    pub end_time: Option<DateTime<Utc>>,
}
```

## Storage Layer

### Usage Storage Trait

```rust
#[async_trait]
pub trait UsageStorage: Send + Sync {
    /// Store aggregated metrics
    async fn store_metrics(&self, records: Vec<MetricRecord>) -> Result<(), UsageStorageError>;

    /// Get usage in time window for metric type
    async fn get_usage_in_window(
        &self,
        organization_id: &str,
        metric_type: &MetricType,
        window: Duration,
    ) -> Result<u64, UsageStorageError>;

    /// Get usage breakdown by metric type
    async fn get_usage_breakdown(
        &self,
        organization_id: &str,
        start: DateTime<Utc>,
        end: DateTime<Utc>,
    ) -> Result<HashMap<String, u64>, UsageStorageError>;

    /// Get quota for organization
    async fn get_quota(&self, organization_id: &str) -> Result<Quota, UsageStorageError>;

    /// Set quota for organization
    async fn set_quota(&self, quota: &Quota) -> Result<(), UsageStorageError>;

    /// Get usage history
    async fn get_usage_history(
        &self,
        organization_id: &str,
        metric_type: Option<&MetricType>,
        start: DateTime<Utc>,
        end: DateTime<Utc>,
        granularity: Duration,
    ) -> Result<Vec<MetricRecord>, UsageStorageError>;
}

#[derive(Debug, thiserror::Error)]
pub enum UsageStorageError {
    #[error("Database error: {0}")]
    Database(String),

    #[error("Not found: {0}")]
    NotFound(String),

    #[error("Serialization error: {0}")]
    Serialization(#[from] serde_json::Error),
}
```

### PostgreSQL Implementation

```rust
pub struct PostgresUsageStorage {
    pool: PgPool,
}

impl PostgresUsageStorage {
    pub fn new(pool: PgPool) -> Self {
        Self { pool }
    }

    pub async fn initialize_schema(&self) -> Result<(), sqlx::Error> {
        sqlx::query(
            r#"
            CREATE TABLE IF NOT EXISTS usage_metrics (
                id SERIAL PRIMARY KEY,
                organization_id TEXT NOT NULL,
                deployment_id TEXT NOT NULL,
                metric_type TEXT NOT NULL,
                window_start TIMESTAMPTZ NOT NULL,
                window_duration INTERVAL NOT NULL,
                total_value BIGINT NOT NULL,
                sample_count INTEGER NOT NULL,
                min_value BIGINT NOT NULL,
                max_value BIGINT NOT NULL,
                resource_breakdown JSONB NOT NULL DEFAULT '{}',
                created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
                UNIQUE(organization_id, deployment_id, metric_type, window_start)
            );

            CREATE INDEX IF NOT EXISTS idx_usage_org_time
                ON usage_metrics(organization_id, window_start);
            CREATE INDEX IF NOT EXISTS idx_usage_metric_type
                ON usage_metrics(metric_type);

            CREATE TABLE IF NOT EXISTS quotas (
                quota_id UUID PRIMARY KEY,
                organization_id TEXT UNIQUE NOT NULL,
                plan_tier TEXT NOT NULL,
                limits JSONB NOT NULL DEFAULT '[]',
                effective_from TIMESTAMPTZ NOT NULL,
                effective_until TIMESTAMPTZ,
                created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
            );

            CREATE INDEX IF NOT EXISTS idx_quotas_org ON quotas(organization_id);
            "#
        )
        .execute(&self.pool)
        .await?;

        Ok(())
    }
}

#[async_trait]
impl UsageStorage for PostgresUsageStorage {
    async fn store_metrics(&self, records: Vec<MetricRecord>) -> Result<(), UsageStorageError> {
        let mut tx = self.pool.begin().await.map_err(|e| {
            UsageStorageError::Database(e.to_string())
        })?;

        for record in records {
            sqlx::query(
                r#"
                INSERT INTO usage_metrics (
                    organization_id, deployment_id, metric_type,
                    window_start, window_duration, total_value,
                    sample_count, min_value, max_value, resource_breakdown
                ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10)
                ON CONFLICT (organization_id, deployment_id, metric_type, window_start)
                DO UPDATE SET
                    total_value = usage_metrics.total_value + EXCLUDED.total_value,
                    sample_count = usage_metrics.sample_count + EXCLUDED.sample_count,
                    min_value = LEAST(usage_metrics.min_value, EXCLUDED.min_value),
                    max_value = GREATEST(usage_metrics.max_value, EXCLUDED.max_value),
                    resource_breakdown = usage_metrics.resource_breakdown || EXCLUDED.resource_breakdown
                "#
            )
            .bind(&record.organization_id)
            .bind(&record.deployment_id)
            .bind(&record.metric_type)
            .bind(record.window_start)
            .bind(PgInterval::try_from(record.window_duration).map_err(|e| {
                UsageStorageError::Database(e.to_string())
            })?)
            .bind(record.total_value as i64)
            .bind(record.sample_count as i32)
            .bind(record.min_value as i64)
            .bind(record.max_value as i64)
            .bind(serde_json::to_value(&record.resource_breakdown)?)
            .execute(&mut *tx)
            .await
            .map_err(|e| UsageStorageError::Database(e.to_string()))?;
        }

        tx.commit().await.map_err(|e| {
            UsageStorageError::Database(e.to_string())
        })?;

        Ok(())
    }

    async fn get_usage_in_window(
        &self,
        organization_id: &str,
        metric_type: &MetricType,
        window: Duration,
    ) -> Result<u64, UsageStorageError> {
        let cutoff = Utc::now() - chrono::Duration::from_std(window).map_err(|e| {
            UsageStorageError::Database(e.to_string())
        })?;

        let metric_type_str = serde_json::to_string(metric_type)?;

        let result: Option<(i64,)> = sqlx::query_as(
            r#"
            SELECT COALESCE(SUM(total_value), 0) as total
            FROM usage_metrics
            WHERE organization_id = $1
              AND metric_type = $2
              AND window_start >= $3
            "#
        )
        .bind(organization_id)
        .bind(metric_type_str)
        .bind(cutoff)
        .fetch_optional(&self.pool)
        .await
        .map_err(|e| UsageStorageError::Database(e.to_string()))?;

        Ok(result.map(|r| r.0 as u64).unwrap_or(0))
    }

    async fn get_usage_breakdown(
        &self,
        organization_id: &str,
        start: DateTime<Utc>,
        end: DateTime<Utc>,
    ) -> Result<HashMap<String, u64>, UsageStorageError> {
        let rows: Vec<(String, i64)> = sqlx::query_as(
            r#"
            SELECT metric_type, COALESCE(SUM(total_value), 0) as total
            FROM usage_metrics
            WHERE organization_id = $1
              AND window_start >= $2
              AND window_start <= $3
            GROUP BY metric_type
            "#
        )
        .bind(organization_id)
        .bind(start)
        .bind(end)
        .fetch_all(&self.pool)
        .await
        .map_err(|e| UsageStorageError::Database(e.to_string()))?;

        Ok(rows.into_iter().map(|(k, v)| (k, v as u64)).collect())
    }

    async fn get_quota(&self, organization_id: &str) -> Result<Quota, UsageStorageError> {
        let row: Option<(String, String, String)> = sqlx::query_as(
            r#"
            SELECT plan_tier, limits, effective_from::TEXT
            FROM quotas
            WHERE organization_id = $1
              AND (effective_until IS NULL OR effective_until > NOW())
            ORDER BY effective_from DESC
            LIMIT 1
            "#
        )
        .bind(organization_id)
        .fetch_optional(&self.pool)
        .await
        .map_err(|e| UsageStorageError::Database(e.to_string()))?;

        match row {
            Some((plan_tier, limits_json, effective_from)) => {
                let limits: Vec<LimitDefinition> = serde_json::from_str(&limits_json)?;
                Ok(Quota {
                    quota_id: Uuid::new_v4(), // Should be stored in DB
                    organization_id: organization_id.to_string(),
                    plan_tier: serde_json::from_value(serde_json::json!(plan_tier))?,
                    limits,
                    effective_from: effective_from.parse().unwrap_or_else(|_| Utc::now()),
                    effective_until: None,
                })
            }
            None => {
                // Return default free tier quota
                Ok(Quota {
                    quota_id: Uuid::new_v4(),
                    organization_id: organization_id.to_string(),
                    plan_tier: PlanTier::Free,
                    limits: default_free_limits(),
                    effective_from: Utc::now(),
                    effective_until: None,
                })
            }
        }
    }

    async fn set_quota(&self, quota: &Quota) -> Result<(), UsageStorageError> {
        sqlx::query(
            r#"
            INSERT INTO quotas (
                quota_id, organization_id, plan_tier, limits,
                effective_from, effective_until
            ) VALUES ($1, $2, $3, $4, $5, $6)
            ON CONFLICT (organization_id, effective_from)
            DO UPDATE SET
                plan_tier = EXCLUDED.plan_tier,
                limits = EXCLUDED.limits,
                effective_until = EXCLUDED.effective_until
            "#
        )
        .bind(quota.quota_id)
        .bind(&quota.organization_id)
        .bind(serde_json::to_string(&quota.plan_tier)?)
        .bind(serde_json::to_value(&quota.limits)?)
        .bind(quota.effective_from)
        .bind(quota.effective_until)
        .execute(&self.pool)
        .await
        .map_err(|e| UsageStorageError::Database(e.to_string()))?;

        Ok(())
    }

    async fn get_usage_history(
        &self,
        organization_id: &str,
        metric_type: Option<&MetricType>,
        start: DateTime<Utc>,
        end: DateTime<Utc>,
        granularity: Duration,
    ) -> Result<Vec<MetricRecord>, UsageStorageError> {
        let metric_type_filter = metric_type
            .map(|m| serde_json::to_string(m).ok())
            .flatten();

        let rows: Vec<UsageMetricsRow> = sqlx::query_as(
            r#"
            SELECT
                organization_id,
                deployment_id,
                metric_type,
                window_start,
                window_duration,
                total_value,
                sample_count,
                min_value,
                max_value,
                resource_breakdown
            FROM usage_metrics
            WHERE organization_id = $1
              AND window_start >= $2
              AND window_start <= $3
              AND ($4::TEXT IS NULL OR metric_type = $4)
            ORDER BY window_start DESC
            "#
        )
        .bind(organization_id)
        .bind(start)
        .bind(end)
        .bind(metric_type_filter)
        .fetch_all(&self.pool)
        .await
        .map_err(|e| UsageStorageError::Database(e.to_string()))?;

        rows.into_iter()
            .map(|row| {
                Ok(MetricRecord {
                    organization_id: row.organization_id,
                    deployment_id: row.deployment_id,
                    metric_type: row.metric_type,
                    window_start: row.window_start,
                    window_duration: Duration::from_secs(
                        row.window_duration.as_secs() as u64
                    ),
                    total_value: row.total_value as u64,
                    sample_count: row.sample_count as u32,
                    min_value: row.min_value as u64,
                    max_value: row.max_value as u64,
                    resource_breakdown: serde_json::from_value(row.resource_breakdown)?,
                })
            })
            .collect()
    }
}

#[derive(sqlx::FromRow)]
struct UsageMetricsRow {
    organization_id: String,
    deployment_id: String,
    metric_type: String,
    window_start: DateTime<Utc>,
    window_duration: PgInterval,
    total_value: i64,
    sample_count: i32,
    min_value: i64,
    max_value: i64,
    resource_breakdown: serde_json::Value,
}

fn default_free_limits() -> Vec<LimitDefinition> {
    vec![
        LimitDefinition {
            metric_type: MetricType::StorageBytes,
            limit: 512 * 1024 * 1024, // 512 MB
            window: Duration::from_secs(86400 * 30), // Per month
            strategy: LimitStrategy::Hard,
            burst_allowance: None,
            soft_limit_action: None,
        },
        LimitDefinition {
            metric_type: MetricType::ComputeTime {
                function_type: FunctionType::Query,
            },
            limit: 60 * 60 * 1000, // 1 hour compute time
            window: Duration::from_secs(86400 * 30),
            strategy: LimitStrategy::Hard,
            burst_allowance: None,
            soft_limit_action: None,
        },
        LimitDefinition {
            metric_type: MetricType::Invocations {
                function_type: FunctionType::Query,
            },
            limit: 100000, // 100k invocations
            window: Duration::from_secs(86400 * 30),
            strategy: LimitStrategy::Hard,
            burst_allowance: None,
            soft_limit_action: None,
        },
    ]
}
```

## Admin API

```rust
/// Admin API usage endpoints
pub struct UsageAdminApi {
    storage: Arc<dyn UsageStorage>,
    enforcer: Arc<QuotaEnforcer>,
}

impl UsageAdminApi {
    pub fn new(storage: Arc<dyn UsageStorage>, enforcer: Arc<QuotaEnforcer>) -> Self {
        Self { storage, enforcer }
    }

    /// Get current usage for organization
    pub async fn get_usage(
        &self,
        organization_id: &str,
    ) -> Result<Json<UsageSnapshot>, UsageError> {
        let snapshot = self.enforcer.get_usage_snapshot(organization_id).await?;
        Ok(Json(snapshot))
    }

    /// Get usage history
    pub async fn get_usage_history(
        &self,
        organization_id: &str,
        Query(params): Query<UsageHistoryParams>,
    ) -> Result<Json<Vec<MetricRecord>>, UsageError> {
        let start = params
            .start
            .unwrap_or_else(|| Utc::now() - chrono::Duration::days(30));
        let end = params.end.unwrap_or_else(|| Utc::now());
        let granularity = params
            .granularity
            .map(|s| Duration::from_secs(s))
            .unwrap_or_else(|| Duration::from_secs(3600));

        let history = self
            .storage
            .get_usage_history(
                organization_id,
                params.metric_type.as_ref(),
                start,
                end,
                granularity,
            )
            .await?;

        Ok(Json(history))
    }

    /// Set quota for organization
    pub async fn set_quota(
        &self,
        Path(organization_id): Path<String>,
        Json(request): Json<SetQuotaRequest>,
    ) -> Result<Json<Quota>, UsageError> {
        let quota = Quota {
            quota_id: Uuid::new_v4(),
            organization_id: organization_id.clone(),
            plan_tier: request.plan_tier,
            limits: request.limits,
            effective_from: Utc::now(),
            effective_until: None,
        };

        self.storage.set_quota(&quota).await?;
        Ok(Json(quota))
    }

    /// Get quota for organization
    pub async fn get_quota(&self, organization_id: &str) -> Result<Json<Quota>, UsageError> {
        let quota = self.storage.get_quota(organization_id).await?;
        Ok(Json(quota))
    }
}

#[derive(Debug, Deserialize)]
pub struct UsageHistoryParams {
    pub start: Option<DateTime<Utc>>,
    pub end: Option<DateTime<Utc>>,
    pub metric_type: Option<MetricType>,
    pub granularity: Option<u64>, // Seconds
}

#[derive(Debug, Deserialize)]
pub struct SetQuotaRequest {
    pub plan_tier: PlanTier,
    pub limits: Vec<LimitDefinition>,
}
```

## CLI Commands

```rust
/// Usage CLI commands
#[derive(Subcommand)]
pub enum UsageCommands {
    /// Show current usage
    Show {
        /// Organization ID
        #[arg(short, long)]
        organization: Option<String>,
    },
    /// Show usage history
    History {
        /// Organization ID
        #[arg(short, long)]
        organization: Option<String>,
        /// Start date (ISO 8601)
        #[arg(short, long)]
        start: Option<String>,
        /// End date (ISO 8601)
        #[arg(short, long)]
        end: Option<String>,
        /// Metric type filter
        #[arg(short, long)]
        metric: Option<String>,
    },
    /// Set quota
    SetQuota {
        /// Organization ID
        organization: String,
        /// Plan tier
        #[arg(short, long)]
        plan: PlanTier,
        /// JSON file with limit definitions
        #[arg(short, long)]
        limits: PathBuf,
    },
    /// Get quota
    GetQuota {
        /// Organization ID
        organization: String,
    },
    /// Generate usage report
    Report {
        /// Organization ID
        #[arg(short, long)]
        organization: Option<String>,
        /// Output format
        #[arg(short, long, default_value = "json")]
        format: ReportFormat,
        /// Output file (stdout if not specified)
        #[arg(short, long)]
        output: Option<PathBuf>,
    },
}

#[derive(Clone, Copy, Debug, ValueEnum)]
pub enum ReportFormat {
    Json,
    Csv,
    Markdown,
}

impl UsageCommands {
    pub async fn execute(self, client: AdminClient) -> Result<(), CliError> {
        match self {
            UsageCommands::Show { organization } => {
                let org = organization.unwrap_or_else(|| "default".to_string());
                let usage = client.get_usage(&org).await?;
                println!("{}", serde_json::to_string_pretty(&usage)?);
                Ok(())
            }
            UsageCommands::History {
                organization,
                start,
                end,
                metric,
            } => {
                let org = organization.unwrap_or_else(|| "default".to_string());
                let history = client.get_usage_history(&org, start, end, metric).await?;
                println!("{}", serde_json::to_string_pretty(&history)?);
                Ok(())
            }
            UsageCommands::SetQuota {
                organization,
                plan,
                limits,
            } => {
                let limits_json = fs::read_to_string(&limits)?;
                let limits: Vec<LimitDefinition> = serde_json::from_str(&limits_json)?;
                let quota = client.set_quota(&organization, plan, limits).await?;
                println!("Quota set for {}:", organization);
                println!("{}", serde_json::to_string_pretty(&quota)?);
                Ok(())
            }
            UsageCommands::GetQuota { organization } => {
                let quota = client.get_quota(&organization).await?;
                println!("{}", serde_json::to_string_pretty(&quota)?);
                Ok(())
            }
            UsageCommands::Report {
                organization,
                format,
                output,
            } => {
                let org = organization.unwrap_or_else(|| "default".to_string());
                let report = client.generate_usage_report(&org).await?;

                let formatted = match format {
                    ReportFormat::Json => serde_json::to_string_pretty(&report)?,
                    ReportFormat::Csv => format_csv_report(&report),
                    ReportFormat::Markdown => format_markdown_report(&report),
                };

                if let Some(path) = output {
                    fs::write(&path, formatted)?;
                    println!("Report written to {}", path.display());
                } else {
                    println!("{}", formatted);
                }

                Ok(())
            }
        }
    }
}
```

## Error Types

```rust
#[derive(Debug, thiserror::Error)]
pub enum UsageError {
    #[error("Quota error: {0}")]
    Quota(#[from] QuotaError),

    #[error("Storage error: {0}")]
    Storage(#[from] UsageStorageError),

    #[error("Billing error: {0}")]
    Billing(#[from] BillingError),

    #[error("Serialization error: {0}")]
    Serialization(#[from] serde_json::Error),
}

#[derive(Debug, thiserror::Error)]
pub enum AnalyticsError {
    #[error("Storage error: {0}")]
    Storage(String),

    #[error("Invalid filter: {0}")]
    InvalidFilter(String),
}
```
