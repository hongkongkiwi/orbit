# Parity Backlog

**Status:** Specified
**Priority:** Low
**Dependencies:** See document content

This document tracks concrete gaps to reach feature parity for comparison 
with similar backend platforms. It is organized by domain with actionable tickets.

> **Note:** Orbit is an original implementation. This backlog tracks feature 
> parity for competitive analysis purposes only. See [comparisons/](../comparisons/) 
> for detailed platform comparisons.

Priority: P0 = core parity, P1 = important, P2 = nice-to-have.

## Object Storage

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| STORAGE-1 | Signed URL format | P0 | done | pending |
| STORAGE-2 | Upload flow | P0 | done | pending |
| STORAGE-3 | Provider abstraction | P1 | done | pending |
| STORAGE-4 | Retention + GC policy | P1 | done | pending |
| STORAGE-5 | CDN caching semantics | P1 | done | pending |
| STORAGE-6 | ACL model | P0 | done | pending |
| STORAGE-7 | Multi-region replication for objects | P1 | done | pending |
  - Spec draft: `gap_specifications.md` / Object Storage

## AI / Embeddings / Inference

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| AI-1 | Provider config schema | P1 | done | pending |
| AI-2 | Embedding pipeline triggers | P1 | done | pending |
| AI-3 | Inference request/response | P0 | done | pending |
| AI-4 | AI usage metering | P1 | done | pending |
| AI-5 | AI rate-limit/timeout errors | P0 | done | pending |
| AI-6 | Managed AI service integration (internal provider) | P1 | done | pending |
  - Spec draft: `gap_specifications.md` / AI

## Backend Functions / Runtime

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| UDF-1 | `#[http_action]` macro + registry metadata | P0 | done | pending |
| UDF-2 | Action DB access rules | P0 | done | pending |
| UDF-3 | functions.json runtime semantics | P0 | done | pending |
| UDF-4 | Module version propagation | P0 | done | pending |
| UDF-5 | Limits/timeout error mapping | P0 | done | pending |
  - Spec draft: `gap_specifications.md` / Runtime + HTTP Actions

## ORM / Data Access

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| ORM-1 | Relations via `ref` + helpers | P0 | done | pending |
| ORM-2 | Joins | P1 | done | pending |
| ORM-3 | Aggregates | P1 | done | pending |
| ORM-4 | Pagination + journals | P0 | done | pending |
| ORM-5 | Runtime schema validation | P0 | done | pending |
| ORM-6 | SQL escape hatch | P2 | done | pending |
  - Spec draft: `gap_specifications.md` / ORM

## Cross-cutting

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| X-1 | Expanded error codes | P0 | done | pending |
| X-2 | HTTP action auth modes in schema | P0 | done | pending |
| X-3 | Module version + request id headers | P0 | done | pending |
| X-4 | Args hash canonicalization | P0 | done | pending |
| X-5 | Module version propagation | P0 | done | pending |
  - Spec draft: `gap_specifications.md` / Cross-cutting

## Runtime Languages and Tooling

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| LANG-1 | JS/TS UDF toolchain (bundling, module resolution) | P1 | done | pending |
| LANG-2 | Node executor semantics for actions | P1 | done | pending |
| LANG-3 | System UDFs (internal functions) | P1 | done | pending |
| LANG-4 | JS/TS UDF runtime tests and fixtures | P2 | done | pending |

## Value Encoding and Shapes

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| VALUE-1 | Value encoding + ID encoding scheme | P0 | done | pending |
| VALUE-2 | Shape inference and schema inference rules | P2 | done | pending |
| VALUE-3 | Cursor format / shared-cursor strategy | P1 | done | pending |
| VALUE-4 | Packed value encoding for storage | P2 | done | pending |

## Auth Providers and Token Services

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| AUTH-1 | Provider integrations (e.g. WorkOS) | P2 | done | pending |
| AUTH-2 | Token issuer/refresh service (keybroker-style) | P1 | done | pending |

## Control Plane and Health

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| CP-1 | Health/readiness endpoints | P0 | done | pending |
| CP-2 | Cluster membership/control-plane orchestration | P1 | done | pending |
| CP-3 | Dynamic config loader + feature flags | P1 | done | pending |

## Self-Hosted Distribution

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| HOST-1 | Self-hosted packaging + install guide | P1 | done | pending |
| HOST-2 | Upgrade/migration strategy for self-hosted | P1 | done | pending |
| HOST-3 | Local backend binary distribution | P2 | done | pending |

## Observability Internals

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| OBS-1 | Log streaming protocol | P1 | done | pending |
| OBS-2 | Performance stats schema | P2 | done | pending |
| OBS-3 | Log interleaving/ordering guarantees | P2 | done | pending |
| OBS-4 | UDF metrics (per-function metrics) | P2 | done | pending |

## Connectors: Fivetran-style

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| ETL-1 | Fivetran source/destination protocols | P2 | done | pending |

## Storage Backends

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| DB-1 | MySQL backend support | P2 | done | pending |
| DB-2 | SQLite backend support | P2 | done | pending |
| DB-3 | Cloudflare D1 backend support | P2 | done | pending |

## Storage Export/Import

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| STORAGE-8 | Storage export (zip/archived format) | P2 | done | pending |
| STORAGE-9 | Storage import from export bundles | P2 | done | pending |

## SDK Packaging and Local Store

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| SDK-1 | JS SDK packaging + release strategy | P1 | done | pending |
| SDK-2 | Rust SDK crate packaging | P2 | done | pending |
| SDK-3 | SDK versioning policy | P1 | done | pending |
| SDK-4 | Local store persistence (offline cache) | P2 | done | pending |

## Events and Streaming

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| EVT-1 | Internal event bus for realtime updates | P1 | done | pending |
| EVT-2 | Change stream export API | P2 | done | pending |

## Performance and Load Testing

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| PERF-1 | Load generator and traffic replay | P2 | done | pending |
| PERF-2 | Performance stats collection | P2 | done | pending |

## Cryptography and Secret Envelopes

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| CRYPTO-1 | Secret envelope format (secretbox-style) | P1 | done | pending |
| CRYPTO-2 | KMS integration and key rotation | P1 | done | pending |

## Analytics

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| ANALYTICS-1 | Product analytics event pipeline | P2 | done | pending |

## Testing and Simulation

Status: spec complete, impl pending

| ID | Item | Priority | Spec | Impl |
| --- | --- | --- | --- | --- |
| TEST-1 | Scenario runner and simulated clusters | P2 | done | pending |
| TEST-2 | System UDF testing harness | P2 | done | pending |
