# Auth Provider Integrations

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies provider-specific auth integrations.

## Goals

- Provide ready-made integrations for common providers.
- Normalize claims into the identity model.
- Support token refresh where applicable.

## Supported Providers (Planned)

- WorkOS
- Auth0
- Clerk
- Firebase (OIDC)

## Provider Config

Each provider maps to the generic auth config:

```text
provider: "workos"
issuer: "https://api.workos.com"
jwks_url: "https://api.workos.com/sso/jwks"
audience: "..."
```

## Claim Mapping

- `sub` -> `subject`
- `iss` -> `issuer`
- `email`, `name`, `picture` -> standard fields
- Provider-specific fields are stored under `custom_claims`
