# Forms Specification - Orbit Admin Dashboard

**Status:** Specification  
**Version:** 1.0  
**Date:** 2026-02-01

---

## Overview

Comprehensive form system specifications for data entry, editing, and validation in the Orbit Admin Dashboard.

---

## Form Architecture

```rust
// Core form types
pub struct Form<T> {
    pub data: RwSignal<T>,              // Current form data
    pub errors: RwSignal<FormErrors>,   // Field errors
    pub touched: RwSignal<HashSet<String>>, // Touched fields
    pub submitting: RwSignal<bool>,     // Submission state
    pub dirty: Memo<bool>,              // Data changed from initial
    pub valid: Memo<bool>,              // All validations pass
}

pub struct FormErrors {
    pub field_errors: HashMap<String, Vec<String>>,
    pub form_error: Option<String>,     // Non-field error
}

pub struct FormConfig {
    pub validation_strategy: ValidationStrategy,
    pub error_display: ErrorDisplayMode,
    pub submission_mode: SubmissionMode,
    pub auto_save: Option<AutoSaveConfig>,
}

pub enum ValidationStrategy {
    OnBlur,         // Validate when field loses focus
    OnChange,       // Validate on every change
    OnSubmit,       // Validate on submit only
    Debounced(u64), // Debounce validation (ms)
}

pub enum ErrorDisplayMode {
    Inline,         // Errors below fields
    Summary,        // Error list at top
    Both,           // Inline + summary
    Tooltip,        // Error on hover/focus
}

pub enum SubmissionMode {
    Manual,         // Submit button only
    AutoSave,       // Auto-save on change
    Keyboard,       // Cmd+Enter to submit
}
```

---

## Form Field Components

### Base Field

```rust
pub struct FormFieldProps {
    pub name: String,                   // Field identifier
    pub label: String,                  // Display label
    pub required: bool,                 // Required field
    pub help_text: Option<String>,      // Help text below input
    pub placeholder: Option<String>,
    pub disabled: bool,
    pub read_only: bool,
    pub auto_focus: bool,
}

#[component]
pub fn FormField(
    props: FormFieldProps,
    children: Children,
) -> impl IntoView {
    view! {
        <div class="form-field" class:required={props.required}>
            <label for={&props.name}>
                {props.label}
                {props.required.then(|| view! { <span class="required">"*"</span> })}
            </label>
            {children()}
            <FieldError name={props.name} />
            {props.help_text.map(|text| view! { <span class="help-text">{text}</span> })}
        </div>
    }
}
```

---

### Text Input

```rust
#[component]
pub fn TextInput(
    name: String,
    value: RwSignal<String>,
    #[prop(optional)] max_length: Option<usize>,
    #[prop(optional)] multiline: bool,
) -> impl IntoView {
    view! {
        {if multiline {
            view! {
                <textarea
                    id={&name}
                    name={&name}
                    prop:value={move || value.get()}
                    on:input={move |e| value.set(event_target_value(&e))}
                    maxlength={max_length}
                    rows=4
                />
            }.into_view()
        } else {
            view! {
                <input
                    type="text"
                    id={&name}
                    name={&name}
                    prop:value={move || value.get()}
                    on:input={move |e| value.set(event_target_value(&e))}
                    maxlength={max_length}
                />
            }.into_view()
        }}
    }
}
```

---

### Number Input

```rust
#[component]
pub fn NumberInput(
    name: String,
    value: RwSignal<Option<f64>>,
    #[prop(optional)] min: Option<f64>,
    #[prop(optional)] max: Option<f64>,
    #[prop(optional)] step: Option<f64>,
    #[prop(default = 2)] decimals: usize,
) -> impl IntoView {
    view! {
        <input
            type="number"
            id={&name}
            name={&name}
            prop:value={move || value.get().map(|v| format!("{:.dec$}", v, dec = decimals))}
            on:change={move |e| {
                let val = event_target_value(&e).parse().ok();
                value.set(val);
            }}
            min={min}
            max={max}
            step={step}
        />
    }
}
```

---

### Select/Dropdown

```rust
#[component]
pub fn SelectInput<T: Clone + 'static>(
    name: String,
    value: RwSignal<T>,
    options: Vec<SelectOption<T>>,
    #[prop(optional)] searchable: bool,
) -> impl IntoView {
    view! {
        <select
            id={&name}
            name={&name}
            prop:value={move || value.get()}
            on:change={move |e| value.set(event_target_value(&e))}
        >
            {options.into_iter().map(|opt| view! {
                <option value={opt.value.clone()}>{opt.label}</option>
            }).collect_view()}
        </select>
    }
}

pub struct SelectOption<T> {
    pub value: T,
    pub label: String,
    #[prop(optional)] icon: Option<IconType>,
    #[prop(optional)] disabled: bool,
}
```

---

### Toggle Switch

```rust
#[component]
pub fn ToggleSwitch(
    name: String,
    value: RwSignal<bool>,
    #[prop(optional)] labels: Option<(String, String)>, // (on, off)
) -> impl IntoView {
    view! {
        <label class="toggle-switch">
            <input
                type="checkbox"
                name={&name}
                prop:checked={move || value.get()}
                on:change={move |e| value.set(event_target_checked(&e))}
            />
            <span class="toggle-slider"></span>
            {labels.map(|(on, off)| view! {
                <span class="toggle-label">
                    {move || if value.get() { on.clone() } else { off.clone() }}
                </span>
            })}
        </label>
    }
}
```

---

### DateTime Picker

```rust
#[component]
pub fn DateTimeInput(
    name: String,
    value: RwSignal<Option<DateTime<Utc>>>,
    #[prop(optional)] show_time: bool,
    #[prop(optional)] timezone: String,
) -> impl IntoView {
    view! {
        <div class="datetime-input">
            <input
                type="date"
                prop:value={move || value.get().map(|v| v.format("%Y-%m-%d").to_string())}
                on:change={move |e| {
                    // Update date part
                }}
            />
            {show_time.then(|| view! {
                <input
                    type="time"
                    prop:value={move || value.get().map(|v| v.format("%H:%M").to_string())}
                    on:change={move |e| {
                        // Update time part
                    }}
                />
            })}
        </div>
    }
}
```

---

### File Upload

```rust
#[component]
pub fn FileUpload(
    name: String,
    on_upload: Callback<Vec<u8>>,
    #[prop(optional)] accept: Option<String>,
    #[prop(optional)] max_size: Option<usize>,
) -> impl IntoView {
    let drag_active = create_rw_signal(false);
    
    view! {
        <div
            class="file-upload"
            class:drag-active={move || drag_active.get()}
            on:dragover={move |e| { e.prevent_default(); drag_active.set(true); }}
            on:dragleave={move |_| drag_active.set(false)}
            on:drop={move |e| {
                e.prevent_default();
                drag_active.set(false);
                // Handle file drop
            }}
        >
            <input
                type="file"
                name={&name}
                accept={accept}
                on:change={move |e| {
                    // Handle file selection
                }}
            />
            <div class="upload-prompt">
                <Icon icon={IconType::Upload} />
                <p>"Drag & drop or click to upload"</p>
            </div>
        </div>
    }
}
```

---

## Validation

### Validation Rules

```rust
pub enum ValidationRule {
    Required { message: String },
    MinLength { min: usize, message: String },
    MaxLength { max: usize, message: String },
    MinValue { min: f64, message: String },
    MaxValue { max: f64, message: String },
    Pattern { regex: Regex, message: String },
    Email { message: String },
    Url { message: String },
    Custom { validator: fn(&str) -> Result<(), String> },
}

impl ValidationRule {
    pub fn validate(&self, value: &str) -> Result<(), String> {
        match self {
            ValidationRule::Required { message } => {
                if value.trim().is_empty() {
                    Err(message.clone())
                } else {
                    Ok(())
                }
            }
            ValidationRule::MinLength { min, message } => {
                if value.len() < *min {
                    Err(message.clone())
                } else {
                    Ok(())
                }
            }
            ValidationRule::Email { message } => {
                if email_regex().is_match(value) {
                    Ok(())
                } else {
                    Err(message.clone())
                }
            }
            // ... other rules
        }
    }
}
```

### Field-Level Validation

```rust
pub fn use_field_validation(
    value: RwSignal<String>,
    rules: Vec<ValidationRule>,
    strategy: ValidationStrategy,
) -> ReadSignal<Vec<String>> {
    let errors = create_rw_signal(Vec::new());
    
    match strategy {
        ValidationStrategy::OnChange => {
            create_effect(move |_| {
                let val = value.get();
                let errs: Vec<String> = rules
                    .iter()
                    .filter_map(|rule| rule.validate(&val).err())
                    .collect();
                errors.set(errs);
            });
        }
        ValidationStrategy::OnBlur => {
            // Validate on blur event
        }
        ValidationStrategy::Debounced(ms) => {
            // Debounce validation
        }
        _ => {}
    }
    
    errors.read_only()
}
```

---

## Error Display

### Inline Errors

```rust
#[component]
pub fn FieldError(name: String) -> impl IntoView {
    let form = use_form_context();
    
    view! {
        {move || {
            form.errors.get().field_errors.get(&name).map(|errors| {
                view! {
                    <div class="field-error" role="alert">
                        {errors.iter().map(|e| view! {
                            <span class="error-message">{e}</span>
                        }).collect_view()}
                    </div>
                }
            })
        }}
    }
}
```

### Error Summary

```rust
#[component]
pub fn FormErrorSummary() -> impl IntoView {
    let form = use_form_context();
    
    view! {
        {move || {
            let errors = form.errors.get();
            if errors.field_errors.is_empty() && errors.form_error.is_none() {
                return view! {}.into_view();
            }
            
            view! {
                <div class="form-error-summary" role="alert">
                    <h4>"Please fix the following errors:"</h4>
                    <ul>
                        {errors.form_error.map(|e| view! { <li>{e}</li> })}
                        {errors.field_errors.iter().map(|(field, errs)| {
                            view! {
                                <li>
                                    <strong>{field}</strong>
                                    ": "
                                    {errs.join(", ")}
                                </li>
                            }
                        }).collect_view()}
                    </ul>
                </div>
            }.into_view()
        }}
    }
}
```

---

## New Row Form

### Modal Form

```rust
#[component]
pub fn NewRowForm(
    table: String,
    columns: Vec<ColumnDef>,
    on_save: Callback<RowData>,
    on_cancel: Callback<()>,
) -> impl IntoView {
    let form = create_form(NewRowData::default());
    let create_another = create_rw_signal(false);
    
    view! {
        <Modal title={format!("New {}", table)} on_close={on_cancel}>
            <FormErrorSummary />
            
            <form on:submit={move |e| {
                e.prevent_default();
                if form.valid.get() {
                    on_save.call(form.data.get());
                    if !create_another.get() {
                        on_cancel.call(());
                    } else {
                        form.reset();
                    }
                }
            }}>
                {columns.iter().filter(|c| !c.is_primary_key).map(|col| {
                    view! {
                        <FormField
                            name={col.name.clone()}
                            label={col.name.clone()}
                            required={!col.is_nullable}
                        >
                            <DataTypeInput
                                data_type={col.data_type.clone()}
                                value={form.data.get().get(&col.name)}
                            />
                        </FormField>
                    }
                }).collect_view()}
                
                <label class="checkbox-field">
                    <input
                        type="checkbox"
                        prop:checked={move || create_another.get()}
                        on:change={move |e| create_another.set(event_target_checked(&e))}
                    />
                    "Create another"
                </label>
                
                <div class="form-actions">
                    <button type="button" on:click={move |_| on_cancel.call(())}>
                        "Cancel"
                    </button>
                    <button type="submit" disabled={move || !form.valid.get()}>
                        "Save"
                    </button>
                </div>
            </form>
        </Modal>
    }
}
```

---

## Inline Editing

### Cell Edit Mode

```rust
#[component]
pub fn InlineEditCell(
    column: ColumnDef,
    initial_value: Value,
    on_save: Callback<Value>,
    on_cancel: Callback<()>,
) -> impl IntoView {
    let value = create_rw_signal(initial_value.clone());
    let input_ref = create_node_ref::<Input>();
    
    // Focus input on mount
    on_mount(move || {
        if let Some(input) = input_ref.get() {
            input.focus().ok();
        }
    });
    
    let handle_key = move |e: KeyboardEvent| {
        match e.key().as_str() {
            "Enter" => on_save.call(value.get()),
            "Escape" => on_cancel.call(()),
            _ => {}
        }
    };
    
    view! {
        <div class="inline-edit-cell">
            <DataTypeInput
                data_type={column.data_type}
                value={value}
                auto_focus=true
                on_keydown={handle_key}
                node_ref={input_ref}
            />
        </div>
    }
}
```

---

## Auto-Save

```rust
pub struct AutoSaveConfig {
    pub debounce_ms: u64,               // 1000ms default
    pub show_indicator: bool,
    pub on_error: Callback<Error>,
}

pub fn use_auto_save<T: Serialize + Clone>(
    data: RwSignal<T>,
    save_fn: impl Fn(T) -> Future<Output = Result<(), Error>> + 'static,
    config: AutoSaveConfig,
) -> ReadSignal<SaveStatus> {
    let status = create_rw_signal(SaveStatus::Saved);
    
    create_effect(move |_| {
        let value = data.get();
        status.set(SaveStatus::Unsaved);
        
        set_timeout(move || {
            status.set(SaveStatus::Saving);
            
            spawn_local(async move {
                match save_fn(value).await {
                    Ok(()) => status.set(SaveStatus::Saved),
                    Err(e) => {
                        status.set(SaveStatus::Error(e.to_string()));
                        config.on_error.call(e);
                    }
                }
            });
        }, Duration::from_millis(config.debounce_ms));
    });
    
    status.read_only()
}

pub enum SaveStatus {
    Saved,
    Unsaved,
    Saving,
    Error(String),
}
```

---

## Form Accessibility

```rust
// ARIA attributes for forms
#[component]
pub fn AccessibleFormField(
    name: String,
    label: String,
    #[prop(optional)] error: Option<String>,
    #[prop(optional)] help_text: Option<String>,
    children: Children,
) -> impl IntoView {
    let error_id = format!("{}-error", name);
    let help_id = format!("{}-help", name);
    
    view! {
        <div class="form-field">
            <label for={&name}>
                {label}
            </label>
            {children()}
            {help_text.map(|text| view! {
                <span id={&help_id} class="help-text">{text}</span>
            })}
            {error.map(|err| view! {
                <span id={&error_id} class="error-text" role="alert">{err}</span>
            })}
        </div>
    }
}
```

---

## Implementation Checklist

- [ ] Base Form component with context
- [ ] All field type components
- [ ] Validation system (required, min/max, pattern)
- [ ] Error display (inline + summary)
- [ ] New Row modal form
- [ ] Inline cell editing
- [ ] Auto-save functionality
- [ ] Form accessibility (labels, ARIA)
- [ ] Keyboard navigation (Tab, Enter, Escape)
- [ ] Dirty state tracking
- [ ] Cancel confirmation
- [ ] Loading/submitting states
- [ ] Success feedback
- [ ] Multi-step form support (Phase 2)
- [ ] Conditional field visibility (Phase 2)

---

*Forms Specification v1.0 - Ready for implementation*
