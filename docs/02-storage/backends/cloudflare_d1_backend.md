# Cloudflare D1 Backend Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies Cloudflare D1 as a backend option for edge deployments.

## Overview

Cloudflare D1 is a serverless SQLite database that runs on Cloudflare's edge network. It's ideal for:

- **Edge deployments** - Run database queries close to users
- **Serverless applications** - Pay-per-request pricing
- **Global applications** - Automatic replication to 300+ locations
- **Jamstack/Workers** - Native integration with Cloudflare Workers

## Architecture

### D1 Characteristics

| Feature | D1 Behavior |
|---------|-------------|
| **API** | HTTP-based (via Workers binding) |
| **Location** | Edge nodes (300+ locations) |
| **Consistency** | Strong consistency per-location, eventual globally |
| **Transactions** | Limited support (see below) |
| **Max DB size** | 500MB (beta limit) |
| **Max rows** | No hard limit |
| **SQL dialect** | SQLite 3.x compatible |

### Transaction Limitations

D1 has specific transaction behavior:

```rust
// D1 does not support interactive transactions
// Each query is auto-committed

// ❌ Not supported
BEGIN;
INSERT INTO users (id, name) VALUES ('1', 'Alice');
INSERT INTO profiles (user_id, bio) VALUES ('1', 'Hello');
COMMIT;

// ✅ Workaround: Batch statements
// D1 supports batching multiple statements
let batch = vec![
    "INSERT INTO users (id, name) VALUES ('1', 'Alice')",
    "INSERT INTO profiles (user_id, bio) VALUES ('1', 'Hello')"
];
d1.batch(batch).await?;
```

## D1 Backend Implementation

```rust
// crates/d1/src/lib.rs
use worker::*;

pub struct D1Storage {
    /// D1 database binding
    db: Database,
    /// Prepared statement cache
    statement_cache: Arc<Mutex<HashMap<String, PreparedStatement>>>,
}

impl D1Storage {
    /// Create D1 storage from Workers environment
    pub fn from_env(env: &Env, binding_name: &str) -> Result<Self> {
        let db = env.d1(binding_name)?;
        Ok(Self {
            db,
            statement_cache: Arc::new(Mutex::new(HashMap::new())),
        })
    }
}

#[async_trait]
impl Storage for D1Storage {
    type Transaction = D1Transaction;

    async fn query(&self, sql: &str, params: &[Value]) -> Result<Vec<Row>> {
        let stmt = self.prepare(sql).await?;
        let bound = self.bind_params(stmt, params).await?;
        let result = bound.first(None).await?;
        Self::convert_result(result)
    }

    async fn execute(&self, sql: &str, params: &[Value]) -> Result<u64> {
        let stmt = self.prepare(sql).await?;
        let bound = self.bind_params(stmt, params).await?;
        let result = bound.run().await?;
        Ok(result.meta().changed_db_rows() as u64)
    }
}
```

## Workers Integration

### wrangler.toml Configuration

```toml
# wrangler.toml
name = "my-icing-app"
main = "src/index.ts"
compatibility_date = "2024-01-01"

[[d1_databases]]
binding = "DB"
database_name = "my-app-db"
database_id = "your-database-id"
```

### Worker Entry Point

```typescript
// src/index.ts
import { IcingD1Backend } from "@icing/d1";

export interface Env {
    DB: D1Database;
}

export default {
    async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
        const icing = new IcingD1Backend({
            database: env.DB,
            schema: await getSchema(),
        });
        return icing.handle(request);
    },
};
```

## When to Use D1

✅ **Use D1 for:**
- Edge/serverless deployments
- Global applications with read-heavy workloads
- Applications already on Cloudflare Workers
- Prototyping and small-scale apps

❌ **Don't use D1 for:**
- Large datasets (>500MB per DB)
- Complex multi-statement transactions
- High-write workloads with global replication
