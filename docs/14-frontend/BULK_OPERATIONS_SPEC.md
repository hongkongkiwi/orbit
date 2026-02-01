# Bulk Operations Specification

**Status:** Recommended Addition  
**Priority:** High  
**Phase:** MVP (Phase 1)

---

## Overview

Comprehensive bulk operations for efficient data management at scale.

---

## 1. Selection Modes

### 1.1 Selection Types

```rust
pub enum SelectionMode {
    None,           // No selection
    Single,         // One row at a time
    Multiple,       // Checkbox selection
    Range,          // Shift-click range
    All,            // Select all
}

pub struct SelectionState {
    pub selected_ids: HashSet<RowId>,
    pub selection_mode: SelectionMode,
    pub last_selected: Option<RowId>,  // For range selection
    pub total_count: usize,
    pub all_pages_selected: bool,      // "Select all across all pages"
}
```

### 1.2 Selection UI

**Header Checkbox States:**
```
┌─────────────────────────────────────────┐
│ [ ] ID │ Name  │ Status      │ Created  │  ← Unchecked (none selected)
├────────┼───────┼─────────────┼──────────┤

│ [✓] ID │ Name  │ Status      │ Created  │  ← Checked (all on page selected)
├────────┼───────┼─────────────┼──────────┤

│ [-] ID │ Name  │ Status      │ Created  │  ← Indeterminate (some selected)
├────────┼───────┼─────────────┼──────────┤
```

**Selection Bar:**
```
┌─────────────────────────────────────────────────────────────┐
│  15 of 234 selected  [Select all 234]              [✕]     │
│  [Delete] [Export] [Update Status ▼] [More Actions ▼]      │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Bulk Actions

### 2.1 Action Types

```rust
pub enum BulkAction {
    // Data modification
    Delete,
    Update { field: String, value: Value },
    Duplicate,
    Archive,
    
    // Data export
    Export { format: ExportFormat },
    
    // Batch operations
    RunFunction { function_name: String, args: Value },
    SendNotification { template: String },
}

pub struct BulkActionConfig {
    pub action: BulkAction,
    pub confirmation_required: bool,
    pub confirmation_message: String,
    pub affected_count: usize,
    pub estimated_duration: Option<Duration>,
}
```

### 2.2 Action Confirmation

**Simple Confirmation (Delete):**
```
┌─────────────────────────────────────────┐
│ Delete 15 users?                 [✕]   │
├─────────────────────────────────────────┤
│                                         │
│  This action cannot be undone.          │
│                                         │
│  Type "DELETE" to confirm:              │
│  ┌─────────────────────────────────┐    │
│  │                                 │    │
│  └─────────────────────────────────┘    │
│                                         │
│        [Cancel]  [Delete - Disabled]    │
│                                         │
└─────────────────────────────────────────┘
```

**Complex Confirmation (Update):**
```
┌─────────────────────────────────────────┐
│ Update 15 users                  [✕]   │
├─────────────────────────────────────────┤
│                                         │
│  Field to update:                       │
│  ┌─────────────────────────────────┐    │
│  │ Status ▼                        │    │
│  └─────────────────────────────────┘    │
│                                         │
│  New value:                             │
│  ┌─────────────────────────────────┐    │
│  │ Active ▼                        │    │
│  └─────────────────────────────────┘    │
│                                         │
│  Preview:                               │
│  ┌─────────────────────────────────┐    │
│  │ • Alice: inactive → active      │    │
│  │ • Bob: pending → active         │    │
│  └─────────────────────────────────┘    │
│                                         │
│        [Cancel]      [Update 15]        │
│                                         │
└─────────────────────────────────────────┘
```

---

## 3. Progress Tracking

### 3.1 Progress Modal

```rust
pub struct BulkProgress {
    pub operation_id: String,
    pub operation_name: String,
    pub total_items: usize,
    pub processed_items: usize,
    pub failed_items: usize,
    pub current_item: Option<String>,
    pub estimated_time_remaining: Option<Duration>,
    pub can_cancel: bool,
    pub status: OperationStatus,
}

pub enum OperationStatus {
    Pending,
    Running,
    Cancelling,
    Completed,
    Failed,
    Cancelled,
}
```

**Progress UI:**
```
┌─────────────────────────────────────────┐
│ Deleting users...                [✕]   │
├─────────────────────────────────────────┤
│                                         │
│  ┌─────────────────────────────────┐    │
│  │ ████████████████████░░░░░░ 67% │    │
│  └─────────────────────────────────┘    │
│                                         │
│  Processing: 100 of 150                │
│  Failed: 3                               │
│  Est. time remaining: 12s               │
│                                         │
│  Currently processing: alice@ex.com     │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │ ⚠️ Cannot delete user with     │    │
│  │    active subscriptions        │    │
│  │    (bob@example.com)           │    │
│  └─────────────────────────────────┘    │
│                                         │
│         [Cancel Operation]              │
│                                         │
└─────────────────────────────────────────┘
```

### 3.2 Completion Summary

```
┌─────────────────────────────────────────┐
│ Operation Complete               [✕]   │
├─────────────────────────────────────────┤
│                                         │
│  ✅ Successfully deleted: 147 users     │
│  ⚠️  Failed: 3 users                    │
│                                         │
│  Failures:                              │
│  ┌─────────────────────────────────┐    │
│  │ • bob@example.com              │    │
│  │   Error: Has active subscription│    │
│  │                                │    │
│  │ • charlie@example.com          │    │
│  │   Error: User not found         │    │
│  │                                │    │
│  │ • dave@example.com             │    │
│  │   Error: Permission denied      │    │
│  └─────────────────────────────────┘    │
│                                         │
│  [Export Failures]  [Retry 3]  [Done]   │
│                                         │
└─────────────────────────────────────────┘
```

---

## 4. Smart Selection Features

### 4.1 Select All Across Pages

```
All 234 users selected across 5 pages
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  50 rows shown on this page                    [✕ Clear]   │
│                                                             │
│  [Select all 234 users across all pages]                   │
│                                                             │
│  Actions will apply to all 234 selected users.             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Select by Query

```rust
pub struct SmartSelection {
    pub selection_type: SmartSelectionType,
}

pub enum SmartSelectionType {
    All,
    None,
    Invert,           // Flip selection
    ByQuery {        // Select by filter
        filter: Filter,
    },
    ByPattern {      // Select matching pattern
        field: String,
        pattern: String,
    },
}
```

**UI:**
```
Select users by:
┌─────────────────────────────────────────┐
│ ○ All users                             │
│ ○ None                                  │
│ ○ Invert selection                      │
│ ● By filter                             │
│   ┌─────────────────────────────────┐   │
│   │ Status = "inactive"             │   │
│   └─────────────────────────────────┘   │
│ ○ By pattern                            │
│   ┌─────────────────────────────────┐   │
│   │ Email contains "@example.com"   │   │
│   └─────────────────────────────────┘   │
│                                         │
│      [Cancel]     [Select 23 users]     │
└─────────────────────────────────────────┘
```

---

## 5. Batch Update

### 5.1 Field-Level Updates

```rust
pub struct BatchUpdate {
    pub target_field: String,
    pub update_type: UpdateType,
    pub affected_rows: usize,
}

pub enum UpdateType {
    SetValue(Value),           // Set to specific value
    Clear,                      // Set to null
    Increment { amount: f64 }, // For numbers
    AppendText { text: String, position: TextPosition },
    PrependText { text: String },
    ReplacePattern { pattern: String, replacement: String },
    CopyFromField { source_field: String },
}
```

**UI:**
```
Update 15 selected users
┌─────────────────────────────────────────┐
│                                         │
│  Target field:                          │
│  ┌─────────────────────────────────┐    │
│  │ Notes ▼                         │    │
│  └─────────────────────────────────┘    │
│                                         │
│  Update type:                           │
│  ┌─────────────────────────────────┐    │
│  │ Append text ▼                   │    │
│  └─────────────────────────────────┘    │
│                                         │
│  Text to append:                        │
│  ┌─────────────────────────────────┐    │
│  │ [VIP Customer]                  │    │
│  └─────────────────────────────────┘    │
│                                         │
│  Position:                              │
│  ○ Beginning of field                   │
│  ● End of field                         │
│                                         │
│  Preview:                               │
│  ┌─────────────────────────────────┐    │
│  │ • Alice: "" → "[VIP Customer]" │    │
│  │ • Bob: "Good client" →         │    │
│  │   "Good client [VIP Customer]" │    │
│  └─────────────────────────────────┘    │
│                                         │
│        [Cancel]     [Update 15]         │
│                                         │
└─────────────────────────────────────────┘
```

---

## 6. Export Operations

### 6.1 Export Configuration

```rust
pub struct ExportConfig {
    pub scope: ExportScope,
    pub format: ExportFormat,
    pub options: ExportOptions,
}

pub enum ExportScope {
    Selected,       // Only selected rows
    Filtered,       // All filtered results
    All,            // Entire table
}

pub struct ExportOptions {
    pub include_headers: bool,
    pub include_metadata: bool,  // IDs, timestamps
    pub column_selection: ColumnSelection,
    pub file_name: Option<String>,
}
```

**Export UI:**
```
Export 150 users
┌─────────────────────────────────────────┐
│                                         │
│  What to export:                        │
│  ○ Selected (15 users)                  │
│  ● Filtered (150 users)                 │
│  ○ All (2,340 users)                    │
│                                         │
│  Format:                                │
│  ┌─────────────────────────────────┐    │
│  │ CSV ▼                           │    │
│  └─────────────────────────────────┘    │
│                                         │
│  CSV Options:                           │
│  ☑ Include headers                      │
│  ☑ Include metadata (IDs, timestamps)   │
│  ☐ Only selected columns                │
│                                         │
│  Delimiter: [Comma ▼]                   │
│                                         │
│  File name:                             │
│  ┌─────────────────────────────────┐    │
│  │ users_export_2024-01-15.csv     │    │
│  └─────────────────────────────────┘    │
│                                         │
│  Estimated size: 45 KB                  │
│                                         │
│        [Cancel]     [Export]            │
│                                         │
└─────────────────────────────────────────┘
```

---

## 7. API Endpoints

### 7.1 Bulk Operation Endpoints

```rust
// POST /api/v1/admin/bulk/delete
pub struct BulkDeleteRequest {
    pub ids: Vec<RowId>,
    pub confirm_text: Option<String>,  // For large deletions
}

pub struct BulkDeleteResponse {
    pub operation_id: String,
    pub deleted_count: usize,
    pub failed: Vec<FailedOperation>,
}

// POST /api/v1/admin/bulk/update
pub struct BulkUpdateRequest {
    pub ids: Vec<RowId>,
    pub updates: Vec<FieldUpdate>,
}

pub struct FieldUpdate {
    pub field: String,
    pub update_type: UpdateType,
}

// POST /api/v1/admin/bulk/export
pub struct BulkExportRequest {
    pub scope: ExportScope,
    pub format: ExportFormat,
    pub options: ExportOptions,
}

pub struct BulkExportResponse {
    pub operation_id: String,
    pub download_url: String,
    pub expires_at: DateTime<Utc>,
}

// GET /api/v1/admin/bulk/operations/{id}
pub struct OperationStatusResponse {
    pub operation_id: String,
    pub status: OperationStatus,
    pub progress: BulkProgress,
    pub result: Option<OperationResult>,
}
```

---

## 8. Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Cmd/Ctrl + A` | Select all (on current page) |
| `Cmd/Ctrl + Shift + A` | Select all across all pages |
| `Cmd/Ctrl + Click` | Toggle selection |
| `Shift + Click` | Range selection |
| `Escape` | Clear selection |
| `Delete` | Delete selected |
| `Cmd/Ctrl + E` | Export selected |

---

## 9. Implementation Checklist

- [ ] Checkbox column in data grid
- [ ] Header checkbox with indeterminate state
- [ ] Selection bar with action buttons
- [ ] "Select all across pages" option
- [ ] Bulk action confirmation modals
- [ ] Progress modal with cancel
- [ ] Completion summary with failures
- [ ] Retry failed operations
- [ ] Export failures report
- [ ] Smart selection (by query/pattern)
- [ ] Batch update with preview
- [ ] Background export for large datasets
