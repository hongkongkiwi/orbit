# Quickstart Guide

**Status:** Ready for Implementation
**Prerequisites:** Rust 1.75+, PostgreSQL 14+, Node.js 20+ (for frontend)

Get up and running with Orbit in 5 minutes.

## Installation

### Install the CLI

```bash
curl -fsSL https://orbit.dev/install.sh | sh
```

Or with Cargo:

```bash
cargo install orbit-cli
```

Verify installation:

```bash
orbit --version
```

### Install Dependencies

**macOS:**
```bash
brew install postgresql@14
brew install wasm-pack
```

**Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install postgresql-14 wasm-pack
```

**Arch:**
```bash
sudo pacman -S postgresql wasm-pack
```

## Create Your First Project

### 1. Initialize Project

```bash
orbit init my-app
cd my-app
```

This creates:
```
my-app/
├── orbit.toml          # Project configuration
├── schema/
│   └── main.sql        # Database schema
├── functions/
│   ├── queries/        # Query functions
│   ├── mutations/      # Mutation functions
│   └── actions/        # Action functions
└── frontend/           # Generated frontend (optional)
```

### 2. Configure Database

Edit `orbit.toml`:

```toml
[project]
name = "my-app"
version = "0.1.0"

[storage]
backend = "postgres"

[storage.postgres]
host = "localhost"
port = 5432
database = "my_app"
user = "postgres"
password = "password"

[sync]
enabled = true
port = 8080

[auth]
enabled = true
providers = ["anonymous"]
```

Create the database:

```bash
createdb my_app
```

### 3. Define Schema

Edit `schema/main.sql`:

```sql
-- Users table
CREATE TABLE users (
    id TEXT PRIMARY KEY,
    email TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Todos table
CREATE TABLE todos (
    id TEXT PRIMARY KEY,
    user_id TEXT REFERENCES users(id),
    title TEXT NOT NULL,
    completed BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index for efficient queries
CREATE INDEX idx_todos_user_id ON todos(user_id);
CREATE INDEX idx_todos_completed ON todos(completed);
```

Apply schema:

```bash
orbit db migrate
```

## Write Your First Functions

### 1. Query Function

Create `functions/queries/getTodos.ts`:

```typescript
import { query } from '@orbit/sdk';

export default query({
  args: {
    completed: { type: 'boolean', optional: true },
  },
  handler: async (ctx, args) => {
    let todos = ctx.db.query('todos')
      .withIndex('by_user', q => q.eq('user_id', ctx.auth.userId))
      .order('desc');

    if (args.completed !== undefined) {
      todos = todos.filter(q => q.eq('completed', args.completed));
    }

    return todos.collect();
  },
});
```

### 2. Mutation Function

Create `functions/mutations/createTodo.ts`:

```typescript
import { mutation } from '@orbit/sdk';
import { v4 as uuidv4 } from 'uuid';

export default mutation({
  args: {
    title: { type: 'string' },
  },
  handler: async (ctx, args) => {
    const id = uuidv4();

    await ctx.db.insert('todos', {
      id,
      user_id: ctx.auth.userId,
      title: args.title,
      completed: false,
      created_at: Date.now(),
      updated_at: Date.now(),
    });

    return { id };
  },
});
```

### 3. Action Function

Create `functions/actions/sendNotification.ts`:

```typescript
import { action } from '@orbit/sdk';

export default action({
  args: {
    todoId: { type: 'string' },
  },
  handler: async (ctx, args) => {
    const todo = await ctx.db.get('todos', args.todoId);
    if (!todo) {
      throw new Error('Todo not found');
    }

    // Send email notification
    await ctx.http.post('https://api.sendgrid.com/v3/mail/send', {
      headers: {
        'Authorization': `Bearer ${ctx.env.SENDGRID_API_KEY}`,
      },
      json: {
        to: todo.user_email,
        subject: `Todo completed: ${todo.title}`,
        text: 'Great job!',
      },
    });

    return { success: true };
  },
});
```

## Run Locally

### Start Development Server

```bash
orbit dev
```

This starts:
- Sync server on http://localhost:8080
- WebSocket for real-time updates
- Hot reload for functions

### Test with cURL

**Create a todo:**
```bash
curl -X POST http://localhost:8080/api/mutations/createTodo \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ANON_TOKEN" \
  -d '{"title": "Learn Orbit"}'
```

**Query todos:**
```bash
curl http://localhost:8080/api/queries/getTodos \
  -H "Authorization: Bearer $ANON_TOKEN"
```

## Build Frontend

### Generate React Hooks

```bash
orbit generate hooks --framework react
```

This generates typed hooks in `frontend/src/hooks/`.

### Use in React

```tsx
import { useQuery, useMutation } from './hooks/orbit';

function TodoList() {
  const { data: todos, isLoading } = useQuery('getTodos', {});
  const createTodo = useMutation('createTodo');

  if (isLoading) return <div>Loading...</div>;

  return (
    <div>
      <ul>
        {todos?.map(todo => (
          <li key={todo.id}>{todo.title}</li>
        ))}
      </ul>
      <button onClick={() => createTodo({ title: 'New todo' })}>
        Add Todo
      </button>
    </div>
  );
}
```

### Run Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

## Deploy to Cloud

### 1. Login

```bash
orbit auth login
```

### 2. Create Project

```bash
orbit cloud project create my-app
```

### 3. Deploy

```bash
orbit deploy
```

Your app is now live at `https://my-app.orbit.dev`!

## Next Steps

- **[Authentication](../03-auth/auth.md)** - Add OAuth providers
- **[Schema Migrations](../02-storage/schema_migrations.md)** - Manage database changes
- **[Scheduler](../06-background/scheduler.md)** - Add background jobs
- **[File Storage](../02-storage/file_storage.md)** - Store user uploads
- **[Testing](../11-testing/testing_strategy.md)** - Write tests

## Troubleshooting

### Database Connection Failed

```
Error: Connection refused (os error 61)
```

**Fix:** Start PostgreSQL:
```bash
# macOS
brew services start postgresql@14

# Linux
sudo systemctl start postgresql
```

### Port Already in Use

```
Error: Address already in use (os error 48)
```

**Fix:** Change port in `orbit.toml`:
```toml
[sync]
port = 8081  # Use different port
```

### Function Not Found

```
Error: Function 'getTodos' not found
```

**Fix:** Ensure file is in correct directory:
- Queries: `functions/queries/*.ts`
- Mutations: `functions/mutations/*.ts`
- Actions: `functions/actions/*.ts`

See [full troubleshooting guide](troubleshooting.md) for more.

## Example: Complete Todo App

```typescript
// functions/queries/getTodos.ts
import { query } from '@orbit/sdk';

export default query({
  handler: async (ctx) => {
    return ctx.db.query('todos')
      .withIndex('by_user', q => q.eq('user_id', ctx.auth.userId))
      .order('desc')
      .collect();
  },
});

// functions/mutations/createTodo.ts
import { mutation } from '@orbit/sdk';

export default mutation({
  args: { title: { type: 'string' } },
  handler: async (ctx, args) => {
    return ctx.db.insert('todos', {
      id: crypto.randomUUID(),
      user_id: ctx.auth.userId,
      title: args.title,
      completed: false,
    });
  },
});

// functions/mutations/toggleTodo.ts
import { mutation } from '@orbit/sdk';

export default mutation({
  args: { id: { type: 'string' } },
  handler: async (ctx, args) => {
    const todo = await ctx.db.get('todos', args.id);
    await ctx.db.patch('todos', args.id, {
      completed: !todo.completed,
    });
    return { success: true };
  },
});

// functions/mutations/deleteTodo.ts
import { mutation } from '@orbit/sdk';

export default mutation({
  args: { id: { type: 'string' } },
  handler: async (ctx, args) => {
    await ctx.db.delete('todos', args.id);
    return { success: true };
  },
});
```

That's it! You now have a fully functional todo app with real-time sync.
