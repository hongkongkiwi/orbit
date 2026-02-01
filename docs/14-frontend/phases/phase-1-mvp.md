# Phase 1: MVP - Core Data Management

**Status:** Specification Phase  
**Target:** v0.1 Release  
**Theme:** "Essential Data Operations"

## Overview

Phase 1 establishes the foundational admin dashboard with core data management capabilities. This phase focuses on the essential features needed to interact with the Orbit backend: viewing and editing data, running queries, and basic user management.

## Goals

- Provide a functional web interface for database operations
- Enable visual data exploration and querying (no SQL required)
- Support basic user authentication management
- Establish the component architecture and design system
- Deliver immediate value for developers using Orbit

## Success Criteria

### Core Functionality
- [ ] Developers can view and edit table data through visual interface (no SQL)
- [ ] Complex queries can be built visually with filters and sorting
- [ ] Users can be created, viewed, and managed
- [ ] Dashboard is accessible via web browser at `/admin`
- [ ] Dark mode is fully supported
- [ ] Responsive layout works on desktop and tablet

### Error Handling & Resilience
- [ ] Automatic retry with exponential backoff on network failures
- [ ] Graceful offline mode with mutation queue
- [ ] Concurrent edit conflict detection and resolution UI
- [ ] Error boundaries catch component crashes
- [ ] Toast notifications for operation status

### Accessibility (A11y)
- [ ] Full keyboard navigation without mouse
- [ ] WCAG 2.1 AA color contrast compliance
- [ ] ARIA labels on all complex components
- [ ] Screen reader announcements for dynamic content
- [ ] Focus management in modals
- [ ] Skip navigation links

### Real-Time Sync
- [ ] Visual connection status indicator
- [ ] Live update indicators on data changes
- [ ] Pending changes queue when offline
- [ ] Automatic sync on reconnection

---

## Features

### 1.1 Authentication & Access

#### Admin Login
- Simple login form for admin credentials
- JWT-based session management
- Session expiration warnings
- "Remember me" option

```rust
// Route: /admin/login
pub struct LoginPage {
    username: String,
    password: String,
    remember_me: bool,
    error_message: Option<String>,
}
```

**Requirements:**
- REQ-1.1.1: Login form validates credentials against backend
- REQ-1.1.2: JWT token stored securely (httpOnly cookie preferred)
- REQ-1.1.3: Failed login attempts show generic error (security)
- REQ-1.1.4: Session persists across page refreshes

#### Session Management
- Token refresh before expiration
- Automatic logout on 401 responses
- Concurrent session handling

### 1.2 Navigation & Layout

#### App Shell
- Fixed sidebar navigation
- Collapsible on tablet/mobile
- Header with project name and user menu

**Sidebar Sections:**
```
📊 Dashboard (home)
─────────────────
🗃️ Data Browser
🔍 Query Builder
─────────────────
👥 Users
─────────────────
⚙️ Settings
```

**Requirements:**
- REQ-1.2.1: Sidebar indicates current active section
- REQ-1.2.2: Collapsed sidebar shows icons only
- REQ-1.2.3: Mobile: sidebar becomes slide-out drawer
- REQ-1.2.4: Keyboard shortcut `Cmd/Ctrl+\` toggles sidebar
- REQ-1.2.5: No SQL-related navigation items exposed

#### Breadcrumbs
- Show navigation path: `Tables > users > Record #123`
- Clickable parent levels

### 1.3 Data Browser (Visual)

#### Table List View
- List all tables/collections in the database
- Search/filter by name
- Display row counts
- Quick access to recent tables
- Visual indicators for table type

```rust
pub struct TableListPage {
    tables: Vec<TableInfo>,
    search_query: String,
    recent_tables: Vec<String>,
}

pub struct TableInfo {
    name: String,
    row_count: u64,
    last_modified: DateTime<Utc>,
    primary_key: String,
}
```

**Requirements:**
- REQ-1.3.1: Tables sorted alphabetically by default
- REQ-1.3.2: Row counts cached and updated periodically
- REQ-1.3.3: Favorite/star tables for quick access
- REQ-1.3.4: Empty tables visually distinguished

#### Data Grid (Table Editor)
Spreadsheet-like interface for data manipulation.

**Core Features:**
- Paginated data display (default: 50 rows)
- Sortable columns (click header)
- Column resizing
- Row selection (single and multi)
- Cell inline editing (double-click to edit)
- New row creation
- Row deletion (with confirmation)

```rust
pub struct DataGridProps {
    table_name: String,
    columns: Vec<ColumnDef>,
    rows: Vec<Row>,
    pagination: PaginationState,
    sorting: Vec<SortSpec>,
    selected_rows: HashSet<RowId>,
    editing_cell: Option<CellRef>,
}

pub struct ColumnDef {
    name: String,
    data_type: DataType,
    is_nullable: bool,
    is_primary_key: bool,
    width: Option<u32>,
}
```

**Pagination Controls:**
- Page size selector: 25, 50, 100, 500
- First/Previous/Next/Last buttons
- Current page indicator
- Total row count display

**Requirements:**
- REQ-1.3.5: Data loads with server-side pagination
- REQ-1.3.6: Sorting applies on server for large tables
- REQ-1.3.7: ID column visually highlighted
- REQ-1.3.8: Reference cells show linked value preview
- REQ-1.3.9: Hover on reference cell shows tooltip with related data
- REQ-1.3.10: Nullable columns show empty cell, not "null"
- REQ-1.3.11: Nested object columns show collapsible preview
- REQ-1.3.12: Timestamp columns formatted as relative time ("2 hours ago")
- REQ-1.3.13: All operations through visual UI, no SQL exposure

#### Inline Editing
- Double-click cell to enter edit mode
- Type-appropriate input widgets:
  - Text: `<input type="text">`
  - Number: `<input type="number">`
  - Boolean: Toggle switch
  - Timestamp: Date-time picker
  - JSON: Textarea with syntax validation
- Save: `Enter` or blur
- Cancel: `Escape`
- Validation errors shown inline

**Requirements:**
- REQ-1.3.14: Changes saved immediately on blur (no batch)
- REQ-1.3.15: Failed saves show error and keep edit mode open
- REQ-1.3.16: Concurrent edit conflicts detected and reported
- REQ-1.3.17: Undo available for last edit (`Cmd/Ctrl+Z`)

#### New Row Form
- Modal form for creating records
- All fields shown with validation
- Required fields marked with asterisk
- Cancel/Save buttons

**Requirements:**
- REQ-1.3.18: Form validates before submission
- REQ-1.3.19: Successfully created row appears in grid
- REQ-1.3.20: "Create another" checkbox to stay open
- REQ-1.3.21: Default values pre-populated from schema

#### Row Deletion
- Single row: Trash icon in row actions
- Multi-row: Checkbox selection + bulk delete button
- Confirmation modal with row count

**Requirements:**
- REQ-1.3.22: Deletion requires explicit confirmation
- REQ-1.3.23: Cascade delete warnings shown
- REQ-1.3.24: Undo not available (immediate execution)
- REQ-1.3.25: Success toast notification

### 1.4 Visual Query Builder

#### Query Builder Interface
Point-and-click query construction without writing SQL:

```rust
pub struct QueryBuilderPage {
    selected_table: String,
    filters: Vec<VisualFilter>,
    sort_clauses: Vec<SortClause>,
    limit: Option<usize>,
    results: Option<QueryResult>,
    execution_time: Option<Duration>,
}

pub struct VisualFilter {
    field: String,
    operator: FilterOperator,
    value: Value,
    id: String,  // For unique identification
}

pub enum FilterOperator {
    Eq,           // equals
    Ne,           // not equals
    Gt,           // greater than
    Gte,          // greater than or equal
    Lt,           // less than
    Lte,          // less than or equal
    Contains,     // string contains
    StartsWith,   // string starts with
    EndsWith,     // string ends with
    In,           // in list
    NotIn,        // not in list
    IsNull,       // is null
    IsNotNull,    // is not null
}

pub struct SortClause {
    field: String,
    direction: SortDirection,
}

pub enum SortDirection {
    Asc,
    Desc,
}
```

**Filter UI:**
```
┌─────────────────────────────────────────────────────────┐
│ Filters:                                     [+ Filter] │
│ ┌────────────┬────────────┬───────────────────────────┐ │
│ │ Field ▼    │ Operator ▼ │ Value                     │ │
│ │ status     │ equals     │ [active              ▼]   │ │
│ │ created_at │ after      │ [2024-01-01          📅]  │ │
│ └────────────┴────────────┴───────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

**Requirements:**
- REQ-1.4.1: Filters can be added/removed dynamically
- REQ-1.4.2: Field dropdown shows all available columns
- REQ-1.4.3: Operator dropdown adapts to field type
- REQ-1.4.4: Value input validates based on field type
- REQ-1.4.5: Multiple filters combined with AND logic
- REQ-1.4.6: Filters can be reordered via drag-drop
- REQ-1.4.7: Clear all filters button available
- REQ-1.4.8: `Cmd/Ctrl+Enter` executes query
- REQ-1.4.9: Recent filter combinations suggested

#### Sorting & Pagination
- Multi-column sort support
- Sort direction toggle
- Configurable result limit

**Requirements:**
- REQ-1.4.10: Click column header to sort
- REQ-1.4.11: Multi-sort with priority (shift-click)
- REQ-1.4.12: Limit selector: 10, 25, 50, 100, 500
- REQ-1.4.13: Results export to CSV/JSON

#### Results Display
- Results shown in data grid
- Execution time displayed
- Row count shown
- Export to CSV/JSON

**Requirements:**
- REQ-1.4.14: Results limited to 1000 rows by default
- REQ-1.4.15: Large result sets show performance warning
- REQ-1.4.16: Export respects current filter/sort settings

### 1.5 User Management

#### User List
- Table view of all users
- Columns: ID, Email, Created At, Last Sign In, Provider
- Status indicators: Active, Disabled, Unverified
- Search by email

**Requirements:**
- REQ-1.5.1: Users sorted by created_at desc by default
- REQ-1.5.2: Provider icons shown (email, Google, GitHub, etc.)
- REQ-1.5.3: Status badges with color coding
- REQ-1.5.4: Pagination for large user bases

#### User Details Panel
- Side panel or modal with user info
- Metadata display
- Recent activity (last sign ins)
- Actions: Disable, Delete, Reset Password

**Requirements:**
- REQ-1.5.5: All user metadata visible
- REQ-1.5.6: Activity log shows last 10 events
- REQ-1.5.7: Danger actions require confirmation
- REQ-1.5.8: Changes reflect immediately in list

### 1.6 Settings

#### Project Settings
- Project name editing
- Timezone selection
- Theme toggle (Light/Dark/System)

**Requirements:**
- REQ-1.6.1: Settings persist to backend
- REQ-1.6.2: Theme preference saved locally
- REQ-1.6.3: Changes apply immediately

### 1.7 Error Handling & Resilience

#### Network Error Recovery
- Automatic retry with exponential backoff
- Visual retry countdown
- Offline mode detection
- Mutation queue for offline changes

```rust
pub struct RetryConfig {
    pub max_attempts: usize,      // 3
    pub base_delay_ms: u64,       // 1000
    pub max_delay_ms: u64,        // 10000
    pub backoff_multiplier: f64,  // 2.0
}

pub struct OfflineQueue {
    pub pending: Vec<QueuedMutation>,
    pub processing: bool,
    pub last_sync: Option<DateTime<Utc>>,
}
```

**UI Components:**
- `ErrorBoundary` - Catch component crashes
- `RetryButton` - Exponential backoff retry
- `OfflineIndicator` - Connection status & queue count
- `Toast` - Non-blocking notifications

**Requirements:**
- REQ-1.7.1: Automatic retry on network failures (3 attempts)
- REQ-1.7.2: Show retry countdown with cancel option
- REQ-1.7.3: Queue mutations when offline
- REQ-1.7.4: Sync queue when connection restored
- REQ-1.7.5: Visual indicator for offline mode

#### Concurrent Edit Conflicts
- Detect conflicts using ETag/version checking
- Show diff view of conflicting changes
- Allow user to choose resolution strategy
- Preserve local changes until resolved

**Conflict Resolution UI:**
- Side-by-side diff of changes
- Options: Keep My Changes / Use Server / Edit Merge
- Auto-merge non-conflicting fields

**Requirements:**
- REQ-1.7.6: Detect conflicts on save
- REQ-1.7.7: Show diff view highlighting changes
- REQ-1.7.8: Allow user to choose resolution
- REQ-1.7.9: Preserve changes in localStorage until resolved

#### Validation Errors
- Real-time validation on blur
- Field-level error messages
- Form-level error summary
- Suggestions for correction

**Requirements:**
- REQ-1.7.10: Real-time validation on field blur
- REQ-1.7.11: Field-level error messages below inputs
- REQ-1.7.12: Prevent form submission with validation errors
- REQ-1.7.13: Show error summary at form top

#### System Errors
- Error boundaries for crash recovery
- User-friendly error messages
- Error ID generation for support
- Auto-report to error tracking (Sentry)

**Requirements:**
- REQ-1.7.14: Error boundaries catch component crashes
- REQ-1.7.15: Show user-friendly error message (no stack traces)
- REQ-1.7.16: Generate error ID for support tickets
- REQ-1.7.17: Option to reload component or navigate home

### 1.8 Accessibility (A11y)

#### Keyboard Navigation
- Full keyboard operability without mouse
- Logical tab order through all interactive elements
- Keyboard shortcuts for common actions

**Global Shortcuts:**
| Shortcut | Action |
|----------|--------|
| `Tab` | Next focusable element |
| `Shift + Tab` | Previous focusable element |
| `Enter` | Activate button/link |
| `Escape` | Close modal/cancel |
| `Cmd/Ctrl + K` | Command palette |
| `Cmd/Ctrl + /` | Keyboard shortcuts help |
| `Cmd/Ctrl + \` | Toggle sidebar |

**Data Grid Shortcuts:**
| Shortcut | Action |
|----------|--------|
| `↑↓←→` | Navigate cells |
| `Enter` | Edit/Confirm |
| `Escape` | Cancel edit |
| `Space` | Select row |
| `Cmd/Ctrl + A` | Select all |
| `Delete` | Delete selected |

**Requirements:**
- REQ-1.8.1: All interactive elements keyboard accessible
- REQ-1.8.2: Visible focus indicators on all focusable elements
- REQ-1.8.3: Logical tab order through page
- REQ-1.8.4: Skip links for keyboard users

#### Screen Reader Support
- ARIA labels for all complex components
- Live regions for dynamic content updates
- Semantic HTML structure

**ARIA Requirements:**
- REQ-1.8.5: `aria-label` on icon-only buttons
- REQ-1.8.6: `aria-describedby` for form field help text
- REQ-1.8.7: `aria-live` regions for status announcements
- REQ-1.8.8: `role` attributes for custom components

**Screen Reader Announcements:**
- REQ-1.8.9: Announce row selections: "Row 5 selected, Alice"
- REQ-1.8.10: Announce sort changes: "Sorted by Created descending"
- REQ-1.8.11: Announce filter results: "23 of 100 rows shown"
- REQ-1.8.12: Announce save success: "Changes saved successfully"

#### Focus Management
- Focus trap in modals
- Return focus to trigger on modal close
- Skip navigation links

**Requirements:**
- REQ-1.8.13: Trap focus inside modals
- REQ-1.8.14: Return focus to trigger element on modal close
- REQ-1.8.15: Skip to main content link
- REQ-1.8.16: Skip to search link

#### Visual Design
- WCAG 2.1 AA compliant color contrast
- Color independence (never color-only indicators)
- Reduced motion support

**Requirements:**
- REQ-1.8.17: 4.5:1 contrast ratio for normal text
- REQ-1.8.18: 3:1 contrast ratio for large text/UI components
- REQ-1.8.19: Icons paired with text labels (never color-only)
- REQ-1.8.20: Respect `prefers-reduced-motion`
- REQ-1.8.21: Support high contrast mode

### 1.9 Real-Time Sync UX

#### Connection Status Indicator
- Visual indicator showing WebSocket connection state
- Color-coded status (🟢 Connected / 🟡 Reconnecting / 🔴 Offline)
- Pending changes counter when offline

```rust
pub enum ConnectionStatus {
    Online,
    Reconnecting { attempt: usize },
    Offline { since: DateTime<Utc> },
}
```

**UI Elements:**
- Status dot in header
- "Offline" badge when disconnected
- Pending changes badge on save button
- Toast notification on connection state change

**Requirements:**
- REQ-1.9.1: Visual connection status indicator in header
- REQ-1.9.2: Show "Reconnecting..." with attempt count
- REQ-1.9.3: Show offline badge and queued changes count
- REQ-1.9.4: Toast notification when connection lost/restored

#### Live Update Indicators
- Subtle animations when data changes
- Highlight updated rows briefly
- Show "Live" indicator on real-time views

**Requirements:**
- REQ-1.9.5: Brief highlight animation on updated rows
- REQ-1.9.6: Show "🟢 Live" badge on real-time data views
- REQ-1.9.7: Display last updated timestamp
- REQ-1.9.8: Pause live updates button (for reviewing data)

#### Sync State Messaging
- Clear messaging about data sync status
- Show pending operations count
- Success confirmation for synced changes

**Requirements:**
- REQ-1.9.9: "Syncing..." indicator during reconnection
- REQ-1.9.10: "All changes synced" confirmation toast
- REQ-1.9.11: Show pending mutations count in status bar
- REQ-1.9.12: Timestamp for last successful sync

---

## Technical Implementation

### Component Architecture

```
src/
├── main.rs                 # App entry, router setup
├── app.rs                  # Root App component
├── components/
│   ├── layout/
│   │   ├── app_shell.rs    # Main layout wrapper
│   │   ├── sidebar.rs      # Navigation sidebar
│   │   ├── header.rs       # Top header bar
│   │   ├── breadcrumbs.rs  # Navigation breadcrumbs
│   │   └── skip_link.rs    # Accessibility skip links
│   ├── data/
│   │   ├── data_grid.rs    # Main data table component
│   │   ├── pagination.rs   # Pagination controls
│   │   ├── column_header.rs # Sortable column header
│   │   ├── selection.rs    # Row selection (checkboxes)
│   │   ├── bulk_actions.rs # Bulk operation toolbar
│   │   └── cell/
│   │       ├── text_cell.rs
│   │       ├── number_cell.rs
│   │       ├── bool_cell.rs
│   │       ├── json_cell.rs
│   │       └── timestamp_cell.rs
│   ├── query/
│   │   ├── filter_builder.rs    # Visual filter construction
│   │   ├── filter_chip.rs       # Active filter display
│   │   ├── sort_control.rs      # Sort configuration
│   │   └── results_view.rs      # Query results display
│   ├── forms/
│   │   ├── input.rs        # Form inputs
│   │   ├── modal.rs        # Modal container (with focus trap)
│   │   ├── new_row_form.rs # Record creation form
│   │   └── validation.rs   # Validation error display
│   ├── error/
│   │   ├── error_boundary.rs    # Crash recovery
│   │   ├── retry_button.rs      # Exponential backoff retry
│   │   ├── offline_indicator.rs # Connection status
│   │   └── conflict_modal.rs    # Concurrent edit resolution
│   ├── feedback/
│   │   ├── toast.rs        # Toast notifications
│   │   ├── loading.rs      # Loading states
│   │   ├── progress.rs     # Progress indicators
│   │   └── skeleton.rs     # Skeleton screens
│   ├── sync/
│   │   ├── connection_status.rs # Online/offline indicator
│   │   ├── live_badge.rs   # Real-time indicator
│   │   └── pending_queue.rs # Pending changes queue
│   └── schema/
│       └── type_badge.rs   # Data type indicators
├── pages/
│   ├── login.rs            # Login page
│   ├── dashboard.rs        # Home dashboard
│   ├── data_browser.rs     # Visual data browser
│   ├── query_builder.rs    # Visual query builder
│   ├── users.rs            # User management
│   └── settings.rs         # Settings page
├── stores/
│   ├── auth.rs             # Authentication state
│   ├── tables.rs           # Table metadata cache
│   ├── query.rs            # Query builder state
│   ├── ui.rs               # UI state (sidebar, theme)
│   ├── errors.rs           # Error state management
│   └── sync.rs             # Sync/connection state
├── hooks/
│   ├── use_retry.rs        # Retry logic hook
│   ├── use_offline.rs      # Offline detection hook
│   ├── use_focus_trap.rs   # Focus management hook
│   └── use_announce.rs     # Screen reader announcements
└── api/
    ├── client.rs           # HTTP client setup
    ├── retry.rs            # Retry interceptor
    ├── tables.rs           # Table API calls
    ├── query.rs            # Visual query execution API
    ├── users.rs            # User management API
    └── mutations.rs        # Mutation queue management
```

### State Management

**Global State (Signals):**
```rust
// stores/auth.rs
create_signal(AuthState)

// stores/ui.rs
create_signal(Theme)
create_signal(SidebarState)
```

**Local State:**
- Page-level signals for data loading
- Component-level signals for UI state

### API Endpoints Required

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/v1/admin/auth/login` | POST | Admin authentication |
| `/api/v1/admin/auth/refresh` | POST | Token refresh |
| `/api/v1/admin/tables` | GET | List all tables |
| `/api/v1/admin/tables/{name}` | GET | Table schema |
| `/api/v1/admin/tables/{name}/rows` | GET | Paginated rows |
| `/api/v1/admin/tables/{name}/rows` | POST | Create row |
| `/api/v1/admin/tables/{name}/rows/{id}` | PATCH | Update row |
| `/api/v1/admin/tables/{name}/rows/{id}` | DELETE | Delete row |
| `/api/v1/admin/tables/{name}/query` | POST | **Execute visual query** |
| `/api/v1/admin/users` | GET | List users |
| `/api/v1/admin/users/{id}` | GET | User details |
| `/api/v1/admin/users/{id}` | PATCH | Update user |
| `/api/v1/admin/users/{id}` | DELETE | Delete user |

**Note:** No SQL execution endpoint. All queries go through the visual query builder which uses the Orbit Query DSL internally.

### Dependencies

```toml
[dependencies]
leptos = { version = "0.8", features = ["csr"] }
leptos_router = "0.8"
leptos_meta = "0.8"
reqwasm = "0.5"           # HTTP client
wasm-bindgen = "0.2"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
chrono = { version = "0.4", features = ["serde", "wasmbind"] }
web-sys = "0.3"
gloo = "0.11"             # Web utilities

# Error handling & resilience
retry = "2.0"             # Retry strategies
thiserror = "1.0"         # Error definitions

# Accessibility
focus-trap = "0.2"        # Focus management for modals
aria-live = "0.1"         # Screen reader announcements

# Utilities
uuid = { version = "1.0", features = ["v4", "js"] }  # Error IDs
localstorage = "0.1"      # Offline queue persistence
```

### Styling

**Tailwind Classes:**
- Use `tailwindcss` with custom configuration
- Dark mode via `dark:` prefix
- Color scheme:
  - Primary: indigo-600
  - Success: green-500
  - Warning: yellow-500
  - Error: red-500
  - Surface: gray-50 (light), gray-900 (dark)

---

## UI/UX Specifications

### Color Palette

| Token | Light Mode | Dark Mode | Usage |
|-------|-----------|-----------|-------|
| `--bg-primary` | gray-50 | gray-900 | Main background |
| `--bg-secondary` | white | gray-800 | Cards, panels |
| `--bg-tertiary` | gray-100 | gray-700 | Inputs, hover |
| `--text-primary` | gray-900 | gray-100 | Headings |
| `--text-secondary` | gray-600 | gray-400 | Body text |
| `--text-muted` | gray-400 | gray-500 | Hints, disabled |
| `--border` | gray-200 | gray-700 | Dividers, borders |
| `--accent` | indigo-600 | indigo-500 | Primary actions |

### Typography

- Font: System UI font stack
- Headings: font-semibold
- Body: font-normal
- Mono: JetBrains Mono or Fira Code (for SQL/editor)

### Spacing

- Base unit: 4px
- Sidebar width: 240px (expanded), 64px (collapsed)
- Header height: 56px
- Page padding: 24px
- Card padding: 16px
- Input padding: 8px 12px

---

## Testing Strategy

### Unit Tests
- Component rendering
- State management logic
- Utility functions

### Integration Tests
- API client functionality
- Authentication flow
- Data grid operations

### E2E Tests (with Playwright)
- Login/logout flow
- Table browsing and editing
- Visual query builder
- Filter/sort operations
- User management
- **Error handling & recovery**
- **Accessibility (keyboard navigation)**
- **Offline mode & sync**

#### Error Handling Tests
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

#### Accessibility Tests
```rust
// Test: Keyboard navigation
async fn test_keyboard_navigation() {
    // 1. Navigate using only Tab key
    // 2. Verify all interactive elements reachable
    // 3. Test data grid arrow navigation
    // 4. Test modal Escape key closes
    // 5. Verify focus indicators visible
}

// Test: Screen reader announcements
async fn test_screen_reader_announcements() {
    // 1. Select row
    // 2. Verify announcement: "Row X selected"
    // 3. Apply sort
    // 4. Verify announcement: "Sorted by..."
}
```

---

## Timeline Estimate

| Task | Duration | Owner |
|------|----------|-------|
| Project setup + routing | 2 days | - |
| Authentication | 2 days | - |
| Layout + Navigation | 2 days | - |
| Data Grid component | 5 days | - |
| Data Browser | 3 days | - |
| Query Builder | 4 days | - |
| User Management | 2 days | - |
| Settings | 1 day | - |
| **Error Handling & Resilience** | **3 days** | - |
| **Accessibility (A11y)** | **4 days** | - |
| **Real-Time Sync UX** | **1 day** | - |
| Polish + Testing | 3 days | - |
| **Total** | **~4-5 weeks** | - |

**Note:** Timeline expanded to include error handling, accessibility, and real-time sync features for production readiness.

---

## Open Questions

1. Should we support spreadsheet-like cell copy/paste in Phase 1?
2. Do we need read-only mode for certain tables?
3. Should saved views be in Phase 1 or Phase 2?
4. Do we implement real-time subscriptions for data updates in Phase 1?
5. Should we have a "dashboard" home page with widgets, or just redirect to data browser?
6. How advanced should the query builder be in Phase 1 (single table vs joins)?
7. **Error Handling:** Should we auto-retry all mutations or only some types?
8. **Accessibility:** Do we need to support screen readers other than NVDA/VoiceOver?
9. **Offline:** Should we persist the mutation queue across browser sessions?
