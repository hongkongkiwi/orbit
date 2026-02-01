# Component System Specification

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document provides a comprehensive specification for the Icing component system, enabling modular code organization, component reuse, and multi-tenant isolation.

## Overview

The component system allows developers to:

1. **Modularize** large codebases into logical units
2. **Reuse** components across projects
3. **Version** components independently
4. **Isolate** components for security and reliability
5. **Compose** applications from multiple components

## Architecture

### Component Hierarchy

```
Application
├── Root Functions (default component)
├── analytics (component)
│   ├── reports (module)
│   ├── events (module)
│   └── attribution (child component)
├── billing (component)
│   ├── invoices (module)
│   └── subscriptions (module)
└── notifications (component)
    ├── email (module)
    └── push (module)
```

### Component Structure

```
my-app/
├── functions/                       # Root component
│   ├── _generated/
│   ├── schema.ts                    # Schema definition
│   ├── users.ts
│   └── posts.ts
├── components/                      # Child components
│   ├── analytics/
│   │   ├── functions/
│   │   │   ├── schema.ts
│   │   │   ├── track.ts
│   │   │   └── reports.ts
│   │   ├── package.json
│   │   └── icing.config.ts
│   ├── billing/
│   │   ├── functions/
│   │   │   ├── schema.ts
│   │   │   ├── invoices.ts
│   │   │   └── subscriptions.ts
│   │   └── icing.config.ts
│   └── notifications/
│       ├── functions/
│       │   ├── schema.ts
│   │   │   ├── email.ts
│   │   │   └── push.ts
│       └── icing.config.ts
├── icing.config.ts                  # App-level config
└── package.json
```

## Component Configuration

### Component Manifest (icing.config.ts)

```typescript
// components/analytics/icing.config.ts
import { defineComponent } from "@icing/component";

export default defineComponent({
  // Component name (must be unique within app)
  name: "analytics",

  // Semantic version
  version: "1.2.0",

  // Exported functions (public API)
  exports: {
    queries: [
      "reports:getDaily",
      "reports:getWeekly",
      "events:getTimeline"
    ],
    mutations: [
      "events:track",
      "events:batchTrack"
    ],
    actions: [
      "exports:generateReport"
    ]
  },

  // Schema tables owned by this component
  schema: {
    // Tables are namespaced automatically
    // e.g., analytics_events, analytics_reports
    tables: ["events", "reports", "attributions"]
  },

  // Dependencies on other components
  dependencies: {
    "notifications": "^1.0.0",     // Semantic version range
    "billing": "~2.1.0"
  },

  // Child components (nested)
  children: {
    "attribution": "./attribution"
  },

  // Environment variables used
  env: {
    "ANALYTICS_API_KEY": {
      required: true,
      description: "API key for external analytics service"
    }
  },

  // Feature flags/entitlements
  features: {
    "advancedReports": true,
    "realtimeEvents": false
  }
});
```

### Application Configuration

```typescript
// icing.config.ts (root)
import { defineApplication } from "@icing/app";

export default defineApplication({
  name: "my-saas-app",
  version: "2.0.0",

  // Root schema
  schema: {
    tables: ["users", "projects", "teams"]
  },

  // Components used by this app
  components: {
    // Local components
    "analytics": {
      path: "./components/analytics",
      config: {
        // Component-specific config
        retentionDays: 90
      }
    },
    "billing": {
      path: "./components/billing"
    },
    "notifications": {
      path: "./components/notifications"
    },

    // Published components (from registry)
    "auth": {
      package: "@icing/auth-component",
      version: "^3.0.0",
      config: {
        providers: ["google", "github"]
      }
    }
  },

  // Export rules (what's public from root)
  exports: {
    queries: ["users:get", "projects:list"],
    mutations: ["users:create", "projects:create"]
  }
});
```

## Component Registry

### Publishing Components

```bash
# Publish component to registry
icing component publish ./components/analytics

# With specific version
icing component publish ./components/analytics --version 1.2.0

# With tag
icing component publish ./components/analytics --tag beta
```

### Registry Structure

```
@icing/analytics-component
├── versions/
│   ├── 1.0.0/
│   │   ├── functions.js
│   │   ├── schema.db
│   │   ├── components.json
│   │   └── README.md
│   ├── 1.1.0/
│   └── 1.2.0/
├── tags/
│   ├── latest -> 1.2.0
│   ├── stable -> 1.1.0
│   └── beta -> 1.2.0-beta.1
└── metadata.json
```

### Installing Components

```bash
# Install from registry
icing component add @icing/analytics-component

# Specific version
icing component add @icing/analytics-component@1.2.0

# Install from git
icing component add github:org/analytics-component

# Install local component
icing component add ../shared-components/auth
```

## Function Paths and Namespacing

### Path Resolution

```typescript
// Within a component, functions are referenced directly
// components/analytics/functions/reports.ts
import { query } from "./_generated/server";
import { events } from "../events";  // Relative import within component

export const getDaily = query({
  args: { date: v.string() },
  handler: async (ctx, args) => {
    // Access sibling function within same component
    const events = await ctx.runQuery(
      events.getTimeline,  // "events:getTimeline"
      { start: args.date }
    );
    // ...
  }
});
```

### Cross-Component Calls

```typescript
// Root component calling analytics component
import { query } from "./_generated/server";
import { api } from "./_generated/api";

export const getProjectStats = query({
  args: { projectId: v.id("projects") },
  handler: async (ctx, args) => {
    // Call function from analytics component
    const stats = await ctx.runQuery(
      api.analytics.reports.getDaily,  // "analytics.reports:getDaily"
      { date: new Date().toISOString() }
    );

    // Call function from billing component
    const invoice = await ctx.runQuery(
      api.billing.invoices.getLatest,
      { projectId: args.projectId }
    );

    return { stats, invoice };
  }
});
```

### API Generation

```typescript
// Generated API surface from _generated/api.d.ts
export declare const api: {
  // Root functions
  users: {
    get: QueryReference<{ id: string }, User>;
    create: MutationReference<CreateUserArgs, string>;
  };
  projects: {
    list: QueryReference<ListProjectsArgs, Project[]>;
  };

  // Component functions (namespaced)
  analytics: {
    reports: {
      getDaily: QueryReference<{ date: string }, DailyReport>;
      getWeekly: QueryReference<{ date: string }, WeeklyReport>;
    };
    events: {
      track: MutationReference<TrackEventArgs, void>;
      getTimeline: QueryReference<{ start: string }, Event[]>;
    };
  };

  billing: {
    invoices: {
      getLatest: QueryReference<{ projectId: string }, Invoice>;
    };
    subscriptions: {
      create: MutationReference<CreateSubArgs, Subscription>;
    };
  };
};
```

## Schema Isolation

### Table Namespacing

```sql
-- Root component tables (no prefix)
CREATE TABLE users (id UUID PRIMARY KEY, ...);
CREATE TABLE projects (id UUID PRIMARY KEY, ...);

-- Analytics component tables (prefixed)
CREATE TABLE analytics_events (
  id UUID PRIMARY KEY,
  component_owner VARCHAR(64) DEFAULT 'analytics',
  ...
);
CREATE TABLE analytics_reports (
  id UUID PRIMARY KEY,
  component_owner VARCHAR(64) DEFAULT 'analytics',
  ...
);

-- Billing component tables (prefixed)
CREATE TABLE billing_invoices (id UUID PRIMARY KEY, ...);
CREATE TABLE billing_subscriptions (id UUID PRIMARY KEY, ...);
```

### Schema Migrations per Component

```typescript
// components/analytics/functions/schema.ts
import { defineSchema, defineTable } from "@icing/server";
import { v } from "@icing/values";

export default defineSchema({
  // Tables are automatically namespaced
  // Accessed as ctx.db.table("events") within component
  // Stored as analytics_events in database
  events: defineTable({
    name: v.string(),
    payload: v.record(v.string(), v.any()),
    timestamp: v.number(),
    userId: v.optional(v.id("users"))  // Can reference root tables
  })
    .index("by_timestamp", ["timestamp"])
    .index("by_user", ["userId", "timestamp"]),

  reports: defineTable({
    type: v.string(),
    data: v.any(),
    generatedAt: v.number()
  })
});
```

## Cross-Component Access Control

### Permission Model

```typescript
// components/analytics/icing.config.ts
export default defineComponent({
  name: "analytics",

  // Access control for cross-component calls
  permissions: {
    // Which components can call which functions
    allow: [
      {
        component: "billing",
        access: ["reports:getDaily", "events:track"]
      },
      {
        component: "notifications",
        access: ["events:track"]
      }
    ],

    // Default deny for unlisted components
    default: "deny"
  },

  // Row-level security for component tables
  rowSecurity: {
    events: {
      // Only allow reading events for user's organization
      read: (ctx, row) =>
        ctx.runQuery(api.auth.getUserOrg) === row.orgId
    }
  }
});
```

### Component Context

```typescript
// Within a component function, ctx has component-scoped access
export const trackEvent = mutation({
  args: { name: v.string(), payload: v.any() },
  handler: async (ctx, args) => {
    // Access component-scoped tables
    await ctx.db.table("events").insert({
      name: args.name,
      payload: args.payload,
      timestamp: Date.now()
    });

    // Call other component functions (if permitted)
    await ctx.runMutation(
      api.notifications.email.send,  // Cross-component call
      { template: "event-notification" }
    );
  }
});
```

## Component Lifecycle

### Build Process

```
Build Pipeline:
1. Parse component configuration
2. Resolve dependencies
3. Type-check component functions
4. Generate component manifest
5. Bundle functions
6. Validate exports
7. Generate API types
```

### Deployment

```bash
# Deploy single component
icing deploy --component analytics

# Deploy all components
icing deploy --all

# Deploy with dependency checking
icing deploy --component analytics --with-deps
```

### Dependency Resolution

```rust
// crates/component/src/dependency.rs

pub struct DependencyResolver {
    registry: ComponentRegistry,
    cache: DependencyCache,
}

impl DependencyResolver {
    /// Resolve all dependencies for a component tree
    pub async fn resolve(
        &self,
        root: &ComponentManifest,
    ) -> Result<DependencyTree> {
        let mut resolved = HashMap::new();
        let mut pending = vec![(root.name.clone(), root.version_req())];

        while let Some((name, version_req)) = pending.pop() {
            if resolved.contains_key(&name) {
                continue;
            }

            // Fetch component from registry
            let component = self.registry
                .fetch(&name, &version_req)
                .await?;

            // Check compatibility
            self.check_compatibility(&component, &resolved)?;

            // Add dependencies to pending
            for (dep_name, dep_version) in &component.dependencies {
                pending.push((dep_name.clone(), dep_version.clone()));
            }

            resolved.insert(name, component);
        }

        // Verify no circular dependencies
        self.verify_no_cycles(&resolved)?;

        Ok(DependencyTree::new(resolved))
    }

    /// Check for version conflicts
    fn check_compatibility(
        &self,
        component: &Component,
        resolved: &HashMap<String, Component>,
    ) -> Result<()> {
        for (dep_name, version_req) in &component.dependencies {
            if let Some(existing) = resolved.get(dep_name) {
                if !version_req.matches(&existing.version) {
                    return Err(Error::VersionConflict {
                        component: component.name.clone(),
                        dependency: dep_name.clone(),
                        required: version_req.clone(),
                        found: existing.version.clone(),
                    });
                }
            }
        }
        Ok(())
    }
}
```

## Component Isolation

### Runtime Isolation

```rust
// crates/component/src/isolation.rs

/// Runtime isolation for components
pub struct ComponentSandbox {
    /// Component-specific resource limits
    limits: ResourceLimits,

    /// Allowed APIs for this component
    allowed_apis: HashSet<ApiCapability>,

    /// Component-scoped storage
    storage_prefix: String,
}

impl ComponentSandbox {
    /// Create sandbox for component
    pub fn new(component: &Component) -> Self {
        Self {
            limits: component.limits.clone(),
            allowed_apis: component.manifest.capabilities.clone(),
            storage_prefix: format!("{}_", component.name),
        }
    }

    /// Check if component can access API
    pub fn can_access(&self, capability: ApiCapability) -> bool {
        self.allowed_apis.contains(&capability)
    }

    /// Apply resource limits
    pub fn enforce_limits(&self, usage: &ResourceUsage) -> Result<()> {
        if usage.cpu_time > self.limits.max_cpu_time {
            return Err(Error::ResourceLimitExceeded {
                resource: "cpu_time",
                limit: self.limits.max_cpu_time,
                used: usage.cpu_time,
            });
        }

        if usage.memory > self.limits.max_memory {
            return Err(Error::ResourceLimitExceeded {
                resource: "memory",
                limit: self.limits.max_memory,
                used: usage.memory,
            });
        }

        Ok(())
    }
}
```

### Database Isolation

```sql
-- Row-level security policy for component isolation
CREATE TABLE component_access_policy (
    id SERIAL PRIMARY KEY,
    component_name VARCHAR(64) NOT NULL,
    table_name VARCHAR(64) NOT NULL,
    access_type VARCHAR(16) NOT NULL, -- 'read', 'write', 'admin'
    allowed_caller VARCHAR(64),       -- NULL = any, otherwise specific component
    conditions JSONB                  -- Additional row-level conditions
);

-- Enforce component isolation via trigger
CREATE OR REPLACE FUNCTION enforce_component_isolation()
RETURNS TRIGGER AS $$
BEGIN
    -- Check if caller has access to this component's data
    IF NOT EXISTS (
        SELECT 1 FROM component_access_policy
        WHERE component_name = NEW.component_owner
        AND (allowed_caller IS NULL OR allowed_caller = current_setting('app.current_component'))
    ) THEN
        RAISE EXCEPTION 'Component % does not have access to % data',
            current_setting('app.current_component'),
            NEW.component_owner;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

## Component SDK

### Building Components

```typescript
// Component SDK API
import {
  defineComponent,
  defineTable,
  allow,
  deny
} from "@icing/component-sdk";

export default defineComponent({
  // Component metadata
  metadata: {
    name: "analytics",
    version: "1.0.0",
    description: "Analytics and reporting component",
    author: "Your Name",
    license: "MIT"
  },

  // Schema definition
  schema: {
    tables: {
      events: defineTable({
        name: v.string(),
        payload: v.any(),
        timestamp: v.number()
      }).index("by_timestamp", ["timestamp"]),

      reports: defineTable({
        type: v.string(),
        data: v.any()
      })
    }
  },

  // Exported API
  exports: {
    queries: {
      "reports:getDaily": {
        args: { date: v.string() },
        returns: v.any(),
        handler: getDailyHandler
      }
    },
    mutations: {
      "events:track": {
        args: { name: v.string(), payload: v.optional(v.any()) },
        returns: v.id("events"),
        handler: trackEventHandler
      }
    }
  },

  // Access control
  permissions: {
    // Allow specific components
    allow: [
      { component: "billing", functions: ["events:track"] },
      { component: "notifications", functions: ["*"] }
    ],

    // Deny specific access
    deny: [
      { component: "external", functions: ["*"] }
    ]
  },

  // Lifecycle hooks
  hooks: {
    onInstall: async (ctx) => {
      // Initialize component data
      console.log("Analytics component installed");
    },

    onUpgrade: async (ctx, fromVersion, toVersion) => {
      // Handle schema migrations
      if (fromVersion === "0.9.0") {
        // Migration logic
      }
    },

    onUninstall: async (ctx) => {
      // Cleanup
      console.log("Analytics component uninstalled");
    }
  }
});
```

### Consuming Components

```typescript
// In application code
import { createComponentClient } from "@icing/component-client";

// Create typed client for component
const analytics = createComponentClient<AnalyticsAPI>("@icing/analytics", {
  version: "^1.0.0"
});

// Use component functions
async function getDashboardData() {
  const dailyReport = await analytics.reports.getDaily({
    date: new Date().toISOString()
  });

  await analytics.events.track({
    name: "dashboard_viewed",
    payload: { userId: "user_123" }
  });

  return dailyReport;
}
```

## Testing Components

### Component Test Harness

```typescript
// components/analytics/functions/reports.test.ts
import { test, expect } from "@icing/testing";
import { api } from "./_generated/api";

test("getDaily returns report for date", async ({ ctx }) => {
  // Seed test data
  await ctx.db.table("events").insertMany([
    { name: "page_view", timestamp: Date.now() },
    { name: "click", timestamp: Date.now() }
  ]);

  // Call component function
  const report = await ctx.runQuery(
    api.reports.getDaily,
    { date: new Date().toISOString() }
  );

  expect(report.totalEvents).toBe(2);
  expect(report.eventsByType.page_view).toBe(1);
});

// Cross-component integration test
test("billing can track events through analytics", async ({ ctx }) => {
  // Mock billing context
  const billingCtx = ctx.asComponent("billing");

  // Should succeed (billing has permission)
  await billingCtx.runMutation(
    api.analytics.events.track,
    { name: "invoice_paid" }
  );
});
```

## Component Registry API

### Admin Endpoints

```rust
/// Component registry admin API
pub struct ComponentRegistryAPI;

impl ComponentRegistryAPI {
    /// POST /admin/v1/components
    /// Publish new component version
    pub async fn publish_component(
        &self,
        auth: AdminAuth,
        manifest: ComponentManifest,
        bundle: ComponentBundle,
    ) -> Result<PublishedComponent> {
        // Validate manifest
        manifest.validate()?;

        // Check auth
        auth.require_scope("components:write")?;

        // Store bundle
        let storage_path = self.storage.store_bundle(&manifest, bundle).await?;

        // Update registry index
        self.registry.index_component(&manifest).await?;

        Ok(PublishedComponent {
            name: manifest.name.clone(),
            version: manifest.version.clone(),
            download_url: self.storage.url(&storage_path),
        })
    }

    /// GET /admin/v1/components/{name}
    /// List component versions
    pub async fn list_versions(
        &self,
        name: &str,
    ) -> Result<Vec<ComponentVersion>> {
        self.registry.list_versions(name).await
    }

    /// GET /admin/v1/components/{name}/{version}
    /// Get component manifest
    pub async fn get_manifest(
        &self,
        name: &str,
        version: &str,
    ) -> Result<ComponentManifest> {
        self.registry.fetch_manifest(name, version).await
    }

    /// DELETE /admin/v1/components/{name}/{version}
    /// Yank component version
    pub async fn yank_version(
        &self,
        auth: AdminAuth,
        name: &str,
        version: &str,
    ) -> Result<()> {
        auth.require_scope("components:admin")?;
        self.registry.yank_version(name, version).await
    }
}
```

## Best Practices

### Component Design Guidelines

1. **Single Responsibility**: Each component should do one thing well
2. **Explicit Exports**: Only export what's necessary
3. **Version Carefully**: Follow semantic versioning
4. **Document**: Include README and examples
5. **Test**: Comprehensive test coverage
6. **Minimize Dependencies**: Keep dependency tree shallow

### Component Boundaries

```typescript
// ✅ Good: Clear separation
// auth component
export const login = mutation({...});
export const logout = mutation({...});
export const getCurrentUser = query({...});

// billing component
export const createSubscription = mutation({...});
export const getInvoice = query({...});

// ❌ Bad: Mixing concerns
// Don't put billing logic in auth component
export const login = mutation({
  handler: async (ctx, args) => {
    // ... auth logic ...

    // Don't do this - breaks separation
    await ctx.db.table("invoices").insert(...);
  }
});
```

## Migration from Monolith

### Step-by-Step Extraction

```typescript
// 1. Start with monolith
// functions/schema.ts - everything together
defineSchema({
  users: defineTable({...}),
  projects: defineTable({...}),
  events: defineTable({...}),     // <- analytics data
  reports: defineTable({...}),    // <- analytics data
  invoices: defineTable({...}),   // <- billing data
});

// 2. Create component directory
// mkdir -p components/analytics/functions

// 3. Move analytics functions
// mv functions/events.ts components/analytics/functions/
// mv functions/reports.ts components/analytics/functions/

// 4. Create component config
// components/analytics/icing.config.ts
export default defineComponent({
  name: "analytics",
  exports: {
    queries: ["events:getTimeline", "reports:getDaily"],
    mutations: ["events:track"]
  }
});

// 5. Update imports in root
// Change: import { track } from "./events"
// To:     import { api } from "./_generated/api"
//         api.analytics.events.track
```
