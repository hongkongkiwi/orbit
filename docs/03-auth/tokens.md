# Token Service

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies the internal token service used for issuing and
refreshing tokens for control plane operations.

## Goals

- Issue short-lived admin tokens.
- Support token refresh for tooling.
- Provide audit logging for token issuance.

## Token Types

- Admin tokens (scoped, short-lived).
- Internal service tokens (for system UDFs).

## API (Planned)

- `POST /admin/v1/tokens` -> issue token
- `POST /admin/v1/tokens/refresh` -> refresh token
- `POST /admin/v1/tokens/revoke` -> revoke token

## Validation

- Tokens are JWTs signed by the control plane.
- Tokens include scope claims.
- Tokens are revoked via a short-lived revocation list.
