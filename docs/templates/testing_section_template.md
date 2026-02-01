# Testing Section Template

Copy this template into every feature specification document.

---

## Testing

### Test Coverage Requirements

| Test Type | Target | Files | Tools |
|-----------|--------|-------|-------|
| Unit Tests | 90%+ line coverage | `src/**/*.test.rs` | `cargo test` |
| Integration Tests | 100% of public APIs | `tests/integration_*.rs` | `cargo test --test '*'` |
| Property Tests | Core invariants | `tests/property_*.rs` | `proptest` |
| Snapshot Tests | Stable outputs | `tests/snapshot_*.rs` | `insta` |
| System Tests | Critical workflows | `tests/system/*.rs` | `cargo test --test system*` |

### Test Requirements

#### Functional Tests

| ID | Description | Priority | Test Type |
|----|-------------|----------|-----------|
| T-001 | [Happy path: normal operation] | Required | Unit |
| T-002 | [Error case: invalid input] | Required | Unit |
| T-003 | [Edge case: empty/null input] | Required | Unit |
| T-004 | [Boundary: maximum size] | Required | Unit |
| T-005 | [Integration: component interaction] | Required | Integration |
| T-006 | [System: end-to-end workflow] | Required | System |

#### Performance Tests

| ID | Scenario | Target | Tool |
|----|----------|--------|------|
| P-001 | [Operation under normal load] | [Metric] | Criterion |
| P-002 | [Operation under stress] | [Metric] | Load test |
| P-003 | [Memory usage] | [Limit] | Valgrind/heaptrack |

#### Robustness Tests

| ID | Scenario | Expected Behavior |
|----|----------|-------------------|
| R-001 | [Invalid/malformed input] | Graceful error, no panic |
| R-002 | [Resource exhaustion] | Clear error message |
| R-003 | [Concurrent access] | Thread-safe, no races |
| R-004 | [Network failure] | Appropriate timeout/retry |

### Test Vectors

```rust
/// Test data for [feature name]
pub static TEST_VECTORS: &[TestVector] = &[
    TestVector {
        name: "[descriptive name]",
        input: &[/* bytes or structure */],
        expected: &[/* expected output */],
        description: "[what this tests]",
    },
    // Add more test vectors...
];
```

### Example Test Implementations

#### Unit Test Example

```rust
#[cfg(test)]
mod tests {
    use super::*;

    /// Test: [what is being tested]
    ///
    /// Requirements: T-001, T-002
    /// Related Spec: Section X.Y
    #[test]
    fn test_[component]_[scenario]_[expected]() {
        // Arrange
        let input = /* test input */;
        let expected = /* expected output */;

        // Act
        let result = component.operation(input);

        // Assert
        assert_eq!(result, expected);
    }

    /// Test: [edge case]
    ///
    /// Requirement: T-003
    #[test]
    fn test_[component]_handles_empty_input() {
        let result = component.operation("");
        assert!(result.is_err());
        assert!(matches!(result.unwrap_err(), Error::InvalidInput(_)));
    }
}
```

#### Integration Test Example

```rust
/// Integration test: [component interaction]
///
/// Verifies that [component A] correctly interacts with [component B]
/// under [scenario].
#[tokio::test]
async fn test_[feature]_integration_[scenario]() {
    // Setup test environment
    let (component_a, component_b) = setup_test_env().await;

    // Execute interaction
    let result = component_a.call(component_b, test_input).await;

    // Verify both components in expected state
    assert!(result.is_ok());
    assert_eq!(component_b.state(), expected_state);
}
```

#### Property Test Example

```rust
use proptest::prelude::*;

/// Property: [invariant that must hold]
///
/// For all valid inputs, [operation] should maintain [property].
proptest! {
    #[test]
    fn test_[property]_invariant(
        input in arb_[input_type]()
    ) {
        let result = operation(input.clone());

        // Invariant: [what should always be true]
        prop_assert!(
            check_invariant(&input, &result),
            "Invariant violated for input: {:?}",
            input
        );
    }
}

/// Arbitrary generator for test inputs
fn arb_[input_type]() -> impl Strategy<Value = [Type]> {
    // Define input generation strategy
}
```

#### Snapshot Test Example

```rust
/// Snapshot test: [stable output format]
///
/// Output format should remain stable unless explicitly changed.
#[test]
fn test_[output]_format() {
    let output = generate_output(test_input());
    insta::assert_yaml_snapshot!(output);
}
```

### Test Data

#### Fixtures

| File | Contents | Used By |
|------|----------|---------|
| `tests/fixtures/[name].json` | [Description] | T-001, T-002 |
| `tests/fixtures/[name].sql` | [Description] | T-005, T-006 |

#### Mock Implementations

```rust
/// Mock [dependency] for testing
pub struct Mock[Dependency] {
    // Mock state and configuration
}

impl [Trait] for Mock[Dependency] {
    // Mock implementations that return test data
}
```

### Coverage Exclusions

The following are excluded from coverage requirements:
- Debug logging statements
- Panic/unreachable code paths (defensive programming)
- Generated code (protobuf, etc.)
- Test utilities themselves

### Debugging Failed Tests

```bash
# Run specific test with output
cargo test test_name -- --nocapture

# Run with backtrace on failure
RUST_BACKTRACE=1 cargo test test_name

# Run with logging
RUST_LOG=debug cargo test test_name -- --nocapture

# Run with single thread (for debugging races)
cargo test test_name -- --test-threads=1
```

---

## Usage

1. Copy this template into your feature document
2. Remove sections that don't apply
3. Fill in specific test cases and requirements
4. Reference specific requirements (T-001, etc.) in test code comments
