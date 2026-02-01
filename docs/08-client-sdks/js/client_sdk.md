# Client SDK (Frontend + Server)

**Status:** Specified
**Priority:** High
**Dependencies:** Varies by section


This document specifies the client SDK behavior for consuming backend functions
and realtime subscriptions. The goal is a single SDK that can power a full
application frontend with live updates, while also allowing server-to-server
calls.

## Goals

- Simple API for queries, mutations, actions, and subscriptions.
- Realtime updates with deterministic, consistent results.
- Cache and dedupe identical subscriptions across components.
- Pluggable auth with token refresh and identity changes.
- Portable across JS/TS, Rust, and other languages.

## Concepts

- **Function path**: `module:function` or `component.module:function`.
- **Args**: Structured input serialized to JSON (or CBOR) on the wire.
- **Query key**: `(function_path, args_hash, auth_scope, module_version)`.
- **Subscription**: A client interest in a query key.
- **Args hash**: SHA-256 of RFC 8785 canonical JSON for arguments.

## Core API (Language-agnostic)

### Client construction

```text
client = Client({
  url: "https://<deployment>",
  authToken: optional string or async provider,
  onStateChange: optional callback,
  websocket: optional configuration
})
```

### Queries (non-reactive)

```text
result = await client.query("projects:list", { limit: 20 })
```

- Query calls may use HTTP or an existing sync connection.
- Results are deterministic and cacheable.

Aggregate example:

```text
count = await client.query("projects:count", {})
// count = { type: "count", value: 42 }
```

### Mutations

```text
result = await client.mutation("projects:create", { name: "demo" })
```

- Mutations are transactional and deterministic.
- Mutations return once committed.

### Actions

```text
result = await client.action("reports:send", { projectId })
```

- Actions may be retried by the SDK on transient network failures.
- Use idempotency keys for side-effecting actions:

```text
result = await client.action("reports:send", { projectId }, {
  idempotencyKey: "uuid"
})
```

- Actions allow side effects and external IO.
- Actions are not cacheable and may be retried by the caller.
 - The SDK forwards `idempotencyKey` to HTTP headers or sync protocol fields.

Retry policy (planned):

- SDK retries actions only on network failures or `unavailable` errors.
- Action retries are single-attempt by default; callers can opt into more.

### Subscriptions (realtime)

```text
subscription = client.subscribe("projects:list", { limit: 20 })
subscription.onNext((value) => {
  render(value)
})
subscription.onError((err) => {
  showError(err)
})
subscription.unsubscribe()
```

- Subscriptions are powered by the sync protocol over WebSockets.
- Multiple subscribers to the same query key share one server subscription.

## Caching and Deduplication

- The SDK maintains a local query cache keyed by query key.
- Identical query keys share a single server subscription.
- The cache is retained while at least one subscriber exists.
- Optional TTL can be used for non-subscribed cache entries.
- When `module_version` changes, the SDK drops cache and resubscribes.
- When `schema_version` changes, the SDK drops cache and resubscribes.

Cache eviction (planned defaults):

- LRU eviction when the cache exceeds 10k entries.
- TTL for non-subscribed entries: 60s.

## Auth and Identity

- The SDK exposes `setAuth(token)` or an `authToken` provider.
- Updating auth invalidates query keys that depend on auth scope.
- On auth changes, the client re-sends query subscriptions.

Token refresh (planned):

- If a request fails with `auth`, the SDK calls the auth provider to refresh.
- The SDK retries the request once with a fresh token.
- If refresh fails, the SDK transitions to unauthenticated state.

Cache invalidation rules (planned):

- Any auth change invalidates cached queries scoped to the prior token.
- Anonymous queries may be retained if the function is marked public.

## Error Handling

Errors are returned as structured objects (see [errors.md](../../12-reference/errors.md)):

```text
{
  code: "validation" | "auth" | "conflict" | "not_found" | "internal",
  message: string,
  data: optional object
}
```

- Queries can fail with validation or auth errors.
- Mutations and actions return errors per request id.
- Subscription errors do not terminate the connection; they emit error events.

Rate limit handling (planned):

- On `rate_limit`, the SDK respects `Retry-After` before retrying.

## Connection Management

- Connection states: `connecting`, `connected`, `reconnecting`, `offline`.
- The client uses exponential backoff with jitter on reconnect.
- The client automatically replays subscriptions after reconnect.
- Heartbeats keep the connection alive; missed heartbeats trigger reconnect.

Reconnect parameters (planned defaults):

- Initial backoff: 250ms
- Max backoff: 5s
- Jitter: ±20%
- Reset backoff after a successful `server_info`.

## Ordering and Consistency

- Subscription updates are delivered in commit order.
- Each update includes a monotonic state version.
- Clients may briefly observe stale values under load, but will converge.

## Pagination and Journals (Specified)
Paginated queries return an opaque journal token that can be used to resume:

```text
page = await client.query("posts:list", { limit: 20, journal: prevJournal })
// page = { items: [...], journal: "opaque" }
```

Typed example:

```ts
type Page<T> = {
  items: T[];
  journal?: string | null;
};

const page: Page<Post> = await client.query("posts:list", {
  limit: 20,
  journal: prevJournal
});
```

For subscriptions, the SDK stores the latest journal and includes it in
`modify_query_set` after reconnect to resume pagination safely.

The `journal` participates in the args hash; changing it creates a new query key.

Journal rules (planned):

- Journals are opaque, URL-safe strings (max 4KB).
- Journals are scoped to the query key (path + args + auth scope).
- Journals expire after a TTL window (default 24h) or when the underlying query
  is no longer valid due to schema changes.
- Invalid or expired journals return `validation` with `data.field = "journal"`.

## Optional Features

- **Optimistic updates**: local cache updates while a mutation is in flight.
- **Diff updates**: server can send patches instead of full values.
- **Offline queue**: queue mutations while offline and replay on reconnect.

Offline mutation queue (planned):

- Mutations are queued in order while offline.
- The queue is persisted in memory by default; optional disk persistence.
- Failed mutations stop the queue unless `continueOnError` is set.

## Example (TypeScript-style)

```ts
const client = createClient({
  url: "https://demo.example.com",
  authToken: async () => await getToken()
});

const sub = client.subscribe("projects:list", { limit: 10 });
sub.onNext((projects) => render(projects));

await client.mutation("projects:create", { name: "alpha" });
```

## Implementation Notes

- Canonicalize function paths (module + name) before hashing.
- Serialize args deterministically (RFC 8785 JCS) and hash with SHA-256.
- Use stable query ids per unique query key during a connection.
- Keep query results and logs in memory for active subscriptions.

Telemetry (planned):

- SDK telemetry is opt-in by default.
- Users can disable via `telemetry: false` in client config.

## Testing

### Test Coverage Requirements

| Test Type | Target | Files |
|-----------|--------|-------|
| Unit Tests | 90%+ | `packages/sdk/src/**/*.test.ts` |
| Integration Tests | 100% | `packages/sdk/tests/integration/*.test.ts` |
| Browser Tests | Chrome, Firefox, Safari | `packages/sdk/tests/browser/*.test.ts` |
| React Tests | All hooks | `packages/react/src/**/*.test.tsx` |

### Test Requirements

#### Client Construction Tests

| ID | Description | Priority |
|----|-------------|----------|
| SDK-001 | Client created with URL | Required |
| SDK-002 | Client created with auth token | Required |
| SDK-003 | Client created with auth provider | Required |
| SDK-004 | Invalid URL rejected | Required |
| SDK-005 | Default options applied | Required |

#### Query Tests

| ID | Description | Priority |
|----|-------------|----------|
| SDK-006 | Query returns result | Required |
| SDK-007 | Query args serialized correctly | Required |
| SDK-008 | Query result cached | Required |
| SDK-009 | Query error handled | Required |
| SDK-010 | Aggregate queries return correct type | Required |

#### Mutation Tests

| ID | Description | Priority |
|----|-------------|----------|
| SDK-011 | Mutation executes successfully | Required |
| SDK-012 | Mutation args serialized correctly | Required |
| SDK-013 | Mutation error handled | Required |
| SDK-014 | Mutation returns result | Required |

#### Action Tests

| ID | Description | Priority |
|----|-------------|----------|
| SDK-015 | Action executes successfully | Required |
| SDK-016 | Action retry on network failure | Required |
| SDK-017 | Action idempotency key sent | Required |
| SDK-018 | Action error handled | Required |

#### Subscription Tests

| ID | Description | Priority |
|----|-------------|----------|
| SDK-019 | Subscription receives initial result | Required |
| SDK-020 | Subscription receives updates | Required |
| SDK-021 | Multiple subscribers share connection | Required |
| SDK-022 | Unsubscribe stops updates | Required |
| SDK-023 | Subscription error handled | Required |

#### Auth Tests

| ID | Description | Priority |
|----|-------------|----------|
| SDK-024 | Auth token sent with requests | Required |
| SDK-025 | Auth change invalidates cache | Required |
| SDK-026 | Token refresh works | Required |
| SDK-027 | Anonymous requests work | Required |

#### Connection Tests

| ID | Description | Priority |
|----|-------------|----------|
| SDK-028 | WebSocket connects | Required |
| SDK-029 | Reconnect on disconnect | Required |
| SDK-030 | Exponential backoff applied | Required |
| SDK-031 | Heartbeat keeps connection alive | Required |
| SDK-032 | State transitions correct | Required |

#### Cache Tests

| ID | Description | Priority |
|----|-------------|----------|
| SDK-033 | Query results cached | Required |
| SDK-034 | Cache hit returns without network | Required |
| SDK-035 | Cache invalidates on auth change | Required |
| SDK-036 | Cache invalidates on module version change | Required |
| SDK-037 | LRU eviction works | Required |

#### Pagination Tests

| ID | Description | Priority |
|----|-------------|----------|
| SDK-038 | Paginated query returns journal | Required |
| SDK-039 | Load more fetches next page | Required |
| SDK-040 | Journal included in subscription | Required |

### Test Vectors

\`\`\`typescript
// Client configuration test vectors
export const CLIENT_TEST_VECTORS = [
  {
    name: "minimal_config",
    config: { url: "https://api.example.com" },
    shouldSucceed: true,
  },
  {
    name: "with_static_token",
    config: { 
      url: "https://api.example.com",
      authToken: "eyJhbGciOiJSUzI1NiIs..."
    },
    shouldSucceed: true,
  },
  {
    name: "with_token_provider",
    config: {
      url: "https://api.example.com",
      authToken: async () => await getToken()
    },
    shouldSucceed: true,
  },
  {
    name: "invalid_url",
    config: { url: "not-a-url" },
    shouldSucceed: false,
  },
];

// Query test vectors
export const QUERY_TEST_VECTORS = [
  {
    name: "simple_query",
    path: "users:list",
    args: { limit: 10 },
    expectedResult: { items: expect.any(Array) },
  },
  {
    name: "aggregate_query",
    path: "users:count",
    args: {},
    expectedResult: { type: "count", value: expect.any(Number) },
  },
];
\`\`\`

### Example Test Implementations

#### Unit Test: Client Construction

\`\`\`typescript
import { createClient } from "@icing/sdk";

describe("Client", () => {
  /// Test: SDK-001 - Client created with URL
  test("client created with URL", () => {
    const client = createClient({
      url: "https://api.example.com"
    });
    expect(client).toBeDefined();
    expect(client.url).toBe("https://api.example.com");
  });

  /// Test: SDK-003 - Client created with auth provider
  test("client created with auth provider", () => {
    const client = createClient({
      url: "https://api.example.com",
      authToken: async () => "token"
    });
    expect(client).toBeDefined();
  });

  /// Test: SDK-004 - Invalid URL rejected
  test("invalid URL rejected", () => {
    expect(() => {
      createClient({ url: "not-a-url" });
    }).toThrow();
  });
});
\`\`\`

#### Integration Test: Query Flow

\`\`\`typescript
describe("Query", () => {
  /// Test: SDK-006 - Query returns result
  test("query returns result", async () => {
    const client = createTestClient();
    
    const result = await client.query("users:list", { limit: 10 });
    
    expect(result).toBeDefined();
    expect(Array.isArray(result)).toBe(true);
  });

  /// Test: SDK-008 - Query result cached
  test("query result cached", async () => {
    const client = createTestClient();
    
    // First query
    const result1 = await client.query("users:list", { limit: 10 });
    
    // Second query should use cache
    const result2 = await client.query("users:list", { limit: 10 });
    
    expect(result1).toBe(result2); // Same reference
    expect(client.cacheStats.hits).toBe(1);
  });
});
\`\`\`

#### React Hook Test

\`\`\`typescript
import { renderHook, waitFor } from "@testing-library/react";
import { useQuery } from "@icing/react";

describe("useQuery", () => {
  /// Test: SDK-019 - Subscription receives initial result
  test("returns initial result", async () => {
    const { result } = renderHook(() => 
      useQuery("users:list", { limit: 10 })
    );
    
    expect(result.current.isLoading).toBe(true);
    
    await waitFor(() => {
      expect(result.current.data).toBeDefined();
    });
    
    expect(result.current.isLoading).toBe(false);
  });

  /// Test: SDK-020 - Subscription receives updates
  test("receives updates", async () => {
    const { result } = renderHook(() =>
      useQuery("users:list", { limit: 10 })
    );
    
    await waitFor(() => {
      expect(result.current.data).toBeDefined();
    });
    
    const initialData = result.current.data;
    
    // Trigger update
    await mockServer.triggerUpdate("users:list");
    
    await waitFor(() => {
      expect(result.current.data).not.toBe(initialData);
    });
  });
});
\`\`\`

### Mock Implementations

\`\`\`typescript
// Mock sync server for testing
export class MockSyncServer {
  private handlers: Map\<string, Function\> = new Map();
  private connections: Set\<MockConnection\> = new Set();

  registerHandler(path: string, handler: Function) {
    this.handlers.set(path, handler);
  }

  createConnection(): MockConnection {
    const conn = new MockConnection(this);
    this.connections.add(conn);
    return conn;
  }

  broadcast(message: any) {
    this.connections.forEach(conn => conn.receive(message));
  }
}

// Mock connection
export class MockConnection {
  private server: MockSyncServer;
  private subscriptions: Map\<string, any\> = new Map();

  constructor(server: MockSyncServer) {
    this.server = server;
  }

  subscribe(queryId: string, path: string, args: any) {
    this.subscriptions.set(queryId, { path, args });
    // Return initial result
    return this.getInitialResult(path, args);
  }

  unsubscribe(queryId: string) {
    this.subscriptions.delete(queryId);
  }

  receive(message: any) {
    // Handle incoming message
  }
}

// Test client factory
export function createTestClient(options: Partial\<ClientOptions\> = {}) {
  return createClient({
    url: "https://test.example.com",
    transport: "mock",
    ...options,
  });
}
\`\`\`

### Browser Testing

\`\`\`typescript
// Playwright/Cypress tests for browser compatibility
describe("Browser Compatibility", () => {
  test("works in Chrome", async ({ page }) => {
    await page.goto("http://localhost:3000");
    await page.click("button[data-testid='fetch-users']");
    await expect(page.locator("[data-testid='user-list']")).toBeVisible();
  });

  test("works in Firefox", async ({ page }) => {
    // Same test for Firefox
  });

  test("works in Safari", async ({ page }) => {
    // Same test for Safari
  });
});
\`\`\`

### Coverage Exclusions

- Debug logging
- Metrics/telemetry collection
- Test helper utilities
- Type definitions

## Related Specifications

- `react_hooks.md` - React hooks API
- `sync_protocol.md` - WebSocket protocol
- `testing_strategy.md` - Testing standards
