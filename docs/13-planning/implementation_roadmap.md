# Implementation Roadmap

**Status:** Specified
**Priority:** Low
**Dependencies:** See document content

This document merges milestone issues with per-spec checklists to provide a
single execution view.

## Milestone 2 (Operations/Tooling)

- Health/readiness endpoints
- Token service + admin auth scopes
- CLI schema validation

## Milestone 3 (Storage/Scheduling/Observability)

- Storage export/import bundles
- Log streaming protocol
- Scheduler job schema

## Milestone 4 (Advanced Query/ORM)

- Shape inference tooling
- Shared cursor format

## Milestone 5 (Cloud/AI/Security)

- Managed AI proxy
- Secret envelopes + KMS
- Performance stats + UDF metrics

## Milestone 6 (Multi-Region/Connectors/Self-Hosted)

- Control plane orchestration
- Fivetran protocol
- Self-hosted packaging + upgrades

## Milestone 7 (Hardening)

- Load generator + replay
- Simulation runner
- System UDF testing

## Dependencies

- UDF toolchain and node executor are prerequisites for JS/TS runtime parity.
- Value encoding is required before packed storage or cursor sharing.
