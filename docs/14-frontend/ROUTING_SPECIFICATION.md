# Routing Specification - Orbit Admin Dashboard

**Status:** Specification  
**Version:** 1.0  
**Date:** 2026-02-01

---

## Overview

This document defines all routes for the Orbit Admin Dashboard.

---

## Route Structure

```
/admin                 → Protected layout with sidebar
/admin/login           → Public login page
/admin/*               → Protected routes (require authentication)
```

---

## Route Definitions

```rust
// src/routes.rs
use leptos_router::*;

#[derive(Clone, Debug, PartialEq)]
pub enum AppRoute {
    Login,
    Dashboard,
    DataBrowser(DataBrowserParams),
    QueryBuilder(QueryBuilderParams),
    Users(UsersParams),
    Settings,
    NotFound,
}

#[derive(Clone, Debug, PartialEq, Default)]
pub struct DataBrowserParams {
    pub table: Option<String>,
    pub page: Option<usize>,
    pub filters: Option<String>, // URL-encoded JSON
    pub sort: Option<String>,    // URL-encoded
}

#[derive(Clone, Debug, PartialEq, Default)]
pub struct QueryBuilderParams {
    pub table: Option<String>,
}

#[derive(Clone, Debug, PartialEq, Default)]
pub struct UsersParams {
    pub id: Option<String>,
    pub page: Option<usize>,
}
```

---

## Route Details

### Public Routes

#### GET `/admin/login`

**Component:** `LoginPage`

**Behavior:**
- Redirects to `/admin` if already authenticated
- Shows login form
- Supports "remember me" option

**Query Parameters:**
- `redirect` - Where to redirect after successful login (default: `/admin`)

---

### Protected Routes (Require Authentication)

#### GET `/admin`

**Component:** `DashboardPage`

**Layout:** AppShell with sidebar

**Behavior:**
- Main dashboard/home page
- Shows quick stats, recent activity
- Redirects to `/admin/login` if not authenticated

---

#### GET `/admin/data`

**Component:** `DataBrowserPage`

**Layout:** AppShell with sidebar

**Behavior:**
- Shows table list view
- Entry point for data browsing

---

#### GET `/admin/data/:table`

**Component:** `DataBrowserPage`

**Layout:** AppShell with sidebar

**Parameters:**
| Param | Type | Description |
|-------|------|-------------|
| `table` | String | Table name to browse |

**Query Parameters:**
| Param | Type | Description |
|-------|------|-------------|
| `page` | usize | Current page (default: 1) |
| `pageSize` | usize | Rows per page (default: 50) |
| `filters` | String | URL-encoded filter JSON |
| `sort` | String | URL-encoded sort spec |
| `selection` | String | Selected row IDs |

**Example URLs:**
```
/admin/data/users
/admin/data/users?page=2&pageSize=100
/admin/data/users?filters=%5B%7B%22field%22%3A%22status%22%7D%5D
```

---

#### GET `/admin/data/:table/:id`

**Component:** `RecordDetailPage`

**Layout:** AppShell with sidebar

**Parameters:**
| Param | Type | Description |
|-------|------|-------------|
| `table` | String | Table name |
| `id` | String | Record ID |

**Behavior:**
- Shows record detail view
- Allows editing inline

**Phase:** 1.5 (nice-to-have extension)

---

#### GET `/admin/query`

**Component:** `QueryBuilderPage`

**Layout:** AppShell with sidebar (full-width content)

**Query Parameters:**
| Param | Type | Description |
|-------|------|-------------|
| `table` | String | Pre-selected table |
| `savedView` | String | Load saved view by ID |

**Behavior:**
- Visual query builder interface
- Results shown in data grid below

---

#### GET `/admin/users`

**Component:** `UserManagementPage`

**Layout:** AppShell with sidebar

**Query Parameters:**
| Param | Type | Description |
|-------|------|-------------|
| `page` | usize | Current page |
| `search` | String | Email search query |
| `status` | String | Filter by status |

**Behavior:**
- User list with search/filter

---

#### GET `/admin/users/:id`

**Component:** `UserDetailPage`

**Layout:** AppShell with sidebar

**Parameters:**
| Param | Type | Description |
|-------|------|-------------|
| `id` | String | User ID |

**Behavior:**
- User detail panel
- Shows sessions, activity

---

#### GET `/admin/settings`

**Component:** `SettingsPage`

**Layout:** AppShell with sidebar

**Query Parameters:**
| Param | Type | Description |
|-------|------|-------------|
| `tab` | String | Active settings tab |

**Tabs:**
- `general` - Project name, timezone
- `appearance` - Theme, density
- `notifications` - Notification preferences
- `security` - Password, sessions

---

### Catch-All

#### GET `/admin/*`

**Component:** `NotFoundPage`

**Behavior:**
- 404 error page
- Link back to dashboard

---

## Route Guards

### Authentication Guard

```rust
// src/components/auth_guard.rs

#[component]
pub fn AuthGuard(children: Children) -> impl IntoView {
    let auth = use_auth();
    let navigate = use_navigate();
    
    create_effect(move |_| {
        if !auth.is_authenticated.get() {
            navigate("/admin/login", NavigateOptions::default());
        }
    });
    
    view! {
        {move || {
            if auth.is_authenticated.get() {
                children().into_view()
            } else {
                view! { <LoadingSpinner /> }.into_view()
            }
        }}
    }
}
```

### Permission Guard

```rust
#[component]
pub fn PermissionGuard(
    permission: String,
    children: Children,
    fallback: Option<View>,
) -> impl IntoView {
    let auth = use_auth();
    
    view! {
        {move || {
            if auth.has_permission(&permission) {
                children().into_view()
            } else {
                fallback.unwrap_or_else(|| {
                    view! { <AccessDenied /> }.into_view()
                })
            }
        }}
    }
}
```

---

## URL State Management

### Sync URL with State

```rust
// src/utils/url_state.rs

pub fn sync_filters_to_url(filters: &[VisualFilter]) {
    let json = serde_json::to_string(filters).unwrap();
    let encoded = urlencoding::encode(&json);
    
    // Update URL without navigation
    update_query_param("filters", &encoded);
}

pub fn parse_filters_from_url() -> Option<Vec<VisualFilter>> {
    let params = use_query_map();
    params.get("filters").and_then(|f| {
        let decoded = urlencoding::decode(&f).ok()?;
        serde_json::from_str(&decoded).ok()
    })
}
```

### Deep Linking Support

All filter, sort, and pagination state should be URL-synced to enable:
- Bookmarking filtered views
- Sharing links to specific data
- Back/forward button support

---

## Navigation Components

### Breadcrumbs

```rust
// src/components/breadcrumbs.rs

pub struct BreadcrumbItem {
    pub label: String,
    pub href: Option<String>, // None = current page
    pub icon: Option<IconType>,
}

#[component]
pub fn Breadcrumbs(items: Vec<BreadcrumbItem>) -> impl IntoView {
    view! {
        <nav aria-label="Breadcrumb">
            <ol class="flex items-center space-x-2">
                {items.into_iter().map(|item| view! {
                    <li>
                        {match item.href {
                            Some(href) => view! {
                                <a href={href} class="text-blue-600 hover:underline">
                                    {item.icon.map(|i| view! { <Icon icon=i /> })}
                                    {item.label}
                                </a>
                            }.into_view(),
                            None => view! {
                                <span class="text-gray-500" aria-current="page">
                                    {item.label}
                                </span>
                            }.into_view(),
                        }}
                    </li>
                }).collect_view()}
            </ol>
        </nav>
    }
}
```

### Navigation Helpers

```rust
// Navigation with state preservation
pub fn navigate_to_table(table: &str, filters: Option<Vec<VisualFilter>>) {
    let mut url = format!("/admin/data/{}", table);
    
    if let Some(f) = filters {
        let encoded = encode_filters(&f);
        url.push_str(&format!("?filters={}", encoded));
    }
    
    let navigate = use_navigate();
    navigate(&url, NavigateOptions::default());
}
```

---

## Route Configuration

```rust
// src/app.rs

#[component]
pub fn App() -> impl IntoView {
    view! {
        <Router>
            <Routes>
                // Public routes
                <Route path="/admin/login" view=LoginPage />
                
                // Protected routes
                <Route path="/admin" view=AuthGuard>
                    <Route path="" view=DashboardPage />
                    <Route path="data" view=DataBrowserPage />
                    <Route path="data/:table" view=DataBrowserPage />
                    <Route path="query" view=QueryBuilderPage />
                    <Route path="users" view=UserManagementPage />
                    <Route path="users/:id" view=UserDetailPage />
                    <Route path="settings" view=SettingsPage />
                </Route>
                
                // Catch-all
                <Route path="/*" view=NotFoundPage />
            </Routes>
        </Router>
    }
}
```

---

## Navigation Shortcuts

| Shortcut | Action |
|----------|--------|
| `g h` | Go to Home (Dashboard) |
| `g d` | Go to Data Browser |
| `g q` | Go to Query Builder |
| `g u` | Go to Users |
| `g s` | Go to Settings |

---

## Phase 2 Routes

Future routes to add in Phase 2:

```rust
pub enum Phase2Route {
    SchemaDesigner,      // /admin/schema
    FunctionRegistry,    // /admin/functions
    FunctionDetail {     // /admin/functions/:name
        name: String,
    },
    FileStorage {        // /admin/storage/:bucket?
        bucket: Option<String>,
    },
    Logs,                // /admin/logs
    Metrics,             // /admin/metrics
    Scheduler,           // /admin/scheduler
}
```

---

*Routing Specification v1.0 - Ready for implementation*
