# ORM Design Inspiration (Diesel, SeaORM, SQLx)

**Status:** Ready for Implementation
**Priority:** Low
**Dependencies:** See document content

This appendix captures ORM design ideas inspired by Diesel, SeaORM, and SQLx.
It is intended as a conceptual reference only and does not include copied code.

## Goals

- Provide a typed query builder with composable filters.
- Allow both compile-time safety and runtime flexibility.
- Support relations and joins with ergonomic APIs.
- Keep the core interface minimal and Rust-first.

## Diesel-Inspired Concepts

- Strongly typed query builder with compile-time validation.
- Schema-driven types and macros for table/column definitions.
- Explicit join methods with typed conditions.
- Query composability via chained methods.

Potential adoption:

- Derive macros that emit table/column types.
- Compile-time validation of query field references.

## SeaORM-Inspired Concepts

- Active Record style for inserts/updates.
- Entity + Model separation for reading vs writing.
- Relation helpers for `belongs_to`, `has_many`, `has_one`.
- Simplified builder for filters/ordering.

Potential adoption:

- Optional active-record layer on top of the base query builder.
- Relation metadata generated from schema.

## SQLx-Inspired Concepts

- Query-first ergonomics (SQL-centric) with compile-time checking.
- Macros to validate SQL against schema.
- Async-first API with runtime connection pooling.

Potential adoption:

- A low-level SQL escape hatch for advanced queries.
- Optional macro-based validation of raw SQL.

## Proposed Icing ORM Shape

### Core Query Builder

```rust
ctx.db.table::<Project>()
  .filter(eq(field!("owner_id"), owner_id))
  .order_by(field!("created_at"), Order::Desc)
  .limit(50)
  .collect()
```

### Relations (Specified)
```rust
Project::belongs_to(User, "owner_id")
User::has_many(Project, "owner_id")
```

### Joins (Specified)
```rust
ctx.db.table::<Project>()
  .join::<User>(Join::Inner, on(field!("owner_id"), field!("users.id")))
  .collect()
```

### Aggregates (Specified)
```rust
ctx.db.table::<Project>().count()
ctx.db.table::<Project>().sum(field!("budget"))
```

## Notes

- The ORM should remain deterministic and cache-friendly.
- ORM APIs must map cleanly to dependency tracking for subscriptions.
- A minimal baseline is preferred; higher-level layers can be optional.

## License and Reuse Policy

- We can reuse ideas and API patterns if licenses permit.
- We must not copy code from other projects.
- Avoid GPL-licensed code or sources with unclear licensing.
- When adopting a pattern, document the source and rationale.
