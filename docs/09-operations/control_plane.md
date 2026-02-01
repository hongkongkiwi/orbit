# Control Plane Specification

**Status:** Specified
**Priority:** Medium (Post-MVP)
**Target:** Kubernetes-native hosting with optional SaaS offering

---

## Overview

The Orbit Control Plane provides multi-tenant deployment management on Kubernetes, enabling both self-hosted installations and managed SaaS offerings.

### Goals

- Multi-tenant deployment isolation
- GitOps-based deployment workflows
- Auto-scaling based on load metrics
- Zero-downtime rolling updates
- Disaster recovery with cross-region replication

### Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Orbit Control Plane                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │   API Server │  │   Scheduler  │  │   Operator   │  │  GitOps      │   │
│  │              │  │              │  │              │  │  Controller  │   │
│  │ - Deploy CRD │  │ - Job queue  │  │ - K8s reconcile│ │ - Webhooks   │   │
│  │ - Auth       │  │ - Workers    │  │ - Scaling    │  │ - Sync       │   │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘   │
│         │                 │                 │                 │            │
│         └─────────────────┴────────┬────────┴─────────────────┘            │
│                                    │                                        │
│                                    ▼                                        │
│  ┌──────────────────────────────────────────────────────────────────┐    │
│  │                     Deployment Resources                          │    │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐             │    │
│  │  │Namespace│  │  Pods   │  │Services │  │Ingress  │             │    │
│  │  │(tenant) │  │(runtime)│  │(routing)│  │(https)  │             │    │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘             │    │
│  │                                                                  │    │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐             │    │
│  │  │ConfigMap│  │ Secrets │  │ PVC     │  │ HPA     │             │    │
│  │  │(config) │  │(keys)   │  │(storage)│  │(scale)  │             │    │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘             │    │
│  └──────────────────────────────────────────────────────────────────┘    │
│                                    │                                        │
│                                    ▼                                        │
│  ┌──────────────────────────────────────────────────────────────────┐    │
│  │                     Shared Infrastructure                         │    │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐             │    │
│  │  │PostgreSQL│  │  Redis  │  │S3/MinIO │  │Prometheus│             │    │
│  │  │(state)  │  │(cache)  │  │(files)  │  │(metrics)│             │    │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘             │    │
│  └──────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Custom Resource Definitions (CRDs)

### Deployment CRD

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: deployments.orbit.dev
spec:
  group: orbit.dev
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
                # Basic configuration
                name:
                  type: string
                  description: "Deployment name (DNS-safe)"
                  pattern: "^[a-z][a-z0-9-]{2,62}$"

                # Compute resources
                tier:
                  type: string
                  enum: ["development", "production", "enterprise"]
                  default: "development"

                resources:
                  type: object
                  properties:
                    requests:
                      type: object
                      properties:
                        cpu:
                          type: string
                          default: "100m"
                        memory:
                          type: string
                          default: "256Mi"
                    limits:
                      type: object
                      properties:
                        cpu:
                          type: string
                          default: "1000m"
                        memory:
                          type: string
                          default: "1Gi"

                # Auto-scaling
                autoscaling:
                  type: object
                  properties:
                    enabled:
                      type: boolean
                      default: false
                    minReplicas:
                      type: integer
                      default: 1
                    maxReplicas:
                      type: integer
                      default: 10
                    targetCPUUtilization:
                      type: integer
                      default: 70

                # Database configuration
                database:
                  type: object
                  properties:
                    backend:
                      type: string
                      enum: ["postgres", "sqlite", "mysql", "cloudflare-d1"]
                      default: "postgres"
                    host:
                      type: string
                    port:
                      type: integer
                    name:
                      type: string
                    credentialsSecret:
                      type: string
                      description: "Secret containing DB credentials"

                # Storage configuration
                storage:
                  type: object
                  properties:
                    type:
                      type: string
                      enum: ["s3", "gcs", "azure", "minio", "local"]
                    bucket:
                      type: string
                    region:
                      type: string
                    credentialsSecret:
                      type: string

                # GitOps configuration
                gitops:
                  type: object
                  properties:
                    enabled:
                      type: boolean
                      default: false
                    repository:
                      type: string
                    branch:
                      type: string
                      default: "main"
                    path:
                      type: string
                      default: "/"
                    webhookSecret:
                      type: string

                # Authentication
                auth:
                  type: object
                  properties:
                    providers:
                      type: array
                      items:
                        type: object
                        properties:
                          name:
                            type: string
                          type:
                            type: string
                            enum: ["oidc", "jwks", "anonymous"]
                          config:
                            type: object
                            additionalProperties: true

                # Environment variables
                env:
                  type: array
                  items:
                    type: object
                    properties:
                      name:
                        type: string
                      value:
                        type: string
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

                # Networking
                networking:
                  type: object
                  properties:
                    ingressClass:
                      type: string
                      default: "nginx"
                    tls:
                      type: boolean
                      default: true
                    customDomain:
                      type: string

                # Backup configuration
                backup:
                  type: object
                  properties:
                    enabled:
                      type: boolean
                      default: true
                    schedule:
                      type: string
                      default: "0 2 * * *"  # Daily at 2 AM
                    retentionDays:
                      type: integer
                      default: 30
            status:
              type: object
              properties:
                phase:
                  type: string
                  enum: ["Pending", "Creating", "Running", "Updating", "Failed", "Deleting"]
                conditions:
                  type: array
                  items:
                    type: object
                    properties:
                      type:
                        type: string
                      status:
                        type: string
                      lastTransitionTime:
                        type: string
                        format: date-time
                      reason:
                        type: string
                      message:
                        type: string
                endpoint:
                  type: string
                  description: "HTTPS endpoint for the deployment"
                version:
                  type: string
                  description: "Current deployed version"
                lastDeployedAt:
                  type: string
                  format: date-time
  scope: Namespaced
  names:
    plural: deployments
    singular: deployment
    kind: OrbitDeployment
    shortNames: ["id", "orbit"]
```

### Example Deployment Manifest

```yaml
apiVersion: orbit.dev/v1
kind: OrbitDeployment
metadata:
  name: my-app
  namespace: orbit-deployments
spec:
  name: my-app
  tier: production

  resources:
    requests:
      cpu: "500m"
      memory: "512Mi"
    limits:
      cpu: "2000m"
      memory: "2Gi"

  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 20
    targetCPUUtilization: 60

  database:
    backend: postgres
    host: postgres.orbit-system.svc.cluster.local
    port: 5432
    name: my_app_db
    credentialsSecret: my-app-db-credentials

  storage:
    type: s3
    bucket: my-app-orbit-storage
    region: us-east-1
    credentialsSecret: my-app-s3-credentials

  gitops:
    enabled: true
    repository: https://github.com/myorg/my-app
    branch: main
    path: /functions
    webhookSecret: my-webhook-secret

  auth:
    providers:
      - name: auth0
        type: oidc
        config:
          issuer: https://myapp.auth0.com/
          audience: https://api.myapp.com

  networking:
    customDomain: api.myapp.com
    tls: true

  backup:
    enabled: true
    schedule: "0 3 * * *"
    retentionDays: 90
```

---

## Control Plane Components

### 1. API Server

**Purpose:** REST API for deployment management

**Endpoints:**

```yaml
# Deployments
GET    /api/v1/deployments              # List deployments
POST   /api/v1/deployments              # Create deployment
GET    /api/v1/deployments/{id}         # Get deployment
PATCH  /api/v1/deployments/{id}         # Update deployment
DELETE /api/v1/deployments/{id}         # Delete deployment

# Operations
POST   /api/v1/deployments/{id}/deploy  # Trigger deployment
POST   /api/v1/deployments/{id}/backup  # Trigger backup
POST   /api/v1/deployments/{id}/restore # Trigger restore
GET    /api/v1/deployments/{id}/logs    # Stream logs
GET    /api/v1/deployments/{id}/metrics # Get metrics

# Authentication
POST   /api/v1/auth/token              # Get access token
POST   /api/v1/auth/refresh            # Refresh token
```

**Implementation:**

```rust
// crates/control-plane/src/api/mod.rs
pub struct ApiServer {
    kube_client: kube::Client,
    db: Arc<dyn ControlPlaneDb>,
    config: ApiConfig,
}

impl ApiServer {
    pub async fn run(self) -> Result<(), ApiError> {
        let app = Router::new()
            .route("/api/v1/deployments", get(list_deployments).post(create_deployment))
            .route("/api/v1/deployments/:id", get(get_deployment).patch(update_deployment).delete(delete_deployment))
            .route("/api/v1/deployments/:id/deploy", post(trigger_deploy))
            .route("/api/v1/deployments/:id/backup", post(trigger_backup))
            .layer(TraceLayer::new_for_http())
            .layer(AuthenticationLayer::new(self.db.clone()));

        axum::serve(app, self.config.bind_addr).await
    }
}
```

### 2. Kubernetes Operator

**Purpose:** Reconcile OrbitDeployment CRs to actual K8s resources

**Responsibilities:**

```rust
// crates/control-plane/src/operator/mod.rs
pub struct OrbitOperator {
    kube: kube::Client,
    context: OperatorContext,
}

#[async_trait]
impl Controller for OrbitOperator {
    type Resource = OrbitDeployment;
    type Error = OperatorError;

    async fn reconcile(&self, deployment: OrbitDeployment) -> Result<(), Self::Error> {
        match deployment.status.phase {
            None | Some(Phase::Pending) => {
                // Create namespace
                self.create_namespace(&deployment).await?;

                // Create ConfigMap with orbit.toml
                self.create_config(&deployment).await?;

                // Create secrets
                self.create_secrets(&deployment).await?;

                // Create database if needed
                if deployment.spec.database.backend == "postgres" {
                    self.provision_database(&deployment).await?;
                }

                // Create deployment
                self.create_deployment(&deployment).await?;

                // Create service
                self.create_service(&deployment).await?;

                // Create ingress
                self.create_ingress(&deployment).await?;

                // Create HPA if autoscaling enabled
                if deployment.spec.autoscaling.enabled {
                    self.create_hpa(&deployment).await?;
                }

                // Update status
                self.update_status(&deployment, Phase::Running).await?;
            }
            Some(Phase::Updating) => {
                // Rolling update
                self.rolling_update(&deployment).await?;
            }
            Some(Phase::Deleting) => {
                // Cleanup
                self.cleanup(&deployment).await?;
            }
            _ => {}
        }

        Ok(())
    }
}
```

### 3. GitOps Controller

**Purpose:** Sync deployments from git repositories

**Implementation:**

```rust
// crates/control-plane/src/gitops/mod.rs
pub struct GitOpsController {
    kube: kube::Client,
    webhook_rx: mpsc::Receiver<GitWebhookEvent>,
}

impl GitOpsController {
    pub async fn run(&self) -> Result<(), GitOpsError> {
        loop {
            tokio::select! {
                Some(event) = self.webhook_rx.recv() => {
                    self.handle_webhook(event).await?;
                }
                _ = tokio::time::interval(Duration::from_secs(60)) => {
                    self.sync_all().await?;
                }
            }
        }
    }

    async fn handle_webhook(&self, event: GitWebhookEvent) -> Result<(), GitOpsError> {
        // Find deployments configured for this repo
        let deployments = self.find_deployments_by_repo(&event.repository).await?;

        for deployment in deployments {
            if event.branch == deployment.spec.gitops.branch {
                // Trigger deployment
                self.trigger_deploy(&deployment, &event.commit_sha).await?;
            }
        }

        Ok(())
    }

    async fn sync_deployment(&self, deployment: &OrbitDeployment) -> Result<(), GitOpsError> {
        // Clone repo
        let repo = git::clone(&deployment.spec.gitops.repository).await?;

        // Checkout branch
        repo.checkout(&deployment.spec.gitops.branch).await?;

        // Read functions
        let functions_dir = repo.path().join(&deployment.spec.gitops.path);
        let functions = self.discover_functions(&functions_dir).await?;

        // Build container image
        let image = self.build_image(&deployment, &functions_dir).await?;

        // Update deployment with new image
        self.update_deployment_image(deployment, &image).await?;

        Ok(())
    }
}
```

### 4. Scheduler

**Purpose:** Background jobs (backups, cleanup, metrics aggregation)

```rust
// crates/control-plane/src/scheduler/mod.rs
pub struct ControlPlaneScheduler {
    kube: kube::Client,
    job_queue: JobQueue,
}

impl ControlPlaneScheduler {
    pub async fn schedule_backup(&self, deployment: &OrbitDeployment) -> Result<JobId, SchedulerError> {
        let job = BackupJob {
            deployment_id: deployment.metadata.name.clone(),
            namespace: deployment.metadata.namespace.clone(),
            retention_days: deployment.spec.backup.retention_days,
        };

        self.job_queue.schedule(
            &deployment.spec.backup.schedule,
            Job::Backup(job),
        ).await
    }

    pub async fn schedule_cleanup(&self) -> Result<(), SchedulerError> {
        // Clean up old backups
        // Clean up old deployments
        // Aggregate metrics
        Ok(())
    }
}
```

---

## Multi-Tenancy Model

### Namespace Isolation

Each deployment gets its own namespace:

```yaml
# Created by operator
apiVersion: v1
kind: Namespace
metadata:
  name: orbit-deploy-abc123
  labels:
    app.kubernetes.io/managed-by: orbit-control-plane
    orbit.dev/deployment: my-app
    orbit.dev/tenant: team-alpha
  annotations:
    orbit.dev/quota-cpu: "2000m"
    orbit.dev/quota-memory: "4Gi"
    orbit.dev/quota-storage: "100Gi"
spec:
  finalizers:
    - kubernetes
```

### Resource Quotas

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: orbit-quota
  namespace: orbit-deploy-abc123
spec:
  hard:
    requests.cpu: "2000m"
    requests.memory: 4Gi
    limits.cpu: "4000m"
    limits.memory: 8Gi
    persistentvolumeclaims: "5"
    services.loadbalancers: "1"
    ingresses: "1"
```

### Network Policies

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: orbit-network-policy
  namespace: orbit-deploy-abc123
spec:
  podSelector:
    matchLabels:
      app: orbit
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              name: orbit-system
      ports:
        - protocol: TCP
          port: 5432  # PostgreSQL
        - protocol: TCP
          port: 6379  # Redis
```

---

## Auto-Scaling

### Horizontal Pod Autoscaler (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
  namespace: orbit-deploy-abc123
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
    - type: Pods
      pods:
        metric:
          name: orbit_active_connections
        target:
          type: AverageValue
          averageValue: "1000"
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 10
          periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - type: Percent
          value: 100
          periodSeconds: 15
        - type: Pods
          value: 4
          periodSeconds: 15
      selectPolicy: Max
```

### Vertical Pod Autoscaler (VPA)

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
  namespace: orbit-deploy-abc123
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
      - containerName: orbit
        minAllowed:
          cpu: 100m
          memory: 256Mi
        maxAllowed:
          cpu: 4000m
          memory: 8Gi
        controlledResources: ["cpu", "memory"]
```

---

## Observability Integration

### Prometheus Metrics

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app-metrics
  namespace: orbit-monitoring
spec:
  selector:
    matchLabels:
      orbit.dev/deployment: my-app
  endpoints:
    - port: metrics
      path: /metrics
      interval: 15s
      scrapeTimeout: 10s
```

### Grafana Dashboard

```json
{
  "dashboard": {
    "title": "Orbit Deployment",
    "panels": [
      {
        "title": "Active Connections",
        "targets": [
          {
            "expr": "orbit_active_connections{deployment=\"$deployment\"}"
          }
        ]
      },
      {
        "title": "Query Rate",
        "targets": [
          {
            "expr": "rate(orbit_queries_total{deployment=\"$deployment\"}[5m])"
          }
        ]
      },
      {
        "title": "Mutation Latency",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, orbit_mutation_duration_seconds{deployment=\"$deployment\"})"
          }
        ]
      }
    ]
  }
}
```

---

## Installation

### Helm Chart

```bash
# Add Orbit Helm repository
helm repo add orbit https://charts.orbit.dev
helm repo update

# Install control plane
helm install orbit-control-plane orbit/control-plane \
  --namespace orbit-system \
  --create-namespace \
  --set database.host=postgres.example.com \
  --set storage.bucket=orbit-control-plane

# Verify installation
kubectl get pods -n orbit-system
kubectl get crd | grep orbit
```

### Values.yaml

```yaml
# values.yaml for control plane installation
replicaCount: 3

image:
  repository: orbit/control-plane
  tag: v0.1.0
  pullPolicy: IfNotPresent

# API server configuration
api:
  enabled: true
  service:
    type: LoadBalancer
    port: 443
  ingress:
    enabled: true
    className: nginx
    annotations:
      cert-manager.io/cluster-issuer: letsencrypt-prod
    hosts:
      - api.orbit.dev
    tls:
      - secretName: orbit-api-tls
        hosts:
          - api.orbit.dev

# Database configuration
database:
  backend: postgres
  host: ""  # Required
  port: 5432
  name: orbit_control_plane
  credentialsSecret: ""  # Required

# Redis configuration (for caching)
redis:
  enabled: true
  host: ""  # Required if enabled
  port: 6379

# Object storage
storage:
  type: s3
  bucket: ""  # Required
  region: us-east-1
  credentialsSecret: ""  # Required

# Monitoring
monitoring:
  enabled: true
  prometheus:
    enabled: true
  grafana:
    enabled: true

# Feature flags
features:
  gitops: true
  autoscaling: true
  multiRegion: false
```

---

## Testing

### Test Requirements

| ID | Description | Priority |
|----|-------------|----------|
| CP-001 | Deployment CRD creates namespace | Required |
| CP-002 | Operator reconciles deployment | Required |
| CP-003 | GitOps webhook triggers deploy | Required |
| CP-004 | HPA scales based on load | Required |
| CP-005 | Backup job executes on schedule | Required |
| CP-006 | Multi-tenant isolation enforced | Required |
| CP-007 | Rolling update zero-downtime | Required |
| CP-008 | Resource quotas enforced | Required |

---

## Security Considerations

1. **Pod Security Standards**: Deployments run in restricted mode
2. **Network Isolation**: Each tenant isolated by namespace
3. **Secret Management**: Integration with external secret operators (Vault, Sealed Secrets)
4. **RBAC**: Minimal permissions for control plane components
5. **Audit Logging**: All API calls logged for compliance

---

## Roadmap

### MVP (v0.1)
- Basic operator (create/delete deployments)
- PostgreSQL backend support
- Manual scaling
- Single-region

### v0.2
- GitOps integration
- Auto-scaling (HPA)
- Backup/restore
- Multi-region (read replicas)

### v1.0
- Advanced networking (service mesh)
- Multi-cluster federation
- Cost optimization
- Enterprise SSO

---

## Related Specifications

- `deployments.md` - Deployment management
- `multi_region.md` - Multi-region replication
- `auth.md` - Authentication system
- `observability.md` - Monitoring and metrics
