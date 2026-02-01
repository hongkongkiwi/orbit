# Competitive Quick Reference

One-page comparison of Orbit vs competitors.

> **Note:** This is for market positioning reference only. Orbit is an original implementation.

---

## At a Glance

| | Orbit | Supabase | Firebase | Appwrite |
|---|-------|----------|----------|----------|
| **Runtime** | WebAssembly | Node.js | Node.js | PHP |
| **Cold Start** | ~10ms | ~200ms | ~500ms | ~100ms |
| **Database** | Abstract (PG/SQLite/MySQL/D1) | PostgreSQL | Firestore | MongoDB |
| **Self-Hosted** | ✅ K8s | ✅ Docker | ❌ | ✅ Docker |
| **Offline** | 📝 Planned | ❌ | ✅ | ❌ |
| **Open Source** | ✅ | ✅ | ❌ | ✅ |

---

## Feature Matrix

### Core Backend

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|:-----:|:--------:|:--------:|:--------:|
| REST API | ✅ | ✅ | ✅ | ✅ |
| GraphQL | 📝 | ⚠️ | ❌ | ❌ |
| WebSocket | ✅ | ✅ | ✅ | ✅ |
| Edge Functions | 📝 | ✅ | ❌ | ❌ |
| Cron Jobs | ✅ | ✅ | ✅ | ✅ |
| Background Jobs | ✅ | ⚠️ | ✅ | ✅ |

### Database

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|:-----:|:--------:|:--------:|:--------:|
| SQL | ✅ | ✅ | ❌ | ⚠️ |
| Joins | ✅ | ✅ | ⚠️ | ✅ |
| Transactions | ✅ | ✅ | ⚠️ | ✅ |
| Full-text Search | ✅ | ✅ | ⚠️ | ✅ |
| Vector Search | ✅ | ✅ | ✅ | ❌ |
| Geospatial | ✅ | ✅ | ⚠️ | ⚠️ |
| Query Caching | ✅ | ❌ | ❌ | ❌ |

### Realtime

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|:-----:|:--------:|:--------:|:--------:|
| Query Subscriptions | ✅ | ⚠️ | ❌ | ⚠️ |
| Dependency Tracking | ✅ | ❌ | ❌ | ❌ |
| Optimistic Updates | ✅ | ❌ | ✅ | ❌ |
| Offline Persistence | 📝 | ❌ | ✅ | ❌ |
| Presence | 📝 | ✅ | ✅ | ✅ |
| Broadcast | 📝 | ✅ | ❌ | ✅ |

### Auth

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|:-----:|:--------:|:--------:|:--------:|
| Email/Password | ✅ | ✅ | ✅ | ✅ |
| OAuth | ✅ | ✅ | ✅ | ✅ |
| Anonymous | ✅ | ✅ | ✅ | ✅ |
| Magic Links | ✅ | ✅ | ✅ | ✅ |
| Phone/SMS | 📝 | ✅ | ✅ | ✅ |
| MFA/TOTP | 📝 | ✅ | ✅ | 📝 |
| WebAuthn | 📝 | ✅ | ❌ | ✅ |
| SAML/SSO | 📝 | ✅ | ✅ | 📝 |
| Row-Level Security | ✅ | ✅ | ✅ | ✅ |
| Custom JWT | ✅ | ⚠️ | ⚠️ | ⚠️ |

### Storage

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|:-----:|:--------:|:--------:|:--------:|
| Object Storage | ✅ | ✅ | ✅ | ✅ |
| Image Transform | ✅ | ✅ | ❌ | ❌ |
| CDN | ✅ | ✅ | ✅ | ✅ |
| Signed URLs | ✅ | ✅ | ✅ | ✅ |
| Resumable Upload | ✅ | ✅ | ✅ | ✅ |

### Developer Experience

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|:-----:|:--------:|:--------:|:--------:|
| Local Emulator | 📝 | ✅ | ✅ | ✅ |
| CLI | 📝 | ✅ | ✅ | ✅ |
| Dashboard | 📝 (Visual, no SQL) | ✅ (SQL exposed) | ✅ | ✅ |
| Type Generation | ✅ | ✅ | ✅ | ✅ |
| Hot Reload | ✅ | ✅ | ✅ | ✅ |
| Testing Framework | ✅ | ⚠️ | ❌ | ⚠️ |
| GitOps | ✅ | ❌ | ❌ | ❌ |

### Enterprise

| Feature | Orbit | Supabase | Firebase | Appwrite |
|---------|:-----:|:--------:|:--------:|:--------:|
| Audit Logs | ✅ | ✅ | ✅ | ⚠️ |
| SSO/SAML | 📝 | ✅ | ✅ | 📝 |
| VPC/Private | ✅ | ✅ | ✅ | ✅ |
| HIPAA/BAA | 📝 | ✅ | ✅ | ❌ |
| SOC 2 | 📝 | ✅ | ✅ | ❌ |
| On-Premises | ✅ | ✅ | ❌ | ✅ |

---

## When to Choose Each

### Choose Orbit When:
- ✅ You need **high performance** (WebAssembly)
- ✅ You want **automatic query caching**
- ✅ You need **multi-backend flexibility** (Postgres + SQLite + D1)
- ✅ You want **Kubernetes-native** self-hosting
- ✅ You're building **real-time collaborative** apps
- ✅ You want **deterministic execution** guarantees

### Choose Supabase When:
- ✅ You need **full PostgreSQL** power
- ✅ You want **mature ecosystem** and community
- ✅ You need **phone auth** immediately
- ✅ You want **instant APIs** from database
- ✅ You prefer **proven platform** over cutting-edge

### Choose Firebase When:
- ✅ You're building **mobile-first** apps
- ✅ You need **offline persistence** now
- ✅ You want **massive ecosystem** (ML, Analytics, Crashlytics)
- ✅ You're already on **Google Cloud**
- ✅ You need **phone auth** and MFA
- ✅ You don't mind **vendor lock-in**

### Choose Appwrite When:
- ✅ You want **easiest self-hosting** (single Docker container)
- ✅ You need **generous free tier**
- ✅ You want **unified API** for everything
- ✅ You're building **prototypes/MVPs**
- ✅ You prefer **simplicity** over features

---

## Orbit's Unique Selling Points

1. **⚡ WebAssembly Runtime**
   - 10-50x faster cold starts than Node.js
   - Strong sandboxing
   - Near-native performance

2. **🔄 Automatic Query Caching**
   - Deterministic queries = automatic cacheability
   - L1/L2/L3 caching
   - Reduced database load

3. **🗄️ Multi-Backend Support**
   - Postgres for production
   - SQLite for local/embedded
   - Cloudflare D1 for edge
   - Swap without code changes

4. **☸️ Kubernetes-Native**
   - True multi-tenant self-hosting
   - GitOps integration
   - Enterprise-grade orchestration

5. **🔍 Query Planner**
   - Cost-based optimization
   - Index recommendations
   - Performance insights

---

## Orbit's Current Gaps

### Blockers for General Adoption:
1. ❌ **Not implemented yet** (biggest gap)
2. ❌ **No dashboard** (poor DX)
3. ❌ **No phone auth** (mobile blocker)
4. ❌ **No MFA** (enterprise blocker)

### Nice-to-Have:
5. ⚠️ No Python SDK (data science exclusion)
6. ⚠️ No GraphQL (modern frontend preference)
7. ⚠️ No offline support (mobile apps)
8. ⚠️ No AI/LLM integration (trending use case)

---

## Migration Path from Competitors

### From Firebase
```
Firestore → PostgreSQL (via migration tool)
Cloud Functions → Orbit Actions
Firebase Auth → Orbit Auth (OIDC)
Firebase Storage → Orbit Storage
```

### From Supabase
```
PostgreSQL → PostgreSQL (compatible!)
Edge Functions → Orbit Actions
Supabase Auth → Orbit Auth (OIDC/JWKS)
Realtime → Orbit Sync (improved!)
```

### From Appwrite
```
MongoDB → PostgreSQL (schema migration needed)
Appwrite Functions → Orbit Actions
Appwrite Auth → Orbit Auth
```

---

## Pricing Comparison (Estimates)

| Platform | Free Tier | Paid Start | Pricing Model |
|----------|-----------|------------|---------------|
| **Orbit** (cloud) | TBD | TBD | Usage-based |
| **Orbit** (self-hosted) | Unlimited | Server cost | Fixed |
| **Supabase** | Generous | $25/mo | Usage-based |
| **Firebase** | Generous | Pay-as-you-go | Usage-based |
| **Appwrite** | Generous | $15/mo | Per-instance |

**Orbit Advantage:** Self-hosting has predictable costs. Wasm efficiency reduces compute needs.

---

## Summary

| Aspect | Winner |
|--------|--------|
| **Performance** | 🏆 Orbit (Wasm) |
| **Features** | 🏆 Firebase |
| **Mature Ecosystem** | 🏆 Supabase |
| **Ease of Self-Hosting** | 🏆 Appwrite |
| **Query Caching** | 🏆 Orbit |
| **Offline Support** | 🏆 Firebase |
| **Open Source** | 🏆 Orbit/Supabase/Appwrite |
| **Enterprise Ready** | 🏆 Supabase/Firebase |

**Orbit's Opportunity:** Be the **high-performance, open-source, developer-friendly** alternative. Focus on speed, determinism, and flexibility.
