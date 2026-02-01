# Orbit Abstract Data Vision

**Status:** Design Direction  
**Date:** 2026-02-01  
**Goal:** SQL-free developer experience (like Convex, unlike Supabase)

---

## Core Philosophy

> Users should never need to write SQL. The SDK and visual data browser provide all data access capabilities.

### Why?

| Approach | Pros | Cons |
|----------|------|------|
| **SQL Exposed** (Supabase) | Full SQL power, familiar to DBAs | Leaky abstraction, backend-specific, security risks |
| **Abstract API** (Convex, Orbit) | Backend agnostic, type-safe, optimized, secure | Need visual tools for ad-hoc queries |

### How Orbit Achieves This

1. **Unified Storage Interface** - Already abstracts SQL backends
2. **Rich Query DSL** - SDK provides powerful querying without SQL
3. **Visual Data Browser** - Point-and-click data exploration
4. **Query Builder UI** - Visual query construction (not SQL editor)
5. **Migrations Internal** - SQL only for schema changes, hidden from users

---

## Data Access Patterns

### Through SDK (Primary)

```rust
// Rust SDK - type-safe, no SQL
let users = db
    .query("users")
    .filter(|u| u.status.eq("active") & u.created_at.gt(one_week_ago))
    .order_by(|u| u.created_at.desc())
    .take(50)
    .await?;
```

```typescript
// TypeScript SDK - same abstraction
const users = await db
  .query("users")
  .filter(q => q.eq("status", "active").gt("created_at", oneWeekAgo))
  .orderBy("created_at", "desc")
  .take(50);
```

### Through Dashboard (Visual)

Instead of SQL editor:

```
┌─────────────────────────────────────────────────────────────┐
│ Data Browser                                    [+ Filters] │
├─────────────────────────────────────────────────────────────┤
│ Table: users                                                │
├─────────────────────────────────────────────────────────────┤
│ Filters:                                                    │
│ ┌──────────────┬──────────┬────────────────────────────────┐│
│ │ status       │ equals   │ [active              ▼]        ││
│ │ created_at   │ after    │ [7 days ago          📅]       ││
│ └──────────────┴──────────┴────────────────────────────────┘│
│                                      [+ Add Filter]         │
├─────────────────────────────────────────────────────────────┤
│ Sort: created_at ▼ | Limit: 50                              │
├─────────────────────────────────────────────────────────────┤
│ ID │ Name │ Email          │ Status  │ Created              │
│────┼──────┼────────────────┼─────────┼──────────────────────│
│ 1  │ Alice│ alice@ex.com   │ active  │ 2 days ago           │
│ 2  │ Bob  │ bob@ex.com     │ active  │ 5 days ago           │
└─────────────────────────────────────────────────────────────┘
```

---

## Dashboard Changes from Original Spec

### ❌ REMOVE

| Feature | Reason |
|---------|--------|
| SQL Editor | Users don't write SQL |
| Raw SQL execution endpoint | Security + abstraction |
| SQL syntax highlighting | Not needed |
| SQL query history | Not needed |
| "See SQL" in migrations | Internal detail, not user-facing |

### ✅ KEEP / ENHANCE

| Feature | Enhancement |
|---------|-------------|
| Data Grid | Better filtering UI, saved views |
| Table Browser | Add visual query builder |
| Schema Designer | Keep visual, hide SQL generation |
| Function Tester | Enhance to support complex queries |

### ➕ ADD

| Feature | Description |
|---------|-------------|
| **Visual Query Builder** | Point-and-click filters, sorting, joins |
| **Saved Views** | Named, shareable filter/sort combinations |
| **Query Explorer** | Browse SDK queries executed by apps |
| **Data Relationships** | Visual navigation between related records |
| **AI Query Assistant** | "Show me active users from last week" → visual filter |

---

## Revised Phase 1: MVP (No SQL)

### Goals

- [ ] Visual data browser with advanced filtering
- [ ] Point-and-click query building
- [ ] Document/record editing
- [ ] User management
- [ ] NO SQL editor

### New Navigation

```
📊 Dashboard (home)
─────────────────
🗃️ Data Browser      ← Was: Tables + SQL
📊 Query Builder      ← NEW
─────────────────
👥 Users
─────────────────
⚙️ Settings
```

### Data Browser Enhancements

Instead of separate "Tables" and "SQL Editor":

```rust
pub struct DataBrowserPage {
    selected_table: String,
    filters: Vec<VisualFilter>,  // NOT SQL
    sort_by: Vec<SortClause>,
    pagination: PaginationState,
    saved_views: Vec<SavedView>,
}

pub struct VisualFilter {
    field: String,
    operator: FilterOperator,  // eq, ne, gt, lt, contains, etc
    value: Value,
}

pub enum FilterOperator {
    Eq, Ne, Gt, Gte, Lt, Lte,
    Contains, StartsWith, EndsWith,
    In, NotIn,
    IsNull, IsNotNull,
}
```

### API Endpoints (No SQL)

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/v1/admin/tables` | GET | List tables |
| `/api/v1/admin/tables/{name}/query` | POST | **Visual query** (filter/sort) |
| `/api/v1/admin/tables/{name}/rows` | GET | Paginated rows |
| `/api/v1/admin/tables/{name}/rows` | POST | Create row |
| `/api/v1/admin/tables/{name}/rows/{id}` | PATCH | Update row |
| `/api/v1/admin/tables/{name}/rows/{id}` | DELETE | Delete row |
| `/api/v1/admin/views` | GET/POST | Saved views |
| ~~`/api/v1/admin/sql`~~ | ~~REMOVED~~ | ~~No SQL execution~~ |

---

## Revised Phase 2: Operations

### Query Builder (New Feature)

Visual interface for complex queries:

```
┌─────────────────────────────────────────────────────────────┐
│ Query Builder                                      [Save ✓] │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Sources:                                                   │
│  ┌─────────────┐    ┌─────────────┐                        │
│  │   users     │────│   orders    │                        │
│  └─────────────┘    └─────────────┘                        │
│        │                    │                              │
│        └────────┬───────────┘                              │
│                 ▼                                          │
│           [on: users.id = orders.user_id]                  │
│                                                             │
│  Filters:                                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ users.status = "active"                             │   │
│  │ AND orders.total > 100                              │   │
│  │ AND orders.created_at > "2024-01-01"                │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Sort: orders.created_at DESC                               │
│  Limit: 100                                                 │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│ Results Preview:                                            │
│ ...                                                         │
└─────────────────────────────────────────────────────────────┘
```

### Schema Designer (No SQL Exposure)

Visual design only - SQL is internal:

```rust
pub struct SchemaDesignerPage {
    // ... existing fields ...
    show_sql_preview: bool,  // DEFAULT: false
}
```

**User sees:** Visual table designer, relationship lines  
**Internal:** Generates migrations with SQL (hidden)

---

## Migration Strategy (Internal SQL)

Migrations use SQL internally but users never see it:

```rust
// Internal API - not exposed to dashboard
pub struct Migration {
    pub version: u32,
    pub name: String,
    pub up_sql: String,     // Internal only
    pub down_sql: String,   // Internal only
    pub visual_changes: Vec<VisualChange>,  // What user sees
}

pub enum VisualChange {
    CreateTable { name: String, columns: Vec<ColumnDef> },
    AddColumn { table: String, column: ColumnDef },
    // ... etc
}
```

**Dashboard shows:**
- "Added 'email' column to 'users' table"
- "Created 'orders' table with 5 columns"

**NOT shown:**
- `ALTER TABLE users ADD COLUMN email VARCHAR(255);`

---

## Query Execution Flow

```
User Action (Dashboard)
       │
       ▼
┌─────────────────┐
│ Visual Query    │
│ Builder         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Orbit Query DSL │  ← Converts to storage interface calls
│ (Abstract)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Storage Interface│
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌───────┐ ┌───────┐
│PostgreSQL│ │SQLite │  ← SQL generated internally
└───────┘ └───────┘
```

---

## Comparison: Original vs Abstract

| Aspect | Original (SQL-exposed) | Abstract (Convex-like) |
|--------|------------------------|------------------------|
| **Primary Interface** | SQL Editor | Visual Data Browser |
| **Power Users** | Write SQL | Use SDK directly |
| **Ad-hoc Queries** | SQL | Visual builder + saved views |
| **Schema Changes** | SQL migrations shown | Visual designer only |
| **Backend Lock-in** | High (SQL dialects) | None (abstracted) |
| **Security** | Risk (raw SQL) | Controlled (validated filters) |

---

## Benefits of Abstract Approach

1. **Backend Flexibility**
   - Start with SQLite, migrate to PostgreSQL later
   - No SQL dialect lock-in
   - Edge deployment with D1 works seamlessly

2. **Developer Experience**
   - Consistent SDK across all platforms
   - Visual tools for non-developers
   - No SQL knowledge required

3. **Security**
   - No SQL injection vectors
   - All queries validated through abstraction layer
   - Granular permissions on operations, not SQL

4. **Optimization**
   - Query planner can optimize without SQL rewriting
   - Caching works at abstraction level
   - Automatic index recommendations

---

## Implementation Notes

### File Changes Required

```
docs/14-frontend/
├── phases/
│   ├── phase-1-mvp.md          ← REMOVE SQL Editor section
│   ├── phase-1-mvp-abstract.md ← NEW: Visual data browser focus
│   └── phase-2-operations.md   ← MODIFY: Hide SQL, enhance query builder
├── features.md                 ← UPDATE: Remove SQL editor feature
└── ui-components.md            ← ADD: Query builder components
```

### API Changes

**Remove:**
- `POST /api/v1/admin/sql`
- SQL-related request/response types

**Add:**
- `POST /api/v1/admin/tables/{name}/query` - Visual query execution
- Query builder filter types
- Saved views endpoints

### Component Changes

**Remove:**
- `SqlEditor` component
- SQL syntax highlighting
- Query history for SQL

**Add:**
- `QueryBuilder` - Visual filter/sort UI
- `FilterChip` - Active filter display
- `SavedViews` - Named view management
- `DataRelationship` - Related record navigation

---

## Summary

This vision aligns Orbit with Convex's successful model:

- ✅ **No SQL exposure** to users
- ✅ **Visual data browser** for exploration
- ✅ **Rich SDK** for programmatic access
- ✅ **Query builder** for complex ad-hoc queries
- ✅ **Backend abstraction** - swap PG ↔ SQLite ↔ D1 anytime

**Trade-off:** Power users who love SQL might prefer Supabase. But most developers prefer the simplicity and safety of an abstract API.
