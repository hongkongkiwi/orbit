# Orbit Admin Dashboard - Feature Specification

This document outlines the comprehensive feature set for the Orbit Admin Dashboard, drawing inspiration from leading backend platforms including **Supabase**, **Convex**, **Firebase**, and **PocketBase**.

## Table of Contents

- [Overview](#overview)
- [Core Navigation & Layout](#core-navigation--layout)
- [Project Management](#project-management)
- [Database & Data Management](#database--data-management)
- [Authentication & Users](#authentication--users)
- [Functions & Runtime](#functions--runtime)
- [File Storage](#file-storage)
- [Background Jobs & Scheduling](#background-jobs--scheduling)
- [Realtime & Sync](#realtime--sync)
- [Observability & Monitoring](#observability--monitoring)
- [API & Documentation](#api--documentation)
- [Settings & Configuration](#settings--configuration)
- [Advanced Features](#advanced-features)

---

## Overview

The Orbit Admin Dashboard is a web-based interface built with **Leptos 0.8** for managing Orbit backend instances. It provides both **developer-facing** tools (schema design, function deployment) and **operator-facing** tools (user management, data editing, monitoring).

### Design Principles

| Principle | Description |
|-----------|-------------|
| **Zero-config startup** | Works out of the box with sensible defaults |
| **Developer-first** | Power-user features with keyboard shortcuts |
| **Non-developer friendly** | Support teams can manage data without SQL knowledge |
| **Real-time by default** | Live data updates via WebSocket connections |
| **Dark mode** | First-class dark theme support |

---

## Core Navigation & Layout

### Sidebar Navigation

```
┌─────────────────────────────────────────────────────────┐
│  🚀 Orbit    [Project Selector ▼]    [🔔] [👤] [⚙️]     │
├──────────┬──────────────────────────────────────────────┤
│          │                                              │
│ 📊 Home  │           Main Content Area                  │
│          │                                              │
│ ─────────┤                                              │
│ DATABASE │                                              │
│ 🗃️ Data  │                                              │
│ 🔍 Query │                                              │
│ 📈 Schema│                                              │
│ ─────────┤                                              │
│ AUTH     │                                              │
│ 👥 Users │                                              │
│ 🔐 Roles │                                              │
│ ─────────┤                                              │
│ RUNTIME  │                                              │
│ ⚡ Funcs │                                              │
│ 📦 Sched │                                              │
│ 🔔 Events│                                              │
│ ─────────┤                                              │
│ STORAGE  │                                              │
│ 📁 Files │                                              │
│ ─────────┤                                              │
│ OBSERVE  │                                              │
│ 📊 Logs  │                                              │
│ 📈 Metrics│                                             │
│ 🚨 Alerts│                                              │
│ ─────────┤                                              │
│ SETTINGS │                                              │
│ ⚙️ Config│                                              │
│ 🔑 API   │                                              │
│ 👥 Team  │                                              │
│          │                                              │
└──────────┴──────────────────────────────────────────────┘
```

### Layout Features

| Feature | Description | Priority |
|---------|-------------|----------|
| Collapsible sidebar | Icon-only mode for small screens | P0 |
| Breadcrumb navigation | Show current path: Project > Table > Record | P0 |
| Global search | Cmd+K to search tables, users, functions | P0 |
| Tabbed interface | Multiple data views open simultaneously | P1 |
| Responsive design | Mobile-optimized views | P2 |
| Customizable dashboard | Pin favorite tables/views to home | P1 |

---

## Project Management

### Multi-Project Support

| Feature | Description |
|---------|-------------|
| Project switcher | Dropdown to switch between environments |
| Environment indicators | Dev/staging/prod color coding |
| Project creation | Create new projects from template |
| Project settings | Name, region, version |
| Import/Export | Migrate data between projects |

### Deployment Management

| Feature | Description | Inspired By |
|---------|-------------|-------------|
| Deployment list | View all deployments with status | Convex |
| Version history | Rollback to previous versions | Supabase |
| Branching | Test changes in isolated branches | Supabase |
| Preview deployments | Temporary URLs for PR previews | Vercel |
| Deployment diffs | See what changed between versions | Convex |

---

## Database & Data Management

### Table Editor (Visual)

The centerpiece of the admin dashboard - a spreadsheet-like interface for data manipulation.

| Feature | Description | Priority |
|---------|-------------|----------|
| **Grid view** | Spreadsheet-style data display | P0 |
| **Inline editing** | Click cell to edit, Enter to save | P0 |
| **Row creation** | "+ New row" button with form | P0 |
| **Row deletion** | Multi-select + bulk delete | P0 |
| **Column sorting** | Click header to sort ASC/DESC | P0 |
| **Visual filtering** | Point-and-click filter builder | P0 |
| **Pagination** | Configurable page sizes (25/50/100/500) | P0 |
| **Reference links** | Click reference to navigate to related record | P0 |
| **Nested data expansion** | Collapsible viewer for object/array columns | P1 |
| **Image previews** | Thumbnail for image/file columns | P1 |
| **Rich text editor** | WYSIWYG for markdown/HTML fields | P2 |
| **Relationship viewer** | Side panel showing related records | P1 |

### Table Schema Designer

| Feature | Description | Inspired By |
|---------|-------------|-------------|
| Visual schema editor | Drag-and-drop table relationships | Supabase, Draw.io |
| Column type selector | All Orbit-supported types | - |
| Index management | Create/edit database indexes | Supabase |
| Constraint editor | Primary key, unique, not null, default | Supabase |
| Migration preview | See SQL before applying | Supabase |
| Schema versioning | Track schema changes over time | - |
| Import from SQL | Parse CREATE TABLE statements | - |

### Visual Query Builder

| Feature | Description | Priority |
|---------|-------------|----------|
| Point-and-click filters | Select field, operator, value | P0 |
| Filter combinations | Multiple filters with AND logic | P0 |
| Sort configuration | Multi-column sort support | P0 |
| Saved views | Named, shareable filter combinations | P1 |
| Query results grid | Paginated results with export | P0 |
| Performance insights | Query execution analysis | P2 |
| Relationship queries | Cross-table filtering | P1 |
| CSV/JSON export | Download query results | P1 |

**Note:** No SQL editor. All queries constructed visually or through the SDK.

### Data Types Support

| Type | Input Widget | Notes |
|------|--------------|-------|
| `text` | Text input / Textarea | With max length validation |
| `int` / `float` | Number spinner | Min/max constraints |
| `bool` | Toggle switch | - |
| `timestamp` | Date-time picker | Timezone aware |
| `uuid` | Read-only + regenerate button | - |
| `json` / `jsonb` | JSON editor with validation | Syntax highlighting |
| `bytes` | File upload / hex viewer | - |
| `vector` | Array input or embedding viewer | For AI features |
| `reference` | Searchable dropdown | Foreign key selector |
| `enum` | Dropdown select | - |

---

## Authentication & Users

### User Management

| Feature | Description | Inspired By |
|---------|-------------|-------------|
| User list | Paginated user table with search | Supabase, Firebase |
| User profile view | Complete user details panel | Supabase |
| User creation | Manual user creation form | Supabase |
| User impersonation | "Login as user" for debugging | Supabase |
| User deletion | Soft delete vs hard delete | - |
| Bulk user operations | Import/export user lists | - |

### Authentication Providers

| Feature | Description |
|---------|-------------|
| Provider configuration | Enable/disable auth methods |
| OAuth setup | Configure Google, GitHub, etc. |
| Email templates | Customize verification/password reset emails |
| MFA settings | Configure 2FA requirements |
| JWT settings | Token expiration, refresh rules |

### Authorization (RBAC)

| Feature | Description |
|---------|-------------|
| Roles table | Define custom roles |
| Permissions matrix | Grid of role × resource permissions |
| Policy editor | Visual editor for access rules |
| API key management | Create/revoke service account keys |

---

## Functions & Runtime

### Function Registry

| Feature | Description | Inspired By |
|---------|-------------|-------------|
| Function list | All deployed functions with metadata | Convex |
| Function details | Args, returns, source code viewer | Convex |
| Function testing | Test UI with JSON input | Convex |
| Function logs | Per-function log stream | Convex |
| Performance metrics | Execution time, memory usage | Convex |

### Deployment & Versioning

| Feature | Description |
|---------|-------------|
| Upload new functions | Drag-and-drop WASM/JS bundles |
| Version history | Previous function versions |
| Rollback | Revert to previous version |
| Environment variables | Per-function secrets/config |

---

## File Storage

### Bucket Management

| Feature | Description | Inspired By |
|---------|-------------|-------------|
| Bucket list | All storage buckets | Supabase |
| Bucket creation | Name, privacy, CORS settings | Supabase |
| Bucket policies | Access control rules | Supabase |

### File Browser

| Feature | Description |
|---------|-------------|
| Folder navigation | Tree view of file structure |
| File upload | Drag-and-drop or file picker |
| Image preview | Thumbnail grid for images |
| File metadata | Size, type, upload date, URL |
| Public URL generation | Signed URLs for private files |
| Image transformations | Resize, crop on-the-fly |

---

## Background Jobs & Scheduling

### Scheduler Dashboard

| Feature | Description | Inspired By |
|---------|-------------|-------------|
| Job list | All scheduled/cron jobs | Convex |
| Job details | Schedule, next run, history | Convex |
| Cron expression builder | Visual cron editor | - |
| Job execution history | Success/failure logs | Convex |
| Manual trigger | Run job on-demand | Convex |
| Job queue status | Pending/running/completed counts | - |

### Queue Management

| Feature | Description |
|---------|-------------|
| Queue depth monitoring | Alert on backlog |
| Dead letter queue | Failed job inspection |
| Retry configuration | Exponential backoff settings |

---

## Realtime & Sync

### Subscription Monitor

| Feature | Description |
|---------|-------------|
| Active connections | Current WebSocket connections |
| Subscription list | Active queries being synced |
| Message rate | Queries/sec, mutations/sec |
| Client list | Connected clients by type |

### Sync Inspector

| Feature | Description |
|---------|-------------|
| Transition log | Recent data changes |
| Diff viewer | See exactly what changed |
| Client state | Per-client sync state |

---

## Observability & Monitoring

### Logs

| Feature | Description | Inspired By |
|---------|-------------|-------------|
| Real-time log stream | Auto-updating log tail | Supabase, Convex |
| Log filtering | By level, component, time | Supabase |
| Log search | Full-text search | Supabase |
| Structured log view | Expand JSON fields | - |
| Log export | Download as JSON/CSV | - |
| Log retention | Configure storage duration | - |

### Metrics & Analytics

| Feature | Description | Priority |
|---------|-------------|----------|
| Request rate chart | QPS over time | P0 |
| Latency percentiles | p50, p95, p99 | P0 |
| Error rate chart | 4xx/5xx over time | P0 |
| Active users | Connected clients | P1 |
| Database metrics | Query time, connection pool | P1 |
| Storage metrics | Bandwidth, storage used | P1 |
| Custom dashboards | User-defined widget layouts | P2 |

### Alerts

| Feature | Description |
|---------|-------------|
| Alert rules | Configure thresholds |
| Notification channels | Email, Slack, webhook |
| Alert history | Past incidents |
| Silence periods | Maintenance windows |

### Health Status

| Feature | Description |
|---------|-------------|
| System health | Green/yellow/red status |
| Component status | Database, runtime, gateway |
| Uptime display | 99.99% etc. |
| Incident timeline | Recent issues |

### Health Insights (Convex-Inspired)

| Feature | Description | Priority |
|---------|-------------|----------|
| Automated issue detection | Detect cache misses, high reads, errors | P1 |
| Severity levels | Critical, Warning, Info | P1 |
| Impact visualization | Charts showing problem over time | P1 |
| Recommendation engine | Suggested fixes with code examples | P1 |
| Insight breakdown | Detailed analysis of affected operations | P2 |
| Dismiss/resolve tracking | Hide or mark insights as resolved | P2 |

### Function Cache Analytics (Orbit Differentiator)

| Feature | Description | Priority |
|---------|-------------|----------|
| Per-function cache hit rate | Track caching effectiveness per function | P1 |
| Cache hit rate charts | Time-series visualization | P1 |
| Top cache keys | Most frequently accessed cache entries | P2 |
| Cache size metrics | Memory usage by function | P2 |
| Cross-function comparison | Compare cache performance | P2 |
| Cache miss analysis | Why queries aren't cached | P2 |

---

## API & Documentation

### API Explorer

| Feature | Description | Inspired By |
|---------|-------------|-------------|
| Auto-generated docs | From function signatures | Supabase |
| Interactive playground | Test API calls in browser | Supabase, Swagger |
| Code snippets | Copy-paste for SDKs | Supabase |
| Schema documentation | Type definitions | - |

### Custom Query Runner (Convex-Inspired)

| Feature | Description | Priority |
|---------|-------------|----------|
| SDK code editor | Write queries using Orbit SDK syntax | P1 |
| TypeScript/JavaScript support | Monaco editor with autocomplete | P1 |
| Query execution | Run queries in deployment environment | P1 |
| Cache dependency display | Show what triggers cache invalidation | P2 |
| Query history | Re-run previous queries | P2 |
| Saved snippets | Reusable query templates | P2 |
| "Act as user" | Test with specific user identity | P2 |

### GraphQL (if supported)

| Feature | Description |
|---------|-------------|
| GraphQL Playground | Interactive query tester |
| Schema explorer | Type tree navigation |
| Query builder | Visual query construction |

---

## Settings & Configuration

### Project Settings

| Feature | Description |
|---------|-------------|
| General | Name, region, timezone |
| Database | Connection settings, pooling |
| Security | CORS, rate limits, IP allowlist |
| Backups | Schedule, restore points |
| Integrations | Webhooks, external services |

### Team & Access

| Feature | Description |
|---------|-------------|
| Team members | Invite/remove users |
| Role assignment | Admin/developer/viewer |
| Activity log | Who did what when |
| SSO configuration | SAML, OIDC |

---

## Advanced Features

### AI Assistant (Future)

| Feature | Description |
|---------|-------------|
| Natural language queries | "Show me users who signed up last week" |
| SQL generation | Generate queries from description |
| Schema suggestions | Index recommendations |
| Anomaly detection | Unusual patterns in data |

### Data Import/Export

| Feature | Description |
|---------|-------------|
| CSV import | Map columns to schema |
| JSON import/export | Full table dump |
| Migration tools | From Firebase, Supabase, etc. |
| Backup restore | Point-in-time recovery |

### Custom Admin Pages

| Feature | Description |
|---------|-------------|
| Page builder | Drag-drop widgets |
| Custom queries | Display query results |
| Charts | Bar, line, pie charts |
| Embed external | iframe support |

---

## Feature Comparison Matrix

| Feature | Orbit | Supabase | Convex | Firebase | PocketBase |
|---------|-------|----------|--------|----------|------------|
| Visual Table Editor | ✅ | ✅ | ⚠️* | ⚠️ | ✅ |
| Visual Query Builder | ✅ | ❌ | ⚠️ | ❌ | ❌ |
| Schema Designer | ✅ | ✅ | ⚠️ | ❌ | ✅ |
| User Management | ✅ | ✅ | ⚠️ | ✅ | ✅ |
| Function Testing | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Function Cache Analytics** | ✅ | ❌ | ⚠️ | ❌ | ❌ |
| **Health Insights** | ✅ | ❌ | ✅ | ⚠️ | ❌ |
| **Custom Query Runner** | ✅ | ❌ | ✅ | ❌ | ❌ |
| Real-time Logs | ✅ | ✅ | ✅ | ✅ | ✅ |
| File Storage UI | ✅ | ✅ | ✅ | ✅ | ✅ |
| Metrics Dashboard | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| Multi-project | ✅ | ✅ | ✅ | ✅ | ❌ |
| Dark Mode | ✅ | ✅ | ✅ | ❌ | ✅ |
| Custom Admin Pages | P2 | ❌ | ❌ | ❌ | ❌ |

**Bold** = Orbit differentiators

*⚠️ = Limited functionality compared to Orbit's target*

---

## Implementation Phases

### Phase 1: MVP (Core Data Management)
- Visual data browser with CRUD
- Visual query builder (no SQL)
- User authentication
- Basic logs viewer
- **Error handling & resilience** (retry, offline queue, conflict resolution)
- **Accessibility** (keyboard navigation, screen reader support, WCAG 2.1 AA)
- **Real-time sync UX** (connection status, live updates)

### Phase 2: Operations
- Schema designer
- File storage browser
- Function registry with cache analytics
- Health insights & automated recommendations
- Custom query runner
- Metrics dashboard

### Phase 3: Enterprise
- Team collaboration
- Advanced RBAC
- Custom dashboards
- AI assistant

---

## Related Documentation

- [Architecture](./architecture.md) - Frontend technical architecture
- [State Management](./state_management.md) - How frontend state is managed
- [API Client](./api_client.md) - Backend integration patterns
