# Granular Usage Tracking Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

Comprehensive usage tracking with 11+ call types, bandwidth v1/v2 tracking, vector surcharges, and read limit insights.

## Overview

The granular usage tracking system provides detailed metering for billing, quotas, and analytics across all system operations.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      Granular Usage Tracking                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                 │
│   │   Gateway    │    │   Runtime    │    │   Database   │                 │
│   │              │    │              │    │              │                 │
│   │ - Bandwidth  │───▶│ - Function   │───▶│ - Operations │                 │
│   │ - Requests   │    │   Execution  │    │ - Bandwidth  │                 │
│   └──────────────┘    └──────────────┘    └──────────────┘                 │
│          │                   │                   │                          │
│          └───────────────────┼───────────────────┘                          │
│                              ▼                                               │
│                    ┌──────────────────┐                                     │
│                    │ FunctionUsage    │                                     │
│                    │ Tracker          │                                     │
│                    │                  │                                     │
│                    │ - 11 call types  │                                     │
│                    │ - v1/v2 tracking │                                     │
│                    │ - Surcharges     │                                     │
│                    └────────┬─────────┘                                     │
│                             │                                                │
│              ┌──────────────┼──────────────┐                                │
│              ▼              ▼              ▼                                │
│      ┌────────────┐ ┌────────────┐ ┌────────────┐                          │
│      │  Database  │ │  Vector    │ │   Read     │                          │
│      │  Bandwidth │ │  Surcharge │ │   Limit    │                          │
│      │   v1/v2    │ │            │ │  Insights  │                          │
│      └────────────┘ └────────────┘ └────────────┘                          │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Call Types

```rust
/// Types of calls tracked for usage
#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq, Hash)]
#[serde(rename_all = "snake_case")]
pub enum CallType {
    /// Action execution with full metrics
    Action {
        /// Execution environment (e.g., "v8", "wasm")
        env: &'static str,
        /// Total duration in milliseconds
        duration_ms: u64,
        /// User code execution time in milliseconds
        user_execution_time_ms: u64,
        /// Memory used in MB
        memory_in_mb: u64,
    },

    /// HTTP action execution
    HttpAction {
        /// Total duration in milliseconds
        duration_ms: u64,
        /// User code execution time in milliseconds
        user_execution_time_ms: u64,
        /// Memory used in MB
        memory_in_mb: u64,
        /// SHA256 of response (for deduplication analysis)
        response_sha256: Option<String>,
    },

    /// Data export operation
    Export,

    /// Cached query (no function execution)
    CachedQuery,

    /// Uncached query with full metrics
    UncachedQuery {
        /// Total duration in milliseconds
        duration_ms: u64,
        /// User code execution time in milliseconds
        user_execution_time_ms: u64,
        /// Memory used in MB
        memory_in_mb: u64,
    },

    /// Mutation with full metrics
    Mutation {
        /// Total duration in milliseconds
        duration_ms: u64,
        /// User code execution time in milliseconds
        user_execution_time_ms: u64,
        /// Memory used in MB
        memory_in_mb: u64,
        /// Optimistic concurrency control info
        occ_info: Option<OccInfo>,
    },

    /// Data import operation
    Import,

    /// Cloud backup operation
    CloudBackup,

    /// Cloud restore operation
    CloudRestore,

    /// Log streaming payload
    LogStreamPayload,

    /// Vector query operation
    VectorQuery {
        /// Number of dimensions
        dimensions: usize,
        /// Number of results requested
        limit: usize,
    },

    /// Search query operation
    SearchQuery {
        /// Number of terms
        term_count: usize,
        /// Number of filter conditions
        filter_count: usize,
    },
}

/// Optimistic concurrency control info
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct OccInfo {
    /// Table where conflict occurred
    pub table: String,
    /// Document ID that caused conflict
    pub document_id: String,
    /// Source of the write
    pub write_source: WriteSource,
    /// Number of retries
    pub retry_count: u32,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum WriteSource {
    User,
    System,
    Replication,
}
```

## Database Bandwidth Tracking (v1/v2)

```rust
/// Database bandwidth tracking versions
#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
pub enum BandwidthVersion {
    /// Legacy v1 tracking (row counts only)
    V1,
    /// Enhanced v2 tracking (bytes + rows)
    V2,
}

/// Database ingress (read) tracking
#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct DatabaseIngressStats {
    /// Version of tracking
    pub version: BandwidthVersion,
    /// Total bytes read
    pub bytes: u64,
    /// Number of rows read
    pub rows: u64,
    /// Breakdown by table
    pub by_table: HashMap<String, TableIngressStats>,
}

#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct TableIngressStats {
    /// Bytes read from this table
    pub bytes: u64,
    /// Rows read from this table
    pub rows: u64,
    /// Document IDs accessed (for audit)
    pub document_ids: Vec<String>,
}

/// Database egress (write) tracking
#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct DatabaseEgressStats {
    /// Version of tracking
    pub version: BandwidthVersion,
    /// Total bytes written
    pub bytes: u64,
    /// Number of rows written
    pub rows: u64,
    /// Number of rows deleted
    pub rows_deleted: u64,
    /// Breakdown by table
    pub by_table: HashMap<String, TableEgressStats>,
}

#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct TableEgressStats {
    /// Bytes written to this table
    pub bytes: u64,
    /// Rows inserted/updated
    pub rows: u64,
    /// Rows deleted
    pub rows_deleted: u64,
}

/// Tracks both v1 and v2 bandwidth for migration/compatibility
#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct BandwidthStats {
    /// V1 tracking (legacy)
    pub v1: BandwidthStatsV1,
    /// V2 tracking (current)
    pub v2: BandwidthStatsV2,
}

#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct BandwidthStatsV1 {
    pub ingress_rows: u64,
    pub egress_rows: u64,
}

#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct BandwidthStatsV2 {
    pub ingress_bytes: u64,
    pub ingress_rows: u64,
    pub egress_bytes: u64,
    pub egress_rows: u64,
    pub by_table: HashMap<String, TableBandwidthStats>,
}

#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct TableBandwidthStats {
    pub ingress_bytes: u64,
    pub ingress_rows: u64,
    pub egress_bytes: u64,
    pub egress_rows: u64,
}
```

## Vector Search Surcharges

```rust
/// Vector search usage tracking with surcharges
#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct VectorSearchStats {
    /// Number of vector queries executed
    pub query_count: u64,
    /// Total dimensions searched
    pub total_dimensions: u64,
    /// Ingress bytes (vector data read)
    pub ingress_bytes: u64,
    /// Egress bytes (results returned)
    pub egress_bytes: u64,
    /// Surcharge multiplier for vector ops
    pub surcharge_multiplier: f64,
}

impl VectorSearchStats {
    /// Calculate effective bytes (actual bytes × surcharge)
    pub fn effective_bytes(&self) -> u64 {
        let total = self.ingress_bytes + self.egress_bytes;
        (total as f64 * self.surcharge_multiplier) as u64
    }
}

/// Vector bandwidth tracking
#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct VectorBandwidthStats {
    /// Vector index name
    pub index_name: String,
    /// Table containing vectors
    pub table: String,
    /// Ingress (vector reads)
    pub ingress: VectorDirectionStats,
    /// Egress (results)
    pub egress: VectorDirectionStats,
}

#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct VectorDirectionStats {
    pub bytes: u64,
    pub vector_count: u64,
    /// Dimensions per vector
    pub dimensions: usize,
}
```

## Text Search Usage

```rust
/// Text search usage tracking
#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct TextSearchStats {
    /// Index writes (document indexing)
    pub index_writes: TextIndexWriteStats,
    /// Query usage
    pub queries: TextQueryStats,
}

#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct TextIndexWriteStats {
    /// Documents indexed
    pub documents_indexed: u64,
    /// Terms indexed
    pub terms_indexed: u64,
    /// Bytes indexed
    pub bytes_indexed: u64,
}

#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct TextQueryStats {
    /// Number of queries executed
    pub query_count: u64,
    /// Total terms searched
    pub terms_searched: u64,
    /// Results returned
    pub results_returned: u64,
}
```

## Storage Usage

```rust
/// File storage usage tracking
#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct StorageUsageStats {
    /// API calls by operation
    pub calls: HashMap<StorageOperation, u64>,
    /// Ingress (uploads)
    pub ingress_bytes: u64,
    /// Egress (downloads)
    pub egress_bytes: u64,
    /// Storage bytes at period end
    pub storage_bytes: u64,
    /// Number of stored objects
    pub object_count: u64,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq, Hash)]
#[serde(rename_all = "snake_case")]
pub enum StorageOperation {
    Get,
    Put,
    Delete,
    List,
    GenerateUploadUrl,
}
```

## Network/Fetch Usage

```rust
/// HTTP fetch usage tracking (actions)
#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct FetchUsageStats {
    /// Egress by URL pattern
    pub by_url: HashMap<String, FetchUrlStats>,
    /// Total requests
    pub total_requests: u64,
    /// Failed requests
    pub failed_requests: u64,
}

#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct FetchUrlStats {
    /// URL pattern (e.g., "https://api.example.com/*")
    pub url_pattern: String,
    /// Request count
    pub requests: u64,
    /// Egress bytes (request body)
    pub egress_bytes: u64,
    /// Ingress bytes (response body)
    pub ingress_bytes: u64,
    /// Total duration
    pub total_duration_ms: u64,
}
```

## Read Limit Insights

```rust
/// Read limit monitoring and warnings
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ReadLimitInsights {
    /// Transaction read limit configuration
    pub config: ReadLimitConfig,
    /// Current usage
    pub usage: ReadLimitUsage,
    /// Warning threshold (default: 80%)
    pub warning_threshold_pct: f64,
    /// Whether warning was triggered
    pub warning_triggered: bool,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ReadLimitConfig {
    /// Maximum rows per transaction
    pub max_rows: u64,
    /// Maximum bytes per transaction
    pub max_bytes: u64,
}

impl Default for ReadLimitConfig {
    fn default() -> Self {
        Self {
            max_rows: 65536,
            max_bytes: 32 * 1024 * 1024, // 32MB
        }
    }
}

#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct ReadLimitUsage {
    /// Rows read in current transaction
    pub rows_read: u64,
    /// Bytes read in current transaction
    pub bytes_read: u64,
    /// Percentage of row limit used
    pub rows_pct: f64,
    /// Percentage of byte limit used
    pub bytes_pct: f64,
}

impl ReadLimitInsights {
    /// Check if warning should be triggered
    pub fn check_warning(&mut self) -> bool {
        self.usage.rows_pct = (self.usage.rows_read as f64 / self.config.max_rows as f64) * 100.0;
        self.usage.bytes_pct = (self.usage.bytes_read as f64 / self.config.max_bytes as f64) * 100.0;

        self.warning_triggered = self.usage.rows_pct >= self.warning_threshold_pct
            || self.usage.bytes_pct >= self.warning_threshold_pct;

        self.warning_triggered
    }
}

/// Read limit call insight event
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct InsightReadLimitCall {
    /// Organization ID
    pub organization_id: String,
    /// Deployment ID
    pub deployment_id: String,
    /// Function path
    pub function_path: String,
    /// Timestamp
    pub timestamp: DateTime<Utc>,
    /// Rows read
    pub rows_read: u64,
    /// Bytes read
    pub bytes_read: u64,
    /// Row limit
    pub row_limit: u64,
    /// Byte limit
    pub byte_limit: u64,
    /// Tables accessed with row counts
    pub table_access: HashMap<String, u64>,
}
```

## Function Usage Tracker

```rust
/// Thread-safe function usage tracker
pub struct FunctionUsageTracker {
    stats: Arc<Mutex<FunctionUsageStats>>,
}

/// Complete usage statistics for a function execution
#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct FunctionUsageStats {
    /// Call type with metrics
    pub call_type: Option<CallType>,
    /// Database bandwidth
    pub database_bandwidth: BandwidthStats,
    /// Vector search usage
    pub vector_search: VectorSearchStats,
    /// Text search usage
    pub text_search: TextSearchStats,
    /// Storage usage
    pub storage: StorageUsageStats,
    /// Network/fetch usage
    pub fetch: FetchUsageStats,
    /// Read limit insights
    pub read_limit: Option<ReadLimitInsights>,
}

impl FunctionUsageTracker {
    pub fn new() -> Self {
        Self {
            stats: Arc::new(Mutex::new(FunctionUsageStats::default())),
        }
    }

    /// Record call type
    pub fn record_call_type(&self, call_type: CallType) {
        if let Ok(mut stats) = self.stats.lock() {
            stats.call_type = Some(call_type);
        }
    }

    /// Track database ingress v1 (legacy)
    pub fn track_database_ingress_v1(&self, table: &str, rows: u64) {
        if let Ok(mut stats) = self.stats.lock() {
            stats.database_bandwidth.v1.ingress_rows += rows;
            stats.database_bandwidth.v2.ingress_rows += rows;

            let table_stats = stats.database_bandwidth.v2.by_table
                .entry(table.to_string())
                .or_default();
            table_stats.ingress_rows += rows;
        }
    }

    /// Track database ingress v2 (with bytes)
    pub fn track_database_ingress_v2(&self, table: &str, rows: u64, bytes: u64) {
        if let Ok(mut stats) = self.stats.lock() {
            stats.database_bandwidth.v2.ingress_bytes += bytes;
            stats.database_bandwidth.v2.ingress_rows += rows;

            let table_stats = stats.database_bandwidth.v2.by_table
                .entry(table.to_string())
                .or_default();
            table_stats.ingress_bytes += bytes;
            table_stats.ingress_rows += rows;

            // Update read limit tracking
            if let Some(ref mut insights) = stats.read_limit {
                insights.usage.rows_read += rows;
                insights.usage.bytes_read += bytes;

                if insights.check_warning() {
                    // Log warning
                    tracing::warn!(
                        "Read limit warning: {}% rows, {}% bytes",
                        insights.usage.rows_pct,
                        insights.usage.bytes_pct
                    );
                }
            }
        }
    }

    /// Track database egress v1 (legacy)
    pub fn track_database_egress_v1(&self, table: &str, rows: u64) {
        if let Ok(mut stats) = self.stats.lock() {
            stats.database_bandwidth.v1.egress_rows += rows;
            stats.database_bandwidth.v2.egress_rows += rows;

            let table_stats = stats.database_bandwidth.v2.by_table
                .entry(table.to_string())
                .or_default();
            table_stats.egress_rows += rows;
        }
    }

    /// Track database egress v2 (with bytes)
    pub fn track_database_egress_v2(&self, table: &str, rows: u64, bytes: u64, rows_deleted: u64) {
        if let Ok(mut stats) = self.stats.lock() {
            stats.database_bandwidth.v2.egress_bytes += bytes;
            stats.database_bandwidth.v2.egress_rows += rows;

            let table_stats = stats.database_bandwidth.v2.by_table
                .entry(table.to_string())
                .or_default();
            table_stats.egress_bytes += bytes;
            table_stats.egress_rows += rows;
            table_stats.rows_deleted += rows_deleted;
        }
    }

    /// Track vector search ingress (surcharge applies)
    pub fn track_vector_ingress(&self, index_name: &str, table: &str, bytes: u64, vector_count: u64, dimensions: usize) {
        if let Ok(mut stats) = self.stats.lock() {
            stats.vector_search.query_count += 1;
            stats.vector_search.total_dimensions += vector_count * dimensions as u64;
            stats.vector_search.ingress_bytes += bytes;
            // Apply surcharge (e.g., 2x for vector operations)
            stats.vector_search.surcharge_multiplier = 2.0;
        }
    }

    /// Track vector search egress (surcharge applies)
    pub fn track_vector_egress(&self, bytes: u64) {
        if let Ok(mut stats) = self.stats.lock() {
            stats.vector_search.egress_bytes += bytes;
        }
    }

    /// Track text search ingress
    pub fn track_text_ingress(&self, documents_indexed: u64, terms_indexed: u64, bytes_indexed: u64) {
        if let Ok(mut stats) = self.stats.lock() {
            stats.text_search.index_writes.documents_indexed += documents_indexed;
            stats.text_search.index_writes.terms_indexed += terms_indexed;
            stats.text_search.index_writes.bytes_indexed += bytes_indexed;
        }
    }

    /// Track text search query
    pub fn track_text_query(&self, term_count: u64, results_returned: u64) {
        if let Ok(mut stats) = self.stats.lock() {
            stats.text_search.queries.query_count += 1;
            stats.text_search.queries.terms_searched += term_count;
            stats.text_search.queries.results_returned += results_returned;
        }
    }

    /// Track storage operation
    pub fn track_storage_call(&self, operation: StorageOperation, bytes: u64) {
        if let Ok(mut stats) = self.stats.lock() {
            *stats.storage.calls.entry(operation).or_insert(0) += 1;

            match operation {
                StorageOperation::Put => {
                    stats.storage.ingress_bytes += bytes;
                }
                StorageOperation::Get => {
                    stats.storage.egress_bytes += bytes;
                }
                _ => {}
            }
        }
    }

    /// Track HTTP fetch
    pub fn track_fetch(&self, url: &str, egress_bytes: u64, ingress_bytes: u64, duration_ms: u64) {
        if let Ok(mut stats) = self.stats.lock() {
            let url_pattern = simplify_url_pattern(url);
            let url_stats = stats.fetch.by_url
                .entry(url_pattern)
                .or_insert_with(|| FetchUrlStats {
                    url_pattern: url.to_string(),
                    ..Default::default()
                });

            url_stats.requests += 1;
            url_stats.egress_bytes += egress_bytes;
            url_stats.ingress_bytes += ingress_bytes;
            url_stats.total_duration_ms += duration_ms;

            stats.fetch.total_requests += 1;
        }
    }

    /// Get final stats
    pub fn finalize(&self) -> FunctionUsageStats {
        self.stats.lock()
            .map(|s| s.clone())
            .unwrap_or_default()
    }
}

/// Simplify URL to pattern for grouping
fn simplify_url_pattern(url: &str) -> String {
    // Remove query params
    let base = url.split('?').next().unwrap_or(url);
    // Replace numeric IDs with wildcard
    let pattern = regex::Regex::new(r"/\d+")
        .unwrap()
        .replace_all(base, "/*");
    pattern.to_string()
}
```

## Usage Aggregation

```rust
/// Aggregated usage for a time window
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct AggregatedUsage {
    /// Organization ID
    pub organization_id: String,
    /// Deployment ID
    pub deployment_id: String,
    /// Time window start
    pub window_start: DateTime<Utc>,
    /// Time window duration
    pub window_duration: Duration,
    /// Call type counts
    pub call_counts: HashMap<String, u64>,
    /// Total database ingress bytes (v2)
    pub db_ingress_bytes: u64,
    /// Total database egress bytes (v2)
    pub db_egress_bytes: u64,
    /// Effective vector bytes (with surcharge)
    pub vector_effective_bytes: u64,
    /// Storage ingress
    pub storage_ingress_bytes: u64,
    /// Storage egress
    pub storage_egress_bytes: u64,
    /// Storage bytes (current)
    pub storage_bytes: u64,
    /// Function execution time
    pub total_execution_time_ms: u64,
    /// User execution time
    pub total_user_time_ms: u64,
    /// Read limit warnings
    pub read_limit_warnings: u64,
}

/// Usage aggregator service
pub struct UsageAggregator {
    storage: Arc<dyn UsageStorage>,
    current_window: RwLock<HashMap<String, AggregatedUsage>>,
    window_size: Duration,
}

impl UsageAggregator {
    /// Record function usage
    pub async fn record_usage(
        &self,
        organization_id: &str,
        deployment_id: &str,
        stats: FunctionUsageStats,
    ) -> Result<(), UsageError> {
        let key = format!("{}:{}", organization_id, deployment_id);

        let mut windows = self.current_window.write().await;

        let usage = windows.entry(key.clone()).or_insert_with(|| AggregatedUsage {
            organization_id: organization_id.to_string(),
            deployment_id: deployment_id.to_string(),
            window_start: Utc::now(),
            window_duration: self.window_size,
            call_counts: HashMap::new(),
            db_ingress_bytes: 0,
            db_egress_bytes: 0,
            vector_effective_bytes: 0,
            storage_ingress_bytes: 0,
            storage_egress_bytes: 0,
            storage_bytes: 0,
            total_execution_time_ms: 0,
            total_user_time_ms: 0,
            read_limit_warnings: 0,
        });

        // Aggregate call type
        if let Some(ref call_type) = stats.call_type {
            let call_key = format!("{:?}", call_type);
            *usage.call_counts.entry(call_key).or_insert(0) += 1;

            // Extract timing info
            match call_type {
                CallType::Action { duration_ms, user_execution_time_ms, .. } |
                CallType::HttpAction { duration_ms, user_execution_time_ms, .. } |
                CallType::UncachedQuery { duration_ms, user_execution_time_ms, .. } |
                CallType::Mutation { duration_ms, user_execution_time_ms, .. } => {
                    usage.total_execution_time_ms += duration_ms;
                    usage.total_user_time_ms += user_execution_time_ms;
                }
                _ => {}
            }
        }

        // Aggregate bandwidth
        usage.db_ingress_bytes += stats.database_bandwidth.v2.ingress_bytes;
        usage.db_egress_bytes += stats.database_bandwidth.v2.egress_bytes;

        // Aggregate vector with surcharge
        usage.vector_effective_bytes += stats.vector_search.effective_bytes();

        // Aggregate storage
        usage.storage_ingress_bytes += stats.storage.ingress_bytes;
        usage.storage_egress_bytes += stats.storage.egress_bytes;

        // Count read limit warnings
        if stats.read_limit.as_ref().map(|r| r.warning_triggered).unwrap_or(false) {
            usage.read_limit_warnings += 1;
        }

        // Check if window should be flushed
        if Utc::now() - usage.window_start >= self.window_size {
            let usage_to_flush = windows.remove(&key).unwrap();
            drop(windows);
            self.flush_usage(usage_to_flush).await?;
        }

        Ok(())
    }

    /// Flush aggregated usage to storage
    async fn flush_usage(&self, usage: AggregatedUsage) -> Result<(), UsageError> {
        self.storage.store_aggregation(usage).await
    }
}
```

## Admin API

```rust
/// Get granular usage for organization
pub async fn get_detailed_usage(
    &self,
    organization_id: &str,
    start: DateTime<Utc>,
    end: DateTime<Utc>,
) -> Result<DetailedUsageReport, UsageError> {
    let aggregations = self.storage
        .get_aggregations(organization_id, start, end)
        .await?;

    let mut report = DetailedUsageReport {
        organization_id: organization_id.to_string(),
        period_start: start,
        period_end: end,
        total_calls: 0,
        call_breakdown: HashMap::new(),
        database_bandwidth: BandwidthSummary::default(),
        vector_usage: VectorSummary::default(),
        storage_usage: StorageSummary::default(),
        top_functions: Vec::new(),
        read_limit_warnings: 0,
    };

    for agg in aggregations {
        report.total_calls += agg.call_counts.values().sum::<u64>();

        for (call_type, count) in agg.call_counts {
            *report.call_breakdown.entry(call_type).or_insert(0) += count;
        }

        report.database_bandwidth.ingress_bytes += agg.db_ingress_bytes;
        report.database_bandwidth.egress_bytes += agg.db_egress_bytes;
        report.vector_usage.effective_bytes += agg.vector_effective_bytes;
        report.storage_usage.ingress_bytes += agg.storage_ingress_bytes;
        report.storage_usage.egress_bytes += agg.storage_egress_bytes;
        report.read_limit_warnings += agg.read_limit_warnings;
    }

    Ok(report)
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct DetailedUsageReport {
    pub organization_id: String,
    pub period_start: DateTime<Utc>,
    pub period_end: DateTime<Utc>,
    pub total_calls: u64,
    pub call_breakdown: HashMap<String, u64>,
    pub database_bandwidth: BandwidthSummary,
    pub vector_usage: VectorSummary,
    pub storage_usage: StorageSummary,
    pub top_functions: Vec<FunctionUsageSummary>,
    pub read_limit_warnings: u64,
}

#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct BandwidthSummary {
    pub ingress_bytes: u64,
    pub egress_bytes: u64,
}

#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct VectorSummary {
    pub effective_bytes: u64,
    pub surcharge_applied: bool,
}

#[derive(Clone, Debug, Default, Serialize, Deserialize)]
pub struct StorageSummary {
    pub ingress_bytes: u64,
    pub egress_bytes: u64,
    pub current_storage_bytes: u64,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct FunctionUsageSummary {
    pub function_path: String,
    pub call_count: u64,
    pub avg_duration_ms: f64,
    pub total_user_time_ms: u64,
}
```

## Error Types

```rust
#[derive(Debug, thiserror::Error)]
pub enum UsageError {
    #[error("Storage error: {0}")]
    Storage(String),

    #[error("Invalid time range")]
    InvalidTimeRange,

    #[error("Rate limit exceeded")]
    RateLimitExceeded,
}
```
