# Audit Logging Specification

**Status:** Specified
**Priority:** Medium
**Target:** Compliance, security forensics, change tracking

---

## Overview

Audit logging provides a comprehensive, tamper-evident record of all significant actions within the Orbit platform. Unlike application logs, audit logs are structured, immutable, and focused on security and compliance events.

### Goals

- Track all changes to system configuration and data
- Provide non-repudiation through digital signatures
- Support compliance requirements (SOC 2, GDPR, HIPAA)
- Enable forensic investigation of security incidents
- Retain logs according to organizational policy

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Audit Logging Pipeline                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐  │
│  │  Event   │   │  Filter  │   │ Enrich   │   │  Buffer  │   │  Export  │  │
│  │ Sources  │──▶│  Rules   │──▶│ Context  │──▶│  Queue   │──▶│  Sinks   │  │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘  │
│        │                                                           │        │
│        │                                                           │        │
│        ▼                                                           ▼        │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                      Audit Log Storage                                │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │  │
│  │  │  Hot Store  │  │  Warm Store │  │  Cold Store │  │  Archive    │ │  │
│  │  │  (7 days)   │  │ (90 days)   │  │  (1 year)   │  │  (7 years)  │ │  │
│  │  │  PostgreSQL │  │    S3       │  │    S3       │  │   Glacier   │ │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘ │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Audit Event Schema

### Core Event Structure

```rust
// crates/audit-log/src/types.rs

/// Unique audit event identifier
pub struct AuditEventId(Uuid);

/// Timestamp with nanosecond precision
pub type AuditTimestamp = chrono::DateTime<chrono::Utc>;

/// Core audit event structure
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AuditEvent {
    /// Unique event identifier
    pub id: AuditEventId,

    /// Event timestamp (UTC)
    pub timestamp: AuditTimestamp,

    /// Event classification
    pub category: EventCategory,

    /// Specific event type within category
    pub event_type: EventType,

    /// Severity level
    pub severity: Severity,

    /// Actor who performed the action
    pub actor: Actor,

    /// Target resource being acted upon
    pub target: Target,

    /// Organization context
    pub organization: Option<OrganizationContext>,

    /// Action outcome
    pub outcome: Outcome,

    /// Request context
    pub request: RequestContext,

    /// Change details (for modification events)
    pub change: Option<ChangeDetails>,

    /// Digital signature for integrity
    pub signature: String,
}

/// Event categories
#[derive(Debug, Clone, Copy, Serialize, Deserialize, strum::Display)]
#[serde(rename_all = "snake_case")]
#[strum(serialize_all = "snake_case")]
pub enum EventCategory {
    Authentication,    // Login, logout, token refresh
    Authorization,     // Permission checks, role changes
    DataAccess,        // Query execution, data export
    DataModification,  // Mutation execution, data import
    Configuration,     // Settings changes, env vars
    Administration,    // User/org management
    System,            // Internal system events
    Security,          // Security-related events
}

/// Specific event types
#[derive(Debug, Clone, Copy, Serialize, Deserialize, strum::Display)]
#[serde(rename_all = "snake_case")]
#[strum(serialize_all = "snake_case")]
pub enum EventType {
    // Authentication
    Login,
    Logout,
    TokenRefresh,
    TokenRevoke,
    MfaChallenge,
    MfaVerify,
    PasswordChange,

    // Authorization
    PermissionCheck,
    RoleAssignment,
    RoleRevocation,

    // Data Access
    QueryExecuted,
    SubscriptionStarted,
    SubscriptionEnded,
    DataExported,
    SnapshotDownloaded,

    // Data Modification
    MutationExecuted,
    ActionExecuted,
    BatchOperation,
    SnapshotImported,

    // Configuration
    EnvironmentVariableSet,
    EnvironmentVariableDeleted,
    FunctionDeployed,
    IndexCreated,
    IndexDropped,
    SchemaPushed,
    SchedulerJobCreated,
    SchedulerJobDeleted,

    // Administration
    OrganizationCreated,
    OrganizationDeleted,
    ProjectCreated,
    ProjectDeleted,
    DeploymentCreated,
    DeploymentDeleted,
    MemberInvited,
    MemberRemoved,
    ApiKeyCreated,
    ApiKeyRevoked,

    // System
    BackupStarted,
    BackupCompleted,
    BackupFailed,
    MigrationApplied,

    // Security
    SuspiciousActivity,
    RateLimitExceeded,
    FailedAuthAttempt,
    PrivilegeEscalation,
}

/// Severity levels
#[derive(Debug, Clone, Copy, Serialize, Deserialize, PartialEq, Eq, PartialOrd, Ord)]
#[serde(rename_all = "lowercase")]
pub enum Severity {
    Debug,      // Development only
    Info,       // Normal operations
    Notice,     // Significant but normal
    Warning,    // Unusual but handled
    Error,      // Operation failed
    Critical,   // System component failure
    Alert,      // Immediate action required
    Emergency,  // System unusable
}

/// Actor information
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Actor {
    /// Actor type
    pub actor_type: ActorType,

    /// Unique actor identifier
    pub id: String,

    /// Human-readable identifier
    pub name: String,

    /// Email (for users)
    pub email: Option<String>,

    /// IP address
    pub ip_address: Option<std::net::IpAddr>,

    /// User agent string
    pub user_agent: Option<String>,

    /// Session identifier
    pub session_id: Option<String>,
}

#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum ActorType {
    User,
    ServiceAccount,
    System,
    Anonymous,
}

/// Target resource
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Target {
    /// Resource type
    pub resource_type: ResourceType,

    /// Resource identifier
    pub id: String,

    /// Resource name/path
    pub name: String,

    /// Parent resource (if applicable)
    pub parent: Option<Box<Target>>,
}

#[derive(Debug, Clone, Copy, Serialize, Deserialize, strum::Display)]
#[serde(rename_all = "snake_case")]
#[strum(serialize_all = "snake_case")]
pub enum ResourceType {
    Organization,
    Project,
    Deployment,
    Function,
    Index,
    EnvironmentVariable,
    User,
    ApiKey,
    Database,
    Schema,
    SchedulerJob,
    Snapshot,
}

/// Organization context
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct OrganizationContext {
    pub organization_id: String,
    pub organization_slug: String,
    pub project_id: Option<String>,
    pub deployment_id: Option<String>,
}

/// Action outcome
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Outcome {
    pub status: OutcomeStatus,
    pub reason: Option<String>,
    pub error_code: Option<String>,
    pub error_message: Option<String>,
}

#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum OutcomeStatus {
    Success,
    Failure,
    Denied,
    Error,
}

/// Request context
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct RequestContext {
    pub request_id: String,
    pub trace_id: Option<String>,
    pub source_ip: std::net::IpAddr,
    pub user_agent: Option<String>,
    pub correlation_id: Option<String>,
}

/// Change details for modification events
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ChangeDetails {
    /// Field-level changes
    pub fields: Vec<FieldChange>,

    /// Full before state (for small resources)
    pub before: Option<serde_json::Value>,

    /// Full after state (for small resources)
    pub after: Option<serde_json::Value>,

    /// Diff format (e.g., JSON Patch)
    pub diff: Option<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct FieldChange {
    pub field: String,
    pub old_value: Option<serde_json::Value>,
    pub new_value: Option<serde_json::Value>,
}
```

---

## Event Sources

### 1. Authentication Events

```rust
// crates/auth/src/audit.rs

pub async fn log_login(
    auditor: &AuditLogger,
    user: &User,
    outcome: LoginOutcome,
    context: &RequestContext,
) {
    let event = AuditEvent {
        id: AuditEventId::new(),
        timestamp: Utc::now(),
        category: EventCategory::Authentication,
        event_type: EventType::Login,
        severity: match outcome {
            LoginOutcome::Success => Severity::Info,
            LoginOutcome::Failure(_) => Severity::Warning,
            LoginOutcome::LockedOut => Severity::Alert,
        },
        actor: Actor::user(user, context),
        target: Target::user(user.id.clone()),
        organization: None, // Will be filled if applicable
        outcome: Outcome::from(outcome),
        request: context.clone(),
        change: None,
        signature: String::new(), // Computed after serialization
    };

    auditor.log(event).await;
}
```

### 2. Environment Variable Events

```rust
// crates/control-plane/src/audit/env_vars.rs

pub async fn log_env_var_change(
    auditor: &AuditLogger,
    actor: &Actor,
    org: &OrganizationContext,
    var_name: &str,
    old_value: Option<&str>,
    new_value: Option<&str>,
) {
    let event = AuditEvent {
        id: AuditEventId::new(),
        timestamp: Utc::now(),
        category: EventCategory::Configuration,
        event_type: if new_value.is_some() {
            EventType::EnvironmentVariableSet
        } else {
            EventType::EnvironmentVariableDeleted
        },
        severity: Severity::Notice,
        actor: actor.clone(),
        target: Target {
            resource_type: ResourceType::EnvironmentVariable,
            id: format!("{}/{}", org.deployment_id.as_ref().unwrap_or(&org.project_id), var_name),
            name: var_name.to_string(),
            parent: None,
        },
        organization: Some(org.clone()),
        outcome: Outcome::success(),
        request: RequestContext::current(),
        change: Some(ChangeDetails {
            fields: vec![FieldChange {
                field: "value".to_string(),
                old_value: old_value.map(|v| json!("***")), // Redact sensitive data
                new_value: new_value.map(|v| json!("***")),
            }],
            before: None,
            after: None,
            diff: None,
        }),
        signature: String::new(),
    };

    auditor.log(event).await;
}
```

### 3. Deployment Events

```rust
// crates/control-plane/src/audit/deployments.rs

pub async fn log_deployment_push(
    auditor: &AuditLogger,
    actor: &Actor,
    org: &OrganizationContext,
    deployment_name: &str,
    functions_changed: &[String],
    schema_changed: bool,
) {
    let event = AuditEvent {
        id: AuditEventId::new(),
        timestamp: Utc::now(),
        category: EventCategory::Configuration,
        event_type: EventType::FunctionDeployed,
        severity: Severity::Notice,
        actor: actor.clone(),
        target: Target {
            resource_type: ResourceType::Deployment,
            id: deployment_name.to_string(),
            name: deployment_name.to_string(),
            parent: None,
        },
        organization: Some(org.clone()),
        outcome: Outcome::success(),
        request: RequestContext::current(),
        change: Some(ChangeDetails {
            fields: vec![
                FieldChange {
                    field: "functions_updated".to_string(),
                    old_value: None,
                    new_value: Some(json!(functions_changed)),
                },
                FieldChange {
                    field: "schema_updated".to_string(),
                    old_value: None,
                    new_value: Some(json!(schema_changed)),
                },
            ],
            before: None,
            after: None,
            diff: None,
        }),
        signature: String::new(),
    };

    auditor.log(event).await;
}
```

### 4. Index Events

```rust
pub async fn log_index_build(
    auditor: &AuditLogger,
    actor: &Actor,
    org: &OrganizationContext,
    index_name: &str,
    table_name: &str,
    build_duration_ms: u64,
    success: bool,
) {
    let event = AuditEvent {
        id: AuditEventId::new(),
        timestamp: Utc::now(),
        category: EventCategory::Configuration,
        event_type: EventType::IndexCreated,
        severity: if success { Severity::Info } else { Severity::Error },
        actor: actor.clone(),
        target: Target {
            resource_type: ResourceType::Index,
            id: index_name.to_string(),
            name: format!("{}.{}", table_name, index_name),
            parent: None,
        },
        organization: Some(org.clone()),
        outcome: if success {
            Outcome::success()
        } else {
            Outcome::failure("Index build failed")
        },
        request: RequestContext::current(),
        change: Some(ChangeDetails {
            fields: vec![FieldChange {
                field: "build_duration_ms".to_string(),
                old_value: None,
                new_value: Some(json!(build_duration_ms)),
            }],
            before: None,
            after: None,
            diff: None,
        }),
        signature: String::new(),
    };

    auditor.log(event).await;
}
```

---

## Storage and Retention

### Storage Tiers

```yaml
# Audit log storage configuration
audit_log:
  hot_storage:
    backend: postgresql
    retention_days: 7
    partition_by: day
    indexes:
      - timestamp
      - organization_id
      - actor_id
      - event_type

  warm_storage:
    backend: s3
    retention_days: 90
    format: parquet
    compression: zstd

  cold_storage:
    backend: s3
    retention_days: 365
    format: parquet
    compression: zstd

  archive:
    backend: s3_glacier
    retention_years: 7
    encryption: aes-256
```

### PostgreSQL Schema

```sql
-- Hot storage (recent events, queryable)
CREATE TABLE audit_events (
    id UUID PRIMARY KEY,
    timestamp TIMESTAMPTZ NOT NULL,
    category VARCHAR(32) NOT NULL,
    event_type VARCHAR(32) NOT NULL,
    severity SMALLINT NOT NULL,
    actor_type VARCHAR(16) NOT NULL,
    actor_id VARCHAR(64) NOT NULL,
    actor_name VARCHAR(256),
    target_type VARCHAR(32) NOT NULL,
    target_id VARCHAR(256) NOT NULL,
    org_id VARCHAR(64),
    project_id VARCHAR(64),
    deployment_id VARCHAR(64),
    outcome_status VARCHAR(16) NOT NULL,
    request_id VARCHAR(64) NOT NULL,
    source_ip INET,
    full_event JSONB NOT NULL,
    signature VARCHAR(128) NOT NULL,

    CONSTRAINT valid_severity CHECK (severity BETWEEN 0 AND 7)
) PARTITION BY RANGE (timestamp);

-- Create daily partitions
CREATE TABLE audit_events_2024_01_01
    PARTITION OF audit_events
    FOR VALUES FROM ('2024-01-01') TO ('2024-01-02');

-- Indexes for common queries
CREATE INDEX idx_audit_timestamp ON audit_events (timestamp DESC);
CREATE INDEX idx_audit_org_timestamp ON audit_events (org_id, timestamp DESC);
CREATE INDEX idx_audit_actor ON audit_events (actor_id, timestamp DESC);
CREATE INDEX idx_audit_event_type ON audit_events (event_type, timestamp DESC);
CREATE INDEX idx_audit_category ON audit_events (category, timestamp DESC);
CREATE INDEX idx_audit_outcome ON audit_events (outcome_status, timestamp DESC);

-- GIN index for JSONB queries
CREATE INDEX idx_audit_event_gin ON audit_events USING GIN (full_event);
```

---

## Integrity and Security

### Digital Signatures

```rust
// crates/audit-log/src/signature.rs

use ed25519_dalek::{SigningKey, Signature, Signer, Verifier};

pub struct AuditSignature {
    signing_key: SigningKey,
}

impl AuditSignature {
    pub fn new(private_key: &[u8; 32]) -> Self {
        Self {
            signing_key: SigningKey::from_bytes(private_key),
        }
    }

    /// Sign an audit event
    pub fn sign(&self, event: &AuditEvent) -> String {
        // Canonical JSON serialization (deterministic)
        let canonical = json_canon::to_string(event)
            .expect("Event must be serializable");

        let signature = self.signing_key.sign(canonical.as_bytes());
        hex::encode(signature.to_bytes())
    }

    /// Verify event signature
    pub fn verify(
        &self,
        event: &AuditEvent,
        signature: &str,
    ) -> Result<(), SignatureError> {
        let canonical = json_canon::to_string(event)?;

        let signature_bytes = hex::decode(signature)?;
        let signature = Signature::from_bytes(&signature_bytes)?;

        let verifying_key = self.signing_key.verifying_key();
        verifying_key.verify(canonical.as_bytes(), &signature)?;

        Ok(())
    }
}
```

### Tamper Detection

```rust
/// Verify audit log integrity for a time range
pub async fn verify_integrity(
    db: &AuditDb,
    start: DateTime<Utc>,
    end: DateTime<Utc>,
) -> IntegrityReport {
    let events = db.get_events_range(start, end).await;

    let mut valid = 0;
    let mut invalid = 0;
    let mut missing: Vec<DateTime<Utc>> = Vec::new();
    let mut last_timestamp: Option<DateTime<Utc>> = None;

    for event in events {
        // Check timestamp sequence (detect deletions)
        if let Some(last) = last_timestamp {
            if event.timestamp <= last {
                missing.push(last);
            }
        }
        last_timestamp = Some(event.timestamp);

        // Verify signature
        match signature.verify(&event, &event.signature) {
            Ok(()) => valid += 1,
            Err(_) => invalid += 1,
        }
    }

    IntegrityReport {
        checked: valid + invalid,
        valid,
        invalid,
        gaps: missing,
    }
}
```

---

## API Endpoints

### Query Audit Logs

```yaml
GET /api/v1/audit/logs
  Query Parameters:
    - start: ISO8601 timestamp (required)
    - end: ISO8601 timestamp (required)
    - organization: string (optional)
    - actor: string (optional)
    - category: enum (optional)
    - event_type: enum (optional)
    - severity: enum (optional)
    - limit: integer (default: 100, max: 1000)
    - cursor: string (optional)

  Response:
    {
      "items": [AuditEvent],
      "next_cursor": "string",
      "total": integer
    }
```

### Export Audit Logs

```yaml
POST /api/v1/audit/export
  Body:
    {
      "start": "2024-01-01T00:00:00Z",
      "end": "2024-01-31T23:59:59Z",
      "organization": "acme-corp",
      "format": "jsonl" | "csv" | "parquet",
      "filter": {
        "categories": ["authentication", "authorization"],
        "severity_min": "warning"
      }
    }

  Response:
    {
      "export_id": "uuid",
      "status": "pending" | "processing" | "completed" | "failed",
      "download_url": "string (when completed)"
    }

GET /api/v1/audit/export/{export_id}
  - Get export status and download URL
```

### Verify Integrity

```yaml
POST /api/v1/audit/verify
  Body:
    {
      "start": "2024-01-01T00:00:00Z",
      "end": "2024-01-31T23:59:59Z"
    }

  Response:
    {
      "checked": 15000,
      "valid": 15000,
      "invalid": 0,
      "gaps": [],
      "verified_at": "2024-01-31T12:00:00Z"
    }
```

---

## Configuration

```yaml
# orbit.toml audit configuration
[audit]
enabled = true

# What to audit
[audit.events]
authentication = true
authorization = true
data_access = false      # May be too verbose
data_modification = true
configuration = true
administration = true
system = true
security = true

# Minimum severity to log
min_severity = "info"

# Storage configuration
[audit.storage]
hot_retention_days = 7
warm_retention_days = 90
cold_retention_days = 365
archive_retention_years = 7

# Signing configuration
[audit.security]
signing_key_path = "/secrets/audit-signing-key"
verify_signatures = true

# Export configuration
[audit.export]
max_export_range_days = 90
allowed_formats = ["jsonl", "csv"]
```

---

## Testing

| ID | Description | Priority |
|----|-------------|----------|
| AUDIT-001 | All event types generate valid audit events | Required |
| AUDIT-002 | Digital signatures are valid | Required |
| AUDIT-003 | Tampered events are detected | Required |
| AUDIT-004 | Missing events in sequence detected | Required |
| AUDIT-005 | Event filtering by category works | Required |
| AUDIT-006 | Event filtering by actor works | Required |
| AUDIT-007 | Event filtering by time range works | Required |
| AUDIT-008 | Sensitive data redacted in change logs | Required |
| AUDIT-009 | Retention policies enforced | Required |
| AUDIT-010 | Export functionality works | Required |
| AUDIT-011 | Integrity verification works | Required |
| AUDIT-012 | High volume ingestion (10k+ events/sec) | Required |

---

## Related Specifications

- `metrics_schema.md` - Performance metrics
- `log_streaming.md` - Application logs
- `hierarchy_spec.md` - Organization/project context
- `rbac.md` - Role-based access control

