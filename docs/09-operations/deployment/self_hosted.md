# Self-Hosted Distribution

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies self-hosted packaging and upgrades.

## Packaging

- Docker image with gateway + runtime + admin API.
- Optional standalone binary for local installs.
- Configuration via `icing.toml` and env vars.

## Required Services

- Postgres (required)
- Object storage (S3 compatible) for production

## Installation (Planned)

1. Pull docker image or download binary.
2. Configure `icing.toml`.
3. Run `icing migrate` to initialize schema.

## Upgrades

- Use rolling upgrades for multi-node.
- Migrations are applied once by the leader.
- Roll back by reactivating previous module version.

## Local Backend Binary

- Single binary for local dev and self-hosted evaluation.
- Includes embedded web server and runtime.
