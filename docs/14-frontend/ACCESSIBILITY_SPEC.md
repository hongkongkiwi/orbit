# Accessibility (A11y) Specification

**Status:** Recommended Addition  
**Priority:** Critical  
**Phase:** MVP (Phase 1)

---

## Overview

WCAG 2.1 AA compliance specifications for the Orbit Admin Dashboard.

---

## 1. Keyboard Navigation

### 1.1 Global Shortcuts

| Shortcut | Action |
|----------|--------|
| `Tab` | Move to next focusable element |
| `Shift + Tab` | Move to previous focusable element |
| `Enter` | Activate button or link |
| `Space` | Toggle checkbox or expand/collapse |
| `Escape` | Close modal or cancel operation |
| `Cmd/Ctrl + K` | Open command palette |
| `Cmd/Ctrl + /` | Show keyboard shortcuts |
| `Cmd/Ctrl + \` | Toggle sidebar |

### 1.2 Data Grid Navigation

| Key | Action |
|-----|--------|
| `↑↓←→` | Navigate cells |
| `Enter` | Edit cell / Confirm edit |
| `Escape` | Cancel edit |
| `Tab` | Move to next cell (edit mode) |
| `Space` | Select row |
| `Shift + Space` | Select range |
| `Cmd/Ctrl + A` | Select all rows |
| `Cmd/Ctrl + Click` | Multi-select rows |
| `Shift + Click` | Range select |
| `Delete` | Delete selected rows |
| `Cmd/Ctrl + F` | Open search/filter |

### 1.3 Sidebar Navigation

| Key | Action |
|-----|--------|
| `↑↓` | Navigate menu items |
| `→` | Expand submenu |
| `←` | Collapse submenu |
| `Enter` | Activate item |
| `Home` | First item |
| `End` | Last item |

---

## 2. Screen Reader Support

### 2.1 ARIA Labels

```rust
// DataTable ARIA
pub struct DataTableAria {
    pub role: "grid",
    pub aria_label: String,           // "Users table"
    pub aria_row_count: usize,
    pub aria_col_count: usize,
    pub aria_multiselectable: bool,
    pub aria_busy: bool,              // Loading state
}

// Row ARIA
pub struct RowAria {
    pub role: "row",
    pub aria_selected: bool,
    pub aria_row_index: usize,
}

// Cell ARIA
pub struct CellAria {
    pub role: "gridcell" | "columnheader",
    pub aria_col_index: usize,
    pub aria_readonly: bool,
    pub aria_selected: bool,
    pub aria_sort: Option<"asc" | "desc" | "none">,
}
```

### 2.2 Live Regions

```rust
pub enum LiveRegion {
    Polite,   // Announced when user idle
    Assertive, // Announced immediately
    Off,      // Not announced
}

// Usage examples
pub struct Announcements {
    pub save_success: ("User saved successfully", LiveRegion::Polite),
    pub delete_confirm: ("Are you sure you want to delete?", LiveRegion::Assertive),
    pub loading: ("Loading 50 rows...", LiveRegion::Polite),
}
```

### 2.3 Screen Reader Announcements

| Action | Announcement |
|--------|--------------|
| Row selected | "Row 5 selected, Alice, 3 of 100" |
| Sort applied | "Sorted by Created descending" |
| Filter applied | "Filter applied, 23 of 100 rows shown" |
| Edit mode | "Editing Email field" |
| Error | "Error: Email is invalid" |
| Loading | "Loading users, please wait" |
| Saved | "Changes saved successfully" |

---

## 3. Focus Management

### 3.1 Focus Indicators

```css
/* Minimum focus styles */
:focus-visible {
  outline: 2px solid var(--accent-color);
  outline-offset: 2px;
}

/* High contrast mode support */
@media (prefers-contrast: high) {
  :focus-visible {
    outline: 3px solid currentColor;
    outline-offset: 3px;
  }
}
```

### 3.2 Focus Traps

**Modal Focus Trap:**
```rust
pub struct ModalFocusTrap {
    pub first_focusable: NodeRef,
    pub last_focusable: NodeRef,
    pub trigger_element: NodeRef,  // Return focus on close
}

// Behavior:
// 1. On open: Focus first focusable element
// 2. Tab on last element: Go to first
// 3. Shift+Tab on first element: Go to last
// 4. On close: Return focus to trigger
```

### 3.3 Skip Links

```html
<!-- Skip navigation for keyboard users -->
<a href="#main-content" class="skip-link">
  Skip to main content
</a>
<a href="#search" class="skip-link">
  Skip to search
</a>

<main id="main-content" tabindex="-1">
  <!-- Page content -->
</main>
```

```css
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: #000;
  color: #fff;
  padding: 8px;
  z-index: 100;
}

.skip-link:focus {
  top: 0;
}
```

---

## 4. Color & Contrast

### 4.1 Contrast Requirements

| Element | Ratio | Example |
|---------|-------|---------|
| Normal text | 4.5:1 | Body text on background |
| Large text (18pt+) | 3:1 | Headings |
| UI components | 3:1 | Buttons, inputs |
| Graphical objects | 3:1 | Icons, charts |

### 4.2 Color Independence

Never rely on color alone:

```rust
// ❌ Bad - color only
pub struct StatusBad {
    pub color: Color,  // Red for error
}

// ✅ Good - color + icon + text
pub struct StatusGood {
    pub icon: IconType,    // Error icon
    pub color: Color,      // Red
    pub label: String,     // "Error"
}
```

**Example:**
```
❌ Just: [🔴]
✅ Full: [🔴 Error: Connection failed]
```

### 4.3 Dark Mode Support

```rust
pub struct Theme {
    pub mode: ThemeMode,
    pub contrast: ContrastPreference,
}

pub enum ThemeMode {
    Light,
    Dark,
    System,
}

pub enum ContrastPreference {
    Normal,
    High,      // @media (prefers-contrast: high)
    Low,       // @media (prefers-contrast: low)
}
```

---

## 5. Motion & Animation

### 5.1 Reduced Motion

```css
/* Respect user's motion preferences */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

### 5.2 Essential Animations

Some animations are functional and should be preserved:

```css
@media (prefers-reduced-motion: reduce) {
  /* Keep these for functionality */
  .loading-spinner {
    animation-duration: 1s !important;
  }
  
  .sync-indicator {
    transition-duration: 0.2s !important;
  }
}
```

---

## 6. Form Accessibility

### 6.1 Labels & Instructions

```rust
pub struct FormField {
    pub label: String,
    pub label_for: String,       // Links to input id
    pub instructions: Option<String>,
    pub error: Option<String>,
    pub required: bool,
}
```

**HTML:**
```html
<div class="form-field">
  <label for="user-email">
    Email
    <span class="required" aria-label="required">*</span>
  </label>
  <input 
    id="user-email"
    type="email"
    aria-required="true"
    aria-describedby="email-help email-error"
  />
  <div id="email-help" class="help-text">
    We'll never share your email
  </div>
  <div id="email-error" class="error" role="alert">
    Please enter a valid email
  </div>
</div>
```

### 6.2 Error Summary

```
┌─────────────────────────────────────────┐
│ ⚠️ There are 3 errors in this form      │
├─────────────────────────────────────────┤
│                                         │
│ • Email: Please enter a valid email     │
│ • Age: Must be between 0 and 120        │
│ • Status: Required field                │
│                                         │
└─────────────────────────────────────────┘
```

---

## 7. Component-Specific A11y

### 7.1 DataTable

```rust
pub struct DataTableA11y {
    // Announced when table loads
    pub table_description: String,  // "Users table, 100 rows, 5 columns"
    
    // Announced on selection change
    pub selection_announcement: String,  // "3 rows selected"
    
    // Announced on sort
    pub sort_announcement: String,  // "Sorted by Created descending"
    
    // Announced on filter
    pub filter_announcement: String,  // "Filter applied, 23 rows shown"
}
```

### 7.2 Modal

```rust
pub struct ModalA11y {
    pub aria_labelled_by: String,  // Title element ID
    pub aria_described_by: String, // Description element ID
    pub role: "dialog",
    pub aria_modal: true,
}

// Behavior:
// - Trap focus inside modal
// - Return focus to trigger on close
// - Close on Escape key
// - Click outside closes (optional)
```

### 7.3 Query Builder

```rust
pub struct QueryBuilderA11y {
    // Each filter row
    pub filter_role: "group",
    pub filter_label: String,  // "Filter 1 of 3"
    
    // Remove button
    pub remove_aria_label: String,  // "Remove filter for Status"
    
    // Live region for results
    pub results_live_region: String,  // "23 results found"
}
```

---

## 8. Testing Requirements

### 8.1 Automated Tests

```rust
// Test: Keyboard navigation
async fn test_keyboard_navigation() {
    let page = load_data_browser().await;
    
    // Tab to first row
    page.press("Tab").await;
    assert!(page.active_element().has_role("row"));
    
    // Arrow down to next row
    page.press("ArrowDown").await;
    assert_eq!(page.active_element().aria_row_index(), 2);
    
    // Space to select
    page.press("Space").await;
    assert!(page.active_element().aria_selected());
}

// Test: Screen reader announcements
async fn test_announcements() {
    let page = load_data_browser().await;
    
    // Sort column
    page.click("th[data-field='created']").await;
    
    // Check live region
    let announcement = page.get_live_region_text().await;
    assert!(announcement.contains("Sorted by Created"));
}
```

### 8.2 Manual Testing Checklist

- [ ] Navigate entire app using only keyboard
- [ ] Use screen reader (NVDA, JAWS, VoiceOver)
- [ ] Test with 200% zoom
- [ ] Test with high contrast mode
- [ ] Test with reduced motion
- [ ] Verify color contrast with tool

---

## 9. Compliance Summary

### WCAG 2.1 AA Requirements

| Principle | Status | Notes |
|-----------|--------|-------|
| Perceivable | ✅ | Color alternatives, zoom support |
| Operable | ✅ | Keyboard navigation, skip links |
| Understandable | ✅ | Clear labels, error messages |
| Robust | ✅ | ARIA labels, semantic HTML |

---

## 10. Implementation Checklist

- [ ] Keyboard navigation for all interactive elements
- [ ] Focus indicators on all focusable elements
- [ ] Skip navigation links
- [ ] ARIA labels for complex components
- [ ] Live regions for dynamic content
- [ ] Color contrast 4.5:1 minimum
- [ ] Color + icon + text for status
- [ ] Reduced motion support
- [ ] Screen reader testing
- [ ] High contrast mode support
