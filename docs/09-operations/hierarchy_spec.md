# Organization/Project/Deployment Hierarchy Specification

**Status:** Specified
**Priority:** Medium (Post-MVP)
**Target:** Multi-project, multi-environment support for SaaS and team workflows

---

## Overview

This specification extends the Icing Control Plane with a 3-level hierarchy for resource organization:

```
Organization (Team)
├── Billing and access control boundary
├── Members with roles (owner, admin, developer, viewer)
│
└── Projects (multiple)
    ├── Codebase boundary
    ├── Shared schema/functions
    │
    └── Deployments (multiple per project)
        ├── Dev - Personal development per member
        ├── Prod - Production deployment
        ├── Preview - Branch preview deployments
        └── Custom - User-defined environments
```

---

## Motivation

This hierarchy model supports:
- Multiple projects per organization
- Multiple environments (dev/prod/preview) per project
- Per-deployment environment variables
- Project-level and deployment-level admin keys

Our current control plane supports single-level deployment management. This spec adds the hierarchy to enable:
- SaaS offerings with true multi-tenancy
- Development workflows with personal dev environments
- Preview deployments for pull requests
- Isolated production environments per project

---

## Core Types

### Organization

```rust
// crates/control-plane/src/types/organization.rs

pub struct OrganizationId(U64);
pub struct OrganizationSlug(String);  // URL-safe identifier

pub struct Organization {
    pub id: OrganizationId,
    pub slug: OrganizationSlug,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub owner_id: UserId,

    // Configuration
    pub entitlements: Entitlements,
    pub settings: OrganizationSettings,
}

pub struct Entitlements {
    pub max_projects: i32,
    pub max_members: i32,
    pub storage_quota_gb: i64,
    pub compute_quota: ComputeQuota,
    pub features: FeatureFlags,
}

pub struct OrganizationSettings {
    pub require_2fa: bool,
    pub audit_log_retention_days: i64,
    pub default_deployment_region: String,
}
```

### Project

```rust
// crates/control-plane/src/types/project.rs

pub struct ProjectId(U64);
pub struct ProjectSlug(String);

pub struct Project {
    pub id: ProjectId,
    pub organization_id: OrganizationId,
    pub slug: ProjectSlug,
    pub name: String,
    pub created_at: DateTime<Utc>,

    // Git repository for GitOps
    pub git_config: Option<GitConfig>,

    // Default environment variables (inherited by new deployments)
    pub default_env_vars: Vec<EnvironmentVariable>,
}

pub struct GitConfig {
    pub repository_url: String,
    pub default_branch: String,
    pub path: String,  // Path to functions within repo
}
```

### Deployment (Extended)

```rust
// crates/control-plane/src/types/deployment.rs

pub struct DeploymentId(U64);

pub enum DeploymentType {
    Dev,      // Personal development deployment
    Prod,     // Production deployment
    Preview,  // Preview deployment for branch/PR
    Custom,   // User-defined environment
}

pub struct Deployment {
    pub id: DeploymentId,
    pub project_id: ProjectId,
    pub organization_id: OrganizationId,

    pub name: String,  // e.g., "andy-dev", "production", "pr-123"
    pub deployment_type: DeploymentType,

    // For dev deployments: which member owns it
    pub owner_member_id: Option<MemberId>,

    // For preview deployments: which branch
    pub source_branch: Option<String>,
    pub source_commit: Option<String>,

    // Environment variables (override project defaults)
    pub env_vars: Vec<EnvironmentVariable>,

    // Kubernetes resources
    pub k8s_namespace: String,
    pub status: DeploymentStatus,
}

pub struct EnvironmentVariable {
    pub name: String,  // Max 40 chars, starts with letter
    pub value: String, // Max 8KB
}
```

### Member

```rust
// crates/control-plane/src/types/member.rs

pub struct MemberId(U64);

pub struct Member {
    pub id: MemberId,
    pub organization_id: OrganizationId,
    pub user_id: UserId,
    pub role: MemberRole,
    pub joined_at: DateTime<Utc>,
}

pub enum MemberRole {
    Owner,      // Full access, billing control
    Admin,      // Full access, no billing
    Developer,  // Can deploy, manage dev environments
    Viewer,     // Read-only access
}
```

---

## Custom Resource Definitions

### Organization CRD

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: organizations.icing.dev
spec:
  group: icing.dev
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                slug:
                  type: string
                  pattern: "^[a-z][a-z0-9-]{2,30}$"
                name:
                  type: string
                  maxLength: 100
                owner:
                  type: object
                  properties:
                    userId:
                      type: string
                    email:
                      type: string

                entitlements:
                  type: object
                  properties:
                    maxProjects:
                      type: integer
                      default: 10
                    maxMembers:
                      type: integer
                      default: 20
                    storageQuotaGb:
                      type: integer
                      default: 100

                settings:
                  type: object
                  properties:
                    require2fa:
                      type: boolean
                      default: false
                    auditLogRetentionDays:
                      type: integer
                      default: 90
            status:
              type: object
              properties:
                phase:
                  type: string
                  enum: ["Pending", "Active", "Suspended"]
                members:
                  type: integer
                projects:
                  type: integer
  scope: Cluster
  names:
    plural: organizations
    singular: organization
    kind: IcingOrganization
    shortNames: ["org", "icing-org"]
```

### Project CRD

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: projects.icing.dev
spec:
  group: icing.dev
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                organizationRef:
                  type: object
                  properties:
                    name:
                      type: string

                slug:
                  type: string
                  pattern: "^[a-z][a-z0-9-]{2,30}$"
                name:
                  type: string
                  maxLength: 100

                gitConfig:
                  type: object
                  properties:
                    repositoryUrl:
                      type: string
                    defaultBranch:
                      type: string
                      default: "main"
                    path:
                      type: string
                      default: "/"

                defaultEnvVars:
                  type: array
                  items:
                    type: object
                    properties:
                      name:
                        type: string
                        pattern: "^[a-zA-Z][a-zA-Z0-9_]*$"
                        maxLength: 40
                      value:
                        type: string
                        maxLength: 8192
            status:
              type: object
              properties:
                phase:
                  type: string
                  enum: ["Pending", "Active", "Archived"]
                deployments:
                  type: integer
  scope: Cluster
  names:
    plural: projects
    singular: project
    kind: IcingProject
    shortNames: ["proj", "icing-proj"]
```

### Updated Deployment CRD

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: deployments.icing.dev
spec:
  group: icing.dev
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                # Hierarchy references
                organizationRef:
                  type: object
                  properties:
                    name:
                      type: string

                projectRef:
                  type: object
                  properties:
                    name:
                      type: string

                # Deployment configuration
                name:
                  type: string
                  pattern: "^[a-z][a-z0-9-]{2,62}$"

                deploymentType:
                  type: string
                  enum: ["dev", "prod", "preview", "custom"]
                  default: "dev"

                # For dev deployments
                ownerMemberId:
                  type: string
                  description: "Member ID who owns this dev deployment"

                # For preview deployments
                sourceBranch:
                  type: string
                sourceCommit:
                  type: string

                # Environment variables (override project defaults)
                envVars:
                  type: array
                  items:
                    type: object
                    properties:
                      name:
                        type: string
                        pattern: "^[a-zA-Z][a-zA-Z0-9_]*$"
                        maxLength: 40
                      value:
                        type: string
                        maxLength: 8192
                      valueFrom:
                        type: object
                        properties:
                          secretKeyRef:
                            type: object
                            properties:
                              name:
                                type: string
                              key:
                                type: string

                # All existing fields remain...
                tier:
                  type: string
                  enum: ["development", "production", "enterprise"]
                resources:
                  type: object
                  # ... existing resource fields

            status:
              type: object
              properties:
                phase:
                  type: string
                  enum: ["Pending", "Creating", "Running", "Updating", "Failed", "Deleting"]
                endpoint:
                  type: string
                deploymentUrl:
                  type: string
                  description: "Full URL for this deployment"
  scope: Namespaced
  names:
    plural: deployments
    singular: deployment
    kind: IcingDeployment
    shortNames: ["id", "icing"]
```

---

## Admin Key Formats

Admin keys encode the hierarchy for authentication:

```rust
// crates/control-plane/src/auth/admin_keys.rs

pub enum AdminKeyType {
    /// Production deployment key: prod:{deployment-name}|{encrypted}
    Prod,

    /// Development deployment key: dev:{deployment-name}|{encrypted}
    Dev,

    /// Preview deployment key: preview:{org-slug}:{project-slug}|{encrypted}
    Preview,

    /// Custom environment key: custom:{deployment-name}|{encrypted}
    Custom,

    /// Project-level key (can manage all deployments): project:{org-slug}:{project-slug}|{encrypted}
    Project,

    /// Organization-level key (full access): org:{org-slug}|{encrypted}
    Organization,
}

pub struct AdminKey {
    pub key_type: AdminKeyType,
    pub organization_slug: Option<String>,
    pub project_slug: Option<String>,
    pub deployment_name: Option<String>,
    pub encrypted_part: String,
}

impl AdminKey {
    /// Parse admin key from string
    ///
    /// Examples:
    /// - `prod:my-app-prod|abcdef123...`
    /// - `preview:acme-corp:ecommerce|abcdef123...`
    /// - `project:acme-corp:ecommerce|abcdef123...`
    /// - `org:acme-corp|abcdef123...`
    pub fn parse(key: &str) -> Result<Self, AdminKeyError> {
        // Parse implementation
    }

    /// Generate a new admin key
    pub fn generate(
        key_type: AdminKeyType,
        org_slug: Option<&str>,
        project_slug: Option<&str>,
        deployment_name: Option<&str>,
    ) -> (Self, String) {
        // Generate encrypted key and return full key string
    }
}
```

### Key Capabilities

| Key Type | Can Access | Can Manage |
|----------|------------|------------|
| `prod:*` | Single prod deployment | That deployment |
| `dev:*` | Single dev deployment | That deployment |
| `preview:*` | All preview deployments in project | Preview deployments |
| `project:*` | All deployments in project | All project deployments |
| `org:*` | All projects/deployments in org | Everything |

---

## API Endpoints

### Organization Endpoints

```yaml
# Organizations
GET    /api/v1/organizations              # List organizations (user is member of)
POST   /api/v1/organizations              # Create organization
GET    /api/v1/organizations/{slug}       # Get organization
PATCH  /api/v1/organizations/{slug}       # Update organization
DELETE /api/v1/organizations/{slug}       # Delete organization (owner only)

# Organization Members
GET    /api/v1/organizations/{slug}/members              # List members
POST   /api/v1/organizations/{slug}/members              # Invite member
GET    /api/v1/organizations/{slug}/members/{id}         # Get member
PATCH  /api/v1/organizations/{slug}/members/{id}         # Update member role
DELETE /api/v1/organizations/{slug}/members/{id}         # Remove member

# Organization API Keys
GET    /api/v1/organizations/{slug}/keys                 # List API keys
POST   /api/v1/organizations/{slug}/keys                 # Create org-level key
DELETE /api/v1/organizations/{slug}/keys/{id}            # Revoke key
```

### Project Endpoints

```yaml
# Projects
GET    /api/v1/organizations/{org}/projects              # List projects
POST   /api/v1/organizations/{org}/projects              # Create project
GET    /api/v1/organizations/{org}/projects/{slug}       # Get project
PATCH  /api/v1/organizations/{org}/projects/{slug}       # Update project
DELETE /api/v1/organizations/{org}/projects/{slug}       # Delete project

# Project Environment Variables
GET    /api/v1/organizations/{org}/projects/{slug}/env   # List default env vars
POST   /api/v1/organizations/{org}/projects/{slug}/env   # Set default env var
DELETE /api/v1/organizations/{org}/projects/{slug}/env/{name}  # Delete env var

# Project API Keys
POST   /api/v1/organizations/{org}/projects/{slug}/keys  # Create project-level key
```

### Deployment Endpoints (Updated)

```yaml
# Deployments (scoped to project)
GET    /api/v1/organizations/{org}/projects/{proj}/deployments
POST   /api/v1/organizations/{org}/projects/{proj}/deployments
GET    /api/v1/organizations/{org}/projects/{proj}/deployments/{name}
PATCH  /api/v1/organizations/{org}/projects/{proj}/deployments/{name}
DELETE /api/v1/organizations/{org}/projects/{proj}/deployments/{name}

# Dev Deployment (personal)
POST   /api/v1/organizations/{org}/projects/{proj}/dev   # Create personal dev deployment
DELETE /api/v1/organizations/{org}/projects/{proj}/dev   # Delete personal dev deployment

# Preview Deployments
POST   /api/v1/organizations/{org}/projects/{proj}/previews              # Create preview
GET    /api/v1/organizations/{org}/projects/{proj}/previews/{branch}     # Get preview for branch
DELETE /api/v1/organizations/{org}/projects/{proj}/previews/{branch}     # Delete preview

# Deployment Environment Variables
GET    /api/v1/.../deployments/{name}/env    # List deployment-specific env vars
POST   /api/v1/.../deployments/{name}/env    # Set env var (override project default)
DELETE /api/v1/.../deployments/{name}/env/{name}
```

---

## Environment Variable Resolution

Environment variables are resolved with the following precedence:

```
1. Deployment-specific env vars (highest priority)
2. Project default env vars (if not set on deployment)
3. System defaults (lowest priority)
```

```rust
// crates/control-plane/src/env_vars/resolver.rs

pub struct EnvVarResolver {
    db: Arc<dyn ControlPlaneDb>,
}

impl EnvVarResolver {
    pub async fn resolve(
        &self,
        deployment_id: DeploymentId,
    ) -> Result<HashMap<String, String>, EnvVarError> {
        let deployment = self.db.get_deployment(deployment_id).await?;
        let project = self.db.get_project(deployment.project_id).await?;

        let mut result = HashMap::new();

        // Start with project defaults
        for var in &project.default_env_vars {
            result.insert(var.name.clone(), var.value.clone());
        }

        // Override with deployment-specific values
        for var in &deployment.env_vars {
            result.insert(var.name.clone(), var.value.clone());
        }

        Ok(result)
    }
}
```

---

## CLI Commands

### Organization Management

```bash
# Create organization
icing org create acme-corp --name "Acme Corporation"

# List organizations
icing org list

# Switch active organization
icing org switch acme-corp

# Invite member
icing org members invite developer@example.com --role developer

# List members
icing org members list
```

### Project Management

```bash
# Create project
icing project create ecommerce --org acme-corp

# List projects
icing project list --org acme-corp

# Set project default env vars
icing project env set STRIPE_KEY pk_live_xxx --org acme-corp --project ecommerce
icing project env set DEBUG false

# Create project-level admin key
icing project key create --org acme-corp --project ecommerce
```

### Deployment & Environment Management

```bash
# Create production deployment
icing deploy create production \
  --org acme-corp \
  --project ecommerce \
  --type prod \
  --tier production

# Create personal dev deployment
icing dev create --org acme-corp --project ecommerce
# Creates: {username}-dev deployment

# Create preview deployment
icing preview create feature-branch \
  --org acme-corp \
  --project ecommerce \
  --branch feature/new-ui

# Set deployment-specific env vars
icing deploy env set DEBUG true --deployment andy-dev
icing deploy env set STRIPE_KEY pk_test_xxx --deployment andy-dev

# Get deployment admin key
icing deploy key get production --org acme-corp --project ecommerce
```

---

## Example Workflow

### New Team Setup

```bash
# 1. Create organization
icing org create my-startup --name "My Startup Inc."

# 2. Invite team members
icing org members invite alice@example.com --role admin
icing org members invite bob@example.com --role developer
icing org members invite carol@example.com --role viewer

# 3. Create project
icing project create saas-app --org my-startup

# 4. Set project-wide defaults
icing project env set API_VERSION v1 --org my-startup --project saas-app
icing project env set FEATURE_FLAGS default --org my-startup --project saas-app
```

### Development Workflow

```bash
# Each developer creates their personal dev environment
icing dev create --org my-startup --project saas-app
# Creates: alice-dev, bob-dev deployments

# Developers set their own environment variables
icing deploy env set DEBUG true --deployment alice-dev
icing deploy env set STRIPE_KEY pk_test_alice --deployment alice-dev

# Production deployment (admin only)
icing deploy create production \
  --org my-startup \
  --project saas-app \
  --type prod \
  --tier production

# Set production secrets (only accessible to admin)
icing deploy env set STRIPE_KEY pk_live_xxx --deployment production
icing deploy env set DEBUG false --deployment production
```

### Preview Deployments (CI/CD)

```bash
# In CI pipeline for pull request
icing preview create "pr-${PR_NUMBER}" \
  --org my-startup \
  --project saas-app \
  --branch "${BRANCH_NAME}" \
  --commit "${COMMIT_SHA}"

# Returns preview URL: https://pr-123-my-startup-saas-app.icing.dev

# Cleanup on PR close
icing preview delete "pr-${PR_NUMBER}" \
  --org my-startup \
  --project saas-app
```

---

## Kubernetes Resource Mapping

```
Organization: Cluster-scoped CRD
├── Stores: Members, entitlements, settings
│
Project: Cluster-scoped CRD
├── References: Organization
├── Stores: Git config, default env vars
│
Deployment: Namespace-scoped CRD
├── References: Project, Organization
├── Creates: Namespace (icing-deploy-{org}-{project}-{name})
├── Stores: Deployment-specific env vars
└── Child Resources:
    ├── ConfigMap (icing-config)
    │   └── Includes: Resolved env vars
    ├── Secrets (icing-secrets)
    ├── Deployment (icing-runtime)
    ├── Service
    ├── Ingress
    ├── HPA (optional)
    └── NetworkPolicy
```

---

## Testing Requirements

| ID | Description | Priority |
|----|-------------|----------|
| HIER-001 | Organization CRD creates successfully | Required |
| HIER-002 | Project CRD references organization | Required |
| HIER-003 | Deployment CRD references project | Required |
| HIER-004 | Dev deployment auto-assigned to creator | Required |
| HIER-005 | Preview deployment linked to branch/commit | Required |
| HIER-006 | Env vars resolve with correct precedence | Required |
| HIER-007 | Admin keys parse correctly by type | Required |
| HIER-008 | RBAC enforced per organization | Required |
| HIER-009 | Member roles restrict actions correctly | Required |
| HIER-010 | Project-level keys can access all project deployments | Required |
| HIER-011 | Org-level keys can access all projects | Required |
| HIER-012 | Resource quotas enforced per organization | Required |

---

## Migration from Single-Level

Existing single-level deployments can be migrated:

```rust
// Automatic migration on upgrade
pub fn migrate_deployment_v1_to_v2(deployment: V1Deployment) -> V2Deployment {
    V2Deployment {
        // Create default organization
        organization_id: OrganizationId::default(),
        organization_slug: OrganizationSlug::from("default"),

        // Create default project
        project_id: ProjectId::default(),
        project_slug: ProjectSlug::from("default"),

        // Keep existing deployment config
        name: deployment.name,
        deployment_type: DeploymentType::Prod,  // Assume prod

        // Migrate env vars
        env_vars: deployment.env,

        // ... rest of config
    }
}
```

---

## Roadmap Integration

### v0.2 (Post-MVP)
- Organization and Project CRDs
- Basic hierarchy support
- Dev deployment auto-creation

### v0.3
- Preview deployments
- Environment variable resolution
- Project-level admin keys

### v1.0
- Full RBAC per organization
- Resource quotas per org/project
- Multi-region deployments per project

---

## Related Specifications

- `control_plane.md` - Base control plane specification
- `auth.md` - Authentication and identity
- `deployments.md` - Deployment management
- `cli_tooling.md` - CLI commands

