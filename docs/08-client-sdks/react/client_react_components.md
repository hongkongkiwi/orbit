# React Client Components

**Status:** Specified  
**Priority:** Medium  
**Dependencies:** React hooks, Client SDK

React components for common UI patterns when building applications with Icing.

## Overview

These components provide ready-to-use UI patterns that integrate with the Icing React hooks. They handle loading states, error boundaries, and optimistic updates automatically.

## Components

### Query Components

#### `Query`

Generic wrapper for query-dependent UI.

```tsx
import { Query } from '@icing/react';

function ProjectList() {
  return (
    <Query
      query="projects:list"
      args={{ limit: 10 }}
      loading={<Skeleton count={5} />}
      error={(err) => <ErrorMessage error={err} />}
    >
      {(projects) => (
        <ul>
          {projects.map(p => <li key={p.id}>{p.name}</li>)}
        </ul>
      )}
    </Query>
  );
}
```

**Props:**

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `query` | `string` | Yes | Function path |
| `args` | `object` | No | Query arguments |
| `loading` | `ReactNode` | No | Loading state UI |
| `error` | `(err) => ReactNode` | No | Error state renderer |
| `children` | `(data) => ReactNode` | Yes | Success state renderer |

#### `RealtimeList`

Optimized list component with realtime updates.

```tsx
import { RealtimeList } from '@icing/react';

function TodoList() {
  return (
    <RealtimeList
      query="todos:list"
      args={{ completed: false }}
      keyField="id"
      renderItem={(todo) => <TodoItem todo={todo} />}
      animateUpdates={true}
    />
  );
}
```

**Props:**

| Prop | Type | Description |
|------|------|-------------|
| `query` | `string` | Function path |
| `args` | `object` | Query arguments |
| `keyField` | `string` | Unique key field in items |
| `renderItem` | `(item) => ReactNode` | Item renderer |
| `animateUpdates` | `boolean` | Animate insert/remove |
| `sortBy` | `string` | Sort field (optional) |
| `groupBy` | `string` | Group field (optional) |

### Mutation Components

#### `MutationButton`

Button with built-in mutation handling.

```tsx
import { MutationButton } from '@icing/react';

function DeleteButton({ projectId }) {
  return (
    <MutationButton
      mutation="projects:delete"
      args={{ id: projectId }}
      confirm="Are you sure?"
      onSuccess={() => toast.success('Deleted')}
      onError={(err) => toast.error(err.message)}
    >
      Delete Project
    </MutationButton>
  );
}
```

**Props:**

| Prop | Type | Description |
|------|------|-------------|
| `mutation` | `string` | Mutation function path |
| `args` | `object` | Mutation arguments |
| `confirm` | `string` | Confirmation message (optional) |
| `optimistic` | `boolean` | Enable optimistic update |
| `onSuccess` | `(result) => void` | Success callback |
| `onError` | `(error) => void` | Error callback |

#### `OptimisticForm`

Form with optimistic update support.

```tsx
import { OptimisticForm } from '@icing/react';

function CreateProjectForm() {
  return (
    <OptimisticForm
      mutation="projects:create"
      onSuccess={(project) => navigate(`/projects/${project.id}`)}
      invalidate={['projects:list']}
    >
      <input name="name" required />
      <textarea name="description" />
      <button type="submit">Create</button>
    </OptimisticForm>
  );
}
```

### Auth Components

#### `AuthGuard`

Protect routes requiring authentication.

```tsx
import { AuthGuard } from '@icing/react';

function App() {
  return (
    <AuthGuard
      fallback={<LoginPage />}
      loading={<Spinner />}
      requireAuth={true}
    >
      <Dashboard />
    </AuthGuard>
  );
}
```

#### `AuthProvider`

Context provider for auth state (wraps your app).

```tsx
import { AuthProvider } from '@icing/react';

function Root() {
  return (
    <AuthProvider
      client={icingClient}
      onAuthChange={(user) => analytics.identify(user.id)}
    >
      <App />
    </AuthProvider>
  );
}
```

### Realtime Components

#### `LiveIndicator`

Visual indicator for connection state.

```tsx
import { LiveIndicator } from '@icing/react';

function Header() {
  return (
    <header>
      <h1>My App</h1>
      <LiveIndicator 
        showText={true}
        position="right"
      />
    </header>
  );
}
```

States: `connected` (green), `connecting` (yellow), `disconnected` (red), `reconnecting` (pulsing).

#### `SyncStatus`

Detailed sync status with pending changes count.

```tsx
import { SyncStatus } from '@icing/react';

function StatusBar() {
  return (
    <SyncStatus
      showPendingCount={true}
      showLastSync={true}
      format="compact"
    />
  );
}
```

## Error Boundaries

### `QueryErrorBoundary`

Catch and handle query errors gracefully.

```tsx
import { QueryErrorBoundary } from '@icing/react';

function App() {
  return (
    <QueryErrorBoundary
      fallback={({ error, reset }) => (
        <div>
          <p>Something went wrong: {error.message}</p>
          <button onClick={reset}>Retry</button>
        </div>
      )}
    >
      <ProjectDashboard />
    </QueryErrorBoundary>
  );
}
```

## Hooks Integration

Components use these hooks internally:
- `useQuery` - Data fetching
- `useMutation` - Mutations with optimistic updates
- `useAuth` - Authentication state
- `useConnection` - WebSocket connection state

## Testing

Components are tested with `@testing-library/react`:

```tsx
import { render, screen } from '@testing-library/react';
import { Query } from '@icing/react';

test('Query shows loading then data', async () => {
  render(
    <Query
      query="test:get"
      args={{}}
      loading={<div>Loading...</div>}
    >
      {(data) => <div>{data.name}</div>}
    </Query>
  );
  
  expect(screen.getByText('Loading...')).toBeInTheDocument();
  expect(await screen.findByText('Test Name')).toBeInTheDocument();
});
```
