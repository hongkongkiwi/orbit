# Query Planner and Optimizer Specification

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** Storage backend abstraction, schema system

This document specifies the query planner, optimizer, and execution engine for Icing database queries.

## Overview

The query planner transforms high-level query operations into efficient execution plans. It handles index selection, join ordering, and resource allocation to ensure predictable query performance.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Query Planning Pipeline                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Query AST ──▶ Analyzer ──▶ Planner ──▶ Optimizer ──▶ Executor              │
│      │             │           │           │           │                     │
│      ▼             ▼           ▼           ▼           ▼                     │
│   Table::filter  Validation  Logical     Cost-based   Row iterator           │
│   .order_by      Type check  plan        optimization  / stream              │
│   .collect()     Constraints Index sel   Join reorder                       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Query Plan Structure

### Logical Plan

```rust
/// Logical query plan node
#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum LogicalPlan {
    /// Full table scan
    Scan {
        table: String,
        projection: Vec<String>,
    },
    /// Index scan with optional range
    IndexScan {
        table: String,
        index: String,
        range: Option<IndexRange>,
        projection: Vec<String>,
    },
    /// Filter rows by predicate
    Filter {
        input: Box<LogicalPlan>,
        predicate: Predicate,
    },
    /// Project columns
    Project {
        input: Box<LogicalPlan>,
        columns: Vec<String>,
    },
    /// Sort results
    Sort {
        input: Box<LogicalPlan>,
        key: Vec<SortKey>,
    },
    /// Limit results
    Limit {
        input: Box<LogicalPlan>,
        limit: usize,
        offset: usize,
    },
    /// Join two inputs
    Join {
        join_type: JoinType,
        left: Box<LogicalPlan>,
        right: Box<LogicalPlan>,
        condition: JoinCondition,
    },
    /// Aggregate results
    Aggregate {
        input: Box<LogicalPlan>,
        group_by: Vec<String>,
        aggregates: Vec<AggregateExpr>,
    },
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum JoinType {
    Inner,
    Left,
    Right,
    Full,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct SortKey {
    pub column: String,
    pub direction: SortDirection,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum SortDirection {
    Asc,
    Desc,
}
```

### Physical Plan

```rust
/// Physical query plan node
#[derive(Clone, Debug)]
pub enum PhysicalPlan {
    /// Sequential scan
    SeqScan {
        table: TableId,
        projection: Vec<ColumnId>,
    },
    /// Index scan
    IndexScan {
        table: TableId,
        index: IndexId,
        range: IndexRange,
        projection: Vec<ColumnId>,
    },
    /// Index-only scan (covering index)
    IndexOnlyScan {
        index: IndexId,
        range: IndexRange,
    },
    /// Bitmap index scan (for multiple ranges)
    BitmapIndexScan {
        table: TableId,
        index: IndexId,
        ranges: Vec<IndexRange>,
    },
    /// Filter rows
    Filter {
        input: Box<PhysicalPlan>,
        predicate: PhysicalPredicate,
    },
    /// Sort with algorithm selection
    Sort {
        input: Box<PhysicalPlan>,
        key: Vec<SortKey>,
        algorithm: SortAlgorithm,
    },
    /// Limit with early termination
    Limit {
        input: Box<PhysicalPlan>,
        limit: usize,
        offset: usize,
    },
    /// Join with algorithm selection
    Join {
        join_type: JoinType,
        algorithm: JoinAlgorithm,
        left: Box<PhysicalPlan>,
        right: Box<PhysicalPlan>,
        condition: PhysicalJoinCondition,
    },
    /// Hash aggregate
    HashAggregate {
        input: Box<PhysicalPlan>,
        group_by: Vec<ColumnId>,
        aggregates: Vec<PhysicalAggregate>,
    },
    /// Streaming aggregate
    StreamAggregate {
        input: Box<PhysicalPlan>,
        group_by: Vec<ColumnId>,
        aggregates: Vec<PhysicalAggregate>,
    },
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum SortAlgorithm {
    /// In-memory quicksort
    QuickSort,
    /// External merge sort (for large datasets)
    ExternalMerge,
    /// Use pre-sorted index
    IndexOrder,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum JoinAlgorithm {
    /// Nested loop join
    NestedLoop,
    /// Hash join (build hash table on smaller input)
    Hash,
    /// Merge join (requires sorted inputs)
    Merge,
    /// Index nested loop (use index on inner table)
    IndexNestedLoop,
}
```

## Index Selection

### Index Types

```rust
#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum IndexType {
    /// B-tree index (default, supports range queries)
    BTree,
    /// Hash index (equality only)
    Hash,
    /// Full-text search index
    FullText,
    /// Vector index (HNSW, IVFFlat, etc)
    Vector { metric: VectorMetric },
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum VectorMetric {
    Cosine,
    Euclidean,
    DotProduct,
}
```

### Index Selection Strategy

```rust
pub struct IndexSelector {
    catalog: Arc<dyn Catalog>,
    statistics: Arc<dyn Statistics>,
}

impl IndexSelector {
    /// Select best index for a query
    pub fn select_index(
        &self,
        table: &TableId,
        predicates: &[Predicate],
        order_by: Option<&[SortKey]>,
    ) -> Result<Option<IndexSelection>, Error> {
        let available_indexes = self.catalog.get_indexes(table)?;

        let candidates: Vec<IndexCandidate> = available_indexes
            .iter()
            .filter_map(|idx| self.evaluate_index(idx, predicates, order_by))
            .collect();

        // Select index with lowest estimated cost
        candidates
            .into_iter()
            .min_by_key(|c| c.estimated_cost)
            .map(|c| c.selection)
    }

    fn evaluate_index(
        &self,
        index: &Index,
        predicates: &[Predicate],
        order_by: Option<&[SortKey]>,
    ) -> Option<IndexCandidate> {
        // Check if index can satisfy predicates
        let applicability = self.check_applicability(index, predicates)?;

        // Check if index provides ordering
        let provides_order = order_by
            .map(|ob| self.check_ordering(index, ob))
            .unwrap_or(false);

        // Estimate selectivity and cost
        let selectivity = self.estimate_selectivity(index, &applicability.matching_preds);
        let cost = self.estimate_index_cost(index, selectivity, provides_order);

        Some(IndexCandidate {
            selection: IndexSelection {
                index_id: index.id.clone(),
                range: applicability.range,
                covers_query: applicability.covers_query,
            },
            estimated_cost: cost,
        })
    }
}

pub struct IndexCandidate {
    selection: IndexSelection,
    estimated_cost: Cost,
}
```

### Index Applicability

```rust
pub struct IndexApplicability {
    /// Predicates that match index prefix
    matching_preds: Vec<Predicate>,
    /// Range bounds for index scan
    range: Option<IndexRange>,
    /// Whether index covers all needed columns
    covers_query: bool,
}

impl IndexSelector {
    fn check_applicability(
        &self,
        index: &Index,
        predicates: &[Predicate],
    ) -> Option<IndexApplicability> {
        let mut matching = Vec::new();
        let mut remaining_preds = predicates.to_vec();

        // Match predicates against index columns (left-to-right)
        for idx_col in &index.columns {
            let matched = remaining_preds
                .iter()
                .position(|p| p.column == idx_col.name)
                .map(|pos| remaining_preds.remove(pos))?;

            matching.push(matched);

            // Stop at first range predicate (can't use subsequent columns)
            if matched.op.is_range() {
                break;
            }
        }

        // Build range from matching predicates
        let range = self.build_range(&matching);

        // Check covering index
        let covers_query = remaining_preds.is_empty();

        Some(IndexApplicability {
            matching_preds: matching,
            range,
            covers_query,
        })
    }
}
```

## Join Planning

### Join Algorithm Selection

```rust
pub struct JoinPlanner {
    statistics: Arc<dyn Statistics>,
    config: PlannerConfig,
}

impl JoinPlanner {
    /// Select join algorithm based on input characteristics
    pub fn select_join_algorithm(
        &self,
        left: &LogicalPlan,
        right: &LogicalPlan,
        condition: &JoinCondition,
    ) -> JoinAlgorithm {
        let left_size = self.estimate_size(left);
        let right_size = self.estimate_size(right);

        // Index nested loop if right side has matching index
        if self.has_index_for_join(right, condition) {
            return JoinAlgorithm::IndexNestedLoop;
        }

        // Hash join if equality condition and one side is small enough
        if condition.is_equality() && min(left_size, right_size) < self.config.hash_join_threshold
        {
            return JoinAlgorithm::Hash;
        }

        // Merge join if both sides are sorted on join key
        if self.is_sorted_on(left, condition.left_key())
            && self.is_sorted_on(right, condition.right_key())
        {
            return JoinAlgorithm::Merge;
        }

        // Default to nested loop
        JoinAlgorithm::NestedLoop
    }
}
```

### Join Ordering (Dynamic Programming)

```rust
impl JoinPlanner {
    /// Find optimal join order using dynamic programming
    pub fn optimize_join_order(
        &self,
        relations: Vec<LogicalPlan>,
        join_graph: &JoinGraph,
    ) -> Result<LogicalPlan, Error> {
        let n = relations.len();

        // Base case: single relation
        if n == 1 {
            return Ok(relations.into_iter().next().unwrap());
        }

        // DP table: best plan for each subset of relations
        let mut dp: HashMap<RelationSet, JoinPlanState> = HashMap::new();

        // Initialize with single relations
        for (i, rel) in relations.iter().enumerate() {
            let set = RelationSet::singleton(i);
            let cost = self.estimate_cost(rel);
            dp.insert(
                set,
                JoinPlanState {
                    plan: rel.clone(),
                    cost,
                    cardinality: self.estimate_cardinality(rel),
                },
            );
        }

        // Build up solutions for larger sets
        for size in 2..=n {
            for subset in RelationSet::of_size(n, size) {
                let mut best_plan: Option<JoinPlanState> = None;

                // Try all ways to split the subset
                for left_set in subset.splits() {
                    let right_set = subset.difference(&left_set);

                    let left_plan = dp.get(&left_set).unwrap();
                    let right_plan = dp.get(&right_set).unwrap();

                    // Check if these subsets can be joined
                    if let Some(condition) = join_graph.get_condition(&left_set, &right_set) {
                        let join_plan = self.create_join_plan(
                            left_plan,
                            right_plan,
                            condition,
                        );

                        if best_plan.as_ref().map(|b| b.cost > join_plan.cost).unwrap_or(true) {
                            best_plan = Some(join_plan);
                        }
                    }
                }

                if let Some(plan) = best_plan {
                    dp.insert(subset, plan);
                }
            }
        }

        // Return best plan for all relations
        dp.remove(&RelationSet::all(n))
            .map(|s| s.plan)
            .ok_or(Error::NoValidJoinOrder)
    }
}
```

## Cost Model

### Cost Components

```rust
/// Cost estimate for a plan
#[derive(Clone, Copy, Debug, Default, PartialEq, PartialOrd)]
pub struct Cost {
    /// I/O cost (disk reads)
    pub io_cost: f64,
    /// CPU cost (comparisons, hashing, etc)
    pub cpu_cost: f64,
    /// Memory usage (bytes)
    pub memory: usize,
    /// Network cost (for distributed)
    pub network_cost: f64,
}

impl Cost {
    pub fn total(&self) -> f64 {
        self.io_cost + self.cpu_cost + self.network_cost
    }
}

impl std::ops::Add for Cost {
    type Output = Self;
    fn add(self, other: Self) -> Self {
        Cost {
            io_cost: self.io_cost + other.io_cost,
            cpu_cost: self.cpu_cost + other.cpu_cost,
            memory: self.memory.max(other.memory),
            network_cost: self.network_cost + other.network_cost,
        }
    }
}
```

### Cost Estimation

```rust
pub struct CostEstimator {
    statistics: Arc<dyn Statistics>,
    config: PlannerConfig,
}

impl CostEstimator {
    /// Estimate cost of physical plan
    pub fn estimate(&self, plan: &PhysicalPlan) -> Cost {
        match plan {
            PhysicalPlan::SeqScan { table, .. } => {
                let pages = self.statistics.get_table_pages(table);
                Cost {
                    io_cost: pages as f64 * self.config.seq_page_cost,
                    cpu_cost: 0.0,
                    memory: 0,
                    network_cost: 0.0,
                }
            }

            PhysicalPlan::IndexScan { index, range, .. } => {
                let selectivity = self.estimate_range_selectivity(index, range);
                let index_pages = self.statistics.get_index_pages(index);
                let table_pages =
                    (self.statistics.get_table_pages(&index.table) as f64 * selectivity) as usize;

                Cost {
                    io_cost: (index_pages as f64 * self.config.random_page_cost)
                        + (table_pages as f64 * self.config.seq_page_cost),
                    cpu_cost: 0.0,
                    memory: 0,
                    network_cost: 0.0,
                }
            }

            PhysicalPlan::Filter { input, predicate } => {
                let input_cost = self.estimate(input);
                let selectivity = self.estimate_predicate_selectivity(predicate);
                let input_rows = self.estimate_cardinality(input);

                Cost {
                    io_cost: 0.0,
                    cpu_cost: input_rows as f64 * self.config.cpu_tuple_cost * selectivity,
                    memory: input_cost.memory,
                    network_cost: 0.0,
                } + input_cost
            }

            PhysicalPlan::Join {
                algorithm,
                left,
                right,
                ..
            } => {
                let left_cost = self.estimate(left);
                let right_cost = self.estimate(right);
                let left_rows = self.estimate_cardinality(left);
                let right_rows = self.estimate_cardinality(right);

                let join_cost = match algorithm {
                    JoinAlgorithm::NestedLoop => Cost {
                        io_cost: 0.0,
                        cpu_cost: left_rows as f64 * right_rows as f64 * self.config.cpu_tuple_cost,
                        memory: right_cost.memory,
                        network_cost: 0.0,
                    },

                    JoinAlgorithm::Hash => Cost {
                        io_cost: 0.0,
                        cpu_cost: (left_rows + right_rows) as f64
                            * self.config.cpu_tuple_cost
                            * self.config.hash_cost_factor,
                        memory: right_cost.memory * 2, // Hash table overhead
                        network_cost: 0.0,
                    },

                    JoinAlgorithm::Merge => Cost {
                        io_cost: 0.0,
                        cpu_cost: (left_rows + right_rows) as f64
                            * self.config.cpu_tuple_cost
                            * self.config.merge_cost_factor,
                        memory: left_cost.memory.max(right_cost.memory),
                        network_cost: 0.0,
                    },

                    JoinAlgorithm::IndexNestedLoop => Cost {
                        io_cost: left_rows as f64 * self.config.random_page_cost,
                        cpu_cost: left_rows as f64 * self.config.cpu_tuple_cost,
                        memory: right_cost.memory,
                        network_cost: 0.0,
                    },
                };

                left_cost + right_cost + join_cost
            }

            PhysicalPlan::Sort { input, algorithm, .. } => {
                let input_cost = self.estimate(input);
                let input_rows = self.estimate_cardinality(input);
                let input_width = self.estimate_width(input);

                let sort_cost = match algorithm {
                    SortAlgorithm::QuickSort => Cost {
                        io_cost: 0.0,
                        cpu_cost: input_rows as f64
                            * input_rows.log2()
                            * self.config.cpu_tuple_cost,
                        memory: input_rows * input_width,
                        network_cost: 0.0,
                    },

                    SortAlgorithm::ExternalMerge => {
                        let runs = (input_rows * input_width) / self.config.work_mem;
                        Cost {
                            io_cost: runs as f64 * 2.0 * self.config.seq_page_cost,
                            cpu_cost: input_rows as f64
                                * input_rows.log2()
                                * self.config.cpu_tuple_cost,
                            memory: self.config.work_mem,
                            network_cost: 0.0,
                        }
                    }

                    SortAlgorithm::IndexOrder => Cost::default(), // Already sorted
                };

                input_cost + sort_cost
            }

            _ => Cost::default(), // Other operators
        }
    }
}
```

## Statistics

### Table Statistics

```rust
pub struct TableStatistics {
    pub table: TableId,
    pub row_count: u64,
    pub page_count: u64,
    pub avg_row_width: usize,
    pub column_stats: HashMap<ColumnId, ColumnStatistics>,
    pub last_analyzed: DateTime<Utc>,
}

pub struct ColumnStatistics {
    pub null_fraction: f64,
    pub distinct_values: u64,
    pub most_common_values: Vec<(Value, f64)>, // value, frequency
    pub histogram: Option<Histogram>,
    pub min_value: Option<Value>,
    pub max_value: Option<Value>,
}

pub struct Histogram {
    pub buckets: Vec<Bucket>,
    pub bucket_count: usize,
}

pub struct Bucket {
    pub lower_bound: Value,
    pub upper_bound: Value,
    pub count: u64,
}
```

### Statistics Collection

```rust
#[async_trait]
pub trait StatisticsCollector: Send + Sync {
    /// Analyze table and update statistics
    async fn analyze_table(&self, table: &TableId) -> Result<TableStatistics, Error>;

    /// Update statistics after significant changes
    async fn update_statistics(&self, table: &TableId) -> Result<(), Error>;

    /// Get current statistics for table
    fn get_statistics(&self, table: &TableId) -> Option<TableStatistics>;
}

pub struct PostgresStatisticsCollector {
    pool: PgPool,
}

#[async_trait]
impl StatisticsCollector for PostgresStatisticsCollector {
    async fn analyze_table(&self, table: &TableId) -> Result<TableStatistics, Error> {
        // Run ANALYZE
        sqlx::query(&format!("ANALYZE {}", table))
            .execute(&self.pool)
            .await?;

        // Fetch statistics from pg_stats
        let stats = self.fetch_pg_stats(table).await?;

        Ok(stats)
    }
}
```

## Query Plan Cache

```rust
pub struct QueryPlanCache {
    cache: Arc<RwLock<HashMap<QueryCacheKey, CachedPlan>>>,
    max_size: usize,
    ttl: Duration,
}

#[derive(Clone, Debug, Hash, Eq, PartialEq)]
pub struct QueryCacheKey {
    /// Normalized query structure hash
    query_hash: u64,
    /// Schema version (invalidate on DDL)
    schema_version: u64,
}

pub struct CachedPlan {
    plan: PhysicalPlan,
    estimated_cost: Cost,
    created_at: Instant,
    hit_count: AtomicU64,
}

impl QueryPlanCache {
    /// Get cached plan if available and valid
    pub fn get(&self, key: &QueryCacheKey) -> Option<PhysicalPlan> {
        let cache = self.cache.read();
        let cached = cache.get(key)?;

        if cached.created_at.elapsed() > self.ttl {
            return None;
        }

        cached.hit_count.fetch_add(1, Ordering::Relaxed);
        Some(cached.plan.clone())
    }

    /// Cache a plan
    pub fn put(&self, key: QueryCacheKey, plan: PhysicalPlan, cost: Cost) {
        let mut cache = self.cache.write();

        // Evict if at capacity (LRU)
        if cache.len() >= self.max_size {
            let to_remove = cache
                .iter()
                .min_by_key(|(_, v)| v.hit_count.load(Ordering::Relaxed))
                .map(|(k, _)| k.clone());

            if let Some(k) = to_remove {
                cache.remove(&k);
            }
        }

        cache.insert(
            key,
            CachedPlan {
                plan,
                estimated_cost: cost,
                created_at: Instant::now(),
                hit_count: AtomicU64::new(0),
            },
        );
    }

    /// Invalidate all plans (after DDL)
    pub fn invalidate_all(&self) {
        let mut cache = self.cache.write();
        cache.clear();
    }
}
```

## Execution

### Executor

```rust
pub struct Executor {
    storage: Arc<dyn Storage>,
    config: ExecutionConfig,
}

impl Executor {
    /// Execute a physical plan and return result stream
    pub async fn execute(
        &self,
        plan: &PhysicalPlan,
        ctx: &ExecutionContext,
    ) -> Result<RowStream, Error> {
        match plan {
            PhysicalPlan::SeqScan { table, projection } => {
                self.execute_seq_scan(table, projection).await
            }

            PhysicalPlan::IndexScan {
                table,
                index,
                range,
                projection,
            } => self.execute_index_scan(table, index, range, projection).await,

            PhysicalPlan::Filter { input, predicate } => {
                let input_stream = self.execute(input, ctx).await?;
                Ok(Box::pin(input_stream.filter(move |row| {
                    let pred = predicate.clone();
                    async move { pred.evaluate(row).unwrap_or(false) }
                })))
            }

            PhysicalPlan::Limit { input, limit, offset } => {
                let input_stream = self.execute(input, ctx).await?;
                Ok(Box::pin(input_stream.skip(*offset).take(*limit)))
            }

            PhysicalPlan::Join {
                algorithm,
                left,
                right,
                condition,
                ..
            } => {
                let left_stream = self.execute(left, ctx).await?;
                let right_stream = self.execute(right, ctx).await?;

                match algorithm {
                    JoinAlgorithm::NestedLoop => {
                        self.execute_nested_loop(left_stream, right_stream, condition).await
                    }
                    JoinAlgorithm::Hash => {
                        self.execute_hash_join(left_stream, right_stream, condition).await
                    }
                    JoinAlgorithm::Merge => {
                        self.execute_merge_join(left_stream, right_stream, condition).await
                    }
                    JoinAlgorithm::IndexNestedLoop => {
                        self.execute_index_nested_loop(left_stream, right, condition).await
                    }
                }
            }

            _ => Err(Error::UnsupportedPlan),
        }
    }

    async fn execute_hash_join(
        &self,
        left: RowStream,
        right: RowStream,
        condition: &PhysicalJoinCondition,
    ) -> Result<RowStream, Error> {
        // Build hash table from right (smaller) input
        let mut hash_table: HashMap<Value, Vec<Row>> = HashMap::new();

        right
            .for_each(|row| {
                let key = condition.right_expr.evaluate(&row);
                hash_table.entry(key).or_default().push(row);
                future::ready(())
            })
            .await;

        // Probe with left input
        let stream = left.filter_map(move |row| {
            let key = condition.left_expr.evaluate(&row);
            let matches = hash_table.get(&key).cloned().unwrap_or_default();

            let joined: Vec<Row> = matches
                .into_iter()
                .map(|right_row| row.join(&right_row))
                .collect();

            future::ready(if joined.is_empty() {
                None
            } else {
                Some(joined)
            })
        });

        Ok(Box::pin(stream.flatten()))
    }
}
```

## Resource Limits

```rust
pub struct ExecutionLimits {
    /// Maximum rows to process
    pub max_rows: Option<usize>,
    /// Maximum memory per query
    pub max_memory: Option<usize>,
    /// Maximum execution time
    pub max_time: Option<Duration>,
}

pub struct ExecutionMonitor {
    limits: ExecutionLimits,
    rows_processed: AtomicUsize,
    memory_used: AtomicUsize,
    start_time: Instant,
}

impl ExecutionMonitor {
    pub fn check_limits(&self) -> Result<(), Error> {
        if let Some(max_rows) = self.limits.max_rows {
            if self.rows_processed.load(Ordering::Relaxed) > max_rows {
                return Err(Error::RowLimitExceeded);
            }
        }

        if let Some(max_memory) = self.limits.max_memory {
            if self.memory_used.load(Ordering::Relaxed) > max_memory {
                return Err(Error::MemoryLimitExceeded);
            }
        }

        if let Some(max_time) = self.limits.max_time {
            if self.start_time.elapsed() > max_time {
                return Err(Error::TimeLimitExceeded);
            }
        }

        Ok(())
    }
}
```

## Configuration

```rust
pub struct PlannerConfig {
    /// Cost of sequential page read
    pub seq_page_cost: f64,
    /// Cost of random page read (index)
    pub random_page_cost: f64,
    /// Cost per tuple processing
    pub cpu_tuple_cost: f64,
    /// Cost per index tuple processing
    pub cpu_index_tuple_cost: f64,
    /// Cost per operator evaluation
    pub cpu_operator_cost: f64,
    /// Hash join cost multiplier
    pub hash_cost_factor: f64,
    /// Merge join cost multiplier
    pub merge_cost_factor: f64,
    /// Work memory for sorts/hashes (bytes)
    pub work_mem: usize,
    /// Threshold for hash join vs nested loop
    pub hash_join_threshold: usize,
    /// Enable index-only scans
    pub enable_indexonlyscan: bool,
    /// Enable bitmap scans
    pub enable_bitmapscan: bool,
    /// Enable hash join
    pub enable_hashjoin: bool,
    /// Enable merge join
    pub enable_mergejoin: bool,
    /// Enable nested loop join
    pub enable_nestloop: bool,
    /// Enable seq scan
    pub enable_seqscan: bool,
    /// Enable index scan
    pub enable_indexscan: bool,
}

impl Default for PlannerConfig {
    fn default() -> Self {
        Self {
            seq_page_cost: 1.0,
            random_page_cost: 4.0,
            cpu_tuple_cost: 0.01,
            cpu_index_tuple_cost: 0.005,
            cpu_operator_cost: 0.0025,
            hash_cost_factor: 2.0,
            merge_cost_factor: 1.5,
            work_mem: 4 * 1024 * 1024, // 4MB
            hash_join_threshold: 1000,
            enable_indexonlyscan: true,
            enable_bitmapscan: true,
            enable_hashjoin: true,
            enable_mergejoin: true,
            enable_nestloop: true,
            enable_seqscan: true,
            enable_indexscan: true,
        }
    }
}
```

## Error Types

```rust
#[derive(Debug, thiserror::Error)]
pub enum Error {
    #[error("Invalid plan: {0}")]
    InvalidPlan(String),

    #[error("Unsupported plan node")]
    UnsupportedPlan,

    #[error("No valid join order found")]
    NoValidJoinOrder,

    #[error("Statistics not available for table: {0}")]
    StatisticsNotAvailable(String),

    #[error("Row limit exceeded")]
    RowLimitExceeded,

    #[error("Memory limit exceeded")]
    MemoryLimitExceeded,

    #[error("Time limit exceeded")]
    TimeLimitExceeded,

    #[error("Storage error: {0}")]
    Storage(#[from] StorageError),
}
```

## Best Practices

1. **Analyze tables regularly** - Statistics are critical for good plans
2. **Monitor plan cache** - Watch for high invalidation rates
3. **Set appropriate work_mem** - Balance between query performance and concurrency
4. **Index strategically** - Covering indexes can eliminate table lookups
5. **Review slow query logs** - Identify plans with high actual vs estimated costs

## Testing

### Test Coverage Requirements

| Test Type | Target | Files |
|-----------|--------|-------|
| Unit Tests | 90%+ | `crates/query_planner/src/**/*.test.rs` |
| Integration Tests | 100% operators | `crates/query_planner/tests/integration_*.rs` |
| Property Tests | All optimizers | `crates/query_planner/tests/prop_*.rs` |
| Plan Tests | All plan types | `crates/query_planner/tests/plan_*.rs` |

### Test Requirements

#### Logical Plan Tests

| ID | Description | Priority |
|----|-------------|----------|
| PLAN-001 | Scan produces correct logical plan | Required |
| PLAN-002 | Filter node wraps input correctly | Required |
| PLAN-003 | Project selects specified columns | Required |
| PLAN-004 | Sort orders by key correctly | Required |
| PLAN-005 | Limit applies offset and limit | Required |
| PLAN-006 | Join combines inputs correctly | Required |
| PLAN-007 | Aggregate groups and computes | Required |

#### Physical Plan Tests

| ID | Description | Priority |
|----|-------------|----------|
| PHYS-001 | SeqScan translates correctly | Required |
| PHYS-002 | IndexScan uses correct index | Required |
| PHYS-003 | IndexOnlyScan used when covering | Required |
| PHYS-004 | BitmapIndexScan for multiple ranges | Required |
| PHYS-005 | Sort algorithm selected correctly | Required |
| PHYS-006 | Join algorithm selected correctly | Required |
| PHYS-007 | HashAggregate used for grouping | Required |
| PHYS-008 | StreamAggregate for sorted input | Required |

#### Index Selection Tests

| ID | Description | Priority |
|----|-------------|----------|
| IDX-001 | Best index selected for equality predicate | Required |
| IDX-002 | Range predicates use index range scan | Required |
| IDX-003 | Composite index matches prefix | Required |
| IDX-004 | Covering index avoids table lookup | Required |
| IDX-005 | Index ordering satisfies ORDER BY | Required |
| IDX-006 | No index used when not selective | Required |
| IDX-007 | Multiple candidate indexes ranked by cost | Required |
| IDX-008 | Hash index used for equality only | Required |
| IDX-009 | Full-text index for text search | Required |
| IDX-010 | Vector index for similarity search | Required |

#### Join Planning Tests

| ID | Description | Priority |
|----|-------------|----------|
| JOIN-001 | Nested loop selected for small inputs | Required |
| JOIN-002 | Hash join selected for medium inputs with equality | Required |
| JOIN-003 | Merge join selected for sorted inputs | Required |
| JOIN-004 | Index nested loop uses available index | Required |
| JOIN-005 | Join order optimization produces lowest cost | Required |
| JOIN-006 | Left join preserves all left rows | Required |
| JOIN-007 | Inner join returns only matches | Required |
| JOIN-008 | Multi-way join order optimized | Required |
| JOIN-009 | Join cardinality estimated correctly | Required |

#### Cost Model Tests

| ID | Description | Priority |
|----|-------------|----------|
| COST-001 | SeqScan cost proportional to table size | Required |
| COST-002 | IndexScan cost includes index and table pages | Required |
| COST-003 | Filter cost accounts for selectivity | Required |
| COST-004 | Join cost reflects algorithm | Required |
| COST-005 | Sort cost reflects algorithm and size | Required |
| COST-006 | Cost comparison selects cheaper plan | Required |
| COST-007 | Cost model parameters configurable | Required |

#### Statistics Tests

| ID | Description | Priority |
|----|-------------|----------|
| STAT-001 | Table row count accurate | Required |
| STAT-002 | Column distinct values estimated | Required |
| STAT-003 | Null fraction calculated correctly | Required |
| STAT-004 | Histogram bounds accurate | Required |
| STAT-005 | Most common values tracked | Required |
| STAT-006 | Statistics update after analyze | Required |
| STAT-007 | Selectivity estimation uses statistics | Required |
| STAT-008 | Missing statistics triggers warning | Required |

#### Query Plan Cache Tests

| ID | Description | Priority |
|----|-------------|----------|
| CACHE-001 | Plans cached by query hash | Required |
| CACHE-002 | Cache hit returns cached plan | Required |
| CACHE-003 | Cache miss computes new plan | Required |
| CACHE-004 | Schema version invalidates plans | Required |
| CACHE-005 | TTL expiration removes old plans | Required |
| CACHE-006 | LRU eviction at capacity | Required |
| CACHE-007 | Cache hit count incremented | Required |

#### Execution Tests

| ID | Description | Priority |
|----|-------------|----------|
| EXEC-001 | SeqScan returns all rows | Required |
| EXEC-002 | IndexScan returns matching rows | Required |
| EXEC-003 | Filter evaluates predicate correctly | Required |
| EXEC-004 | Project returns only selected columns | Required |
| EXEC-005 | Sort returns ordered results | Required |
| EXEC-006 | Limit respects offset and count | Required |
| EXEC-007 | Nested loop join produces correct results | Required |
| EXEC-008 | Hash join produces correct results | Required |
| EXEC-009 | Merge join produces correct results | Required |
| EXEC-010 | Aggregate computes correct results | Required |
| EXEC-011 | Row limit enforced | Required |
| EXEC-012 | Memory limit enforced | Required |
| EXEC-013 | Time limit enforced | Required |

#### Plan Correctness Tests

| ID | Description | Priority |
|----|-------------|----------|
| CORR-001 | Plan produces correct rows | Required |
| CORR-002 | Plan produces correct row count | Required |
| CORR-003 | Plan handles empty input | Required |
| CORR-004 | Plan handles single row | Required |
| CORR-005 | Plan handles large input | Required |
| CORR-006 | Plan handles NULL values correctly | Required |
| CORR-007 | Plan handles duplicate rows | Required |

### Test Vectors

```rust
/// Index selection test vectors
pub static INDEX_TEST_VECTORS: &[IndexTestCase] = &[
    IndexTestCase {
        name: "equality_single_column",
        table: "users",
        indexes: vec![
            Index { name: "idx_email", columns: vec!["email"], type_: BTree },
            Index { name: "idx_name", columns: vec!["name"], type_: BTree },
        ],
        predicates: vec![Predicate::Eq { column: "email", value: Value::String("a@b.com".into()) }],
        expected_index: Some("idx_email"),
    },
    IndexTestCase {
        name: "composite_index_prefix",
        table: "orders",
        indexes: vec![
            Index { name: "idx_user_status", columns: vec!["user_id", "status"], type_: BTree },
        ],
        predicates: vec![Predicate::Eq { column: "user_id", value: Value::Number(1.into()) }],
        expected_index: Some("idx_user_status"),
    },
    IndexTestCase {
        name: "range_stops_at_first_range",
        table: "products",
        indexes: vec![
            Index { name: "idx_cat_price", columns: vec!["category", "price"], type_: BTree },
        ],
        predicates: vec![
            Predicate::Eq { column: "category", value: Value::String("electronics".into()) },
            Predicate::Gt { column: "price", value: Value::Number(100.into()) },
        ],
        expected_index: Some("idx_cat_price"),
        expected_range: Some(IndexRange { start: Bound::Exclusive(100), end: Bound::Unbounded }),
    },
    IndexTestCase {
        name: "covering_index_avoids_table",
        table: "users",
        indexes: vec![
            Index { name: "idx_email_covering", columns: vec!["email", "id", "name"], type_: BTree },
        ],
        predicates: vec![Predicate::Eq { column: "email", value: Value::String("a@b.com".into()) }],
        projection: vec!["id", "name"],
        expected_index: Some("idx_email_covering"),
        expected_covers: true,
    },
];

/// Join algorithm test vectors
pub static JOIN_ALGORITHM_VECTORS: &[JoinAlgorithmTestCase] = &[
    JoinAlgorithmTestCase {
        name: "small_inputs_nested_loop",
        left_rows: 10,
        right_rows: 10,
        has_index: false,
        is_sorted: false,
        is_equality: true,
        expected_algorithm: JoinAlgorithm::NestedLoop,
    },
    JoinAlgorithmTestCase {
        name: "medium_equality_hash_join",
        left_rows: 1000,
        right_rows: 100,
        has_index: false,
        is_sorted: false,
        is_equality: true,
        expected_algorithm: JoinAlgorithm::Hash,
    },
    JoinAlgorithmTestCase {
        name: "sorted_inputs_merge_join",
        left_rows: 10000,
        right_rows: 10000,
        has_index: false,
        is_sorted: true,
        is_equality: true,
        expected_algorithm: JoinAlgorithm::Merge,
    },
    JoinAlgorithmTestCase {
        name: "index_available_index_nested_loop",
        left_rows: 1000,
        right_rows: 10000,
        has_index: true,
        is_sorted: false,
        is_equality: true,
        expected_algorithm: JoinAlgorithm::IndexNestedLoop,
    },
];

/// Cost model test vectors
pub static COST_TEST_VECTORS: &[CostTestCase] = &[
    CostTestCase {
        name: "seq_scan_linear_cost",
        table_pages: 100,
        expected_io_cost: 100.0, // 100 * seq_page_cost(1.0)
    },
    CostTestCase {
        name: "index_scan_selective",
        index_pages: 10,
        table_pages: 1000,
        selectivity: 0.01,
        expected_io_cost: 50.0, // 10 * 4.0 + 10 * 1.0
    },
];
```

### Example Test Implementations

#### Unit Test: Index Selection

```rust
#[cfg(test)]
mod index_selection_tests {
    use super::*;

    /// Test: IDX-001 - Best index selected for equality
    #[test]
    fn test_index_selection_equality() {
        let catalog = MockCatalog::new()
            .with_table("users", vec![
                Column { name: "id", type_: DataType::Int64 },
                Column { name: "email", type_: DataType::String },
                Column { name: "name", type_: DataType::String },
            ])
            .with_index("users", "idx_email", vec!["email"])
            .with_index("users", "idx_name", vec!["name"]);

        let statistics = MockStatistics::new();
        let selector = IndexSelector::new(Arc::new(catalog), Arc::new(statistics));

        let predicates = vec![
            Predicate::Eq { column: "email".into(), value: Value::String("test@example.com".into()) }
        ];

        let selection = selector.select_index(
            &TableId("users".into()),
            &predicates,
            None,
        ).unwrap();

        assert!(selection.is_some());
        assert_eq!(selection.unwrap().index_id.0, "idx_email");
    }

    /// Test: IDX-004 - Covering index avoids table lookup
    #[test]
    fn test_covering_index() {
        let catalog = MockCatalog::new()
            .with_table("users", vec![
                Column { name: "id", type_: DataType::Int64 },
                Column { name: "email", type_: DataType::String },
                Column { name: "name", type_: DataType::String },
                Column { name: "phone", type_: DataType::String },
            ])
            .with_index("users", "idx_email_covering", vec!["email", "id", "name"]);

        let statistics = MockStatistics::new();
        let selector = IndexSelector::new(Arc::new(catalog), Arc::new(statistics));

        let predicates = vec![
            Predicate::Eq { column: "email".into(), value: Value::String("test@example.com".into()) }
        ];

        let projection = vec!["id".into(), "name".into()];

        let selection = selector.select_index(
            &TableId("users".into()),
            &predicates,
            Some(&projection),
        ).unwrap();

        assert!(selection.is_some());
        let sel = selection.unwrap();
        assert!(sel.covers_query);
    }

    /// Test: IDX-005 - Index provides ordering
    #[test]
    fn test_index_provides_ordering() {
        let catalog = MockCatalog::new()
            .with_index("users", "idx_created_at", vec!["created_at"]);

        let statistics = MockStatistics::new();
        let selector = IndexSelector::new(Arc::new(catalog), Arc::new(statistics));

        let order_by = vec![
            SortKey { column: "created_at".into(), direction: SortDirection::Asc }
        ];

        let selection = selector.select_index(
            &TableId("users".into()),
            &[],
            Some(&order_by),
        ).unwrap();

        assert!(selection.is_some());
        // Should avoid sort since index provides ordering
    }
}
```

#### Unit Test: Join Algorithm Selection

```rust
/// Test: JOIN-001, JOIN-002 - Algorithm selection
#[test]
fn test_join_algorithm_selection() {
    let planner = JoinPlanner::new(
        Arc::new(MockStatistics::new()),
        PlannerConfig::default(),
    );

    // Small inputs -> Nested loop
    let left = LogicalPlan::Scan { table: "a".into(), projection: vec!["x".into()] };
    let right = LogicalPlan::Scan { table: "b".into(), projection: vec!["y".into()] };
    let condition = JoinCondition::Equality {
        left_column: "x".into(),
        right_column: "y".into(),
    };

    let algorithm = planner.select_join_algorithm(&left, &right, &condition);
    assert_eq!(algorithm, JoinAlgorithm::NestedLoop);
}

/// Test: JOIN-005 - Join order optimization
#[test]
fn test_join_order_optimization() {
    let planner = JoinPlanner::new(
        Arc::new(MockStatistics::with_cardinality(vec![
            ("users", 1000),
            ("orders", 10000),
            ("items", 50000),
        ])),
        PlannerConfig::default(),
    );

    let relations = vec![
        LogicalPlan::Scan { table: "users".into(), projection: vec![] },
        LogicalPlan::Scan { table: "orders".into(), projection: vec![] },
        LogicalPlan::Scan { table: "items".into(), projection: vec![] },
    ];

    let join_graph = JoinGraph::new(vec![
        ("users".into(), "orders".into(), JoinCondition::on("id", "user_id")),
        ("orders".into(), "items".into(), JoinCondition::on("item_id", "id")),
    ]);

    let plan = planner.optimize_join_order(relations, &join_graph).unwrap();

    // Should start with smallest table (users)
    // and build up
    assert!(matches!(plan, LogicalPlan::Join { .. }));
}
```

#### Integration Test: Plan Execution

```rust
/// Test: EXEC-001, EXEC-002 - Scan operations
#[tokio::test]
async fn test_scan_execution() {
    let storage = TestStorage::new()
        .with_data("users", vec![
            Row { id: "1".into(), data: HashMap::from([("name".into(), Value::String("Alice".into()))]) },
            Row { id: "2".into(), data: HashMap::from([("name".into(), Value::String("Bob".into()))]) },
        ])
        .await;

    let executor = Executor::new(Arc::new(storage), ExecutionConfig::default());

    // SeqScan
    let plan = PhysicalPlan::SeqScan {
        table: TableId("users".into()),
        projection: vec![ColumnId("name".into())],
    };

    let mut stream = executor.execute(&plan, &ExecutionContext::default()).await.unwrap();
    let rows: Vec<Row> = stream.collect().await;

    assert_eq!(rows.len(), 2);
}

/// Test: EXEC-007 - Hash join execution
#[tokio::test]
async fn test_hash_join_execution() {
    let storage = TestStorage::new()
        .with_data("users", vec![
            Row { id: "1".into(), data: HashMap::from([
                ("id".into(), Value::Number(1.into())),
                ("name".into(), Value::String("Alice".into())),
            ])},
        ])
        .with_data("orders", vec![
            Row { id: "a".into(), data: HashMap::from([
                ("user_id".into(), Value::Number(1.into())),
                ("total".into(), Value::Number(100.into())),
            ])},
        ])
        .await;

    let executor = Executor::new(Arc::new(storage), ExecutionConfig::default());

    let plan = PhysicalPlan::Join {
        join_type: JoinType::Inner,
        algorithm: JoinAlgorithm::Hash,
        left: Box::new(PhysicalPlan::SeqScan {
            table: TableId("users".into()),
            projection: vec![ColumnId("id".into()), ColumnId("name".into())],
        }),
        right: Box::new(PhysicalPlan::SeqScan {
            table: TableId("orders".into()),
            projection: vec![ColumnId("user_id".into()), ColumnId("total".into())],
        }),
        condition: PhysicalJoinCondition::Equality {
            left_expr: Expression::Column(ColumnId("id".into())),
            right_expr: Expression::Column(ColumnId("user_id".into())),
        },
    };

    let mut stream = executor.execute(&plan, &ExecutionContext::default()).await.unwrap();
    let rows: Vec<Row> = stream.collect().await;

    assert_eq!(rows.len(), 1);
    assert_eq!(rows[0].data.get("name"), Some(&Value::String("Alice".into())));
    assert_eq!(rows[0].data.get("total"), Some(&Value::Number(100.into())));
}
```

#### Plan Cache Tests

```rust
/// Test: CACHE-001, CACHE-002 - Plan caching
#[test]
fn test_plan_cache() {
    let cache = QueryPlanCache::new(100, Duration::from_secs(60));

    let key = QueryCacheKey {
        query_hash: 12345,
        schema_version: 1,
    };

    let plan = PhysicalPlan::SeqScan {
        table: TableId("users".into()),
        projection: vec![ColumnId("id".into())],
    };

    // Cache miss
    assert!(cache.get(&key).is_none());

    // Insert plan
    cache.put(key.clone(), plan.clone(), Cost::default());

    // Cache hit
    let cached = cache.get(&key);
    assert!(cached.is_some());

    // Different schema version -> miss
    let key2 = QueryCacheKey {
        query_hash: 12345,
        schema_version: 2,
    };
    assert!(cache.get(&key2).is_none());
}

/// Test: CACHE-004 - Schema version invalidation
#[test]
fn test_cache_invalidation() {
    let cache = QueryPlanCache::new(100, Duration::from_secs(60));

    cache.put(
        QueryCacheKey { query_hash: 1, schema_version: 1 },
        PhysicalPlan::SeqScan { table: TableId("t".into()), projection: vec![] },
        Cost::default(),
    );

    cache.put(
        QueryCacheKey { query_hash: 2, schema_version: 1 },
        PhysicalPlan::SeqScan { table: TableId("t2".into()), projection: vec![] },
        Cost::default(),
    );

    // Invalidate all
    cache.invalidate_all();

    assert!(cache.get(&QueryCacheKey { query_hash: 1, schema_version: 1 }).is_none());
    assert!(cache.get(&QueryCacheKey { query_hash: 2, schema_version: 1 }).is_none());
}
```

### Mock Implementations

```rust
/// Mock catalog for testing
pub struct MockCatalog {
    tables: HashMap<String, Table>,
    indexes: HashMap<String, Vec<Index>>,
}

impl MockCatalog {
    pub fn new() -> Self {
        Self {
            tables: HashMap::new(),
            indexes: HashMap::new(),
        }
    }

    pub fn with_table(mut self, name: &str, columns: Vec<Column>) -> Self {
        self.tables.insert(name.into(), Table { name: name.into(), columns });
        self
    }

    pub fn with_index(mut self, table: &str, name: &str, columns: Vec<&str>) -> Self {
        let index = Index {
            name: name.into(),
            table: table.into(),
            columns: columns.into_iter().map(|c| c.into()).collect(),
            type_: IndexType::BTree,
        };
        self.indexes.entry(table.into()).or_default().push(index);
        self
    }
}

impl Catalog for MockCatalog {
    fn get_table(&self, id: &TableId) -> Result<Table, Error> {
        self.tables.get(&id.0).cloned().ok_or(Error::TableNotFound(id.0.clone()))
    }

    fn get_indexes(&self, table: &TableId) -> Result<Vec<Index>, Error> {
        Ok(self.indexes.get(&table.0).cloned().unwrap_or_default())
    }
}

/// Mock statistics for testing
pub struct MockStatistics {
    table_stats: HashMap<String, TableStatistics>,
}

impl MockStatistics {
    pub fn new() -> Self {
        Self { table_stats: HashMap::new() }
    }

    pub fn with_cardinality(mut self, tables: Vec<(&str, u64)>) -> Self {
        for (name, rows) in tables {
            self.table_stats.insert(name.into(), TableStatistics {
                table: TableId(name.into()),
                row_count: rows,
                page_count: rows / 100,
                avg_row_width: 100,
                column_stats: HashMap::new(),
                last_analyzed: Utc::now(),
            });
        }
        self
    }
}

impl Statistics for MockStatistics {
    fn get_table_stats(&self, table: &TableId) -> Option<TableStatistics> {
        self.table_stats.get(&table.0).cloned()
    }

    fn estimate_selectivity(&self, _column: &ColumnId, _predicate: &Predicate) -> f64 {
        0.1 // Default 10% selectivity
    }
}
```

### Property Tests

```rust
use proptest::prelude::*;

/// Property: Cost model is monotonic
proptest! {
    #[test]
    fn prop_cost_monotonic(
        pages in 1..10000usize,
        selectivity in 0.01f64..1.0,
    ) {
        let estimator = CostEstimator::new(
            Arc::new(MockStatistics::new()),
            PlannerConfig::default(),
        );

        let scan_cost = estimator.estimate(&PhysicalPlan::SeqScan {
            table: TableId("t".into()),
            projection: vec![],
        });

        let filter_cost = estimator.estimate(&PhysicalPlan::Filter {
            input: Box::new(PhysicalPlan::SeqScan {
                table: TableId("t".into()),
                projection: vec![],
            }),
            predicate: PhysicalPredicate::AlwaysTrue,
        });

        // Adding filter should increase or maintain cost
        prop_assert!(filter_cost.total() >= scan_cost.total());
    }
}

/// Property: Plan produces correct row count
proptest! {
    #[test]
    fn prop_plan_row_count(
        rows in prop::collection::vec(arb_row(), 0..100),
    ) {
        let runtime = tokio::runtime::Runtime::new().unwrap();
        runtime.block_on(async {
            let storage = TestStorage::new()
                .with_data("test", rows.clone())
                .await;

            let executor = Executor::new(Arc::new(storage), ExecutionConfig::default());
            let plan = PhysicalPlan::SeqScan {
                table: TableId("test".into()),
                projection: vec![],
            };

            let mut stream = executor.execute(&plan, &ExecutionContext::default()).await.unwrap();
            let result_rows: Vec<Row> = stream.collect().await;

            prop_assert_eq!(result_rows.len(), rows.len());
        });
    }
}

/// Property: Join is commutative (for inner join)
proptest! {
    #[test]
    fn prop_inner_join_commutative(
        left_rows in 1..100usize,
        right_rows in 1..100usize,
    ) {
        let runtime = tokio::runtime::Runtime::new().unwrap();
        runtime.block_on(async {
            let storage = TestStorage::new()
                .with_data("left", generate_rows(left_rows, "l"))
                .with_data("right", generate_rows(right_rows, "r"))
                .await;

            let executor = Executor::new(Arc::new(storage), ExecutionConfig::default());

            // A JOIN B
            let plan_ab = create_join_plan("left", "right", JoinType::Inner);
            let mut stream_ab = executor.execute(&plan_ab, &ExecutionContext::default()).await.unwrap();
            let rows_ab: Vec<Row> = stream_ab.collect().await;

            // B JOIN A
            let plan_ba = create_join_plan("right", "left", JoinType::Inner);
            let mut stream_ba = executor.execute(&plan_ba, &ExecutionContext::default()).await.unwrap();
            let rows_ba: Vec<Row> = stream_ba.collect().await;

            // Same number of results
            prop_assert_eq!(rows_ab.len(), rows_ba.len());
        });
    }
}
```

### Coverage Exclusions

- Cost model calibration constants
- Debug plan visualization
- Statistics sampling code
- Test data generators

## Related Specifications

- `storage_interface.md` - Storage layer
- `db_backends.md` - Backend-specific optimization
- `schema_migrations.md` - Schema changes affecting plans
- `result_caching.md` - Query result caching
- `testing_strategy.md` - Testing standards
