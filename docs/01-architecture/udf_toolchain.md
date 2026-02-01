# JS/TS UDF Toolchain

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies the JavaScript/TypeScript user-defined function
toolchain, including bundling, module resolution, and artifact output.

## Goals

- Allow JS/TS developers to write queries/mutations/actions.
- Produce deterministic bundles with stable function registries.
- Provide fast local iteration with source maps.

## Source Layout

Default layout (configurable):

```
functions/
  projects.ts
  reports.ts
  analytics/
    stats.ts
```

Function path mapping:

- `functions/projects.ts` -> `projects:*`
- `functions/analytics/stats.ts` -> `analytics.stats:*`

## Build Pipeline

1. Resolve entrypoints under `functions/`.
2. Compile TypeScript to ES2022.
3. Bundle with a deterministic bundler (e.g., esbuild).
4. Emit `module.js`, `functions.json`, and sourcemaps.

## Module Resolution

- Node-style resolution (`node_modules` + package `exports`).
- Externalize builtins and banned modules (e.g., `fs` for queries).
- Lockfile is required for deterministic builds.

## Determinism Rules

- Queries/mutations must not use nondeterministic APIs.
- Bundler rewrites or blocks forbidden imports.
- Time and randomness are only available via runtime APIs.

## Sourcemaps

- Sourcemaps are emitted for stack traces.
- The runtime maps stack traces back to source paths.

## Artifact Outputs

- `functions.js`: bundled JS runtime module.
- `functions.json`: registry of functions and metadata.
- `source_maps/`: sourcemaps for debugging.

## Versioning

- `module_version` includes JS bundle hash + registry hash.
- Changes in dependency versions invalidate caches.
