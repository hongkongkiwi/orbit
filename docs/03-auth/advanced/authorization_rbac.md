# Authorization and RBAC Specification

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** Authentication, runtime

This document specifies role-based access control (RBAC) and authorization policies for Orbit, including permissions, roles, and policy enforcement.

## Overview

Authorization complements authentication by determining what authenticated users are allowed to do. Orbit uses a role-based access control (RBAC) model with support for attribute-based policies.

## Core Concepts

```rust
/// Principal - the entity requesting access
#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum Principal {
    /// Authenticated user
    User { id: String, claims: JwtClaims },
    /// API key
    ApiKey { id: String, scopes: Vec<String> },
    /// Internal system
    System { component: String },
    /// Anonymous
    Anonymous,
}

/// Resource - what is being accessed
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Resource {
    /// Resource type
    pub resource_type: ResourceType,
    /// Resource identifier
    pub id: String,
    /// Resource attributes
    pub attributes: HashMap<String, Value>,
    /// Owning organization
    pub organization_id: String,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum ResourceType {
    Function,
    Table,
    Row,
    File,
    Component,
    Deployment,
    Organization,
}

/// Action - what operation is being performed
#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum Action {
    Create,
    Read,
    Update,
    Delete,
    List,
    Execute,
    Subscribe,
    Admin,
}

/// Authorization request
#[derive(Clone, Debug)]
pub struct AuthorizationRequest {
    pub principal: Principal,
    pub resource: Resource,
    pub action: Action,
    pub context: RequestContext,
}

/// Request context for authorization decisions
#[derive(Clone, Debug)]
pub struct RequestContext {
    pub timestamp: DateTime<Utc>,
    pub ip_address: Option<IpAddr>,
    pub user_agent: Option<String>,
    pub request_id: String,
    pub headers: HashMap<String, String>,
}
```

## Permission Model

### Permission Definition

```rust
/// Permission defines a specific access right
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Permission {
    /// Unique permission identifier
    pub id: String,
    /// Human-readable name
    pub name: String,
    /// Resource type
    pub resource_type: ResourceType,
    /// Allowed actions
    pub actions: Vec<Action>,
    /// Resource scope (all or specific pattern)
    pub scope: PermissionScope,
    /// Conditions for granting
    pub conditions: Vec<Condition>,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum PermissionScope {
    /// All resources of this type
    All,
    /// Specific resources by ID pattern
    Pattern { pattern: String },
    /// Resources owned by principal
    Owned,
    /// Resources in specific organization
    Organization { org_id: String },
}

#[derive(Clone, Debug, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum Condition {
    /// Time-based condition
    TimeRange { start: NaiveTime, end: NaiveTime },
    /// IP address range
    IpRange { cidr: String },
    /// Custom expression
    Expression { expr: String },
    /// Rate limit
    RateLimit { max_requests: u32, window_secs: u64 },
}
```

### Built-in Permissions

```rust
/// System permissions
pub mod permissions {
    use super::*;

    /// Full admin access
    pub const ADMIN: Permission = Permission {
        id: "system:admin".to_string(),
        name: "Administrator".to_string(),
        resource_type: ResourceType::Organization,
        actions: vec![Action::Admin],
        scope: PermissionScope::All,
        conditions: vec![],
    };

    /// Read any data
    pub const READ_ALL: Permission = Permission {
        id: "data:read:all".to_string(),
        name: "Read All Data".to_string(),
        resource_type: ResourceType::Table,
        actions: vec![Action::Read, Action::List],
        scope: PermissionScope::All,
        conditions: vec![],
    };

    /// Read own data only
    pub const READ_OWNED: Permission = Permission {
        id: "data:read:owned".to_string(),
        name: "Read Own Data".to_string(),
        resource_type: ResourceType::Row,
        actions: vec![Action::Read, Action::List],
        scope: PermissionScope::Owned,
        conditions: vec![],
    };

    /// Execute functions
    pub const EXECUTE_FUNCTIONS: Permission = Permission {
        id: "functions:execute".to_string(),
        name: "Execute Functions".to_string(),
        resource_type: ResourceType::Function,
        actions: vec![Action::Execute],
        scope: PermissionScope::All,
        conditions: vec![],
    };

    /// Subscribe to realtime updates
    pub const SUBSCRIBE: Permission = Permission {
        id: "realtime:subscribe".to_string(),
        name: "Subscribe".to_string(),
        resource_type: ResourceType::Function,
        actions: vec![Action::Subscribe],
        scope: PermissionScope::All,
        conditions: vec![],
    };
}
```

## Role Model

### Role Definition

```rust
/// Role is a collection of permissions assigned to principals
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Role {
    /// Unique role identifier
    pub id: String,
    /// Human-readable name
    pub name: String,
    /// Description
    pub description: Option<String>,
    /// Organization this role belongs to
    pub organization_id: Option<String>,
    /// Permissions granted by this role
    pub permissions: Vec<String>, // permission IDs
    /// Child roles (inherits permissions)
    pub inherits: Vec<String>,
    /// Whether this is a system role
    pub is_system: bool,
    /// Created at
    pub created_at: DateTime<Utc>,
    /// Updated at
    pub updated_at: DateTime<Utc>,
}

/// Role assignment links a principal to a role
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct RoleAssignment {
    pub id: String,
    /// Principal type and ID
    pub principal: PrincipalIdentifier,
    /// Role ID
    pub role_id: String,
    /// Resource scope for this assignment
    pub scope: AssignmentScope,
    /// When assignment expires (optional)
    pub expires_at: Option<DateTime<Utc>>,
    /// Created at
    pub assigned_at: DateTime<Utc>,
    /// Assigned by
    pub assigned_by: String,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum PrincipalIdentifier {
    User { user_id: String },
    Group { group_id: String },
    ApiKey { key_id: String },
    ServiceAccount { service_id: String },
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum AssignmentScope {
    /// Global scope
    Global,
    /// Specific organization
    Organization { org_id: String },
    /// Specific deployment
    Deployment { deployment_id: String },
    /// Specific component
    Component { component_id: String },
    /// Specific resource
    Resource { resource_type: ResourceType, resource_id: String },
}
```

### Built-in Roles

```rust
/// System roles
pub mod roles {
    use super::*;

    /// Organization owner - full access
    pub fn owner() -> Role {
        Role {
            id: "system:owner".to_string(),
            name: "Owner".to_string(),
            description: Some("Full organization access".to_string()),
            organization_id: None,
            permissions: vec![
                "system:admin".to_string(),
                "data:read:all".to_string(),
                "data:write:all".to_string(),
                "functions:execute".to_string(),
                "realtime:subscribe".to_string(),
                "deployment:manage".to_string(),
            ],
            inherits: vec![],
            is_system: true,
            created_at: Utc::now(),
            updated_at: Utc::now(),
        }
    }

    /// Admin - can manage but not delete organization
    pub fn admin() -> Role {
        Role {
            id: "system:admin".to_string(),
            name: "Admin".to_string(),
            description: Some("Administrative access".to_string()),
            organization_id: None,
            permissions: vec![
                "data:read:all".to_string(),
                "data:write:all".to_string(),
                "functions:execute".to_string(),
                "realtime:subscribe".to_string(),
                "deployment:manage".to_string(),
            ],
            inherits: vec!["user".to_string()],
            is_system: true,
            created_at: Utc::now(),
            updated_at: Utc::now(),
        }
    }

    /// Standard user
    pub fn user() -> Role {
        Role {
            id: "system:user".to_string(),
            name: "User".to_string(),
            description: Some("Standard user access".to_string()),
            organization_id: None,
            permissions: vec![
                "data:read:owned".to_string(),
                "data:write:owned".to_string(),
                "functions:execute".to_string(),
                "realtime:subscribe".to_string(),
            ],
            inherits: vec![],
            is_system: true,
            created_at: Utc::now(),
            updated_at: Utc::now(),
        }
    }

    /// Read-only viewer
    pub fn viewer() -> Role {
        Role {
            id: "system:viewer".to_string(),
            name: "Viewer".to_string(),
            description: Some("Read-only access".to_string()),
            organization_id: None,
            permissions: vec![
                "data:read:all".to_string(),
            ],
            inherits: vec![],
            is_system: true,
            created_at: Utc::now(),
            updated_at: Utc::now(),
        }
    }

    /// Service account for automated systems
    pub fn service() -> Role {
        Role {
            id: "system:service".to_string(),
            name: "Service Account".to_string(),
            description: Some("Automated service access".to_string()),
            organization_id: None,
            permissions: vec![
                "functions:execute".to_string(),
            ],
            inherits: vec![],
            is_system: true,
            created_at: Utc::now(),
            updated_at: Utc::now(),
        }
    }
}
```

## Policy Engine

### Policy Evaluation

```rust
/// Policy engine evaluates authorization requests
pub struct PolicyEngine {
    store: Arc<dyn PolicyStore>,
    resolver: Arc<RoleResolver>,
    audit: Arc<dyn AuditLogger>,
}

impl PolicyEngine {
    /// Evaluate authorization request
    pub async fn authorize(&self, request: AuthorizationRequest) -> AuthorizationDecision {
        let start = Instant::now();

        // Get all permissions for the principal
        let permissions = self.resolve_permissions(&request.principal).await;

        // Check if any permission grants the requested action
        let allowed = permissions.iter().any(|p| {
            p.resource_type == request.resource.resource_type
                && p.actions.contains(&request.action)
                && self.matches_scope(p, &request.resource)
                && self.check_conditions(p, &request)
        });

        let decision = if allowed {
            AuthorizationDecision::Allow
        } else {
            AuthorizationDecision::Deny
        };

        // Audit log
        let result = AuthorizationResult {
            request: request.clone(),
            decision: decision.clone(),
            evaluated_at: Utc::now(),
            duration_ms: start.elapsed().as_millis() as u64,
        };
        self.audit.log(result).await;

        decision
    }

    /// Resolve all permissions for a principal
    async fn resolve_permissions(&self, principal: &Principal) -> Vec<Permission> {
        let mut permissions = Vec::new();
        let mut seen_roles = HashSet::new();

        // Get role assignments
        let assignments = self.store.get_role_assignments(principal).await;

        for assignment in assignments {
            self.resolve_role_permissions(
                &assignment.role_id,
                &mut permissions,
                &mut seen_roles,
            )
            .await;
        }

        permissions
    }

    async fn resolve_role_permissions(
        &self,
        role_id: &str,
        permissions: &mut Vec<Permission>,
        seen: &mut HashSet<String>,
    ) {
        if !seen.insert(role_id.to_string()) {
            return; // Already processed
        }

        let role = match self.store.get_role(role_id).await {
            Some(r) => r,
            None => return,
        };

        // Get permissions for this role
        for perm_id in &role.permissions {
            if let Some(perm) = self.store.get_permission(perm_id).await {
                permissions.push(perm);
            }
        }

        // Recursively process inherited roles
        for inherited in &role.inherits {
            Box::pin(self.resolve_role_permissions(inherited, permissions, seen)).await;
        }
    }

    fn matches_scope(&self, permission: &Permission, resource: &Resource) -> bool {
        match &permission.scope {
            PermissionScope::All => true,
            PermissionScope::Pattern { pattern } => {
                // Use glob matching for resource IDs
                glob::Pattern::new(pattern)
                    .map(|p| p.matches(&resource.id))
                    .unwrap_or(false)
            }
            PermissionScope::Owned => {
                // Check if resource is owned by principal
                resource.attributes.get("owner_id") == resource.attributes.get("principal_id")
            }
            PermissionScope::Organization { org_id } => {
                &resource.organization_id == org_id
            }
        }
    }

    fn check_conditions(&self, permission: &Permission, request: &AuthorizationRequest) -> bool {
        permission.conditions.iter().all(|condition| match condition {
            Condition::TimeRange { start, end } => {
                let now = Utc::now().time();
                now >= *start && now <= *end
            }
            Condition::IpRange { cidr } => request
                .context
                .ip_address
                .map(|ip| Self::ip_in_cidr(ip, cidr))
                .unwrap_or(false),
            Condition::Expression { expr } => {
                // Evaluate custom expression
                self.evaluate_expression(expr, request)
            }
            Condition::RateLimit { max_requests, window_secs } => {
                // Check rate limit (would use rate limiter)
                true
            }
        })
    }

    fn ip_in_cidr(ip: IpAddr, cidr: &str) -> bool {
        use std::net::IpAddr;
        use ipnet::IpNet;

        cidr.parse::<IpNet>()
            .map(|net| net.contains(&ip))
            .unwrap_or(false)
    }
}

#[derive(Clone, Debug)]
pub enum AuthorizationDecision {
    Allow,
    Deny,
    DenyWithReason(String),
}
```

## Function-Level Authorization

### Decorator Pattern

```rust
/// Authorization decorator for functions
#[derive(Clone, Debug)]
pub struct Authorized<F> {
    inner: F,
    required_permission: String,
    resource_extractor: Box<dyn Fn(&Ctx, &Args) -> Resource + Send + Sync>,
}

impl<F> Authorized<F> {
    pub fn new<P, E>(inner: F, permission: P, extractor: E) -> Self
    where
        P: Into<String>,
        E: Fn(&Ctx, &Args) -> Resource + Send + Sync + 'static,
    {
        Self {
            inner,
            required_permission: permission.into(),
            resource_extractor: Box::new(extractor),
        }
    }
}

/// Macro for authorized functions
#[macro_export]
macro_rules! authorized {
    ($permission:expr, |$ctx:ident, $args:ident| $resource:expr) => {
        |$ctx: &Ctx, $args: &Args| async move {
            let resource = $resource;
            let request = AuthorizationRequest {
                principal: $ctx.auth.principal(),
                resource,
                action: Action::Execute,
                context: $ctx.request_context(),
            };

            match $ctx.policy.authorize(request).await {
                AuthorizationDecision::Allow => {
                    // Proceed with function call
                    ($ctx, $args).await
                }
                AuthorizationDecision::Deny => {
                    Err(Error::Unauthorized)
                }
                AuthorizationDecision::DenyWithReason(reason) => {
                    Err(Error::UnauthorizedWithReason(reason))
                }
            }
        }
    };
}

// Usage example:
// #[query]
// #[authorized("projects:read", |ctx, args| Resource {
//     resource_type: ResourceType::Table,
//     id: args.project_id.clone(),
//     attributes: HashMap::new(),
//     organization_id: ctx.auth.org_id(),
// })]
// async fn get_project(ctx: &Ctx, args: GetProjectArgs) -> Result<Project, Error> {
//     // ...
// }
```

## Row-Level Security

### RLS Policies

```rust
/// Row-level security policy
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct RlsPolicy {
    pub id: String,
    pub table: String,
    pub action: Action,
    /// Expression that must evaluate to true
    pub using: Option<String>,
    /// Expression for write operations
    pub with_check: Option<String>,
    /// Whether policy is enabled
    pub enabled: bool,
}

/// RLS engine
pub struct RlsEngine {
    store: Arc<dyn PolicyStore>,
    evaluator: Arc<dyn ExpressionEvaluator>,
}

impl RlsEngine {
    /// Check if row is visible to principal
    pub async fn can_read(
        &self,
        principal: &Principal,
        table: &str,
        row: &Row,
    ) -> Result<bool, RlsError> {
        let policies = self.store.get_rls_policies(table, Action::Read).await;

        // If no policies, allow (fail open) or deny (fail closed)
        if policies.is_empty() {
            return Ok(true);
        }

        // Row must pass at least one policy
        for policy in policies {
            if !policy.enabled {
                continue;
            }

            if let Some(expr) = &policy.using {
                let context = self.build_context(principal, row);
                if self.evaluator.evaluate(expr, &context).await? {
                    return Ok(true);
                }
            }
        }

        Ok(false)
    }

    /// Check if principal can modify row
    pub async fn can_write(
        &self,
        principal: &Principal,
        table: &str,
        old_row: Option<&Row>,
        new_row: &Row,
        action: Action,
    ) -> Result<bool, RlsError> {
        let policies = self.store.get_rls_policies(table, action).await;

        for policy in policies {
            if !policy.enabled {
                continue;
            }

            // Check USING expression (for existing rows)
            if let Some(old) = old_row {
                if let Some(expr) = &policy.using {
                    let context = self.build_context(principal, old);
                    if !self.evaluator.evaluate(expr, &context).await? {
                        continue; // This policy doesn't apply
                    }
                }
            }

            // Check WITH CHECK expression (for new row state)
            if let Some(expr) = &policy.with_check {
                let context = self.build_context(principal, new_row);
                if !self.evaluator.evaluate(expr, &context).await? {
                    return Ok(false);
                }
            }

            return Ok(true);
        }

        Ok(false)
    }

    fn build_context(&self, principal: &Principal, row: &Row) -> EvaluationContext {
        let mut context = EvaluationContext::new();
        context.insert("principal", principal.to_value());
        context.insert("row", row.to_value());
        context.insert("now", Utc::now().into());
        context
    }
}

// Example RLS policies
// CREATE POLICY user_isolation ON projects
//   FOR ALL
//   USING (row->>'owner_id' = principal.id OR
//          row->>'visibility' = 'public');
```

## API Keys and Service Accounts

```rust
/// API key with scoped permissions
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ApiKey {
    pub id: String,
    pub name: String,
    pub organization_id: String,
    /// Scopes define what this key can access
    pub scopes: Vec<ApiScope>,
    /// Rate limit for this key
    pub rate_limit: Option<RateLimitConfig>,
    /// Expiration
    pub expires_at: Option<DateTime<Utc>>,
    /// Created by
    pub created_by: String,
    pub created_at: DateTime<Utc>,
    /// Last used
    pub last_used_at: Option<DateTime<Utc>>,
    /// Revoked
    pub revoked: bool,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ApiScope {
    pub resource_type: ResourceType,
    pub actions: Vec<Action>,
    pub resource_pattern: Option<String>,
}

/// Service account for automated systems
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ServiceAccount {
    pub id: String,
    pub name: String,
    pub organization_id: String,
    /// Assigned roles
    pub roles: Vec<String>,
    /// Allowed IP ranges
    pub allowed_ips: Vec<String>,
    /// Time restrictions
    pub allowed_hours: Option<(NaiveTime, NaiveTime)>,
    pub created_at: DateTime<Utc>,
}
```

## Audit Logging

```rust
/// Audit log entry
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct AuditEntry {
    pub id: String,
    pub timestamp: DateTime<Utc>,
    /// Who performed the action
    pub principal: Principal,
    /// What was done
    pub action: Action,
    /// What was affected
    pub resource: Resource,
    /// Whether access was granted
    pub decision: AuthorizationDecision,
    /// Request context
    pub context: RequestContext,
    /// Additional metadata
    pub metadata: HashMap<String, Value>,
}

#[async_trait]
pub trait AuditLogger: Send + Sync {
    async fn log(&self, result: AuthorizationResult);
    async fn query(&self, filter: AuditFilter) -> Result<Vec<AuditEntry>, AuditError>;
}

/// Audit filter for querying logs
#[derive(Clone, Debug, Default)]
pub struct AuditFilter {
    pub principal_id: Option<String>,
    pub resource_type: Option<ResourceType>,
    pub resource_id: Option<String>,
    pub action: Option<Action>,
    pub decision: Option<AuthorizationDecision>,
    pub start_time: Option<DateTime<Utc>>,
    pub end_time: Option<DateTime<Utc>>,
    pub limit: Option<usize>,
}
```

## Storage Interface

```rust
#[async_trait]
pub trait PolicyStore: Send + Sync {
    // Roles
    async fn get_role(&self, role_id: &str) -> Option<Role>;
    async fn list_roles(&self, organization_id: Option<&str>) -> Vec<Role>;
    async fn create_role(&self, role: &Role) -> Result<(), StoreError>;
    async fn update_role(&self, role: &Role) -> Result<(), StoreError>;
    async fn delete_role(&self, role_id: &str) -> Result<(), StoreError>;

    // Role assignments
    async fn get_role_assignments(&self, principal: &Principal) -> Vec<RoleAssignment>;
    async fn assign_role(&self, assignment: &RoleAssignment) -> Result<(), StoreError>;
    async fn revoke_role(&self, assignment_id: &str) -> Result<(), StoreError>;

    // Permissions
    async fn get_permission(&self, permission_id: &str) -> Option<Permission>;
    async fn list_permissions(&self) -> Vec<Permission>;

    // RLS policies
    async fn get_rls_policies(&self, table: &str, action: Action) -> Vec<RlsPolicy>;
    async fn create_rls_policy(&self, policy: &RlsPolicy) -> Result<(), StoreError>;
    async fn delete_rls_policy(&self, policy_id: &str) -> Result<(), StoreError>;

    // API keys
    async fn get_api_key(&self, key_id: &str) -> Option<ApiKey>;
    async fn create_api_key(&self, key: &ApiKey) -> Result<(), StoreError>;
    async fn revoke_api_key(&self, key_id: &str) -> Result<(), StoreError>;
}
```

## Admin API

```rust
/// Admin API for authorization management
pub struct AuthorizationAdminApi {
    engine: Arc<PolicyEngine>,
    store: Arc<dyn PolicyStore>,
}

impl AuthorizationAdminApi {
    // Roles
    pub async fn create_role(
        &self,
        req: CreateRoleRequest,
        caller: Principal,
    ) -> Result<Role, AdminError> {
        // Check caller has admin permission
        self.require_admin(&caller).await?;

        let role = Role {
            id: format!("role:{}", Uuid::new_v4()),
            name: req.name,
            description: req.description,
            organization_id: req.organization_id,
            permissions: req.permissions,
            inherits: req.inherits,
            is_system: false,
            created_at: Utc::now(),
            updated_at: Utc::now(),
        };

        self.store.create_role(&role).await?;
        Ok(role)
    }

    pub async fn assign_role(
        &self,
        req: AssignRoleRequest,
        caller: Principal,
    ) -> Result<RoleAssignment, AdminError> {
        self.require_admin(&caller).await?;

        let assignment = RoleAssignment {
            id: format!("ra:{}", Uuid::new_v4()),
            principal: req.principal,
            role_id: req.role_id,
            scope: req.scope,
            expires_at: req.expires_at,
            assigned_at: Utc::now(),
            assigned_by: caller.id(),
        };

        self.store.assign_role(&assignment).await?;
        Ok(assignment)
    }

    // RLS policies
    pub async fn create_rls_policy(
        &self,
        req: CreateRlsPolicyRequest,
        caller: Principal,
    ) -> Result<RlsPolicy, AdminError> {
        self.require_admin(&caller).await?;

        let policy = RlsPolicy {
            id: format!("rls:{}", Uuid::new_v4()),
            table: req.table,
            action: req.action,
            using: req.using,
            with_check: req.with_check,
            enabled: true,
        };

        self.store.create_rls_policy(&policy).await?;
        Ok(policy)
    }

    async fn require_admin(&self, principal: &Principal) -> Result<(), AdminError> {
        let request = AuthorizationRequest {
            principal: principal.clone(),
            resource: Resource {
                resource_type: ResourceType::Organization,
                id: "*".to_string(),
                attributes: HashMap::new(),
                organization_id: "*".to_string(),
            },
            action: Action::Admin,
            context: RequestContext::default(),
        };

        match self.engine.authorize(request).await {
            AuthorizationDecision::Allow => Ok(()),
            _ => Err(AdminError::Forbidden),
        }
    }
}
```

## Error Types

```rust
#[derive(Debug, thiserror::Error)]
pub enum AuthorizationError {
    #[error("Access denied")]
    AccessDenied,

    #[error("Access denied: {0}")]
    AccessDeniedWithReason(String),

    #[error("Invalid permission: {0}")]
    InvalidPermission(String),

    #[error("Role not found: {0}")]
    RoleNotFound(String),

    #[error("Circular role inheritance detected")]
    CircularInheritance,

    #[error("Policy store error: {0}")]
    Store(#[from] StoreError),

    #[error("Expression evaluation error: {0}")]
    Evaluation(String),

    #[error("RLS policy error: {0}")]
    Rls(#[from] RlsError),
}

#[derive(Debug, thiserror::Error)]
pub enum RlsError {
    #[error("Evaluation error: {0}")]
    Evaluation(String),

    #[error("Policy not found: {0}")]
    PolicyNotFound(String),

    #[error("Invalid expression: {0}")]
    InvalidExpression(String),
}
```

## Best Practices

1. **Principle of least privilege** - Grant minimal permissions needed
2. **Use roles over individual permissions** - Easier to manage at scale
3. **Regular access reviews** - Audit role assignments periodically
4. **Time-bound access** - Use expiration for temporary access
5. **Test RLS policies** - Validate policies don't expose unintended data
6. **Monitor audit logs** - Detect unauthorized access attempts
7. **Separate admin roles** - Split system admin from organization admin
