# API Specifications - Orbit Admin Dashboard

**Status:** Specification  
**Version:** 1.0  
**Date:** 2026-02-01

---

## Overview

This document defines the complete API interface between the Orbit Admin Dashboard frontend and backend.

---

## Base Configuration

```rust
pub struct ApiConfig {
    pub base_url: String,           // "/api/v1/admin"
    pub timeout_seconds: u64,       // 30
    pub retry_attempts: usize,      // 3
    pub retry_backoff_ms: u64,      // 1000
}

// Standard headers for all requests
// Authorization: Bearer {jwt_token}
// Content-Type: application/json
// X-Request-ID: {uuid}  // For tracing
```

---

## Authentication Endpoints

### POST /auth/login

Authenticate admin user.

**Request:**
```rust
pub struct LoginRequest {
    pub username: String,
    pub password: String,
    pub remember_me: bool,  // Extended session
}
```

**Response (200 OK):**
```rust
pub struct LoginResponse {
    pub access_token: String,       // JWT, expires in 1 hour
    pub refresh_token: String,      // JWT, expires in 7 days
    pub token_type: String,         // "Bearer"
    pub expires_in: u64,            // 3600 seconds
    pub user: AdminUser,
}

pub struct AdminUser {
    pub id: String,
    pub username: String,
    pub email: String,
    pub role: AdminRole,
    pub permissions: Vec<String>,
}

pub enum AdminRole {
    SuperAdmin,
    Admin,
    Viewer,
}
```

**Errors:**
- `400 Bad Request` - Invalid JSON
- `401 Unauthorized` - Invalid credentials
- `429 Too Many Requests` - Rate limited

---

### POST /auth/refresh

Refresh access token.

**Request:**
```rust
pub struct RefreshRequest {
    pub refresh_token: String,
}
```

**Response (200 OK):**
```rust
pub struct RefreshResponse {
    pub access_token: String,
    pub expires_in: u64,
}
```

**Errors:**
- `401 Unauthorized` - Invalid or expired refresh token

---

### POST /auth/logout

Invalidate current session.

**Request:** Empty body (uses auth header)

**Response (204 No Content):** Success

---

## Table Management Endpoints

### GET /tables

List all tables in the database.

**Query Parameters:**
- `search` (optional) - Filter by name
- `sort` (optional) - Sort field (name, created_at, row_count)
- `order` (optional) - asc or desc

**Response (200 OK):**
```rust
pub struct ListTablesResponse {
    pub tables: Vec<TableInfo>,
    pub total: usize,
}

pub struct TableInfo {
    pub name: String,
    pub row_count: u64,
    pub size_bytes: u64,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub primary_key: String,
    pub has_indexes: bool,
}
```

---

### GET /tables/{name}

Get table schema.

**Response (200 OK):**
```rust
pub struct TableSchemaResponse {
    pub name: String,
    pub columns: Vec<ColumnDef>,
    pub indexes: Vec<IndexDef>,
    pub constraints: Vec<ConstraintDef>,
    pub row_count: u64,
}

pub struct ColumnDef {
    pub name: String,
    pub data_type: DataType,
    pub is_nullable: bool,
    pub is_primary_key: bool,
    pub default_value: Option<String>,
    pub max_length: Option<usize>,
}

pub enum DataType {
    Text,
    Integer,
    Float,
    Boolean,
    Timestamp,
    Uuid,
    Json,
    Jsonb,
    Bytes,
    Vector { dimensions: usize },
    Reference { table: String },
    Enum { variants: Vec<String> },
}

pub struct IndexDef {
    pub name: String,
    pub columns: Vec<String>,
    pub is_unique: bool,
    pub index_type: IndexType,  // BTree, Hash, GIN, etc.
}

pub struct ConstraintDef {
    pub name: String,
    pub constraint_type: ConstraintType,  // PrimaryKey, ForeignKey, Unique, Check
    pub columns: Vec<String>,
    pub referenced_table: Option<String>,  // For FK
    pub referenced_columns: Option<Vec<String>>,  // For FK
}
```

**Errors:**
- `404 Not Found` - Table doesn't exist

---

### GET /tables/{name}/rows

Get paginated rows from table.

**Query Parameters:**
- `page` (default: 1) - Page number
- `page_size` (default: 50) - Rows per page (max: 500)
- `sort` (optional) - Column to sort by
- `order` (default: asc) - Sort order
- `filters` (optional) - JSON-encoded filter array

**Response (200 OK):**
```rust
pub struct ListRowsResponse {
    pub rows: Vec<Row>,
    pub pagination: PaginationInfo,
    pub meta: QueryMeta,
}

pub struct Row {
    pub id: Value,  // Primary key value
    pub data: HashMap<String, Value>,  // All column values
}

pub struct PaginationInfo {
    pub page: usize,
    pub page_size: usize,
    pub total_pages: usize,
    pub total_rows: u64,
    pub has_next_page: bool,
    pub has_previous_page: bool,
}

pub struct QueryMeta {
    pub execution_time_ms: u64,
    pub cached: bool,
    pub cache_hit_rate: Option<f64>,
    pub query_id: String,  // For debugging
}
```

---

### POST /tables/{name}/rows

Create new row.

**Request:**
```rust
pub struct CreateRowRequest {
    pub data: HashMap<String, Value>,
}
```

**Response (201 Created):**
```rust
pub struct CreateRowResponse {
    pub id: Value,
    pub row: Row,
    pub created_at: DateTime<Utc>,
}
```

**Errors:**
- `400 Bad Request` - Validation error
- `409 Conflict` - Unique constraint violation

**Error Response (400):**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "request_id": "req_abc123",
    "timestamp": "2024-01-15T14:32:01Z",
    "details": {
      "fields": [
        {
          "field": "email",
          "error": "INVALID_FORMAT",
          "message": "Please enter a valid email address"
        }
      ]
    }
  }
}
```

---

### PATCH /tables/{name}/rows/{id}

Update row.

**Request:**
```rust
pub struct UpdateRowRequest {
    pub data: HashMap<String, Value>,  // Only changed fields
    pub version: Option<String>,  // For conflict detection (ETag)
}
```

**Response (200 OK):**
```rust
pub struct UpdateRowResponse {
    pub row: Row,
    pub updated_at: DateTime<Utc>,
    pub new_version: String,  // For conflict detection
}
```

**Errors:**
- `400 Bad Request` - Validation error
- `404 Not Found` - Row doesn't exist
- `409 Conflict` - Concurrent modification (version mismatch)

**Error Response (409 Conflict):**
```json
{
  "error": {
    "code": "CONCURRENT_MODIFICATION",
    "message": "Row was modified by another user",
    "request_id": "req_def456",
    "timestamp": "2024-01-15T14:32:01Z",
    "details": {
      "current_version": "v3",
      "your_version": "v2",
      "conflicting_fields": ["status", "updated_at"]
    }
  }
}
```

---

### DELETE /tables/{name}/rows/{id}

Delete row.

**Response (204 No Content):** Success

**Errors:**
- `404 Not Found` - Row doesn't exist
- `409 Conflict` - Foreign key constraint violation

---

## Visual Query Endpoints

### POST /tables/{name}/query

Execute visual query (filter/sort).

**Request:**
```rust
pub struct VisualQueryRequest {
    pub filters: Vec<VisualFilter>,
    pub sort: Vec<SortClause>,
    pub limit: Option<usize>,  // Max 1000
    pub offset: Option<usize>,
}

pub struct VisualFilter {
    pub field: String,
    pub operator: FilterOperator,
    pub value: Value,
}

pub enum FilterOperator {
    Eq, Ne, Gt, Gte, Lt, Lte,
    Contains, StartsWith, EndsWith,
    In, NotIn,
    IsNull, IsNotNull,
    Between { min: Value, max: Value },
}

pub struct SortClause {
    pub field: String,
    pub direction: SortDirection,  // Asc, Desc
}
```

**Response (200 OK):**
```rust
pub struct VisualQueryResponse {
    pub rows: Vec<Row>,
    pub total_rows: u64,  // Total matching rows (for pagination)
    pub execution_time_ms: u64,
    pub applied_filters: Vec<AppliedFilter>,  // Normalized filters
}

pub struct AppliedFilter {
    pub field: String,
    pub operator: String,
    pub value: String,  // Formatted for display
}
```

**Limits:**
- Max 1000 rows returned
- Max 10 filters
- Max 3 sort clauses

---

## Bulk Operation Endpoints

### POST /bulk/delete

Delete multiple rows.

**Request:**
```rust
pub struct BulkDeleteRequest {
    pub table: String,
    pub ids: Vec<Value>,
    pub confirm_destructive: bool,  // Required for >100 rows
}
```

**Response (200 OK):**
```rust
pub struct BulkDeleteResponse {
    pub operation_id: String,
    pub deleted_count: usize,
    pub failed: Vec<BulkOperationError>,
    pub execution_time_ms: u64,
}

pub struct BulkOperationError {
    pub id: Value,
    pub error_code: String,
    pub error_message: String,
}
```

---

### POST /bulk/update

Update multiple rows.

**Request:**
```rust
pub struct BulkUpdateRequest {
    pub table: String,
    pub ids: Vec<Value>,
    pub updates: Vec<FieldUpdate>,
}

pub struct FieldUpdate {
    pub field: String,
    pub value: Value,
}
```

**Response (200 OK):**
```rust
pub struct BulkUpdateResponse {
    pub operation_id: String,
    pub updated_count: usize,
    pub failed: Vec<BulkOperationError>,
    pub execution_time_ms: u64,
}
```

---

### GET /bulk/operations/{id}

Get bulk operation status.

**Response (200 OK):**
```rust
pub struct BulkOperationStatus {
    pub operation_id: String,
    pub status: OperationStatus,  // Pending, Running, Completed, Failed, Cancelled
    pub progress: BulkProgress,
    pub result: Option<BulkOperationResult>,
    pub created_at: DateTime<Utc>,
    pub completed_at: Option<DateTime<Utc>>,
}

pub struct BulkProgress {
    pub total_items: usize,
    pub processed_items: usize,
    pub failed_items: usize,
    pub estimated_time_remaining_seconds: Option<u64>,
}

pub struct BulkOperationResult {
    pub success_count: usize,
    pub failure_count: usize,
    pub failures: Vec<BulkOperationError>,
}
```

---

## User Management Endpoints

### GET /users

List users.

**Query Parameters:**
- `page`, `page_size` - Pagination
- `search` - Search by email
- `status` - Filter by status (active, disabled, unverified)
- `provider` - Filter by auth provider

**Response (200 OK):**
```rust
pub struct ListUsersResponse {
    pub users: Vec<User>,
    pub pagination: PaginationInfo,
}

pub struct User {
    pub id: String,
    pub email: String,
    pub email_verified: bool,
    pub status: UserStatus,  // Active, Disabled, Unverified
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub last_sign_in_at: Option<DateTime<Utc>>,
    pub providers: Vec<AuthProvider>,
    pub metadata: Option<serde_json::Value>,
}

pub enum UserStatus {
    Active,
    Disabled,
    Unverified,
}

pub struct AuthProvider {
    pub provider: String,  // email, google, github, etc.
    pub provider_user_id: String,
    pub created_at: DateTime<Utc>,
}
```

---

### GET /users/{id}

Get user details.

**Response (200 OK):**
```rust
pub struct UserDetailsResponse {
    pub user: User,
    pub sessions: Vec<UserSession>,
    pub recent_activity: Vec<ActivityEvent>,
}

pub struct UserSession {
    pub id: String,
    pub created_at: DateTime<Utc>,
    pub last_active_at: DateTime<Utc>,
    pub ip_address: String,
    pub user_agent: String,
    pub is_current: bool,
}

pub struct ActivityEvent {
    pub timestamp: DateTime<Utc>,
    pub event_type: String,  // login, logout, update, etc.
    pub details: serde_json::Value,
}
```

---

### PATCH /users/{id}

Update user.

**Request:**
```rust
pub struct UpdateUserRequest {
    pub email: Option<String>,
    pub status: Option<UserStatus>,
    pub metadata: Option<serde_json::Value>,
}
```

**Response (200 OK):** Updated User

---

### DELETE /users/{id}

Delete user.

**Query Parameters:**
- `soft` (default: true) - Soft delete vs hard delete

**Response (204 No Content):** Success

---

## Error Response Format

All errors follow this structure:

```rust
pub struct ApiError {
    pub error: ErrorDetails,
}

pub struct ErrorDetails {
    pub code: String,           // Machine-readable error code
    pub message: String,        // Human-readable message
    pub request_id: String,     // For support/tracing
    pub timestamp: DateTime<Utc>,
    pub details: Option<serde_json::Value>,  // Additional context
    pub suggestions: Option<Vec<String>>,    // Helpful suggestions
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `VALIDATION_ERROR` | 400 | Input validation failed |
| `INVALID_JSON` | 400 | Malformed JSON body |
| `AUTHENTICATION_ERROR` | 401 | Not authenticated |
| `AUTHORIZATION_ERROR` | 403 | Not authorized |
| `NOT_FOUND` | 404 | Resource not found |
| `CONCURRENT_MODIFICATION` | 409 | Version conflict |
| `UNIQUE_VIOLATION` | 409 | Unique constraint violated |
| `FOREIGN_KEY_VIOLATION` | 409 | Referenced row doesn't exist |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Server error |
| `SERVICE_UNAVAILABLE` | 503 | Maintenance mode |

---

## WebSocket Real-Time API

### Connection

```javascript
// Connect to WebSocket
const ws = new WebSocket('wss://api.orbit.dev/v1/admin/realtime?token={jwt}');

// Subscribe to table changes
ws.send(JSON.stringify({
  action: 'subscribe',
  table: 'users',
  filters: [{ field: 'status', operator: 'eq', value: 'active' }]
}));
```

### Message Types

```rust
pub enum RealtimeMessage {
    // Server -> Client
    RowInserted { table: String, row: Row },
    RowUpdated { table: String, row: Row, old_row: Row },
    RowDeleted { table: String, id: Value },
    ConnectionStatus { status: ConnectionStatus },
    
    // Client -> Server
    Subscribe { table: String, filters: Vec<VisualFilter> },
    Unsubscribe { table: String },
    Ping,
}

pub enum ConnectionStatus {
    Connected,
    Reconnecting { attempt: usize },
    Disconnected { reason: String },
}
```

---

## Rate Limiting

| Endpoint Type | Limit | Window |
|---------------|-------|--------|
| Authentication | 10 requests | 1 minute |
| Read operations | 100 requests | 1 minute |
| Write operations | 50 requests | 1 minute |
| Bulk operations | 5 requests | 1 minute |

**Rate Limit Response (429):**
```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Too many requests",
    "request_id": "req_ghi789",
    "timestamp": "2024-01-15T14:32:01Z",
    "details": {
      "retry_after_seconds": 45,
      "limit": 100,
      "window": "1m"
    }
  }
}
```

---

## Implementation Notes

### Frontend Client Structure

```rust
// src/api/client.rs
pub struct ApiClient {
    http_client: reqwasm::Client,
    base_url: String,
    auth_token: RwSignal<Option<String>>,
}

impl ApiClient {
    pub async fn get_tables(&self) -> Result<ListTablesResponse, ApiError>;
    pub async fn get_rows(&self, table: &str, params: &QueryParams) -> Result<ListRowsResponse, ApiError>;
    pub async fn create_row(&self, table: &str, data: &RowData) -> Result<CreateRowResponse, ApiError>;
    pub async fn update_row(&self, table: &str, id: &Value, data: &RowData) -> Result<UpdateRowResponse, ApiError>;
    pub async fn delete_row(&self, table: &str, id: &Value) -> Result<(), ApiError>;
    pub async fn execute_query(&self, table: &str, query: &VisualQueryRequest) -> Result<VisualQueryResponse, ApiError>;
    pub async fn bulk_delete(&self, request: &BulkDeleteRequest) -> Result<BulkDeleteResponse, ApiError>;
    pub async fn bulk_update(&self, request: &BulkUpdateRequest) -> Result<BulkUpdateResponse, ApiError>;
}
```

### Error Handling

All API methods should:
1. Check for HTTP errors first
2. Parse JSON response
3. Handle specific error codes
4. Retry on 5xx errors (with backoff)
5. Queue mutations on network errors (offline mode)

---

*API Specifications v1.0 - Ready for implementation*
