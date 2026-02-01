# React Hooks Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies React hooks for the Orbit client SDK, providing first-class React integration for queries, mutations, actions, and subscriptions.

## Design Principles

1. **Suspense-First**: Hooks support React Suspense for data fetching
2. **Type Safety**: Full TypeScript support with generated types
3. **Optimistic Updates**: Built-in optimistic UI support
4. **Automatic Cache Management**: Coordinated with the sync client
5. **Server Components**: Support for Next.js App Router and Server Components

## Hook API Reference

### useQuery

Fetch a query with automatic caching and realtime updates.

```typescript
function useQuery<Args, Result>(
  query: QueryReference<Args, Result>,
  args: Args,
  options?: UseQueryOptions
): QueryResult<Result>

interface UseQueryOptions {
  // Disable realtime updates, use cache-only
  cacheOnly?: boolean;
  // Initial data for SSR
  initialData?: Result;
  // Retry configuration
  retry?: boolean | number;
  retryDelay?: number;
  // Called when data changes
  onData?: (data: Result) => void;
  // Called on error
  onError?: (error: Error) => void;
}

interface QueryResult<Result> {
  data: Result | undefined;
  error: Error | null;
  isLoading: boolean;
  isFetching: boolean;
  // Timestamp of last successful fetch
  lastUpdatedAt: number | null;
  // Manually refetch
  refetch: () => Promise<void>;
}
```

**Usage:**

```typescript
import { useQuery } from "@orbit/react";
import { api } from "../orbit/generated";

function ProjectsList() {
  const { data, error, isLoading } = useQuery(
    api.projects.list,
    { limit: 20 }
  );

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <ul>
      {data?.items.map(project => (
        <li key={project.id}>{project.name}</li>
      ))}
    </ul>
  );
}
```

**With Suspense:**

```typescript
function ProjectsPage() {
  return (
    <Suspense fallback={<ProjectsSkeleton />}>
      <ProjectsList />
    </Suspense>
  );
}

function ProjectsList() {
  // Throws promise while loading, caught by Suspense
  const { data } = useQuery(api.projects.list, { limit: 20 }, {
    suspense: true
  });

  return <ul>{data.items.map(...)}</ul>;
}
```

### useMutation

Execute mutations with optimistic updates.

```typescript
function useMutation<Args, Result>(
  mutation: MutationReference<Args, Result>,
  options?: UseMutationOptions<Args, Result>
): MutationResult<Args, Result>

interface UseMutationOptions<Args, Result> {
  // Optimistic update function
  optimisticUpdate?: (
    args: Args,
    currentData: Map<QueryReference<any, any>, any>
  ) => OptimisticPatch[];
  // Rollback on error
  rollbackOnError?: boolean;
  // Called on success
  onSuccess?: (result: Result, args: Args) => void;
  // Called on error
  onError?: (error: Error, args: Args) => void;
  // Invalidate queries after mutation
  invalidateQueries?: QueryReference<any, any>[];
}

interface OptimisticPatch {
  query: QueryReference<any, any>;
  args: any;
  // Update function or replacement value
  update: (current: any) => any;
}

interface MutationResult<Args, Result> {
  mutate: (args: Args) => Promise<Result>;
  mutateAsync: (args: Args) => Promise<Result>;
  isPending: boolean;
  isError: boolean;
  error: Error | null;
  data: Result | undefined;
  reset: () => void;
}
```

**Usage:**

```typescript
function CreateProjectForm() {
  const { mutate, isPending } = useMutation(api.projects.create, {
    optimisticUpdate: (args, currentData) => {
      // Optimistically add to the list
      return [{
        query: api.projects.list,
        args: { limit: 20 },
        update: (current) => ({
          ...current,
          items: [...current.items, { id: "temp", ...args, pending: true }]
        })
      }];
    },
    onSuccess: () => {
      toast.success("Project created!");
    },
    onError: (error) => {
      toast.error(`Failed: ${error.message}`);
    }
  });

  const handleSubmit = (e: FormEvent) => {
    e.preventDefault();
    mutate({ name: projectName });
  };

  return <form onSubmit={handleSubmit}>...</form>;
}
```

### useAction

Execute actions (non-deterministic, side effects allowed).

```typescript
function useAction<Args, Result>(
  action: ActionReference<Args, Result>,
  options?: UseActionOptions<Args, Result>
): ActionResult<Args, Result>

interface UseActionOptions<Args, Result> {
  // Idempotency key for safe retries
  idempotencyKey?: string | ((args: Args) => string);
  onSuccess?: (result: Result, args: Args) => void;
  onError?: (error: Error, args: Args) => void;
}

interface ActionResult<Args, Result> {
  execute: (args: Args) => Promise<Result>;
  executeAsync: (args: Args) => Promise<Result>;
  isPending: boolean;
  isError: boolean;
  error: Error | null;
  data: Result | undefined;
}
```

**Usage:**

```typescript
function SendReportButton({ projectId }: { projectId: string }) {
  const { execute, isPending } = useAction(api.reports.send, {
    idempotencyKey: (args) => `report-${args.projectId}-${Date.now()}`,
    onSuccess: () => toast.success("Report sent!"),
    onError: (err) => toast.error(err.message)
  });

  return (
    <button
      onClick={() => execute({ projectId })}
      disabled={isPending}
    >
      {isPending ? "Sending..." : "Send Report"}
    </button>
  );
}
```

### usePaginatedQuery

Paginated queries with infinite scroll support.

```typescript
function usePaginatedQuery<Args, Result, Cursor>(
  query: PaginatedQueryReference<Args, Result, Cursor>,
  args: Omit<Args, "cursor">,
  options?: UsePaginatedQueryOptions<Args, Result, Cursor>
): PaginatedQueryResult<Result, Cursor>

interface UsePaginatedQueryOptions<Args, Result, Cursor> {
  // Number of items per page
  pageSize?: number;
  // Maximum number of pages to keep in memory
  maxPages?: number;
  // Enable infinite scroll mode
  infiniteScroll?: boolean;
}

interface PaginatedQueryResult<Result, Cursor> {
  data: Result[];
  hasNextPage: boolean;
  hasPreviousPage: boolean;
  isFetchingNextPage: boolean;
  isFetchingPreviousPage: boolean;
  fetchNextPage: () => Promise<void>;
  fetchPreviousPage: () => Promise<void>;
  // All pages combined (for infinite scroll)
  allItems: Result extends { items: infer I } ? I : never;
  // Current page info
  currentPage: number;
  totalPages: number | null;
}
```

**Usage (Pagination):**

```typescript
function PaginatedProjects() {
  const {
    data,
    hasNextPage,
    fetchNextPage,
    isFetchingNextPage
  } = usePaginatedQuery(api.projects.list, { status: "active" }, {
    pageSize: 20
  });

  return (
    <>
      {data?.pages.map(page => (
        page.items.map(project => <ProjectCard key={project.id} project={project} />)
      ))}
      {hasNextPage && (
        <button onClick={fetchNextPage} disabled={isFetchingNextPage}>
          Load More
        </button>
      )}
    </>
  );
}
```

**Usage (Infinite Scroll):**

```typescript
function InfiniteProjects() {
  const { allItems, hasNextPage, fetchNextPage } = usePaginatedQuery(
    api.projects.list,
    { status: "active" },
    { infiniteScroll: true, pageSize: 20 }
  );

  return (
    <InfiniteScroll
      items={allItems}
      hasMore={hasNextPage}
      onLoadMore={fetchNextPage}
      renderItem={(project) => <ProjectCard project={project} />}
    />
  );
}
```

### useSubscription

Low-level subscription hook for custom realtime behavior.

```typescript
function useSubscription<Args, Update>(
  subscription: SubscriptionReference<Args, Update>,
  args: Args,
  handlers: SubscriptionHandlers<Update>
): SubscriptionState

interface SubscriptionHandlers<Update> {
  onUpdate: (update: Update) => void;
  onError?: (error: Error) => void;
  onReconnect?: () => void;
}

interface SubscriptionState {
  isConnected: boolean;
  isReconnecting: boolean;
  error: Error | null;
  // Unsubscribe manually
  unsubscribe: () => void;
}
```

### useAuth

Authentication state and methods.

```typescript
function useAuth(): AuthState

interface AuthState {
  // Current user identity
  user: UserIdentity | null;
  // Loading state (checking token)
  isLoading: boolean;
  // Authenticated state
  isAuthenticated: boolean;
  // Error if auth failed
  error: Error | null;
  // Set auth token (from your auth provider)
  setToken: (token: string | null) => void;
  // Clear auth
  signOut: () => void;
}

interface UserIdentity {
  subject: string;
  issuer: string;
  email?: string;
  name?: string;
  picture?: string;
  // Custom claims from token
  customClaims: Record<string, unknown>;
}
```

**Usage:**

```typescript
function UserMenu() {
  const { user, isAuthenticated, signOut } = useAuth();

  if (!isAuthenticated) {
    return <LoginButton />;
  }

  return (
    <Menu>
      <MenuItem>{user?.name}</MenuItem>
      <MenuItem>{user?.email}</MenuItem>
      <MenuItem onClick={signOut}>Sign Out</MenuItem>
    </Menu>
  );
}
```

### useStorage

File storage operations.

```typescript
function useStorage(): StorageAPI

interface StorageAPI {
  // Generate upload URL
  generateUploadUrl: (options?: UploadOptions) => Promise<string>;
  // Upload file directly
  upload: (file: File, options?: UploadOptions) => Promise<StorageId>;
  // Get download URL
  getUrl: (id: StorageId, options?: UrlOptions) => Promise<string>;
  // Delete file
  delete: (id: StorageId) => Promise<void>;
  // Use upload with progress tracking
  useUpload: (options?: UseUploadOptions) => UploadResult;
}

interface UseUploadOptions {
  onProgress?: (progress: number) => void;
  onSuccess?: (id: StorageId) => void;
  onError?: (error: Error) => void;
}

interface UploadResult {
  upload: (file: File) => Promise<StorageId>;
  isUploading: boolean;
  progress: number;
  error: Error | null;
}
```

**Usage:**

```typescript
function FileUploader() {
  const { upload, isUploading, progress } = useStorage().useUpload({
    onSuccess: (id) => console.log("Uploaded:", id),
    onError: (err) => toast.error(err.message)
  });

  const handleDrop = (files: FileList) => {
    Array.from(files).forEach(file => upload(file));
  };

  return (
    <DropZone onDrop={handleDrop}>
      {isUploading && <Progress value={progress} />}
    </DropZone>
  );
}
```

### useConnectionState

Monitor connection to the backend.

```typescript
function useConnectionState(): ConnectionState

type ConnectionState =
  | { status: "connecting" }
  | { status: "connected"; latencyMs: number }
  | { status: "reconnecting"; attempt: number; nextRetryMs: number }
  | { status: "offline" };
```

## Server Components (Next.js App Router)

### prefetchQuery

Prefetch queries for Server Components.

```typescript
async function prefetchQuery<Args, Result>(
  client: OrbitClient,
  query: QueryReference<Args, Result>,
  args: Args
): Promise<QueryResult<Result>>
```

**Usage:**

```typescript
// app/projects/page.tsx
import { createServerClient } from "@orbit/react/server";
import { api } from "./orbit/generated";
import { ProjectsList } from "./ProjectsList";

export default async function ProjectsPage() {
  const client = createServerClient();
  const initialData = await prefetchQuery(
    client,
    api.projects.list,
    { limit: 20 }
  );

  return <ProjectsList initialData={initialData} />;
}
```

### HydrationBoundary

Hydrate server-fetched data on the client.

```typescript
interface HydrationBoundaryProps {
  children: React.ReactNode;
  state: HydrationState;
}

function HydrationBoundary(props: HydrationBoundaryProps): JSX.Element;
```

## Context Providers

### OrbitProvider

Root provider for the Orbit client.

```typescript
interface OrbitProviderProps {
  children: React.ReactNode;
  client?: OrbitClient;
  // Or create client from config
  url?: string;
  authToken?: string | (() => Promise<string>);
  // WebSocket options
  webSocketOptions?: WebSocketOptions;
  // Cache options
  cacheOptions?: CacheOptions;
}

function OrbitProvider(props: OrbitProviderProps): JSX.Element;
```

**Usage:**

```typescript
// app/layout.tsx or root component
function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <OrbitProvider
      url={process.env.NEXT_PUBLIC_ORBIT_URL}
      authToken={async () => {
        // Get token from your auth provider
        return await getAuthToken();
      }}
      cacheOptions={{
        staleTime: 5000,
        gcTime: 300000
      }}
    >
      {children}
    </OrbitProvider>
  );
}
```

## Generated Types

The CLI generates typed API references:

```typescript
// functions/_generated/api.d.ts (example)
declare const api: {
  projects: {
    list: QueryReference<{ limit: number }, { items: Project[] }>;
    create: MutationReference<{ name: string }, { id: string }>;
    delete: MutationReference<{ id: string }, void>;
  };
  reports: {
    send: ActionReference<{ projectId: string }, { success: boolean }>;
  };
};
```

## Optimistic Updates Deep Dive

### Automatic Rollback

When optimistic updates are applied and the mutation fails:

1. Original data is preserved
2. Optimistic patch is applied immediately
3. On success: patch is confirmed
4. On error: automatic rollback to original

### Query Invalidation

After mutation success, invalidate related queries:

```typescript
const mutation = useMutation(api.projects.create, {
  invalidateQueries: [
    api.projects.list,
    api.dashboard.stats
  ]
});
```

### Optimistic Update Patterns

**Append to List:**
```typescript
optimisticUpdate: (args, data) => [{
  query: api.projects.list,
  args: { limit: 20 },
  update: (list) => ({
    ...list,
    items: [...list.items, { id: "temp-" + Date.now(), ...args }]
  })
}]
```

**Update Item:**
```typescript
optimisticUpdate: (args, data) => [{
  query: api.projects.get,
  args: { id: args.id },
  update: (project) => ({ ...project, ...args.updates })
}]
```

**Remove from List:**
```typescript
optimisticUpdate: (args, data) => [{
  query: api.projects.list,
  args: { limit: 20 },
  update: (list) => ({
    ...list,
    items: list.items.filter(p => p.id !== args.id)
  })
}]
```

## Error Handling

### Error Boundaries

```typescript
import { QueryErrorBoundary } from "@orbit/react";

function App() {
  return (
    <QueryErrorBoundary
      fallback={({ error, reset }) => (
        <ErrorDisplay error={error} onRetry={reset} />
      )}
    >
      <ProjectsPage />
    </QueryErrorBoundary>
  );
}
```

### Retry Strategies

```typescript
const { data, error } = useQuery(api.projects.list, args, {
  retry: 3,
  retryDelay: (attempt) => Math.min(1000 * 2 ** attempt, 30000)
});
```

## DevTools

### OrbitDevTools Component

Visual debugging tool for queries and cache.

```typescript
function OrbitDevTools(): JSX.Element | null;

// Usage in development
function App() {
  return (
    <>
      <Router />
      {process.env.NODE_ENV === "development" && <OrbitDevTools />}
    </>
  );
}
```

Features:
- Query cache inspector
- Active subscriptions list
- Network request timeline
- Mutation history
- Performance metrics

## Implementation Notes

### React Version Support

- React 18.0+ (required for Suspense)
- Next.js 13+ (App Router support)
- TypeScript 5.0+

### Bundle Size

Target bundle sizes:
- Core hooks: ~15kb gzipped
- Full SDK with React: ~25kb gzipped
- DevTools (dev only): ~50kb

### Testing

```typescript
import { renderHook, waitFor } from "@testing-library/react";
import { createTestClient, OrbitProvider } from "@orbit/react/testing";

const testClient = createTestClient({
  queries: {
    "projects:list": () => ({ items: [{ id: "1", name: "Test" }] })
  }
});

const wrapper = ({ children }) => (
  <OrbitProvider client={testClient}>{children}</OrbitProvider>
);

const { result } = renderHook(
  () => useQuery(api.projects.list, { limit: 10 }),
  { wrapper }
);

await waitFor(() => {
  expect(result.current.data).toBeDefined();
});
```
