# Security

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** See document content

This document specifies security expectations for the runtime and control plane.

## Goals

- Strong isolation of user code.
- Secure storage of secrets and data.
- Safe authentication and authorization.

## Secrets Management (Specified)
- Secrets are stored encrypted at rest.
- Runtime exposes secrets via `ctx.env` or secret APIs.
- Secrets are never logged.

Secret rules (planned):

- Secrets are referenced by `secret_id` in configs.
- Secrets are scoped to a deployment and environment.
- Rotation creates a new version; old versions remain for a grace window.
- Access to secrets is audited (admin API only).

Secret envelope format: [secret_envelopes.md](../advanced/secret_envelopes.md).

## Encryption

- TLS in transit for all connections.
- Encryption at rest for databases and storage.

## SSRF and Egress Controls (Specified)
- Outbound HTTP is restricted to actions.
- Optional allowlists for outbound domains.
- Denylist for private IP ranges and link-local addresses.
- DNS resolution is performed by the gateway; resolved IP is rechecked.
- Max redirects and total bytes are capped.

Allowlist enforcement (planned):

- If an allowlist is configured, only matching domains are permitted.
- Validation order: parse URL -> check scheme -> resolve DNS -> check IP ranges
  -> enforce allowlist -> execute request.

## Admin Controls

- Admin keys are scoped to deployments.
- Audit logs record admin actions.

## Supply Chain

- Artifacts are signed and verified.
- ABI versions are checked on deploy.

Artifact signing (planned):

- Deployment artifacts are signed with a control-plane key.
- The runtime verifies signatures before activation.

SBOM (planned):

- Build pipeline emits a software bill of materials.
- SBOMs are stored with deployment metadata for auditing.
