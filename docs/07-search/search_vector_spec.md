# Search and Vector Infrastructure Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document provides detailed specifications for the full-text search and vector similarity search infrastructure, including implementation choices, architecture, and operational concerns.

## Overview

Search and vector indexes are separate subsystems from the primary PostgreSQL/SQLite storage. They provide specialized data structures for:

1. **Full-Text Search** - Tokenized text search with relevance scoring
2. **Vector Search** - Approximate nearest neighbor (ANN) search for embeddings

## Architecture

### High-Level Design

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Query Engine                                    │
│  (Parses queries, determines if search/vector indexes can be used)          │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
              ┌───────────────────────┼───────────────────────┐
              │                       │                       │
              ▼                       ▼                       ▼
┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
│   Database Index    │  │   Search Index      │  │   Vector Index      │
│   (B-tree, etc)     │  │   (Tantivy/FTS5)    │  │   (pgvector/ANN)    │
│                     │  │                     │  │                     │
│   - Primary storage │  │   - Tokenized text  │  │   - Embeddings      │
│   - Exact match     │  │   - BM25 scoring    │  │   - HNSW/IVF indexes│
│   - Range queries   │  │   - Fuzzy matching  │  │   - Cosine/L2/Dot   │
└─────────────────────┘  └─────────────────────┘  └─────────────────────┘
         │                        │                        │
         └────────────────────────┼────────────────────────┘
                                  ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Storage Adapters                                   │
│                                                                              │
│  PostgreSQL Backend:                    SQLite Backend:                      │
│  - Search: Tantivy (embedded)           - Search: FTS5 (native)              │
│  - Vector: pgvector (extension)         - Vector: sqlite-vec (extension)     │
│                                                                              │
│  Dedicated Services:                                                         │
│  - Search: Elasticsearch/OpenSearch (future)                                 │
│  - Vector: Qdrant/Milvus/Pinecone (future)                                   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Implementation Choices

| Backend | Search | Vector | Notes |
|---------|--------|--------|-------|
| **PostgreSQL** | Tantivy (embedded) | pgvector | Single deployment, good performance |
| **PostgreSQL** | Tantivy (external) | pgvector | Separate search service |
| **PostgreSQL** | Elasticsearch | pgvector | Enterprise option |
| **SQLite** | FTS5 (native) | sqlite-vec | Zero config, embedded |
| **Cloud** | Meilisearch/Algolia | Pinecone | Managed options |

**Recommended defaults:**
- Development: SQLite + FTS5 + sqlite-vec
- Production (small): PostgreSQL + Tantivy + pgvector
- Production (large): PostgreSQL + external Tantivy/Qdrant

## Component Architecture

### Search Index Service

```rust
// crates/search/src/lib.rs

/// Search index manager - handles all search operations
pub struct SearchIndexService {
    /// Backend-specific implementation
    backend: Arc<dyn SearchBackend>,

    /// Index registry
    indexes: RwLock<HashMap<IndexId, SearchIndexMetadata>>,

    /// Change stream from database
    change_receiver: mpsc::Receiver<ChangeEvent>,
}

/// Backend trait - pluggable search implementations
#[async_trait]
pub trait SearchBackend: Send + Sync {
    /// Create a new search index
    async fn create_index(
        &self,
        config: SearchIndexConfig,
    ) -> Result<IndexId>;

    /// Index a document
    async fn index_document(
        &self,
        index_id: IndexId,
        doc_id: DocumentId,
        fields: HashMap<String, SearchFieldValue>,
    ) -> Result<()>;

    /// Remove a document from the index
    async fn delete_document(
        &self,
        index_id: IndexId,
        doc_id: DocumentId,
    ) -> Result<()>;

    /// Search the index
    async fn search(
        &self,
        index_id: IndexId,
        query: SearchQuery,
    ) -> Result<SearchResults>;

    /// Get index statistics
    async fn stats(&self, index_id: IndexId) -> Result<IndexStats>;
}
```

### Vector Index Service

```rust
// crates/vector/src/lib.rs

/// Vector index manager - handles all vector operations
pub struct VectorIndexService {
    backend: Arc<dyn VectorBackend>,
    indexes: RwLock<HashMap<IndexId, VectorIndexMetadata>>,
}

#[async_trait]
pub trait VectorBackend: Send + Sync {
    /// Create a new vector index
    async fn create_index(
        &self,
        config: VectorIndexConfig,
    ) -> Result<IndexId>;

    /// Insert or update a vector
    async fn upsert(
        &self,
        index_id: IndexId,
        id: DocumentId,
        vector: Vec<f32>,
        metadata: HashMap<String, MetadataValue>,
    ) -> Result<()>;

    /// Delete a vector
    async fn delete(
        &self,
        index_id: IndexId,
        id: DocumentId,
    ) -> Result<()>;

    /// Search for similar vectors
    async fn search(
        &self,
        index_id: IndexId,
        query: VectorQuery,
    ) -> Result<VectorResults>;
}
```

## Full-Text Search Implementation

### Tantivy Backend (PostgreSQL)

```rust
// crates/search/src/tantivy_backend.rs

use tantivy::{
    collector::TopDocs,
    query::{QueryParser, BooleanQuery, TermQuery},
    schema::{Schema, TEXT, STORED, FAST},
    Index, IndexWriter, ReloadPolicy,
};

pub struct TantivyBackend {
    /// Base directory for indexes
    index_path: PathBuf,

    /// Open indexes
    indexes: RwLock<HashMap<IndexId, TantivyIndexHandle>>,
}

struct TantivyIndexHandle {
    index: Index,
    writer: IndexWriter,
    schema: Schema,
    query_parser: QueryParser,
}

impl TantivyBackend {
    pub fn new(index_path: PathBuf) -> Result<Self> {
        std::fs::create_dir_all(&index_path)?;
        Ok(Self {
            index_path,
            indexes: RwLock::new(HashMap::new()),
        })
    }

    fn build_schema(config: &SearchIndexConfig) -> Schema {
        let mut builder = Schema::builder();

        // Document ID field (primary key reference)
        builder.add_text_field("doc_id", STRING | STORED);

        // Searchable text field
        builder.add_text_field(&config.field_name, TEXT | STORED);

        // Filter fields (fast fields for efficient filtering)
        for filter_field in &config.filter_fields {
            match filter_field.field_type {
                FieldType::Text => builder.add_text_field(&filter_field.name, STRING | FAST),
                FieldType::Uuid => builder.add_text_field(&filter_field.name, STRING | FAST),
                FieldType::Int64 => builder.add_i64_field(&filter_field.name, FAST),
                FieldType::Bool => builder.add_bool_field(&filter_field.name, FAST),
            };
        }

        // Score field
        builder.add_f64_field("_score", FAST);

        builder.build()
    }
}

#[async_trait]
impl SearchBackend for TantivyBackend {
    async fn create_index(
        &self,
        config: SearchIndexConfig,
    ) -> Result<IndexId> {
        let index_id = IndexId::new();
        let index_dir = self.index_path.join(index_id.to_string());

        std::fs::create_dir_all(&index_dir)?;

        let schema = Self::build_schema(&config);
        let index = Index::create_in_dir(&index_dir, schema.clone())?;

        // 50MB heap size per writer
        let writer = index.writer(50_000_000)?;

        let query_parser = QueryParser::for_index(
            &index,
            vec![schema.get_field(&config.field_name).unwrap()],
        );

        let handle = TantivyIndexHandle {
            index,
            writer,
            schema,
            query_parser,
        };

        self.indexes.write().await.insert(index_id, handle);

        Ok(index_id)
    }

    async fn index_document(
        &self,
        index_id: IndexId,
        doc_id: DocumentId,
        fields: HashMap<String, SearchFieldValue>,
    ) -> Result<()> {
        let indexes = self.indexes.read().await;
        let handle = indexes.get(&index_id).ok_or(Error::IndexNotFound)?;

        let mut doc = Document::default();

        // Add document ID
        let doc_id_field = handle.schema.get_field("doc_id").unwrap();
        doc.add_text(doc_id_field, doc_id.to_string());

        // Add fields
        for (name, value) in fields {
            let field = handle.schema.get_field(&name)
                .ok_or_else(|| Error::UnknownField(name.clone()))?;

            match value {
                SearchFieldValue::Text(t) => doc.add_text(field, t),
                SearchFieldValue::Int(i) => doc.add_i64(field, i),
                SearchFieldValue::Bool(b) => doc.add_bool(field, b),
            }
        }

        handle.writer.add_document(doc)?;

        Ok(())
    }

    async fn search(
        &self,
        index_id: IndexId,
        query: SearchQuery,
    ) -> Result<SearchResults> {
        let indexes = self.indexes.read().await;
        let handle = indexes.get(&index_id).ok_or(Error::IndexNotFound)?;

        let reader = handle.index.reader_builder()
            .reload_policy(ReloadPolicy::OnCommit)
            .try_into()?;

        let searcher = reader.searcher();

        // Build query
        let tantivy_query: Box<dyn Query> = if let Some(filter) = query.filter {
            // Boolean query combining text search with filters
            let text_query = handle.query_parser.parse_query(&query.text)?;
            let filter_query = build_filter_query(&handle.schema, filter)?;

            Box::new(BooleanQuery::new_multiterms_query(vec![
                (Occur::Must, text_query),
                (Occur::Must, filter_query),
            ]))
        } else {
            handle.query_parser.parse_query(&query.text)?
        };

        // Search
        let top_docs = searcher.search(
            &tantivy_query,
            &TopDocs::with_limit(query.limit).and_offset(query.offset),
        )?;

        // Collect results
        let doc_id_field = handle.schema.get_field("doc_id").unwrap();
        let mut results = Vec::new();

        for (score, doc_address) in top_docs {
            let doc = searcher.doc(doc_address)?;
            let doc_id = doc.get_first(doc_id_field)
                .and_then(|v| v.as_text())
                .ok_or(Error::MissingDocId)?;

            results.push(SearchResult {
                doc_id: DocumentId::parse(doc_id)?,
                score: score as f32,
            });
        }

        Ok(SearchResults {
            items: results,
            total: searcher.num_docs() as u64,
        })
    }
}
```

### FTS5 Backend (SQLite)

```rust
// crates/search/src/fts5_backend.rs

/// SQLite FTS5 backend for embedded search
pub struct Fts5Backend {
    pool: SqlitePool,
}

#[async_trait]
impl SearchBackend for Fts5Backend {
    async fn create_index(
        &self,
        config: SearchIndexConfig,
    ) -> Result<IndexId> {
        let index_id = IndexId::new();
        let table_name = format!("search_idx_{}", index_id);

        let conn = self.pool.get().await?;

        // Create FTS5 virtual table
        conn.execute(
            &format!(
                "CREATE VIRTUAL TABLE IF NOT EXISTS {table}
                 USING fts5(
                     content,
                     content_rowid='id',
                     tokenize='porter'
                 )",
                table = table_name
            ),
            [],
        ).await?;

        // Create triggers to sync with main table
        self.create_sync_triggers(&conn, &config.table, &table_name).await?;

        // Backfill existing data
        self.backfill_index(&conn, &config, &table_name).await?;

        Ok(index_id)
    }

    async fn search(
        &self,
        index_id: IndexId,
        query: SearchQuery,
    ) -> Result<SearchResults> {
        let table_name = format!("search_idx_{}", index_id);
        let conn = self.pool.get().await?;

        let sql = format!(
            "SELECT rowid, rank
             FROM {table}
             WHERE {table} MATCH ?1
             ORDER BY rank
             LIMIT ?2 OFFSET ?3",
            table = table_name
        );

        let rows = conn.query_all(
            &sql,
            params![query.text, query.limit, query.offset],
        ).await?;

        let results: Vec<SearchResult> = rows
            .into_iter()
            .map(|row| SearchResult {
                doc_id: DocumentId::from_rowid(row.get::<i64>("rowid")),
                score: row.get::<f64>("rank") as f32,
            })
            .collect();

        Ok(SearchResults {
            items: results,
            total: results.len() as u64, // FTS5 doesn't provide total easily
        })
    }
}
```

### Tokenization Strategies

```rust
/// Tokenizer configuration for search indexes
#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum TokenizerConfig {
    /// Default: Unicode word boundaries, no stemming
    Default,

    /// Porter stemming for English
    PorterStemmer,

    /// Language-specific tokenizer
    Language(LanguageCode),

    /// N-gram tokenizer for autocomplete
    Ngram { min_size: usize, max_size: usize },

    /// Custom tokenizer (for advanced use cases)
    Custom { name: String, config: serde_json::Value },
}

impl TokenizerConfig {
    pub fn to_tantivy_tokenizer(&self) -> TextAnalyzer {
        match self {
            TokenizerConfig::Default => {
                TextAnalyzer::builder(SimpleTokenizer::default())
                    .filter(RemoveLongFilter::limit(40))
                    .filter(LowerCaser)
                    .build()
            }
            TokenizerConfig::PorterStemmer => {
                TextAnalyzer::builder(SimpleTokenizer::default())
                    .filter(RemoveLongFilter::limit(40))
                    .filter(LowerCaser)
                    .filter(Stemmer::new(Language::English))
                    .build()
            }
            TokenizerConfig::Ngram { min_size, max_size } => {
                TextAnalyzer::builder(NgramTokenizer::new(*min_size, *max_size, false))
                    .filter(LowerCaser)
                    .build()
            }
            // ...
        }
    }
}
```

## Vector Search Implementation

### pgvector Backend (PostgreSQL)

```rust
// crates/vector/src/pgvector_backend.rs

pub struct PgVectorBackend {
    pool: PgPool,
}

#[derive(Clone, Debug)]
pub struct PgVectorConfig {
    /// Index type: HNSW or IVF
    pub index_type: VectorIndexType,
    /// Distance metric
    pub metric: DistanceMetric,
    /// HNSW: number of neighbors (default: 16)
    pub hnsw_m: Option<i32>,
    /// HNSW: construction ef (default: 64)
    pub hnsw_ef_construction: Option<i32>,
    /// IVF: number of lists (default: 100)
    pub ivf_lists: Option<i32>,
}

#[async_trait]
impl VectorBackend for PgVectorBackend {
    async fn create_index(
        &self,
        config: VectorIndexConfig,
    ) -> Result<IndexId> {
        let index_id = IndexId::new();
        let table_name = format!("vector_idx_{}", index_id);

        let metric_op = match config.metric {
            DistanceMetric::Cosine => "vector_cosine_ops",
            DistanceMetric::L2 => "vector_l2_ops",
            DistanceMetric::Dot => "vector_ip_ops",
        };

        let conn = self.pool.get().await?;

        // Create table for vectors
        conn.execute(
            &format!(
                "CREATE TABLE IF NOT EXISTS {table} (
                    id TEXT PRIMARY KEY,
                    embedding vector({dims}),
                    metadata JSONB,
                    created_at TIMESTAMP DEFAULT NOW()
                )",
                table = table_name,
                dims = config.dimensions
            ),
            [],
        ).await?;

        // Create index based on type
        match config.index_type {
            VectorIndexType::Hnsw => {
                let m = config.hnsw_m.unwrap_or(16);
                let ef = config.hnsw_ef_construction.unwrap_or(64);

                conn.execute(
                    &format!(
                        "CREATE INDEX IF NOT EXISTS {table}_hnsw_idx
                         ON {table}
                         USING hnsw (embedding {metric_op})
                         WITH (m = {m}, ef_construction = {ef})",
                        table = table_name,
                        metric_op = metric_op,
                        m = m,
                        ef = ef
                    ),
                    [],
                ).await?;
            }
            VectorIndexType::Ivf => {
                let lists = config.ivf_lists.unwrap_or(100);

                conn.execute(
                    &format!(
                        "CREATE INDEX IF NOT EXISTS {table}_ivf_idx
                         ON {table}
                         USING ivfflat (embedding {metric_op})
                         WITH (lists = {lists})",
                        table = table_name,
                        metric_op = metric_op,
                        lists = lists
                    ),
                    [],
                ).await?;
            }
        }

        Ok(index_id)
    }

    async fn search(
        &self,
        index_id: IndexId,
        query: VectorQuery,
    ) -> Result<VectorResults> {
        let table_name = format!("vector_idx_{}", index_id);
        let conn = self.pool.get().await?;

        // Build distance expression based on metric
        let distance_expr = match query.metric {
            DistanceMetric::Cosine => "embedding <=> $1",  // Cosine distance
            DistanceMetric::L2 => "embedding <-> $1",      // L2 distance
            DistanceMetric::Dot => "embedding <#> $1",     // Negative inner product
        };

        // Convert vector to SQL array
        let vector_str = format!(
            "[{}]",
            query.vector.iter().map(|f| f.to_string()).collect::<Vec<_>>().join(",")
        );

        let sql = format!(
            "SELECT id, {distance} as distance, metadata
             FROM {table}
             {filter}
             ORDER BY {distance}
             LIMIT $2",
            table = table_name,
            distance = distance_expr,
            filter = query.filter.map(|f| format!("WHERE {}", f)).unwrap_or_default()
        );

        // Set ef_search for HNSW (higher = more accurate, slower)
        if let Some(ef_search) = query.ef_search {
            conn.execute("SET hnsw.ef_search = $1", &[&ef_search]).await?;
        }

        let rows = conn.query_all(&sql, &[&vector_str, &(query.limit as i64)]).await?;

        let results: Vec<VectorResult> = rows
            .into_iter()
            .map(|row| VectorResult {
                id: DocumentId::parse(row.get("id")),
                score: match query.metric {
                    // Convert distance to score (higher = better)
                    DistanceMetric::Cosine => 1.0 - row.get::<f64>("distance") as f32,
                    DistanceMetric::L2 => -row.get::<f64>("distance") as f32,
                    DistanceMetric::Dot => -row.get::<f64>("distance") as f32,
                },
                metadata: row.get("metadata"),
            })
            .collect();

        Ok(VectorResults {
            items: results,
            total: results.len() as u64,
        })
    }
}
```

### sqlite-vec Backend (SQLite)

```rust
// crates/vector/src/sqlite_vec_backend.rs

pub struct SqliteVecBackend {
    pool: SqlitePool,
}

#[async_trait]
impl VectorBackend for SqliteVecBackend {
    async fn create_index(
        &self,
        config: VectorIndexConfig,
    ) -> Result<IndexId> {
        let index_id = IndexId::new();
        let table_name = format!("vec_idx_{}", index_id);

        let conn = self.pool.get().await?;

        // Load sqlite-vec extension
        conn.execute("SELECT load_extension('vec0')", []).await?;

        // Create virtual table
        conn.execute(
            &format!(
                "CREATE VIRTUAL TABLE IF NOT EXISTS {table}
                 USING vec0(
                     embedding float[{dims}] distance_metric={metric}
                 )",
                table = table_name,
                dims = config.dimensions,
                metric = match config.metric {
                    DistanceMetric::Cosine => "cosine",
                    DistanceMetric::L2 => "l2",
                    DistanceMetric::Dot => "dot",
                }
            ),
            [],
        ).await?;

        Ok(index_id)
    }

    async fn search(
        &self,
        index_id: IndexId,
        query: VectorQuery,
    ) -> Result<VectorResults> {
        let table_name = format!("vec_idx_{}", index_id);
        let conn = self.pool.get().await?;

        let vector_str = format!(
            "[{}]",
            query.vector.iter().map(|f| f.to_string()).collect::<Vec<_>>().join(",")
        );

        let rows = conn.query_all(
            &format!(
                "SELECT rowid, distance
                 FROM {table}
                 WHERE embedding MATCH ?1
                 ORDER BY distance
                 LIMIT ?2",
                table = table_name
            ),
            params![vector_str, query.limit],
        ).await?;

        let results: Vec<VectorResult> = rows
            .into_iter()
            .map(|row| VectorResult {
                id: DocumentId::from_rowid(row.get::<i64>("rowid")),
                score: match query.metric {
                    DistanceMetric::Cosine => 1.0 - row.get::<f64>("distance") as f32,
                    DistanceMetric::L2 => -row.get::<f64>("distance") as f32,
                    DistanceMetric::Dot => row.get::<f64>("distance") as f32,
                },
                metadata: HashMap::new(), // sqlite-vec doesn't store metadata
            })
            .collect();

        Ok(VectorResults {
            items: results,
            total: results.len() as u64,
        })
    }
}
```

### Qdrant Backend (External Service)

```rust
// crates/vector/src/qdrant_backend.rs

use qdrant_client::{
    prelude::*,
    qdrant::{
        vectors_config::Config as VectorConfig,
        CreateCollection,
        Distance,
        VectorParams,
        VectorsConfig,
    },
};

pub struct QdrantBackend {
    client: Qdrant,
}

#[async_trait]
impl VectorBackend for QdrantBackend {
    async fn create_index(
        &self,
        config: VectorIndexConfig,
    ) -> Result<IndexId> {
        let index_id = IndexId::new();
        let collection_name = format!("icing_{}", index_id);

        let distance = match config.metric {
            DistanceMetric::Cosine => Distance::Cosine,
            DistanceMetric::L2 => Distance::Euclid,
            DistanceMetric::Dot => Distance::Dot,
        };

        self.client
            .create_collection(&CreateCollection {
                collection_name,
                vectors_config: Some(VectorsConfig {
                    config: Some(VectorConfig::Params(VectorParams {
                        size: config.dimensions as u64,
                        distance: distance.into(),
                        ..Default::default()
                    })),
                }),
                ..Default::default()
            })
            .await?;

        Ok(index_id)
    }

    async fn search(
        &self,
        index_id: IndexId,
        query: VectorQuery,
    ) -> Result<VectorResults> {
        let collection_name = format!("icing_{}", index_id);

        let search_result = self
            .client
            .search_points(&SearchPoints {
                collection_name,
                vector: query.vector,
                limit: query.limit as u64,
                filter: query.filter.map(convert_filter),
                ..Default::default()
            })
            .await?;

        let results: Vec<VectorResult> = search_result
            .result
            .into_iter()
            .map(|scored_point| VectorResult {
                id: DocumentId::parse(scored_point.id),
                score: scored_point.score,
                metadata: scored_point.payload.into_iter().collect(),
            })
            .collect();

        Ok(VectorResults {
            items: results,
            total: results.len() as u64,
        })
    }
}
```

## Index Lifecycle Management

### Index State Machine

```rust
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize)]
pub enum IndexState {
    /// Index is being created
    Creating,
    /// Backfill is in progress
    Backfilling { progress: BackfillProgress },
    /// Index is ready for queries
    Ready,
    /// Index build failed
    Failed { error: String },
    /// Index is being deleted
    Deleting,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct BackfillProgress {
    pub total_documents: u64,
    pub processed_documents: u64,
    pub estimated_completion: Option<DateTime<Utc>>,
}

impl IndexState {
    pub fn is_queryable(&self) -> bool {
        matches!(self, IndexState::Ready)
    }

    pub fn is_operational(&self) -> bool {
        matches!(self, IndexState::Ready | IndexState::Backfilling { .. })
    }
}
```

### Change Stream Processing

```rust
/// Processes database changes and updates indexes
pub struct IndexChangeProcessor {
    search_service: Arc<SearchIndexService>,
    vector_service: Arc<VectorIndexService>,
    schema_registry: Arc<SchemaRegistry>,
}

impl IndexChangeProcessor {
    pub async fn process_change(&self, change: ChangeEvent) -> Result<()> {
        match change {
            ChangeEvent::Insert { table, id, data } => {
                self.handle_insert(table, id, data).await?;
            }
            ChangeEvent::Update { table, id, old, new } => {
                self.handle_update(table, id, old, new).await?;
            }
            ChangeEvent::Delete { table, id } => {
                self.handle_delete(table, id).await?;
            }
        }
        Ok(())
    }

    async fn handle_insert(
        &self,
        table: TableName,
        id: DocumentId,
        data: RowData,
    ) -> Result<()> {
        // Get indexes for this table
        let indexes = self.schema_registry.get_indexes_for_table(&table).await?;

        for index in indexes {
            match index.index_type {
                IndexType::Search(config) => {
                    let fields = extract_search_fields(&data, &config)?;
                    self.search_service.index_document(index.id, id.clone(), fields).await?;
                }
                IndexType::Vector(config) => {
                    let (vector, metadata) = extract_vector_data(&data, &config)?;
                    self.vector_service.upsert(index.id, id.clone(), vector, metadata).await?;
                }
                _ => {}
            }
        }

        Ok(())
    }

    async fn handle_update(
        &self,
        table: TableName,
        id: DocumentId,
        _old: RowData,
        new: RowData,
    ) -> Result<()> {
        // For updates, delete then re-insert
        self.handle_delete(table.clone(), id.clone()).await?;
        self.handle_insert(table, id, new).await?;
        Ok(())
    }

    async fn handle_delete(&self, table: TableName, id: DocumentId) -> Result<()> {
        let indexes = self.schema_registry.get_indexes_for_table(&table).await?;

        for index in indexes {
            match index.index_type {
                IndexType::Search(_) => {
                    self.search_service.delete_document(index.id, id.clone()).await?;
                }
                IndexType::Vector(_) => {
                    self.vector_service.delete(index.id, id.clone()).await?;
                }
                _ => {}
            }
        }

        Ok(())
    }
}
```

### Backfill Worker

```rust
/// Background worker for index backfills
pub struct IndexBackfillWorker {
    db_pool: PgPool,
    search_service: Arc<SearchIndexService>,
    vector_service: Arc<VectorIndexService>,
}

impl IndexBackfillWorker {
    pub async fn run_backfill(
        &self,
        index_id: IndexId,
        config: IndexConfig,
    ) -> Result<()> {
        // Update state to Backfilling
        self.update_index_state(index_id, IndexState::Backfilling {
            progress: BackfillProgress {
                total_documents: 0,
                processed_documents: 0,
                estimated_completion: None,
            }
        }).await?;

        // Get total count
        let total = self.get_table_count(&config.table).await?;

        // Process in batches
        let batch_size = 1000;
        let mut processed = 0;
        let mut last_id: Option<DocumentId> = None;

        while processed < total {
            let batch = self.fetch_batch(&config.table, last_id.clone(), batch_size).await?;

            if batch.is_empty() {
                break;
            }

            // Index batch
            for (id, data) in &batch {
                self.index_document(index_id, config.clone(), id.clone(), data.clone()).await?;
            }

            processed += batch.len() as u64;
            last_id = batch.last().map(|(id, _)| id.clone());

            // Update progress
            self.update_backfill_progress(index_id, BackfillProgress {
                total_documents: total,
                processed_documents: processed,
                estimated_completion: self.estimate_completion(processed, total),
            }).await?;

            // Small delay to avoid overwhelming the system
            tokio::time::sleep(Duration::from_millis(10)).await;
        }

        // Mark as ready
        self.update_index_state(index_id, IndexState::Ready).await?;

        Ok(())
    }

    async fn fetch_batch(
        &self,
        table: &TableName,
        after_id: Option<DocumentId>,
        limit: usize,
    ) -> Result<Vec<(DocumentId, RowData)>> {
        let conn = self.db_pool.get().await?;

        let sql = if let Some(after) = after_id {
            format!(
                "SELECT * FROM {} WHERE id > $1 ORDER BY id LIMIT $2",
                table
            )
        } else {
            format!(
                "SELECT * FROM {} ORDER BY id LIMIT $1",
                table
            )
        };

        let rows = conn.query_all(&sql, &[&after_id, &(limit as i64)]).await?;

        rows.into_iter()
            .map(|row| Ok((DocumentId::parse(row.get("id"))?, row.into())))
            .collect()
    }
}
```

## Query Planning

### Query Planner Integration

```rust
/// Extends the query planner with search/vector capabilities
pub struct SearchQueryPlanner;

impl SearchQueryPlanner {
    /// Determines if a query can use a search index
    pub fn can_use_search_index(
        &self,
        query: &QueryPlan,
        indexes: &[SearchIndexMetadata],
    ) -> Option<SearchIndexMetadata> {
        // Check if query has a search condition
        let search_condition = query.filters.iter()
            .find(|f| matches!(f.op, FilterOp::Search(_)))?;

        // Find matching index
        indexes.iter()
            .find(|idx| {
                idx.table == query.table &&
                idx.field == search_condition.field
            })
            .cloned()
    }

    /// Determines if a query can use a vector index
    pub fn can_use_vector_index(
        &self,
        query: &QueryPlan,
        indexes: &[VectorIndexMetadata],
    ) -> Option<VectorIndexMetadata> {
        // Check for vector search condition
        let vector_condition = query.filters.iter()
            .find(|f| matches!(f.op, FilterOp::VectorSimilarity { .. }))?;

        indexes.iter()
            .find(|idx| {
                idx.table == query.table &&
                idx.field == vector_condition.field
            })
            .cloned()
    }

    /// Rewrites query plan to use index
    pub fn rewrite_for_search(
        &self,
        plan: QueryPlan,
        search_results: SearchResults,
    ) -> QueryPlan {
        // Replace search filter with ID IN (...) filter
        let doc_ids: Vec<Value> = search_results.items
            .into_iter()
            .map(|r| Value::Text(r.doc_id.to_string()))
            .collect();

        let mut new_plan = plan;

        // Remove search filter
        new_plan.filters.retain(|f| !matches!(f.op, FilterOp::Search(_)));

        // Add ID filter
        new_plan.filters.push(Filter {
            field: "id".to_string(),
            op: FilterOp::In(doc_ids),
        });

        // Preserve original order from search results
        new_plan.order_by = vec![OrderBy {
            field: "_search_score".to_string(),
            direction: OrderDirection::Desc,
        }];

        new_plan
    }
}
```

## Admin API

```rust
/// Admin endpoints for index management
pub struct SearchAdminAPI {
    search_service: Arc<SearchIndexService>,
    vector_service: Arc<VectorIndexService>,
}

impl SearchAdminAPI {
    /// GET /admin/v1/indexes
    pub async fn list_indexes(&self) -> Result<Vec<IndexInfo>> {
        // Implementation
    }

    /// GET /admin/v1/indexes/{id}/status
    pub async fn get_index_status(&self, index_id: IndexId) -> Result<IndexStatus> {
        // Implementation
    }

    /// POST /admin/v1/indexes/{id}/rebuild
    pub async fn rebuild_index(&self, index_id: IndexId) -> Result<()> {
        // Trigger backfill
        // Implementation
    }

    /// POST /admin/v1/indexes/{id}/cancel
    pub async fn cancel_backfill(&self, index_id: IndexId) -> Result<()> {
        // Implementation
    }

    /// DELETE /admin/v1/indexes/{id}
    pub async fn delete_index(&self, index_id: IndexId) -> Result<()> {
        // Implementation
    }
}
```

## Monitoring and Metrics

```rust
/// Metrics for search/vector operations
pub struct SearchMetrics {
    /// Search query latency
    pub search_latency: Histogram,
    /// Search query rate
    pub search_rate: Counter,
    /// Index size in bytes
    pub index_size_bytes: Gauge,
    /// Document count in index
    pub index_document_count: Gauge,
    /// Backfill progress
    pub backfill_progress: Gauge,
    /// Query cache hit rate
    pub cache_hit_rate: Gauge,
}

impl SearchMetrics {
    pub fn record_search(&self, duration: Duration, results: usize) {
        self.search_latency.record(duration.as_millis() as f64);
        self.search_rate.increment(1.0);
    }

    pub fn record_index_update(&self, index_id: IndexId, doc_count: u64) {
        self.index_document_count.set(doc_count as f64);
    }
}
```

## Configuration

```toml
# icing.toml

[search]
# Backend: "tantivy", "fts5", "elasticsearch"
backend = "tantivy"

[search.tantivy]
# Path to store index files
index_path = "./data/search_indexes"
# Writer heap size in MB
writer_heap_mb = 50

[vector]
# Backend: "pgvector", "sqlite-vec", "qdrant", "pinecone"
backend = "pgvector"

[vector.pgvector]
# Default index type: "hnsw" or "ivf"
default_index_type = "hnsw"
# Default HNSW M parameter
default_hnsw_m = 16
# Default ef_construction
default_hnsw_ef_construction = 64

[vector.qdrant]
url = "http://localhost:6333"
api_key = "${QDRANT_API_KEY}"
```
