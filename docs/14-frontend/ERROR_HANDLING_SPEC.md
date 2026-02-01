# Error Handling & Resilience Specification

**Status:** Recommended Addition  
**Priority:** Critical  
**Phase:** MVP (Phase 1)

---

## Overview

Comprehensive error handling strategy for the Orbit Admin Dashboard.

---

## 1. Error Types & Handling Strategies

### 1.1 Network Errors

```rust
pub enum NetworkError {
    ConnectionLost,
    Timeout { operation: String, duration_ms: u64 },
    ServerError { status: u16, message: String },
    RateLimited { retry_after: Duration },
}

pub struct NetworkErrorHandling {
    pub retry_strategy: RetryStrategy,
    pub offline_queue: OfflineQueueConfig,
    pub user_notification: NotificationStrategy,
}

pub struct RetryStrategy {
    pub max_attempts: usize,      // 3
    pub base_delay_ms: u64,       // 1000
    pub max_delay_ms: u64,        // 10000
    pub backoff_multiplier: f64,  // 2.0 (exponential)
    pub retryable_statuses: Vec<u16>,  // [408, 429, 500, 502, 503, 504]
}
```

**UI Behavior:**
```
┌─────────────────────────────────────────┐
│ ⚠️ Connection Lost                      │
├─────────────────────────────────────────┤
│                                         │
│  Unable to connect to server.           │
│  Retrying in 3s... (Attempt 2/3)       │
│                                         │
│  [Retry Now]  [Work Offline]           │
│                                         │
└─────────────────────────────────────────┘
```

**Requirements:**
- REQ-NET-1: Automatic retry with exponential backoff
- REQ-NET-2: Show retry countdown with cancel option
- REQ-NET-3: Queue mutations while offline
- REQ-NET-4: Sync queue when connection restored
- REQ-NET-5: Visual indicator for offline mode

---

### 1.2 Concurrent Edit Conflicts

```rust
pub struct ConflictResolution {
    pub original: Row,
    pub local_changes: Row,
    pub server_version: Row,
    pub resolution: ResolutionStrategy,
}

pub enum ResolutionStrategy {
    UseLocal,      // Overwrite server
    UseServer,     // Discard local
    Merge,         // Automatic merge
    Manual,        // Show diff and ask user
}
```

**Conflict Resolution UI:**
```
┌─────────────────────────────────────────────────────────────┐
│ ⚠️ Edit Conflict - User #123                      [Resolve] │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  This record was modified by another user while you         │
│  were editing. Please review the changes below.             │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Field       │ Your Change    │ Server Version       │   │
│  ├─────────────────────────────────────────────────────────│
│  │ status      │ → "active"     │ "inactive"           │   │
│  │ last_login  │ → "2024-01-15" │ "2024-01-14"         │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  [Keep My Changes]  [Use Server Version]  [Edit Merge...]  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Requirements:**
- REQ-CONFLICT-1: Detect conflicts on save (ETag/version check)
- REQ-CONFLICT-2: Show diff view highlighting changes
- REQ-CONFLICT-3: Allow user to choose resolution strategy
- REQ-CONFLICT-4: Preserve user's changes in local storage until resolved
- REQ-CONFLICT-5: Auto-merge non-conflicting field changes

---

### 1.3 Validation Errors

```rust
pub struct ValidationError {
    pub field: String,
    pub error_type: ValidationErrorType,
    pub message: String,
    pub suggestions: Vec<String>,
}

pub enum ValidationErrorType {
    Required,
    TypeMismatch { expected: DataType, got: String },
    RangeError { min: Option<Value>, max: Option<Value> },
    PatternError { regex: String },
    UniqueViolation,
    ForeignKeyViolation { referenced_table: String },
}
```

**Validation UI:**
```
┌─────────────────────────────────────────┐
│ New User                        [Save] │
├─────────────────────────────────────────┤
│                                         │
│ Email *                                │
│ ┌─────────────────────────────────────┐ │
│ │ alice@invalid                       │ │
│ └─────────────────────────────────────┘ │
│ ⚠️ Please enter a valid email address   │
│                                         │
│ Age                                     │
│ ┌─────────────────────────────────────┐ │
│ │ 150                                 │ │
│ └─────────────────────────────────────┘ │
│ ⚠️ Must be between 0 and 120            │
│                                         │
└─────────────────────────────────────────┘
```

**Requirements:**
- REQ-VALIDATE-1: Real-time validation on blur
- REQ-VALIDATE-2: Field-level error messages
- REQ-VALIDATE-3: Prevent form submission with errors
- REQ-VALIDATE-4: Suggestions for correction
- REQ-VALIDATE-5: Summary of all errors at form top

---

### 1.4 System Errors

```rust
pub enum SystemError {
    ComponentCrash { component: String, error: String },
    OutOfMemory,
    StorageQuotaExceeded,
    Unknown { message: String },
}
```

**Error Boundary UI:**
```
┌─────────────────────────────────────────┐
│ ⚠️ Something Went Wrong                 │
├─────────────────────────────────────────┤
│                                         │
│  The Data Browser encountered an error. │
│                                         │
│  Error: Cannot read property 'map' of   │
│  undefined                              │
│                                         │
│  [🔄 Reload Component]  [🏠 Go Home]     │
│                                         │
│  If this persists, please report the    │
│  issue with error ID: #a1b2c3d4         │
│                                         │
└─────────────────────────────────────────┘
```

**Requirements:**
- REQ-SYS-1: Error boundaries catch component crashes
- REQ-SYS-2: Show user-friendly error message
- REQ-SYS-3: Generate error ID for support
- REQ-SYS-4: Option to reload or navigate away
- REQ-SYS-5: Auto-report to error tracking (Sentry)

---

## 2. Components

### 2.1 ErrorBoundary

```rust
pub struct ErrorBoundaryProps {
    pub fallback: HtmlElement,           // Custom error UI
    pub on_error: Callback<ErrorInfo>,   // Report to analytics
    pub reset_on_change: Vec<Signal>,    // Props that trigger reset
}

pub struct ErrorInfo {
    pub error: String,
    pub component_stack: String,
    pub timestamp: DateTime<Utc>,
    pub user_agent: String,
    pub url: String,
}
```

**Usage:**
```rust
<ErrorBoundary fallback=|| view! { <ErrorFallback/> }>
    <DataBrowser/>
</ErrorBoundary>
```

---

### 2.2 RetryButton

```rust
pub struct RetryButtonProps {
    pub operation: Box<dyn Fn() -> Future<Output = Result<T, E>>>,
    pub retry_config: RetryStrategy,
    pub on_success: Callback<T>,
    pub on_failure: Callback<E>,
}
```

**Behavior:**
- Shows countdown timer
- Allows manual retry
- Exponential backoff
- Max attempts before giving up

---

### 2.3 OfflineIndicator

```rust
pub struct OfflineIndicatorProps {
    pub connection_status: Signal<ConnectionStatus>,
    pub pending_changes: Signal<usize>,
    pub show_sync_button: bool,
}

pub enum ConnectionStatus {
    Online,
    Offline { since: DateTime<Utc> },
    Reconnecting { attempt: usize },
}
```

**UI States:**

**Online:**
```
┌──────────────┐
│ 🟢 Connected │
└──────────────┘
```

**Offline with pending:**
```
┌──────────────────────────────┐
│ 🟡 Offline - 5 changes queued │
│ [Sync Now]                    │
└──────────────────────────────┘
```

---

### 2.4 Toast Notifications

```rust
pub struct ToastConfig {
    pub toast_type: ToastType,
    pub title: String,
    pub message: String,
    pub duration: Option<Duration>,  // None = persistent
    pub actions: Vec<ToastAction>,
}

pub enum ToastType {
    Success,
    Error,
    Warning,
    Info,
    Loading,
}
```

**Examples:**
```
┌─────────────────────────────────────────┐
│ ✅ User created successfully             │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ ⚠️ 3 rows failed to import              │
│ [View Errors]              [Dismiss]    │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ ⏳ Saving changes...                     │
│ ████████████░░░░░░ 60%                 │
└─────────────────────────────────────────┘
```

---

## 3. Offline Support

### 3.1 Mutation Queue

```rust
pub struct MutationQueue {
    pub pending: Vec<QueuedMutation>,
    pub processing: bool,
    pub last_sync: Option<DateTime<Utc>>,
}

pub struct QueuedMutation {
    pub id: String,
    pub operation: MutationType,
    pub table: String,
    pub data: Value,
    pub timestamp: DateTime<Utc>,
    pub retry_count: usize,
}
```

**Queue UI:**
```
┌─────────────────────────────────────────┐
│ Pending Changes                    [5]  │
├─────────────────────────────────────────┤
│                                         │
│ ⏳ Create user "Alice"                   │
│ ⏳ Update users #123 status              │
│ ⏳ Delete orders #456, #457              │
│                                         │
│ [Sync All]  [Clear Queue]              │
│                                         │
└─────────────────────────────────────────┘
```

**Requirements:**
- REQ-OFFLINE-1: Queue mutations when offline
- REQ-OFFLINE-2: Persist queue to localStorage
- REQ-OFFLINE-3: Process queue on reconnect
- REQ-OFFLINE-4: Show conflict dialog if items changed
- REQ-OFFLINE-5: Allow manual queue management

---

## 4. API Error Responses

### Standard Error Format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "One or more fields failed validation",
    "request_id": "req_abc123",
    "timestamp": "2024-01-15T14:32:01Z",
    "details": {
      "fields": [
        {
          "field": "email",
          "error": "INVALID_FORMAT",
          "message": "Please enter a valid email address"
        }
      ]
    },
    "suggestions": [
      "Check the email format",
      "Ensure all required fields are filled"
    ]
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `VALIDATION_ERROR` | 400 | Input validation failed |
| `AUTHENTICATION_ERROR` | 401 | Not authenticated |
| `AUTHORIZATION_ERROR` | 403 | Not authorized |
| `NOT_FOUND` | 404 | Resource not found |
| `CONFLICT` | 409 | Concurrent modification |
| `RATE_LIMITED` | 429 | Too many requests |
| `SERVER_ERROR` | 500 | Internal server error |
| `SERVICE_UNAVAILABLE` | 503 | Maintenance mode |

---

## 5. Testing Error Scenarios

### E2E Test Cases

```rust
// Test: Network failure recovery
async fn test_network_failure_recovery() {
    // 1. Load data browser
    // 2. Disconnect network
    // 3. Attempt edit
    // 4. Verify offline indicator shows
    // 5. Verify change queued
    // 6. Reconnect network
    // 7. Verify sync happens
    // 8. Verify data updated
}

// Test: Concurrent edit conflict
async fn test_concurrent_edit_conflict() {
    // 1. Open same record in two tabs
    // 2. Edit in tab 1, save
    // 3. Edit in tab 2, save
    // 4. Verify conflict dialog appears
    // 5. Choose resolution
    // 6. Verify correct outcome
}
```

---

## 6. Implementation Checklist

- [ ] ErrorBoundary component for crash recovery
- [ ] RetryButton with exponential backoff
- [ ] OfflineIndicator with queue status
- [ ] Toast notification system
- [ ] Conflict resolution modal
- [ ] Validation error display
- [ ] Mutation queue with localStorage
- [ ] Auto-sync on reconnect
- [ ] Error reporting to Sentry
- [ ] Loading states for all async operations
