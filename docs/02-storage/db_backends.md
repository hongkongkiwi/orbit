# Database Backends

**Status:** Specified
**Priority:** High
**Dependencies:** See document content

This document specifies alternate storage backends beyond Postgres.

## Postgres (Primary)

- Full feature set: transactions, indexing, migrations.

## MySQL (Deferred)

- Limited support for advanced indexes.
- Differences in transaction isolation semantics.

## SQLite (Deferred)

- Local dev/testing only.
- No multi-region replication.

## Cloudflare D1 (Deferred)

- Edge-hosted SQLite variant.
- Limited SQL features; no full-text search.
- Requires separate replication strategy for realtime.
