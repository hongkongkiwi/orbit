# Vector Index Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

Production-grade vector search with Plain vs HNSW auto-selection, Qdrant segments, and RocksDB persistence.

## Overview

The vector index system provides similarity search for embeddings using Qdrant segment library with automatic index type selection based on data size.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Vector Index Architecture                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐        │
│   │  Vector Query   │───▶│  Index Manager  │───▶│  Qdrant Segment │        │
│   │                 │    │                 │    │                 │        │
│   │ - Cosine sim    │    │ - Plain/HNSW    │    │ - HNSW index    │        │
│   │ - Dot product   │    │   selection     │    │ - Plain index   │        │
│   │ - L2 distance   │    │ - Size tracking │    │ - Filtering     │        │
│   └─────────────────┘    └─────────────────┘    └─────────────────┘        │
│           │                      │                      │                    │
│           ▼                      ▼                      ▼                    │
│    ┌────────────┐         ┌────────────┐         ┌────────────┐           │
│    │  Filter    │         │  RocksDB   │         │  Memory    │           │
│    │  Engine    │         │  Storage   │         │  Cache     │           │
│    │            │         │            │         │            │           │
│    │ - Eq only  │         │ - Segments │         │ - Hot vecs │           │
│    │ - Max 64   │         │ - Snapshots│         │ - LRU      │           │
│    └────────────┘         └────────────┘         └────────────┘           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Index Types

```rust
/// Vector index types
#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum VectorIndexType {
    /// Plain index - brute force search
    /// Used for small indexes (< threshold)
    Plain,
    /// HNSW index - approximate nearest neighbors
    /// Used for large indexes (>= threshold)
    Hnsw,
}

impl VectorIndexType {
    /// Select index type based on estimated size
    pub fn select(estimated_size_kb: usize, threshold_kb: usize) -> Self {
        if estimated_size_kb >= threshold_kb {
            VectorIndexType::Hnsw
        } else {
            VectorIndexType::Plain
        }
    }

    /// Get human-readable name
    pub fn as_str(&self) -> &'static str {
        match self {
            VectorIndexType::Plain => "plain",
            VectorIndexType::Hnsw => "hnsw",
        }
    }
}

/// Vector distance metrics
#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum VectorMetric {
    /// Cosine similarity (default)
    Cosine,
    /// Dot product
    Dot,
    /// Euclidean distance (L2)
    L2,
}

impl VectorMetric {
    /// Preprocess vector for indexing
    pub fn preprocess(&self, vector: &[f32]) -> Vec<f32> {
        match self {
            VectorMetric::Cosine => {
                // Normalize for cosine similarity
                let norm = vector.iter()
                    .map(|x| x * x)
                    .sum::<f32>()
                    .sqrt();
                if norm > 0.0 {
                    vector.iter().map(|x| x / norm).collect()
                } else {
                    vector.to_vec()
                }
            }
            VectorMetric::Dot | VectorMetric::L2 => {
                // No preprocessing needed
                vector.to_vec()
            }
        }
    }

    /// Calculate similarity between two vectors
    pub fn similarity(&self, a: &[f32], b: &[f32]) -> f32 {
        match self {
            VectorMetric::Cosine | VectorMetric::Dot => {
                a.iter().zip(b.iter()).map(|(x, y)| x * y).sum()
            }
            VectorMetric::L2 => {
                let dist_sq: f32 = a.iter()
                    .zip(b.iter())
                    .map(|(x, y)| (x - y).powi(2))
                    .sum();
                -dist_sq.sqrt() // Negative for similarity ordering
            }
        }
    }
}
```

## Vector Limits

```rust
/// Vector system limits
pub struct VectorLimits;

impl VectorLimits {
    /// Maximum vector dimensions supported
    pub const MAX_DIMENSIONS: usize = 256;

    /// Default vector dimensions
    pub const DEFAULT_DIMENSIONS: usize = 1536; // OpenAI embedding size

    /// Maximum results per query
    pub const MAX_RESULTS: usize = 256;

    /// Default results limit
    pub const DEFAULT_LIMIT: u32 = 10;

    /// Maximum filter conditions
    pub const MAX_FILTER_CONDITIONS: usize = 64;

    /// HNSW size threshold in KB
    pub const HNSW_THRESHOLD_KB: usize = 10_240; // 10MB

    /// HNSW default M parameter (max neighbors)
    pub const HNSW_M: usize = 16;

    /// HNSW ef_construct parameter
    pub const HNSW_EF_CONSTRUCT: usize = 100;

    /// HNSW ef parameter for search
    pub const HNSW_EF: usize = 100;
}

/// Validate vector dimensions
pub fn validate_dimensions(dimensions: usize) -> Result<(), VectorError> {
    if dimensions == 0 {
        return Err(VectorError::InvalidDimensions {
            provided: dimensions,
            max: VectorLimits::MAX_DIMENSIONS,
        });
    }
    if dimensions > VectorLimits::MAX_DIMENSIONS {
        return Err(VectorError::DimensionsTooLarge {
            provided: dimensions,
            max: VectorLimits::MAX_DIMENSIONS,
        });
    }
    Ok(())
}
```

## Index Configuration

```rust
/// Vector index configuration
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct VectorIndexConfig {
    /// Vector dimensions
    pub dimensions: usize,
    /// Distance metric
    pub metric: VectorMetric,
    /// Index type (auto-selected if None)
    pub index_type: Option<VectorIndexType>,
    /// HNSW threshold in KB (auto-select if None)
    pub hnsw_threshold_kb: Option<usize>,
    /// HNSW M parameter
    pub hnsw_m: usize,
    /// HNSW ef_construct
    pub hnsw_ef_construct: usize,
    /// HNSW ef for search
    pub hnsw_ef: usize,
    /// Storage backend configuration
    pub storage: VectorStorageConfig,
}

impl Default for VectorIndexConfig {
    fn default() -> Self {
        Self {
            dimensions: VectorLimits::DEFAULT_DIMENSIONS,
            metric: VectorMetric::Cosine,
            index_type: None, // Auto-select
            hnsw_threshold_kb: Some(VectorLimits::HNSW_THRESHOLD_KB),
            hnsw_m: VectorLimits::HNSW_M,
            hnsw_ef_construct: VectorLimits::HNSW_EF_CONSTRUCT,
            hnsw_ef: VectorLimits::HNSW_EF,
            storage: VectorStorageConfig::default(),
        }
    }
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct VectorStorageConfig {
    /// RocksDB path
    pub rocksdb_path: PathBuf,
    /// Enable compression
    pub enable_compression: bool,
    /// Cache size in MB
    pub cache_size_mb: usize,
}

impl Default for VectorStorageConfig {
    fn default() -> Self {
        Self {
            rocksdb_path: PathBuf::from("./vector_segments"),
            enable_compression: true,
            cache_size_mb: 256,
        }
    }
}
```

## Qdrant Segment Integration

```rust
use qdrant_segment::segment::Segment;
use qdrant_segment::types::{
    Distance, HnswConfig, Indexes, SegmentConfig, VectorDataConfig,
};

/// Wrapper around Qdrant segment
pub struct QdrantVectorIndex {
    /// Segment ID
    pub id: SegmentId,
    /// Qdrant segment instance
    segment: Segment,
    /// Index configuration
    config: VectorIndexConfig,
    /// Current index type
    index_type: VectorIndexType,
    /// Number of vectors
    vector_count: usize,
}

impl QdrantVectorIndex {
    /// Create new segment with auto-selected index type
    pub fn create(
        id: SegmentId,
        config: VectorIndexConfig,
        estimated_vectors: usize,
    ) -> Result<Self, VectorError> {
        validate_dimensions(config.dimensions)?;

        // Estimate size: dims × 4 bytes × vector_count
        let estimated_size_kb =
            (config.dimensions * 4 * estimated_vectors) / 1024;

        // Auto-select index type
        let index_type = config.index_type.unwrap_or_else(|| {
            let threshold = config.hnsw_threshold_kb
                .unwrap_or(VectorLimits::HNSW_THRESHOLD_KB);
            VectorIndexType::select(estimated_size_kb, threshold)
        });

        // Build Qdrant segment config
        let segment_config = Self::build_segment_config(&config, index_type)?;

        // Create segment
        let segment = Segment::new(
            id.to_string(),
            segment_config,
            config.storage.rocksdb_path.join(id.to_string()),
        )?;

        Ok(Self {
            id,
            segment,
            config,
            index_type,
            vector_count: 0,
        })
    }

    fn build_segment_config(
        config: &VectorIndexConfig,
        index_type: VectorIndexType,
    ) -> Result<SegmentConfig, VectorError> {
        let distance = match config.metric {
            VectorMetric::Cosine => Distance::Cosine,
            VectorMetric::Dot => Distance::Dot,
            VectorMetric::L2 => Distance::Euclid,
        };

        let index = match index_type {
            VectorIndexType::Plain => Indexes::Plain {},
            VectorIndexType::Hnsw => Indexes::Hnsw(HnswConfig {
                m: config.hnsw_m,
                ef_construct: config.hnsw_ef_construct,
                full_scan_threshold: None,
                max_indexing_threads: 0,
                on_disk: Some(false),
                payload_m: None,
            }),
        };

        Ok(SegmentConfig {
            vector_data: HashMap::from([(
                "default".to_string(),
                VectorDataConfig {
                    size: config.dimensions,
                    distance,
                    hnsw_config: Some(HnswConfig {
                        m: config.hnsw_m,
                        ef_construct: config.hnsw_ef_construct,
                        full_scan_threshold: None,
                        max_indexing_threads: 0,
                        on_disk: Some(false),
                        payload_m: None,
                    }),
                    quantization_config: None,
                    on_disk: None,
                },
            )]),
            index,
            ..Default::default()
        })
    }

    /// Insert vector with ID
    pub fn insert(
        &mut self,
        id: VectorId,
        vector: &[f32],
        payload: Option<Payload>,
    ) -> Result<(), VectorError> {
        if vector.len() != self.config.dimensions {
            return Err(VectorError::DimensionMismatch {
                expected: self.config.dimensions,
                provided: vector.len(),
            });
        }

        // Preprocess vector
        let processed = self.config.metric.preprocess(vector);

        // Upsert into segment
        let point = PointStruct {
            id: id.into(),
            vector: Some(Vector::Dense(processed)),
            payload: payload.map(|p| p.into()).unwrap_or_default(),
        };

        self.segment.upsert_point(1, point)?;
        self.vector_count += 1;

        Ok(())
    }

    /// Search for similar vectors
    pub fn search(
        &self,
        query: &[f32],
        limit: usize,
        filter: Option<Filter>,
    ) -> Result<Vec<ScoredPoint>, VectorError> {
        if query.len() != self.config.dimensions {
            return Err(VectorError::DimensionMismatch {
                expected: self.config.dimensions,
                provided: query.len(),
            });
        }

        let limit = limit.min(VectorLimits::MAX_RESULTS);

        // Preprocess query vector
        let processed = self.config.metric.preprocess(query);

        // Build search parameters
        let search_params = SearchParams {
            hnsw_ef: Some(self.config.hnsw_ef),
            exact: matches!(self.index_type, VectorIndexType::Plain),
            ..Default::default()
        };

        // Execute search
        let results = self.segment.search(
            &processed,
            filter.map(|f| f.into()),
            limit,
            search_params,
            None, // with_vector
        )?;

        Ok(results.into_iter().map(ScoredPoint::from).collect())
    }

    /// Delete vector by ID
    pub fn delete(&mut self, id: VectorId) -> Result<(), VectorError> {
        self.segment.delete_point(1, id.into())?;
        self.vector_count -= 1;
        Ok(())
    }

    /// Get index statistics
    pub fn stats(&self) -> IndexStats {
        IndexStats {
            id: self.id.clone(),
            index_type: self.index_type,
            dimensions: self.config.dimensions,
            metric: self.config.metric,
            vector_count: self.vector_count,
            estimated_size_bytes: self.vector_count * self.config.dimensions * 4,
        }
    }
}

/// Index statistics
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct IndexStats {
    pub id: SegmentId,
    pub index_type: VectorIndexType,
    pub dimensions: usize,
    pub metric: VectorMetric,
    pub vector_count: usize,
    pub estimated_size_bytes: usize,
}
```

## Vector Index Manager

```rust
/// Manages vector indexes across tables
pub struct VectorIndexManager {
    /// Active segments by table
    segments: RwLock<HashMap<String, Arc<RwLock<QdrantVectorIndex>>>>,
    /// Index configuration by table
    configs: RwLock<HashMap<String, VectorIndexConfig>>,
    /// Storage backend
    storage: Arc<dyn VectorStorage>,
    /// Background merge task
    merge_handle: Option<JoinHandle<()>>,
}

/// Lifecycle states for vector indexes
#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum VectorIndexState {
    /// Index is being built
    Building {
        vectors_indexed: usize,
        total_vectors: usize,
        started_at: DateTime<Utc>,
    },
    /// Index is ready for queries
    Ready {
        segment_id: SegmentId,
        index_type: VectorIndexType,
        vector_count: usize,
    },
    /// Index build failed
    Failed {
        error: String,
        failed_at: DateTime<Utc>,
    },
}

impl VectorIndexManager {
    pub fn new(storage: Arc<dyn VectorStorage>) -> Self {
        Self {
            segments: RwLock::new(HashMap::new()),
            configs: RwLock::new(HashMap::new()),
            storage,
            merge_handle: None,
        }
    }

    /// Create or get vector index for table
    pub async fn get_or_create_index(
        &self,
        table: &str,
        config: VectorIndexConfig,
    ) -> Result<Arc<RwLock<QdrantVectorIndex>>, VectorError> {
        // Check existing
        {
            let segments = self.segments.read().await;
            if let Some(segment) = segments.get(table) {
                return Ok(segment.clone());
            }
        }

        // Create new
        let segment_id = SegmentId::new();
        let estimated = self.storage.count_vectors(table).await?;

        let index = QdrantVectorIndex::create(
            segment_id,
            config.clone(),
            estimated as usize,
        )?;

        let arc_index = Arc::new(RwLock::new(index));

        // Store
        {
            let mut segments = self.segments.write().await;
            let mut configs = self.configs.write().await;

            segments.insert(table.to_string(), arc_index.clone());
            configs.insert(table.to_string(), config);
        }

        Ok(arc_index)
    }

    /// Index a document's vector
    pub async fn index_document(
        &self,
        table: &str,
        document_id: VectorId,
        vector: &[f32],
        payload: Option<Payload>,
    ) -> Result<(), VectorError> {
        let segments = self.segments.read().await;
        let segment = segments.get(table)
            .ok_or(VectorError::IndexNotFound(table.to_string()))?;

        let mut index = segment.write().await;
        index.insert(document_id, vector, payload)
    }

    /// Search vectors in table
    pub async fn search(
        &self,
        table: &str,
        query: &[f32],
        limit: usize,
        filter: Option<Filter>,
    ) -> Result<Vec<ScoredPoint>, VectorError> {
        let segments = self.segments.read().await;
        let segment = segments.get(table)
            .ok_or(VectorError::IndexNotFound(table.to_string()))?;

        let index = segment.read().await;
        index.search(query, limit, filter)
    }

    /// Delete document from index
    pub async fn delete_document(
        &self,
        table: &str,
        document_id: VectorId,
    ) -> Result<(), VectorError> {
        let segments = self.segments.read().await;
        let segment = segments.get(table)
            .ok_or(VectorError::IndexNotFound(table.to_string()))?;

        let mut index = segment.write().await;
        index.delete(document_id)
    }

    /// Migrate index type (Plain -> HNSW when threshold reached)
    pub async fn maybe_migrate_index(
        &self,
        table: &str,
    ) -> Result<Option<VectorIndexType>, VectorError> {
        let segments = self.segments.read().await;
        let segment = segments.get(table)
            .ok_or(VectorError::IndexNotFound(table.to_string()))?;

        let index = segment.read().await;

        // Check if migration needed
        if index.index_type == VectorIndexType::Plain {
            let size_kb = index.stats().estimated_size_bytes / 1024;
            let threshold = index.config.hnsw_threshold_kb
                .unwrap_or(VectorLimits::HNSW_THRESHOLD_KB);

            if size_kb >= threshold {
                drop(index);
                drop(segments);

                // Trigger migration
                return self.migrate_to_hnsw(table).await.map(Some);
            }
        }

        Ok(None)
    }

    async fn migrate_to_hnsw(
        &self,
        table: &str,
    ) -> Result<VectorIndexType, VectorError> {
        // Implementation would:
        // 1. Create new HNSW segment
        // 2. Copy vectors from Plain segment
        // 3. Build HNSW index
        // 4. Atomically swap
        todo!("Implement migration logic")
    }
}
```

## Filter Support

```rust
/// Vector search filter
#[derive(Clone, Debug, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum Filter {
    /// Field equals value
    Eq {
        field: String,
        value: serde_json::Value,
    },
    /// Any of conditions (OR)
    Or(Vec<Filter>),
    /// All of conditions (AND)
    And(Vec<Filter>),
}

impl Filter {
    /// Validate filter (v1: eq only, max 64 conditions)
    pub fn validate(&self) -> Result<(), VectorError> {
        let count = self.count_conditions();
        if count > VectorLimits::MAX_FILTER_CONDITIONS {
            return Err(VectorError::TooManyFilterConditions {
                max: VectorLimits::MAX_FILTER_CONDITIONS,
                provided: count,
            });
        }

        // V1: Only Eq allowed (no nested And/Or)
        self.validate_v1()
    }

    fn count_conditions(&self) -> usize {
        match self {
            Filter::Eq { .. } => 1,
            Filter::Or(conditions) | Filter::And(conditions) => {
                conditions.iter().map(|c| c.count_conditions()).sum()
            }
        }
    }

    fn validate_v1(&self) -> Result<(), VectorError> {
        match self {
            Filter::Eq { .. } => Ok(()),
            Filter::Or(_) | Filter::And(_) => {
                Err(VectorError::UnsupportedFilter("And/Or not supported in v1".to_string()))
            }
        }
    }
}

impl Into<qdrant_segment::types::Filter> for Filter {
    fn into(self) -> qdrant_segment::types::Filter {
        match self {
            Filter::Eq { field, value } => {
                qdrant_segment::types::Filter {
                    must: vec![Condition::Field(FieldCondition {
                        key: field,
                        r#match: Some(Match::Value(value.into())),
                        ..Default::default()
                    })],
                    ..Default::default()
                }
            }
            Filter::Or(conditions) => {
                qdrant_segment::types::Filter {
                    should: conditions.into_iter()
                        .map(|c| c.into())
                        .map(|f: qdrant_segment::types::Filter| f.must)
                        .flatten()
                        .collect(),
                    ..Default::default()
                }
            }
            Filter::And(conditions) => {
                qdrant_segment::types::Filter {
                    must: conditions.into_iter()
                        .map(|c| c.into())
                        .map(|f: qdrant_segment::types::Filter| f.must)
                        .flatten()
                        .collect(),
                    ..Default::default()
                }
            }
        }
    }
}
```

## Query API

```rust
/// Vector search request
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct VectorSearchRequest {
    /// Table to search
    pub table: String,
    /// Index name (default: "default")
    pub index: Option<String>,
    /// Query vector
    pub vector: Vec<f32>,
    /// Number of results (1-256, default: 10)
    pub limit: Option<usize>,
    /// Filter conditions (max 64, eq only in v1)
    pub filter: Option<Filter>,
}

/// Vector search result
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct VectorSearchResult {
    /// Matching document ID
    pub id: String,
    /// Similarity score (higher is better)
    pub score: f32,
    /// Vector payload (optional)
    pub payload: Option<serde_json::Value>,
}

/// Execute vector search
pub async fn execute_vector_search(
    manager: &VectorIndexManager,
    request: VectorSearchRequest,
) -> Result<Vec<VectorSearchResult>, VectorError> {
    // Validate dimensions
    validate_dimensions(request.vector.len())?;

    // Validate filter
    if let Some(ref filter) = request.filter {
        filter.validate()?;
    }

    let limit = request.limit.unwrap_or(10).min(VectorLimits::MAX_RESULTS);

    // Execute search
    let results = manager.search(
        &request.table,
        &request.vector,
        limit,
        request.filter,
    ).await?;

    Ok(results.into_iter().map(|p| VectorSearchResult {
        id: p.id,
        score: p.score,
        payload: p.payload,
    }).collect())
}
```

## Storage Abstraction

```rust
/// Vector storage backend
#[async_trait]
pub trait VectorStorage: Send + Sync {
    /// Count vectors in table
    async fn count_vectors(&self, table: &str) -> Result<u64, VectorError>;

    /// Persist segment to storage
    async fn persist_segment(
        &self,
        segment_id: SegmentId,
        data: &[u8],
    ) -> Result<(), VectorError>;

    /// Load segment from storage
    async fn load_segment(
        &self,
        segment_id: SegmentId,
    ) -> Result<Option<Vec<u8>>, VectorError>;

    /// Delete segment
    async fn delete_segment(&self, segment_id: SegmentId) -> Result<(), VectorError>;
}

/// RocksDB-backed vector storage
pub struct RocksDbVectorStorage {
    db: Arc<rocksdb::DB>,
}

impl RocksDbVectorStorage {
    pub fn new(path: &Path) -> Result<Self, VectorError> {
        let mut opts = rocksdb::Options::default();
        opts.create_if_missing(true);
        opts.set_compression_type(rocksdb::DBCompressionType::Snappy);

        let db = rocksdb::DB::open(&opts, path)?;

        Ok(Self {
            db: Arc::new(db),
        })
    }
}

#[async_trait]
impl VectorStorage for RocksDbVectorStorage {
    async fn count_vectors(&self, table: &str) -> Result<u64, VectorError> {
        // Would query metadata store
        Ok(0)
    }

    async fn persist_segment(
        &self,
        segment_id: SegmentId,
        data: &[u8],
    ) -> Result<(), VectorError> {
        self.db.put(
            format!("segment:{}", segment_id),
            data,
        )?;
        Ok(())
    }

    async fn load_segment(
        &self,
        segment_id: SegmentId,
    ) -> Result<Option<Vec<u8>>, VectorError> {
        match self.db.get(format!("segment:{}", segment_id))? {
            Some(data) => Ok(Some(data)),
            None => Ok(None),
        }
    }

    async fn delete_segment(&self, segment_id: SegmentId) -> Result<(), VectorError> {
        self.db.delete(format!("segment:{}", segment_id))?;
        Ok(())
    }
}
```

## Error Types

```rust
#[derive(Debug, thiserror::Error)]
pub enum VectorError {
    #[error("Invalid dimensions: {provided}, max: {max}")]
    InvalidDimensions { provided: usize, max: usize },

    #[error("Dimensions too large: {provided}, max: {max}")]
    DimensionsTooLarge { provided: usize, max: usize },

    #[error("Dimension mismatch: expected {expected}, provided {provided}")]
    DimensionMismatch { expected: usize, provided: usize },

    #[error("Index not found: {0}")]
    IndexNotFound(String),

    #[error("Too many filter conditions: max {max}, provided {provided}")]
    TooManyFilterConditions { max: usize, provided: usize },

    #[error("Unsupported filter: {0}")]
    UnsupportedFilter(String),

    #[error("Qdrant error: {0}")]
    Qdrant(String),

    #[error("RocksDB error: {0}")]
    RocksDB(#[from] rocksdb::Error),
}
```

## Admin API

```rust
/// Create vector index
pub async fn create_vector_index(
    &self,
    table: String,
    config: VectorIndexConfig,
) -> Result<VectorIndexInfo, VectorError> {
    let index = self.manager.get_or_create_index(&table, config
    ).await?;

    let stats = index.read().await.stats();

    Ok(VectorIndexInfo {
        table,
        dimensions: stats.dimensions,
        metric: stats.metric,
        index_type: stats.index_type,
        vector_count: stats.vector_count,
    })
}

/// Get vector index status
pub async fn get_vector_index_status(
    &self,
    table: &str,
) -> Result<IndexStats, VectorError> {
    let segments = self.manager.segments.read().await;
    let segment = segments.get(table)
        .ok_or(VectorError::IndexNotFound(table.to_string()))?;

    Ok(segment.read().await.stats())
}

/// Delete vector index
pub async fn delete_vector_index(
    &self,
    table: &str,
) -> Result<(), VectorError> {
    let mut segments = self.manager.segments.write().await;
    let segment = segments.remove(table)
        .ok_or(VectorError::IndexNotFound(table.to_string()))?;

    // Clean up storage
    let index = segment.read().await;
    self.storage.delete_segment(index.id).await?;

    Ok(())
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct VectorIndexInfo {
    pub table: String,
    pub dimensions: usize,
    pub metric: VectorMetric,
    pub index_type: VectorIndexType,
    pub vector_count: usize,
}
```

## Testing

### Test Coverage Requirements

| Test Type | Target | Files |
|-----------|--------|-------|
| Unit Tests | 90%+ | `crates/vector/src/**/*.test.rs` |
| Integration Tests | 100% | `crates/vector/tests/integration_*.rs` |
| Index Tests | All index types | `crates/vector/tests/index_*.rs` |
| Search Tests | All metrics | `crates/vector/tests/search_*.rs` |

### Test Requirements

#### Index Creation Tests

| ID | Description | Priority |
|----|-------------|----------|
| VEC-001 | Plain index created for small datasets | Required |
| VEC-002 | HNSW index created for large datasets | Required |
| VEC-003 | Index type auto-selected based on size | Required |
| VEC-004 | Invalid dimensions rejected | Required |
| VEC-005 | Zero dimensions rejected | Required |
| VEC-006 | Dimensions above max rejected | Required |

#### Vector Insertion Tests

| ID | Description | Priority |
|----|-------------|----------|
| VEC-007 | Vector inserted with correct ID | Required |
| VEC-008 | Vector dimension mismatch rejected | Required |
| VEC-009 | Payload stored with vector | Required |
| VEC-010 | Duplicate ID upserts correctly | Required |

#### Search Tests

| ID | Description | Priority |
|----|-------------|----------|
| VEC-011 | Cosine similarity returns correct scores | Required |
| VEC-012 | Dot product returns correct scores | Required |
| VEC-013 | L2 distance returns correct scores | Required |
| VEC-014 | Search respects limit parameter | Required |
| VEC-015 | Search with filter returns filtered results | Required |
| VEC-016 | Plain index returns exact results | Required |
| VEC-017 | HNSW index returns approximate results | Required |
| VEC-018 | Search with empty index returns empty | Required |

#### Filter Tests

| ID | Description | Priority |
|----|-------------|----------|
| VEC-019 | Eq filter works correctly | Required |
| VEC-020 | Too many filter conditions rejected | Required |
| VEC-021 | And/Or filters rejected in v1 | Required |
| VEC-022 | Filter on non-existent field returns empty | Required |

#### Index Migration Tests

| ID | Description | Priority |
|----|-------------|----------|
| VEC-023 | Migration triggered when threshold reached | Required |
| VEC-024 | Plain to HNSW migration preserves vectors | Required |
| VEC-025 | Index stats accurate after migration | Required |

#### Delete Tests

| ID | Description | Priority |
|----|-------------|----------|
| VEC-026 | Vector deleted by ID | Required |
| VEC-027 | Deleted vector not returned in search | Required |
| VEC-028 | Delete non-existent ID succeeds silently | Required |

#### Storage Tests

| ID | Description | Priority |
|----|-------------|----------|
| VEC-029 | Segment persists to RocksDB | Required |
| VEC-030 | Segment loads from RocksDB | Required |
| VEC-031 | Segment deleted from RocksDB | Required |

### Test Vectors

\`\`\`rust
/// Vector test data
pub static TEST_VECTORS: \&[TestVector] = \&[
    TestVector {
        id: "vec_1",
        data: vec![1.0, 0.0, 0.0, 0.0],
        payload: json!({"category": "A"}),
    },
    TestVector {
        id: "vec_2",
        data: vec![0.0, 1.0, 0.0, 0.0],
        payload: json!({"category": "B"}),
    },
    TestVector {
        id: "vec_3",
        data: vec![0.0, 0.0, 1.0, 0.0],
        payload: json!({"category": "A"}),
    },
];
\`\`\`

### Coverage Exclusions

- Qdrant segment internal implementation
- RocksDB compaction and internal operations
- Vector normalization edge cases (all-zero vectors)
- Test helper utilities

## Related Specifications

- `search_vector.md` - Vector search API
- `search_vector_spec.md` - Search infrastructure
- `testing_strategy.md` - Testing standards
