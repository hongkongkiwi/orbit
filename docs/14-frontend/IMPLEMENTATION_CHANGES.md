# Frontend Implementation Changes: Abstract Data Vision

**Date:** 2026-02-01  
**Status:** Specs Updated  

---

## Summary of Changes

To align with the vision of being **SQL-abstracted like Convex** (rather than SQL-exposed like Supabase), the following changes were made to the frontend specifications:

---

## Files Modified

### 1. `/docs/14-frontend/phases/phase-1-mvp.md`

**Changes:**
- ✅ Renamed "Table Browser" → "Data Browser (Visual)"
- ✅ Replaced "SQL Editor" section with "Visual Query Builder" section
- ✅ Updated sidebar navigation: `🔍 SQL Editor` → `🔍 Query Builder`
- ✅ Removed SQL execution endpoint from API table
- ✅ Added visual filter types and query builder structures
- ✅ Updated timeline: SQL Editor (3 days) → Query Builder (4 days)
- ✅ Updated testing strategy: SQL query execution → Visual query builder
- ✅ Updated open questions to remove SQL references

**Key Additions:**
```rust
pub struct VisualFilter {
    field: String,
    operator: FilterOperator,  // eq, ne, gt, contains, etc
    value: Value,
}

pub enum FilterOperator {
    Eq, Ne, Gt, Gte, Lt, Lte,
    Contains, StartsWith, EndsWith,
    In, NotIn, IsNull, IsNotNull,
}
```

### 2. `/docs/14-frontend/features.md`

**Changes:**
- ✅ Updated sidebar ASCII art: `🗃️ Tables` → `🗃️ Data`, `🔍 SQL` → `🔍 Query`
- ✅ Replaced "SQL Editor" feature table with "Visual Query Builder"
- ✅ Updated comparison matrix: `SQL Editor` → `Visual Query Builder`
- ✅ Updated Phase 1 features list
- ✅ Added note: "No SQL editor. All queries constructed visually or through the SDK."

### 3. `/docs/comparisons/ui_feature_comparison.md`

**Changes:**
- ✅ Updated Section 2.2: "SQL Editor" → "Visual Query Builder (Instead of SQL)"
- ✅ Updated coverage summary
- ✅ Updated "Orbit Exceeds Competitors In" section
- ✅ Added point about backend abstraction

### 4. `/docs/comparisons/competitive_landscape.md`

**Changes:**
- ✅ Updated: `Raw SQL | ✅ Actions only` → `Raw SQL | ❌ Abstracted`
- ✅ Updated: `Schema Management | ✅ DSL + SQL` → `Schema Management | ✅ Visual DSL`
- ✅ Updated Supabase weakness from "Limited query caching" → "SQL complexity"
- ✅ Updated positioning statement to remove "true SQL queries"

### 5. `/docs/comparisons/quick_reference.md`

**Changes:**
- ✅ Updated: `SQL | ✅` → `Visual Query | ✅`
- ✅ Updated: `Dashboard | 📝` → `Dashboard | 📝 (Visual, no SQL)`
- ✅ Updated database description to emphasize abstraction

---

## New Files Created

### 1. `/docs/14-frontend/ABSTRACT_DATA_VISION.md`

Comprehensive document explaining:
- Core philosophy (SQL-free developer experience)
- Data access patterns (SDK + Visual, no SQL)
- Dashboard changes from original spec
- Revised Phase 1 & Phase 2 plans
- Query execution flow diagram
- Comparison: Original vs Abstract approach
- Benefits (backend flexibility, security, optimization)

---

## What This Means for Implementation

### UI Components to Build

**Instead of:**
- ~~`SqlEditor`~~ - Monaco/CodeMirror with SQL syntax
- ~~`SqlResults`~~ - SQL query results display
- ~~`QueryHistory`~~ - SQL query history sidebar

**Build:**
- ✅ `QueryBuilder` - Visual filter/sort interface
- ✅ `FilterChip` - Active filter display with remove button
- ✅ `FilterBuilder` - Add/edit filter modal
- ✅ `SortControl` - Multi-column sort configuration
- ✅ `SavedViews` - Named view management

### API Endpoints

**Remove:**
- ~~`POST /api/v1/admin/sql`~~ - SQL execution

**Add:**
- ✅ `POST /api/v1/admin/tables/{name}/query` - Visual query execution
- ✅ `GET/POST /api/v1/admin/views` - Saved views CRUD

### Navigation Structure

**Before:**
```
📊 Dashboard
🗃️ Tables
🔍 SQL Editor  ← REMOVED
👥 Users
⚙️ Settings
```

**After:**
```
📊 Dashboard
🗃️ Data Browser
🔍 Query Builder ← NEW
👥 Users
⚙️ Settings
```

---

## Technical Architecture

### Query Execution Flow

```
User Action (Dashboard)
       │
       ▼
┌─────────────────┐
│ Visual Query    │  User clicks filters, sort, etc
│ Builder         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ POST /query     │  Filter[] + Sort[] sent to API
│ JSON Payload    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Orbit Query DSL │  Backend converts to storage calls
│ (Rust)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Storage Interface│ Abstract interface
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌───────┐ ┌───────┐
│PostgreSQL│ │SQLite │  SQL generated internally
└───────┘ └───────┘
```

### Example Filter JSON

```json
{
  "table": "users",
  "filters": [
    {
      "field": "status",
      "operator": "eq",
      "value": "active"
    },
    {
      "field": "created_at",
      "operator": "gt",
      "value": "2024-01-01T00:00:00Z"
    }
  ],
  "sort": [
    {
      "field": "created_at",
      "direction": "desc"
    }
  ],
  "limit": 50,
  "offset": 0
}
```

---

## Benefits of This Approach

1. **Backend Portability**
   - Users can't write PostgreSQL-specific SQL
   - Easy to migrate from SQLite → PostgreSQL → D1
   - No dialect lock-in

2. **Security**
   - No SQL injection possible
   - All inputs validated against schema
   - Granular permissions on operations

3. **Developer Experience**
   - Non-developers can query data
   - No SQL knowledge required
   - Consistent SDK across platforms

4. **Optimization Opportunities**
   - Query planner can optimize at abstraction layer
   - Automatic caching based on query patterns
   - Index recommendations from visual queries

---

## Trade-offs

### What We Lose
- Power users can't write complex SQL ad-hoc
- No COPY/PASTE of SQL from StackOverflow
- No direct database introspection

### What We Gain
- Backend abstraction (swappable)
- Better security model
- Simpler UI (no SQL editor needed)
- Non-developer friendly

### Mitigation
- Rich SDK for complex queries
- Visual query builder for joins/aggregations
- Export to analyze in external tools if needed

---

## Next Steps

1. ✅ Specs updated (DONE)
2. 📝 Update storage interface docs to emphasize abstraction
3. 📝 Update SDK docs to show query patterns
4. 🔄 Begin implementation with visual data browser
5. 🔄 Build query builder UI components

---

## Questions?

Key decisions to confirm:

1. Should the query builder support joins in Phase 1 or Phase 2?
2. How advanced should saved views be (filters only, or include joins)?
3. Should we provide a "raw query" escape hatch for emergencies?
   - Recommendation: No, keep it fully abstracted
   - Alternative: Direct database access outside Orbit UI
