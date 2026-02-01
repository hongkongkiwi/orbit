# Testing Harness Specification

**Status:** Ready for Implementation
**Priority:** Medium
**Dependencies:** See document content

This document provides comprehensive specifications for testing Orbit backend functions, including unit tests, integration tests, load tests, and simulation testing.

## Overview

The testing infrastructure supports:

1. **Unit Tests** - Fast, deterministic tests for individual functions
2. **Integration Tests** - End-to-end tests with real (or test) infrastructure
3. **Load Tests** - Performance and scalability validation
4. **Simulation Tests** - Deterministic cluster simulations with fault injection
5. **Property Tests** - Generative testing for invariants

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Test Harness Stack                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                        Simulation Layer                              │   │
│  │   - Deterministic cluster simulation                                 │   │
│  │   - Fault injection (network partitions, crashes)                    │   │
│  │   - Time manipulation                                                │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                       Integration Layer                              │   │
│  │   - Full backend with test infrastructure                            │   │
│  │   - Real database (PostgreSQL/SQLite/MySQL/D1)                       │   │
│  │   - HTTP/WebSocket clients                                           │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         Unit Test Layer                              │   │
│  │   - In-memory database                                               │   │
│  │   - Deterministic time/randomness                                    │   │
│  │   - Isolated function execution                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Unit Testing Harness

### Rust/Wasm Function Testing

```rust
// crates/testing/src/lib.rs

/// Test harness for Rust/Wasm UDFs
pub struct FunctionTestHarness {
    /// In-memory SQLite database
    db: SqliteConnection,

    /// Deterministic time provider
    time: DeterministicTime,

    /// Seeded random number generator
    rng: SeededRng,

    /// Schema definition
    schema: Schema,

    /// Function registry
    functions: HashMap<String, Box<dyn TestableFunction>>,
}

impl FunctionTestHarness {
    /// Create a new test harness
    pub fn new() -> Self {
        Self {
            db: SqliteConnection::open_in_memory().unwrap(),
            time: DeterministicTime::new(DateTime::parse_from_rfc3339(
                "2026-01-01T00:00:00Z"
            ).unwrap()),
            rng: SeededRng::new(12345),
            schema: Schema::empty(),
            functions: HashMap::new(),
        }
    }

    /// Load schema from file
    pub fn with_schema(mut self, schema_path: &str) -> Result<Self> {
        let schema_str = std::fs::read_to_string(schema_path)?;
        self.schema = Schema::parse(&schema_str)?;

        // Apply schema to database
        let ddl = SqliteSchemaTranslator::translate(&self.schema)?;
        self.db.execute_batch(&ddl)?;

        Ok(self)
    }

    /// Set deterministic time
    pub fn with_time(mut self, time: &str) -> Result<Self> {
        self.time = DeterministicTime::new(
            DateTime::parse_from_rfc3339(time)?
        );
        Ok(self)
    }

    /// Set RNG seed
    pub fn with_seed(mut self, seed: u64) -> Self {
        self.rng = SeededRng::new(seed);
        self
    }

    /// Load seed data
    pub fn with_seed_data(mut self, data: SeedData) -> Result<Self> {
        for (table, rows) in data.tables {
            for row in rows {
                self.insert_row(&table, row)?;
            }
        }
        Ok(self)
    }

    /// Register a function for testing
    pub fn register_function<F, Args, Result>(
        &mut self,
        name: &str,
        func: F,
    ) where
        F: Fn(TestCtx, Args) -> Result + 'static,
    {
        self.functions.insert(
            name.to_string(),
            Box::new(TestFunctionWrapper::new(func)),
        );
    }

    /// Create a test context
    pub fn ctx(&self) -> TestCtx {
        TestCtx {
            db: TestDb::new(&self.db),
            auth: TestAuth::default(),
            time: self.time.clone(),
            log: TestLogger::new(),
        }
    }

    /// Execute a query function
    pub async fn run_query<Args, Result>(
        &self,
        func: impl Fn(TestCtx, Args) -> Result,
        args: Args,
    ) -> Result<Result> {
        let ctx = self.ctx();
        Ok(func(ctx, args))
    }

    /// Execute a mutation function
    pub async fn run_mutation<Args, Result>(
        &mut self,
        func: impl FnMut(TestCtx, Args) -> Result,
        args: Args,
    ) -> Result<Result> {
        let ctx = self.ctx();

        // Run in transaction
        let tx = self.db.transaction()?;
        let result = func(ctx, args);

        // Always rollback in tests (isolation)
        tx.rollback()?;

        Ok(result)
    }
}

/// Test context passed to functions
pub struct TestCtx {
    pub db: TestDb,
    pub auth: TestAuth,
    pub time: DeterministicTime,
    pub log: TestLogger,
}

impl TestCtx {
    /// Get current deterministic time
    pub fn now(&self) -> DateTime<Utc> {
        self.time.now()
    }

    /// Advance time by duration
    pub fn advance_time(&mut self, duration: Duration) {
        self.time.advance(duration);
    }
}
```

### Test Macros

```rust
// crates/testing-macros/src/lib.rs

/// Annotate test functions
#[proc_macro_attribute]
pub fn orbit_test(args: TokenStream, input: TokenStream) -> TokenStream {
    let args = parse_macro_input!(args as TestArgs);
    let input_fn = parse_macro_input!(input as ItemFn);

    let harness_setup = if let Some(schema) = args.schema {
        quote! {
            let harness = FunctionTestHarness::new()
                .with_schema(#schema)?
                .with_time("2026-01-01T00:00:00Z");
        }
    } else {
        quote! {
            let harness = FunctionTestHarness::new();
        }
    };

    let expanded = quote! {
        #[tokio::test]
        async fn #input_fn_name() -> Result<()> {
            #harness_setup

            // Run the test
            #input_fn_body

            Ok(())
        }
    };

    expanded.into()
}

/// Usage
#[orbit_test(schema = "./schema.db")]
async fn test_create_project() {
    let ctx = harness.ctx();

    let result = create_project(ctx, CreateProjectArgs {
        name: "Test Project".to_string(),
    }).await?;

    assert_eq!(result.name, "Test Project");
}
```

### JavaScript/TypeScript Testing

```typescript
// packages/testing/src/index.ts

export class OrbitTestHarness {
  private db: InMemoryDatabase;
  private time: DeterministicTime;
  private functions: Map<string, Function>;

  constructor() {
    this.db = new InMemoryDatabase();
    this.time = new DeterministicTime("2026-01-01T00:00:00Z");
    this.functions = new Map();
  }

  withSchema(schemaPath: string): this {
    const schema = readFileSync(schemaPath, "utf-8");
    this.db.applySchema(schema);
    return this;
  }

  withTime(time: string): this {
    this.time = new DeterministicTime(time);
    return this;
  }

  withSeedData(data: SeedData): this {
    for (const [table, rows] of Object.entries(data)) {
      for (const row of rows) {
        this.db.insert(table, row);
      }
    }
    return this;
  }

  registerFunction(name: string, fn: Function): this {
    this.functions.set(name, fn);
    return this;
  }

  ctx(): TestCtx {
    return {
      db: this.db,
      auth: new TestAuth(),
      time: this.time,
      log: new TestLogger(),
    };
  }

  async runQuery<Args, Result>(
    fn: (ctx: TestCtx, args: Args) => Promise<Result>,
    args: Args
  ): Promise<Result> {
    const ctx = this.ctx();
    return fn(ctx, args);
  }

  async runMutation<Args, Result>(
    fn: (ctx: TestCtx, args: Args) => Promise<Result>,
    args: Args
  ): Promise<Result> {
    const ctx = this.ctx();

    // Begin transaction
    this.db.beginTransaction();

    try {
      const result = await fn(ctx, args);
      // Always rollback in tests
      this.db.rollback();
      return result;
    } catch (e) {
      this.db.rollback();
      throw e;
    }
  }
}

// Test context interface
interface TestCtx {
  db: DatabaseReader | DatabaseWriter;
  auth: TestAuth;
  time: DeterministicTime;
  log: TestLogger;
}
```

### Snapshot Testing

```rust
// crates/testing/src/snapshot.rs

/// Snapshot testing for function results
pub struct SnapshotTester {
    manifest: SnapshotManifest,
    update: bool,
}

impl SnapshotTester {
    /// Assert value matches stored snapshot
    pub fn assert_snapshot<T: Serialize>(
        &self,
        name: &str,
        value: &T,
    ) -> Result<()> {
        let serialized = serde_json::to_string_pretty(value)?;

        let snapshot_path = format!("tests/snapshots/{}.snap", name);

        if self.update || !Path::new(&snapshot_path).exists() {
            // Create/update snapshot
            std::fs::write(&snapshot_path, &serialized)?;
        } else {
            // Compare with existing
            let expected = std::fs::read_to_string(&snapshot_path)?;
            assert_eq!(
                serialized.trim(),
                expected.trim(),
                "Snapshot mismatch for {}. Run with UPDATE=1 to update.",
                name
            );
        }

        Ok(())
    }
}

/// Macro for easy snapshot testing
#[macro_export]
macro_rules! assert_snapshot {
    ($name:expr, $value:expr) => {{
        let tester = SnapshotTester::new();
        tester.assert_snapshot($name, &$value)?;
    }};
}
```

## Integration Testing Harness

### Full Backend Test Harness

```rust
// crates/testing/src/integration.rs

/// Full backend integration test harness
pub struct IntegrationTestHarness {
    /// Gateway server
    gateway: TestGateway,

    /// Database connection
    db: DatabaseConnection,

    /// Storage service
    storage: Option<TestStorage>,

    /// Search service
    search: Option<TestSearch>,

    /// Vector service
    vector: Option<TestVector>,

    /// Client SDK
    client: TestClient,
}

impl IntegrationTestHarness {
    /// Build a new integration test harness
    pub fn builder() -> IntegrationTestHarnessBuilder {
        IntegrationTestHarnessBuilder::default()
    }

    /// Start the harness
    pub async fn start(&mut self) -> Result<()> {
        // Start all services
        self.gateway.start().await?;

        if let Some(ref mut storage) = self.storage {
            storage.start().await?;
        }

        if let Some(ref mut search) = self.search {
            search.start().await?;
        }

        if let Some(ref mut vector) = self.vector {
            vector.start().await?;
        }

        // Wait for services to be ready
        self.wait_for_ready().await?;

        Ok(())
    }

    /// Stop the harness
    pub async fn stop(&mut self) -> Result<()> {
        self.gateway.stop().await?;

        if let Some(ref mut storage) = self.storage {
            storage.stop().await?;
        }

        if let Some(ref mut search) = self.search {
            search.stop().await?;
        }

        if let Some(ref mut vector) = self.vector {
            vector.stop().await?;
        }

        Ok(())
    }

    /// Get test client
    pub fn client(&self) -> &TestClient {
        &self.client
    }

    /// Execute a raw SQL query against the database
    pub async fn query_db(&self, sql: &str) -> Result<Vec<Row>> {
        self.db.query(sql).await
    }

    /// Seed the database with test data
    pub async fn seed(&self, data: SeedData) -> Result<()> {
        for (table, rows) in data.tables {
            for row in rows {
                self.db.insert(&table, row).await?;
            }
        }
        Ok(())
    }
}

/// Builder for integration test harness
pub struct IntegrationTestHarnessBuilder {
    database_url: Option<String>,
    enable_storage: bool,
    enable_search: bool,
    enable_vector: bool,
    schema_path: Option<String>,
}

impl IntegrationTestHarnessBuilder {
    /// Use PostgreSQL database
    pub fn with_postgres(mut self, url: &str) -> Self {
        self.database_url = Some(url.to_string());
        self
    }

    /// Use SQLite database
    pub fn with_sqlite(mut self, path: &str) -> Self {
        self.database_url = Some(format!("sqlite:{}", path));
        self
    }

    /// Use in-memory SQLite
    pub fn with_in_memory_db(mut self) -> Self {
        self.database_url = Some("sqlite::memory:".to_string());
        self
    }

    /// Enable storage service
    pub fn with_storage(mut self) -> Self {
        self.enable_storage = true;
        self
    }

    /// Enable search service
    pub fn with_search(mut self) -> Self {
        self.enable_search = true;
        self
    }

    /// Enable vector service
    pub fn with_vector(mut self) -> Self {
        self.enable_vector = true;
        self
    }

    /// Load schema
    pub fn with_schema(mut self, path: &str) -> Self {
        self.schema_path = Some(path.to_string());
        self
    }

    /// Build the harness
    pub async fn build(self) -> Result<IntegrationTestHarness> {
        // Implementation
        todo!()
    }
}
```

### Integration Test Example

```rust
#[cfg(test)]
mod integration_tests {
    use super::*;

    async fn setup_harness() -> IntegrationTestHarness {
        IntegrationTestHarness::builder()
            .with_in_memory_db()
            .with_schema("./tests/fixtures/schema.db")
            .with_storage()
            .build()
            .await
            .unwrap()
    }

    #[tokio::test]
    async fn test_create_and_query_project() {
        let mut harness = setup_harness().await;
        harness.start().await.unwrap();

        let client = harness.client();

        // Create project
        let project_id = client
            .mutation("projects:create", json!({
                "name": "Test Project",
                "description": "A test project"
            }))
            .await
            .unwrap();

        // Query project
        let project = client
            .query("projects:get", json!({
                "id": project_id
            }))
            .await
            .unwrap();

        assert_eq!(project["name"], "Test Project");

        harness.stop().await.unwrap();
    }

    #[tokio::test]
    async fn test_subscription_receives_updates() {
        let mut harness = setup_harness().await;
        harness.start().await.unwrap();

        let client = harness.client();

        // Subscribe to projects list
        let subscription = client
            .subscribe("projects:list", json!({ "limit": 10 }))
            .await
            .unwrap();

        // Collect initial value
        let initial = subscription.next().await.unwrap();
        assert_eq!(initial["items"].as_array().unwrap().len(), 0);

        // Create a project
        client
            .mutation("projects:create", json!({ "name": "New Project" }))
            .await
            .unwrap();

        // Wait for subscription update
        let update = timeout(
            Duration::from_secs(5),
            subscription.next()
        ).await.unwrap().unwrap();

        assert_eq!(update["items"].as_array().unwrap().len(), 1);

        harness.stop().await.unwrap();
    }
}
```

## Load Testing Harness

### Load Generator

```rust
// crates/testing/src/load.rs

/// Load testing configuration
pub struct LoadTestConfig {
    /// Duration of the test
    pub duration: Duration,

    /// Number of concurrent users
    pub concurrent_users: usize,

    /// Ramp-up time
    pub ramp_up: Duration,

    /// Target requests per second
    pub target_rps: Option<usize>,

    /// Scenarios to run
    pub scenarios: Vec<LoadScenario>,
}

/// A load test scenario
pub struct LoadScenario {
    pub name: String,
    pub weight: u32,
    pub function: Box<dyn Fn(&TestClient) -> BoxFuture<'static, Result<()>> + Send + Sync>,
}

/// Load test harness
pub struct LoadTestHarness {
    config: LoadTestConfig,
    client_pool: Vec<TestClient>,
    metrics: LoadTestMetrics,
}

impl LoadTestHarness {
    pub async fn run(&mut self) -> LoadTestResults {
        let start_time = Instant::now();
        let mut handles = vec![];

        // Spawn user tasks
        for user_id in 0..self.config.concurrent_users {
            let handle = tokio::spawn(async move {
                self.run_user(user_id).await
            });
            handles.push(handle);

            // Ramp-up delay
            if self.config.ramp_up > Duration::from_secs(0) {
                let delay = self.config.ramp_up / self.config.concurrent_users as u32;
                tokio::time::sleep(delay).await;
            }
        }

        // Wait for all users to complete
        for handle in handles {
            let _ = handle.await;
        }

        LoadTestResults {
            duration: start_time.elapsed(),
            metrics: self.metrics.clone(),
        }
    }

    async fn run_user(&self, user_id: usize) {
        let client = &self.client_pool[user_id % self.client_pool.len()];
        let start_time = Instant::now();

        while start_time.elapsed() < self.config.duration {
            // Pick a scenario based on weights
            let scenario = self.pick_scenario();

            let req_start = Instant::now();
            match (scenario.function)(client).await {
                Ok(_) => {
                    self.metrics.record_success(
                        &scenario.name,
                        req_start.elapsed()
                    );
                }
                Err(e) => {
                    self.metrics.record_failure(
                        &scenario.name,
                        req_start.elapsed(),
                        e.to_string()
                    );
                }
            }

            // Small delay between requests
            tokio::time::sleep(Duration::from_millis(10)).await;
        }
    }

    fn pick_scenario(&self) -> &LoadScenario {
        let total_weight: u32 = self.config.scenarios.iter().map(|s| s.weight).sum();
        let random = random::<u32>() % total_weight;

        let mut cumulative = 0;
        for scenario in &self.config.scenarios {
            cumulative += scenario.weight;
            if random < cumulative {
                return scenario;
            }
        }

        &self.config.scenarios[0]
    }
}

/// Load test results
pub struct LoadTestResults {
    pub duration: Duration,
    pub metrics: LoadTestMetrics,
}

impl LoadTestResults {
    /// Generate HTML report
    pub fn generate_report(&self) -> String {
        // Generate HTML report with charts
        todo!()
    }

    /// Assert performance requirements
    pub fn assert_requirements(&self, requirements: &PerformanceRequirements) {
        for (scenario, req) in &requirements.scenarios {
            let stats = self.metrics.get_scenario_stats(scenario);

            assert!(
                stats.p99_latency <= req.max_p99_latency,
                "P99 latency for {} exceeded: {}ms > {}ms",
                scenario,
                stats.p99_latency.as_millis(),
                req.max_p99_latency.as_millis()
            );

            assert!(
                stats.error_rate <= req.max_error_rate,
                "Error rate for {} exceeded: {}% > {}%",
                scenario,
                stats.error_rate * 100.0,
                req.max_error_rate * 100.0
            );
        }
    }
}
```

### Load Test Example

```rust
#[tokio::test]
async fn test_projects_api_load() {
    let harness = IntegrationTestHarness::builder()
        .with_postgres("postgresql://localhost:5432/test")
        .build()
        .await
        .unwrap();

    // Seed with test data
    harness.seed(json!({
        "users": vec![
            json!({ "id": "user1", "name": "User 1" }),
            json!({ "id": "user2", "name": "User 2" }),
        ],
        "projects": (0..100).map(|i| {
            json!({
                "id": format!("project{}", i),
                "name": format!("Project {}", i),
                "owner_id": if i % 2 == 0 { "user1" } else { "user2" }
            })
        }).collect::<Vec<_>>()
    })).await.unwrap();

    let mut load_test = LoadTestHarness::new(
        LoadTestConfig {
            duration: Duration::from_secs(60),
            concurrent_users: 100,
            ramp_up: Duration::from_secs(10),
            target_rps: Some(1000),
            scenarios: vec![
                LoadScenario {
                    name: "list_projects".to_string(),
                    weight: 70,
                    function: Box::new(|client| {
                        Box::pin(async move {
                            client.query("projects:list", json!({ "limit": 20 })).await?;
                            Ok(())
                        })
                    }),
                },
                LoadScenario {
                    name: "create_project".to_string(),
                    weight: 20,
                    function: Box::new(|client| {
                        Box::pin(async move {
                            client.mutation("projects:create", json!({
                                "name": format!("Project {}", random::<u32>())
                            })).await?;
                            Ok(())
                        })
                    }),
                },
                LoadScenario {
                    name: "search_projects".to_string(),
                    weight: 10,
                    function: Box::new(|client| {
                        Box::pin(async move {
                            client.query("projects:search", json!({
                                "query": "test"
                            })).await?;
                            Ok(())
                        })
                    }),
                },
            ],
        },
        vec![harness.client().clone()],
    );

    let results = load_test.run().await;

    results.assert_requirements(&PerformanceRequirements {
        scenarios: hashmap! {
            "list_projects".to_string() => ScenarioRequirements {
                max_p99_latency: Duration::from_millis(100),
                max_error_rate: 0.001,
            },
            "create_project".to_string() => ScenarioRequirements {
                max_p99_latency: Duration::from_millis(200),
                max_error_rate: 0.001,
            }
        }
    });
}
```

## Simulation Testing

### Deterministic Simulation

```rust
// crates/testing/src/simulation.rs

/// Deterministic simulation for testing distributed behavior
pub struct ClusterSimulation {
    /// Virtual time controller
    time: VirtualTime,

    /// Network simulator
    network: SimulatedNetwork,

    /// Storage simulator
    storage: SimulatedStorage,

    /// Node simulators
    nodes: HashMap<NodeId, SimulatedNode>,

    /// Event log for replay
    event_log: Vec<SimulatedEvent>,

    /// RNG for deterministic randomness
    rng: SeededRng,
}

impl ClusterSimulation {
    pub fn new(seed: u64) -> Self {
        Self {
            time: VirtualTime::new(),
            network: SimulatedNetwork::new(),
            storage: SimulatedStorage::new(),
            nodes: HashMap::new(),
            event_log: vec![],
            rng: SeededRng::new(seed),
        }
    }

    /// Add a node to the simulation
    pub fn add_node(&mut self, node_id: NodeId, config: NodeConfig) {
        let node = SimulatedNode::new(
            node_id.clone(),
            config,
            self.network.clone(),
            self.storage.clone(),
        );
        self.nodes.insert(node_id, node);
    }

    /// Simulate a network partition
    pub fn partition_network(&mut self, partition_a: Vec<NodeId>, partition_b: Vec<NodeId>) {
        self.network.create_partition(partition_a, partition_b);
        self.event_log.push(SimulatedEvent::NetworkPartition {
            time: self.time.now(),
            partition_a,
            partition_b,
        });
    }

    /// Heal a network partition
    pub fn heal_network(&mut self) {
        self.network.heal_partitions();
        self.event_log.push(SimulatedEvent::NetworkHeal {
            time: self.time.now(),
        });
    }

    /// Crash a node
    pub fn crash_node(&mut self, node_id: NodeId) {
        if let Some(node) = self.nodes.get_mut(&node_id) {
            node.crash();
            self.event_log.push(SimulatedEvent::NodeCrash {
                time: self.time.now(),
                node_id,
            });
        }
    }

    /// Restart a node
    pub fn restart_node(&mut self, node_id: NodeId) {
        if let Some(node) = self.nodes.get_mut(&node_id) {
            node.restart();
            self.event_log.push(SimulatedEvent::NodeRestart {
                time: self.time.now(),
                node_id,
            });
        }
    }

    /// Advance simulation time
    pub fn advance_time(&mut self, duration: Duration) {
        self.time.advance(duration);

        // Process all events up to this time
        while let Some(event) = self.next_event() {
            self.process_event(event);
        }
    }

    /// Run the simulation for a scenario
    pub fn run_scenario(&mut self, scenario: Box<dyn SimulationScenario>) {
        scenario.run(self);
    }

    /// Verify invariants
    pub fn verify_invariants(&self, invariants: &[Box<dyn Invariant>]) -> Result<()> {
        for invariant in invariants {
            if let Err(e) = invariant.check(self) {
                return Err(format!("Invariant violated: {}", e).into());
            }
        }
        Ok(())
    }
}

/// Simulated network with configurable latency and partitions
pub struct SimulatedNetwork {
    latency: Duration,
    packet_loss_rate: f64,
    partitions: Vec<(Vec<NodeId>, Vec<NodeId>)>,
}

impl SimulatedNetwork {
    pub fn send_message(&self, from: NodeId, to: NodeId, message: Message) -> Result<()> {
        // Check if nodes are partitioned
        for (a, b) in &self.partitions {
            let in_a = a.contains(&from) && a.contains(&to);
            let in_b = b.contains(&from) && b.contains(&to);

            if !in_a && !in_b {
                return Err("Network partition".into());
            }
        }

        // Simulate packet loss
        if random::<f64>() < self.packet_loss_rate {
            return Ok(()); // Message dropped
        }

        // Deliver message after latency
        // ...

        Ok(())
    }
}
```

### Simulation Scenario Example

```rust
/// Scenario: Test subscription consistency during node failover
pub struct SubscriptionFailoverScenario;

impl SimulationScenario for SubscriptionFailoverScenario {
    fn run(&self, sim: &mut ClusterSimulation) {
        // Setup: 3 gateway nodes, 1 primary DB, 2 replicas
        sim.add_node("gateway-1".into(), NodeConfig::gateway());
        sim.add_node("gateway-2".into(), NodeConfig::gateway());
        sim.add_node("gateway-3".into(), NodeConfig::gateway());
        sim.add_node("db-primary".into(), NodeConfig::database_primary());
        sim.add_node("db-replica-1".into(), NodeConfig::database_replica());
        sim.add_node("db-replica-2".into(), NodeConfig::database_replica());

        // Client connects to gateway-1 and subscribes
        let client = sim.connect_client("gateway-1".into());
        let subscription = client.subscribe("projects:list", json!({"limit": 10}));

        // Verify initial subscription works
        sim.advance_time(Duration::from_secs(1));
        assert!(subscription.received_initial_value());

        // Client makes a mutation
        client.mutation("projects:create", json!({"name": "Project 1"}));
        sim.advance_time(Duration::from_millis(100));

        // Verify subscription receives update
        assert!(subscription.received_update());

        // Kill gateway-1
        sim.crash_node("gateway-1".into());
        sim.advance_time(Duration::from_millis(500));

        // Client reconnects to gateway-2
        let client = sim.connect_client("gateway-2".into());
        let subscription = client.resubscribe(subscription.id());

        sim.advance_time(Duration::from_secs(1));

        // Verify subscription is still consistent
        assert!(subscription.is_consistent());

        // Verify all invariants
        sim.verify_invariants(&[
            Box::new(NoDroppedUpdatesInvariant),
            Box::new(EventualConsistencyInvariant),
            Box::new(OrderingInvariant),
        ]).unwrap();
    }
}

#[test]
fn test_subscription_failover() {
    let mut sim = ClusterSimulation::new(12345);
    sim.run_scenario(Box::new(SubscriptionFailoverScenario));
}
```

## Property-Based Testing

### Generators

```rust
// crates/testing/src/property.rs

use proptest::prelude::*;

/// Generators for test data
pub mod generators {
    use super::*;

    /// Generate a valid project name
    pub fn project_name() -> impl Strategy<Value = String> {
        "[a-zA-Z0-9_ ]{1,100}"
    }

    /// Generate a valid user ID
    pub fn user_id() -> impl Strategy<Value = String> {
        "user_[0-9]{1,10}"
    }

    /// Generate a project document
    pub fn project() -> impl Strategy<Value = Project> {
        (project_name(), user_id(), any::<bool>()).prop_map(
            |(name, owner_id, is_public)| Project {
                id: format!("proj_{}", random::<u32>()),
                name,
                owner_id,
                is_public,
                created_at: Utc::now(),
            }
        )
    }

    /// Generate a list of projects
    pub fn project_list(max_size: usize) -> impl Strategy<Value = Vec<Project>> {
        prop::collection::vec(project(), 0..max_size)
    }
}

/// Property test for query invariants
proptest! {
    #[test]
    fn prop_filter_by_owner_returns_only_owned_projects(
        projects in generators::project_list(100),
        owner_id in generators::user_id()
    ) {
        let harness = FunctionTestHarness::new()
            .with_schema("./schema.db")
            .unwrap();

        // Insert all projects
        for project in &projects {
            harness.insert("projects", project).unwrap();
        }

        // Query by owner
        let ctx = harness.ctx();
        let results = list_projects_by_owner(ctx, ListByOwnerArgs {
            owner_id: owner_id.clone(),
        }).unwrap();

        // Invariant: All returned projects are owned by the specified owner
        for project in &results {
            prop_assert_eq!(project.owner_id, owner_id);
        }

        // Invariant: All projects owned by owner are returned
        let expected_count = projects.iter()
            .filter(|p| p.owner_id == owner_id)
            .count();
        prop_assert_eq!(results.len(), expected_count);
    }
}
```

## Test Fixtures

### Fixture System

```rust
// crates/testing/src/fixtures.rs

/// Test fixture for common test setups
pub struct TestFixtures;

impl TestFixtures {
    /// Load fixtures from directory
    pub fn load_from_dir(path: &str) -> Result<FixtureSet> {
        let mut fixtures = FixtureSet::new();

        for entry in std::fs::read_dir(path)? {
            let entry = entry?;
            let path = entry.path();

            if path.extension() == Some("json".as_ref()) {
                let content = std::fs::read_to_string(&path)?;
                let fixture: Fixture = serde_json::from_str(&content)?;
                fixtures.add(fixture);
            }
        }

        Ok(fixtures)
    }

    /// Create a standard test user
    pub fn standard_user() -> User {
        User {
            id: "user_standard".to_string(),
            email: "test@example.com".to_string(),
            name: "Test User".to_string(),
            created_at: Utc::now(),
        }
    }

    /// Create a standard test project
    pub fn standard_project() -> Project {
        Project {
            id: "proj_standard".to_string(),
            name: "Standard Test Project".to_string(),
            owner_id: "user_standard".to_string(),
            description: "A project for testing".to_string(),
            status: "active".to_string(),
            created_at: Utc::now(),
        }
    }
}

/// YAML/JSON fixture format
#[derive(Serialize, Deserialize)]
pub struct Fixture {
    pub name: String,
    pub tables: HashMap<String, Vec<serde_json::Value>>,
}
```

### Fixture File Example

```yaml
# tests/fixtures/standard-project.yaml
name: standard-project
tables:
  users:
    - id: user-1
      email: alice@example.com
      name: Alice
      created_at: "2026-01-01T00:00:00Z"
    - id: user-2
      email: bob@example.com
      name: Bob
      created_at: "2026-01-01T00:00:00Z"

  projects:
    - id: project-1
      name: "Alpha Project"
      owner_id: user-1
      status: active
      created_at: "2026-01-01T00:00:00Z"
    - id: project-2
      name: "Beta Project"
      owner_id: user-1
      status: archived
      created_at: "2026-01-02T00:00:00Z"
    - id: project-3
      name: "Gamma Project"
      owner_id: user-2
      status: active
      created_at: "2026-01-03T00:00:00Z"
```

## CI/CD Integration

### Test Runner Configuration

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
      - name: Run unit tests
        run: cargo test --lib
      - name: Run doc tests
        run: cargo test --doc

  integration-tests:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v3
      - name: Run integration tests
        run: cargo test --test integration
        env:
          DATABASE_URL: postgres://postgres:postgres@localhost:5432/test

  load-tests:
    runs-on: ubuntu-latest
    if: github.event_name == 'schedule'  # Run nightly
    steps:
      - uses: actions/checkout@v3
      - name: Run load tests
        run: cargo test --test load -- --nocapture
      - name: Upload load test report
        uses: actions/upload-artifact@v3
        with:
          name: load-test-report
          path: load-test-report.html
```

## Best Practices

### Test Organization

```
tests/
├── unit/              # Unit tests (fast, isolated)
│   ├── projects.rs
│   └── users.rs
├── integration/       # Integration tests (slower, full stack)
│   ├── api.rs
│   ├── subscriptions.rs
│   └── storage.rs
├── load/              # Load tests
│   ├── read_heavy.rs
│   └── write_heavy.rs
├── simulation/        # Simulation tests
│   └── failover.rs
├── fixtures/          # Test data
│   ├── schema.db
│   └── standard-project.yaml
└── snapshots/         # Snapshot files
    └── *.snap
```

### Test Naming Conventions

```rust
// Unit test naming: test_<function>_<scenario>_<expected_result>
#[test]
fn test_create_project_with_valid_name_succeeds() {}

#[test]
fn test_create_project_with_empty_name_fails() {}

// Integration test naming: test_<feature>_<scenario>
#[tokio::test]
async fn test_subscription_receives_mutation_updates() {}

#[tokio::test]
async fn test_query_caching_returns_stale_while_revalidate() {}
```

### Test Isolation

```rust
// Each test should be independent
#[tokio::test]
async fn test_isolated() {
    // Use unique identifiers
    let test_id = uuid::Uuid::new_v4();
    let project_name = format!("test-project-{}", test_id);

    // Clean up at the end (or use drop guards)
    let _cleanup = TestCleanup::new(|| async move {
        delete_test_project(&project_name).await;
    });

    // Test code...
}
```
