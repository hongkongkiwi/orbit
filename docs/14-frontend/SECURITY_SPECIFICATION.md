# Security Specification - Orbit Admin Dashboard

**Status:** Specification  
**Version:** 1.0  
**Date:** 2026-02-01

---

## Overview

Security requirements and implementation guidelines for the Orbit Admin Dashboard.

---

## Authentication Security

### JWT Token Handling

```rust
pub struct TokenConfig {
    pub access_token_lifetime_minutes: u64,    // 60
    pub refresh_token_lifetime_days: u64,      // 7
    pub remember_me_lifetime_days: u64,        // 30
    pub token_refresh_buffer_seconds: u64,     // 300 (5 min before expiry)
}

// Storage
pub enum TokenStorage {
    Memory,           // Default - cleared on page reload
    SessionStorage,   // Survives page reload, cleared on tab close
    LocalStorage,     // Remember me only - persistent
}
```

**Requirements:**
- REQ-SEC-AUTH-1: Access tokens stored in memory only (default)
- REQ-SEC-AUTH-2: Refresh tokens may use localStorage only with "remember me"
- REQ-SEC-AUTH-3: Tokens cleared on logout
- REQ-SEC-AUTH-4: Automatic token refresh before expiration
- REQ-SEC-AUTH-5: Logout all tabs on explicit logout (BroadcastChannel)

---

### Session Management

```rust
pub struct SessionConfig {
    pub idle_timeout_minutes: u64,             // 30
    pub max_session_duration_hours: u64,       // 8
    pub concurrent_session_limit: usize,       // 5
    pub warn_before_expiry_minutes: u64,       // 5
}
```

**Requirements:**
- REQ-SEC-SESS-1: Idle timeout warning shown 5 minutes before logout
- REQ-SEC-SESS-2: Automatic logout on idle timeout
- REQ-SEC-SESS-3: Show active sessions list with revoke capability
- REQ-SEC-SESS-4: Invalidate all sessions on password change

---

### Login Security

```rust
pub struct LoginSecurity {
    pub max_failed_attempts: usize,            // 5
    pub lockout_duration_minutes: u64,         // 15
    pub require_captcha_after_failures: usize, // 3
    pub enforce_password_complexity: bool,     // true
}
```

**Requirements:**
- REQ-SEC-LOGIN-1: Account lockout after 5 failed attempts
- REQ-SEC-LOGIN-2: Generic error messages ("Invalid credentials") to prevent user enumeration
- REQ-SEC-LOGIN-3: Rate limiting on login endpoint
- REQ-SEC-LOGIN-4: Log all login attempts (success and failure)

---

## XSS Prevention

### Content Security Policy

```http
Content-Security-Policy: 
  default-src 'self';
  script-src 'self' 'wasm-unsafe-inline';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: blob:;
  connect-src 'self' https://api.orbit.dev wss://api.orbit.dev;
  font-src 'self';
  object-src 'none';
  base-uri 'self';
  form-action 'self';
  frame-ancestors 'none';
```

**Requirements:**
- REQ-SEC-XSS-1: Strict CSP headers on all responses
- REQ-SEC-XSS-2: No inline scripts (except WASM bootstrap)
- REQ-SEC-XSS-3: No eval() or similar dynamic code execution
- REQ-SEC-XSS-4: All user input escaped before DOM insertion

---

### Output Encoding

```rust
pub fn escape_html(input: &str) -> String {
    input
        .replace('&', "&amp;")
        .replace('<', "&lt;")
        .replace('>', "&gt;")
        .replace('"', "&quot;")
        .replace('\'', "&#x27;")
}

// In Leptos components, use safe text interpolation
view! {
    // Safe - Leptos escapes by default
    <div>{user_input}</div>
    
    // Dangerous - only use with sanitized content
    <div inner_html={sanitized_html} />
}
```

---

## CSRF Protection

### Token-Based Protection

```rust
pub struct CsrfConfig {
    pub token_header_name: String,      // "X-CSRF-Token"
    pub token_cookie_name: String,      // "csrf_token"
    pub token_lifetime_minutes: u64,    // 60
}
```

**Requirements:**
- REQ-SEC-CSRF-1: CSRF token required for all state-changing requests
- REQ-SEC-CSRF-2: Double-submit cookie pattern
- REQ-SEC-CSRF-3: Token rotated on authentication

---

## Input Validation

### Client-Side Validation

```rust
pub struct ValidationRules {
    pub text: TextValidation,
    pub number: NumberValidation,
    pub email: EmailValidation,
    pub url: UrlValidation,
    pub json: JsonValidation,
}

pub struct TextValidation {
    pub max_length: usize,              // 10000 chars
    pub forbidden_chars: Vec<char>,     // ['<', '>', '\0']
    pub sanitize_html: bool,            // true
}

pub struct JsonValidation {
    pub max_depth: usize,               // 10
    pub max_size_bytes: usize,          // 1MB
    pub forbid_binary_data: bool,       // true
}
```

**Requirements:**
- REQ-SEC-INPUT-1: All user input validated before submission
- REQ-SEC-INPUT-2: Maximum length enforced on all text inputs
- REQ-SEC-INPUT-3: JSON depth limited to prevent stack overflow
- REQ-SEC-INPUT-4: File uploads validated for type and size

---

### File Upload Security

```rust
pub struct FileUploadConfig {
    pub max_file_size_mb: usize,        // 10
    pub allowed_extensions: Vec<String>, // ["jpg", "png", "pdf"]
    pub allowed_mime_types: Vec<String>, // ["image/jpeg", "image/png"]
    pub scan_for_malware: bool,         // true (if service available)
    pub store_outside_web_root: bool,   // true
}
```

**Requirements:**
- REQ-SEC-FILE-1: File type validation by extension AND MIME type
- REQ-SEC-FILE-2: File size limits enforced
- REQ-SEC-FILE-3: Randomized filenames on storage
- REQ-SEC-FILE-4: No direct execution of uploaded files

---

## API Security

### Request Security

```rust
pub struct ApiSecurityConfig {
    pub require_https: bool,                    // true in production
    pub enforce_content_type: bool,             // true
    pub max_request_size_mb: usize,             // 10
    pub request_timeout_seconds: u64,           // 30
    pub rate_limiting: RateLimitConfig,
}

pub struct RateLimitConfig {
    pub login_attempts_per_minute: usize,       // 10
    pub api_requests_per_minute: usize,         // 100
    pub bulk_operations_per_minute: usize,      // 5
}
```

**Requirements:**
- REQ-SEC-API-1: HTTPS only in production
- REQ-SEC-API-2: Content-Type: application/json required
- REQ-SEC-API-3: Request size limits
- REQ-SEC-API-4: Rate limiting on all endpoints
- REQ-SEC-API-5: Request ID for tracing

---

### Response Security Headers

```http
# Security Headers
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=(), camera=()
Strict-Transport-Security: max-age=31536000; includeSubDomains

# CORS (configured per environment)
Access-Control-Allow-Origin: https://admin.orbit.dev
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH
Access-Control-Allow-Headers: Content-Type, Authorization, X-CSRF-Token
Access-Control-Allow-Credentials: true
```

---

## Error Handling Security

### Error Information Disclosure

**Requirements:**
- REQ-SEC-ERR-1: No stack traces in production error responses
- REQ-SEC-ERR-2: Generic error messages to users
- REQ-SEC-ERR-3: Detailed errors logged server-side only
- REQ-SEC-ERR-4: Error IDs for support correlation

```rust
// Safe error response
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An error occurred. Please try again.",
    "error_id": "err_abc123xyz"
  }
}

// UNSAFE - never do this in production
{
  "error": {
    "message": "Database connection failed: postgres://user:pass@host/db",
    "stack_trace": "..."
  }
}
```

---

## Data Protection

### Sensitive Data Handling

```rust
pub enum DataClassification {
    Public,
    Internal,
    Confidential,       // PII, user data
    Restricted,         // Credentials, tokens
}

pub struct DataHandlingRules {
    pub classification: DataClassification,
    pub mask_in_logs: bool,
    pub encrypt_at_rest: bool,
    pub purge_after_days: Option<u64>,
}
```

**Requirements:**
- REQ-SEC-DATA-1: Passwords never logged or displayed
- REQ-SEC-DATA-2: API keys masked in UI (show only last 4 chars)
- REQ-SEC-DATA-3: PII encrypted at rest
- REQ-SEC-DATA-4: Audit logs retained for 90 days

---

### Local Storage Security

```rust
pub struct LocalStorageSecurity {
    pub encrypt_sensitive_data: bool,   // true
    pub encryption_key_rotation_days: u64, // 30
    pub clear_on_logout: Vec<String>,   // All auth-related keys
}
```

**Requirements:**
- REQ-SEC-STORAGE-1: Sensitive data encrypted in localStorage
- REQ-SEC-STORAGE-2: Auth tokens cleared on logout
- REQ-SEC-STORAGE-3: No sensitive data in URLs
- REQ-SEC-STORAGE-4: Mutation queue encrypted if contains PII

---

## Audit Logging

### Client-Side Audit Events

```rust
pub enum AuditEvent {
    Login { success: bool, method: String },
    Logout { reason: String },
    DataAccess { table: String, operation: String },
    DataModification { table: String, row_id: String, action: String },
    SettingsChange { setting: String, old_value: String, new_value: String },
    Export { table: String, row_count: usize },
}
```

**Requirements:**
- REQ-SEC-AUDIT-1: All authentication events logged
- REQ-SEC-AUDIT-2: All data modifications logged
- REQ-SEC-AUDIT-3: Bulk operations logged with row count
- REQ-SEC-AUDIT-4: Settings changes logged

---

## Browser Security

### iframe Protection

**Requirements:**
- REQ-SEC-FRAME-1: Dashboard cannot be embedded in iframe (clickjacking protection)
- REQ-SEC-FRAME-2: X-Frame-Options: DENY
- REQ-SEC-FRAME-3: CSP frame-ancestors 'none'

---

### Subresource Integrity

```html
<!-- For external resources (if any) -->
<script 
  src="https://cdn.example.com/lib.js"
  integrity="sha384-..."
  crossorigin="anonymous">
</script>
```

**Requirements:**
- REQ-SEC-SRI-1: SRI for any external scripts
- REQ-SEC-SRI-2: Self-hosted fonts preferred over CDNs

---

## Dependency Security

### Supply Chain Security

**Requirements:**
- REQ-SEC-DEPS-1: Regular dependency audits (`cargo audit`)
- REQ-SEC-DEPS-2: Pin dependency versions in Cargo.lock
- REQ-SEC-DEPS-3: Review new dependencies for security
- REQ-SEC-DEPS-4: Automated CVE scanning in CI/CD

---

## Security Checklist

### Pre-Deployment

- [ ] CSP headers configured
- [ ] HTTPS enforced
- [ ] Security headers present
- [ ] No debug/logging information in production
- [ ] Dependency audit passed
- [ ] Rate limiting enabled
- [ ] Input validation implemented
- [ ] XSS prevention tested
- [ ] CSRF protection active

### Runtime

- [ ] Authentication working
- [ ] Session timeout functioning
- [ ] Token refresh working
- [ ] Logout clears all data
- [ ] Error messages are generic
- [ ] File uploads validated
- [ ] API rate limiting active

---

## Security Contacts

- Security issues: security@orbit.dev
- Incident response: incident@orbit.dev

---

*Security Specification v1.0 - Ready for implementation*
