# Enhancement Proposals for Orbit

**Status:** Planning  
**Priority:** Strategic

This document outlines specific enhancements to make Orbit competitive with and superior to Supabase, Firebase, and Appwrite.

---

## EP-001: Phone Authentication (SMS)

**Status:** ✅ **SPECIFIED** - See [phone_authentication.md](../03-auth/phone_authentication.md)  
**Priority:** HIGH  
**Target:** v0.1 MVP  
**Gap:** Mobile apps require phone authentication

### Summary
Add phone authentication via SMS and WhatsApp using providers like Twilio, MessageBird, and AWS SNS. Includes rate limiting, automatic phone number formatting, and test mode for development.

### Key Features
- SMS OTP delivery
- WhatsApp Business API support
- Rate limiting (per number, per IP)
- Automatic E.164 formatting
- Test mode for development

---

## EP-002: Multi-Factor Authentication (MFA)

**Status:** ✅ **SPECIFIED** - See [mfa_authentication.md](../03-auth/mfa_authentication.md)  
**Priority:** HIGH  
**Target:** v0.1 MVP  
**Gap:** Enterprise security requirement

### Summary
Add comprehensive MFA support with TOTP (authenticator apps), WebAuthn (hardware keys/biometrics), and backup codes. Includes enrollment flows, challenge management, and recovery options.

### Key Features
- TOTP (Google Authenticator, Authy)
- WebAuthn (Touch ID, Face ID, YubiKey)
- Backup codes (single-use recovery)
- Per-user and per-role enforcement
- Grace period for enrollment

---

## EP-003: Offline Support & Sync

**Status:** ✅ **SPECIFIED** - See [offline_support.md](../08-client-sdks/offline_support.md)  
**Priority:** MEDIUM  
**Target:** v0.2  
**Gap:** Firestore's offline persistence is a key differentiator

### Summary
Add offline-first capabilities with local cache (IndexedDB/SQLite), mutation queuing, optimistic updates, and automatic conflict resolution. Enables apps to work without network connectivity.

### Key Features
- Local query caching
- Mutation queue with background sync
- Optimistic updates with rollback
- Configurable conflict resolution strategies
- Service Worker integration for background sync

---

## EP-004: Python SDK

**Status:** ✅ **SPECIFIED** - See [python_sdk.md](../08-client-sdks/python_sdk.md)  
**Priority:** MEDIUM  
**Target:** v0.2  
**Gap:** Data science/ML communities use Python

### Summary
First-class Python SDK for client-side usage and backend function development. Supports both native CPython (for jobs) and Pyodide/WASM (for edge functions). Integrates with pandas, numpy, and scikit-learn.

### Key Features
- Async/await client SDK
- Background job decorators
- Pandas/NumPy integration
- FastAPI/Django/Flask integration
- ML inference support (Hugging Face, etc.)

---

## EP-005: AI/LLM Integration

**Status:** ✅ **SPECIFIED** - See [ai_integration.md](../07-search/ai_integration.md)  
**Priority:** MEDIUM  
**Target:** v0.2  
**Gap:** AI apps need embeddings and vector search

### Summary
Native AI integration with automatic embedding generation, LLM gateway with multi-provider support (OpenAI, Anthropic, local models), RAG pipeline, and usage tracking. Eliminates need for external vector databases.

### Key Features
- Automatic embedding generation on data changes
- Vector semantic search
- Unified LLM gateway (multi-provider with fallback)
- RAG (Retrieval-Augmented Generation) pipeline
- Usage tracking and quotas
- Local AI support via Ollama

---

## EP-006: Admin Dashboard

**Status:** 📝 SPECIFIED (in separate proposal)  
**Priority:** HIGH  
**Target:** v0.1 MVP  
**Gap:** Poor onboarding without integrated dashboard

### Summary
Build a first-class admin dashboard with database explorer, auth management, function logs, realtime monitor, and storage browser. Critical for developer experience.

### Key Features
- Database table browser with query editor
- User management and auth overview
- Function deployment logs and metrics
- Realtime connection monitor
- Storage file browser
- Job queue status

### Technical Approach
Separate but first-class repository (`orbit-dashboard`) with:
- One-command local dev (`orbit dev` includes dashboard)
- Embeddable mode for production
- Kubernetes deployment manifests

---

## Implementation Priority Matrix

| Enhancement | Impact | Effort | Priority | Timeline | Status |
|-------------|--------|--------|----------|----------|--------|
| EP-001: Phone Auth | HIGH | MEDIUM | P1 | v0.1 | ✅ Specified |
| EP-002: MFA/TOTP | HIGH | MEDIUM | P1 | v0.1 | ✅ Specified |
| EP-006: Dashboard | HIGH | HIGH | P0 | v0.1 | 📝 Planned |
| EP-003: Offline | HIGH | HIGH | P1 | v0.2 | ✅ Specified |
| EP-004: Python SDK | MEDIUM | HIGH | P2 | v0.2 | ✅ Specified |
| EP-005: AI/LLM | MEDIUM | MEDIUM | P2 | v0.2 | ✅ Specified |

---

## Documentation Index

| Proposal | Document | Category |
|----------|----------|----------|
| Phone Authentication | [phone_authentication.md](../03-auth/phone_authentication.md) | Auth |
| MFA/TOTP | [mfa_authentication.md](../03-auth/mfa_authentication.md) | Auth |
| Offline Support | [offline_support.md](../08-client-sdks/offline_support.md) | Client SDK |
| Python SDK | [python_sdk.md](../08-client-sdks/python_sdk.md) | Client SDK |
| AI/LLM Integration | [ai_integration.md](../07-search/ai_integration.md) | Search/AI |

---

## Conclusion

These enhancements would make Orbit the most feature-complete open-source BaaS:

✅ **Phone Auth + MFA** - Mobile and enterprise requirements  
✅ **Offline Support** - Firestore parity for mobile apps  
✅ **Python SDK** - Data science and ML community  
✅ **AI/LLM Integration** - Native AI capabilities without external services  
✅ **Admin Dashboard** - Critical DX improvement

**Immediate focus:** Dashboard (EP-006), Phone Auth (EP-001), MFA (EP-002) - these are blockers for general adoption.
