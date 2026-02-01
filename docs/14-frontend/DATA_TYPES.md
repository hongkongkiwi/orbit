# Data Types Specification - Orbit Admin Dashboard

**Status:** Specification  
**Version:** 1.0  
**Date:** 2026-02-01

---

## Overview

This document defines how each data type is displayed, edited, and validated in the Orbit Admin Dashboard.

---

## Data Type Matrix

| Type | Display | Editor | Validation | Storage |
|------|---------|--------|------------|---------|
| `text` | Truncated text | Text input | Length limits | String |
| `int` | Formatted number | Number spinner | Min/max | i64 |
| `float` | Decimal formatted | Number input | Precision | f64 |
| `bool` | Badge/Icon | Toggle switch | - | Boolean |
| `timestamp` | Relative time | DateTime picker | Range | DateTime<Utc> |
| `uuid` | Shortened | Read-only + regen | Format | UUID |
| `json`/`jsonb` | Collapsible tree | JSON editor | Schema | JSON |
| `bytes` | Hex/size | File upload | Size limit | Vec<u8> |
| `vector` | Dimensions | Array input | Length | Vec<f32> |
| `reference` | Link + preview | Search dropdown | Existence | Foreign Key |
| `enum` | Colored badge | Dropdown | Variant list | Enum |

---

## Type Specifications

### Text

```rust
pub struct TextType {
    pub max_length: Option<usize>,      // Default: 65,535
    pub truncate_at: usize,             // Default: 100 chars in cell
    pub multiline: bool,                // Textarea vs input
    pub allow_html: bool,               // Sanitization required
}

// Display
// Short: "Hello World"
// Long (truncated): "This is a very long text that..."

// Editor
pub enum TextEditor {
    SingleLine { max_length: usize },
    MultiLine { rows: usize, max_length: usize },
    RichText,  // Phase 2
}

// Validation
pub fn validate_text(input: &str, rules: &TextType) -> Result<(), ValidationError> {
    if let Some(max) = rules.max_length {
        if input.len() > max {
            return Err(ValidationError::TooLong { max });
        }
    }
    if !rules.allow_html {
        // Check for HTML tags
        if input.contains('<') || input.contains('>') {
            return Err(ValidationError::HtmlNotAllowed);
        }
    }
    Ok(())
}
```

**Cell Display:**
```
┌─────────────────────────────┐
│ This is sample text that... │  ← Truncated with "..."
└─────────────────────────────┘
Hover: Show full text in tooltip
Click: Edit mode
```

**Null Display:** Empty cell (not "null")

---

### Integer (`int`)

```rust
pub struct IntegerType {
    pub min: Option<i64>,               // Default: i64::MIN
    pub max: Option<i64>,               // Default: i64::MAX
    pub format: NumberFormat,           // Separator, sign
}

pub enum NumberFormat {
    Plain,          // 1234567
    Thousands,      // 1,234,567
    Compact,        // 1.2M (for large numbers)
}

// Display examples
// Plain: 1234567
// Thousands: 1,234,567
// Compact: 1.2M

// Editor
pub struct IntegerEditor {
    pub step: i64,                      // Increment buttons
    pub use_slider: bool,               // Range slider (if min/max set)
}
```

**Cell Display:**
```
┌───────────┐
│ 1,234,567 │  ← Right-aligned
└───────────┘
```

**Validation:**
```rust
pub fn validate_int(input: &str, rules: &IntegerType) -> Result<i64, ValidationError> {
    let value: i64 = input.parse()
        .map_err(|_| ValidationError::InvalidNumber)?;
    
    if let Some(min) = rules.min {
        if value < min {
            return Err(ValidationError::BelowMinimum { min });
        }
    }
    if let Some(max) = rules.max {
        if value > max {
            return Err(ValidationError::AboveMaximum { max });
        }
    }
    Ok(value)
}
```

---

### Float (`float`)

```rust
pub struct FloatType {
    pub min: Option<f64>,
    pub max: Option<f64>,
    pub decimals: usize,                // Default: 2
    pub scientific_threshold: f64,      // Use scientific notation
}

// Display examples
// decimals=2: 1234.57
// scientific: 1.23e+10
// compact: 1.23M
```

**Cell Display:**
```
┌────────────┐
│ 1,234.57   │  ← Right-aligned, fixed decimals
└────────────┘
```

---

### Boolean (`bool`)

```rust
pub struct BooleanType {
    pub true_label: String,             // Default: "Yes"
    pub false_label: String,            // Default: "No"
    pub true_color: Color,              // Default: Green
    pub false_color: Color,             // Default: Gray
    pub true_icon: IconType,            // Default: CheckCircle
    pub false_icon: IconType,           // Default: XCircle
}

// Display variants
pub enum BooleanDisplay {
    Badge,      // Colored pill
    Icon,       // Icon only
    IconText,   // Icon + text
    Toggle,     // Toggle switch (inline editing)
}
```

**Cell Display:**
```
Badge style:
┌─────────────────┐
│ [● Active]      │  ← Green badge
│ [○ Inactive]    │  ← Gray badge
└─────────────────┘

Icon style:
┌─────────────────┐
│ ✅              │
│ ❌              │
└─────────────────┘
```

**Editor:**
```rust
// Inline editing
view! {
    <ToggleSwitch
        checked={value}
        on_change={on_toggle}
        labels=("Active", "Inactive")
    />
}
```

---

### Timestamp

```rust
pub struct TimestampType {
    pub include_timezone: bool,         // Show TZ
    pub format: TimestampFormat,
    pub relative_threshold: Duration,   // When to switch to absolute
}

pub enum TimestampFormat {
    Relative,       // "2 hours ago"
    Absolute,       // "2024-01-15 14:30:00"
    Mixed,          // "Jan 15, 2024 (2h ago)"
    ISO8601,        // "2024-01-15T14:30:00Z"
}

// Relative time thresholds
// < 1 minute: "just now"
// < 1 hour: "5 minutes ago"
// < 24 hours: "2 hours ago"
// < 7 days: "3 days ago"
// >= 7 days: "Jan 8, 2024"
```

**Cell Display:**
```
┌────────────────────┐
│ 2 hours ago        │  ← Relative (default)
│ Jan 15, 14:30 UTC  │  ← Hover tooltip
└────────────────────┘
```

**Editor:**
```rust
pub struct DateTimeEditor {
    pub show_date: bool,
    pub show_time: bool,
    pub timezone_selectable: bool,      // Allow TZ change
    pub presets: Vec<DateTimePreset>,   // "Now", "Yesterday", etc.
}

pub enum DateTimePreset {
    Now,
    TodayStart,
    TodayEnd,
    Yesterday,
    LastWeek,
    Custom(DateTime<Utc>),
}
```

**DateTime Picker UI:**
```
┌─────────────────────────────────────────┐
│ 📅 Select Date/Time            [✕]     │
├─────────────────────────────────────────┤
│                                         │
│  [ Calendar Widget ]                   │
│                                         │
│  Time: [14]:[30] [:00]                 │
│  Zone: [UTC ▼]                         │
│                                         │
│  Presets:                               │
│  [Now] [Today] [Yesterday] [Last Week] │
│                                         │
│         [Cancel]      [Apply]          │
└─────────────────────────────────────────┘
```

---

### UUID

```rust
pub struct UuidType {
    pub display_format: UuidFormat,
    pub allow_regenerate: bool,         // Show regen button
}

pub enum UuidFormat {
    Full,           // 550e8400-e29b-41d4-a716-446655440000
    Short,          // 550e8400...446655440000
    Tiny,           // 550e84 (first 6 chars)
}
```

**Cell Display:**
```
┌──────────────────────────────────┐
│ 550e8400...446655440000    [🔄] │  ← Short + regen button
└──────────────────────────────────┘
```

**Editor:** Read-only with regenerate button (if allowed)

---

### JSON / JSONB

```rust
pub struct JsonType {
    pub schema: Option<JsonSchema>,     // Validation schema
    pub max_depth: usize,               // Default: 10
    pub max_size_bytes: usize,          // Default: 1MB
    pub collapsible: bool,              // Allow collapsing
}

// Display modes
pub enum JsonDisplayMode {
    Tree,           // Collapsible tree
    Formatted,      // Pretty-printed JSON
    Compact,        // One line, truncated
}
```

**Cell Display (Compact):**
```
┌──────────────────────────────────┐
│ {"id": 1, "name": "Alice",...}  │  ← Truncated
└──────────────────────────────────┘
Click: Expand to tree view
```

**Cell Display (Tree):**
```
┌──────────────────────────────────┐
│ ▼ {                              │
│    "id": 1,                      │
│    "name": "Alice",              │
│    ▶ "nested": {...}             │
│   }                              │
└──────────────────────────────────┘
```

**Editor:**
```rust
pub enum JsonEditor {
    TreeEditor,     // Visual tree editing
    CodeEditor,     // Monaco/CodeMirror
}
```

**Validation:**
```rust
pub fn validate_json(input: &str, rules: &JsonType) -> Result<Value, ValidationError> {
    // Check size
    if input.len() > rules.max_size_bytes {
        return Err(ValidationError::JsonTooLarge);
    }
    
    // Parse
    let value: Value = serde_json::from_str(input)
        .map_err(|e| ValidationError::InvalidJson(e.to_string()))?;
    
    // Check depth
    if json_depth(&value) > rules.max_depth {
        return Err(ValidationError::JsonTooDeep);
    }
    
    // Validate against schema
    if let Some(schema) = &rules.schema {
        schema.validate(&value)?;
    }
    
    Ok(value)
}
```

---

### Bytes

```rust
pub struct BytesType {
    pub max_size_bytes: usize,          // Default: 10MB
    pub allowed_types: Vec<String>,     // MIME types
    pub display_as: BytesDisplay,
}

pub enum BytesDisplay {
    Hex,            // Hex dump
    Size,           // "2.4 MB"
    Preview,        // Image preview (if image)
    Download,       // Download link
}
```

**Cell Display:**
```
┌──────────────────────────────────┐
│ 📄 document.pdf (2.4 MB)  [⬇️]  │
└──────────────────────────────────┘

Image:
┌──────────────────────────────────┐
│ ┌──────────┐                     │
│ │ [Image]  │  avatar.jpg         │
│ │ Preview  │  240x240, 45KB      │
│ └──────────┘                     │
└──────────────────────────────────┘
```

**Editor:**
- Drag & drop upload zone
- File picker
- Progress indicator
- Preview (for images)

---

### Vector

```rust
pub struct VectorType {
    pub dimensions: usize,              // Fixed dimension count
    pub element_type: VectorElementType,
    pub display_format: VectorDisplay,
}

pub enum VectorElementType {
    Float32,
    Float64,
}

pub enum VectorDisplay {
    Compact,        // "[0.1, 0.2, ..., 0.9]"
    Full,           // All elements
    Statistics,     // "768-dim vector"
}
```

**Cell Display:**
```
┌──────────────────────────────────┐
│ [0.12, -0.34, 0.56, ...]        │  ← Compact
│ 768-dimensional vector          │  ← Statistics on hover
└──────────────────────────────────┘
```

**Editor:** Array input or text area

---

### Reference (Foreign Key)

```rust
pub struct ReferenceType {
    pub target_table: String,
    pub display_field: String,          // Which field to show
    pub allow_create_new: bool,         // Create inline
    pub link_to_record: bool,           // Clickable link
}
```

**Cell Display:**
```
┌──────────────────────────────────┐
│ 👤 Alice Johnson  →              │  ← Link to users table
│    alice@example.com             │
└──────────────────────────────────┘
Hover: Show related record preview
Click: Navigate to related record
```

**Editor:**
```rust
pub struct ReferenceEditor {
    pub searchable: bool,
    pub recent_selections: Vec<Row>,
    pub create_inline: bool,
}
```

**Reference Selector UI:**
```
┌─────────────────────────────────────────┐
│ Select User...                 [✕]     │
├─────────────────────────────────────────┤
│ 🔍 [Search users...        ]           │
├─────────────────────────────────────────┤
│ Recent:                                 │
│ ● Alice Johnson (alice@ex.com)         │
│ ● Bob Smith (bob@ex.com)               │
├─────────────────────────────────────────┤
│ Results:                                │
│ ○ Charlie Brown                        │
│ ○ Diana Prince                         │
├─────────────────────────────────────────┤
│ [+ Create New User]                    │
└─────────────────────────────────────────┘
```

---

### Enum

```rust
pub struct EnumType {
    pub variants: Vec<String>,
    pub color_map: HashMap<String, Color>,
    pub icon_map: HashMap<String, IconType>,
    pub allow_null: bool,
}
```

**Cell Display:**
```
┌──────────────────────────────────┐
│ [● Active]       ← Green badge   │
│ [⚠️ Pending]     ← Yellow badge  │
│ [○ Inactive]     ← Gray badge    │
│ [❌ Deleted]     ← Red badge     │
└──────────────────────────────────┘
```

**Editor:** Dropdown select with colored options

---

## Null Value Handling

```rust
pub enum NullDisplay {
    Empty,          // Just empty cell
    Dash,           // "-"
    Text(String),   // "N/A", "(empty)"
    Icon(IconType), // Special icon
}

// Default: Empty cell (cleanest look)
```

---

## Type Inference

```rust
pub fn infer_data_type(value: &Value) -> DataType {
    match value {
        Value::Null => DataType::Text,  // Default to text
        Value::Bool(_) => DataType::Boolean,
        Value::Number(n) => {
            if n.is_i64() {
                DataType::Integer
            } else {
                DataType::Float
            }
        }
        Value::String(s) => {
            // Try to parse as timestamp
            if DateTime::parse_from_rfc3339(s).is_ok() {
                DataType::Timestamp
            } else if Uuid::parse_str(s).is_ok() {
                DataType::Uuid
            } else {
                DataType::Text
            }
        }
        Value::Array(_) => DataType::Json,
        Value::Object(_) => DataType::Json,
    }
}
```

---

## Cell Renderer

```rust
#[component]
pub fn DataTypeCell(
    value: Value,
    data_type: DataType,
    column_rules: ColumnRules,
) -> impl IntoView {
    view! {
        {match data_type {
            DataType::Text(rules) => view! { <TextCell value={value} rules={rules} /> },
            DataType::Integer(rules) => view! { <IntegerCell value={value} rules={rules} /> },
            DataType::Float(rules) => view! { <FloatCell value={value} rules={rules} /> },
            DataType::Boolean(rules) => view! { <BooleanCell value={value} rules={rules} /> },
            DataType::Timestamp(rules) => view! { <TimestampCell value={value} rules={rules} /> },
            DataType::Uuid(rules) => view! { <UuidCell value={value} rules={rules} /> },
            DataType::Json(rules) => view! { <JsonCell value={value} rules={rules} /> },
            DataType::Bytes(rules) => view! { <BytesCell value={value} rules={rules} /> },
            DataType::Vector(rules) => view! { <VectorCell value={value} rules={rules} /> },
            DataType::Reference(rules) => view! { <ReferenceCell value={value} rules={rules} /> },
            DataType::Enum(rules) => view! { <EnumCell value={value} rules={rules} /> },
        }}
    }
}
```

---

## Implementation Checklist

- [ ] Text cell with truncation and tooltips
- [ ] Number cells with formatting options
- [ ] Boolean cells with badges and toggles
- [ ] Timestamp with relative time display
- [ ] UUID with shorten and regenerate
- [ ] JSON tree view with collapse/expand
- [ ] Bytes with file preview and download
- [ ] Vector with compact display
- [ ] Reference with search selector
- [ ] Enum with colored badges
- [ ] Null value handling (empty vs N/A)
- [ ] Type inference for untyped data
- [ ] Inline editing for all types
- [ ] Validation for all types
- [ ] Copy/paste support per type

---

*Data Types Specification v1.0 - Ready for implementation*
