# UI Component Specifications

This document defines the specific UI components needed for the Orbit Admin Dashboard, organized by feature area.

## Component Library Strategy

The dashboard will use:
- **Tailwind CSS** for styling
- **Leptos 0.8** components
- **Phosphor Icons** (`leptos_icons` crate) for iconography
- Custom components built on top of headless UI primitives where needed

### Icon Library

**Decision:** Phosphor Icons

**Rationale:**
- Excellent Rust support via `leptos_icons` crate
- Consistent, modern design language
- Large icon set (7000+ icons across weights)
- Variable font weight support (Thin → Bold)
- Good accessibility support
- Smaller bundle size than alternatives

**Alternative:** Lucide Icons (fallback if Phosphor has gaps)

---

## Icon Usage Guidelines

### Icon Mapping

| Action/Concept | Icon Name | Weight | Usage |
|----------------|-----------|--------|-------|
| Add/Create | Plus | Regular | Buttons, FABs |
| Edit | PencilSimple | Regular | Row actions |
| Delete | Trash | Regular | Danger actions |
| Save | FloppyDisk | Regular | Save buttons |
| Cancel | X | Regular | Cancel/close |
| Search | MagnifyingGlass | Regular | Search inputs |
| Filter | Faders | Regular | Filter buttons |
| Sort | ArrowsDownUp | Regular | Sort headers |
| Settings | Gear | Regular | Settings links |
| User | User | Regular | User avatars |
| Menu | List | Regular | Mobile nav |
| Refresh | ArrowClockwise | Regular | Refresh actions |
| Download | DownloadSimple | Regular | Export actions |
| Upload | UploadSimple | Regular | Import actions |
| Warning | Warning | Regular | Alerts |
| Error | XCircle | Fill | Error states |
| Success | CheckCircle | Fill | Success states |
| Info | Info | Regular | Info messages |
| Loading | Spinner | Regular | Loading states |
| Connection Online | WifiHigh | Fill | Connected |
| Connection Offline | WifiSlash | Fill | Disconnected |
| Live | Pulse | Fill | Real-time indicator |
| Database | Database | Regular | Data sections |
| Code | Code | Regular | Query builder |
| Chart | ChartLineUp | Regular | Metrics |
| Calendar | Calendar | Regular | Date pickers |
| Clock | Clock | Regular | Timestamps |
| Lock | LockKey | Regular | Security |
| Logout | SignOut | Regular | Logout action |
| More | DotsThree | Regular | Overflow menus |
| Expand | CaretDown | Regular | Expandable sections |
| Collapse | CaretUp | Regular | Collapsible sections |
| External Link | ArrowSquareOut | Regular | External links |
| Copy | Copy | Regular | Copy to clipboard |
| Chevron Right | CaretRight | Regular | Navigation |
| Chevron Left | CaretLeft | Regular | Navigation |

### Icon Sizes

| Context | Size (px) | Tailwind Class |
|---------|-----------|----------------|
| Inline with text | 16 | `w-4 h-4` |
| Buttons, inputs | 20 | `w-5 h-5` |
| Navigation items | 24 | `w-6 h-6` |
| Feature icons | 32 | `w-8 h-8` |
| Empty states | 48 | `w-12 h-12` |
| Illustrations | 64 | `w-16 h-16` |

### Icon Colors

| State | Color | Usage |
|-------|-------|-------|
| Default | `text-gray-500` | Inactive icons |
| Hover | `text-gray-700` | Hovered icons |
| Active | `text-indigo-600` | Selected/active |
| Disabled | `text-gray-300` | Disabled state |
| Error | `text-red-500` | Error states |
| Success | `text-green-500` | Success states |
| Warning | `text-yellow-500` | Warning states |

### Icon Component

```rust
use leptos_icons::Icon;

#[component]
pub fn AppIcon(
    #[prop(into)]
    icon: icondata::Icon,
    #[prop(optional)]
    size: IconSize,
    #[prop(optional)]
    class: String,
) -> impl IntoView {
    let size_class = match size {
        IconSize::Small => "w-4 h-4",
        IconSize::Medium => "w-5 h-5",
        IconSize::Large => "w-6 h-6",
    };
    
    view! {
        <Icon
            icon={icon}
            class={format!("{} {}", size_class, class)}
        />
    }
}

// Usage
view! {
    <AppIcon icon={icondata::AiPlusOutlined} size={IconSize::Medium} />
}
```

---

## Core Layout Components

### AppShell

Main application container with responsive layout.

```rust
// Pseudo-code structure
pub struct AppShellProps {
    pub sidebar: HtmlElement,
    pub header: HtmlElement,
    pub content: HtmlElement,
    pub sidebar_collapsed: bool,
}
```

**Features:**
- Collapsible sidebar (persistent state)
- Mobile drawer mode
- Header with global search, notifications, user menu
- Breadcrumb integration

### Sidebar

Navigation sidebar with sections.

**Sections:**
- Database (Tables, SQL, Schema)
- Auth (Users, Roles, Settings)
- Runtime (Functions, Schedules, Events)
- Storage (Buckets, Files)
- Observability (Logs, Metrics, Alerts)
- Settings (Project, Team, API)

**Components:**
- `NavSection` - Collapsible group
- `NavItem` - Individual link with icon
- `NavBadge` - Count/status indicator

### DataTable

Universal table component for data display.

**Props:**
```rust
pub struct DataTableProps<T> {
    pub columns: Vec<ColumnDef<T>>,
    pub data: Vec<T>,
    pub pagination: PaginationConfig,
    pub sorting: SortingConfig,
    pub filtering: FilteringConfig,
    pub selection: SelectionConfig,  // Multi-select
    pub on_row_click: Option<Callback<T>>,
    pub actions: Vec<RowAction<T>>,
}
```

**Features:**
- Virtual scrolling for large datasets
- Column resizing
- Column reordering (drag-drop)
- Frozen columns
- Expandable rows (for relationships)
- Inline editing
- Bulk actions toolbar

### QueryPanel

Resizable split panel for query interface.

**Layout:**
```
┌─────────────────────────────────────────┐
│  Editor                                 │
│  ┌─────────────────────────────────┐    │
│  │ SELECT * FROM users            │    │
│  │ WHERE created > '2024-01-01'   │    │
│  │ ORDER BY created DESC          │    │
│  └─────────────────────────────────┘    │
├─────────────────────────────────────────┤
│  [▲▼] Drag to resize                   │
├─────────────────────────────────────────┤
│  Results                                │
│  ┌───────────────────────────────────┐  │
│  │ id │ name  │ email       │ created│  │
│  ├────┼───────┼─────────────┼────────┤  │
│  │ 1  │ Alice │ a@ex.com    │ ...    │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

---

## Data Input Components

### FieldInput

Universal input component that renders based on data type.

```rust
pub enum FieldType {
    Text { max_length: Option<usize> },
    Number { min: Option<f64>, max: Option<f64>, step: Option<f64> },
    Boolean,
    DateTime { timezone: String },
    Json { schema: Option<JsonSchema> },
    Reference { table: String, display_field: String },
    Enum { options: Vec<String> },
    File { accept: Vec<String>, max_size: usize },
    Vector { dimensions: usize },
}
```

### JsonEditor

Monaco-based or custom JSON editor with:
- Syntax highlighting
- Schema validation
- Collapsible sections
- Format/beautify buttons

### ReferenceSelector

Foreign key selection with:
- Searchable dropdown
- Recent selections
- "Create new" inline option
- Display of related record preview

### DateTimePicker

Timezone-aware datetime input:
- Calendar widget
- Time selection
- Timezone dropdown
- "Now" button
- Relative time display ("2 hours ago")

---

## Visualization Components

### ChartWidget

Reusable chart component using a Rust charting library.

**Types:**
- Line chart (time series)
- Bar chart (comparisons)
- Area chart (cumulative)
- Pie/Donut chart (distributions)
- Metric card (single value + trend)

**Props:**
```rust
pub struct ChartProps {
    pub chart_type: ChartType,
    pub data: Vec<DataPoint>,
    pub x_axis: AxisConfig,
    pub y_axis: AxisConfig,
    pub title: String,
    pub timeframe: TimeRange,
}
```

### LogStream

Real-time log viewer with:
- Auto-scroll toggle
- Log level filtering (ERROR, WARN, INFO, DEBUG)
- Full-text search
- Timestamp formatting
- JSON field expansion
- Syntax highlighting for structured logs

### MetricsGrid

Dashboard layout for metrics:
- Configurable grid layout
- Drag-drop rearrangement
- Auto-refresh intervals
- Alert indicators

---

## Specialized Components

### SchemaGraph

Visual schema relationship diagram:
- Tables as nodes
- Foreign keys as edges
- Zoom/pan
- Click to navigate
- Export as PNG/SVG

### FunctionTester

Interactive function testing UI:
```
┌─────────────────────────────────────────┐
│ Function: createUser                    │
├─────────────────────────────────────────┤
│ Arguments:                              │
│ ┌─────────────────────────────────────┐ │
│ │ {                                   │ │
│ │   "name": "[Alice            ]",   │ │
│ │   "email": "[alice@ex.com    ]",   │ │
│ │   "role": "[admin ▼]"               │ │
│ │ }                                   │ │
│ └─────────────────────────────────────┘ │
│ [Format JSON] [Clear] [Run Function]    │
├─────────────────────────────────────────┤
│ Result:                                 │
│ ┌─────────────────────────────────────┐ │
│ │ { "id": "123", "createdAt": ... }   │ │
│ └─────────────────────────────────────┘ │
│ Duration: 45ms | Status: ✅ Success      │
└─────────────────────────────────────────┘
```

### FileBrowser

File manager interface:
- Folder tree navigation
- File list with thumbnails
- Drag-drop upload zone
- Context menus (download, delete, rename)
- Path breadcrumb
- Storage usage bar

### UserCard

User profile summary:
- Avatar + name
- Email verification status
- MFA status indicator
- Provider icons (Google, GitHub, etc.)
- Quick actions (impersonate, disable, delete)
- Recent activity timeline

### CronBuilder

Visual cron expression builder:
- Minute/hour/day/month/day-of-week selectors
- Common presets ("Every hour", "Daily at 9am")
- Next execution preview
- Human-readable description

### InsightsPanel

Health insights display with recommendations:
```
┌─────────────────────────────────────────┐
│ 🏥 Health Insights                      │
├─────────────────────────────────────────┤
│                                         │
│ 🔴 High Cache Miss Rate                 │
│ Function `getUser` has 15% hit rate     │
│ [View Details]                          │
│                                         │
│ 🟡 High Document Reads                  │
│ `bulkUpdate` reads 45MB per call        │
│ [View Details]                          │
│                                         │
└─────────────────────────────────────────┘
```

### CacheMetricsCard

Per-function cache analytics:
```
┌─────────────────────────────────────────┐
│ Cache: getUserProfile         [24h ▼]  │
├─────────────────────────────────────────┤
│                                         │
│     85% ████████████████████░░░░░░░░   │
│        Cache Hit Rate                   │
│                                         │
│ Hits: 10.6k    Misses: 1.9k             │
│ Invalidations: 42                       │
│                                         │
│ [View Full Analytics]                   │
└─────────────────────────────────────────┘
```

### QueryRunner

SDK-based query editor (NOT SQL):
```
┌─────────────────────────────────────────┐
│ Custom Query                            │
├─────────────────────────────────────────┤
│ ┌─────────────────────────────────────┐ │
│ │ const users = await db              │ │
│ │   .query("users")                   │ │
│ │   .filter(u => u.status.eq("active"))│ │
│ │   .take(10);                        │ │
│ │ return users;                       │ │
│ └─────────────────────────────────────┘ │
│ [Run] [Save Snippet]                    │
├─────────────────────────────────────────┤
│ Results (12.4ms):                       │
│ ┌───────────────────────────────────┐   │
│ │ id │ name  │ status │ createdAt   │   │
│ ├────┼───────┼────────┼─────────────┤   │
│ │ 1  │ Alice │ active │ 2h ago      │   │
│ └───────────────────────────────────┘   │
│ Cache: Miss | Dependencies: users       │
└─────────────────────────────────────────┘
```

### InsightBreakdown

Detailed issue analysis:
- Impact charts over time
- Affected invocations table
- Recommended fixes with code examples
- Related documentation links

---

## Feedback Components

### Toast Notifications

Global notification system:
- Success (green)
- Error (red)
- Warning (yellow)
- Info (blue)
- Loading (spinner)
- Auto-dismiss with progress bar

### ConfirmationModal

Action confirmation dialogs:
- Descriptive title
- Consequence warning
- Confirm/Cancel buttons
- Keyboard shortcuts (Enter/Escape)

### LoadingStates

Various loading indicators:
- Skeleton screens for tables
- Spinner for buttons
- Progress bar for uploads
- Full-page loading overlay

---

## Component Specifications Summary

| Component | Library/Custom | Complexity | Priority |
|-----------|----------------|------------|----------|
| AppShell | Custom | Medium | P0 |
| Sidebar | Custom | Medium | P0 |
| DataTable | Custom | High | P0 |
| QueryPanel | Custom | Medium | P0 |
| FieldInput | Custom | High | P0 |
| JsonEditor | Monaco/Custom | High | P1 |
| ChartWidget | Custom + Chart lib | Medium | P1 |
| LogStream | Custom | Medium | P0 |
| SchemaGraph | D3/Custom | High | P2 |
| FunctionTester | Custom | Medium | P1 |
| **ErrorBoundary** | Custom | Medium | **P0** |
| **RetryButton** | Custom | Low | **P0** |
| **OfflineIndicator** | Custom | Medium | **P0** |
| **ConflictModal** | Custom | Medium | **P0** |
| **Toast** | Custom | Low | **P0** |
| **SkipLink** | Custom | Low | **P0** |
| **FocusTrap** | Custom | Medium | **P0** |
| **InsightsPanel** | Custom | Medium | **P1** |
| **CacheMetricsCard** | Custom + Chart lib | Medium | **P1** |
| **QueryRunner** | Monaco/Custom | High | **P1** |
| **InsightBreakdown** | Custom + Chart lib | Medium | **P2** |
| FileBrowser | Custom | Medium | P1 |
| UserCard | Custom | Low | P1 |
| CronBuilder | Custom | Medium | P2 |

---

## Responsive Breakpoints

| Breakpoint | Width | Layout Changes |
|------------|-------|----------------|
| Mobile | < 640px | Sidebar as drawer, single column |
| Tablet | 640-1024px | Collapsed sidebar, responsive tables |
| Desktop | > 1024px | Full sidebar, multi-column layouts |
| Wide | > 1440px | Expanded content area, side panels |

---

## Accessibility Requirements

All components must meet WCAG 2.1 AA standards:

### Keyboard Navigation
- All interactive elements must be keyboard accessible
- Logical tab order through the page
- Arrow key navigation for complex components (grids, lists)
- Escape key closes modals and cancels operations
- Keyboard shortcuts for common actions

### Focus Management
- Visible focus indicators on all focusable elements
- Focus trap in modals (Tab cycles within modal)
- Return focus to trigger element on modal close
- Skip links for keyboard users ("Skip to main content")

### Screen Reader Support
- ARIA labels on icon-only buttons and complex components
- `aria-describedby` linking help text to inputs
- Live regions for dynamic content announcements
- Semantic HTML structure (buttons not divs, etc.)

### Visual Design
- 4.5:1 contrast ratio for normal text
- 3:1 contrast ratio for large text and UI components
- Never rely on color alone (always pair with icon/text)
- Support for high contrast mode (`prefers-contrast`)

### Motion
- Respect `prefers-reduced-motion` media query
- Provide alternative indicators for motion-based feedback
- Keep essential animations (loading spinners) subtle

### Component-Specific A11y

| Component | Key A11y Requirements |
|-----------|----------------------|
| DataTable | `role="grid"`, arrow navigation, selection announcements |
| Modal | `role="dialog"`, focus trap, Escape to close |
| Toast | `role="status"`, polite announcements |
| Form inputs | Associated labels, error messages, required indicators |
| Query Builder | Filter group labels, remove button labels |

### Testing Checklist
- [ ] Navigate entire app using only keyboard
- [ ] Verify all interactive elements have focus indicators
- [ ] Test with screen reader (NVDA, VoiceOver, JAWS)
- [ ] Verify color contrast with automated tool
- [ ] Test with 200% zoom
- [ ] Test with high contrast mode
- [ ] Test with reduced motion preference
