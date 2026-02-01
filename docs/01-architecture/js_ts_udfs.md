# JavaScript/TypeScript UDF Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies first-class JavaScript/TypeScript support for Orbit user-defined functions (UDFs), enabling developers to write backend functions in TypeScript alongside or instead of Rust/Wasm.

## Overview

While the primary Orbit runtime uses WebAssembly for deterministic execution, JavaScript/TypeScript UDFs provide:

1. **Familiar Developer Experience** - TypeScript is widely known
2. **Rich Ecosystem** - Access to npm packages
3. **Fast Iteration** - No compile step for development
4. **Dynamic Behavior** - JSON manipulation, regex, etc.

## Architecture

### Dual Runtime Support

```
┌─────────────────────────────────────────────────────────────┐
│                     Gateway/Router                          │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              │                               │
              ▼                               ▼
┌─────────────────────────┐     ┌─────────────────────────────┐
│   Wasm Runtime          │     │   JS Isolate Runtime        │
│   (Rust/wasm32-wasip1)  │     │   (Deno Core / V8)          │
│                         │     │                             │
│   - Deterministic       │     │   - Sandboxed V8 isolate    │
│   - Memory-safe         │     │   - TS transpilation        │
│   - Rust ecosystem      │     │   - npm module support      │
└─────────────────────────┘     └─────────────────────────────┘
              │                               │
              └───────────────┬───────────────┘
                              │
              ┌───────────────┴───────────────┐
              │                               │
              ▼                               ▼
┌─────────────────────────┐     ┌─────────────────────────────┐
│   Query/Mutation        │     │   Action/HTTP Action        │
│   (deterministic)       │     │   (non-deterministic)       │
└─────────────────────────┘     └─────────────────────────────┘
```

### Runtime Selection

Function runtime is determined by:
1. File extension: `.rs` → Wasm, `.ts` → JS
2. Explicit annotation: `#[runtime = "js"]`
3. Project default in `orbit.toml`

```toml
# orbit.toml
[udf]
default_runtime = "typescript"  # or "rust"
```

## File Structure

```
project/
├── functions/                  # TypeScript UDFs
│   ├── _generated/            # Generated types and API
│   ├── projects.ts            # Projects module
│   ├── users.ts               # Users module
│   └── analytics/
│       └── reports.ts         # Nested module
├── functions/                 # Alternative: Rust UDFs
│   └── projects.rs
├── schema.db                  # Schema definition
└── orbit.toml
```

## TypeScript API

### Function Types

```typescript
// functions/projects.ts
import { query, mutation, action, httpAction } from "./_generated/server";
import { v } from "./_generated/validators";

// Query - read-only, cached, realtime
export const list = query({
  args: {
    limit: v.number(),
    status: v.optional(v.string())
  },
  returns: v.object({
    items: v.array(v.ref("projects")),
    cursor: v.optional(v.string())
  }),
  handler: async (ctx, args) => {
    const { db } = ctx;

    let q = db.query("projects")
      .order("desc", "created_at");

    if (args.status) {
      q = q.filter(q.eq("status", args.status));
    }

    const items = await q.take(args.limit);

    return { items };
  }
});

// Mutation - transactional write
export const create = mutation({
  args: {
    name: v.string(),
    ownerId: v.id("users")
  },
  returns: v.id("projects"),
  handler: async (ctx, args) => {
    const { db } = ctx;

    const id = await db.insert("projects", {
      name: args.name,
      ownerId: args.ownerId,
      status: "active",
      createdAt: Date.now()
    });

    return id;
  }
});

// Action - side effects allowed
export const sendNotification = action({
  args: {
    userId: v.id("users"),
    message: v.string()
  },
  returns: v.object({ success: v.boolean() }),
  handler: async (ctx, args) => {
    const { runQuery } = ctx;

    // Call a query from an action
    const user = await runQuery(api.users.get, { id: args.userId });

    // Make external API call
    const response = await fetch("https://api.push-service.com/send", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        token: user.pushToken,
        message: args.message
      })
    });

    return { success: response.ok };
  }
});

// HTTP Action - inbound HTTP handler
export const webhook = httpAction({
  handler: async (ctx, request) => {
    const body = await request.json();

    // Process webhook payload
    await ctx.runMutation(api.events.processWebhook, {
      payload: body
    });

    return new Response(JSON.stringify({ received: true }), {
      status: 200,
      headers: { "Content-Type": "application/json" }
    });
  }
});
```

### Context API

```typescript
// Query/Mutation Context
interface QueryCtx {
  db: DatabaseReader;           // Read operations only
  auth: Auth;                   // Identity info
  log: Logger;                  // Structured logging
}

interface MutationCtx {
  db: DatabaseWriter;           // Read + write operations
  auth: Auth;
  log: Logger;
}

// Action Context
interface ActionCtx {
  runQuery: RunQuery;           // Execute queries
  runMutation: RunMutation;     // Execute mutations
  auth: Auth;
  log: Logger;

  // Action-only APIs
  scheduler: Scheduler;
  storage: Storage;
}

// HTTP Action Context
interface HttpActionCtx extends ActionCtx {
  // Same as ActionCtx
}
```

### Database API

```typescript
// Query operations (available in queries, mutations, actions)
interface DatabaseReader {
  // Get single document by ID
  get<T extends TableName>(
    table: T,
    id: Id<T>
  ): Promise<Document<T> | null>;

  // Query builder
  query<T extends TableName>(table: T): Query<T>;

  // Aggregations
  count(table: TableName, filter?: Filter): Promise<number>;
}

// Write operations (mutations only)
interface DatabaseWriter extends DatabaseReader {
  // Insert new document
  insert<T extends TableName>(
    table: T,
    data: Omit<Document<T>, "_id" | "_creationTime">
  ): Promise<Id<T>>;

  // Replace entire document
  replace<T extends TableName>(
    table: T,
    id: Id<T>,
    data: Document<T>
  ): Promise<void>;

  // Patch (partial update)
  patch<T extends TableName>(
    table: T,
    id: Id<T>,
    data: Partial<Document<T>>
  ): Promise<void>;

  // Delete
  delete<T extends TableName>(table: T, id: Id<T>): Promise<void>;
}

// Query builder
interface Query<T extends TableName> {
  // Filtering
  filter(filter: Filter): Query<T>;

  // Ordering
  order(direction: "asc" | "desc", field: keyof Document<T>): Query<T>;

  // Pagination
  paginate(pageSize: number): PaginatedQuery<T>;

  // Execution
  collect(): Promise<Document<T>[]>;
  first(): Promise<Document<T> | null>;
  unique(): Promise<Document<T>>;  // Throws if not exactly one
  take(n: number): Promise<Document<T>[]>;

  // Cursor-based pagination
  startAfter(cursor: string): Query<T>;
  endBefore(cursor: string): Query<T>;
}

// Paginated query
interface PaginatedQuery<T extends TableName> {
  // Get current page
  getPage(): Promise<{
    page: Document<T>[];
    continueCursor: string;
    isDone: boolean;
  }>;

  // Iterator over all pages
  iterator(): AsyncIterable<Document<T>[]>;
}
```

### Filter API

```typescript
// Filter expression builder
const f = {
  // Equality
  eq: <T>(field: string, value: T) => Filter,

  // Comparison
  lt: <T>(field: string, value: T) => Filter,
  lte: <T>(field: string, value: T) => Filter,
  gt: <T>(field: string, value: T) => Filter,
  gte: <T>(field: string, value: T) => Filter,

  // String operations
  startsWith: (field: string, prefix: string) => Filter,

  // Array operations
  contains: <T>(field: string, value: T) => Filter,  // array contains

  // Logical operators
  and: (...filters: Filter[]) => Filter,
  or: (...filters: Filter[]) => Filter,
  not: (filter: Filter) => Filter
};

// Usage
const activeProjects = await db
  .query("projects")
  .filter(f.and(
    f.eq("status", "active"),
    f.gte("createdAt", lastWeek)
  ))
  .order("desc", "createdAt")
  .take(20);
```

### Auth API

```typescript
interface Auth {
  // Get current user ID (null if not authenticated)
  getUserId(): Promise<Id<"users"> | null>;

  // Get full identity
  getUserIdentity(): Promise<UserIdentity | null>;
}

interface UserIdentity {
  subject: string;
  issuer: string;
  email?: string;
  emailVerified?: boolean;
  name?: string;
  givenName?: string;
  familyName?: string;
  picture?: string;
  nickname?: string;
  // Custom claims
  [key: string]: any;
}
```

### Scheduler API (Actions Only)

```typescript
interface Scheduler {
  // Schedule a one-time job
  runAfter(
    delayMs: number,
    mutation: MutationReference,
    args: any
  ): Promise<JobId>;

  // Schedule at specific time
  runAt(
    timestamp: number,
    mutation: MutationReference,
    args: any
  ): Promise<JobId>;
}
```

### Storage API (Actions Only)

```typescript
interface Storage {
  // Generate upload URL
  generateUploadUrl(options?: {
    contentType?: string;
  }): Promise<string>;

  // Get download URL
  getUrl(storageId: string, options?: {
    expiresIn?: number;  // seconds
  }): Promise<string>;

  // Delete object
  delete(storageId: string): Promise<void>;
}
```

### Logger API

```typescript
interface Logger {
  debug(message: string, data?: Record<string, any>): void;
  info(message: string, data?: Record<string, any>): void;
  warn(message: string, data?: Record<string, any>): void;
  error(message: string, data?: Record<string, any>): void;
}
```

## Validators

Runtime type validation for arguments and returns:

```typescript
import { v } from "./_generated/validators";

// Primitive validators
v.string();           // String
v.number();           // Number
v.boolean();          // Boolean
v.null();             // Null
v.bytes();            // Uint8Array

// Complex validators
v.array(v.string());                    // Array of strings
v.object({ name: v.string() });         // Object with fields
v.record(v.string(), v.number());       // Record/map
v.union(v.string(), v.number());        // Union type
v.optional(v.string());                 // Optional field
v.literal("active");                    // Literal value
v.id("users");                          // Document ID reference
v.ref("projects");                      // Reference to table type

// Usage in function definition
export const create = mutation({
  args: {
    name: v.string(),
    description: v.optional(v.string()),
    tags: v.array(v.string()),
    metadata: v.record(v.string(), v.any()),
    ownerId: v.id("users")
  },
  returns: v.id("projects"),
  handler: async (ctx, args) => {
    // args is fully typed based on validators
    const { name, description, tags, metadata, ownerId } = args;
    // ...
  }
});
```

## Type Generation

### Generated Files

```typescript
// functions/_generated/server.d.ts
export { query, mutation, action, httpAction } from "@orbit/server";

// functions/_generated/api.d.ts
import type { ApiFromModules } from "@orbit/server";
import type * as projects from "../projects.js";
import type * as users from "../users.js";

export type API = ApiFromModules<{
  projects: typeof projects;
  users: typeof users;
}>;

export declare const api: FilterApi<API>;

// functions/_generated/dataModel.d.ts
export type DataModel = {
  projects: {
    _id: string;
    _creationTime: number;
    name: string;
    status: string;
    ownerId: string;
  };
  users: {
    _id: string;
    _creationTime: number;
    email: string;
    name: string;
  };
};

export type Id<T extends keyof DataModel> = string & { __tableName: T };
export type Document<T extends keyof DataModel> = DataModel[T];
```

## Module System

### Internal Module Imports

```typescript
// Import from another module
import { api } from "./_generated/api";

// Use in action to call other functions
export const processProject = action({
  args: { projectId: v.id("projects") },
  handler: async (ctx, args) => {
    // Call a query
    const project = await ctx.runQuery(
      api.projects.get,
      { id: args.projectId }
    );

    // Call a mutation
    await ctx.runMutation(
      api.projects.update,
      { id: args.projectId, status: "processing" }
    );

    // Do external work
    await processExternally(project);

    // Update again
    await ctx.runMutation(
      api.projects.update,
      { id: args.projectId, status: "completed" }
    );
  }
});
```

### NPM Package Imports

```typescript
// Import npm packages (in actions only)
import { z } from "zod";
import { sha256 } from "js-sha256";

export const validateData = action({
  args: { data: v.any() },
  handler: async (ctx, args) => {
    // Use zod for validation
    const schema = z.object({
      email: z.string().email(),
      age: z.number().min(0)
    });

    const result = schema.safeParse(args.data);

    // Use js-sha256
    const hash = sha256(JSON.stringify(args.data));

    return { valid: result.success, hash };
  }
});
```

**Allowed packages in queries/mutations:**
- Built-in validators only
- No npm imports (determinism requirement)

**Allowed packages in actions:**
- Any npm package
- Fetched at deployment time
- Locked to specific versions

## Build Pipeline

### Development Mode

```bash
# Watch mode - fast iteration
orbit dev

# What happens:
# 1. Type check TypeScript
# 2. Bundle with esbuild
# 3. Start local backend
# 4. Hot reload on file changes
```

### Production Build

```bash
orbit deploy

# Build steps:
# 1. Full type checking
# 2. Lint with strict rules
# 3. Bundle with esbuild (minified)
# 4. Tree-shake unused code
# 5. Generate source maps
# 6. Create deployment bundle
```

### Bundle Configuration

```json
// orbit.json (build config)
{
  "nodeVersion": "20",
  "build": {
    "entryPoints": ["functions/**/*.ts"],
    "external": ["@orbit/server"],
    "format": "esm",
    "target": "es2022",
    "minify": true,
    "sourcemap": true
  },
  "lint": {
    "rules": {
      "no-floating-promises": "error",
      "require-auth-check": "warn"
    }
  }
}
```

## Determinism Enforcement

### In Queries/Mutations

Forbidden APIs (throw at runtime):
```typescript
// ❌ Not allowed in queries/mutations
fetch();           // Network access
date.getTime();    // Non-deterministic time
Math.random();     // Non-deterministic random
fs.readFile();     // File system
process.env;       // Environment variables (some)
setTimeout();      // Timers
```

Allowed APIs:
```typescript
// ✅ Allowed in queries/mutations
ctx.db.query();    // Database operations
ctx.auth.getUserId(); // Auth info
ctx.log.info();    // Logging
Date.now();        // But returns deterministic timestamp from ctx
```

### In Actions

All APIs allowed:
```typescript
// ✅ All allowed in actions
fetch();
Math.random();
fs.*;
process.env;
setTimeout();
await import("npm-package");
```

## Testing

### Unit Testing

```typescript
// functions/projects.test.ts
import { test, expect } from "@orbit/testing";
import { api } from "./_generated/api";

test("create project", async ({ ctx }) => {
  const id = await ctx.runMutation(api.projects.create, {
    name: "Test Project",
    ownerId: "user123" as Id<"users">
  });

  expect(id).toBeDefined();

  const project = await ctx.runQuery(api.projects.get, { id });
  expect(project?.name).toBe("Test Project");
});
```

### Integration Testing

```typescript
// tests/integration.test.ts
import { OrbitTestHarness } from "@orbit/testing";

const harness = new OrbitTestHarness()
  .withSchema("./schema.db")
  .withFunctions("./functions");

beforeAll(async () => {
  await harness.start();
});

afterAll(async () => {
  await harness.stop();
});

test("full project workflow", async () => {
  const client = harness.createClient();

  // Create
  const id = await client.mutation("projects:create", {
    name: "Integration Test"
  });

  // Read
  const project = await client.query("projects:get", { id });
  expect(project.name).toBe("Integration Test");

  // Update
  await client.mutation("projects:update", {
    id,
    status: "completed"
  });

  // Verify update
  const updated = await client.query("projects:get", { id });
  expect(updated.status).toBe("completed");
});
```

## Error Handling

### Custom Errors

```typescript
import { OrbitError } from "@orbit/server";

export const getProject = query({
  args: { id: v.id("projects") },
  returns: v.ref("projects"),
  handler: async (ctx, args) => {
    const project = await ctx.db.get("projects", args.id);

    if (!project) {
      throw new OrbitError("Project not found", {
        code: "NOT_FOUND",
        projectId: args.id
      });
    }

    if (project.status === "archived") {
      throw new OrbitError("Project is archived", {
        code: "ARCHIVED",
        archivedAt: project.archivedAt
      });
    }

    return project;
  }
});
```

### Error Types

```typescript
// Built-in error types
throw new OrbitError("message", { data });            // Generic
throw new RateLimitedError("Too many requests");      // Rate limit
throw new AuthError("Unauthorized");                  // Auth failure
throw new ValidationError("Invalid input", errors);   // Validation
```

## Performance Considerations

### Query Optimization

```typescript
// ❌ Bad: Fetch all, filter in memory
const all = await ctx.db.query("projects").collect();
const active = all.filter(p => p.status === "active");

// ✅ Good: Filter at database level
const active = await ctx.db
  .query("projects")
  .filter(q => q.eq("status", "active"))
  .collect();
```

### Pagination

```typescript
// ❌ Bad: Load all items
const items = await ctx.db.query("projects").collect();

// ✅ Good: Paginate
const page = await ctx.db
  .query("projects")
  .paginate(20)
  .getPage();
```

### Action Efficiency

```typescript
// ❌ Bad: N+1 queries
const users = await Promise.all(
  projectIds.map(id =>
    ctx.runQuery(api.users.getByProject, { projectId: id })
  )
);

// ✅ Good: Batch query (custom query)
const users = await ctx.runQuery(
  api.users.getByProjects,
  { projectIds }
);
```

## Migration from Rust/Wasm

### Interop

```rust
// Rust function can call TS function
#[action]
async fn process_data(ctx: Ctx, args: ProcessArgs) -> Result<ProcessResult> {
    // Call TypeScript action
    let result: Value = ctx
        .run_action("analytics:process", json!({ "data": args.data }))
        .await?;

    Ok(serde_json::from_value(result)?)
}
```

```typescript
// TypeScript function can call Rust function
export const processData = action({
  args: { rawData: v.any() },
  handler: async (ctx, args) => {
    // Call Rust query
    const validated = await ctx.runQuery(
      api.validators.validateData,
      { data: args.rawData }
    );

    // Process in TypeScript
    const result = await processInTS(validated);

    return result;
  }
});
```

## Implementation Notes

### V8 Isolate Configuration

```rust
// crates/js_runtime/src/isolate.rs
pub struct JsRuntimeConfig {
    /// Memory limit per isolate (default: 128MB for queries, 256MB for actions)
    pub memory_limit_mb: usize,

    /// CPU time limit (default: 100ms for queries, 5s for actions)
    pub cpu_time_limit_ms: u64,

    /// Enable npm module resolution
    pub enable_npm: bool,

    /// Module cache configuration
    pub module_cache: ModuleCacheConfig,
}
```

### Security Model

- Each UDF runs in isolated V8 context
- No shared state between invocations
- Resource limits enforced (memory, CPU)
- Network access restricted in queries/mutations
- File system access denied in all contexts

### Deployment Bundle Structure

```
deployment.tar.gz
├── functions.js           # Bundled TypeScript
├── functions.json         # Function registry
├── node_modules/          # Vendored npm deps (actions only)
│   └── (tree-shaken)
├── source_maps/           # Debug symbols
└── package.json           # Dependency manifest
```
