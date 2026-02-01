# Web UI Specification Gap Analysis & Issues

**Date:** 2026-02-01  
**Status:** Critical Review  
**Scope:** All Web UI Specifications

---

## Executive Summary

After comprehensive review of all 20 documentation files (~6,000 lines), I've identified **47 issues** categorized as:

| Category | Count | Severity |
|----------|-------|----------|
| Critical Gaps | 8 | 🔴 Must Fix |
| Inconsistencies | 12 | 🟡 Should Fix |
| Missing Details | 18 | 🟠 Nice to Have |
| Technical Issues | 9 | 🔵 Advisory |

**Overall Assessment:** Documentation is comprehensive (8.5/10) but has critical gaps in routing, security, data types, and testing that need immediate attention before implementation.

---

## 🔴 Critical Gaps (Must Fix)

### 1. Missing Route Definitions

**Issue:** No central route definition document exists.

**Gap:** While `phase-1-mvp.md` mentions routes like `/admin/login`, there's no comprehensive routing specification.

**What's Missing:**
```rust
// No central route spec exists
pub enum Route {
    Login,           // /admin/login
    Dashboard,       // /admin
    DataBrowser {    // /admin/data/:table?
        table: Option<String>,
        filters: Option<String>, // URL-encoded
    },
    QueryBuilder,    // /admin/query
    Users,           // /admin/users
    UserDetail {     // /admin/users/:id
        id: String,
    },
    Settings,        // /admin/settings
}
```

**Impact:** High - routing is fundamental to SPA

**Fix:** Create `ROUTING_SPECIFICATION.md`

---

### 2. No Security Specifications

**Issue:** Security is mentioned but not comprehensively specified.

**Gaps Identified:**
- No Content Security Policy (CSP) definition
- No XSS prevention strategy
- No CSRF protection details
- No input sanitization rules
- No session timeout specifications

**What's Missing:**
```rust
pub struct SecurityConfig {
    pub csp_policy: String,
    pub allowed_origins: Vec<String>,
    pub session_timeout_minutes: u64,
    pub max_login_attempts: usize,
    pub password_policy: PasswordPolicy,
}
```

**Impact:** Critical - security vulnerabilities possible

**Fix:** Create `SECURITY_SPECIFICATION.md`

---

### 3. Incomplete Data Type Handling

**Issue:** Data types listed but conversion/display logic not specified.

**Gap in `phase-1-mvp.md`:**
- How are different data types rendered in cells?
- What editors are used for each type?
- How are null values displayed?
- How are nested JSON/objects handled?

**What's Missing:**
```rust
pub enum DataTypeDisplay {
    Text { max_length: usize, truncate: bool },
    Number { decimals: usize, thousands_separator: bool },
    Boolean { true_label: String, false_label: String, icon_style: IconStyle },
    Timestamp { format: String, relative: bool, timezone: String },
    Json { collapsible: bool, max_depth: usize },
    Reference { display_field: String, link_to_record: bool },
    Enum { color_map: HashMap<String, String> },
}
```

**Impact:** High - affects core data browsing experience

**Fix:** Add to `phase-1-mvp.md` Section 1.3 or create `DATA_TYPES.md`

---

### 4. No Testing Strategy Document

**Issue:** Testing mentioned in `phase-1-mvp.md` but no comprehensive strategy.

**Gaps:**
- No unit testing patterns for Leptos components
- No E2E test setup instructions
- No accessibility testing approach
- No visual regression testing
- No performance testing benchmarks

**What's Missing:**
```rust
// Testing utilities not specified
pub struct TestUtils {
    pub render_component: fn(Component) -> TestRenderer,
    pub simulate_event: fn(Event) -> Result,
    pub wait_for: fn(condition) -> Result,
}
```

**Impact:** High - quality assurance at risk

**Fix:** Create `TESTING_STRATEGY.md`

---

### 5. Missing Icon Library Specification

**Issue:** Icons mentioned but no specification.

**Inconsistency:**
- `ui-components.md` says "Phosphor Icons or Lucide Icons"
- No decision on which to use
- No icon naming convention
- No custom icon specifications

**What's Missing:**
- Icon library decision
- Icon mapping table (action → icon name)
- Icon size specifications per context
- Icon color specifications

**Impact:** Medium - affects UI consistency

**Fix:** Add Icon Specification section to `ui-components.md`

---

### 6. No Data Validation Rules

**Issue:** Validation mentioned but rules not specified.

**Gap:** How are different data types validated?

**What's Missing:**
```rust
pub struct ValidationRules {
    pub text: TextValidation,
    pub number: NumberValidation,
    pub email: EmailValidation,
    pub url: UrlValidation,
    pub date: DateValidation,
}

pub struct TextValidation {
    pub min_length: Option<usize>,
    pub max_length: Option<usize>,
    pub pattern: Option<Regex>,
    pub forbidden_chars: Vec<char>,
}
```

**Impact:** Medium - data integrity at risk

**Fix:** Add to `phase-1-mvp.md` or `DATA_TYPES.md`

---

### 7. No Performance Budgets

**Issue:** Performance mentioned but no specific budgets.

**What's Missing:**
- Bundle size limits
- Load time targets
- Interaction response times
- Memory usage limits
- API response timeouts

**Impact:** Medium - performance issues possible

**Fix:** Add Performance Budgets section to `phase-1-mvp.md`

---

### 8. Missing Form Specifications

**Issue:** Forms mentioned but not comprehensively specified.

**Gap in `phase-1-mvp.md`:**
- New Row Form is mentioned but no detailed spec
- No form validation flow
- No error display specification
- No multi-step form pattern

**What's Missing:**
```rust
pub struct FormSpec {
    pub fields: Vec<FormField>,
    pub validation_strategy: ValidationStrategy, // Real-time vs on-submit
    pub error_display: ErrorDisplayMode,         // Inline vs summary
    pub submission_mode: SubmissionMode,         // Auto-save vs manual
}
```

**Impact:** Medium - affects data entry UX

**Fix:** Create `FORMS_SPECIFICATION.md` or expand Section 1.3

---

## 🟡 Inconsistencies (Should Fix)

### 9. Component Naming Inconsistency

**Issue:** Same component has different names across docs.

| Document | Name | Issue |
|----------|------|-------|
| `phase-1-mvp.md` | `conflict_modal.rs` | Uses snake_case |
| `ui-components.md` | `ConflictModal` | Uses PascalCase |
| `ERROR_HANDLING_SPEC.md` | `ConflictModal` | Uses PascalCase |

**Recommendation:** Standardize on PascalCase for component names in prose, snake_case for filenames.

---

### 10. Sidebar Sections Mismatch

**Issue:** Sidebar sections differ between documents.

**`phase-1-mvp.md`:**
```
📊 Dashboard (home)
🗃️ Data Browser
🔍 Query Builder
👥 Users
⚙️ Settings
```

**`ui-components.md`:**
```
Database (Tables, SQL, Schema)
Auth (Users, Roles, Settings)
Runtime (Functions, Schedules, Events)
Storage (Buckets, Files)
Observability (Logs, Metrics, Alerts)
Settings (Project, Team, API)
```

**Impact:** Confusion about navigation structure

**Fix:** Standardize on Phase 1 navigation only, add Phase 2 sections in `phase-2-operations.md`

---

### 11. Dependency Version Conflicts

**Issue:** Dependencies mentioned with different versions.

| Dependency | `phase-1-mvp.md` | Other Docs | Issue |
|------------|------------------|------------|-------|
| leptos | 0.8 | 0.8 | ✅ OK |
| gloo | 0.11 | - | Not in other docs |
| focus-trap | 0.2 | - | Only in error spec |
| aria-live | 0.1 | - | Only in a11y spec |

**Fix:** Create central `DEPENDENCIES.md` or `Cargo.toml` specification

---

### 12. Keyboard Shortcut Conflicts

**Issue:** Different shortcuts in different documents.

**`phase-1-mvp.md`:**
- `Cmd/Ctrl + \` - Toggle sidebar

**`ACCESSIBILITY_SPEC.md`:**
- Same shortcuts

**`BULK_OPERATIONS_SPEC.md`:**
- `Cmd/Ctrl + E` - Export selected (NEW, not in main spec)
- `Cmd/Ctrl + Shift + A` - Select all across pages

**Fix:** Centralize keyboard shortcuts in `KEYBOARD_SHORTCUTS.md`

---

### 13. Page Size Options Inconsistent

**Issue:** Different page size options listed.

**`phase-1-mvp.md`:**
- Page sizes: 25, 50, 100, 500

**`API_SPECIFICATIONS.md`:**
- Default: 50, Max: 500
- Query limit max: 1000

**Inconsistency:** What should the actual options be?

**Fix:** Standardize on [25, 50, 100, 500] with 50 default

---

### 14. Timeline Estimates Vary

**Issue:** Timeline estimates differ slightly.

| Document | Phase 1 | Phase 2 |
|----------|---------|---------|
| `phase-1-mvp.md` | 4-5 weeks | - |
| `IMPLEMENTATION_ROADMAP.md` | 4-5 weeks | 6-7 weeks |
| `REVIEW_AND_IMPROVEMENTS.md` | ~4 weeks | 6-7 weeks |

**Fix:** Standardize on "4-5 weeks" for Phase 1

---

### 15. Status Values Inconsistent

**Issue:** User status values differ.

**`API_SPECIFICATIONS.md`:**
```rust
pub enum UserStatus {
    Active,
    Disabled,
    Unverified,
}
```

**`phase-1-mvp.md`:**
- Mentions "Active, Disabled, Unverified" - matches ✅

**But in UI mockups:**
- Sometimes shows "inactive" vs "Disabled"

**Fix:** Standardize terminology

---

### 16. Color Token Mismatch

**Issue:** Color specifications differ.

**`phase-1-mvp.md`:**
- Primary: indigo-600
- Success: green-500
- Warning: yellow-500
- Error: red-500

**`ACCESSIBILITY_SPEC.md`:**
- No specific colors mentioned
- Only contrast ratios specified

**`MOBILE_UX_SPEC.md`:**
- No color specs

**Fix:** All documents should reference `ui-components.md` for colors

---

### 17. File Structure Inconsistency

**Issue:** Component directory structure differs.

**`phase-1-mvp.md`:**
```
components/
├── layout/
├── data/
├── query/
├── forms/
├── error/
├── feedback/
├── sync/
└── schema/
```

**`ui-components.md`:**
- Lists components by category, not directory structure

**Fix:** Ensure `ui-components.md` reflects actual planned structure

---

### 18. Missing Phase 2 API Endpoints

**Issue:** Phase 2 features have no API specifications.

**Gaps:**
- Schema designer APIs
- Function registry APIs
- File storage APIs
- Log stream APIs
- Metrics APIs

**Fix:** Add Phase 2 endpoints to `API_SPECIFICATIONS.md`

---

### 19. WebSocket Specification Incomplete

**Issue:** WebSocket mentioned but not fully specified.

**In `API_SPECIFICATIONS.md`:**
- Connection URL shown
- Basic message types listed

**Gaps:**
- No reconnection strategy
- No heartbeat/ping-pong spec
- No subscription management
- No error handling for WebSocket

**Fix:** Expand WebSocket section in `API_SPECIFICATIONS.md`

---

### 20. Duplicate Requirements

**Issue:** REQ-1.3.13 appears twice in `phase-1-mvp.md`:
- Line 190: "REQ-1.3.13: All operations through visual UI..."
- Line 205: "REQ-1.3.13: Changes saved immediately on blur..."

**Fix:** Renumber second one to REQ-1.3.14

---

## 🟠 Missing Details (Nice to Have)

### 21. No Date/Time Format Specifications

**Issue:** Date/time formats mentioned but not specified.

**What's Missing:**
- Default date format (ISO 8601? Local?)
- Timezone handling
- Relative time thresholds ("2 hours ago" vs "Jan 15, 2024")

**Fix:** Add to `phase-1-mvp.md` Section 1.3

---

### 22. No Search/Filter Details

**Issue:** Global search mentioned but not specified.

**What's Missing:**
- Search indexing strategy
- Search result ranking
- Fuzzy matching rules
- Search scopes (tables, users, functions)

**Fix:** Add Search section to `phase-1-mvp.md`

---

### 23. Missing Pagination Component Spec

**Issue:** Pagination mentioned but component not specified.

**What's Missing:**
- Pagination component props
- Pagination UI variants
- Mobile pagination behavior

**Fix:** Add to `ui-components.md`

---

### 24. No Empty State Specifications

**Issue:** Empty tables mentioned but designs not specified.

**What's Missing:**
- Empty state illustrations/icons
- Empty state messaging
- Call-to-action buttons

**Fix:** Add EmptyState component to `ui-components.md`

---

### 25. Missing Loading State Specifications

**Issue:** Loading mentioned but patterns not fully specified.

**What's Missing:**
- Skeleton screen specifications
- Spinner variants
- Progress bar specifications
- Stale-while-revalidate pattern

**Fix:** Expand LoadingStates section in `ui-components.md`

---

### 26. No Notification Queue Spec

**Issue:** Toasts mentioned but queue management not specified.

**What's Missing:**
- Max concurrent toasts
- Toast stacking behavior
- Toast priority system

**Fix:** Add to `ERROR_HANDLING_SPEC.md` or `ui-components.md`

---

### 27. Missing Onboarding Flow

**Issue:** First-time user experience not specified.

**What's Missing:**
- Welcome modal
- Feature tour
- Sample data option
- Tooltips for new features

**Fix:** Create `ONBOARDING_SPECIFICATION.md` (Phase 2)

---

### 28. No Undo/Redo Specification

**Issue:** Undo mentioned for edits but not specified.

**What's Missing:**
- Undo stack depth
- Undoable operations list
- Keyboard shortcuts (Cmd+Z)
- Visual feedback for undo

**Fix:** Add to `phase-1-mvp.md`

---

### 29. Missing File Upload Specifications

**Issue:** File upload mentioned but not specified.

**What's Missing:**
- Upload component spec
- Drag-and-drop behavior
- Progress indication
- File type validation
- File size limits

**Fix:** Add to Phase 2 specifications

---

### 30. No Chart Component Library Decision

**Issue:** Charts mentioned but library not selected.

**`ui-components.md`:**
- "ChartWidget - Reusable chart component using a Rust charting library"

**Gaps:**
- Which chart library? (plotters?)
- Chart interactivity specs
- Responsive chart behavior

**Fix:** Research and specify chart library

---

### 31. Missing Breadcrumb Specifications

**Issue:** Breadcrumbs mentioned but not specified.

**What's Missing:**
- Breadcrumb component props
- Dynamic breadcrumb generation
- Mobile breadcrumb behavior

**Fix:** Add Breadcrumb component to `ui-components.md`

---

### 32. No Context Menu Specifications

**Issue:** Context menus mentioned (right-click) but not specified.

**What's Missing:**
- Context menu component
- Menu item types
- Keyboard navigation for menus

**Fix:** Add to `ui-components.md`

---

### 33. Missing Tooltip Specifications

**Issue:** Tooltips mentioned but not specified.

**What's Missing:**
- Tooltip component
- Tooltip positioning
- Delay/show-hide behavior
- Rich tooltip content

**Fix:** Add Tooltip component to `ui-components.md`

---

### 34. No Animation Specifications

**Issue:** Animations mentioned but not specified.

**What's Missing:**
- Animation durations
- Easing functions
- Animation triggers
- Reduced motion fallbacks

**Fix:** Add Animation section to `ui-components.md`

---

### 35. Missing Logging/Analytics Spec

**Issue:** Error reporting to Sentry mentioned but not specified.

**What's Missing:**
- Analytics events to track
- Logging levels
- Privacy considerations

**Fix:** Create `ANALYTICS_SPECIFICATION.md`

---

### 36. No Browser Support Matrix

**Issue:** Browser compatibility not specified.

**What's Missing:**
- Minimum browser versions
- Feature detection strategy
- Polyfill requirements

**Fix:** Add Browser Support section to `README.md`

---

### 37. Missing i18n/Localization Spec

**Issue:** All text is English, no i18n strategy.

**What's Missing:**
- String externalization
- Locale detection
- RTL support

**Fix:** Create `I18N_SPECIFICATION.md` (Phase 2/3)

---

### 38. No Print Stylesheet Specifications

**Issue:** Printing not considered.

**What's Missing:**
- Print-specific styles
- Page break handling
- Print-optimized layouts

**Fix:** Add to `ui-components.md` (low priority)

---

## 🔵 Technical Issues (Advisory)

### 39. Leptos 0.8 Compatibility

**Issue:** Some patterns may not work with Leptos 0.8.

**Potential Issues:**
- `create_rw_signal` vs `create_signal` naming
- Context API usage
- Effect cleanup patterns

**Fix:** Review against Leptos 0.8 documentation before implementation

---

### 40. WASM Bundle Size Concerns

**Issue:** Monaco Editor mentioned for JSON editing.

**Concern:** Monaco is very large (~3MB)

**Recommendation:** Consider lighter alternatives:
- CodeMirror 6 (~500KB)
- Ace Editor (~300KB)
- Simple textarea with syntax highlighting

**Fix:** Evaluate and decide in `ui-components.md`

---

### 41. localStorage Capacity Limits

**Issue:** Mutation queue persisted to localStorage.

**Concern:** localStorage has 5-10MB limit

**Recommendation:** 
- Add queue size limits
- Implement IndexedDB for larger storage
- Add queue pruning strategy

**Fix:** Update `STATE_MANAGEMENT.md`

---

### 42. Focus Trap Implementation Complexity

**Issue:** Focus trap specified but implementation in Leptos not trivial.

**Concern:** May need external library or custom implementation

**Recommendation:** Research `focus-trap` crate WASM compatibility

**Fix:** Add implementation notes to `ACCESSIBILITY_SPEC.md`

---

### 43. Broadcast Channel Compatibility

**Issue:** Tab sync uses BroadcastChannel.

**Concern:** Not supported in Safari < 15.4

**Recommendation:** Add fallback using `localStorage` events

**Fix:** Update `STATE_MANAGEMENT.md`

---

### 44. DateTime Handling Complexity

**Issue:** DateTime picker with timezone awareness.

**Concern:** Timezone handling in WASM/Rust is complex

**Recommendation:** 
- Use `chrono-tz` crate
- Consider using browser's native picker where possible

**Fix:** Add implementation notes to `ui-components.md`

---

### 45. Virtual Scrolling Not Specified

**Issue:** Virtual scrolling mentioned but not detailed.

**Concern:** Complex to implement from scratch

**Recommendation:** 
- Specify library to use (if any)
- Or provide detailed implementation pattern

**Fix:** Add to Phase 2 specifications

---

### 46. WebSocket Reconnection Strategy

**Issue:** WebSocket reconnection mentioned but not specified.

**Concern:** Need robust reconnection logic

**Recommendation:** 
- Exponential backoff for reconnections
- Max reconnection attempts
- Fallback to polling

**Fix:** Add to `API_SPECIFICATIONS.md`

---

### 47. Image Upload/Processing

**Issue:** Image preview mentioned but processing not specified.

**Concern:** Client-side image processing in WASM

**Recommendation:** 
- Use browser's FileReader API
- Consider image compression before upload

**Fix:** Add to Phase 2 specifications

---

## Summary Table

| ID | Issue | Severity | Document | Fix Priority |
|----|-------|----------|----------|--------------|
| 1 | Missing Route Definitions | 🔴 Critical | New | Immediate |
| 2 | No Security Specifications | 🔴 Critical | New | Immediate |
| 3 | Incomplete Data Type Handling | 🔴 Critical | phase-1-mvp.md | Immediate |
| 4 | No Testing Strategy | 🔴 Critical | New | Immediate |
| 5 | Missing Icon Library Spec | 🔴 Critical | ui-components.md | Week 1 |
| 6 | No Data Validation Rules | 🔴 Critical | phase-1-mvp.md | Week 1 |
| 7 | No Performance Budgets | 🔴 Critical | phase-1-mvp.md | Week 1 |
| 8 | Missing Form Specifications | 🔴 Critical | New | Week 1 |
| 9 | Component Naming Inconsistency | 🟡 Medium | All | Week 1 |
| 10 | Sidebar Sections Mismatch | 🟡 Medium | phase-1-mvp.md | Week 1 |
| 11 | Dependency Version Conflicts | 🟡 Medium | phase-1-mvp.md | Week 1 |
| 12 | Keyboard Shortcut Conflicts | 🟡 Medium | All | Week 1 |
| 13 | Page Size Options Inconsistent | 🟡 Medium | API_SPECIFICATIONS.md | Week 1 |
| 14 | Timeline Estimates Vary | 🟡 Medium | All | Week 1 |
| 15 | Status Values Inconsistent | 🟡 Medium | API_SPECIFICATIONS.md | Week 1 |
| 16 | Color Token Mismatch | 🟡 Medium | All | Week 1 |
| 17 | File Structure Inconsistency | 🟡 Medium | ui-components.md | Week 1 |
| 18 | Missing Phase 2 API Endpoints | 🟡 Medium | API_SPECIFICATIONS.md | Phase 2 |
| 19 | WebSocket Specification Incomplete | 🟡 Medium | API_SPECIFICATIONS.md | Week 2 |
| 20 | Duplicate Requirements | 🟡 Medium | phase-1-mvp.md | Immediate |
| 21-38 | Various Missing Details | 🟠 Low | Various | Ongoing |
| 39-47 | Technical Issues | 🔵 Advisory | Various | As needed |

---

## Recommended Action Plan

### Immediate (Before Implementation)

1. **Create Missing Documents:**
   - `ROUTING_SPECIFICATION.md`
   - `SECURITY_SPECIFICATION.md`
   - `TESTING_STRATEGY.md`
   - `FORMS_SPECIFICATION.md`

2. **Fix Critical Issues:**
   - Fix duplicate requirement REQ-1.3.13
   - Add data type handling to `phase-1-mvp.md`
   - Add performance budgets to `phase-1-mvp.md`
   - Add icon specification to `ui-components.md`

### Week 1 (Implementation Start)

3. **Resolve Inconsistencies:**
   - Standardize component naming
   - Align sidebar sections
   - Create dependency manifest
   - Centralize keyboard shortcuts

4. **Add Missing Details:**
   - Date/time formats
   - Search specifications
   - Pagination component
   - Empty states

### Ongoing

5. **Phase 2 Preparation:**
   - Add Phase 2 API endpoints
   - Complete WebSocket specs
   - Specify chart library
   - Add file upload specs

---

## Conclusion

The specifications are **comprehensive and well-structured** but require attention to **8 critical gaps** and **12 inconsistencies** before implementation begins. Addressing these issues will ensure:

- Consistent implementation
- No security vulnerabilities
- Clear testing approach
- Maintainable codebase

**Estimated effort to fix:** 2-3 days of documentation work

**Recommendation:** Complete critical fixes before starting implementation.
