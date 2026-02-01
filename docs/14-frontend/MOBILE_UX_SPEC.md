# Mobile & Responsive UX Specification

**Status:** Recommended Addition  
**Priority:** High  
**Phase:** MVP (Phase 1) - Core responsive, Phase 2 - Advanced gestures

---

## Overview

Mobile-first responsive design specifications for the Orbit Admin Dashboard.

---

## 1. Breakpoints & Layouts

### 1.1 Breakpoint Definitions

```rust
pub enum Breakpoint {
    Mobile,      // < 640px
    Tablet,      // 640px - 1024px
    Desktop,     // 1024px - 1440px
    Wide,        // > 1440px
}

pub struct ResponsiveConfig {
    pub breakpoints: BreakpointConfig,
    pub layouts: LayoutConfig,
    pub touch: TouchConfig,
}
```

### 1.2 Layout Changes by Breakpoint

| Feature | Mobile | Tablet | Desktop | Wide |
|---------|--------|--------|---------|------|
| Sidebar | Hidden (drawer) | Collapsed icons | Full expanded | Full expanded |
| Data Grid | Card list | Card list | Table | Table |
| Query Builder | Bottom sheet | Side panel | Side panel | Side panel |
| Filters | Bottom sheet | Inline | Inline | Inline |
| Navigation | Bottom tabs | Sidebar | Sidebar | Sidebar |

---

## 2. Mobile Data Views

### 2.1 Card View (Mobile Alternative to Table)

**Desktop Table:**
```
┌────┬───────┬────────┬──────────┐
│ ID │ Name  │ Status │ Created  │
├────┼───────┼────────┼──────────┤
│ 1  │ Alice │ Active │ 2h ago   │
│ 2  │ Bob   │ Inactive│ 1d ago  │
└────┴───────┴────────┴──────────┘
```

**Mobile Card View:**
```
┌─────────────────────────────┐
│ 🔍 Search users...          │
├─────────────────────────────┤
│ ┌─────────────────────────┐ │
│ │ Alice                   │ │
│ │ ● Active                │ │
│ │ alice@example.com       │ │
│ │ Created 2 hours ago     │ │
│ │ [Edit] [Delete]         │ │
│ └─────────────────────────┘ │
│ ┌─────────────────────────┐ │
│ │ Bob                     │ │
│ │ ○ Inactive              │ │
│ │ bob@example.com         │ │
│ │ Created 1 day ago       │ │
│ │ [Edit] [Delete]         │ │
│ └─────────────────────────┘ │
│                             │
│      [+ Add User]           │
└─────────────────────────────┘
```

**Requirements:**
- REQ-MOBILE-1: Card view for tables on Mobile/Tablet
- REQ-MOBILE-2: Pull-to-refresh on card list
- REQ-MOBILE-3: Infinite scroll (instead of pagination)
- REQ-MOBILE-4: Swipe actions (edit/delete) on cards
- REQ-MOBILE-5: Quick search at top

---

### 2.2 Touch Targets

```rust
pub struct TouchTargetSpec {
    pub minimum_size: usize,        // 44x44px
    pub minimum_spacing: usize,     // 8px between targets
    pub visual_feedback: bool,      // Ripple/touch effect
}
```

**Sizing Guidelines:**

| Element | Size | Spacing |
|---------|------|---------|
| Buttons | 44px min height | 16px between |
| List items | 48px min height | 0px (dividers) |
| Checkboxes | 44x44px touch | 12px to label |
| Icons | 24px visual, 44px touch | 8px |
| Input fields | 48px height | 16px between |

---

## 3. Touch Gestures

### 3.1 Data Grid Gestures

| Gesture | Action |
|---------|--------|
| Tap | Select row / Open detail |
| Long press | Multi-select mode |
| Swipe left | Reveal actions (Edit/Delete) |
| Swipe right | Quick action (e.g., Archive) |
| Pull down | Refresh data |
| Pinch | Zoom on images/charts |

**Swipe Actions UI:**
```
┌─────────────────────────────┐
│ ┌─────────────────────────┐ │
│ │ Alice        [Edit][🗑️]│ │  ← Swiped left
│ │ ● Active                │ │
│ └─────────────────────────┘ │
└─────────────────────────────┘
```

### 3.2 Navigation Gestures

| Gesture | Action |
|---------|--------|
| Swipe from left edge | Open sidebar |
| Swipe right on sidebar | Close sidebar |
| Double tap header | Scroll to top |
| Long press nav item | Show quick actions |

---

## 4. Mobile Navigation

### 4.1 Bottom Tab Bar (Mobile)

```
┌─────────────────────────────┐
│                             │
│      [Content Area]         │
│                             │
├─────────────────────────────┤
│  🏠    📊    ➕    🔍    ⚙️  │
│ Home  Data  Add  Search  Settings│
└─────────────────────────────┘
```

**Tabs:**
- Home: Dashboard overview
- Data: Data browser
- Add: Quick action ( FAB )
- Search: Global search
- Settings: User settings

### 4.2 Sidebar Drawer (Mobile)

```
┌─────────────────────────────────────────────┐
│ ┌─────────────────────┐ │                   │
│ │ 🚀 Orbit            │ │  [Content]        │
│ │                     │ │                   │
│ │ 📊 Dashboard        │ │                   │
│ │ 🗃️ Data Browser    │ │                   │
│ │ 🔍 Query Builder   │ │                   │
│ │ ─────────────────── │ │                   │
│ │ 👥 Users            │ │                   │
│ │ ⚙️ Settings         │ │                   │
│ └─────────────────────┘ │                   │
└─────────────────────────────────────────────┘
  ^ Swipe from left to open
```

---

## 5. Bottom Sheets

### 5.1 Filter Bottom Sheet

```
┌─────────────────────────────┐
│ ○━━━━━ Drag to expand ━━━━━○│
├─────────────────────────────┤
│ Filters                [✕]  │
├─────────────────────────────┤
│ Status                      │
│ ┌─────────────────────────┐ │
│ │ [All ▼]                 │ │
│ └─────────────────────────┘ │
│                             │
│ Created Date                │
│ ┌─────────────────────────┐ │
│ │ Last 7 days ▼           │ │
│ └─────────────────────────┘ │
│                             │
│     [Clear]  [Apply 23]     │
└─────────────────────────────┘
```

**Behavior:**
- Swipe up to expand
- Swipe down to dismiss
- Half-screen by default
- Full-screen when expanded
- Back button dismisses

### 5.2 Action Bottom Sheet

```
┌─────────────────────────────┐
│ ○━━━━━━━━━━━━━━━━━━━━━━━━━○ │
├─────────────────────────────┤
│ Alice                       │
│ alice@example.com           │
├─────────────────────────────┤
│ ✏️ Edit User                │
│ 📋 Copy Email               │
│ 🗑️ Delete                   │
├─────────────────────────────┤
│ Cancel                      │
└─────────────────────────────┘
```

---

## 6. Floating Action Button (FAB)

### 6.1 Primary FAB

```
┌─────────────────────────────┐
│                             │
│                             │
│              ┌───────┐      │
│              │   ➕   │      │  ← Primary action
│              └───────┘      │
│                             │
├─────────────────────────────┤
│  🏠    📊    🔍    ⚙️      │
└─────────────────────────────┘
```

### 6.2 Expanded FAB Menu

```
┌─────────────────────────────┐
│                             │
│         ┌───────────┐       │
│         │  ➕ User  │       │
│         └───────────┘       │
│         ┌───────────┐       │
│         │  📁 File  │       │
│         └───────────┘       │
│              ┌───────┐      │
│              │   ✕   │      │
│              └───────┘      │
└─────────────────────────────┘
```

---

## 7. Responsive Component Behavior

### 7.1 Data Grid Responsive Behavior

```rust
pub struct ResponsiveDataGrid {
    pub breakpoints: GridBreakpoints,
}

pub struct GridBreakpoints {
    // < 640px: Card view
    pub mobile: CardViewConfig {
        pub card_template: String,     // Which fields to show
        pub swipe_actions: bool,
        pub infinite_scroll: bool,
    },
    
    // 640px - 1024px: Condensed table
    pub tablet: CondensedTableConfig {
        pub visible_columns: Vec<String>,  // Hide less important columns
        pub horizontal_scroll: bool,
    },
    
    // > 1024px: Full table
    pub desktop: FullTableConfig {
        pub all_columns: bool,
        pub resizable_columns: bool,
        pub frozen_columns: bool,
    },
}
```

### 7.2 Query Builder Responsive Behavior

**Desktop:** Side panel
```
┌────────────────┬──────────────────────┐
│ Query Builder  │    Results Grid      │
│                │                      │
│ Filters...     │                      │
│                │                      │
└────────────────┴──────────────────────┘
```

**Tablet:** Collapsible panel
```
┌───────────────────────────────────────┐
│ [Query Builder ▼]                     │
├───────────────────────────────────────┤
│ Filters...                            │
├───────────────────────────────────────┤
│ Results Grid                          │
└───────────────────────────────────────┘
```

**Mobile:** Bottom sheet
```
┌───────────────────────────────────────┐
│ Results Grid                          │
│                                       │
│ [Filters]  ← Opens bottom sheet       │
└───────────────────────────────────────┘
```

---

## 8. Mobile-Specific Interactions

### 8.1 Virtual Keyboard Handling

```rust
pub struct KeyboardHandling {
    pub prevent_zoom_on_focus: bool,  // viewport meta tag
    pub scroll_into_view: bool,       // Scroll input into view when focused
    pub adjust_layout: bool,          // Resize content when keyboard opens
}
```

**Viewport Meta Tag:**
```html
<meta name="viewport" 
      content="width=device-width, 
               initial-scale=1.0, 
               maximum-scale=1.0, 
               user-scalable=no">
```

### 8.2 Date/Time Pickers

**Mobile Native Pickers:**
```
┌─────────────────────────────┐
│ Select Date            [✕]  │
├─────────────────────────────┤
│                             │
│    ┌───┐ ┌───┐ ┌───┐       │
│    │ Jan│ │ 15│ │2024│     │  ← Native wheel picker
│    └───┘ └───┘ └───┘       │
│                             │
│       [Today]  [Clear]      │
│                             │
├─────────────────────────────┤
│ Cancel              Done    │
└─────────────────────────────┘
```

### 8.3 Image Handling

**Mobile Image Viewer:**
- Tap to zoom
- Pinch to zoom
- Swipe to navigate
- Double tap to reset zoom

---

## 9. Performance Considerations

### 9.1 Mobile Optimization

```rust
pub struct MobilePerformance {
    pub lazy_loading: bool,           // Load data as needed
    pub image_optimization: bool,     // Smaller images on mobile
    pub reduced_animations: bool,     // Fewer animations on low-end devices
    pub connection_adaptive: bool,    // Reduce quality on slow connections
}
```

**Connection Adaptation:**
```javascript
// Detect slow connection
if (navigator.connection) {
  const { effectiveType } = navigator.connection;
  // '4g' -> Full features
  // '3g' -> Reduced animations
  // '2g' -> Minimal data loading
}
```

---

## 10. Testing Requirements

### 10.1 Device Testing Matrix

| Device | OS | Screen Size | Priority |
|--------|-----|-------------|----------|
| iPhone 14 | iOS 16 | 390x844 | High |
| iPhone SE | iOS 16 | 375x667 | High |
| Pixel 7 | Android 13 | 412x915 | High |
| Samsung S22 | Android 13 | 360x780 | Medium |
| iPad Pro | iOS 16 | 1024x1366 | High |
| iPad Mini | iOS 16 | 768x1024 | Medium |

### 10.2 Touch Testing

- [ ] All buttons 44x44px minimum
- [ ] Touch feedback on all interactive elements
- [ ] Swipe gestures work smoothly
- [ ] Pull-to-refresh feels natural
- [ ] Bottom sheet drag works correctly
- [ ] FAB doesn't obscure content

---

## 11. Implementation Checklist

- [ ] Responsive breakpoints defined
- [ ] Mobile card view for tables
- [ ] Bottom tab navigation
- [ ] Sidebar drawer for mobile
- [ ] Bottom sheets for filters/actions
- [ ] FAB for primary actions
- [ ] Touch targets 44x44px minimum
- [ ] Swipe gestures on list items
- [ ] Pull-to-refresh
- [ ] Virtual keyboard handling
- [ ] Native date/time pickers
- [ ] Mobile-optimized images
- [ ] Connection-adaptive loading
