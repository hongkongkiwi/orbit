# Metrics Schema

**Status:** Ready for Implementation
**Priority:** Medium
**Dependencies:** All subsystems

This document defines the unified metrics schema for the Icing system. It consolidates metrics from all components for consistent monitoring and alerting.

## Overview

Metrics follow the Prometheus format with labels for dimensionality. All metrics are prefixed with `icing_`.

```
icing_http_requests_total{method="GET",route="/api/query",status="200"} 1024
icing_http_request_duration_seconds_bucket{le="0.1"} 900
```

## Metric Naming Convention

```
icing_<subsystem>_<metric_name>_<unit>[_<suffix>]

Examples:
- icing_http_requests_total
- icing_db_query_duration_seconds
- icing_cache_hits_total
```

## Standard Labels

| Label | Description | Values |
|-------|-------------|--------|
| `deployment_id` | Deployment identifier | e.g., "dep_abc123" |
| `instance_id` | Instance identifier | e.g., "instance-7" |
| `version` | Software version | e.g., "1.2.3" |

## Core Metrics

### HTTP/Gateway Metrics

```rust
pub struct GatewayMetrics {
    /// Total HTTP requests
    /// Type: Counter
    /// Labels: method, route, status
    pub http_requests_total: CounterVec<["method", "route", "status"]>,

    /// HTTP request duration
    /// Type: Histogram
    /// Labels: method, route
    /// Buckets: 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10
    pub http_request_duration_seconds: HistogramVec<["method", "route"]>,

    /// Active HTTP connections
    /// Type: Gauge
    pub http_connections_active: Gauge,

    /// WebSocket connections
    /// Type: Gauge
    pub websocket_connections_active: Gauge,

    /// WebSocket messages
    /// Type: Counter
    /// Labels: message_type (client/server)
    pub websocket_messages_total: CounterVec<["message_type"]>,

    /// Rate limit hits
    /// Type: Counter
    /// Labels: limit_type (ip, user, org, global)
    pub rate_limit_hits_total: CounterVec<["limit_type"]>,

    /// Circuit breaker state
    /// Type: Gauge
    /// Labels: destination
    /// Values: 0=closed, 1=half_open, 2=open
    pub circuit_breaker_state: GaugeVec<["destination"]>,
}
```

### Storage/Database Metrics

```rust
pub struct StorageMetrics {
    /// Query operations
    /// Type: Counter
    /// Labels: operation (query, insert, update, delete), table
    pub storage_operations_total: CounterVec<["operation", "table"]>,

    /// Query duration
    /// Type: Histogram
    /// Labels: operation
    /// Buckets: 0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5
    pub storage_query_duration_seconds: HistogramVec<["operation"]>,

    /// Connection pool status
    /// Type: Gauge
    /// Labels: state (active, idle, waiting)
    pub storage_pool_connections: GaugeVec<["state"]>,

    /// Connection pool wait time
    /// Type: Histogram
    pub storage_pool_wait_seconds: Histogram,

    /// Transaction metrics
    /// Type: Counter
    /// Labels: result (committed, rolled_back, conflict, deadlock)
    pub storage_transactions_total: CounterVec<["result"]>,

    /// Active transactions
    /// Type: Gauge
    pub storage_transactions_active: Gauge,

    /// Lock wait time
    /// Type: Histogram
    pub storage_lock_wait_seconds: Histogram,

    /// Serialization failures
    /// Type: Counter
    pub storage_serialization_failures_total: Counter,
}
```

### Runtime/WASM Metrics

```rust
pub struct RuntimeMetrics {
    /// Function invocations
    /// Type: Counter
    /// Labels: path, kind (query, mutation, action, http_action), result (success, error)
    pub runtime_invocations_total: CounterVec<["path", "kind", "result"]>,

    /// Function execution duration
    /// Type: Histogram
    /// Labels: kind
    pub runtime_execution_seconds: HistogramVec<["kind"]>,

    /// Fuel consumption
    /// Type: Counter
    /// Labels: path
    pub runtime_fuel_consumed_total: CounterVec<["path"]>,

    /// Fuel exhaustion errors
    /// Type: Counter
    pub runtime_fuel_exhausted_total: Counter,

    /// Memory usage
    /// Type: Histogram
    /// Labels: kind
    pub runtime_memory_bytes: HistogramVec<["kind"]>,

    /// Wasm module cache
    /// Type: Gauge
    /// Labels: state (size, hits, misses)
    pub runtime_module_cache: GaugeVec<["state"]>,

    /// Host function calls
    /// Type: Counter
    /// Labels: function
    pub runtime_host_calls_total: CounterVec<["function"]>,
}
```

### Cache Metrics

```rust
pub struct CacheMetrics {
    /// Cache operations
    /// Type: Counter
    /// Labels: cache (l1, l2), operation (hit, miss, set, evict)
    pub cache_operations_total: CounterVec<["cache", "operation"]>,

    /// Cache hit ratio (calculated)
    /// Type: Gauge
    /// Labels: cache
    pub cache_hit_ratio: GaugeVec<["cache"]>,

    /// Cache size
    /// Type: Gauge
    /// Labels: cache
    pub cache_size_bytes: GaugeVec<["cache"]>,

    /// Cache entries
    /// Type: Gauge
    /// Labels: cache
    pub cache_entries: GaugeVec<["cache"]>,

    /// Cache latency
    /// Type: Histogram
    /// Labels: cache, operation
    pub cache_latency_seconds: HistogramVec<["cache", "operation"]>,

    /// Invalidations
    /// Type: Counter
    /// Labels: reason (ttl, dependency, manual, version)
    pub cache_invalidations_total: CounterVec<["reason"]>,
}
```

### Subscription/Sync Metrics

```rust
pub struct SyncMetrics {
    /// Active subscriptions
    /// Type: Gauge
    pub sync_subscriptions_active: Gauge,

    /// Subscription operations
    /// Type: Counter
    /// Labels: operation (add, remove, update)
    pub sync_subscription_operations_total: CounterVec<["operation"]>,

    /// Transitions sent
    /// Type: Counter
    pub sync_transitions_total: Counter,

    /// Transition size
    /// Type: Histogram
    pub sync_transition_size_bytes: Histogram,

    /// Query results sent
    /// Type: Counter
    /// Labels: query_id
    pub sync_query_results_total: CounterVec<["query_id"]>,

    /// Client reconnects
    /// Type: Counter
    /// Labels: reason (network, timeout, error)
    pub sync_reconnects_total: CounterVec<["reason"]>,

    /// Message backlog
    /// Type: Gauge
    /// Labels: connection_id
    pub sync_message_backlog: GaugeVec<["connection_id"]>,
}
```

### Scheduler/Background Jobs

```rust
pub struct SchedulerMetrics {
    /// Job executions
    /// Type: Counter
    /// Labels: status (success, failure, timeout), job_type
    pub scheduler_jobs_total: CounterVec<["status", "job_type"]>,

    /// Job duration
    /// Type: Histogram
    /// Labels: job_type
    pub scheduler_job_duration_seconds: HistogramVec<["job_type"]>,

    /// Pending jobs
    /// Type: Gauge
    pub scheduler_jobs_pending: Gauge,

    /// Active job runners
    /// Type: Gauge
    pub scheduler_runners_active: Gauge,

    /// Schedule lag
    /// Type: Histogram
    /// Time between scheduled and actual execution
    pub scheduler_lag_seconds: Histogram,

    /// Retry attempts
    /// Type: Counter
    /// Labels: job_type
    pub scheduler_retries_total: CounterVec<["job_type"]>,
}
```

### Authentication Metrics

```rust
pub struct AuthMetrics {
    /// Authentication attempts
    /// Type: Counter
    /// Labels: result (success, failure, error), provider
    pub auth_attempts_total: CounterVec<["result", "provider"]>,

    /// Token validation duration
    /// Type: Histogram
    pub auth_validation_seconds: Histogram,

    /// Active sessions
    /// Type: Gauge
    pub auth_sessions_active: Gauge,

    /// Token refreshes
    /// Type: Counter
    pub auth_token_refreshes_total: Counter,

    /// Rate limited auth attempts
    /// Type: Counter
    pub auth_rate_limited_total: Counter,
}
```

### Component Metrics

```rust
pub struct ComponentMetrics {
    /// Component invocations
    /// Type: Counter
    /// Labels: component, function, result
    pub component_invocations_total: CounterVec<["component", "function", "result"]>,

    /// Component instances
    /// Type: Gauge
    /// Labels: component
    pub component_instances: GaugeVec<["component"]>,

    /// Component load time
    /// Type: Histogram
    /// Labels: component
    pub component_load_seconds: HistogramVec<["component"]>,
}
```

### Resource Usage

```rust
pub struct ResourceMetrics {
    /// CPU usage
    /// Type: Gauge (percentage)
    pub resource_cpu_percent: Gauge,

    /// Memory usage
    /// Type: Gauge (bytes)
    /// Labels: type (used, free, total)
    pub resource_memory_bytes: GaugeVec<["type"]>,

    /// Disk usage
    /// Type: Gauge (bytes)
    /// Labels: type (used, free, total)
    pub resource_disk_bytes: GaugeVec<["type"]>,

    /// Network I/O
    /// Type: Counter (bytes)
    /// Labels: direction (rx, tx)
    pub resource_network_bytes_total: CounterVec<["direction"]>,

    /// File descriptors
    /// Type: Gauge
    pub resource_file_descriptors: Gauge,

    /// Goroutines/threads
    /// Type: Gauge
    pub resource_threads: Gauge,
}
```

## Metric Collection

### Prometheus Export

```rust
pub struct MetricsExporter {
    registry: Registry,
}

impl MetricsExporter {
    pub fn new() -> Self {
        let registry = Registry::new();
        Self { registry }
    }

    pub fn register_metrics(&self, metrics: &dyn Metrics) {
        metrics.register(&self.registry);
    }

    pub fn gather(&self) -> Vec<MetricFamily> {
        self.registry.gather()
    }

    pub fn encode_text(&self) -> String {
        let mut buffer = String::new();
        encoder::encode(&self.gather(), &mut buffer).unwrap();
        buffer
    }
}
```

### OpenTelemetry Integration

```rust
pub struct OpenTelemetryExporter {
    client: OtlpClient,
}

impl MetricsExporter for OpenTelemetryExporter {
    async fn export(&self, metrics: &[Metric]) -> Result<(), ExportError> {
        let otlp_metrics: Vec<OtlpMetric> = metrics
            .iter()
            .map(|m| self.convert_metric(m))
            .collect();

        self.client.export(otlp_metrics).await
    }
}
```

## Metric Aggregation

### Time Windows

| Window | Use Case |
|--------|----------|
| 1s | Real-time monitoring |
| 10s | Short-term trends |
| 1m | Standard alerting |
| 5m | Noise reduction |
| 1h | Capacity planning |
| 24h | Daily reports |

### Aggregation Functions

```rust
pub enum Aggregation {
    Sum,
    Average,
    Min,
    Max,
    Percentile(f64), // p50, p95, p99
    Rate(Duration),  // per-second rate
}
```

## Dashboards

### Key Dashboards

1. **System Overview**
   - Request rate and latency
   - Error rate
   - Resource usage
   - Active connections

2. **Database Performance**
   - Query latency (p50, p95, p99)
   - Active connections
   - Transaction rate
   - Lock waits

3. **Cache Performance**
   - Hit ratio (L1, L2)
   - Eviction rate
   - Latency
   - Size

4. **Runtime Performance**
   - Function execution time
   - Fuel consumption
   - Memory usage
   - Module cache hit ratio

## Alerting Rules

### Critical Alerts

```yaml
- alert: HighErrorRate
  expr: rate(icing_http_requests_total{status=~"5.."}[5m]) / rate(icing_http_requests_total[5m]) > 0.01
  for: 2m
  severity: critical

- alert: DatabaseDown
  expr: icing_storage_pool_connections{state="active"} == 0
  for: 30s
  severity: critical

- alert: HighLatency
  expr: histogram_quantile(0.99, rate(icing_http_request_duration_seconds_bucket[5m])) > 1
  for: 5m
  severity: warning
```

### Warning Alerts

```yaml
- alert: CacheHitRatioLow
  expr: icing_cache_hit_ratio{cache="l1"} < 0.5
  for: 10m
  severity: warning

- alert: MemoryHigh
  expr: icing_resource_memory_bytes{type="used"} / icing_resource_memory_bytes{type="total"} > 0.9
  for: 5m
  severity: warning
```

## Related Specifications

- `observability.md` - Logging and tracing
- `gateway.md` - Gateway-specific metrics
- `storage_interface.md` - Storage metrics
- `runtime.md` - Runtime metrics
- `result_caching.md` - Cache metrics
- `connection_lifecycle.md` - Connection metrics
