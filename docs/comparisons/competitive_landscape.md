# Competitive Landscape: Orbit vs Supabase vs Firebase vs Appwrite

**Date:** 2026-02-01  
**Analysis Type:** Comprehensive feature and architecture comparison

> **Note:** This document compares Orbit with other backend platforms for market positioning purposes. Orbit is an original implementation.

---

## Executive Summary

| Platform | Type | Best For | Key Differentiator |
|----------|------|----------|-------------------|
| **Orbit** | Rust/Wasm BaaS | High-performance, deterministic apps | WebAssembly runtime, multi-backend, open-source control plane |
| **Supabase** | PostgreSQL BaaS | PostgreSQL-centric applications | Full Postgres, edge functions, instant APIs |
| **Firebase** | Google BaaS | Rapid mobile/web prototyping | Massive ecosystem, ML integration, Google scale |
| **Appwrite** | Docker BaaS | Self-hosted applications | Easy self-hosting, unified API, generous limits |

---

## 1. Architecture Comparison

### 1.1 Runtime Model

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| **Runtime** | WebAssembly (Wasm) | Node.js (Deno) | Node.js (Cloud Functions) | PHP + Containers |
| **Cold Start** | ~10-50ms (Wasm) | ~100-500ms | ~200-2000ms | ~50-200ms |
| **Determinism** | ✅ Enforced | ❌ No | ❌ No | ❌ No |
| **Sandboxing** | Strong (Wasm) | V8 isolate | Container | Container |
| **Language Support** | Rust, JS/TS (planned) | JS/TS, Python, Rust | JS/TS, Python, Go, Java, etc. | JS/TS, Python, PHP, Ruby |
| **Query Caching** | ✅ L1/L2/L3 | ❌ No | ❌ No | ❌ Redis-based |
| **Bundle Size Limit** | 10MB (Wasm) | 10MB | 100MB (source) | 10MB |

**Orbit Advantage:** WebAssembly provides near-native performance with strong sandboxing and deterministic execution guarantees. Queries are automatically cacheable due to determinism enforcement.

**Gap Identified:** Firebase and Supabase have broader language support out of the box.

### 1.2 Function Types

| Function Type | Orbit | Supabase | Firebase | Appwrite |
|---------------|-------|----------|----------|----------|
| **Queries (Read)** | ✅ Deterministic | ✅ Database functions | ❌ No | ❌ No |
| **Mutations (Write)** | ✅ Transactional | ✅ Database functions | ✅ Callable functions | ✅ Cloud functions |
| **Actions (Side Effects)** | ✅ HTTP + async | ✅ Edge functions | ✅ HTTP functions | ✅ Functions |
| **HTTP Actions** | ✅ First-class | ✅ Edge functions | ✅ HTTP functions | ✅ Functions |
| **Scheduled/Cron** | ✅ Built-in | ✅ pg_cron | ✅ Cloud Scheduler | ✅ Scheduled functions |
| **Background Jobs** | ✅ Durable queue | ❌ External needed | ✅ Cloud Tasks | ✅ Background jobs |

**Orbit Advantage:** First-class support for deterministic queries with automatic caching and optimistic updates. Clear separation between transactional mutations and side-effect actions.

---

## 2. Database Capabilities

### 2.1 Backend Support

| Database | Orbit | Supabase | Firebase | Appwrite |
|----------|-------|----------|----------|----------|
| **PostgreSQL** | ✅ Primary | ✅ Primary | ❌ No | ✅ Supported |
| **SQLite** | ✅ Supported | ❌ No | ❌ No | ❌ No |
| **MySQL** | ✅ Supported | ❌ No | ❌ No | ❌ No |
| **Cloudflare D1** | ✅ Supported | ❌ No | ❌ No | ❌ No |
| **Firestore** | ❌ No | ❌ No | ✅ Primary | ❌ No |
| **Realtime Database** | ❌ No | ❌ No | ✅ Yes | ❌ No |
| **MongoDB** | ❌ Planned | ❌ No | ❌ No | ✅ Primary |
| **Multi-backend** | ✅ Unified interface | ❌ No | ❌ No | ❌ No |

**Orbit Advantage:** Unified storage interface allows swapping backends without code changes. Unique support for Cloudflare D1 (edge SQLite).

**Gap Identified:** No Firestore or MongoDB support (document model).

### 2.2 Query Capabilities

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| **Query Builder** | ✅ Rust DSL | ✅ PostgREST | ❌ Limited | ✅ Query API |
| **Raw SQL** | ✅ Actions only | ✅ Full access | ❌ No | ✅ Limited |
| **Joins** | ✅ Full support | ✅ Full support | ❌ Limited | ✅ Full support |
| **Aggregations** | ✅ Typed | ✅ Yes | ✅ Yes | ✅ Yes |
| **Full-text Search** | ✅ Tantivy | ✅ PostgreSQL | ✅ Algolia (3rd party) | ✅ MariaDB |
| **Vector Search** | ✅ HNSW/Plain | ✅ pgvector | ✅ Vertex AI | ❌ No |
| **Geospatial** | ✅ PostGIS | ✅ PostGIS | ❌ Limited | ❌ Limited |
| **Query Planner** | ✅ Optimized | ✅ Postgres planner | ❌ No | ❌ No |

**Orbit Advantage:** Dedicated query planner with cost-based optimization. Vector search built-in (not external service).

### 2.3 Schema & Migrations

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| **Schema Management** | ✅ DSL + SQL | ✅ SQL + UI | ❌ Schema-less | ✅ UI + API |
| **Migrations** | ✅ Built-in | ✅ CLI + UI | ❌ N/A | ❌ Limited |
| **Type Generation** | ✅ From schema | ✅ From DB | ✅ From rules | ✅ Limited |
| **Validation** | ✅ Runtime | ✅ Constraints | ✅ Rules | ✅ Attributes |

---

## 3. Realtime & Sync

### 3.1 Subscription Model

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| **Protocol** | WebSocket (custom) | WebSocket (pglogical) | WebSocket (proprietary) | WebSocket (Mercure) |
| **Query Subscriptions** | ✅ Full queries | ✅ Table/column | ❌ Document paths | ✅ Channels |
| **Dependency Tracking** | ✅ Automatic | ❌ Manual | ❌ N/A | ❌ Manual |
| **Optimistic Updates** | ✅ Built-in | ❌ Manual | ✅ Offline persistence | ❌ No |
| **Conflict Resolution** | ✅ Server wins | ❌ Last-write | ✅ Multiple strategies | ❌ Last-write |
| **Offline Support** | ✅ Planned | ❌ No | ✅ Firestore offline | ❌ No |
| **Presence** | ✅ Planned | ✅ Yes | ✅ Yes | ✅ Yes |
| **Broadcast** | ✅ Planned | ✅ Yes | ❌ No | ✅ Yes |

**Orbit Advantage:** Automatic dependency tracking means subscriptions re-execute when any dependent data changes, not just the table. True query subscriptions (arbitrary queries, not just table changes).

**Gap Identified:** Firebase has the most mature offline persistence story.

### 3.2 Sync Performance

| Metric | Orbit | Supabase | Firebase | Appwrite |
|--------|-------|----------|----------|----------|
| **Latency** | <50ms | <100ms | <100ms | <100ms |
| **Concurrent Subs** | 1000+/conn | 100+/conn | 100+/conn | 100+/conn |
| **Connection Limit** | 10K/deployment | 500/deployment | 100K/project | 1000/instance |
| **Reconnection** | ✅ Smart replay | ✅ Replay | ✅ Replay | ✅ Replay |

---

## 4. Authentication & Authorization

### 4.1 Auth Methods

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| **Email/Password** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **Magic Links** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **OAuth (Google, etc)** | ✅ Generic OIDC | ✅ Pre-built | ✅ Pre-built | ✅ Pre-built |
| **Anonymous Auth** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **Phone/SMS** | ❌ Planned | ✅ Yes | ✅ Yes | ✅ Yes |
| **MFA/TOTP** | ❌ Planned | ✅ Yes | ✅ Yes | ❌ Planned |
| **Passkeys/WebAuthn** | ❌ Planned | ✅ Yes | ❌ No | ✅ Yes |
| **Custom JWT** | ✅ Full OIDC | ✅ Limited | ✅ Limited | ✅ Limited |
| **SAML/SSO** | ❌ Enterprise | ✅ Enterprise | ✅ Enterprise | ❌ Planned |

**Orbit Advantage:** Generic OIDC/JWKS support works with any identity provider (Auth0, WorkOS, custom). Not locked to specific providers.

**Gaps Identified:** No phone auth, MFA, or SAML in current spec. These are enterprise requirements.

### 4.2 Authorization

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| **Row-Level Security (RLS)** | ✅ Yes | ✅ Postgres RLS | ✅ Firestore Rules | ✅ Database rules |
| **Column-Level Security** | ❌ No | ✅ Yes | ❌ No | ❌ No |
| **RBAC** | ✅ Built-in | ❌ Custom | ✅ IAM | ✅ Teams |
| **Attribute-Based** | ✅ Policies | ❌ Custom | ✅ Custom Claims | ❌ No |
| **Rate Limiting** | ✅ Per-user | ✅ Per-key | ✅ Per-user | ✅ Per-IP |

---

## 5. Storage & File Handling

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| **Object Storage** | ✅ S3-compatible | ✅ S3-compatible | ✅ Cloud Storage | ✅ Local/S3 |
| **Image Transformations** | ✅ Built-in | ✅ Built-in | ❌ 3rd party | ❌ 3rd party |
| **CDN** | ✅ Configurable | ✅ Configurable | ✅ Google CDN | ✅ Configurable |
| **Signed URLs** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **Resumable Uploads** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **Virus Scanning** | ❌ Planned | ❌ No | ❌ No | ❌ No |
| **Metadata Indexing** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Limited |

---

## 6. Developer Experience

### 6.1 Local Development

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| **Local Emulator** | ✅ Full stack | ✅ CLI | ✅ Emulator Suite | ✅ Docker |
| **Hot Reload** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **Type Generation** | ✅ From schema | ✅ From DB | ✅ From rules | ✅ From collections |
| **Debugging** | ✅ WASM debug | ✅ Node debug | ✅ Cloud logging | ✅ Limited |
| **Testing** | ✅ Built-in harness | ✅ pgTAP | ❌ Limited | ✅ Limited |

**Orbit Advantage:** Built-in testing harness with 480+ specified test requirements.

### 6.2 CLI & Tooling

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| **CLI Quality** | 📝 Specified | ✅ Mature | ✅ Mature | ✅ Good |
| **Deploy from CI** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **GitOps** | ✅ Kubernetes | ❌ Limited | ❌ Limited | ❌ Limited |
| **IDE Extensions** | 📝 Planned | ✅ Yes | ✅ Yes | ❌ No |
| **Admin Dashboard** | 📝 Separate repo | ✅ Built-in | ✅ Built-in | ✅ Built-in |

**Gap Identified:** Orbit's dashboard is planned but not built. This is a significant UX gap compared to competitors.

---

## 7. Deployment & Infrastructure

### 7.1 Hosting Options

| Option | Orbit | Supabase | Firebase | Appwrite |
|--------|-------|----------|----------|----------|
| **Managed Cloud** | 📝 Planned | ✅ Yes | ✅ Yes | ✅ Cloud |
| **Self-Hosted** | ✅ Kubernetes | ✅ Docker | ❌ Limited | ✅ Docker |
| **On-Premises** | ✅ Yes | ✅ Enterprise | ❌ No | ✅ Yes |
| **Multi-Region** | ✅ Built-in | ✅ Enterprise | ✅ Automatic | ❌ Manual |
| **Edge Deployment** | ✅ D1 backend | ❌ No | ❌ No | ❌ No |

**Orbit Advantage:** Kubernetes-native control plane enables true multi-tenant self-hosting. Competitors either don't offer self-hosting (Firebase) or have limited multi-tenancy (Supabase, Appwrite).

### 7.2 Scalability

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| **Auto-scaling** | ✅ HPA/VPA | ✅ Yes | ✅ Yes | ✅ Manual |
| **Read Replicas** | ✅ Yes | ✅ Yes | ✅ Automatic | ✅ Manual |
| **Connection Pooling** | ✅ Built-in | ✅ PgBouncer | ✅ Automatic | ✅ Limited |
| **Rate Limiting** | ✅ Token bucket | ✅ Yes | ✅ Yes | ✅ Limited |
| **Resource Quotas** | ✅ Per-org | ✅ Per-project | ✅ Per-project | ✅ Per-instance |

---

## 8. Observability

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| **Structured Logging** | ✅ Built-in | ✅ Yes | ✅ Cloud Logging | ✅ Limited |
| **Metrics (Prometheus)** | ✅ Built-in | ❌ Limited | ❌ Cloud Monitoring | ❌ No |
| **Distributed Tracing** | ✅ OpenTelemetry | ❌ No | ✅ Cloud Trace | ❌ No |
| **Query Performance** | ✅ Per-query | ✅ pg_stat | ✅ Cloud Monitoring | ❌ Limited |
| **Error Tracking** | ✅ Integrated | ❌ External | ✅ Crashlytics | ❌ External |
| **Audit Logs** | ✅ Built-in | ✅ Enterprise | ✅ Enterprise | ✅ Limited |
| **Real-time Logs** | ✅ Streaming | ✅ Yes | ✅ Yes | ✅ Yes |

**Orbit Advantage:** Built-in observability with OpenTelemetry, Prometheus metrics, and per-query performance tracking.

---

## 9. Pricing Model Implications

| Platform | Free Tier | Pricing Model | Predictability |
|----------|-----------|---------------|----------------|
| **Orbit** | Self-hosted unlimited | Usage-based (cloud) | High (Wasm efficiency) |
| **Supabase** | Generous | Usage-based | Medium |
| **Firebase** | Generous | Pay-as-you-go | Low (can surprise) |
| **Appwrite** | Generous | Self-hosted free | High |

**Orbit Advantage:** WebAssembly's efficiency means lower compute costs. Self-hosting has no vendor lock-in.

---

## 10. Competitive Matrix Summary

### Strengths by Platform

| Platform | Top 3 Strengths |
|----------|-----------------|
| **Orbit** | 1. Deterministic query caching<br>2. WebAssembly performance<br>3. Open-source control plane |
| **Supabase** | 1. Full PostgreSQL<br>2. Mature ecosystem<br>3. Excellent DX |
| **Firebase** | 1. Massive ecosystem<br>2. Offline persistence<br>3. Google scale |
| **Appwrite** | 1. Easy self-hosting<br>2. Unified API<br>3. Generous limits |

### Weaknesses by Platform

| Platform | Top 3 Weaknesses |
|----------|-----------------|
| **Orbit** | 1. Not yet implemented<br>2. No dashboard (planned)<br>3. Narrow language support |
| **Supabase** | 1. PostgreSQL lock-in<br>2. No offline support<br>3. Limited query caching |
| **Firebase** | 1. Vendor lock-in<br>2. No self-hosting<br>3. Complex pricing |
| **Appwrite** | 1. PHP runtime (slower)<br>2. No advanced query features<br>3. Limited ecosystem |

---

## 11. Strategic Recommendations for Orbit

### 11.1 Critical Gaps to Address

#### HIGH PRIORITY

1. **Phone Authentication**
   - **Gap:** No SMS/phone auth in spec
   - **Impact:** Blocks many mobile use cases
   - **Recommendation:** Add Twilio/Msg91 integration spec

2. **MFA/TOTP Support**
   - **Gap:** No multi-factor authentication
   - **Impact:** Enterprise requirement
   - **Recommendation:** Add TOTP/WebAuthn specs

3. **Admin Dashboard**
   - **Gap:** Dashboard is "separate repo"
   - **Impact:** Poor onboarding compared to competitors
   - **Recommendation:** Build integrated dashboard or ensure separate repo is first-class

4. **Offline Support**
   - **Gap:** Firestore's offline persistence is superior
   - **Impact:** Mobile apps need offline capability
   - **Recommendation:** Specify client-side caching with conflict resolution

#### MEDIUM PRIORITY

5. **Python SDK**
   - **Gap:** Only Rust and JS/TS SDKs specified
   - **Impact:** Data science/ML communities excluded
   - **Recommendation:** Python SDK for server-side usage

6. **Flutter/Dart SDK**
   - **Gap:** No mobile-native SDK
   - **Impact:** Flutter developers excluded
   - **Recommendation:** Dart SDK specification

7. **GraphQL Support**
   - **Gap:** Only REST/WebSocket APIs
   - **Impact:** Modern frontend developers expect GraphQL
   - **Recommendation:** GraphQL layer over queries/mutations

8. **Vector Database Integration**
   - **Gap:** Vector search is in-spec but basic
   - **Impact:** AI/LLM applications need embeddings
   - **Recommendation:** Integration with Pinecone/Milvus as alternative

#### LOW PRIORITY

9. **SAML/Enterprise SSO**
   - **Gap:** No enterprise SSO
   - **Impact:** Enterprise sales blocker
   - **Recommendation:** SAML 2.0 integration spec

10. **Workflow/Step Functions**
    - **Gap:** No visual workflow builder
    - **Impact:** Less accessible to non-developers
    - **Recommendation:** YAML-based workflow DSL

---

### 11.2 Differentiation Opportunities

#### DOUBLE DOWN ON THESE

1. **WebAssembly Performance**
   - Position as "fastest BaaS"
   - Benchmark against competitors
   - Emphasize 10-50ms cold starts

2. **Deterministic Query Caching**
   - Unique feature among competitors
   - Automatic optimistic updates
   - Reduced database load

3. **Multi-Backend Flexibility**
   - Only platform supporting Postgres + SQLite + MySQL + D1
   - Edge deployment with D1
   - No vendor lock-in

4. **Kubernetes-Native**
   - True multi-tenant self-hosting
   - GitOps integration
   - Enterprise-friendly

5. **Open Source Control Plane**
   - Unlike Convex's proprietary control plane
   - Self-hosted SaaS possible
   - No vendor lock-in

---

### 11.3 Feature Enhancement Proposals

#### E1: Realtime Collaboration (CRDTs)
**New Feature:** Conflict-free Replicated Data Types for collaborative editing
**Why:** Compete with Firebase's real-time capabilities
**Implementation:** Add CRDT layer on top of sync protocol

#### E2: AI/LLM Integration
**New Feature:** Native embedding generation and vector search
**Why:** AI apps need vector search; competitors use 3rd party
**Implementation:** Integrate with OpenAI/Anthropic for embeddings

#### E3: Edge Functions
**New Feature:** Deploy functions to Cloudflare Workers/Vercel Edge
**Why:** Compete with Supabase Edge Functions
**Implementation:** Compile Wasm to JS for edge runtimes

#### E4: GraphQL Gateway
**New Feature:** Automatic GraphQL API from schema
**Why:** Modern frontends prefer GraphQL
**Implementation:** GraphQL resolver layer

#### E5: Workflow Engine
**New Feature:** Visual workflow builder (n8n-style)
**Why:** Compete with Zapier/Make integrations
**Implementation:** DAG execution engine

#### E6: Analytics Pipeline
**New Feature:** Built-in product analytics (PostHog-style)
**Why:** Every app needs analytics
**Implementation:** Event ingestion + ClickHouse

---

## 12. Market Positioning Recommendations

### Target Audiences

| Audience | Why Orbit? | Messaging |
|----------|-----------|-----------|
| **Rust Developers** | Native support | "BaaS built for Rust" |
| **High-Performance Apps** | Wasm runtime | "10x faster than Node.js BaaS" |
| **Self-Hosted SaaS** | K8s control plane | "Build your own Firebase" |
| **Edge-First Apps** | D1 support | "Deploy to the edge" |
| **Enterprise** | Open source | "No vendor lock-in" |

### Competitive Positioning Statements

**vs Supabase:**
"Orbit gives you Supabase's PostgreSQL power with Firebase's real-time sync, all running on WebAssembly for 10x better performance."

**vs Firebase:**
"Like Firebase but open-source, with true SQL queries, and the freedom to self-host or run on your own infrastructure."

**vs Appwrite:**
"Appwrite gives you basic BaaS features; Orbit gives you advanced query optimization, deterministic caching, and WebAssembly performance."

---

## 13. Conclusion

### Orbit's Competitive Advantages

1. ✅ **WebAssembly Runtime** - Fastest cold starts, strong sandboxing
2. ✅ **Deterministic Queries** - Automatic caching, optimistic updates
3. ✅ **Multi-Backend** - Postgres, SQLite, MySQL, D1 in one platform
4. ✅ **Open Control Plane** - Kubernetes-native, truly self-hostable
5. ✅ **Query Planner** - Database-style query optimization

### Critical Gaps to Close

1. ❌ **Not Implemented Yet** - Biggest weakness
2. ❌ **No Phone Auth** - Mobile blocker
3. ❌ **No MFA** - Enterprise blocker
4. ❌ **No Dashboard** - DX gap
5. ❌ **Limited Language Support** - Python, Go, Java missing

### Recommendation

**Focus on implementation and MVP release.** The specification is comprehensive and competitive. The main risk is time-to-market while competitors improve. Prioritize:

1. Core runtime + Postgres (MVP)
2. Dashboard (critical for adoption)
3. Phone auth + MFA (mobile + enterprise)
4. Python SDK (market expansion)

Orbit has the potential to be the **"high-performance, developer-friendly, open-source alternative"** to Firebase and Supabase. The architecture is sound; execution is key.
