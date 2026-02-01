# Parity Target List

**Status:** Specified
**Priority:** Low
**Dependencies:** See document content

This document records whether each feature parity gap should be adopted,
deferred, or considered out-of-scope, along with a target milestone.

> **Note:** This is for planning purposes. See [comparisons/](../comparisons/) 
> for detailed competitive analysis. Icing is an original implementation.

Decision values:
- Adopt: include in Icing parity roadmap.
- Defer: keep for later, not in near-term milestones.
- Out-of-scope: not planned.

## AI / Embeddings / Inference

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| AI-6 | Managed AI service integration (internal provider) | Adopt | M5 | Cloud tier feature |

## Runtime Languages and Tooling

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| LANG-1 | JS/TS UDF toolchain (bundling, module resolution) | Adopt | M6+ | Optional JS runtime parity |
| LANG-2 | Node executor semantics for actions | Adopt | M6+ | Needed for JS actions |
| LANG-3 | System UDFs (internal functions) | Adopt | M5 | Control plane and CLI |
| LANG-4 | JS/TS UDF runtime tests and fixtures | Adopt | M7 | Runtime hardening |

## Value Encoding and Shapes

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| VALUE-1 | Value encoding + ID encoding scheme | Adopt | M2 | Cross-language stability |
| VALUE-2 | Shape inference and schema inference rules | Adopt | M4 | Optional DX enhancement |
| VALUE-3 | Cursor format / shared-cursor strategy | Adopt | M4 | Advanced pagination |
| VALUE-4 | Packed value encoding for storage | Defer | M7 | Performance optimization |

## Auth Providers and Token Services

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| AUTH-1 | Provider integrations (e.g. WorkOS) | Adopt | M6 | Cloud tier feature |
| AUTH-2 | Token issuer/refresh service | Adopt | M5 | Control plane support |

## Control Plane and Health

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| CP-1 | Health/readiness endpoints | Adopt | M2 | Required for ops |
| CP-2 | Cluster membership/control-plane orchestration | Adopt | M6 | Multi-region ops |
| CP-3 | Dynamic config loader + feature flags | Adopt | M5 | Rolling updates |

## Self-Hosted Distribution

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| HOST-1 | Self-hosted packaging + install guide | Adopt | M6 | Docker + binaries |
| HOST-2 | Upgrade/migration strategy for self-hosted | Adopt | M6 | Safety for upgrades |
| HOST-3 | Local backend binary distribution | Adopt | M6 | Self-hosted dev |

## Observability Internals

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| OBS-1 | Log streaming protocol | Adopt | M3 | Developer console |
| OBS-2 | Performance stats schema | Adopt | M5 | Optimization |
| OBS-3 | Log interleaving/ordering guarantees | Adopt | M5 | Multi-process logs |
| OBS-4 | UDF metrics (per-function metrics) | Adopt | M5 | Performance insights |

## Connectors: Fivetran-style

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| ETL-1 | Fivetran source/destination protocols | Adopt | M6 | Enterprise feature |

## Storage Backends

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| DB-1 | MySQL backend support | Defer | M7 | Keep Postgres-first |
| DB-2 | SQLite backend support | Defer | M7 | Local dev optional |
| DB-3 | Cloudflare D1 backend support | Defer | M7 | Edge deployment option |

## Storage Export/Import

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| STORAGE-8 | Storage export (zip/archived format) | Defer | M7 | Optional tooling |
| STORAGE-9 | Storage import from export bundles | Defer | M7 | Optional tooling |

## SDK Packaging and Local Store

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| SDK-1 | JS SDK packaging + release strategy | Adopt | M3 | Developer DX |
| SDK-2 | Rust SDK crate packaging | Adopt | M4 | Rust-first users |
| SDK-3 | SDK versioning policy | Adopt | M3 | Stability guarantees |
| SDK-4 | Local store persistence (offline cache) | Defer | M7 | Optional offline support |

## Events and Streaming

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| EVT-1 | Internal event bus for realtime updates | Adopt | M3 | Realtime scalability |
| EVT-2 | Change stream export API | Defer | M7 | Advanced integration |

## Performance and Load Testing

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| PERF-1 | Load generator and traffic replay | Adopt | M7 | Perf hardening |
| PERF-2 | Performance stats collection | Adopt | M5 | Optimization |

## Cryptography and Secret Envelopes

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| CRYPTO-1 | Secret envelope format (secretbox-style) | Adopt | M5 | Security hardening |
| CRYPTO-2 | KMS integration and key rotation | Adopt | M6 | Enterprise security |

## Analytics

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| ANALYTICS-1 | Product analytics event pipeline | Defer | M7 | Optional |

## Testing and Simulation

| ID | Item | Decision | Target Milestone | Notes |
| --- | --- | --- | --- | --- |
| TEST-1 | Scenario runner and simulated clusters | Adopt | M7 | Resilience testing |
| TEST-2 | System UDF testing harness | Adopt | M7 | Internal correctness |
