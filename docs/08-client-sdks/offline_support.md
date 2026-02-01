# Offline Support & Sync

**Status:** Specified  
**Priority:** MEDIUM  
**Target:** v0.2  
**Dependencies:** Sync protocol, Client SDK

Offline support enables applications to function without network connectivity by caching data locally and synchronizing changes when the connection is restored. This provides Firebase Firestore-like offline persistence.

## Overview

### Goals

- ✅ Cache subscribed queries locally for offline access
- ✅ Queue mutations while offline for later sync
- ✅ Optimistic updates with rollback on failure
- ✅ Automatic conflict detection and resolution
- ✅ Seamless online/offline transitions

### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Application                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Local      │    │   Mutation   │    │   Conflict   │      │
│  │   Cache      │◄──►│   Queue      │◄──►│   Resolver   │      │
│  │  (IndexedDB) │    │  (Pending)   │    │   (Strategy) │      │
│  └──────┬───────┘    └──────┬───────┘    └──────────────┘      │
│         │                   │                                    │
│         └─────────┬─────────┘                                    │
│                   │                                              │
│            ┌──────┴──────┐                                       │
│            │  Sync       │                                       │
│            │  Engine      │                                       │
│            └──────┬──────┘                                       │
│                   │                                              │
│  ┌────────────────┼────────────────┐                            │
│  │                │                │                            │
│  ▼                ▼                ▼                            │
│ WebSocket    HTTP Fallback    Background Sync                  │
└─────────────────────────────────────────────────────────────────┘
```

## Local Cache

### Storage Backend

| Platform | Storage | Library |
|----------|---------|---------|
| Web | IndexedDB | idb, Dexie.js |
| React Native | AsyncStorage / SQLite | @react-native-async-storage |
| Electron | SQLite | better-sqlite3 |
| Node.js | SQLite | better-sqlite3 |

### Cache Structure

```typescript
interface LocalCache {
  // Query results
  queries: {
    [queryKey: string]: {
      data: unknown;
      timestamp: number;
      ttl: number;
      dependencies: string[];  // Table names
    }
  };
  
  // Document cache (for individual records)
  documents: {
    [tableName: string]: {
      [id: string]: {
        data: unknown;
        timestamp: number;
        version: number;
      }
    }
  };
  
  // Pending mutations
  mutationQueue: PendingMutation[];
  
  // Sync metadata
  syncState: {
    lastSyncAt: number;
    pendingCount: number;
    conflictCount: number;
  };
}

interface PendingMutation {
  id: string;
  timestamp: number;
  mutation: string;
  args: unknown;
  optimisticResult?: unknown;
  retryCount: number;
  maxRetries: number;
  status: 'pending' | 'syncing' | 'failed' | 'conflict';
}
```

### Cache Configuration

```typescript
const client = new IcingClient({
  url: 'https://api.example.com',
  offline: {
    enabled: true,
    
    // Storage configuration
    storage: {
      type: 'indexeddb',  // or 'sqlite', 'asyncstorage'
      dbName: 'icing_cache',
      maxSizeMB: 50,  // Maximum cache size
    },
    
    // Cache policies
    cache: {
      // How long to keep query results
      queryTTL: 24 * 60 * 60 * 1000,  // 24 hours
      
      // Maximum pending mutations
      maxPendingMutations: 100,
      
      // Automatic garbage collection
      gcInterval: 60 * 60 * 1000,  // 1 hour
    },
    
    // Conflict resolution
    conflictStrategy: 'server-wins',  // or 'client-wins', 'merge', 'manual'
    
    // Retry configuration
    retry: {
      maxAttempts: 3,
      backoffMultiplier: 2,
      initialDelayMs: 1000,
    }
  }
});
```

## Optimistic Updates

### How It Works

1. User triggers mutation
2. Apply changes to local cache immediately (optimistic)
3. Show updated UI
4. Send mutation to server
5. If server accepts → keep changes
6. If server rejects → rollback to previous state

### React Hook API

```typescript
import { useMutation } from '@icing/react';

function TodoList() {
  const { data: todos } = useQuery('todos:list', {}, {
    offlineFallback: true  // Use cache when offline
  });
  
  const createTodo = useMutation('todos:create', {
    // Optimistic update function
    optimistic: (args, currentData) => {
      return [...currentData, {
        id: `optimistic-${Date.now()}`,
        title: args.title,
        completed: false,
        _pending: true  // Mark as pending
      }];
    },
    
    // Rollback on error
    onError: (error, args, context) => {
      // Automatic rollback happens
      toast.error('Failed to create todo');
    }
  });
  
  return (
    <div>
      {todos?.map(todo => (
        <div key={todo.id} style={{ opacity: todo._pending ? 0.5 : 1 }}>
          {todo.title}
          {todo._pending && <span>(syncing...)</span>}
        </div>
      ))}
      <button onClick={() => createTodo({ title: 'New todo' })}>
        Add
      </button>
    </div>
  );
}
```

### Mutation Queue

```typescript
class MutationQueue {
  private queue: PendingMutation[] = [];
  private processing = false;
  
  async add(mutation: MutationCall): Promise<void> {
    const pending: PendingMutation = {
      id: generateId(),
      timestamp: Date.now(),
      mutation: mutation.name,
      args: mutation.args,
      retryCount: 0,
      maxRetries: mutation.retryConfig?.maxAttempts ?? 3,
      status: 'pending'
    };
    
    this.queue.push(pending);
    await this.persist();
    
    // Try to process immediately if online
    if (navigator.onLine) {
      this.process();
    }
  }
  
  async process(): Promise<void> {
    if (this.processing || this.queue.length === 0) {
      return;
    }
    
    this.processing = true;
    
    while (this.queue.length > 0) {
      const pending = this.queue[0];
      
      try {
        pending.status = 'syncing';
        await this.executeMutation(pending);
        
        // Success - remove from queue
        this.queue.shift();
        await this.persist();
        
      } catch (error) {
        pending.retryCount++;
        
        if (pending.retryCount >= pending.maxRetries) {
          // Max retries - mark as failed
          pending.status = 'failed';
          this.emit('mutationFailed', pending, error);
          
          // Keep in queue for manual retry
          break;
        }
        
        // Wait before retry
        await sleep(pending.retryCount * 1000);
      }
    }
    
    this.processing = false;
  }
  
  private async executeMutation(pending: PendingMutation): Promise<void> {
    const result = await this.client.mutation(
      pending.mutation,
      pending.args
    );
    
    // Update local cache with server result
    await this.updateCache(pending, result);
  }
}
```

## Conflict Resolution

### Conflict Types

| Type | Description | Example |
|------|-------------|---------|
| **Offline-Offline** | Two offline clients modify same data | User A and B both edit todo offline |
| **Offline-Online** | Offline client conflicts with online change | User A edits offline, User B edits online |
| **Optimistic-Real** | Optimistic update differs from server result | Server rejected or modified the change |

### Resolution Strategies

```typescript
type ConflictStrategy = 
  | 'server-wins'      // Always use server version (default)
  | 'client-wins'      // Always use local version
  | 'last-write-wins'  // Use the most recent timestamp
  | 'merge'            // Automatic merge (if possible)
  | 'manual';          // Application handles it
```

### Server-Wins (Default)

```typescript
// Client sends mutation
const result = await client.mutation('todos:update', {
  id: 'todo-1',
  title: 'My updated title'
});

// Server responds with actual state
// If conflict, server state wins
{
  id: 'todo-1',
  title: 'Server version',  // Different from what client sent
  _version: 5  // Version for conflict detection
}

// Client automatically updates cache
```

### Manual Resolution

```typescript
const updateTodo = useMutation('todos:update', {
  conflictStrategy: 'manual',
  
  onConflict: (serverData, localData, mutation) => {
    // Show conflict resolution UI
    showConflictDialog({
      serverVersion: serverData,
      localVersion: localData,
      onResolve: (resolution) => {
        if (resolution === 'server') {
          updateTodo.acceptServer();
        } else if (resolution === 'local') {
          updateTodo.retryWithOverride(localData);
        } else if (resolution === 'merge') {
          updateTodo.retryWithOverride({
            ...serverData,
            title: localData.title  // Keep local title
          });
        }
      }
    });
  }
});
```

### Automatic Merge

For simple objects, automatic merge is possible:

```typescript
function autoMerge(server: Todo, local: Todo): Todo {
  // If different fields changed, merge them
  if (server.completed !== local.completed && 
      server.title === local.title) {
    return { ...local, completed: server.completed };
  }
  
  if (server.title !== local.title && 
      server.completed === local.completed) {
    return { ...server, title: local.title };
  }
  
  // Same field changed - can't auto-merge
  throw new ConflictError('Cannot auto-merge');
}
```

## Connection Management

### Detecting Online/Offline

```typescript
class ConnectionManager {
  private isOnline = navigator.onLine;
  private reconnectAttempts = 0;
  
  constructor(private client: IcingClient) {
    window.addEventListener('online', () => this.handleOnline());
    window.addEventListener('offline', () => this.handleOffline());
    
    // Periodic connectivity check
    setInterval(() => this.checkConnectivity(), 30000);
  }
  
  private handleOnline(): void {
    this.isOnline = true;
    this.reconnectAttempts = 0;
    this.client.emit('online');
    
    // Trigger sync
    this.client.sync.processMutationQueue();
  }
  
  private handleOffline(): void {
    this.isOnline = false;
    this.client.emit('offline');
  }
  
  private async checkConnectivity(): Promise<void> {
    if (!navigator.onLine) return;
    
    try {
      // Ping server
      await fetch(`${this.client.url}/health`, { 
        method: 'HEAD',
        cache: 'no-store'
      });
      
      if (!this.isOnline) {
        this.handleOnline();
      }
    } catch {
      if (this.isOnline) {
        this.handleOffline();
      }
    }
  }
}
```

### React Hook

```typescript
import { useConnection } from '@icing/react';

function ConnectionStatus() {
  const { isOnline, isSyncing, pendingCount } = useConnection();
  
  return (
    <div>
      {!isOnline && (
        <Badge color="red">Offline</Badge>
      )}
      
      {isOnline && pendingCount > 0 && (
        <Badge color="yellow">
          Syncing {pendingCount} changes...
        </Badge>
      )}
      
      {isOnline && pendingCount === 0 && isSyncing && (
        <Badge color="green">Synced</Badge>
      )}
    </div>
  );
}
```

## Background Sync

### Service Worker Integration

```typescript
// service-worker.ts
self.addEventListener('sync', (event) => {
  if (event.tag === 'icing-sync') {
    event.waitUntil(syncMutations());
  }
});

async function syncMutations(): Promise<void> {
  const db = await openDB('icing-cache', 1);
  const mutations = await db.getAll('mutationQueue');
  
  for (const mutation of mutations) {
    try {
      await fetch('/api/mutation', {
        method: 'POST',
        body: JSON.stringify(mutation),
        headers: { 'Content-Type': 'application/json' }
      });
      
      await db.delete('mutationQueue', mutation.id);
    } catch (error) {
      // Will retry on next sync
      console.error('Sync failed:', error);
    }
  }
}

// In main app
async function requestBackgroundSync(): Promise<void> {
  const registration = await navigator.serviceWorker.ready;
  
  if ('sync' in registration) {
    await registration.sync.register('icing-sync');
  }
}
```

## Query Behavior

### Online Mode

```typescript
// Normal behavior - subscribe to realtime updates
const { data, isLoading, isOffline } = useQuery('todos:list', {}, {
  offline: {
    enabled: true,
    fallbackToCache: true  // Use cache while loading
  }
});

// Flow:
// 1. Return cached data immediately (if available)
// 2. Subscribe to server updates
// 3. Update with fresh data
```

### Offline Mode

```typescript
// When offline, use cached data
const { data, isLoading, isOffline } = useQuery('todos:list', {}, {
  offline: {
    enabled: true,
    staleWhileRevalidate: true  // Use stale cache
  }
});

// Flow:
// 1. Return cached data
// 2. Mark as offline
// 3. Queue for refresh when online
```

### Cache-First Strategy

```typescript
const { data } = useQuery('todos:list', {}, {
  offline: {
    strategy: 'cache-first',  // 'network-first' | 'cache-first' | 'stale-while-revalidate'
    maxAge: 5 * 60 * 1000     // 5 minutes
  }
});
```

## Storage Limits & Garbage Collection

### Automatic Cleanup

```typescript
class CacheGC {
  async run(): Promise<void> {
    const cache = await this.getCacheStats();
    
    // Remove expired entries
    await this.removeExpired();
    
    // If still over limit, remove oldest entries
    if (cache.size > this.maxSize) {
      await this.removeOldest(cache.size - this.maxSize);
    }
    
    // Compact storage
    await this.compact();
  }
  
  private async removeExpired(): Promise<void> {
    const now = Date.now();
    
    await db.execute(`
      DELETE FROM query_cache 
      WHERE (timestamp + ttl) < ?
    `, [now]);
  }
}
```

### Manual Cache Management

```typescript
// Clear specific queries
await client.cache.invalidate('todos:list');

// Clear table cache
await client.cache.invalidateTable('todos');

// Clear all
await client.cache.clear();

// Get cache stats
const stats = await client.cache.getStats();
console.log(stats);
// {
//   queries: { count: 45, size: '2.3MB' },
//   documents: { count: 1234, size: '5.1MB' },
//   pendingMutations: 3
// }
```

## Error Handling

### Offline Errors

```typescript
try {
  await createTodo({ title: 'New todo' });
} catch (error) {
  if (error.code === 'OFFLINE_QUEUED') {
    // Mutation queued for later - this is expected
    toast.info('Will sync when online');
  } else if (error.code === 'OFFLINE_CACHE_FULL') {
    toast.error('Too many pending changes. Please go online to sync.');
  }
}
```

### Sync Errors

```typescript
client.on('syncError', ({ mutation, error, attempts }) => {
  if (error.code === 'CONFLICT') {
    // Handled by conflict resolution
  } else if (attempts >= 3) {
    // Max retries reached
    toast.error(`Failed to sync: ${mutation.name}`);
  }
});
```

## Testing

### Simulating Offline

```typescript
// In tests
const client = createTestClient({
  offline: { enabled: true }
});

// Simulate offline
client.simulateOffline();

// Make mutations (should be queued)
await client.mutation('todos:create', { title: 'Test' });
expect(client.offline.pendingCount).toBe(1);

// Simulate online
client.simulateOnline();

// Wait for sync
await client.offline.waitForSync();
expect(client.offline.pendingCount).toBe(0);
```

### Conflict Testing

```typescript
test('handles conflict with server-wins', async () => {
  // Set up: server has version 1
  server.setData('todos/1', { title: 'Server', version: 1 });
  
  // Client modifies locally
  client.cache.set('todos/1', { title: 'Client', version: 1 });
  
  // Server updates to version 2
  server.setData('todos/1', { title: 'New Server', version: 2 });
  
  // Client syncs
  await client.sync();
  
  // Server wins
  expect(client.cache.get('todos/1').title).toBe('New Server');
});
```

## Competitor Comparison

| Feature | Icing | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| Local cache | ✅ | ❌ | ✅ | ⚠️ Limited |
| Optimistic updates | ✅ | ❌ | ✅ | ❌ |
| Mutation queue | ✅ | ❌ | ✅ | ❌ |
| Conflict resolution | ✅ Configurable | ❌ | ✅ | ❌ |
| Background sync | ✅ | ❌ | ✅ | ❌ |
| Storage limit control | ✅ | N/A | ❌ | N/A |

## Future Enhancements

- **Delta sync** - Only sync changed fields
- **Compression** - Compress large payloads
- **Encryption** - Encrypt local cache at rest
- **Selective sync** - Only sync specific tables
- **Multi-tab sync** - Sync across browser tabs
- **Partial offline** - Some queries always online
