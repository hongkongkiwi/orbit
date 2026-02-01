# Product Analytics Pipeline

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies product analytics events for the platform.

## Goals

- Track feature usage for product decisions.
- Preserve privacy and allow opt-out.

## Event Types

- Deployment created
- Function invoked (aggregated, not per request)
- Storage usage updated

## Privacy

- No user content is logged.
- Events are aggregated per deployment.
- Opt-out available via config flag.
