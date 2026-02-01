# Troubleshooting Guide

Common issues and their solutions when developing with Icing.

## Installation Issues

### CLI Installation Fails

**Symptom:**
```
curl: (22) The requested URL returned error: 404
```

**Solutions:**
1. Install via Cargo instead:
   ```bash
   cargo install icing-cli
   ```

2. Build from source:
   ```bash
git clone https://github.com/icing/icing.git
cd icing/crates/cli
cargo install --path .
   ```

### Missing wasm-pack

**Symptom:**
```
Error: wasm-pack not found in PATH
```

**Fix:**
```bash
# macOS
brew install wasm-pack

# Linux
curl https://rustwasm.github.io/wasm-pack/installer/init.sh -sSf | sh

# Windows
npm install -g wasm-pack
```

## Database Connection Problems

### Connection Refused

**Symptom:**
```
Error: Connection refused (os error 61)
```

**Causes & Fixes:**

1. PostgreSQL not running:
   ```bash
   # macOS
   brew services start postgresql@14

   # Linux
   sudo systemctl start postgresql

   # Verify
   pg_isready
   ```

2. Wrong connection string:
   ```toml
   # icing.toml
   [storage.postgres]
   host = "localhost"
   port = 5432
   database = "my_app"
   user = "postgres"
   password = "your_password"  # Check this!
   ```

3. Database doesn't exist:
   ```bash
   createdb my_app
   ```

### Pool Exhausted

**Symptom:**
```
Error: PoolExhausted: unable to get connection from pool
```

**Fix:**
```toml
# icing.toml - Increase pool size
[storage.postgres.pool]
min_connections = 5
max_connections = 200  # Increase from default 100
connection_timeout = "60s"
```

Or check for connection leaks:
- Ensure transactions are committed/rolled back
- Check for long-running queries

## Wasm Compilation Errors

### Build Fails

**Symptom:**
```
error: failed to run custom build command for `icing-functions`
```

**Solutions:**

1. Update wasm-pack:
   ```bash
   cargo install wasm-pack --force
   ```

2. Clear cache:
   ```bash
   rm -rf target/wasm32-unknown-unknown
   wasm-pack build --target web
   ```

3. Check Rust version:
   ```bash
   rustc --version  # Need 1.75+
   rustup update
   ```

### Determinism Violations

**Symptom:**
```
Error: DeterminismViolation: Math.random() not allowed in queries
```

**Fix:**
```typescript
// ❌ Bad - in query
export default query({
  handler: async (ctx) => {
    const random = Math.random();  // Not deterministic!
    return { random };
  },
});

// ✅ Good - use seeded random or ctx.time
export default query({
  handler: async (ctx) => {
    // Use deterministic time
    const timestamp = ctx.time.now();

    // Or seeded random (same input = same output)
    const rng = new SeededRandom(timestamp);
    return { value: rng.next() };
  },
});

// ✅ Good - use action for non-deterministic operations
export default action({
  handler: async (ctx) => {
    const random = Math.random();  // OK in actions
    return { random };
  },
});
```

## Sync Protocol Issues

### WebSocket Connection Fails

**Symptom:**
```
WebSocket connection failed: 403 Forbidden
```

**Causes & Fixes:**

1. Auth token expired:
   ```typescript
   // Client - refresh token
   const client = new IcingClient({
     url: 'ws://localhost:8080',
     tokenProvider: async () => {
       return await refreshToken();  // Implement refresh
     },
   });
   ```

2. CORS issues:
   ```toml
   # icing.toml
   [gateway]
   cors_origins = ["http://localhost:5173", "https://myapp.com"]
   ```

3. Port blocked:
   ```bash
   # Check if port is open
   nc -zv localhost 8080

   # Use different port
   icing dev --port 8081
   ```

### Subscription Not Receiving Updates

**Symptom:** Queries work but real-time updates don't arrive.

**Debugging Steps:**

1. Check WebSocket connection:
   ```typescript
   client.on('connected', () => console.log('Connected'));
   client.on('error', (e) => console.error('WS Error:', e));
   ```

2. Verify LISTEN/NOTIFY (PostgreSQL):
   ```sql
   -- In psql
   LISTEN todos;

   -- Trigger a change
   INSERT INTO todos (id, title) VALUES ('test', 'Test');

   -- Should see notification
   ```

3. Check query determinism:
   ```typescript
   // ❌ Bad - non-deterministic query
   export default query({
     handler: async (ctx) => {
       return {
         data: await ctx.db.query('todos').collect(),
         timestamp: Date.now(),  // Changes every time!
       };
     },
   });

   // ✅ Good - deterministic
   export default query({
     handler: async (ctx) => {
       return {
         data: await ctx.db.query('todos').collect(),
         timestamp: ctx.time.now(),  // Fixed for this query
       };
     },
   });
   ```

## Authentication Problems

### Invalid Token

**Symptom:**
```
Error: InvalidToken: JWT verification failed
```

**Debugging:**

1. Check token format:
   ```bash
   # Decode token header
   echo "eyJhbGc..." | base64 -d

   # Verify with issuer
   curl https://auth.example.com/.well-known/jwks.json
   ```

2. Check clock skew:
   ```bash
   # Sync time
   sudo ntpdate -s time.google.com
   ```

3. Verify config:
   ```toml
   # icing.toml
   [auth]
   jwks_url = "https://auth.example.com/.well-known/jwks.json"
   issuer = "https://auth.example.com"
   audience = "my-app"
   ```

### CORS Errors on Auth

**Symptom:**
```
Access to fetch at 'https://auth.example.com/token' from origin 'http://localhost:5173' has been blocked by CORS policy
```

**Fix:**
```toml
# icing.toml
[auth.cors]
allowed_origins = ["http://localhost:5173"]
allowed_methods = ["GET", "POST", "OPTIONS"]
allowed_headers = ["Authorization", "Content-Type"]
```

## Performance Issues

### Slow Queries

**Symptom:** Queries taking > 1 second.

**Debugging:**

1. Enable query logging:
   ```toml
   # icing.toml
   [logging]
   level = "debug"
   slow_query_threshold = "100ms"
   ```

2. Check indexes:
   ```sql
   -- In PostgreSQL
   EXPLAIN ANALYZE SELECT * FROM todos WHERE user_id = 'abc123';

   -- If Seq Scan, add index:
   CREATE INDEX idx_todos_user_id ON todos((data->>'user_id'));
   ```

3. Check for N+1 queries:
   ```typescript
   // ❌ Bad - N+1 queries
   const todos = await ctx.db.query('todos').collect();
   for (const todo of todos) {
     todo.user = await ctx.db.get('users', todo.user_id);  // N queries!
   }

   // ✅ Good - single join query
   const todos = await ctx.db.query('todos')
     .join('users', 'user_id', 'id')
     .collect();
   ```

### High Memory Usage

**Symptom:** Process using > 1GB RAM.

**Causes & Fixes:**

1. Large result sets:
   ```typescript
   // ❌ Bad - loading everything
   const allData = await ctx.db.query('logs').collect();

   // ✅ Good - pagination
   const page = await ctx.db.query('logs')
     .order('desc')
     .take(100)
     .collect();
   ```

2. Memory leaks in actions:
   ```typescript
   // ❌ Bad - unbounded cache
   const cache = new Map();  // Grows forever!

   // ✅ Good - bounded cache
   import { LRUCache } from 'lru-cache';
   const cache = new LRUCache({ max: 1000 });
   ```

## Migration Errors

### Migration Fails

**Symptom:**
```
Error: Migration failed: column "new_field" does not exist
```

**Fix:**

1. Check migration order:
   ```bash
   icing db status
   icing db migrate --dry-run
   ```

2. Rollback and retry:
   ```bash
   icing db rollback
   # Fix schema
   icing db migrate
   ```

3. Manual intervention (careful!):
   ```bash
   # Mark as applied without running
   icing db mark-applied 001_add_field
   ```

### Schema Drift

**Symptom:** Application expects columns that don't exist.

**Fix:**
```bash
# Generate migration from current state
icing db diff --output schema/migrations/002_fix_drift.sql

# Review before applying
cat schema/migrations/002_fix_drift.sql

# Apply
icing db migrate
```

## Debugging Tools

### Enable Debug Logging

```toml
# icing.toml
[logging]
level = "debug"  # trace, debug, info, warn, error
format = "pretty"  # pretty, json, compact

[logging.filters]
icing_storage = "debug"
icing_sync = "trace"
tokio_postgres = "info"
```

### Trace Requests

```bash
# Enable OpenTelemetry
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
export OTEL_SERVICE_NAME=my-app

icing dev --tracing
```

### Database Inspection

```bash
# Connect to database
icing db console

# Common queries
\dt  # List tables
\d todos  # Describe table
SELECT * FROM _migrations ORDER BY version DESC;
```

### WebSocket Debugging

```bash
# Test WebSocket connection
wscat -c ws://localhost:8080/sync \
  -H "Authorization: Bearer $TOKEN"

# Send subscribe message
{"type": "subscribe", "query": "getTodos", "args": {}}
```

## Error Code Reference

| Error Code | Meaning | Solution |
|-----------|---------|----------|
| `ConnectionRefused` | Database/server not running | Start PostgreSQL/Icing server |
| `PoolExhausted` | Too many concurrent connections | Increase pool size or reduce load |
| `DeterminismViolation` | Non-deterministic code in query | Use `ctx.time` or move to action |
| `UniqueViolation` | Duplicate key | Handle conflict or use upsert |
| `SerializationFailure` | Transaction conflict | Retry with backoff |
| `TokenExpired` | Auth token expired | Refresh token |
| `RateLimited` | Too many requests | Implement backoff or reduce rate |
| `InvalidPlan` | Query plan error | Check query syntax |
| `Timeout` | Query took too long | Add indexes or optimize query |
| `QuotaExceeded` | Resource limit reached | Upgrade plan or optimize usage |

## Getting Help

### Community

- **Discord:** https://discord.gg/icing
- **GitHub Discussions:** https://github.com/icing/icing/discussions
- **Stack Overflow:** Tag with `icing`

### Reporting Bugs

Include:
1. `icing --version`
2. `rustc --version`
3. Contents of `icing.toml`
4. Minimal reproduction steps
5. Full error message with `--debug` flag

```bash
icing dev --debug 2>&1 | tee debug.log
```

### Enterprise Support

Contact support@icing.dev for:
- Priority response times
- Custom feature development
- Training and consulting
- SLA guarantees
