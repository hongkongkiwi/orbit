# TanStack Query Integration Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

Integration between Icing client SDK and TanStack Query (React Query) for advanced caching and data synchronization.

## Overview

TanStack Query integration provides:
- Automatic background refetching
- Stale-while-revalidate caching
- Optimistic updates with rollback
- Query invalidation and prefetching
- DevTools support

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     TanStack Query Integration                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐         │
│  │  TanStack Query │    │  Icing Client   │    │  Icing Server   │         │
│  │                 │    │                 │    │                 │         │
│  │ - QueryCache    │◄──▶│ - Sync Client   │◄──▶│ - WebSocket     │         │
│  │ - MutationCache │    │ - Subscriptions │    │ - HTTP API      │         │
│  │ - Focus/Online  │    │ - Optimistic    │    │                 │         │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘         │
│           │                      │                      │                    │
│           ▼                      ▼                      ▼                    │
│    ┌────────────┐         ┌────────────┐         ┌────────────┐           │
│    │  Icing     │         │  Query     │         │  Server    │           │
│    │  Query     │         │  Keys      │         │  State     │           │
│    │  Client    │         │            │         │            │           │
│    │            │         │ - table    │         │ - Tables   │           │
│    │ - useQuery │         │ - filter   │         │ - Indexes  │           │
│    │ - useMutation│       │ - order    │         │ - Subs     │           │
│    └────────────┘         └────────────┘         └────────────┘           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Icing Query Client

```typescript
// icing-query-client.ts

import {
  QueryClient,
  QueryKey,
  QueryObserverOptions,
  MutationOptions,
} from '@tanstack/react-query';
import { IcingClient, QueryRequest, MutationRequest } from '@icing/client';

/**
 * Configuration for Icing Query Client
 */
export interface IcingQueryClientConfig {
  /** Icing client instance */
  icingClient: IcingClient;
  /** TanStack Query client */
  queryClient?: QueryClient;
  /** Default stale time for queries */
  defaultStaleTime?: number;
  /** Default cache time */
  defaultCacheTime?: number;
  /** Enable optimistic updates */
  enableOptimisticUpdates?: boolean;
  /** Query key factory */
  queryKeyFactory?: QueryKeyFactory;
}

/**
 * Query key factory for Icing queries
 */
export interface QueryKeyFactory {
  /** Create key for table query */
  table(table: string, filters?: Record<string, unknown>): QueryKey;
  /** Create key for single document */
  document(table: string, id: string): QueryKey;
  /** Create key for paginated query */
  paginated(table: string, filters: Record<string, unknown>, page: number): QueryKey;
  /** Create key for search */
  search(table: string, query: string, filters?: Record<string, unknown>): QueryKey;
  /** Create key for vector search */
  vector(table: string, vector: number[], filters?: Record<string, unknown>): QueryKey;
}

/**
 * Default query key factory
 */
export const defaultQueryKeyFactory: QueryKeyFactory = {
  table: (table, filters) => ['icing', 'table', table, filters ?? {}],
  document: (table, id) => ['icing', 'document', table, id],
  paginated: (table, filters, page) => ['icing', 'paginated', table, filters, page],
  search: (table, query, filters) => ['icing', 'search', table, query, filters ?? {}],
  vector: (table, vector, filters) => ['icing', 'vector', table, vector.slice(0, 4), filters ?? {}],
};

/**
 * Icing Query Client
 * Wraps TanStack Query with Icing-specific functionality
 */
export class IcingQueryClient {
  private icingClient: IcingClient;
  private queryClient: QueryClient;
  private queryKeyFactory: QueryKeyFactory;
  private enableOptimisticUpdates: boolean;

  constructor(config: IcingQueryClientConfig) {
    this.icingClient = config.icingClient;
    this.queryClient = config.queryClient ?? new QueryClient({
      defaultOptions: {
        queries: {
          staleTime: config.defaultStaleTime ?? 30000, // 30s
          gcTime: config.defaultCacheTime ?? 5 * 60 * 1000, // 5min
          refetchOnWindowFocus: true,
          refetchOnReconnect: true,
          retry: 3,
          retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000),
        },
      },
    });
    this.queryKeyFactory = config.queryKeyFactory ?? defaultQueryKeyFactory;
    this.enableOptimisticUpdates = config.enableOptimisticUpdates ?? true;

    // Set up subscription sync
    this.setupSubscriptionSync();
  }

  /**
   * Get the underlying QueryClient
   */
  getQueryClient(): QueryClient {
    return this.queryClient;
  }

  /**
   * Get the Icing client
   */
  getIcingClient(): IcingClient {
    return this.icingClient;
  }

  /**
   * Execute a query with TanStack Query caching
   */
  async query<T>(
    table: string,
    filters?: Record<string, unknown>,
    options?: QueryObserverOptions<T>
  ): Promise<T> {
    const queryKey = this.queryKeyFactory.table(table, filters);

    return this.queryClient.fetchQuery({
      queryKey,
      queryFn: async () => {
        const request: QueryRequest = {
          table,
          filter: filters,
        };
        return this.icingClient.query<T>(request);
      },
      ...options,
    });
  }

  /**
   * Subscribe to real-time updates for a query
   */
  subscribe<T>(
    table: string,
    filters: Record<string, unknown> | undefined,
    callback: (data: T) => void
  ): () => void {
    const queryKey = this.queryKeyFactory.table(table, filters);

    // Set up Icing subscription
    const unsubscribe = this.icingClient.subscribe<T>(
      table,
      filters,
      (update) => {
        // Update TanStack Query cache
        this.queryClient.setQueryData(queryKey, update);
        callback(update);
      }
    );

    // Also set up TanStack Query observer for initial fetch
    const observer = this.queryClient.getQueryCache().find({ queryKey });
    if (!observer) {
      this.queryClient.prefetchQuery({
        queryKey,
        queryFn: async () => {
          const request: QueryRequest = { table, filter: filters };
          return this.icingClient.query<T>(request);
        },
      });
    }

    return unsubscribe;
  }

  /**
   * Execute a mutation with optimistic updates
   */
  async mutate<T, V>(
    mutationFn: (variables: V) => Promise<T>,
    variables: V,
    options?: {
      optimisticUpdate?: (vars: V, oldData: unknown) => unknown;
      onSuccess?: (data: T, vars: V) => void;
      onError?: (error: Error, vars: V, context: unknown) => void;
      invalidateQueries?: QueryKey[];
    }
  ): Promise<T> {
    return this.queryClient.executeMutation({
      mutationFn: () => mutationFn(variables),
      onMutate: async (vars) => {
        if (!this.enableOptimisticUpdates || !options?.optimisticUpdate) {
          return undefined;
        }

        // Cancel outgoing refetches
        await this.queryClient.cancelQueries();

        // Snapshot previous values
        const previousData = new Map<QueryKey, unknown>();

        // Apply optimistic update
        if (options.invalidateQueries) {
          for (const queryKey of options.invalidateQueries) {
            const query = this.queryClient.getQueryCache().find({ queryKey });
            if (query) {
              previousData.set(queryKey, query.state.data);
              const optimisticData = options.optimisticUpdate(vars, query.state.data);
              this.queryClient.setQueryData(queryKey, optimisticData);
            }
          }
        }

        return { previousData };
      },
      onError: (error, vars, context) => {
        // Rollback on error
        if (context?.previousData) {
          for (const [queryKey, data] of context.previousData) {
            this.queryClient.setQueryData(queryKey, data);
          }
        }
        options?.onError?.(error, vars, context);
      },
      onSuccess: (data, vars) => {
        options?.onSuccess?.(data, vars);

        // Invalidate affected queries
        if (options?.invalidateQueries) {
          for (const queryKey of options.invalidateQueries) {
            this.queryClient.invalidateQueries({ queryKey });
          }
        }
      },
    });
  }

  /**
   * Prefetch queries for faster navigation
   */
  async prefetchQueries(queries: Array<{ table: string; filters?: Record<string, unknown> }>): Promise<void> {
    await Promise.all(
      queries.map(({ table, filters }) =>
        this.queryClient.prefetchQuery({
          queryKey: this.queryKeyFactory.table(table, filters),
          queryFn: async () => {
            const request: QueryRequest = { table, filter: filters };
            return this.icingClient.query(request);
          },
          staleTime: 60000, // 1 minute for prefetched data
        })
      )
    );
  }

  /**
   * Invalidate all queries for a table
   */
  invalidateTable(table: string): void {
    this.queryClient.invalidateQueries({
      predicate: (query) => {
        const key = query.queryKey;
        return (
          Array.isArray(key) &&
          key[0] === 'icing' &&
          (key[2] === table || key[1] === 'document' && key[2] === table)
        );
      },
    });
  }

  /**
   * Set up subscription synchronization
   */
  private setupSubscriptionSync(): void {
    // When Icing receives a real-time update, update TanStack Query cache
    this.icingClient.onSubscriptionUpdate((update) => {
      const { table, documentId, operation, data } = update;

      if (operation === 'delete' && documentId) {
        // Remove from cache
        const queryKey = this.queryKeyFactory.document(table, documentId);
        this.queryClient.removeQueries({ queryKey, exact: true });
      } else if (documentId) {
        // Update document cache
        const queryKey = this.queryKeyFactory.document(table, documentId);
        this.queryClient.setQueryData(queryKey, data);
      }

      // Invalidate table queries (they may contain this document)
      this.queryClient.invalidateQueries({
        predicate: (query) => {
          const key = query.queryKey;
          return (
            Array.isArray(key) &&
            key[0] === 'icing' &&
            key[2] === table &&
            (key[1] === 'table' || key[1] === 'paginated')
          );
        },
      });
    });
  }

  /**
   * Hydrate cache from server state (SSR)
   */
  hydrate(state: unknown): void {
    this.queryClient.hydrate(state);
  }

  /**
   * Dehydrate cache for SSR
   */
  dehydrate(): unknown {
    return this.queryClient.dehydrate();
  }
}
```

## React Hooks

```typescript
// hooks/useIcingQuery.ts

import { useQuery, useQueryClient, UseQueryOptions, QueryKey } from '@tanstack/react-query';
import { useEffect, useCallback, useContext } from 'react';
import { IcingQueryContext } from '../IcingQueryProvider';
import type { QueryFilter, QueryOrder } from '@icing/client';

export interface UseIcingQueryOptions<T> extends Omit<UseQueryOptions<T>, 'queryKey' | 'queryFn'> {
  /** Table name */
  table: string;
  /** Query filters */
  filter?: QueryFilter;
  /** Order by */
  order?: QueryOrder;
  /** Maximum results */
  limit?: number;
  /** Enable real-time subscription */
  subscribe?: boolean;
  /** Custom query key */
  queryKey?: QueryKey;
}

/**
 * React hook for Icing queries with TanStack Query integration
 */
export function useIcingQuery<T = unknown>(options: UseIcingQueryOptions<T>) {
  const { table, filter, order, limit, subscribe = false, queryKey: customKey, ...queryOptions } = options;
  const { client, queryKeyFactory } = useContext(IcingQueryContext);
  const queryClient = useQueryClient();

  const queryKey = customKey ?? queryKeyFactory.table(table, { filter, order, limit });

  const query = useQuery({
    queryKey,
    queryFn: async () => {
      return client.getIcingClient().query<T>({ table, filter, order, limit });
    },
    staleTime: 30000, // 30 seconds
    ...queryOptions,
  });

  // Set up real-time subscription
  useEffect(() => {
    if (!subscribe || !query.data) return;

    const unsubscribe = client.subscribe<T>(table, filter, (update) => {
      queryClient.setQueryData(queryKey, update);
    });

    return unsubscribe;
  }, [subscribe, table, filter, queryKey, client, queryClient]);

  return query;
}

// hooks/useIcingMutation.ts

import { useMutation, useQueryClient, UseMutationOptions } from '@tanstack/react-query';
import { useCallback, useContext } from 'react';
import { IcingQueryContext } from '../IcingQueryProvider';

export interface UseIcingMutationOptions<T, V> extends Omit<UseMutationOptions<T, Error, V>, 'mutationFn'> {
  /** Table being mutated */
  table: string;
  /** Invalidate these queries on success */
  invalidateQueries?: QueryKey[];
  /** Optimistic update function */
  optimisticUpdate?: (variables: V, oldData: unknown) => unknown;
  /** Query keys for optimistic update */
  optimisticQueryKeys?: QueryKey[];
}

/**
 * React hook for Icing mutations with optimistic updates
 */
export function useIcingMutation<T = unknown, V = unknown>(options: UseIcingMutationOptions<T, V>) {
  const { table, invalidateQueries, optimisticUpdate, optimisticQueryKeys, ...mutationOptions } = options;
  const { client } = useContext(IcingQueryContext);
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: async (variables: V) => {
      // This is a placeholder - actual mutation would be passed in
      throw new Error('Mutation function must be provided');
    },
    onMutate: async (variables) => {
      if (!optimisticUpdate || !optimisticQueryKeys) return;

      // Cancel outgoing refetches
      await queryClient.cancelQueries({ queryKey: ['icing', table] });

      // Snapshot previous values
      const previousData = new Map<QueryKey, unknown>();

      // Apply optimistic updates
      for (const queryKey of optimisticQueryKeys) {
        const query = queryClient.getQueryCache().find({ queryKey });
        if (query) {
          previousData.set(queryKey, query.state.data);
          const optimisticData = optimisticUpdate(variables, query.state.data);
          queryClient.setQueryData(queryKey, optimisticData);
        }
      }

      return { previousData };
    },
    onError: (err, variables, context) => {
      // Rollback optimistic updates
      if (context?.previousData) {
        for (const [queryKey, data] of context.previousData) {
          queryClient.setQueryData(queryKey, data);
        }
      }
    },
    onSuccess: () => {
      // Invalidate affected queries
      if (invalidateQueries) {
        for (const queryKey of invalidateQueries) {
          queryClient.invalidateQueries({ queryKey });
        }
      }

      // Always invalidate the table
      client.invalidateTable(table);
    },
    ...mutationOptions,
  });

  return mutation;
}

// hooks/useIcingPaginatedQuery.ts

import { useInfiniteQuery, UseInfiniteQueryOptions } from '@tanstack/react-query';
import { useContext } from 'react';
import { IcingQueryContext } from '../IcingQueryProvider';

export interface UseIcingPaginatedQueryOptions<T>
  extends Omit<UseInfiniteQueryOptions<T>, 'queryKey' | 'queryFn' | 'getNextPageParam'> {
  table: string;
  filter?: QueryFilter;
  order?: QueryOrder;
  pageSize?: number;
}

/**
 * React hook for paginated Icing queries
 */
export function useIcingPaginatedQuery<T extends { cursor?: string; results: unknown[] }>(
  options: UseIcingPaginatedQueryOptions<T>
) {
  const { table, filter, order, pageSize = 10, ...queryOptions } = options;
  const { client, queryKeyFactory } = useContext(IcingQueryContext);

  return useInfiniteQuery({
    queryKey: queryKeyFactory.paginated(table, filter ?? {}, 0),
    queryFn: async ({ pageParam }) => {
      return client.getIcingClient().query<T>({
        table,
        filter,
        order,
        limit: pageSize,
        cursor: pageParam,
      });
    },
    getNextPageParam: (lastPage) => lastPage.cursor,
    initialPageParam: undefined as string | undefined,
    ...queryOptions,
  });
}
```

## React Context Provider

```typescript
// IcingQueryProvider.tsx

import React, { createContext, useMemo, ReactNode } from 'react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { IcingQueryClient, IcingQueryClientConfig } from './icing-query-client';

export interface IcingQueryContextValue {
  client: IcingQueryClient;
  queryKeyFactory: QueryKeyFactory;
}

export const IcingQueryContext = createContext<IcingQueryContextValue | null>(null);

export interface IcingQueryProviderProps {
  children: ReactNode;
  client: IcingQueryClient | IcingQueryClientConfig;
}

export function IcingQueryProvider({ children, client }: IcingQueryProviderProps) {
  const icingClient = useMemo(() => {
    return client instanceof IcingQueryClient ? client : new IcingQueryClient(client);
  }, [client]);

  const contextValue = useMemo(
    () => ({
      client: icingClient,
      queryKeyFactory: icingClient['queryKeyFactory'],
    }),
    [icingClient]
  );

  return (
    <IcingQueryContext.Provider value={contextValue}>
      <QueryClientProvider client={icingClient.getQueryClient()}>
        {children}
      </QueryClientProvider>
    </IcingQueryContext.Provider>
  );
}

/**
 * Hook to access Icing Query context
 */
export function useIcingQueryClient(): IcingQueryClient {
  const context = React.useContext(IcingQueryContext);
  if (!context) {
    throw new Error('useIcingQueryClient must be used within IcingQueryProvider');
  }
  return context.client;
}
```

## Usage Examples

```typescript
// Example: Basic query with subscription
function UserList() {
  const { data: users, isLoading, error } = useIcingQuery<User[]>({
    table: 'users',
    filter: { active: true },
    order: { createdAt: 'desc' },
    subscribe: true, // Enable real-time updates
  });

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <ul>
      {users?.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

// Example: Mutation with optimistic update
function CreateUserForm() {
  const queryClient = useQueryClient();

  const createUser = useIcingMutation<User, CreateUserInput>({
    table: 'users',
    mutationFn: async (input) => {
      return icing.mutations.users.create(input);
    },
    optimisticUpdate: (newUser, oldUsers: User[] = []) => {
      const optimisticUser = {
        id: `temp-${Date.now()}`,
        ...newUser,
        createdAt: new Date().toISOString(),
      };
      return [optimisticUser, ...oldUsers];
    },
    optimisticQueryKeys: [['icing', 'table', 'users', { filter: { active: true } }]],
  });

  const handleSubmit = (input: CreateUserInput) => {
    createUser.mutate(input);
  };

  return (
    <form onSubmit={handleSubmit}>
      {/* Form fields */}
      <button type="submit" disabled={createUser.isPending}>
        {createUser.isPending ? 'Creating...' : 'Create User'}
      </button>
    </form>
  );
}

// Example: Paginated query
function PaginatedPosts() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useIcingPaginatedQuery<PostPage>({
    table: 'posts',
    order: { createdAt: 'desc' },
    pageSize: 20,
  });

  const posts = data?.pages.flatMap(page => page.results) ?? [];

  return (
    <div>
      {posts.map(post => (
        <PostCard key={post.id} post={post} />
      ))}
      {hasNextPage && (
        <button
          onClick={() => fetchNextPage()}
          disabled={isFetchingNextPage}
        >
          {isFetchingNextPage ? 'Loading...' : 'Load More'}
        </button>
      )}
    </div>
  );
}

// Example: Prefetching for navigation
function UserListWithPrefetch() {
  const client = useIcingQueryClient();

  const handleMouseEnter = (userId: string) => {
    // Prefetch user details on hover
    client.prefetchQueries([
      { table: 'users', filters: { id: userId } },
      { table: 'posts', filters: { authorId: userId } },
    ]);
  };

  return (
    <ul>
      {users.map(user => (
        <li
          key={user.id}
          onMouseEnter={() => handleMouseEnter(user.id)}
        >
          <Link to={`/users/${user.id}`}>{user.name}</Link>
        </li>
      ))}
    </ul>
  );
}
```

## DevTools Integration

```typescript
// DevTools setup
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

function App() {
  return (
    <IcingQueryProvider client={icingQueryClient}>
      <Router />
      <ReactQueryDevtools initialIsOpen={false} />
    </IcingQueryProvider>
  );
}
```

## Configuration

```typescript
// Create configured client
const icingQueryClient = new IcingQueryClient({
  icingClient: new IcingClient({
    deploymentUrl: process.env.ICING_DEPLOYMENT_URL,
  }),
  queryClient: new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 60000, // 1 minute
        gcTime: 10 * 60 * 1000, // 10 minutes
        refetchOnWindowFocus: true,
        retry: 3,
      },
    },
  }),
  defaultStaleTime: 60000,
  defaultCacheTime: 10 * 60 * 1000,
  enableOptimisticUpdates: true,
  queryKeyFactory: {
    ...defaultQueryKeyFactory,
    // Custom key factory
    table: (table, filters) => ['my-app', 'icing', table, filters],
  },
});
```

## Package Structure

```
@icing/react-query/
├── src/
│   ├── index.ts                    # Public API exports
│   ├── icing-query-client.ts      # IcingQueryClient class
│   ├── IcingQueryProvider.tsx     # React context provider
│   ├── hooks/
│   │   ├── useIcingQuery.ts       # useIcingQuery hook
│   │   ├── useIcingMutation.ts    # useIcingMutation hook
│   │   ├── useIcingPaginatedQuery.ts
│   │   └── index.ts
│   └── types.ts                   # TypeScript types
├── package.json
└── tsconfig.json
```
