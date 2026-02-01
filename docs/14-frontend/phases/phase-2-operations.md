# Phase 2: Operations - Advanced Management

**Status:** Specification Phase  
**Target:** v0.2 Release  
**Theme:** "Production Operations"

## Overview

Phase 2 expands the dashboard with operational features needed for production deployments: schema management, function deployment, file storage, monitoring, and background job management.

## Goals

- Enable visual schema design and migrations
- Provide function deployment and testing capabilities
- Support file storage management
- Deliver observability tools (logs, metrics)
- Enable background job monitoring and scheduling

## Success Criteria

- [ ] Schema can be modified visually with migration generation
- [ ] Functions can be deployed and tested from the UI
- [ ] Files can be uploaded, browsed, and managed
- [ ] Real-time logs are viewable with filtering
- [ ] Metrics dashboards display system health
- [ ] Scheduled jobs can be created and monitored

---

## New Features

### 2.1 Schema Designer (Visual)

#### Entity Relationship Diagram
- Visual canvas showing tables as nodes
- Relationships drawn as connecting lines
- Zoom and pan navigation
- Table repositioning (drag-drop)

```rust
pub struct SchemaDesignerPage {
    tables: Vec<TableNode>,
    relationships: Vec<Relationship>,
    viewport: ViewportState,
    selected_table: Option<String>,
}

pub struct TableNode {
    id: String,
    name: String,
    position: Point,
    size: Size,
    columns: Vec<ColumnDef>,
    color: String,  // For visual grouping
}

pub struct Relationship {
    from: (String, String), // (table, column)
    to: (String, String),
    relationship_type: RelationshipType, // OneToOne, OneToMany, ManyToMany
}
```

**Requirements:**
- REQ-2.1.1: Tables can be dragged to rearrange layout
- REQ-2.1.2: Relationships auto-routed with bezier curves
- REQ-2.1.3: Click table to select and show details panel
- REQ-2.1.4: Double-click table to navigate to data view
- REQ-2.1.5: Export diagram as PNG/SVG
- REQ-2.1.6: Mini-map for navigation on large schemas
- REQ-2.1.7: Different colors for different table categories

#### Table Builder Wizard

Step-by-step table creation:

1. **Basic Info**: Name, description
2. **Columns**: Add columns with types and constraints
3. **Indexes**: Define performance indexes
4. **Foreign Keys**: Set up relationships
5. **Review**: Preview SQL DDL
6. **Apply**: Execute or save as migration

```rust
pub struct TableBuilderWizard {
    step: WizardStep,
    table_draft: TableDraft,
    validation_errors: Vec<ValidationError>,
}

pub enum WizardStep {
    BasicInfo,
    Columns,
    Indexes,
    ForeignKeys,
    Review,
}
```

**Requirements:**
- REQ-2.1.8: Real-time validation at each step
- REQ-2.1.9: Can navigate back to previous steps
- REQ-2.1.10: SQL preview shown before apply
- REQ-2.1.11: Option to create as migration (don't apply yet)
- REQ-2.1.12: Templates for common patterns (audit log, soft delete)

#### Migration Manager

Track and apply schema changes:

- Migration list with status (applied/pending/failed)
- Migration details: SQL, author, timestamp
- Rollback capability
- Dry-run option
- Migration history timeline

```rust
pub struct MigrationManager {
    migrations: Vec<Migration>,
    current_version: String,
    selected_migration: Option<Migration>,
}

pub struct Migration {
    id: String,
    name: String,
    author: String,
    created_at: DateTime<Utc>,
    applied_at: Option<DateTime<Utc>>>,
    status: MigrationStatus,
    up_sql: String,
    down_sql: String,
}
```

**Requirements:**
- REQ-2.1.13: Migrations shown in chronological order
- REQ-2.1.14: Pending migrations highlighted
- REQ-2.1.15: Can preview migration SQL without applying
- REQ-2.1.16: Rollback requires confirmation with data loss warning
- REQ-2.1.17: Failed migrations show error details
- REQ-2.1.18: Auto-generate migration from schema changes

### 2.2 Function Registry

#### Function List
- List all deployed functions
- Group by: Module, Type (Query/Mutation/Action)
- Status indicators: Active, Deprecated, Error
- Quick stats: Call count, avg latency, last invoked

**Requirements:**
- REQ-2.2.1: Search/filter by name
- REQ-2.2.2: Sort by various columns
- REQ-2.2.3: Tagging system for organization
- REQ-2.2.4: Bulk operations (enable/disable)

#### Function Detail View

```
┌─────────────────────────────────────────────────────────┐
│ createUser                              [Edit] [Test]   │
│ Module: auth    Type: Mutation    Status: ✅ Active     │
├─────────────────────────────────────────────────────────┤
│ Arguments:                                              │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ name: String                                        │ │
│ │ email: String                                       │ │
│ │ role: Enum (admin|user|guest)                       │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Source Code:                              [Download]    │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ 1  pub fn createUser(ctx: Context, args: Args) {   │ │
│ │ 2      let user = ctx.db.users.create({            │ │
│ │ 3          name: args.name,                        │ │
│ │ 4          email: args.email,                      │ │
│ │ 5          role: args.role,                        │ │
│ │ 6      });                                         │ │
│ │ 7      Ok(user)                                    │ │
│ │ 8  }                                               │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Performance (last 24h):                                 │
│ Calls: 1,234  │  Avg Latency: 45ms  │  Errors: 0.1%    │
└─────────────────────────────────────────────────────────┘
```

**Requirements:**
- REQ-2.2.5: Syntax-highlighted code viewer
- REQ-2.2.6: Copy code to clipboard
- REQ-2.2.7: Download source as file
- REQ-2.2.8: Show dependencies/other functions called

#### Function Tester

Interactive testing interface:

- JSON input editor with schema validation
- "Run" button to execute
- Response viewer (formatted JSON)
- Execution time display
- Error display with stack traces
- History of test runs

```rust
pub struct FunctionTester {
    function_name: String,
    input_json: String,
    schema: JsonSchema,
    result: Option<FunctionResult>,
    test_history: Vec<TestRun>,
}

pub struct TestRun {
    timestamp: DateTime<Utc>,
    input: serde_json::Value,
    output: Result<serde_json::Value, FunctionError>,
    duration_ms: u64,
}
```

**Requirements:**
- REQ-2.2.9: Input validated against function schema before execution
- REQ-2.2.10: Prettify/compact JSON toggle
- REQ-2.2.11: Save test cases for regression testing
- REQ-2.2.12: Share test case via URL
- REQ-2.2.13: Compare results between function versions

#### Function Deployment

- Upload new function (WASM/JS bundle)
- Version management
- Rollback to previous version
- Deployment logs

**Requirements:**
- REQ-2.2.14: Drag-drop file upload
- REQ-2.2.15: Validate bundle before deploy
- REQ-2.2.16: Staged deployment option (canary)
- REQ-2.2.17: Deployment requires confirmation

### 2.3 File Storage Browser

#### Bucket Management

- List all buckets
- Create new bucket
- Bucket settings (public/private, CORS)
- Storage usage per bucket

```rust
pub struct BucketListPage {
    buckets: Vec<BucketInfo>,
    total_usage: StorageUsage,
}

pub struct BucketInfo {
    name: String,
    is_public: bool,
    file_count: u64,
    size_bytes: u64,
    created_at: DateTime<Utc>,
    cors_config: CorsConfig,
}
```

**Requirements:**
- REQ-2.3.1: Buckets can be renamed
- REQ-2.3.2: Empty buckets can be deleted
- REQ-2.3.3: Storage usage shown with human-readable format (MB, GB)
- REQ-2.3.4: Visual indicator for public vs private buckets

#### File Browser

- Tree view of folders
- File list with thumbnails (for images)
- File metadata panel
- Drag-drop upload
- Multi-select for bulk actions

```
┌─────────────────────────────────────────────────────────┐
│ uploads                              [New Folder] [↑]   │
├────────────────────┬────────────────────────────────────┤
│ 📁 avatars         │  Name        │ Size  │ Modified    │
│ 📁 documents       │ ───────────────────────────────────│
│ 📁 images          │  logo.png    │ 24 KB │ 2 hours ago │
│    screenshot.jpg  │  banner.jpg  │ 1.2 MB│ 1 day ago   │
│    data.json       │  data.json   │ 4 KB  │ 3 days ago  │
│                    │                                    │
├────────────────────┤                                    │
│ [Upload Files]     │  Selected: logo.png                │
│                    │  ┌─────────────────────────────┐   │
│                    │  │  [Image Preview]            │   │
│                    │  │                             │   │
│                    │  │  1200x800 PNG               │   │
│                    │  └─────────────────────────────┘   │
│                    │  URL: /storage/uploads/logo.png    │
│                    │  [Copy URL] [Download] [Delete]    │
└────────────────────┴────────────────────────────────────┘
```

**Requirements:**
- REQ-2.3.5: Double-click folder to navigate
- REQ-2.3.6: Breadcrumb navigation
- REQ-2.3.7: Image files show thumbnail preview
- REQ-2.3.8: Click file to show details panel
- REQ-2.3.9: Drag files from desktop to upload
- REQ-2.3.10: Upload progress indicator
- REQ-2.3.11: Bulk delete with confirmation
- REQ-2.3.12: Generate signed URLs for private files

#### Image Transformations

If Orbit supports image processing:

- On-the-fly resize parameters
- Format conversion preview
- Crop tool
- Preset management (thumbnail, medium, large)

**Requirements:**
- REQ-2.3.13: URL builder for transformations
- REQ-2.3.14: Live preview of transformations
- REQ-2.3.15: Copy transformed URL to clipboard

### 2.4 Observability

#### Log Stream

Real-time log viewer:

- Auto-scrolling tail
- Log level filtering (ERROR, WARN, INFO, DEBUG)
- Component/source filtering
- Full-text search
- Timestamp formatting
- JSON field expansion for structured logs

```rust
pub struct LogStreamPage {
    logs: Vec<LogEntry>,
    filters: LogFilters,
    is_tailing: bool,
    search_query: String,
}

pub struct LogEntry {
    timestamp: DateTime<Utc>,
    level: LogLevel,
    component: String,
    message: String,
    metadata: Option<serde_json::Value>,
    trace_id: Option<String>,
}
```

**Requirements:**
- REQ-2.4.1: New logs appear automatically (WebSocket)
- REQ-2.4.2: Pause/resume tailing
- REQ-2.4.3: Click log entry to expand metadata
- REQ-2.4.4: Color-coded log levels
- REQ-2.4.5: Search highlights matching text
- REQ-2.4.6: Filter by time range
- REQ-2.4.7: Export filtered logs to file
- REQ-2.4.8: Bookmark important log lines

#### Log Analysis

- Error rate chart
- Top error messages
- Slow query identification
- Component health summary

#### Metrics Dashboard

Pre-built dashboards:

1. **Overview**: Key metrics at a glance
2. **API Performance**: Request rates, latency percentiles
3. **Database**: Query time, connection pool, slow queries
4. **Functions**: Invocation rates, cold starts, errors
5. **Storage**: Bandwidth, storage growth
6. **Realtime**: WebSocket connections, message rates

```rust
pub struct MetricsDashboard {
    widgets: Vec<Widget>,
    time_range: TimeRange,
    auto_refresh: bool,
}

pub enum Widget {
    LineChart(LineChartConfig),
    BarChart(BarChartConfig),
    MetricCard(MetricCardConfig),
    Table(TableConfig),
}
```

**Requirements:**
- REQ-2.4.9: Time range selector (last hour/day/week/custom)
- REQ-2.4.10: Auto-refresh toggle (5s/10s/30s/off)
- REQ-2.4.11: Hover charts for exact values
- REQ-2.4.12: Zoom into time ranges
- REQ-2.4.13: Add custom dashboard
- REQ-2.4.14: Share dashboard via URL

#### Health Status

System health overview:

- Overall status indicator
- Per-component status
- Recent incidents
- Uptime percentage

```
┌─────────────────────────────────────────────────────────┐
│ System Health                                    [?]    │
├─────────────────────────────────────────────────────────┤
│                                                         │
│   ✅ All Systems Operational                            │
│                                                         │
│   Last checked: 2 seconds ago                           │
│                                                         │
├─────────────────────────────────────────────────────────┤
│ Component Status:                                       │
│ ┌─────────────┬────────┬──────────────────────────────┐ │
│ │ Database    │   ✅   │ 99.99% uptime (30 days)      │ │
│ │ API Gateway │   ✅   │ 99.95% uptime (30 days)      │ │
│ │ Runtime     │   ✅   │ 100% uptime (30 days)        │ │
│ │ Scheduler   │   ✅   │ 100% uptime (30 days)        │ │
│ │ Storage     │   ✅   │ 99.99% uptime (30 days)      │ │
│ └─────────────┴────────┴──────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Recent Incidents:                                       │
│ • 2024-01-15 03:42 UTC - Database latency spike (resolved)│
└─────────────────────────────────────────────────────────┘
```

### 2.5 Scheduler & Jobs

#### Job Dashboard

Overview of background processing:

- Queue depths
- Recent executions
- Failed jobs
- Schedule overview

#### Cron Job Management

Visual cron builder:

```
┌─────────────────────────────────────────────────────────┐
│ Create Cron Job                                         │
├─────────────────────────────────────────────────────────┤
│ Name: [Daily Cleanup                    ]               │
│ Function: [cleanupOldLogs ▼]                            │
│                                                         │
│ Schedule:                                               │
│ ┌─────────────────────────────────────────────────────┐ │
│ │  Minute    Hour    Day    Month    Weekday          │ │
│ │  [0]       [3]      [*]     [*]      [*]            │ │
│ │   ▼         ▼        ▼       ▼        ▼             │ │
│ └─────────────────────────────────────────────────────┘ │
│                                                         │
│ ┌─────────────────────────────────────────────────────┐ │
│ │  Presets:                                           │ │
│ │  ○ Every minute    ○ Hourly    ● Daily at 3:00 AM │ │
│ │  ○ Weekly          ○ Monthly   ○ Custom           │ │
│ └─────────────────────────────────────────────────────┘ │ │
│                                                         │
│ Next runs:                                              │
│ • 2024-01-16 03:00:00 UTC                               │
│ • 2024-01-17 03:00:00 UTC                               │
│ • 2024-01-18 03:00:00 UTC                               │
│                                                         │
│ [Cancel]                              [Create Job]      │
└─────────────────────────────────────────────────────────┘
```

**Requirements:**
- REQ-2.5.1: Visual cron expression builder
- REQ-2.5.2: Human-readable schedule description
- REQ-2.5.3: Preview next 5 execution times
- REQ-2.5.4: Enable/disable without deleting
- REQ-2.5.5: Input parameters for function arguments

#### Job Execution History

- List of past executions
- Status: Pending, Running, Success, Failed
- Execution time
- Output/logs
- Retry failed jobs

**Requirements:**
- REQ-2.5.6: Filter by status
- REQ-2.5.7: Click job to see details
- REQ-2.5.8: Failed jobs show error details
- REQ-2.5.9: Retry with same parameters
- REQ-2.5.10: Bulk retry failed jobs

---

## Technical Additions

### New Dependencies

```toml
[dependencies]
# Phase 2 additions
leptos_chart = "0.1"      # Chart components
monaco-editor = "0.1"     # Code editor (if not in Phase 1)
chrono-tz = "0.9"         # Timezone support
humansize = "2.1"         # Human-readable file sizes
```

### New Pages

```
pages/
├── schema/
│   ├── designer.rs       # Visual schema designer
│   ├── table_builder.rs  # Create table wizard
│   └── migrations.rs     # Migration manager
├── functions/
│   ├── list.rs           # Function registry
│   ├── detail.rs         # Function detail
│   └── tester.rs         # Function testing
├── storage/
│   ├── buckets.rs        # Bucket management
│   └── browser.rs        # File browser
├── observability/
│   ├── logs.rs           # Log stream
│   ├── metrics.rs        # Metrics dashboard
│   └── health.rs         # Health status
└── scheduler/
    ├── dashboard.rs      # Jobs overview
    ├── cron.rs           # Cron management
    └── history.rs        # Execution history
```

### WebSocket Integration

For real-time features:

```rust
// Real-time updates
pub struct WebSocketClient {
    connection: WebSocket,
    subscriptions: Vec<Subscription>,
}

impl WebSocketClient {
    pub fn subscribe_logs(&mut self, filters: LogFilters) -> Subscription;
    pub fn subscribe_metrics(&mut self) -> Subscription;
    pub fn subscribe_job_status(&mut self) -> Subscription;
}
```

---

## Timeline Estimate

| Task | Duration | Dependencies |
|------|----------|--------------|
| Schema Designer | 5 days | Data Grid from Phase 1 |
| Migration Manager | 3 days | Schema Designer |
| Function Registry | 3 days | - |
| Function Tester | 2 days | Function Registry |
| File Browser | 3 days | - |
| Log Stream | 3 days | WebSocket setup |
| Metrics Dashboard | 4 days | Chart library |
| Scheduler | 3 days | - |
| Integration + Testing | 4 days | All above |
| **Total** | **~4-5 weeks** | - |

---

## Success Metrics

- Schema changes can be made 3x faster than writing SQL
- Function testing time reduced by 50%
- Log investigation time under 2 minutes for common issues
- File upload/download works for files up to 100MB
- Cron jobs can be created without understanding cron syntax
