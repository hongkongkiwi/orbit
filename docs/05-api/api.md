# API Surface (Rust + Wasm)

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** Runtime, storage

This document defines the public, stable API for writing server-side functions
in Rust, compiled to Wasm and executed by the backend runtime. The API is
purposefully small, deterministic by default, and designed as an original
implementation.

## Goals

- Provide first-class Rust ergonomics (types, traits, macros, docs).
- Keep query/mutation execution deterministic and cacheable.
- Make host-side behavior explicit and testable.
- Allow actions to perform side effects without breaking determinism for queries.

## Non-goals

- Binary compatibility with any existing product.
- Exact API parity with any third-party system.

## Crates and Modules

- `backend_sdk`: primary API for user code (traits, types, context).
- `backend_macros`: proc-macros for `#[query]`, `#[mutation]`, `#[action]`.
- `backend_types`: shared types used by host and guest (serialization, values).

## Function Kinds

All user-defined functions must be annotated with a macro that declares its
kind and enforces constraints at compile time.

- `#[query]`: read-only, deterministic, cacheable; must not perform IO.
- `#[mutation]`: read/write, deterministic; runs in a transaction.
- `#[action]`: side effects allowed; not cacheable; can call external services.
- `#[http_action]`: inbound HTTP handler; non-deterministic; returns an HTTP response.

## Core Traits

### Function Context

```rust
pub struct Ctx<'a> {
    pub db: Db<'a>,
    pub auth: Auth<'a>,
    pub log: Logger<'a>,
    pub time: Clock<'a>,
    pub env: Env<'a>,
    pub http: Http<'a>, // action-only
    pub storage: Storage<'a>, // action-only
    pub scheduler: Scheduler<'a>, // action-only
    pub search: Search<'a>,
    pub vector: Vector<'a>,
}
```

Notes:
- `Ctx::http` is available only for `#[action]`.
- `Ctx::time` is deterministic for queries/mutations (fixed per call).
- In actions, `db` is read-only; writes must be performed via mutations.

Action-only helpers (planned):

```rust
impl<'a> Ctx<'a> {
    pub async fn run_query(&self, path: &str, args: Value) -> Result<Value>;
    pub async fn run_mutation(&self, path: &str, args: Value) -> Result<Value>;
}
```

### Database Interface

```rust
pub struct Db<'a> { /* opaque */ }

impl<'a> Db<'a> {
    pub fn table<T: Record>(&self) -> Table<'a, T>;
    pub fn get<T: Record>(&self, id: Id<T>) -> Result<Option<T>>;
    pub fn insert<T: Record>(&self, value: T) -> Result<Id<T>>;
    pub fn update<T: Record>(&self, id: Id<T>, value: T) -> Result<()>;
    pub fn patch<T: Record>(&self, id: Id<T>, patch: Patch<T>) -> Result<()>;
    pub fn delete<T: Record>(&self, id: Id<T>) -> Result<()>;
}
```

Notes:
- Write methods are rejected in actions; use `ctx.run_mutation` instead.

### Query Builder

```rust
pub struct Table<'a, T: Record> { /* ... */ }

impl<'a, T: Record> Table<'a, T> {
    pub fn filter(self, expr: Expr) -> Query<'a, T>;
    pub fn order_by(self, field: Field, dir: Order) -> Query<'a, T>;
    pub fn limit(self, n: usize) -> Query<'a, T>;
    pub fn collect(self) -> Result<Vec<T>>;
    // Pagination with a journal token
    pub fn paginate(self, limit: usize, journal: Option<String>) -> Result<Page<T>>;
    // Aggregates
    pub fn count(self) -> Result<i64>;
    pub fn sum(self, field: Field) -> Result<i64>;
    // Projections
    pub fn select<P: Projection>(self) -> Query<'a, P>;
    pub fn select_fields(self, fields: Vec<Field>) -> Query<'a, Row>;
}

pub enum Expr { /* ==, <, and, or, in, etc. */ }
```

### Relations and Joins (Specified)
- Joins are supported via explicit query builder methods.
- Relations are declared in schema with `ref` and used for typed joins.

Example API (planned):

```rust
pub enum Join {
    Inner,
    Left,
}

impl<'a, T: Record> Table<'a, T> {
    pub fn join<U: Record>(self, kind: Join, on: Expr) -> JoinedQuery<'a, T, U>;
}

pub struct JoinedQuery<'a, L: Record, R: Record> { /* ... */ }

impl<'a, L: Record, R: Record> JoinedQuery<'a, L, R> {
    pub fn collect(self) -> Result<Vec<(L, R)>>;
}
```

Example usage:

```rust
let rows = ctx.db.table::<Project>()
    .join::<User>(Join::Inner, eq(field!("owner_id"), field!("users.id")))
    .collect()?;
```

### Aggregates (Specified)
```rust
let count = ctx.db.table::<Project>().count()?;
let total = ctx.db.table::<Project>().sum(field!("budget"))?;
```

Example signature:

```rust
#[query]
pub fn count_projects(ctx: Ctx) -> Result<AggregateResult> {
    let count = ctx.db.table::<Project>().count()?;
    Ok(AggregateResult::count(count))
}
```

### Projections (Specified)
```rust
let rows = ctx.db.table::<Project>()
    .select::<ProjectSummary>()
    .collect()?;
```

Projection types define a static field set:

```rust
#[derive(Projection)]
struct ProjectSummary {
    id: Id<Project>,
    name: String,
}
```

Rules:
- Projection fields must be a subset of the table schema.
- Field types must match exactly; no implicit casting.
- Computed/aliased fields are not supported in v1.
- Dynamic projections can use `select_fields(...)` and return a `Row` map.

### Raw SQL Escape Hatch (Specified)
```rust
#[action]
pub async fn raw_query(ctx: Ctx, sql: String, params: Vec<Value>) -> Result<Rows> {
    ctx.db.raw_sql(sql, params).await
}
```

Raw SQL is only available to actions and must be explicitly enabled per
deployment. Safety checks:

- Parameterized queries only; no string interpolation.
- Single statement per call; multi-statement queries are rejected.
- Read-only by default; writes require explicit allowlist config.
- Statement timeout and row limits are enforced.

### Identity and Auth

```rust
pub struct Auth<'a> { /* opaque */ }

impl<'a> Auth<'a> {
    pub fn user_id(&self) -> Option<String>;
    pub fn token_claim(&self, name: &str) -> Option<String>;
}
```

### Logging and Errors

```rust
pub struct Logger<'a> { /* ... */ }

impl<'a> Logger<'a> {
    pub fn info(&self, msg: &str);
    pub fn warn(&self, msg: &str);
    pub fn error(&self, msg: &str);
}

#[derive(thiserror::Error, Debug)]
pub enum Error {
    #[error("validation error: {0}")]
    Validation(String),
    #[error("not found")]
    NotFound,
    #[error("auth error: {0}")]
    Auth(String),
    #[error("conflict")]
    Conflict,
    #[error("internal error")]
    Internal,
}

pub type Result<T> = std::result::Result<T, Error>;
```

See [errors.md](../12-reference/errors.md) for the wire-level error model.

## Function Macros

### `#[query]`

```rust
use backend_sdk::{Ctx, Result};

#[query]
pub fn list_projects(ctx: Ctx, limit: u32) -> Result<Vec<Project>> {
    ctx.db.table::<Project>()
        .order_by(field!("created_at"), Order::Desc)
        .limit(limit as usize)
        .collect()
}
```

Constraints:
- No outbound HTTP, file IO, randomness, or wall clock access.
- Must complete within a deterministic time budget.

### `#[mutation]`

```rust
#[mutation]
pub fn create_project(ctx: Ctx, input: NewProject) -> Result<Id<Project>> {
    ctx.db.insert(Project::from(input))
}
```

Constraints:
- Runs in a transaction; all writes are atomic.
- Deterministic; no nondeterministic syscalls.

Transaction semantics (planned):

- Mutations run at `serializable` isolation by default.
- Write-write conflicts return `conflict`.

Batch mutation semantics (planned):

- Batch mutations must be explicit (e.g. `create_many`).
- If a batch mutation returns per-item results, failures must be surfaced
  in the return value; the runtime does not partially commit unless the
  mutation explicitly chooses to.

### `#[action]`

```rust
#[action]
pub async fn send_report(ctx: Ctx, id: Id<Project>) -> Result<()> {
    let project = ctx.db.get(id)?.ok_or(Error::NotFound)?;
    ctx.http.post("https://example.com", &project).await?;
    ctx.run_mutation("reports:mark_sent", json!({ "id": id })).await?;
    Ok(())
}
```

Constraints:
- Can perform IO and call external services.
- Not cached; no guarantees on retries.

### `#[http_action]` (Specified)
```rust
#[http_action]
pub async fn stripe_webhook(ctx: Ctx, req: HttpRequest) -> Result<HttpResponse> {
    // ...
}
```

Constraints:
- Inbound HTTP entrypoint.
- Not cached; non-deterministic.

### Action Semantics (Specified)
- Actions may read from the database.
- Actions should not perform multi-statement writes; use mutations for writes.
- Actions are not transactional; partial work may be observable.
- Actions may be retried by the caller; idempotency is recommended.
- `ctx.run_query` and `ctx.run_mutation` preserve the caller's auth scope.
- Actions should set explicit timeouts for outbound HTTP requests.

## Records and Schema Types

```rust
#[derive(Record, Serialize, Deserialize)]
#[table("projects")]
#[index("by_owner", fields = ["owner_id", "created_at"])]
pub struct Project {
    pub id: Id<Project>,
    pub owner_id: String,
    pub name: String,
    pub created_at: i64,
}
```

- `Record` derives serialization and schema metadata.
- `Id<T>` is an opaque typed identifier.

## Serialization and ABI

- Functions use `serde` to serialize inputs/outputs.
- The host calls the Wasm entrypoint with a length-prefixed JSON payload.
- The guest returns a result payload encoded as `Result<T>`.
- A binary encoding (e.g., CBOR) may be added later, gated by ABI versioning.

## Determinism Rules

Applies to queries/mutations:
- No external network calls.
- No system time access except `ctx.time` (fixed per call).
- No randomness (unless provided by host as deterministic input).

## Function Registration

Macros emit a compile-time registry containing:
- Function name and kind
- Argument schema and output schema
- Module path and metadata version

The build tooling packages `module.wasm` + `functions.json` into a deployable
artifact.

Runtime behavior:

- Only functions in `functions.json` are callable.
- Paths not present in the registry are rejected.

## Function Paths and Registry

Functions are addressed by a canonical function path:

- `module:function`
- `component.module:function`

Path construction rules:

- `module` is derived from the Rust module path (segments joined by `.`).
- `function` is the Rust function name.
- The root module is omitted (e.g., `mod projects;` yields `projects:list`).
- Component roots prepend `component.` to the module path.

The function registry (`functions.json`) is the source of truth for:

- Canonical function path
- Function kind (query/mutation/action/http action)
- Argument and result schemas
- ABI version

## Pagination and Journals (Specified)
Queries may opt into pagination and return a journal token:

```rust
pub struct Page<T> {
    pub items: Vec<T>,
    pub journal: Option<String>,
}
```

Journals are opaque tokens returned by the server to resume pagination or to
replay subscriptions after reconnects. The sync protocol uses journals in
`modify_query_set` when available.

Example signature:

```rust
#[query]
pub fn list_posts(ctx: Ctx, limit: usize, journal: Option<String>) -> Result<Page<Post>> {
    // ...
}
```

Example JSON shape:

```text
{ "items": [{ "id": "p1", "title": "Hello" }], "journal": "opaque" }
```

Journal rules (planned):

- Journals are opaque, URL-safe strings (max 4KB).
- Journals expire after a TTL window (default 24h).
- Invalid journals return `validation` with `data.field = "journal"`.

## Versioning and Compatibility

- Function ABI version is encoded in metadata.
- Host rejects modules with unsupported ABI versions.

## Additional Host Modules (Specified)
These APIs are exposed as modules or `Ctx` fields:

- Storage: `storage.generate_url`, `storage.generate_upload_url`,
  `storage.finalize_upload`
- Scheduler: `scheduler.schedule`, `scheduler.cancel`, `scheduler.get_job`
- Search: `search.query`, `search.filter`, `search.limit`
- Vector: `vector.search`, `vector.filter`, `vector.limit`
- Components: `components.exports()` to inspect module exports

See the corresponding docs in this repository.

## Related Specifications

- `runtime.md` - Wasm runtime execution
- `runtime_abi.md` - Wasm host function interface
- `determinism.md` - Determinism rules (single source of truth)
- `errors.md` - Error model and codes
- `sync_protocol.md` - Client/server protocol
- `transaction_semantics.md` - Transaction behavior
- `query_planner.md` - Query optimization
- `result_caching.md` - Query result caching
- `authorization_rbac.md` - Authorization system
- `components.md` - Component system
