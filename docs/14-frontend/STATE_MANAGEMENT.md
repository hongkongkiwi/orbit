# State Management - Orbit Admin Dashboard

**Status:** Specification  
**Version:** 1.0  
**Date:** 2026-02-01

---

## Overview

This document defines the state management architecture for the Orbit Admin Dashboard using Leptos 0.8 reactive signals.

---

## State Categories

```
State
├── Global State (Singleton)     - Shared across entire app
│   ├── Auth State
│   ├── UI State
│   ├── Connection State
│   └── Error State
├── Page State (Per-route)       - Scoped to current page
│   ├── Data Browser State
│   ├── Query Builder State
│   └── User Management State
└── Local State (Component)      - Internal component state
    ├── Form State
    ├── Modal State
    └── Selection State
```

---

## Global State

### Auth State

```rust
// stores/auth.rs
use leptos::*;

pub struct AuthState {
    pub user: RwSignal<Option<AdminUser>>,
    pub is_authenticated: Memo<bool>,
    pub session_expires_at: RwSignal<Option<DateTime<Utc>>>,
    pub permissions: RwSignal<Vec<String>>,
}

impl AuthState {
    pub fn new() -> Self {
        let user = create_rw_signal(None);
        let is_authenticated = create_memo(move |_| user.get().is_some());
        
        Self {
            user,
            is_authenticated,
            session_expires_at: create_rw_signal(None),
            permissions: create_rw_signal(Vec::new()),
        }
    }
    
    pub fn login(&self, response: LoginResponse) {
        self.user.set(Some(response.user));
        self.session_expires_at.set(Some(
            Utc::now() + Duration::seconds(response.expires_in as i64)
        ));
        self.permissions.set(response.user.permissions);
    }
    
    pub fn logout(&self) {
        self.user.set(None);
        self.session_expires_at.set(None);
        self.permissions.set(Vec::new());
    }
    
    pub fn has_permission(&self, permission: &str) -> bool {
        self.permissions.get().contains(&permission.to_string())
    }
}

// Global instance
pub fn use_auth() -> AuthState {
    use_context::<AuthState>().expect("AuthState not provided")
}
```

---

### UI State

```rust
// stores/ui.rs

pub struct UIState {
    // Theme
    pub theme: RwSignal<Theme>,
    pub theme_preference: RwSignal<ThemePreference>,
    
    // Layout
    pub sidebar_collapsed: RwSignal<bool>,
    pub sidebar_width: RwSignal<u32>,
    pub active_section: RwSignal<String>,
    
    // Global UI
    pub toasts: RwSignal<Vec<Toast>>,  // Toast notification queue
    pub global_loading: RwSignal<bool>,
    pub command_palette_open: RwSignal<bool>,
    
    // Accessibility
    pub reduced_motion: RwSignal<bool>,
    pub high_contrast: RwSignal<bool>,
}

#[derive(Clone, Copy, PartialEq)]
pub enum Theme {
    Light,
    Dark,
}

#[derive(Clone, Copy, PartialEq)]
pub enum ThemePreference {
    Light,
    Dark,
    System,
}

impl UIState {
    pub fn new() -> Self {
        // Load preferences from localStorage
        let theme_pref = load_theme_preference();
        let sidebar_collapsed = load_sidebar_state();
        
        let theme = create_rw_signal(resolve_theme(theme_pref));
        
        // Listen for system theme changes
        if theme_pref == ThemePreference::System {
            // Set up media query listener
        }
        
        Self {
            theme,
            theme_preference: create_rw_signal(theme_pref),
            sidebar_collapsed: create_rw_signal(sidebar_collapsed),
            sidebar_width: create_rw_signal(240),
            active_section: create_rw_signal("dashboard".to_string()),
            toasts: create_rw_signal(Vec::new()),
            global_loading: create_rw_signal(false),
            command_palette_open: create_rw_signal(false),
            reduced_motion: create_rw_signal(load_reduced_motion_preference()),
            high_contrast: create_rw_signal(false),
        }
    }
    
    pub fn add_toast(&self, toast: Toast) {
        self.toasts.update(|toasts| toasts.push(toast));
        
        // Auto-dismiss after duration
        if let Some(duration) = toast.duration {
            let toasts = self.toasts;
            let id = toast.id.clone();
            set_timeout(move || {
                toasts.update(|t| t.retain(|toast| toast.id != id));
            }, duration);
        }
    }
    
    pub fn remove_toast(&self, id: &str) {
        self.toasts.update(|toasts| toasts.retain(|t| t.id != id));
    }
}

pub struct Toast {
    pub id: String,
    pub toast_type: ToastType,
    pub title: String,
    pub message: String,
    pub duration: Option<Duration>,
}

pub enum ToastType {
    Success,
    Error,
    Warning,
    Info,
    Loading,
}
```

---

### Connection State

```rust
// stores/sync.rs

pub struct ConnectionState {
    pub status: RwSignal<ConnectionStatus>,
    pub last_sync_at: RwSignal<Option<DateTime<Utc>>>,
    pub pending_mutations: RwSignal<Vec<QueuedMutation>>,
    pub is_syncing: RwSignal<bool>,
    pub reconnect_attempt: RwSignal<usize>,
}

#[derive(Clone, Copy, PartialEq)]
pub enum ConnectionStatus {
    Online,
    Reconnecting,
    Offline,
}

pub struct QueuedMutation {
    pub id: String,
    pub operation: MutationType,
    pub table: String,
    pub data: serde_json::Value,
    pub timestamp: DateTime<Utc>,
    pub retry_count: usize,
}

pub enum MutationType {
    Create,
    Update { id: Value },
    Delete { id: Value },
}

impl ConnectionState {
    pub fn new() -> Self {
        Self {
            status: create_rw_signal(ConnectionStatus::Online),
            last_sync_at: create_rw_signal(None),
            pending_mutations: create_rw_signal(Vec::new()),
            is_syncing: create_rw_signal(false),
            reconnect_attempt: create_rw_signal(0),
        }
    }
    
    pub fn queue_mutation(&self, mutation: QueuedMutation) {
        self.pending_mutations.update(|queue| queue.push(mutation));
        self.save_queue_to_storage();
    }
    
    pub fn remove_mutation(&self, id: &str) {
        self.pending_mutations.update(|queue| queue.retain(|m| m.id != id));
        self.save_queue_to_storage();
    }
    
    pub fn pending_count(&self) -> usize {
        self.pending_mutations.get().len()
    }
    
    fn save_queue_to_storage(&self) {
        // Persist to localStorage
        let queue = self.pending_mutations.get();
        if let Ok(json) = serde_json::to_string(&queue) {
            local_storage().set_item("pending_mutations", &json).ok();
        }
    }
    
    pub fn load_queue_from_storage(&self) {
        if let Ok(Some(json)) = local_storage().get_item("pending_mutations") {
            if let Ok(queue) = serde_json::from_str::<Vec<QueuedMutation>>(&json) {
                self.pending_mutations.set(queue);
            }
        }
    }
}
```

---

### Error State

```rust
// stores/errors.rs

pub struct ErrorState {
    pub global_errors: RwSignal<Vec<AppError>>,
    pub last_error: RwSignal<Option<AppError>>,
    pub error_count: Memo<usize>,
}

pub struct AppError {
    pub id: String,
    pub error_type: ErrorType,
    pub message: String,
    pub details: Option<String>,
    pub timestamp: DateTime<Utc>,
    pub recoverable: bool,
    pub component: Option<String>,  // For error boundaries
}

pub enum ErrorType {
    Network,
    Validation,
    Authentication,
    Authorization,
    NotFound,
    Conflict,
    System,
    Unknown,
}

impl ErrorState {
    pub fn new() -> Self {
        let global_errors = create_rw_signal(Vec::new());
        let error_count = create_memo(move |_| global_errors.get().len());
        
        Self {
            global_errors,
            last_error: create_rw_signal(None),
            error_count,
        }
    }
    
    pub fn add_error(&self, error: AppError) {
        self.global_errors.update(|errors| errors.push(error.clone()));
        self.last_error.set(Some(error));
        
        // Auto-remove non-critical errors after 30 seconds
        // (except for persistent notifications)
    }
    
    pub fn dismiss_error(&self, id: &str) {
        self.global_errors.update(|errors| errors.retain(|e| e.id != id));
    }
    
    pub fn clear_all(&self) {
        self.global_errors.set(Vec::new());
    }
}
```

---

## Page State

### Data Browser State

```rust
// stores/data_browser.rs

pub struct DataBrowserState {
    // Table selection
    pub selected_table: RwSignal<Option<String>>,
    pub tables: RwSignal<Vec<TableInfo>>,
    pub tables_loading: RwSignal<bool>,
    
    // Data grid
    pub rows: RwSignal<Vec<Row>>,
    pub rows_loading: RwSignal<bool>,
    pub total_rows: RwSignal<u64>,
    
    // Pagination
    pub current_page: RwSignal<usize>,
    pub page_size: RwSignal<usize>,
    
    // Sorting
    pub sort_columns: RwSignal<Vec<SortSpec>>,
    
    // Selection
    pub selected_rows: RwSignal<HashSet<Value>>,  // Primary key values
    pub selection_mode: RwSignal<SelectionMode>,
    
    // Editing
    pub editing_cell: RwSignal<Option<CellRef>>,
    pub editing_value: RwSignal<String>,
    
    // Filters
    pub active_filters: RwSignal<Vec<VisualFilter>>,
    
    // Saved views
    pub saved_views: RwSignal<Vec<SavedView>>,
    pub current_view: RwSignal<Option<String>>,
}

pub struct CellRef {
    pub row_id: Value,
    pub column: String,
}

pub struct SortSpec {
    pub field: String,
    pub direction: SortDirection,
}

impl DataBrowserState {
    pub fn new() -> Self {
        Self {
            selected_table: create_rw_signal(None),
            tables: create_rw_signal(Vec::new()),
            tables_loading: create_rw_signal(false),
            rows: create_rw_signal(Vec::new()),
            rows_loading: create_rw_signal(false),
            total_rows: create_rw_signal(0),
            current_page: create_rw_signal(1),
            page_size: create_rw_signal(50),
            sort_columns: create_rw_signal(Vec::new()),
            selected_rows: create_rw_signal(HashSet::new()),
            selection_mode: create_rw_signal(SelectionMode::None),
            editing_cell: create_rw_signal(None),
            editing_value: create_rw_signal(String::new()),
            active_filters: create_rw_signal(Vec::new()),
            saved_views: create_rw_signal(Vec::new()),
            current_view: create_rw_signal(None),
        }
    }
    
    pub fn select_row(&self, id: Value, selected: bool) {
        self.selected_rows.update(|set| {
            if selected {
                set.insert(id);
            } else {
                set.remove(&id);
            }
        });
    }
    
    pub fn select_all(&self, rows: &[Row]) {
        let ids: HashSet<Value> = rows.iter().map(|r| r.id.clone()).collect();
        self.selected_rows.set(ids);
    }
    
    pub fn clear_selection(&self) {
        self.selected_rows.set(HashSet::new());
    }
    
    pub fn is_selected(&self, id: &Value) -> bool {
        self.selected_rows.get().contains(id)
    }
    
    pub fn selection_count(&self) -> usize {
        self.selected_rows.get().len()
    }
    
    pub fn add_filter(&self, filter: VisualFilter) {
        self.active_filters.update(|f| f.push(filter));
        self.current_page.set(1); // Reset to first page
    }
    
    pub fn remove_filter(&self, index: usize) {
        self.active_filters.update(|f| {
            if index < f.len() {
                f.remove(index);
            }
        });
        self.current_page.set(1);
    }
    
    pub fn clear_filters(&self) {
        self.active_filters.set(Vec::new());
        self.current_page.set(1);
    }
    
    pub fn set_page(&self, page: usize) {
        self.current_page.set(page);
        self.clear_selection();
    }
    
    pub fn add_sort(&self, field: String, direction: SortDirection) {
        self.sort_columns.update(|sorts| {
            // Remove existing sort for this field
            sorts.retain(|s| s.field != field);
            // Add new sort at beginning (highest priority)
            sorts.insert(0, SortSpec { field, direction });
            // Keep max 3 sorts
            while sorts.len() > 3 {
                sorts.pop();
            }
        });
    }
}

#[derive(Clone, Copy, PartialEq)]
pub enum SelectionMode {
    None,
    Single,
    Multiple,
}
```

---

### Query Builder State

```rust
// stores/query_builder.rs

pub struct QueryBuilderState {
    pub selected_table: RwSignal<Option<String>>,
    pub filters: RwSignal<Vec<QueryFilter>>,
    pub sort_clauses: RwSignal<Vec<SortClause>>,
    pub limit: RwSignal<usize>,
    
    // Results
    pub results: RwSignal<Option<QueryResult>>,
    pub is_executing: RwSignal<bool>,
    pub execution_time: RwSignal<Option<Duration>>,
    
    // History
    pub query_history: RwSignal<Vec<QueryHistoryItem>>,
}

pub struct QueryFilter {
    pub id: String,  // For React key / Leptos unique ID
    pub field: String,
    pub operator: FilterOperator,
    pub value: Value,
}

pub struct QueryResult {
    pub rows: Vec<Row>,
    pub total_rows: u64,
    pub columns: Vec<String>,
}

pub struct QueryHistoryItem {
    pub id: String,
    pub timestamp: DateTime<Utc>,
    pub table: String,
    pub filters: Vec<QueryFilter>,
    pub result_count: u64,
    pub execution_time_ms: u64,
}

impl QueryBuilderState {
    pub fn new() -> Self {
        Self {
            selected_table: create_rw_signal(None),
            filters: create_rw_signal(Vec::new()),
            sort_clauses: create_rw_signal(Vec::new()),
            limit: create_rw_signal(100),
            results: create_rw_signal(None),
            is_executing: create_rw_signal(false),
            execution_time: create_rw_signal(None),
            query_history: create_rw_signal(Vec::new()),
        }
    }
    
    pub fn add_filter(&self) {
        let new_filter = QueryFilter {
            id: uuid::Uuid::new_v4().to_string(),
            field: String::new(),
            operator: FilterOperator::Eq,
            value: Value::Null,
        };
        self.filters.update(|f| f.push(new_filter));
    }
    
    pub fn remove_filter(&self, id: &str) {
        self.filters.update(|f| f.retain(|filter| filter.id != id));
    }
    
    pub fn update_filter(&self, id: &str, update: impl FnOnce(&mut QueryFilter)) {
        self.filters.update(|filters| {
            if let Some(filter) = filters.iter_mut().find(|f| f.id == id) {
                update(filter);
            }
        });
    }
    
    pub fn move_filter(&self, from_index: usize, to_index: usize) {
        self.filters.update(|filters| {
            if from_index < filters.len() && to_index < filters.len() {
                let filter = filters.remove(from_index);
                filters.insert(to_index, filter);
            }
        });
    }
    
    pub fn clear(&self) {
        self.filters.set(Vec::new());
        self.sort_clauses.set(Vec::new());
        self.limit.set(100);
        self.results.set(None);
    }
    
    pub fn save_to_history(&self, result_count: u64, execution_time_ms: u64) {
        if let Some(table) = self.selected_table.get() {
            let item = QueryHistoryItem {
                id: uuid::Uuid::new_v4().to_string(),
                timestamp: Utc::now(),
                table,
                filters: self.filters.get(),
                result_count,
                execution_time_ms,
            };
            self.query_history.update(|h| {
                h.insert(0, item);
                h.truncate(50); // Keep last 50
            });
        }
    }
}
```

---

## State Persistence

### Persistence Strategy

```rust
// utils/persistence.rs

pub enum StorageType {
    Local,    // localStorage - persists across sessions
    Session,  // sessionStorage - cleared on tab close
    Memory,   // In-memory only
}

pub struct PersistedSignal<T> 
where 
    T: Serialize + DeserializeOwned + Clone + 'static 
{
    signal: RwSignal<T>,
    key: String,
    storage: StorageType,
}

impl<T> PersistedSignal<T>
where 
    T: Serialize + DeserializeOwned + Clone + 'static 
{
    pub fn new(key: &str, default: T, storage: StorageType) -> Self {
        // Try to load from storage
        let initial = match storage {
            StorageType::Local => load_from_local_storage(key).unwrap_or(default),
            StorageType::Session => load_from_session_storage(key).unwrap_or(default),
            StorageType::Memory => default,
        };
        
        let signal = create_rw_signal(initial);
        
        // Set up effect to save on change
        let key_clone = key.to_string();
        create_effect(move |_| {
            let value = signal.get();
            match storage {
                StorageType::Local => save_to_local_storage(&key_clone, &value),
                StorageType::Session => save_to_session_storage(&key_clone, &value),
                StorageType::Memory => {},
            }
        });
        
        Self {
            signal,
            key: key.to_string(),
            storage,
        }
    }
    
    pub fn get(&self) -> T {
        self.signal.get()
    }
    
    pub fn set(&self, value: T) {
        self.signal.set(value);
    }
    
    pub fn update(&self, f: impl FnOnce(&mut T)) {
        self.signal.update(f);
    }
}

// Helper functions
fn load_from_local_storage<T: DeserializeOwned>(key: &str) -> Option<T> {
    local_storage()
        .get_item(key)
        .ok()
        .flatten()
        .and_then(|json| serde_json::from_str(&json).ok())
}

fn save_to_local_storage<T: Serialize>(key: &str, value: &T) {
    if let Ok(json) = serde_json::to_string(value) {
        local_storage().set_item(key, &json).ok();
    }
}
```

### What to Persist

| State | Storage | Reason |
|-------|---------|--------|
| Theme preference | Local | User preference |
| Sidebar collapsed | Local | UI preference |
| Pending mutations | Local | Offline recovery |
| Query history | Local | User convenience |
| Saved views | Server | Shared across devices |
| Table filters | Session | Temporary per session |
| Selected rows | Memory | Ephemeral selection |
| Editing cell | Memory | Ephemeral edit state |

---

## Cross-Tab Synchronization

```rust
// utils/tab_sync.rs

pub struct TabSync {
    channel: BroadcastChannel,
}

#[derive(Clone, Serialize, Deserialize)]
pub enum TabEvent {
    UserLoggedOut,
    SettingsChanged,
    MutationCompleted { table: String, row_id: Value },
}

impl TabSync {
    pub fn new() -> Self {
        let channel = BroadcastChannel::new("orbit-admin").unwrap();
        
        Self { channel }
    }
    
    pub fn broadcast(&self, event: TabEvent) {
        if let Ok(json) = serde_json::to_string(&event) {
            self.channel.send(&json).ok();
        }
    }
    
    pub fn on_event<F>(&self, callback: F) 
    where 
        F: Fn(TabEvent) + 'static 
    {
        let channel = self.channel.clone();
        
        // Set up event listener
        // In Wasm: use web_sys::EventTarget and Closure
    }
}

// Usage in AuthState
impl AuthState {
    pub fn logout_all_tabs(&self) {
        self.logout();
        
        // Notify other tabs
        if let Ok(tab_sync) = TabSync::new() {
            tab_sync.broadcast(TabEvent::UserLoggedOut);
        }
    }
}
```

---

## State Provider Setup

```rust
// app.rs

#[component]
pub fn App() -> impl IntoView {
    // Create global state
    let auth_state = AuthState::new();
    let ui_state = UIState::new();
    let connection_state = ConnectionState::new();
    let error_state = ErrorState::new();
    
    // Provide context to all children
    provide_context(auth_state);
    provide_context(ui_state);
    provide_context(connection_state);
    provide_context(error_state);
    
    view! {
        <Router>
            <Routes>
                <Route path="/admin/login" view=LoginPage />
                <Route path="/admin" view=ProtectedRoute>
                    <Route path="" view=DashboardPage />
                    <Route path="data" view=DataBrowserPage />
                    <Route path="query" view=QueryBuilderPage />
                    <Route path="users" view=UserManagementPage />
                </Route>
            </Routes>
        </Router>
    }
}

// Protected route wrapper
#[component]
fn ProtectedRoute() -> impl IntoView {
    let auth = use_auth();
    
    move || {
        if auth.is_authenticated.get() {
            view! { <Outlet /> }.into_view()
        } else {
            view! { <Redirect path="/admin/login" /> }.into_view()
        }
    }
}
```

---

## Best Practices

### 1. Signal Granularity

```rust
// ❌ Bad: One large signal
pub struct BadState {
    pub everything: RwSignal<AllData>,  // Too coarse
}

// ✅ Good: Granular signals
pub struct GoodState {
    pub users: RwSignal<Vec<User>>,
    pub selected_user: RwSignal<Option<String>>,
    pub is_loading: RwSignal<bool>,
}
```

### 2. Read vs Write Signals

```rust
// Use ReadSignal for derived/computed values
pub struct UserState {
    pub users: RwSignal<Vec<User>>,
    pub user_count: ReadSignal<usize>,  // Derived from users
}

impl UserState {
    pub fn new() -> Self {
        let users = create_rw_signal(Vec::new());
        let user_count = create_memo(move |_| users.get().len());
        
        Self { users, user_count }
    }
}
```

### 3. Effects for Side Effects

```rust
// Set up effect to react to state changes
pub fn setup_auto_save(state: &FormState) {
    create_effect(move |_| {
        let form_data = state.form_data.get();
        
        // Debounce save
        set_timeout(move || {
            save_to_local_storage("draft_form", &form_data);
        }, Duration::seconds(1));
    });
}
```

### 4. Avoid Signal Cycles

```rust
// ❌ Bad: Circular dependency
let a = create_rw_signal(0);
let b = create_rw_signal(0);

create_effect(move |_| {
    b.set(a.get() + 1);  // Affects B
});

create_effect(move |_| {
    a.set(b.get() - 1);  // Affects A - CYCLE!
});

// ✅ Good: Single source of truth
let source = create_rw_signal(0);
let derived_a = create_memo(move |_| source.get());
let derived_b = create_memo(move |_| source.get() + 1);
```

---

*State Management v1.0 - Ready for implementation*
