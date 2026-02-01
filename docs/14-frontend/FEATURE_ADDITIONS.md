# Convex-Inspired Feature Additions for Orbit Dashboard

**Date:** 2026-02-01  
**Purpose:** Add unique Convex features that enhance Orbit's dashboard

---

## Gap Analysis

After comparing with Convex's dashboard, the following features should be added to Orbit's specs:

| Feature | Convex | Orbit (Current) | Priority | Impact |
|---------|--------|-----------------|----------|--------|
| **Health Insights** | ✅ Automated recommendations | ⚠️ Basic status only | HIGH | Differentiator |
| **Function Cache Metrics** | ✅ Per-function cache analytics | ⚠️ Generic metrics | HIGH | Core value prop |
| **Custom Query Runner** | ✅ Ad-hoc function testing | ⚠️ Basic function tester | MEDIUM | Dev experience |
| **Insights Breakdown** | ✅ Detailed issue analysis | ❌ Not specified | MEDIUM | Debugging |
| **Scheduler Overdue Alerts** | ✅ Visual lag indicators | ⚠️ Basic status | LOW | Operations |

---

## 1. Health Insights (HIGH PRIORITY)

### Overview
Automated detection of issues with actionable recommendations. This is a key Convex differentiator.

### UI Design

```
┌─────────────────────────────────────────────────────────────┐
│ 🏥 Health Insights                               [Dismiss]  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  🔴 High Cache Miss Rate                                    │
│  ─────────────────────────────────────────────────────────  │
│  Function `getUserProfile` has 15% cache hit rate           │
│                                                             │
│  Impact: Higher latency, increased database load            │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Chart: Cache Hit Rate over 24h (showing decline)    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Recommendation:                                            │
│  • Consider adding `userId` to query arguments              │
│  • Review deterministic requirements                        │
│  [Learn More]                    [Mark as Resolved]         │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  🟡 High Transaction Bytes                                  │
│  ─────────────────────────────────────────────────────────  │
│  Function `bulkUpdate` reads 45MB per invocation            │
│                                                             │
│  [View Details]                                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Data Model

```rust
pub struct HealthInsightsPage {
    insights: Vec<HealthInsight>,
    dismissed_ids: Vec<String>,
    filter: InsightFilter,
}

pub struct HealthInsight {
    id: String,
    severity: InsightSeverity,
    category: InsightCategory,
    title: String,
    description: String,
    impact: String,
    recommendation: String,
    detected_at: DateTime<Utc>,
    resolved_at: Option<DateTime<Utc>>,
    chart_data: Vec<MetricPoint>,
    affected_functions: Vec<String>,
    learn_more_url: String,
}

pub enum InsightSeverity {
    Critical,  // Red - Immediate attention needed
    Warning,   // Yellow - Should address soon
    Info,      // Blue - Optimization opportunity
}

pub enum InsightCategory {
    CachePerformance,
    TransactionLimits,
    QueryOptimization,
    ErrorRate,
    Latency,
    ResourceUsage,
}
```

### Insight Types

| Insight | Detection | Recommendation |
|---------|-----------|----------------|
| **Low Cache Hit Rate** | < 50% cache hits | Review non-deterministic operations |
| **High Transaction Bytes** | > 10MB read | Add pagination, filter earlier |
| **High Document Reads** | > 1000 docs/query | Use indexes, add filters |
| **Write Conflicts** | > 5% conflict rate | Reduce transaction scope |
| **Slow Queries** | > 100ms p99 | Add indexes, optimize filters |
| **Error Spikes** | > 10% error rate | Review recent deployments |
| **Scheduler Lag** | > 5 minutes behind | Scale workers, optimize jobs |

### API Endpoints

```rust
// GET /api/v1/admin/insights
pub struct ListInsightsRequest {
    pub severity: Option<InsightSeverity>,
    pub category: Option<InsightCategory>,
    pub include_resolved: bool,
}

// POST /api/v1/admin/insights/{id}/dismiss
// POST /api/v1/admin/insights/{id}/resolve
```

### Requirements

- REQ-INSIGHT-1: Insights auto-generated from metrics analysis
- REQ-INSIGHT-2: Each insight includes chart showing problem over time
- REQ-INSIGHT-3: Click insight to see detailed breakdown
- REQ-INSIGHT-4: Dismiss insights (hidden for 24h)
- REQ-INSIGHT-5: Mark insights as resolved (track resolution)
- REQ-INSIGHT-6: Insights sorted by severity (Critical > Warning > Info)
- REQ-INSIGHT-7: Email notifications for Critical insights (optional)

---

## 2. Function Cache Metrics (HIGH PRIORITY)

### Overview
Detailed cache analytics per function. Critical for Orbit since deterministic caching is a core value prop.

### UI Design

```
┌─────────────────────────────────────────────────────────────┐
│ Function: getUserProfile                          [🔙 Back] │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CACHE PERFORMANCE                                          │
│  ┌───────────────────────────────────────────────────────┐ │
│  │                                                       │ │
│  │    85% ████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░ │ │
│  │        Cache Hit Rate (last 24h)                      │ │
│  │                                                       │ │
│  └───────────────────────────────────────────────────────┘ │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ 12.5k       │  │ 10.6k       │  │ 1.9k        │        │
│  │ Cache Hits  │  │ Fresh Runs  │  │ Invalidations│       │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
│                                                             │
│  CACHE HIT RATE OVER TIME                                   │
│  ┌───────────────────────────────────────────────────────┐ │
│  │ 100%│         ╭─╮                                     │ │
│  │     │    ╭────╯ ╰────╮     ╭─────── Current: 85%     │ │
│  │ 50% │────╯           ╰─────╯                         │ │
│  │     │                                                 │ │
│  │  0% └────┬────┬────┬────┬────┬────┬────┬────         │ │
│  │          00   04   08   12   16   20   24            │ │
│  └───────────────────────────────────────────────────────┘ │
│                                                             │
│  TOP CACHE KEYS                                             │
│  ┌───────────────────────────────────────────────────────┐ │
│  │ Key                        │ Hits │ Avg Age │ Size   │ │
│  ├────────────────────────────────────────────────────────│ │
│  │ {"userId":"123"}          │ 8.2k │ 45s     │ 2.4KB  │ │
│  │ {"userId":"456"}          │ 3.1k │ 12s     │ 2.1KB  │ │
│  └───────────────────────────────────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Data Model

```rust
pub struct FunctionCacheMetrics {
    pub function_name: String,
    pub time_range: TimeRange,
    pub overall_hit_rate: f64,  // 0.0 - 1.0
    pub total_invocations: u64,
    pub cache_hits: u64,
    pub cache_misses: u64,
    pub invalidations: u64,
    pub time_series: Vec<CacheMetricsPoint>,
    pub top_cache_keys: Vec<CacheKeyStats>,
    pub cache_size_bytes: u64,
    pub avg_cache_entry_age_ms: u64,
}

pub struct CacheMetricsPoint {
    pub timestamp: DateTime<Utc>,
    pub hit_rate: f64,
    pub hits: u64,
    pub misses: u64,
}

pub struct CacheKeyStats {
    pub key_hash: String,
    pub key_preview: String,  // Truncated JSON
    pub hit_count: u64,
    pub avg_age_ms: u64,
    pub size_bytes: u64,
}
```

### API Endpoints

```rust
// GET /api/v1/admin/functions/{name}/cache-metrics
pub struct CacheMetricsRequest {
    pub time_range: TimeRange,  // 1h, 6h, 24h, 7d
}
```

### Requirements

- REQ-CACHE-1: Per-function cache hit rate displayed prominently
- REQ-CACHE-2: Time-series chart showing hit rate over time
- REQ-CACHE-3: Top cache keys by hit count
- REQ-CACHE-4: Cache size and memory usage
- REQ-CACHE-5: Comparison between functions (sortable table)
- REQ-CACHE-6: Low cache hit rate alerts (< 50%)

---

## 3. Custom Query Runner (MEDIUM PRIORITY)

### Overview
Like Convex's "custom test query" - write ad-hoc queries in the dashboard using the SDK syntax (not SQL).

### UI Design

```
┌─────────────────────────────────────────────────────────────┐
│ Custom Query                                              [?]│
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Source:                                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ // Write a query using Orbit SDK syntax             │   │
│  │ // This runs in your deployment environment         │   │
│  │                                                     │   │
│  │ const users = await db                              │   │
│  │   .query("users")                                   │   │
│  │   .filter(u => u.status.eq("active"))               │   │
│  │   .orderBy("createdAt", "desc")                     │   │
│  │   .take(10);                                        │   │
│  │                                                     │   │
│  │ return users;                                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  [Run Query]      [Format Code]      [Save to Snippets]     │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│ Results (12.4ms):                                           │
│ ┌───────────────────────────────────────────────────────┐  │
│ │ id │ name  │ email          │ status │ createdAt       │  │
│ ├────┼───────┼────────────────┼────────┼─────────────────┤  │
│ │ 1  │ Alice │ alice@ex.com   │ active │ 2 hours ago     │  │
│ │ 2  │ Bob   │ bob@ex.com     │ active │ 5 hours ago     │  │
│ └───────────────────────────────────────────────────────┘  │
│                                                             │
│  Cache: Miss (first run)                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Dependencies tracked:                               │   │
│  │ • users table (all rows matching filter)            │   │
│  │                                                     │   │
│  │ Subscription would update on:                       │   │
│  │ • New user with status="active"                     │   │
│  │ • User status changed to/from "active"              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Data Model

```rust
pub struct CustomQueryPage {
    pub editor_content: String,
    pub query_history: Vec<QueryRun>,
    pub saved_snippets: Vec<SavedQuerySnippet>,
    pub current_result: Option<QueryResult>,
    pub execution_time: Option<Duration>,
    pub cache_status: Option<CacheStatus>,
}

pub struct QueryRun {
    pub id: String,
    pub timestamp: DateTime<Utc>,
    pub code: String,
    pub result_summary: String,  // e.g., "42 rows"
    pub execution_time_ms: u64,
}

pub struct SavedQuerySnippet {
    pub id: String,
    pub name: String,
    pub code: String,
    pub created_at: DateTime<Utc>,
}

pub struct CacheStatus {
    pub hit: bool,
    pub dependencies: Vec<String>,  // Tables/indexes this query depends on
    pub estimated_subscriptions: Vec<String>,  // What would trigger updates
}
```

### API Endpoints

```rust
// POST /api/v1/admin/queries/run
pub struct RunQueryRequest {
    pub code: String,  // JavaScript/TypeScript using SDK
    pub as_user: Option<UserIdentity>,  // Simulate user
}

// GET/POST /api/v1/admin/queries/snippets
pub struct SavedSnippetRequest {
    pub name: String,
    pub code: String,
}
```

### Requirements

- REQ-QUERY-1: Monaco editor with TypeScript/JavaScript support
- REQ-QUERY-2: Auto-completion for SDK methods
- REQ-QUERY-3: Show execution time and cache status
- REQ-QUERY-4: Display tracked dependencies
- REQ-QUERY-5: Save reusable snippets
- REQ-QUERY-6: Query history with re-run capability
- REQ-QUERY-7: "Act as user" for testing auth rules

---

## 4. Insights Breakdown (MEDIUM PRIORITY)

### Overview
Detailed analysis when clicking on a health insight.

### UI Design

```
┌─────────────────────────────────────────────────────────────┐
│ Insight: High Document Reads                                │
│ Function: getRecentOrders                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ISSUE DESCRIPTION                                          │
│  ─────────────────────────────────────────────────────────  │
│  This function reads an average of 12,450 documents per     │
│  invocation, exceeding the recommended limit of 1,000.      │
│                                                             │
│  IMPACT                                                     │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Chart: Document reads over time                     │   │
│  │                                                     │   │
│  │ 15k ┤                                    ╭─╮        │   │
│  │ 10k ┤        ╭──────────────╮───────────╯ ╰───      │   │
│  │  5k ┤────────╯                              Threshold│   │
│  │     └────┬────┬────┬────┬────┬────┬────            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  AFFECTED INVOCATIONS                                       │
│  ┌───────────────────────────────────────────────────────┐ │
│  │ Time           │ Args               │ Docs Read │ User│ │
│  ├────────────────────────────────────────────────────────│ │
│  │ 14:32:01 UTC   │ {"limit": 100}     │ 12,450    │ #123│ │
│  │ 14:28:15 UTC   │ {"limit": 100}     │ 12,450    │ #456│ │
│  └───────────────────────────────────────────────────────┘ │
│                                                             │
│  RECOMMENDATION                                             │
│  1. Add pagination with cursor-based navigation             │
│  2. Filter by date range before fetching                    │
│  3. Consider using an index on `createdAt`                  │
│                                                             │
│  [View Function Source]  [See Documentation]                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Data Model

```rust
pub struct InsightBreakdown {
    pub insight: HealthInsight,
    pub affected_invocations: Vec<InvocationDetail>,
    pub impact_chart: Vec<MetricPoint>,
    pub suggested_fixes: Vec<SuggestedFix>,
}

pub struct InvocationDetail {
    pub timestamp: DateTime<Utc>,
    pub request_id: String,
    pub args: serde_json::Value,
    pub metrics: InvocationMetrics,
    pub user_id: Option<String>,
}

pub struct InvocationMetrics {
    pub documents_read: u64,
    pub bytes_read: u64,
    pub execution_time_ms: u64,
}

pub struct SuggestedFix {
    pub title: String,
    pub description: String,
    pub code_example: String,
    pub estimated_impact: String,
}
```

---

## 5. Scheduler Overdue Alerts (LOW PRIORITY)

### Overview
Visual indicators when scheduled jobs are falling behind.

### UI Design

```
┌─────────────────────────────────────────────────────────────┐
│ Scheduler Status                                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ⚠️  Overdue by 4 minutes                                   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Chart: Scheduler lag over time                      │   │
│  │                                                     │   │
│  │  5m ┤                              ╭── Warning     │   │
│  │  2m ┤            ╭────────╮────────╯                │   │
│  │  0m ┤────────────╯        ╰────────╮                │   │
│  │     └────┬────┬────┬────┬────┬────┬────            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Queue Depth: 47 jobs waiting                               │
│  Processing Rate: 12 jobs/min                               │
│  Estimated Catch-up: 6 minutes                              │
│                                                             │
│  [Scale Workers]  [View Queue]                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Integration with Existing Specs

### Phase 2 Additions

Add these sections to `phase-2-operations.md`:

```rust
### 2.6 Health Insights

Automated issue detection with recommendations.

#### Features
- Real-time insight generation
- Severity-based alerting
- Detailed breakdown views
- Resolution tracking

#### Components
- `InsightsSummary` - Dashboard card showing active insights
- `InsightsPage` - Full insights list with filtering
- `InsightBreakdown` - Detailed analysis view
- `RecommendationPanel` - Suggested fixes

### 2.7 Function Cache Analytics

Per-function cache performance metrics.

#### Features
- Cache hit rate visualization
- Top cache keys analysis
- Cache size monitoring
- Cross-function comparison

#### Components
- `CacheMetricsCard` - Summary widget
- `CacheHitRateChart` - Time-series visualization
- `TopCacheKeysTable` - Most used keys
- `FunctionCacheComparison` - Compare multiple functions
```

### Phase 1 Additions

Add to `phase-1-mvp.md`:

```rust
### 1.7 Quick Query (Optional Enhancement)

If time permits, add a simplified query runner:

- Single text area for SDK code
- Run button
- Results display
- No history/snippets (Phase 2 feature)
```

---

## API Additions Summary

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/admin/v1/insights` | GET | List health insights |
| `/admin/v1/insights/{id}/dismiss` | POST | Dismiss insight |
| `/admin/v1/insights/{id}/resolve` | POST | Mark as resolved |
| `/admin/v1/functions/{name}/cache` | GET | Cache metrics |
| `/admin/v1/queries/run` | POST | Run custom query |
| `/admin/v1/queries/snippets` | GET/POST | Manage snippets |

---

## Why These Features Matter

1. **Health Insights** - Demonstrates Orbit's intelligent monitoring beyond basic metrics
2. **Cache Metrics** - **Critical** since deterministic caching is a core Orbit differentiator
3. **Custom Query Runner** - Provides power user features without exposing SQL
4. **Insights Breakdown** - Reduces debugging time from hours to minutes
5. **Scheduler Alerts** - Proactive operations management

These additions would make Orbit's dashboard **superior to both Convex and Supabase** while maintaining the SQL-free abstraction.
