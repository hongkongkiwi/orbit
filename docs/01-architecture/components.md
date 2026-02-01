# Components and Modules

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** Runtime, build system

This document specifies the component system for modularizing Orbit applications, including lifecycle management, dependency injection, and inter-component communication.

## Goals

- Modularize large codebases into reusable, composable units
- Enable component sharing and marketplace
- Provide clear namespacing and isolation boundaries
- Support hierarchical composition with parent-child relationships
- Enable independent versioning and deployment of components

## Component Model

### Component Definition

A component is a named, versioned bundle of functions defined by a **manifest** with explicit exports and dependencies:

```rust
/// Component manifest - the authoritative definition of a component
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ComponentManifest {
    /// Unique component name (e.g., "analytics", "billing")
    pub name: String,
    /// Semantic version
    pub version: Version,
    /// Human readable description
    pub description: Option<String>,
    /// Exported functions by type
    pub exports: ComponentExports,
    /// Dependencies on other components
    pub dependencies: Vec<ComponentDependency>,
    /// Child component configurations
    pub children: Vec<ChildComponent>,
    /// Configuration schema
    pub config_schema: Option<Schema>,
    /// Resource limits
    pub limits: ComponentLimits,
    /// Lifecycle hooks
    pub lifecycle: LifecycleConfig,
}

/// Component exports - functions exposed by this component
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ComponentExports {
    pub queries: Vec<FunctionExport>,
    pub mutations: Vec<FunctionExport>,
    pub actions: Vec<FunctionExport>,
    pub http_actions: Vec<FunctionExport>,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct FunctionExport {
    /// Full path (module:function)
    pub path: String,
    /// Optional public alias
    pub alias: Option<String>,
    /// Visibility
    pub visibility: Visibility,
    /// Rate limits
    pub rate_limit: Option<RateLimit>,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum Visibility {
    /// Public - accessible from any component
    Public,
    /// Internal - accessible only within this component
    Internal,
    /// Protected - accessible from child components
    Protected,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ComponentDependency {
    /// Component name
    pub name: String,
    /// Version constraint (semver)
    pub version: String,
    /// Import alias
    pub alias: Option<String>,
    /// Required vs optional
    pub required: bool,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ChildComponent {
    /// Child name
    pub name: String,
    /// Component reference (name@version or path)
    pub component: ComponentReference,
    /// Child-specific configuration
    pub config: serde_json::Value,
    /// Mount path for functions
    pub mount_path: Option<String>,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
#[serde(untagged)]
pub enum ComponentReference {
    /// Registry reference
    Registry { name: String, version: String },
    /// Local path reference
    Local { path: String },
}
```

### Component Instance

Runtime representation of a mounted component:

```rust
pub struct ComponentInstance {
    /// Instance ID (unique within deployment)
    pub instance_id: ComponentInstanceId,
    /// Component manifest (definition)
    pub manifest: ComponentManifest,
    /// Parent instance (None for root)
    pub parent: Option<ComponentInstanceId>,
    /// Child instances
    pub children: HashMap<String, ComponentInstanceId>,
    /// Runtime state
    pub state: ComponentState,
    /// Configuration values
    pub config: ComponentConfig,
    /// Context for this instance
    pub context: ComponentContext,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum ComponentState {
    /// Initializing
    Initializing,
    /// Running normally
    Running,
    /// Degraded (some dependencies unavailable)
    Degraded,
    /// Shutting down
    ShuttingDown,
    /// Stopped
    Stopped,
    /// Failed
    Failed { error: String },
}
```

## Function Paths

### Path Format

```
// Root functions
module:function

// Component functions
component:module:function

// Nested component functions
component.child:module:function

// With aliases (from dependencies)
alias:module:function
```

### Path Resolution

```rust
pub struct PathResolver {
    registry: Arc<ComponentRegistry>,
}

impl PathResolver {
    /// Resolve a function path to a concrete implementation
    pub fn resolve(
        &self,
        caller: &ComponentInstanceId,
        path: &str,
    ) -> Result<ResolvedFunction, ResolutionError> {
        // Parse path
        let (component_path, module_fn) = path.split_once(':')
            .ok_or(ResolutionError::InvalidPath)?;

        let (module, function) = module_fn.split_once(':')
            .ok_or(ResolutionError::InvalidPath)?;

        // Find component instance
        let component = if component_path.contains('.') {
            // Nested path - traverse hierarchy
            self.resolve_nested(caller, component_path)?
        } else {
            // Top-level component
            self.registry.find_by_name(component_path)?
        };

        // Check visibility
        self.check_visibility(caller, &component, module, function)?;

        Ok(ResolvedFunction {
            component: component.instance_id.clone(),
            module: module.to_string(),
            function: function.to_string(),
        })
    }

    fn resolve_nested(
        &self,
        from: &ComponentInstanceId,
        path: &str,
    ) -> Result<ComponentInstance, ResolutionError> {
        let parts: Vec<&str> = path.split('.').collect();
        let mut current = self.registry.get(from)?;

        for part in parts {
            let child_id = current.children.get(part)
                .ok_or_else(|| ResolutionError::ComponentNotFound(part.to_string()))?;
            current = self.registry.get(child_id)?;
        }

        Ok(current)
    }
}
```

## Lifecycle Management

### Lifecycle Hooks

```rust
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct LifecycleConfig {
    /// Initialize hook - called once on startup
    pub on_init: Option<FunctionPath>,
    /// Startup hook - called after dependencies are ready
    pub on_start: Option<FunctionPath>,
    /// Pre-shutdown hook - called before stopping
    pub on_stop: Option<FunctionPath>,
    /// Health check hook - called periodically
    pub health_check: Option<FunctionPath>,
}

/// Lifecycle manager
pub struct LifecycleManager {
    registry: Arc<ComponentRegistry>,
    runtime: Arc<dyn Runtime>,
}

impl LifecycleManager {
    /// Initialize component and all children
    pub async fn initialize(
        &self,
        component: &mut ComponentInstance,
    ) -> Result<(), LifecycleError> {
        component.state = ComponentState::Initializing;

        // Initialize children first
        for (name, child_id) in &component.children {
            let mut child = self.registry.get_mut(child_id)?;
            self.initialize(&mut child).await?;
        }

        // Run init hook
        if let Some(init_hook) = &component.definition.lifecycle.on_init {
            let ctx = self.create_context(component);
            self.runtime.call(init_hook, ctx, component.config.clone())
                .await
                .map_err(|e| LifecycleError::InitFailed(e.to_string()))?;
        }

        // Transition to running
        component.state = ComponentState::Running;

        // Run start hook
        if let Some(start_hook) = &component.definition.lifecycle.on_start {
            let ctx = self.create_context(component);
            self.runtime.call(start_hook, ctx, ())
                .await
                .map_err(|e| LifecycleError::StartFailed(e.to_string()))?;
        }

        Ok(())
    }

    /// Graceful shutdown
    pub async fn shutdown(
        &self,
        component: &mut ComponentInstance,
        timeout: Duration,
    ) -> Result<(), LifecycleError> {
        component.state = ComponentState::ShuttingDown;

        // Run stop hook
        if let Some(stop_hook) = &component.definition.lifecycle.on_stop {
            let ctx = self.create_context(component);
            tokio::time::timeout(timeout,
                self.runtime.call(stop_hook, ctx, ())
            ).await
            .map_err(|_| LifecycleError::ShutdownTimeout)?
            .map_err(|e| LifecycleError::StopFailed(e.to_string()))?;
        }

        // Shutdown children in reverse order
        for (name, child_id) in component.children.iter().rev() {
            let mut child = self.registry.get_mut(child_id)?;
            self.shutdown(&mut child, timeout).await?;
        }

        component.state = ComponentState::Stopped;
        Ok(())
    }
}
```

### Health Checks

```rust
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct HealthStatus {
    pub state: ComponentState,
    pub last_check: DateTime<Utc>,
    pub checks: Vec<HealthCheckResult>,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct HealthCheckResult {
    pub name: String,
    pub status: CheckStatus,
    pub message: Option<String>,
    pub latency_ms: u64,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum CheckStatus {
    Healthy,
    Degraded,
    Unhealthy,
}

impl LifecycleManager {
    /// Run health check for component
    pub async fn health_check(
        &self,
        component: &ComponentInstance,
    ) -> Result<HealthStatus, LifecycleError> {
        let mut checks = Vec::new();

        // Run custom health check if defined
        if let Some(hook) = &component.definition.lifecycle.health_check {
            let ctx = self.create_context(component);
            let start = Instant::now();

            match self.runtime.call(hook, ctx, ()).await {
                Ok(result) => {
                    checks.push(HealthCheckResult {
                        name: "custom".to_string(),
                        status: CheckStatus::Healthy,
                        message: None,
                        latency_ms: start.elapsed().as_millis() as u64,
                    });
                }
                Err(e) => {
                    checks.push(HealthCheckResult {
                        name: "custom".to_string(),
                        status: CheckStatus::Unhealthy,
                        message: Some(e.to_string()),
                        latency_ms: start.elapsed().as_millis() as u64,
                    });
                }
            }
        }

        // Check dependency health
        for dep in &component.definition.dependencies {
            if dep.required {
                let dep_health = self.check_dependency(component, dep).await;
                checks.push(dep_health);
            }
        }

        Ok(HealthStatus {
            state: component.state,
            last_check: Utc::now(),
            checks,
        })
    }
}
```

## Dependency Injection

### Context and Configuration

```rust
pub struct ComponentContext {
    /// Component instance ID
    pub instance_id: ComponentInstanceId,
    /// Component name
    pub name: String,
    /// Configuration values
    pub config: ComponentConfig,
    /// Dependency clients
    pub dependencies: DependencyContainer,
    /// Parent context (if nested)
    pub parent: Option<Box<ComponentContext>>,
}

pub struct DependencyContainer {
    dependencies: HashMap<String, Arc<dyn Dependency>>,
}

impl DependencyContainer {
    /// Get dependency by name
    pub fn get<D: Dependency>(&self, name: &str) -> Result<Arc<D>, DependencyError> {
        self.dependencies.get(name)
            .cloned()
            .ok_or(DependencyError::NotFound(name.to_string()))?
            .downcast::<D>()
            .map_err(|_| DependencyError::TypeMismatch)
    }

    /// Get typed client for component
    pub fn component_client(&self, name: &str) -> Result<ComponentClient, DependencyError> {
        self.dependencies.get(name)
            .and_then(|d| d.as_any().downcast_ref::<ComponentClient>())
            .cloned()
            .ok_or_else(|| DependencyError::NotFound(name.to_string()))
    }
}

/// Trait for injectable dependencies
pub trait Dependency: Send + Sync + Any {
    fn as_any(&self) -> &dyn Any;
}

/// Client for calling functions in another component
#[derive(Clone)]
pub struct ComponentClient {
    component: ComponentInstanceId,
    runtime: Arc<dyn Runtime>,
}

impl ComponentClient {
    /// Call a query in the target component
    pub async fn query<Args, Output>(
        &self,
        module: &str,
        function: &str,
        args: Args,
    ) -> Result<Output, CallError>
    where
        Args: Serialize,
        Output: DeserializeOwned,
    {
        let path = format!("{}:{}:{}", self.component, module, function);
        self.runtime.query(&path, args).await
    }

    /// Call a mutation in the target component
    pub async fn mutation<Args, Output>(
        &self,
        module: &str,
        function: &str,
        args: Args,
    ) -> Result<Output, CallError>
    where
        Args: Serialize,
        Output: DeserializeOwned,
    {
        let path = format!("{}:{}:{}", self.component, module, function);
        self.runtime.mutation(&path, args).await
    }
}
```

### Configuration Schema

```rust
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ConfigSchema {
    pub properties: HashMap<String, ConfigProperty>,
    pub required: Vec<String>,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ConfigProperty {
    pub name: String,
    pub property_type: ConfigPropertyType,
    pub description: Option<String>,
    pub default: Option<serde_json::Value>,
    pub secret: bool,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum ConfigPropertyType {
    String { min_length: Option<usize>, max_length: Option<usize> },
    Number { min: Option<f64>, max: Option<f64> },
    Integer { min: Option<i64>, max: Option<i64> },
    Boolean,
    Array { items: Box<ConfigPropertyType> },
    Object { properties: HashMap<String, ConfigProperty> },
    Enum { values: Vec<String> },
}

pub struct ConfigValidator;

impl ConfigValidator {
    pub fn validate(
        schema: &ConfigSchema,
        config: &serde_json::Value,
    ) -> Result<(), ConfigValidationError> {
        // Check required properties
        for required in &schema.required {
            if !config.get(required).is_some() {
                return Err(ConfigValidationError::MissingRequired(required.clone()));
            }
        }

        // Validate each property
        for (name, prop) in &schema.properties {
            if let Some(value) = config.get(name) {
                Self.validate_property(prop, value)?;
            }
        }

        Ok(())
    }
}
```

## Inter-Component Communication

### Direct Function Calls

```rust
/// Cross-component function call
pub async fn call_component_function<Args, Output>(
    from: &ComponentInstanceId,
    to: &str,  // component:module:function
    args: Args,
) -> Result<Output, CallError>
where
    Args: Serialize,
    Output: DeserializeOwned,
{
    // Resolve target
    let resolved = PathResolver::resolve(from, to)?;

    // Check authorization
    Auth::check_cross_component_call(from, &resolved)?;

    // Execute with proper context
    let ctx = create_isolated_context(from, &resolved.component);
    Runtime::call(&resolved, ctx, args).await
}
```

### Event Bus

```rust
/// Component event bus for pub/sub communication
pub struct ComponentEventBus {
    subscriptions: Arc<RwLock<HashMap<String, Vec<EventSubscription>>>>,
}

#[derive(Clone, Debug)]
pub struct EventSubscription {
    pub subscriber: ComponentInstanceId,
    pub filter: EventFilter,
    pub handler: EventHandler,
}

impl ComponentEventBus {
    /// Publish event to all subscribers
    pub async fn publish(&self, event: ComponentEvent) -> Result<(), EventError> {
        let subs = self.subscriptions.read().await;
        let event_type = event.event_type.clone();

        if let Some(subscribers) = subs.get(&event_type) {
            for sub in subscribers {
                if sub.filter.matches(&event) {
                    let handler = sub.handler.clone();
                    let event = event.clone();
                    tokio::spawn(async move {
                        handler.handle(event).await;
                    });
                }
            }
        }

        Ok(())
    }

    /// Subscribe to events
    pub async fn subscribe(
        &self,
        subscriber: ComponentInstanceId,
        event_type: String,
        filter: EventFilter,
        handler: EventHandler,
    ) -> Result<SubscriptionId, EventError> {
        let mut subs = self.subscriptions.write().await;
        let subscription = EventSubscription {
            subscriber,
            filter,
            handler,
        };

        subs.entry(event_type)
            .or_default()
            .push(subscription);

        Ok(SubscriptionId::new())
    }
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ComponentEvent {
    pub event_id: EventId,
    pub event_type: String,
    pub source: ComponentInstanceId,
    pub timestamp: DateTime<Utc>,
    pub payload: serde_json::Value,
    pub metadata: HashMap<String, String>,
}
```

## Component Registry

```rust
pub struct ComponentRegistry {
    instances: RwLock<HashMap<ComponentInstanceId, ComponentInstance>>,
    by_name: RwLock<HashMap<String, ComponentInstanceId>>,
    storage: Arc<dyn RegistryStorage>,
}

impl ComponentRegistry {
    /// Register a new component instance
    pub async fn register(
        &self,
        manifest: ComponentManifest,
        parent: Option<ComponentInstanceId>,
        config: ComponentConfig,
    ) -> Result<ComponentInstanceId, RegistryError> {
        let instance_id = ComponentInstanceId::generate();

        let instance = ComponentInstance {
            instance_id: instance_id.clone(),
            manifest: manifest.clone(),
            parent,
            children: HashMap::new(),
            state: ComponentState::Initializing,
            config,
            context: ComponentContext::new(),
        };

        // Store instance
        self.instances.write().await.insert(instance_id.clone(), instance);
        self.by_name.write().await.insert(manifest.name.clone(), instance_id.clone());

        // Persist to storage
        self.storage.save(&instance).await?;

        Ok(instance_id)
    }

    /// Get instance by ID
    pub async fn get(
        &self,
        id: &ComponentInstanceId,
    ) -> Result<ComponentInstance, RegistryError> {
        self.instances.read().await
            .get(id)
            .cloned()
            .ok_or(RegistryError::InstanceNotFound(id.clone()))
    }

    /// Find by name
    pub async fn find_by_name(
        &self,
        name: &str,
    ) -> Result<ComponentInstance, RegistryError> {
        let id = self.by_name.read().await
            .get(name)
            .cloned()
            .ok_or(RegistryError::NameNotFound(name.to_string()))?;

        self.get(&id).await
    }

    /// Unregister component
    pub async fn unregister(
        &self,
        id: &ComponentInstanceId,
    ) -> Result<(), RegistryError> {
        let instance = self.instances.write().await.remove(id)
            .ok_or(RegistryError::InstanceNotFound(id.clone()))?;

        self.by_name.write().await.remove(&instance.definition.name);
        self.storage.delete(id).await?;

        Ok(())
    }
}
```

## Export Rules and Validation

### Export Validation

```rust
pub struct ExportValidator;

impl ExportValidator {
    /// Validate exports against function registry
    pub fn validate(
        component: &Component,
        function_registry: &FunctionRegistry,
    ) -> Result<(), ExportValidationError> {
        // Check all exported functions exist
        for export in component.exports.queries.iter()
            .chain(&component.exports.mutations)
            .chain(&component.exports.actions)
            .chain(&component.exports.http_actions) {

            let (module, function) = export.path.split_once(':')
                .ok_or(ExportValidationError::InvalidPath(export.path.clone()))?;

            if !function_registry.contains(&component.name, module, function) {
                return Err(ExportValidationError::FunctionNotFound(export.path.clone()));
            }

            // Check visibility is valid for export
            if export.visibility == Visibility::Internal {
                return Err(ExportValidationError::InvalidVisibility {
                    path: export.path.clone(),
                    visibility: export.visibility,
                });
            }
        }

        // Check for duplicate exports
        let mut seen = HashSet::new();
        for export in component.exports.all() {
            let key = (export.path.clone(), export.alias.clone());
            if !seen.insert(key.clone()) {
                return Err(ExportValidationError::DuplicateExport(export.path.clone()));
            }
        }

        // Validate dependency versions
        for dep in &component.dependencies {
            if !semver::VersionReq::parse(&dep.version).is_ok() {
                return Err(ExportValidationError::InvalidVersionConstraint {
                    dependency: dep.name.clone(),
                    constraint: dep.version.clone(),
                });
            }
        }

        Ok(())
    }
}
```

## Resource Limits

```rust
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ComponentLimits {
    /// Max memory per instance
    pub max_memory_mb: Option<usize>,
    /// Max concurrent requests
    pub max_concurrent_requests: Option<usize>,
    /// Max request rate (per second)
    pub max_request_rate: Option<usize>,
    /// CPU quota (shares)
    pub cpu_shares: Option<usize>,
    /// Storage quota (MB)
    pub storage_quota_mb: Option<usize>,
    /// Max child components
    pub max_children: Option<usize>,
}

impl Default for ComponentLimits {
    fn default() -> Self {
        Self {
            max_memory_mb: Some(256),
            max_concurrent_requests: Some(100),
            max_request_rate: Some(1000),
            cpu_shares: Some(1024),
            storage_quota_mb: Some(100),
            max_children: Some(10),
        }
    }
}

pub struct LimitEnforcer {
    limits: ComponentLimits,
    current_memory: AtomicUsize,
    current_requests: AtomicUsize,
    rate_limiter: RateLimiter,
}

impl LimitEnforcer {
    pub fn check_limits(&self) -> Result<(), LimitError> {
        // Check concurrent requests
        if let Some(max) = self.limits.max_concurrent_requests {
            if self.current_requests.load(Ordering::Relaxed) >= max {
                return Err(LimitError::TooManyConcurrentRequests);
            }
        }

        // Check rate limit
        if !self.rate_limiter.allow() {
            return Err(LimitError::RateLimitExceeded);
        }

        Ok(())
    }
}
```

## Manifest (components.json)

```json
{
  "schema_version": "1.0",
  "components": [
    {
      "name": "analytics",
      "version": "1.2.0",
      "description": "Analytics and reporting component",
      "exports": {
        "queries": [
          { "path": "reports:get_daily", "visibility": "public" },
          { "path": "reports:get_weekly", "visibility": "public", "alias": "weekly" }
        ],
        "mutations": [
          { "path": "events:track", "visibility": "public" }
        ],
        "actions": [],
        "http_actions": []
      },
      "dependencies": [
        { "name": "billing", "version": "^1.0.0", "required": true },
        { "name": "notifications", "version": "^0.5.0", "alias": "notify" }
      ],
      "children": [
        {
          "name": "reporting",
          "component": { "name": "reporting-core", "version": "2.1.0" },
          "config": { "cache_ttl": 300 }
        }
      ],
      "config_schema": {
        "properties": {
          "database_url": { "type": "string", "secret": true },
          "cache_ttl": { "type": "integer", "default": 60 }
        },
        "required": ["database_url"]
      },
      "limits": {
        "max_memory_mb": 512,
        "max_concurrent_requests": 200
      },
      "lifecycle": {
        "on_init": "lifecycle:init",
        "on_start": "lifecycle:start",
        "on_stop": "lifecycle:stop",
        "health_check": "lifecycle:health"
      }
    }
  ]
}
```

Schema: [components_schema.json](../12-reference/schemas/components_schema.json)

## Error Types

```rust
#[derive(Debug, thiserror::Error)]
pub enum ComponentError {
    #[error("Component not found: {0}")]
    ComponentNotFound(String),

    #[error("Function not found: {0}")]
    FunctionNotFound(String),

    #[error("Export validation failed: {0}")]
    ExportValidation(String),

    #[error("Lifecycle error: {0}")]
    Lifecycle(#[from] LifecycleError),

    #[error("Dependency not found: {0}")]
    DependencyNotFound(String),

    #[error("Version conflict: {0}")]
    VersionConflict(String),

    #[error("Limit exceeded: {0}")]
    LimitExceeded(String),

    #[error("Invalid configuration: {0}")]
    InvalidConfig(String),

    #[error("Cross-component call failed: {0}")]
    CrossComponentCall(String),
}

#[derive(Debug, thiserror::Error)]
pub enum LifecycleError {
    #[error("Initialization failed: {0}")]
    InitFailed(String),

    #[error("Startup failed: {0}")]
    StartFailed(String),

    #[error("Shutdown failed: {0}")]
    StopFailed(String),

    #[error("Shutdown timeout")]
    ShutdownTimeout,

    #[error("Invalid state transition from {from:?} to {to:?}")]
    InvalidStateTransition { from: ComponentState, to: ComponentState },
}
```

## Best Practices

1. **Minimize cross-component calls** - Use events for loose coupling
2. **Design for failure** - Handle missing dependencies gracefully
3. **Version carefully** - Use semantic versioning for components
4. **Limit nesting** - Keep component hierarchy shallow (max 3-4 levels)
5. **Export sparingly** - Only export functions that need external access
6. **Use configuration** - Externalize environment-specific settings
7. **Implement health checks** - Enable proper monitoring and recovery
8. **Set resource limits** - Prevent one component from starving others
