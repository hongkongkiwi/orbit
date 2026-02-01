# SDK Packaging and Versioning

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies SDK packaging and release strategy.

## JS SDK

- Published to npm as `@orbit/client`.
- ESM + CJS builds.
- Includes browser and node entrypoints.

## Rust SDK

- Published as `orbit-sdk` crate.
- Semantic versioning with API stability guarantees.

## Versioning Policy

- Semver for all SDKs.
- Minor versions add backward-compatible APIs.
- Major versions reflect protocol changes.

## Local Store Persistence

- Optional local persistence for query cache.
- Pluggable storage adapter (IndexedDB, filesystem).
