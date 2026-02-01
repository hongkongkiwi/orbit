# Search and Vector Indexes

**Status:** Partially Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies full-text search and vector similarity search.

## Search Indexes

Search indexes are defined in schema:

```text
table posts {
  content: text
  index by_author (author_id)
  search search_content (field = content, filters = [author_id])
}
```

Queries:

- Search is available in queries only.
- Results are ordered by relevance score.
- Filters can restrict the search space.

Filter constraints (planned):

- Filters are equality-only in v1.
- Filter fields must be indexed or part of the table primary key.
- Filter types: `text`, `uuid`, `int64`, `bool`.

Result shape (planned):

```text
{ items: [Row], scores: [f32], total: optional u64 }
```

Tokenization (planned):

- Default tokenizer is language-agnostic (unicode word breaks).
- Optional per-index language hints for stemming.

## Vector Indexes

Vector indexes enable similarity search over embeddings.

```text
table embeddings {
  vector: bytes
  vector_index by_vector (dimensions = 1536, metric = "cosine")
}
```

Queries:

- Vector search is available in queries only.
- Results are ordered by similarity score.
- Optional filters limit candidate rows.

Filter constraints (planned):

- Filters are equality-only in v1.
- Filter fields must be scalar types (no arrays).

Similarity scores (planned):

- `cosine`: higher is better
- `dot`: higher is better
- `l2`: lower distance is better (scores are negated for sorting)

## Index Lifecycle

- Indexes are created during deployment.
- Large indexes can be staged and backfilled asynchronously.
- Query planning uses indexes where available.

Index states (planned): `building`, `ready`, `failed`.

Backfill behavior (planned):

- New writes are indexed immediately.
- Backfill runs in batches and reports progress.

## SDK API (Specified)
```text
search("posts", "search_content", "rust")
  .filter("author_id", "...")
  .cursor("journal_token")
  .limit(20)

vector_search("embeddings", "by_vector", embedding)
  .filter("category", "docs")
  .cursor("journal_token")
  .limit(10)
```

Search results return a `Page` shape with optional `journal` for pagination.

Filters are equality-only in v1.
