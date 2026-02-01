# Snapshot Testing

**Status:** Ready for Implementation
**Priority:** Medium
**Dependencies:** testing.md, testing_harness_spec.md

This document specifies snapshot testing capabilities for Orbit functions, enabling developers to capture and compare function outputs against known-good baselines.

## Overview

Snapshot testing captures the output of functions and saves them as reference files. Subsequent test runs compare current outputs against these snapshots, flagging any differences for review.

## Use Cases

1. **Regression Detection** - Catch unintended changes in query results
2. **API Stability** - Ensure function outputs remain consistent
3. **Data Shape Validation** - Verify response structures don't change unexpectedly
4. **Visual Regression** - Test component rendering (with UI components)

## Snapshot Types

| Type | Description | Use Case |
|------|-------------|----------|
| **Value Snapshots** | Capture return values | Query results, API responses |
| **Error Snapshots** | Capture error states | Validation errors, edge cases |
| **Log Snapshots** | Capture log output | Side effects, debug info |
| **DB State Snapshots** | Capture database state after mutation | Verify data changes |

## API Design

### TypeScript SDK

```typescript
import { expectSnapshot } from "@orbit/testing";

// Basic snapshot test
const result = await client.query(api.users.list, { limit: 10 });
await expectSnapshot(result).toMatchSnapshot("users-list");

// Inline snapshot (embedded in test file)
await expectSnapshot(result).toMatchInlineSnapshot(`
  [
    {
      "id": "user_123",
      "name": "Alice",
      "email": "alice@example.com"
    }
  ]
`);

// Snapshot with exclusions (unstable fields)
await expectSnapshot(result).toMatchSnapshot("users-list", {
  excludeFields: ["_creationTime", "lastLoginAt"]
});

// Multiple snapshots in one test
await expectSnapshot(result1).toMatchSnapshot("empty-state");
await expectSnapshot(result2).toMatchSnapshot("populated-state");
```

### Rust SDK

```rust
use orbit_testing::{expect_snapshot, SnapshotConfig};

#[orbit_test]
async fn test_user_list() {
    let result: Vec<User> = client
        .query("users::list", json!({"limit": 10}))
        .await;

    // Basic snapshot
    expect_snapshot!(&result, "users_list");

    // With exclusions
    expect_snapshot!(&result, "users_list", SnapshotConfig {
        exclude_fields: vec!["_creationTime"],
        ..Default::default()
    });
}
```

## Snapshot File Format

### Directory Structure

```
functions/
├── __snapshots__/
│   ├── users_test.ts.snap       # Snapshots for users_test.ts
│   ├── orders_test.ts.snap      # Snapshots for orders_test.ts
│   └── mutations/
│       └── create_test.ts.snap
└── users_test.ts
```

### Snapshot File Format

```yaml
# users_test.ts.snap
# Orbit Snapshot v1

exports[`users list - basic 1`] = `
[
  {
    "_creationTime": 1705312800000,
    "_id": "user_abc123",
    "email": "alice@example.com",
    "name": "Alice"
  },
  {
    "_creationTime": 1705312900000,
    "_id": "user_def456",
    "email": "bob@example.com",
    "name": "Bob"
  }
]
`;

exports[`users list - filtered 1`] = `
{
  "items": [],
  "nextCursor": null
}
`;

exports[`users list - empty state 1`] = `[]`;
```

## Configuration

### Test Configuration

```typescript
// orbit.test.config.ts
export default {
  snapshotFormat: {
    // Number of spaces for indentation
    indent: 2,
    // Max line length before wrapping
    printWidth: 80,
    // Whether to sort object keys
    sortKeys: true,
    // Fields to always exclude
    excludeFields: ["_id", "_creationTime"],
    // Redact sensitive fields
    redactFields: ["password", "token", "secret"],
  },
  // Snapshot directory
  snapshotDir: "__snapshots__",
  // Update mode
  updatePolicy: "new" | "all" | "none",
};
```

### CLI Options

```bash
# Run tests with snapshot checking (default)
orbit test

# Update snapshots that don't match
orbit test --update-snapshots

# Update only new snapshots
orbit test --update-snapshots=new

# Interactive mode - review each change
orbit test --update-snapshots=interactive

# CI mode - fail on snapshot mismatch
orbit test --ci
```

## Snapshot Matching

### Exact Matching

```typescript
// Exact value comparison
await expectSnapshot(result).toMatchSnapshot();
```

### Partial Matching

```typescript
// Match subset of fields
await expectSnapshot(result).toMatchSnapshot({
  partial: true,
  requiredFields: ["id", "name"]
});

// Match with custom comparator
await expectSnapshot(result).toMatchSnapshot({
  compare: (a, b) => deepEqual(a.items, b.items)
});
```

### Dynamic Values

```typescript
// Ignore unstable fields
await expectSnapshot(result).toMatchSnapshot({
  excludeFields: ["createdAt", "updatedAt"]
});

// Use matchers for dynamic values
await expectSnapshot(result).toMatchSnapshot({
  matchers: {
    id: expect.any(String),
    createdAt: expect.any(Number),
    email: expect.stringMatching(/@example\.com$/)
  }
});
```

## Implementation

### Core Types

```rust
pub struct SnapshotManager {
    config: SnapshotConfig,
    storage: Arc<dyn SnapshotStorage>,
}

pub struct SnapshotConfig {
    /// Formatting options
    pub format: SnapshotFormat,
    /// Storage location
    pub snapshot_dir: PathBuf,
    /// Update policy
    pub update_policy: UpdatePolicy,
}

pub struct SnapshotFormat {
    pub indent: usize,
    pub print_width: usize,
    pub sort_keys: bool,
    pub exclude_fields: Vec<String>,
    pub redact_fields: Vec<String>,
}

pub enum UpdatePolicy {
    /// Only create new snapshots
    New,
    /// Update all mismatched snapshots
    All,
    /// Never update (CI mode)
    None,
    /// Interactive review
    Interactive,
}

pub struct Snapshot {
    pub name: String,
    pub content: String,
    pub metadata: SnapshotMetadata,
}

pub struct SnapshotMetadata {
    pub created_at: Timestamp,
    pub created_by: String,
    pub source_file: PathBuf,
    pub test_name: String,
}
```

### Snapshot Storage

```rust
#[async_trait]
pub trait SnapshotStorage: Send + Sync {
    /// Load snapshot by name
    async fn load(
        &self,
        test_file: &Path,
        snapshot_name: &str
    ) -> Result<Option<Snapshot>, Error>;

    /// Save snapshot
    async fn save(
        &self,
        test_file: &Path,
        snapshot: &Snapshot
    ) -> Result<(), Error>;

    /// List all snapshots for a test file
    async fn list(
        &self,
        test_file: &Path
    ) -> Result<Vec<Snapshot>, Error>;

    /// Remove obsolete snapshots
    async fn remove(
        &self,
        test_file: &Path,
        snapshot_name: &str
    ) -> Result<(), Error>;
}

/// File-based snapshot storage
pub struct FileSnapshotStorage {
    base_dir: PathBuf,
}

impl SnapshotStorage for FileSnapshotStorage {
    async fn load(
        &self,
        test_file: &Path,
        snapshot_name: &str
    ) -> Result<Option<Snapshot>, Error> {
        let snapshot_file = self.snapshot_path(test_file);

        if !snapshot_file.exists() {
            return Ok(None);
        }

        let content = fs::read_to_string(&snapshot_file).await?;
        let snapshot = self.parse_snapshot_file(&content, snapshot_name)?;

        Ok(snapshot)
    }

    async fn save(
        &self,
        test_file: &Path,
        snapshot: &Snapshot
    ) -> Result<(), Error> {
        let snapshot_file = self.snapshot_path(test_file);

        // Read existing or create new
        let mut snapshots = if snapshot_file.exists() {
            let content = fs::read_to_string(&snapshot_file).await?;
            self.parse_all_snapshots(&content)?
        } else {
            HashMap::new()
        };

        // Update or add
        snapshots.insert(snapshot.name.clone(), snapshot.clone());

        // Write back
        let serialized = self.serialize_snapshots(&snapshots)?;
        fs::write(&snapshot_file, serialized).await?;

        Ok(())
    }
}
```

### Value Serialization

```rust
pub struct SnapshotSerializer {
    config: SnapshotFormat,
}

impl SnapshotSerializer {
    pub fn serialize(
        &self,
        value: &Value,
    ) -> Result<String, Error> {
        let filtered = self.filter_value(value)?;
        let formatted = self.format_value(&filtered)?;
        Ok(formatted)
    }

    fn filter_value(
        &self,
        value: &Value,
    ) -> Result<Value, Error> {
        match value {
            Value::Object(map) => {
                let mut filtered = Map::new();
                for (key, val) in map {
                    // Skip excluded fields
                    if self.config.exclude_fields.contains(key) {
                        continue;
                    }

                    // Redact sensitive fields
                    if self.config.redact_fields.contains(key) {
                        filtered.insert(key.clone(), Value::String("[REDACTED]".to_string()));
                    } else {
                        filtered.insert(key.clone(), self.filter_value(val)?);
                    }
                }

                // Sort keys if configured
                if self.config.sort_keys {
                    let sorted: BTreeMap<_,_> = filtered.into_iter().collect();
                    Ok(Value::Object(sorted.into_iter().collect()))
                } else {
                    Ok(Value::Object(filtered))
                }
            }
            Value::Array(arr) => {
                let filtered: Result<Vec<_>, _> = arr
                    .iter()
                    .map(|v| self.filter_value(v))
                    .collect();
                Ok(Value::Array(filtered?))
            }
            _ => Ok(value.clone()),
        }
    }

    fn format_value(
        &self,
        value: &Value,
    ) -> Result<String, Error> {
        // Use pretty JSON with custom formatting
        let mut output = Vec::new();
        let formatter = PrettyFormatter::with_indent(b"  ");
        let mut ser = Serializer::with_formatter(
            &mut output,
            formatter
        );
        value.serialize(&mut ser)?;
        Ok(String::from_utf8(output)?)
    }
}
```

### Comparison Engine

```rust
pub struct SnapshotComparator {
    config: ComparisonConfig,
}

pub struct ComparisonConfig {
    /// Allow fuzzy matching for certain types
    pub fuzzy_match: bool,
    /// Tolerance for floating point comparison
    pub float_tolerance: f64,
    /// Ignore array order
    pub ignore_array_order: bool,
}

pub struct ComparisonResult {
    pub matches: bool,
    pub differences: Vec<Difference>,
    pub summary: String,
}

pub enum Difference {
    TypeMismatch { path: String, expected: String, actual: String },
    ValueMismatch { path: String, expected: String, actual: String },
    MissingField { path: String },
    ExtraField { path: String },
}

impl SnapshotComparator {
    pub fn compare(
        &self,
        expected: &str,
        actual: &str,
    ) -> ComparisonResult {
        let expected_value: Value = serde_json::from_str(expected)
            .unwrap_or_else(|_| Value::String(expected.to_string()));
        let actual_value: Value = serde_json::from_str(actual)
            .unwrap_or_else(|_| Value::String(actual.to_string()));

        let differences = self.compare_values("", &expected_value, &actual_value);

        ComparisonResult {
            matches: differences.is_empty(),
            differences,
            summary: self.generate_summary(&expected_value, &actual_value),
        }
    }

    fn compare_values(
        &self,
        path: &str,
        expected: &Value,
        actual: &Value,
    ) -> Vec<Difference> {
        let mut differences = Vec::new();

        match (expected, actual) {
            (Value::Object(e), Value::Object(a)) => {
                for (key, e_val) in e {
                    let new_path = format!("{}.{}", path, key);
                    match a.get(key) {
                        Some(a_val) => {
                            differences.extend(
                                self.compare_values(&new_path, e_val, a_val)
                            );
                        }
                        None => {
                            differences.push(Difference::MissingField {
                                path: new_path,
                            });
                        }
                    }
                }

                for (key, _) in a {
                    if !e.contains_key(key) {
                        differences.push(Difference::ExtraField {
                            path: format!("{}.{}", path, key),
                        });
                    }
                }
            }
            (Value::Array(e), Value::Array(a)) => {
                if self.config.ignore_array_order {
                    // Sort and compare
                    let mut e_sorted = e.clone();
                    let mut a_sorted = a.clone();
                    e_sorted.sort_by(|a, b| self.compare_for_sort(a, b));
                    a_sorted.sort_by(|a, b| self.compare_for_sort(a, b));

                    for (i, (e_val, a_val)) in e_sorted.iter()
                        .zip(a_sorted.iter())
                        .enumerate() {
                        let new_path = format!("{}[{}]", path, i);
                        differences.extend(
                            self.compare_values(&new_path, e_val, a_val)
                        );
                    }
                } else {
                    for (i, (e_val, a_val)) in e.iter().zip(a.iter()).enumerate() {
                        let new_path = format!("{}[{}]", path, i);
                        differences.extend(
                            self.compare_values(&new_path, e_val, a_val)
                        );
                    }
                }
            }
            (e, a) if e != a => {
                differences.push(Difference::ValueMismatch {
                    path: path.to_string(),
                    expected: e.to_string(),
                    actual: a.to_string(),
                });
            }
            _ => {}
        }

        differences
    }
}
```

## Test Harness Integration

```rust
pub struct SnapshotTestContext {
    manager: Arc<SnapshotManager>,
    test_file: PathBuf,
    test_name: String,
    snapshot_counter: AtomicUsize,
}

impl SnapshotTestContext {
    pub async fn assert_matches(
        &self,
        value: &Value,
        name: Option<&str>,
    ) -> Result<(), TestError> {
        let snapshot_name = name
            .map(|n| n.to_string())
            .unwrap_or_else(|| {
                format!(
                    "{}",
                    self.test_name,
                    self.snapshot_counter.fetch_add(1, Ordering::SeqCst) + 1
                )
            });

        let serialized = self.manager.serialize(value)?;

        match self.manager.load(&self.test_file, &snapshot_name).await? {
            Some(existing) => {
                let comparison = self.manager.compare(&existing.content,&serialized);

                if !comparison.matches {
                    match self.manager.config().update_policy {
                        UpdatePolicy::None => {
                            return Err(TestError::SnapshotMismatch {
                                snapshot_name,
                                differences: comparison.differences,
                            });
                        }
                        UpdatePolicy::All => {
                            self.manager.save(&self.test_file, &Snapshot {
                                name: snapshot_name,
                                content: serialized,
                                metadata: self.create_metadata(),
                            }).await?;
                        }
                        UpdatePolicy::Interactive => {
                            self.prompt_update(&snapshot_name,&existing.content,&serialized).await?;
                        }
                        UpdatePolicy::New => {
                            return Err(TestError::SnapshotMismatch {
                                snapshot_name,
                                differences: comparison.differences,
                            });
                        }
                    }
                }
            }
            None => {
                // New snapshot
                self.manager.save(&self.test_file, &Snapshot {
                    name: snapshot_name,
                    content: serialized,
                    metadata: self.create_metadata(),
                }).await?;

                println!(
                    "Snapshot created: {}", snapshot_name);
            }
        }

        Ok(())
    }
}
```

## Best Practices

### 1. Selective Snapshotting

```typescript
// GOOD: Snapshots for stable data
await expectSnapshot(getUserSchema()).toMatchSnapshot("user-schema");

// BAD: Snapshots with unstable data
await expectSnapshot(getUsers()).toMatchSnapshot(); // IDs and timestamps vary

// GOOD: Exclude unstable fields
await expectSnapshot(getUsers()).toMatchSnapshot("users", {
  excludeFields: ["_id", "_creationTime"]
});
```

### 2. Meaningful Names

```typescript
// GOOD: Descriptive names
await expectSnapshot(emptyCart).toMatchSnapshot("cart-empty-state");
await expectSnapshot(fullCart).toMatchSnapshot("cart-with-items");

// BAD: Generic names
await expectSnapshot(result1).toMatchSnapshot();
await expectSnapshot(result2).toMatchSnapshot();
```

### 3. Review Process

```bash
# CI should never auto-update
orbit test --ci

# Local development - review changes
orbit test --update-snapshots=interactive

# Code review checklist:
# - Verify snapshot changes are intentional
# - Check no sensitive data in snapshots
# - Ensure snapshots don't include timestamps/IDs
```

## CI Integration

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Run tests
        run: orbit test --ci

      - name: Upload snapshot diffs
        if: failure()
        uses: actions/upload-artifact@v3
        with:
          name: snapshot-diffs
          path: |
            **/__snapshots__/**/*.snap
            **/snapshot-diffs/
```

## Related Specifications

- `testing.md` - Testing overview
- `testing_harness_spec.md` - Test harness
- `client_sdk.md` - Client SDK
