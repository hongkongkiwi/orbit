# Config Loader and Feature Flags

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies dynamic configuration loading and feature flags.

## Goals

- Roll out configuration changes without restarts.
- Support feature flags and staged rollouts.
- Provide safe defaults and auditing.

## Sources

- Control plane database (primary).
- Environment variables (override).
- Local `orbit.toml` for dev.

## Precedence

1. Environment variables
2. Control plane configs
3. Local file defaults

## Feature Flags

- Boolean or percentage rollouts.
- Flags are scoped to deployment and environment.
- Changes are auditable and versioned.

## Caching

- Gateways cache configs for 30s.
- Runtimes poll for updates every 10s.
