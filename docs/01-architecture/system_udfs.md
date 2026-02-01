# System UDFs

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies internal, system-owned functions used by the control
plane and tooling.

## Goals

- Provide internal capabilities without exposing them to user apps.
- Allow CLI and admin APIs to call privileged functions.
- Keep user and system namespaces separate.

## Namespacing

- System functions live under `system:*` paths.
- User code cannot define `system:*` paths.
- System functions are excluded from user exports.

## Capabilities

System UDF categories:

- Schema validation and migrations
- Index backfill and progress reporting
- Usage accounting and billing
- Auth provider configuration
- Internal health and diagnostics

## Auth

- System UDFs require admin auth scope.
- Calls are routed through the admin control plane.

## Deployment

- System UDFs are bundled with the runtime.
- They are versioned separately from user modules.
