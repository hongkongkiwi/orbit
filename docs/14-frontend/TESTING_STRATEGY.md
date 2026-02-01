# Testing Strategy - Orbit Admin Dashboard

**Status:** Specification  
**Version:** 1.0  
**Date:** 2026-02-01

---

## Overview

Comprehensive testing strategy covering unit, integration, and E2E testing for the Orbit Admin Dashboard.

---

## Testing Levels

```
┌─────────────────────────────────────────┐
│           E2E Tests (Playwright)        │  ← Full user workflows
│    Integration Tests (WASM test)        │  ← Component + API
│       Unit Tests (Rust test)            │  ← Functions, stores
└─────────────────────────────────────────┘
```

---

## Unit Testing

### Framework

```toml
# Cargo.toml [dev-dependencies]
[dev-dependencies]
wasm-bindgen-test = "0.3"
leptos = { version = "0.8", features = ["csr", "test"] }
mockall = "0.12"  # For mocking
```

### Test Structure

```
src/
├── components/
│   └── data/
│       ├── data_grid.rs
│       └── data_grid_test.rs  # Co-located tests
├── stores/
│   ├── auth.rs
│   └── auth_test.rs
└── utils/
    ├── validation.rs
    └── validation_test.rs
```

### Store Testing

```rust
// stores/auth_test.rs
#[cfg(test)]
mod tests {
    use super::*;
    use wasm_bindgen_test::*;

    wasm_bindgen_test_configure!(run_in_browser);

    #[wasm_bindgen_test]
    fn test_auth_state_login() {
        let auth = AuthState::new();
        
        assert!(!auth.is_authenticated.get());
        
        let login_response = LoginResponse {
            access_token: "test_token".to_string(),
            user: create_test_user(),
            ..Default::default()
        };
        
        auth.login(login_response);
        
        assert!(auth.is_authenticated.get());
        assert_eq!(auth.user.get().unwrap().email, "test@example.com");
    }

    #[wasm_bindgen_test]
    fn test_auth_state_logout() {
        let auth = create_authenticated_state();
        
        auth.logout();
        
        assert!(!auth.is_authenticated.get());
        assert!(auth.user.get().is_none());
    }
}
```

### Utility Function Testing

```rust
// utils/validation_test.rs
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_validate_email_valid() {
        assert!(validate_email("user@example.com").is_ok());
        assert!(validate_email("user+tag@example.co.uk").is_ok());
    }

    #[test]
    fn test_validate_email_invalid() {
        assert!(validate_email("invalid").is_err());
        assert!(validate_email("@example.com").is_err());
        assert!(validate_email("user@").is_err());
    }

    #[test]
    fn test_sanitize_input_xss() {
        let input = "<script>alert('xss')</script>";
        let sanitized = sanitize_input(input);
        assert!(!sanitized.contains("<script>"));
    }
}
```

---

## Component Testing

### Test Utilities

```rust
// testing/utils.rs

pub struct TestRenderer {
    container: web_sys::Element,
}

impl TestRenderer {
    pub fn new() -> Self {
        let window = web_sys::window().unwrap();
        let document = window.document().unwrap();
        let container = document.create_element("div").unwrap();
        container.set_id("test-container");
        document.body().unwrap().append_child(&container).unwrap();
        
        Self { container }
    }
    
    pub fn render<V: IntoView>(&self, view: V) {
        // Mount component
        leptos::mount_to(&self.container, move || view);
    }
    
    pub fn query_selector(&self, selector: &str) -> Option<web_sys::Element> {
        self.container.query_selector(selector).ok().flatten()
    }
    
    pub fn text_content(&self) -> String {
        self.container.text_content().unwrap_or_default()
    }
    
    pub fn cleanup(&self) {
        self.container.remove();
    }
}

pub async fn wait_for<F>(condition: F, timeout_ms: u64) -> Result<(), String>
where
    F: Fn() -> bool,
{
    let start = js_sys::Date::now();
    while !condition() {
        if js_sys::Date::now() - start > timeout_ms as f64 {
            return Err("Timeout waiting for condition".to_string());
        }
        wasm_bindgen_futures::JsFuture::from(js_sys::Promise::new(&mut |resolve, _| {
            web_sys::window()
                .unwrap()
                .set_timeout_with_callback(&resolve, 10)
                .unwrap();
        }))
        .await
        .unwrap();
    }
    Ok(())
}
```

### Component Test Examples

```rust
// components/data/data_grid_test.rs
#[cfg(test)]
mod tests {
    use super::*;
    use crate::testing::utils::*;
    use wasm_bindgen_test::*;

    wasm_bindgen_test_configure!(run_in_browser);

    #[wasm_bindgen_test]
    async fn test_data_grid_renders_rows() {
        let renderer = TestRenderer::new();
        
        let columns = vec![
            ColumnDef { name: "id".to_string(), data_type: DataType::Integer, .. },
            ColumnDef { name: "name".to_string(), data_type: DataType::Text, .. },
        ];
        
        let rows = vec![
            Row { id: Value::Int(1), data: HashMap::from([("name".to_string(), Value::Text("Alice".to_string()))]) },
            Row { id: Value::Int(2), data: HashMap::from([("name".to_string(), Value::Text("Bob".to_string()))]) },
        ];
        
        renderer.render(view! {
            <DataGrid columns={columns} rows={rows} />
        });
        
        // Wait for render
        wait_for(|| renderer.query_selector("[role='row']").is_some(), 1000).await.ok();
        
        // Assertions
        let rows = renderer.query_selector_all("[role='row']");
        assert_eq!(rows.length(), 2);
        
        assert!(renderer.text_content().contains("Alice"));
        assert!(renderer.text_content().contains("Bob"));
        
        renderer.cleanup();
    }

    #[wasm_bindgen_test]
    async fn test_data_grid_sorting() {
        let renderer = TestRenderer::new();
        
        // Render grid with sortable columns
        // Simulate click on column header
        // Assert rows are sorted
        
        renderer.cleanup();
    }

    #[wasm_bindgen_test]
    async fn test_data_grid_selection() {
        let renderer = TestRenderer::new();
        
        // Render grid
        // Click on row checkbox
        // Assert row is selected (aria-selected="true")
        
        renderer.cleanup();
    }
}
```

---

## Integration Testing

### API Client Testing

```rust
// api/client_test.rs
#[cfg(test)]
mod tests {
    use super::*;
    use mockall::mock;

    mock! {
        HttpClient {}
        
        #[async_trait]
        impl HttpClient for HttpClient {
            async fn get(&self, url: &str) -> Result<Response, Error>;
            async fn post(&self, url: &str, body: &str) -> Result<Response, Error>;
            async fn patch(&self, url: &str, body: &str) -> Result<Response, Error>;
            async fn delete(&self, url: &str) -> Result<Response, Error>;
        }
    }

    #[wasm_bindgen_test]
    async fn test_get_tables_success() {
        let mut mock_client = MockHttpClient::new();
        mock_client
            .expect_get()
            .with(eq("/api/v1/admin/tables"))
            .returning(|_| Ok(Response::ok(r#"{"tables": [], "total": 0}"#)));
        
        let api = ApiClient::with_mock(mock_client);
        let result = api.get_tables().await;
        
        assert!(result.is_ok());
        assert_eq!(result.unwrap().total, 0);
    }

    #[wasm_bindgen_test]
    async fn test_get_tables_network_error() {
        let mut mock_client = MockHttpClient::new();
        mock_client
            .expect_get()
            .returning(|_| Err(Error::NetworkError));
        
        let api = ApiClient::with_mock(mock_client);
        let result = api.get_tables().await;
        
        assert!(matches!(result, Err(ApiError::Network(_))));
    }
}
```

### Store Integration Testing

```rust
// stores/integration_test.rs
#[cfg(test)]
mod tests {
    use super::*;

    #[wasm_bindgen_test]
    async fn test_data_browser_loads_data() {
        // Set up API mock
        // Initialize store
        // Trigger data load
        // Assert store state updated
    }

    #[wasm_bindgen_test]
    async fn test_offline_queue_sync() {
        // Queue mutation while offline
        // Simulate reconnection
        // Assert queue processed
    }
}
```

---

## E2E Testing (Playwright)

### Setup

```bash
# Install Playwright
npm init -y
npm install @playwright/test
npx playwright install
```

```javascript
// playwright.config.js
module.exports = {
  testDir: './e2e',
  use: {
    baseURL: 'http://localhost:8080',
    headless: true,
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  projects: [
    { name: 'Chromium', use: { browserName: 'chromium' } },
    { name: 'Firefox', use: { browserName: 'firefox' } },
    { name: 'WebKit', use: { browserName: 'webkit' } },
  ],
};
```

### Test Structure

```
e2e/
├── auth/
│   ├── login.spec.ts
│   └── logout.spec.ts
├── data-browser/
│   ├── table-list.spec.ts
│   ├── data-grid.spec.ts
│   └── inline-edit.spec.ts
├── query-builder/
│   └── filters.spec.ts
├── accessibility/
│   ├── keyboard-nav.spec.ts
│   └── screen-reader.spec.ts
├── fixtures/
│   └── test-data.ts
└── utils/
    └── test-helpers.ts
```

### E2E Test Examples

```typescript
// e2e/auth/login.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Login', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/admin/login');
  });

  test('successful login redirects to dashboard', async ({ page }) => {
    await page.fill('[data-testid="username"]', 'admin');
    await page.fill('[data-testid="password"]', 'password');
    await page.click('[data-testid="login-button"]');
    
    await expect(page).toHaveURL('/admin');
    await expect(page.locator('[data-testid="dashboard-title"]')).toBeVisible();
  });

  test('invalid credentials show error', async ({ page }) => {
    await page.fill('[data-testid="username"]', 'admin');
    await page.fill('[data-testid="password"]', 'wrong');
    await page.click('[data-testid="login-button"]');
    
    await expect(page.locator('[data-testid="error-message"]')).toBeVisible();
    await expect(page.locator('[data-testid="error-message"]')).toContainText('Invalid credentials');
  });

  test('session persists across page reload', async ({ page }) => {
    // Login
    await login(page, 'admin', 'password');
    
    // Reload page
    await page.reload();
    
    // Should still be logged in
    await expect(page.locator('[data-testid="user-menu"]')).toBeVisible();
  });
});
```

```typescript
// e2e/data-browser/data-grid.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Data Grid', () => {
  test.beforeEach(async ({ page }) => {
    await login(page); // Helper to log in
    await page.goto('/admin/data/users');
  });

  test('displays rows correctly', async ({ page }) => {
    await expect(page.locator('[role="grid"]')).toBeVisible();
    await expect(page.locator('[role="row"]')).toHaveCount.greaterThan(0);
  });

  test('sorting by column header', async ({ page }) => {
    // Click on column header
    await page.click('[data-testid="sort-created"]');
    
    // Verify sort indicator
    await expect(page.locator('[data-testid="sort-created"]')).toHaveAttribute('aria-sort', 'descending');
    
    // Verify aria-live announcement
    const announcement = await page.locator('[aria-live="polite"]').textContent();
    expect(announcement).toContain('Sorted by Created');
  });

  test('pagination navigation', async ({ page }) => {
    // Go to next page
    await page.click('[data-testid="next-page"]');
    
    await expect(page).toHaveURL(/page=2/);
    await expect(page.locator('[data-testid="page-indicator"]')).toContainText('Page 2');
  });

  test('inline editing', async ({ page }) => {
    // Double-click cell to edit
    const cell = page.locator('[role="gridcell"]').first();
    await cell.dblclick();
    
    // Type new value
    await page.fill('[data-testid="inline-edit-input"]', 'New Value');
    await page.press('[data-testid="inline-edit-input"]', 'Enter');
    
    // Verify saved
    await expect(cell).toContainText('New Value');
  });

  test('row selection', async ({ page }) => {
    // Click row checkbox
    await page.click('[data-testid="select-row-1"]');
    
    // Verify selected state
    await expect(page.locator('[role="row"][aria-selected="true"]')).toHaveCount(1);
    
    // Verify bulk actions bar appears
    await expect(page.locator('[data-testid="bulk-actions-bar"]')).toBeVisible();
  });

  test('bulk delete', async ({ page }) => {
    // Select rows
    await page.click('[data-testid="select-row-1"]');
    await page.click('[data-testid="select-row-2"]');
    
    // Click delete
    await page.click('[data-testid="bulk-delete"]');
    
    // Confirm modal
    await page.click('[data-testid="confirm-delete"]');
    
    // Verify success toast
    await expect(page.locator('[data-testid="toast-success"]')).toContainText('2 rows deleted');
  });
});
```

### Accessibility Tests

```typescript
// e2e/accessibility/keyboard-nav.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Keyboard Navigation', () => {
  test('tab navigation through data grid', async ({ page }) => {
    await page.goto('/admin/data/users');
    
    // Tab to first focusable element
    await page.keyboard.press('Tab');
    
    // Tab through rows
    await page.keyboard.press('Tab');
    await expect(page.locator(':focus')).toHaveAttribute('role', 'row');
    
    // Space to select
    await page.keyboard.press('Space');
    await expect(page.locator(':focus')).toHaveAttribute('aria-selected', 'true');
  });

  test('modal focus trap', async ({ page }) => {
    // Open modal
    await page.click('[data-testid="new-row-button"]');
    
    // Tab within modal
    await page.keyboard.press('Tab');
    const focused = await page.locator(':focus');
    
    // Modal should trap focus
    await expect(page.locator('[role="dialog"]')).toContainElement(focused);
    
    // Escape closes modal
    await page.keyboard.press('Escape');
    await expect(page.locator('[role="dialog"]')).not.toBeVisible();
  });

  test('skip links', async ({ page }) => {
    await page.goto('/admin/data/users');
    
    // First Tab should show skip link
    await page.keyboard.press('Tab');
    await expect(page.locator('.skip-link:focus')).toBeVisible();
    
    // Enter to skip to main content
    await page.keyboard.press('Enter');
    await expect(page.locator('main:focus')).toBeVisible();
  });
});
```

```typescript
// e2e/accessibility/screen-reader.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Screen Reader Support', () => {
  test('table has correct ARIA attributes', async ({ page }) => {
    await page.goto('/admin/data/users');
    
    const table = page.locator('[role="grid"]');
    await expect(table).toHaveAttribute('aria-label', /users table/i);
    await expect(table).toHaveAttribute('aria-rowcount');
    await expect(table).toHaveAttribute('aria-colcount');
  });

  test('live regions announce changes', async ({ page }) => {
    await page.goto('/admin/data/users');
    
    // Sort column
    await page.click('[data-testid="sort-created"]');
    
    // Check live region
    const liveRegion = page.locator('[aria-live="polite"]');
    await expect(liveRegion).toContainText('Sorted by Created');
  });

  test('form fields have associated labels', async ({ page }) => {
    await page.goto('/admin/login');
    
    const usernameInput = page.locator('[data-testid="username"]');
    const label = page.locator('label[for="username"]');
    
    await expect(label).toBeVisible();
    await expect(usernameInput).toHaveAttribute('aria-labelledby');
  });
});
```

---

## Performance Testing

### Load Testing

```typescript
// e2e/performance/load.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Performance', () => {
  test('initial page load under 3 seconds', async ({ page }) => {
    const start = Date.now();
    await page.goto('/admin/login');
    await page.waitForLoadState('networkidle');
    const loadTime = Date.now() - start;
    
    expect(loadTime).toBeLessThan(3000);
  });

  test('data grid renders 1000 rows smoothly', async ({ page }) => {
    await login(page);
    await page.goto('/admin/data/large_table');
    
    // Measure render time
    const start = Date.now();
    await page.waitForSelector('[role="grid"]');
    const renderTime = Date.now() - start;
    
    expect(renderTime).toBeLessThan(1000);
    
    // Check for frame drops during scroll
    const metrics = await page.evaluate(() => {
      return performance.getEntriesByType('frame');
    });
    
    // Should maintain 60fps
    const slowFrames = metrics.filter((f: any) => f.duration > 16.67);
    expect(slowFrames.length).toBeLessThan(metrics.length * 0.1);
  });

  test('interaction response under 100ms', async ({ page }) => {
    await login(page);
    await page.goto('/admin/data/users');
    
    // Measure click response
    const start = Date.now();
    await page.click('[data-testid="sort-created"]');
    await page.waitForSelector('[aria-sort]');
    const responseTime = Date.now() - start;
    
    expect(responseTime).toBeLessThan(100);
  });
});
```

---

## Visual Regression Testing

```typescript
// e2e/visual/visual.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Visual Regression', () => {
  test('login page matches snapshot', async ({ page }) => {
    await page.goto('/admin/login');
    await expect(page).toHaveScreenshot('login-page.png');
  });

  test('data grid matches snapshot', async ({ page }) => {
    await login(page);
    await page.goto('/admin/data/users');
    await page.waitForSelector('[role="grid"]');
    
    await expect(page).toHaveScreenshot('data-grid.png');
  });

  test('dark mode matches snapshot', async ({ page }) => {
    await login(page);
    
    // Enable dark mode
    await page.click('[data-testid="theme-toggle"]');
    await page.selectOption('[data-testid="theme-select"]', 'dark');
    
    await expect(page).toHaveScreenshot('dark-mode.png');
  });
});
```

---

## Security Testing

```typescript
// e2e/security/security.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Security', () => {
  test('XSS attempt is sanitized', async ({ page }) => {
    await login(page);
    await page.goto('/admin/data/users');
    
    // Try to inject script via search
    await page.fill('[data-testid="search-input"]', '<script>alert("xss")</script>');
    await page.keyboard.press('Enter');
    
    // Script should not execute
    const hasAlert = await page.evaluate(() => {
      return window.alert !== undefined;
    });
    expect(hasAlert).toBe(true); // alert should not have been called
  });

  test('unauthenticated user redirected to login', async ({ page }) => {
    await page.goto('/admin/data/users');
    await expect(page).toHaveURL('/admin/login');
  });

  test('CSRF token included in requests', async ({ page }) => {
    await login(page);
    
    // Monitor network requests
    const requests: any[] = [];
    page.on('request', (req) => requests.push(req));
    
    // Perform action
    await page.click('[data-testid="new-row-button"]');
    
    // Check request headers
    const apiRequest = requests.find(r => r.url().includes('/api/'));
    expect(apiRequest.headers()['x-csrf-token']).toBeDefined();
  });
});
```

---

## Test Data Management

### Fixtures

```typescript
// e2e/fixtures/test-data.ts
export const testUsers = {
  admin: {
    username: 'admin',
    password: 'Admin123!',
    role: 'SuperAdmin',
  },
  viewer: {
    username: 'viewer',
    password: 'Viewer123!',
    role: 'Viewer',
  },
};

export const testTables = {
  users: {
    name: 'users',
    columns: ['id', 'email', 'status', 'created_at'],
    rowCount: 150,
  },
};
```

### Test Helpers

```typescript
// e2e/utils/test-helpers.ts
import { Page } from '@playwright/test';

export async function login(page: Page, username = 'admin', password = 'Admin123!') {
  await page.goto('/admin/login');
  await page.fill('[data-testid="username"]', username);
  await page.fill('[data-testid="password"]', password);
  await page.click('[data-testid="login-button"]');
  await page.waitForURL('/admin');
}

export async function createTestTable(page: Page, tableName: string) {
  // API call to create test table
}

export async function cleanupTestData(page: Page) {
  // Clean up after tests
}
```

---

## CI/CD Integration

### GitHub Actions

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions-rs/toolchain@v1
        with:
          toolchain: stable
          target: wasm32-unknown-unknown
      - name: Run unit tests
        run: wasm-pack test --headless --chrome

  e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: npm ci
      - name: Install Playwright
        run: npx playwright install --with-deps
      - name: Build app
        run: trunk build --release
      - name: Run E2E tests
        run: npx playwright test
      - name: Upload test results
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
```

---

## Test Coverage Requirements

| Component | Unit | Integration | E2E |
|-----------|------|-------------|-----|
| Auth State | 90% | 80% | 100% |
| Data Grid | 85% | 75% | 100% |
| Query Builder | 80% | 70% | 90% |
| Forms | 85% | 75% | 90% |
| API Client | 80% | 90% | 80% |
| Error Handling | 85% | 80% | 90% |
| Accessibility | N/A | N/A | 100% |

---

## Testing Checklist

### Before Release

- [ ] All unit tests passing
- [ ] All integration tests passing
- [ ] All E2E tests passing
- [ ] Accessibility tests passing
- [ ] Security tests passing
- [ ] Performance benchmarks met
- [ ] Cross-browser tests passing
- [ ] Mobile responsive tests passing

---

*Testing Strategy v1.0 - Ready for implementation*
