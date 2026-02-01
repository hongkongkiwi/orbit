# Search Infrastructure Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

Production-grade full-text search using a forked Tantivy with custom optimizations for realtime backends.

## Overview

The search infrastructure provides fast, typo-tolerant full-text search with BM25 scoring, built on a customized Tantivy foundation.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Search Infrastructure                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐        │
│   │  Query Parser   │───▶│  Index Manager  │───▶│  Tantivy Core   │        │
│   │                 │    │                 │    │  (Forked)       │        │
│   │ - Tokenization  │    │ - Memory Index  │    │                 │        │
│   │ - Typo Tolerance│    │ - Disk Index    │    │ - Custom Token  │        │
│   │ - Filter Parse  │    │ - Segment Merge │    │ - BM25 Score    │        │
│   └─────────────────┘    └─────────────────┘    └─────────────────┘        │
│           │                      │                      │                    │
│           ▼                      ▼                      ▼                    │
│   ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐        │
│   │ Levenshtein DFA │    │  Index States   │    │  Scoring Engine │        │
│   │                 │    │                 │    │                 │        │
│   │ - 1-typo (≤8c)  │    │ - Backfilling   │    │ - Field Norms   │        │
│   │ - 2-typo (>8c)  │    │ - Backfilled    │    │ - Boost Factors │        │
│   │ - Exact (≤4c)   │    │ - Ready         │    │ - Prefix Match  │        │
│   └─────────────────┘    └─────────────────┘    └─────────────────┘        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Forked Tantivy Modifications

### Repository Setup

```toml
# Cargo.toml
[dependencies]
tantivy = { git = "https://github.com/orbit/tantivy", rev = "<commit-sha>" }
```

### Custom Tokenizer: `orbit_en`

```rust
/// Custom English tokenizer for Orbit
/// Based on SimpleTokenizer with specific filters
pub fn orbit_en() -> TextAnalyzer {
    TextAnalyzer::from(SimpleTokenizer)
        .filter(RemoveLongFilter::limit(32))  // Max 32 chars per term
        .filter(LowerCaser)
    // Note: No stemming - different from standard English tokenizers
}

/// Tokenizer constants
pub const ORBIT_EN_TOKENIZER: &str = "orbit_en";
pub const MAX_TEXT_TERM_LENGTH: usize = 32;
pub const MAX_QUERY_TERMS: usize = 16;
pub const MAX_FILTER_CONDITIONS: usize = 8;
pub const MAX_CANDIDATE_REVISIONS: usize = 1024;
```

### Typo Tolerance with Levenshtein DFA

```rust
use levenshtein_automata::{LevenshteinAutomatonBuilder, Distance};

/// Typo tolerance configuration
pub struct TypoConfig {
    /// Words ≤ 4 chars: exact match only
    pub exact_match_max: usize,
    /// Words ≤ 8 chars: allow 1 typo
    pub one_typo_max: usize,
    /// Words > 8 chars: allow 2 typos
    pub two_typo_max: usize,
}

impl Default for TypoConfig {
    fn default() -> Self {
        Self {
            exact_match_max: 4,
            one_typo_max: 8,
            two_typo_max: usize::MAX,
        }
    }
}

/// Generate Levenshtein DFA for typo-tolerant matching
pub fn build_fuzzy_query(
    term: &str,
    config: &TypoConfig,
) -> Box<dyn Query> {
    let term_len = term.len();

    if term_len <= config.exact_match_max {
        // Exact match only
        Box::new(TermQuery::new(
            Term::from_field_text(Field::from_field_id(0), term),
            IndexRecordOption::Basic,
        ))
    } else {
        let max_edit_distance = if term_len <= config.one_typo_max {
            1
        } else {
            2
        };

        // Build Levenshtein automaton
        let builder = LevenshteinAutomatonBuilder::new(max_edit_distance, true);
        let automaton = builder.build_dfa(term);

        Box::new(FuzzyTermQuery::new(
            automaton,
            max_edit_distance as u8,
            true, // prefix
        ))
    }
}
```

### Custom BM25 Scoring

```rust
/// BM25 scoring with edit distance boosting
pub struct OrbitBM25 {
    /// K1 parameter (term frequency saturation)
    pub k1: f32,
    /// B parameter (document length normalization)
    pub b: f32,
    /// Boost factor for exact matches
    pub exact_boost: f32,
    /// Boost factor for 1-typo matches
    pub one_typo_boost: f32,
    /// Boost factor for 2-typo matches
    pub two_typo_boost: f32,
    /// Boost factor for prefix matches
    pub prefix_boost: f32,
}

impl Default for OrbitBM25 {
    fn default() -> Self {
        Self {
            k1: 1.2,
            b: 0.75,
            exact_boost: 1.0,
            one_typo_boost: 0.5,  // 1/(1+1)
            two_typo_boost: 0.333, // 1/(1+2)
            prefix_boost: 0.5,
        }
    }
}

impl OrbitBM25 {
    /// Calculate score with typo distance penalty
    pub fn score_with_typo(
        &self,
        tf: f32,
        idf: f32,
        field_norm: f32,
        edit_distance: u8,
        is_prefix: bool,
    ) -> f32 {
        let bm25_score = idf * (tf * (self.k1 + 1.0))
            / (tf + self.k1 * (1.0 - self.b + self.b * field_norm));

        // Apply typo boost factor
        let typo_boost = match edit_distance {
            0 => self.exact_boost,
            1 => self.one_typo_boost,
            2 => self.two_typo_boost,
            _ => 0.0, // Should not match beyond 2 typos
        };

        // Apply prefix boost if applicable
        let prefix_multiplier = if is_prefix { self.prefix_boost } else { 1.0 };

        bm25_score * typo_boost * prefix_multiplier
    }
}
```

## Index Management

### Index States

```rust
/// Search index lifecycle states
#[derive(Clone, Debug, Serialize, Deserialize, PartialEq, Eq)]
pub enum IndexState {
    /// Initial backfill in progress
    Backfilling {
        documents_indexed: u64,
        total_documents: u64,
        started_at: DateTime<Utc>,
    },
    /// Backfill complete, building disk index
    Backfilled {
        documents_indexed: u64,
        memory_index: Arc<MemoryIndex>,
    },
    /// Fully operational
    Ready {
        documents_indexed: u64,
        disk_index: Arc<DiskIndex>,
        memory_index: Arc<MemoryIndex>,
    },
    /// Index build failed
    Failed {
        error: String,
        failed_at: DateTime<Utc>,
    },
}

/// In-memory index for recent documents
pub struct MemoryIndex {
    /// Tantivy index in memory
    index: Index,
    /// Number of documents
    doc_count: usize,
    /// Size in bytes
    size_bytes: usize,
    /// Maximum size before flushing to disk
    max_size_bytes: usize,
}

/// On-disk index for historical documents
pub struct DiskIndex {
    /// Tantivy index on disk
    index: Index,
    /// Segment metadata
    segments: Vec<SegmentMeta>,
    /// Total documents
    total_docs: u64,
}
```

### Index Manager

```rust
/// Manages search indexes across tables
pub struct SearchIndexManager {
    /// Storage backend
    storage: Arc<dyn SearchStorage>,
    /// Active indexes by table name
    indexes: RwLock<HashMap<String, Arc<RwLock<IndexState>>>>,
    /// Configuration
    config: SearchConfig,
    /// Segment merger task handle
    merger_handle: Option<JoinHandle<()>>,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct SearchConfig {
    /// Max memory index size before flush (default: 100MB)
    pub memory_index_max_size: usize,
    /// Segment merge threshold
    pub merge_threshold: usize,
    /// Number of indexing threads
    pub indexing_threads: usize,
    /// Batch size for backfills
    pub backfill_batch_size: usize,
}

impl Default for SearchConfig {
    fn default() -> Self {
        Self {
            memory_index_max_size: 100 * 1024 * 1024, // 100MB
            merge_threshold: 10,
            indexing_threads: 2,
            backfill_batch_size: 1000,
        }
    }
}

impl SearchIndexManager {
    /// Create or get existing index for table
    pub async fn get_or_create_index(
        &self,
        table: &str,
        field_config: Vec<SearchFieldConfig>,
    ) -> Result<Arc<RwLock<IndexState>>, SearchError> {
        let mut indexes = self.indexes.write().await;

        if let Some(index) = indexes.get(table) {
            return Ok(index.clone());
        }

        // Create new index
        let index = Arc::new(RwLock::new(
            self.build_index(table, field_config).await?
        ));

        indexes.insert(table.to_string(), index.clone());
        Ok(index)
    }

    /// Build index from existing documents
    async fn build_index(
        &self,
        table: &str,
        field_config: Vec<SearchFieldConfig>,
    ) -> Result<IndexState, SearchError> {
        // Start backfilling
        let total_docs = self.storage.count_documents(table).await?;

        let mut state = IndexState::Backfilling {
            documents_indexed: 0,
            total_documents: total_docs,
            started_at: Utc::now(),
        };

        // Spawn backfill task
        let table = table.to_string();
        let storage = self.storage.clone();
        let config = self.config.clone();

        tokio::spawn(async move {
            Self::run_backfill(table, storage, config, field_config).await;
        });

        Ok(state)
    }

    /// Run backfill process
    async fn run_backfill(
        table: String,
        storage: Arc<dyn SearchStorage>,
        config: SearchConfig,
        field_config: Vec<SearchFieldConfig>,
    ) -> Result<(), SearchError> {
        // Create in-memory index
        let mut schema_builder = Schema::builder();

        // Add document ID field
        schema_builder.add_text_field("_id", STRING | STORED);

        // Add configured fields
        for field in &field_config {
            let text_options = TextOptions::default()
                .set_indexing_options(
                    TextFieldIndexing::default()
                        .set_tokenizer(ORBIT_EN_TOKENIZER)
                        .set_index_option(IndexRecordOption::WithFreqsAndPositions)
                )
                .set_stored(true);

            schema_builder.add_text_field(&field.name, text_options);
        }

        let schema = schema_builder.build();
        let index = Index::create_in_ram(schema.clone());

        let mut index_writer = index.writer(50_000_000)?; // 50MB heap

        // Stream documents and index in batches
        let mut stream = storage.stream_documents(&table, config.backfill_batch_size);

        while let Some(batch) = stream.next().await {
            for doc in batch? {
                let mut tantivy_doc = Document::default();

                // Add document ID
                tantivy_doc.add_text(
                    schema.get_field("_id").unwrap(),
                    &doc.id.to_string()
                );

                // Add searchable fields
                for field in &field_config {
                    if let Some(value) = doc.fields.get(&field.name) {
                        tantivy_doc.add_text(
                            schema.get_field(&field.name).unwrap(),
                            value
                        );
                    }
                }

                index_writer.add_document(tantivy_doc)?;
            }

            index_writer.commit()?;
        }

        // Flush to disk
        index_writer.wait_merging_threads()?;

        Ok(())
    }
}
```

## Query Processing

### Search Query Types

```rust
/// Search query types
#[derive(Clone, Debug, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum SearchQuery {
    /// Match all documents
    MatchAll,
    /// Match documents where field contains term
    Match {
        field: String,
        term: String,
        /// Enable typo tolerance
        fuzzy: bool,
    },
    /// Match phrase (ordered terms)
    MatchPhrase {
        field: String,
        phrase: String,
    },
    /// Boolean combination
    Bool {
        must: Vec<SearchQuery>,
        should: Vec<SearchQuery>,
        must_not: Vec<SearchQuery>,
    },
    /// Filter by field value
    Filter {
        field: String,
        /// Equality filter only in v1
        eq: serde_json::Value,
    },
}

/// Search request
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct SearchRequest {
    /// Table to search
    pub table: String,
    /// Index name
    pub index: String,
    /// Query
    pub query: SearchQuery,
    /// Number of results (1-256, default: 10)
    pub limit: Option<usize>,
    /// Filter conditions (max 8)
    pub filters: Vec<SearchFilter>,
    /// Highlight matches
    pub highlight: Option<HighlightConfig>,
}

/// Search filter
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct SearchFilter {
    pub field: String,
    pub op: FilterOp,
    pub value: serde_json::Value,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum FilterOp {
    Eq,
}

/// Highlight configuration
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct HighlightConfig {
    pub pre_tag: String,
    pub post_tag: String,
    pub max_fragments: usize,
}

impl Default for HighlightConfig {
    fn default() -> Self {
        Self {
            pre_tag: "<mark>".to_string(),
            post_tag: "</mark>".to_string(),
            max_fragments: 3,
        }
    }
}
```

### Query Execution

```rust
/// Execute search query
pub async fn execute_search(
    &self,
    request: SearchRequest,
) -> Result<SearchResults, SearchError> {
    // Validate request
    if request.filters.len() > MAX_FILTER_CONDITIONS {
        return Err(SearchError::TooManyFilters {
            max: MAX_FILTER_CONDITIONS,
            actual: request.filters.len(),
        });
    }

    let limit = request.limit.unwrap_or(10).min(256);

    // Get index
    let index_lock = self.indexes.read().await;
    let index_state = index_lock.get(&request.table)
        .ok_or(SearchError::IndexNotFound(request.table.clone()))?;

    let state = index_state.read().await;

    // Build Tantivy query
    let tantivy_query = self.build_tantivy_query(&request.query, &state)?;

    // Execute search
    let searcher = match &*state {
        IndexState::Ready { disk_index, memory_index, .. } => {
            // Search both indexes and merge results
            let disk_results = self.search_index(
                disk_index,
                &tantivy_query,
                limit,
                &request.filters
            ).await?;

            let memory_results = self.search_index(
                memory_index,
                &tantivy_query,
                limit,
                &request.filters
            ).await?;

            // Merge and deduplicate
            self.merge_results(disk_results, memory_results, limit)
        }
        IndexState::Backfilled { memory_index, .. } => {
            self.search_index(memory_index, &tantivy_query, limit, &request.filters).await?
        }
        IndexState::Backfilling { .. } => {
            return Err(SearchError::IndexNotReady(request.table.clone()));
        }
        IndexState::Failed { error, .. } => {
            return Err(SearchError::IndexFailed(error.clone()));
        }
    };

    // Apply highlighting if requested
    let results = if let Some(highlight_config) = request.highlight {
        self.apply_highlighting(searcher, &request.query, highlight_config).await?
    } else {
        searcher
    };

    Ok(SearchResults {
        hits: results,
        total: results.len(),
        took_ms: 0, // Would measure actual time
    })
}

/// Build Tantivy query from search request
fn build_tantivy_query(
    &self,
    query: &SearchQuery,
    state: &IndexState,
) -> Result<Box<dyn Query>, SearchError> {
    match query {
        SearchQuery::MatchAll => {
            Ok(Box::new(AllQuery))
        }
        SearchQuery::Match { field, term, fuzzy } => {
            let schema = self.get_schema(state)?;
            let field = schema.get_field(field)
                .ok_or(SearchError::FieldNotFound(field.clone()))?;

            if *fuzzy {
                // Use Levenshtein DFA for fuzzy matching
                Ok(build_fuzzy_query(term, &TypoConfig::default()))
            } else {
                // Exact match
                Ok(Box::new(TermQuery::new(
                    Term::from_field_text(field, term),
                    IndexRecordOption::WithFreqsAndPositions,
                )))
            }
        }
        SearchQuery::MatchPhrase { field, phrase } => {
            let schema = self.get_schema(state)?;
            let field = schema.get_field(field)
                .ok_or(SearchError::FieldNotFound(field.clone()))?;

            Ok(Box::new(PhraseQuery::new(vec![
                Term::from_field_text(field, phrase)
            ])))
        }
        SearchQuery::Bool { must, should, must_not } => {
            let mut bool_query = BooleanQuery::default();

            for q in must {
                bool_query.add(self.build_tantivy_query(q, state)?, Occur::Must);
            }
            for q in should {
                bool_query.add(self.build_tantivy_query(q, state)?, Occur::Should);
            }
            for q in must_not {
                bool_query.add(self.build_tantivy_query(q, state)?, Occur::MustNot);
            }

            Ok(Box::new(bool_query))
        }
        SearchQuery::Filter { .. } => {
            // Filters are handled post-search
            Ok(Box::new(AllQuery))
        }
    }
}
```

## Storage Abstraction

```rust
/// Storage backend for search indexes
#[async_trait]
pub trait SearchStorage: Send + Sync {
    /// Count documents in table
    async fn count_documents(&self, table: &str) -> Result<u64, SearchError>;

    /// Stream documents in batches
    fn stream_documents(
        &self,
        table: &str,
        batch_size: usize,
    ) -> Pin<Box<dyn Stream<Item = Result<Vec<SearchDocument>, SearchError>> + Send>>;

    /// Persist index segment
    async fn persist_segment(
        &self,
        table: &str,
        segment_data: &[u8],
    ) -> Result<SegmentId, SearchError>;

    /// Load index segment
    async fn load_segment(
        &self,
        table: &str,
        segment_id: SegmentId,
    ) -> Result<Vec<u8>, SearchError>;
}

/// Search document
#[derive(Clone, Debug)]
pub struct SearchDocument {
    pub id: DocumentId,
    pub fields: HashMap<String, String>,
}
```

## Error Types

```rust
#[derive(Debug, thiserror::Error)]
pub enum SearchError {
    #[error("Index not found: {0}")]
    IndexNotFound(String),

    #[error("Index not ready: {0}")]
    IndexNotReady(String),

    #[error("Index failed: {0}")]
    IndexFailed(String),

    #[error("Field not found: {0}")]
    FieldNotFound(String),

    #[error("Too many filters: max {max}, got {actual}")]
    TooManyFilters { max: usize, actual: usize },

    #[error("Too many query terms: max {max}, got {actual}")]
    TooManyTerms { max: usize, actual: usize },

    #[error("Tantivy error: {0}")]
    Tantivy(#[from] tantivy::error::TantivyError),

    #[error("Storage error: {0}")]
    Storage(String),
}
```

## Admin API

```rust
/// Create search index
pub async fn create_search_index(
    &self,
    table: String,
    fields: Vec<SearchFieldConfig>,
) -> Result<SearchIndexInfo, SearchError> {
    let index = self.manager.get_or_create_index(&table, fields).await?;

    let state = index.read().await;
    Ok(SearchIndexInfo {
        table,
        state: format!("{:?}", *state),
    })
}

/// Get search index status
pub async fn get_search_index_status(
    &self,
    table: &str,
) -> Result<IndexState, SearchError> {
    let indexes = self.manager.indexes.read().await;
    let index = indexes.get(table)
        .ok_or(SearchError::IndexNotFound(table.to_string()))?;

    Ok(index.read().await.clone())
}

/// Delete search index
pub async fn delete_search_index(
    &self,
    table: &str,
) -> Result<(), SearchError> {
    let mut indexes = self.manager.indexes.write().await;
    indexes.remove(table);

    // Clean up persisted segments
    self.storage.delete_index(table).await?;

    Ok(())
}
```
