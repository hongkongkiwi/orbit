# Authentication and Identity

**Status:** Specified
**Priority:** High
**Dependencies:** Varies by section


This document specifies authentication, identity, and authorization behavior
for the backend runtime and SDKs.

## Goals

- Support OIDC/JWT authentication with standard claims.
- Provide a simple identity API in backend functions.
- Make auth changes invalidate cached queries safely.
- Allow a secure admin mode for development and tooling.

## Identity Model

An identity represents the authenticated user for a request. Identity data is
optional: unauthenticated requests have no identity.

Core fields:

- `subject`: stable user id (JWT `sub`)
- `issuer`: identity provider (JWT `iss`)
- `token_identifier`: stable `(issuer|subject)` string
- Standard claims: `email`, `name`, `picture`, `roles`, etc.
- Custom claims: vendor-specific JSON values

## Token Types

- **User JWT**: OIDC-compatible tokens validated via issuer + JWKS.
- **Admin token**: privileged token for control plane and tooling.
- **None**: unauthenticated state.

## Validation

- Validate signature via JWKS or configured secret.
- Validate issuer, audience, and expiration.
- Allow small clock skew tolerance.
- Cache JWKS and revalidate on key rotation.

## Auth in Backend Functions

The function context exposes auth helpers:

```rust
if let Some(user_id) = ctx.auth.user_id() {
    // authenticated
}

let email = ctx.auth.token_claim("email");
```

Recommended patterns:

- Use explicit authorization checks in each function.
- Store ownership fields and index by owner id.
- Treat unauthenticated access as a separate scope.

## Auth and Caching

The query key includes auth scope:

```text
(authenticated? token_identifier : "anonymous")
```

When auth changes:

- The identity version increments.
- The client re-sends its query set.
- The server recomputes affected queries.

## Client Auth Flow

- The client accepts a token provider callback.
- Tokens can be rotated without restarting the client.
- Token changes send an `authenticate` message over sync.

## Admin Mode (Development)

- Admin tokens can impersonate users for testing.
- Impersonation is restricted to local/dev tooling.
- Admin tokens should never be exposed to untrusted clients.

## Provider Configuration Examples

### Auth0

```toml
# orbit.toml
[auth]
enabled = true

[[auth.providers]]
name = "auth0"
type = "oidc"
issuer = "https://your-domain.auth0.com/"
audience = "https://your-api.example.com"
jwks_url = "https://your-domain.auth0.com/.well-known/jwks.json"

# Claims mapping
[auth.providers.claims]
subject = "sub"
email = "email"
name = "name"
picture = "picture"
roles = "permissions"  # Auth0 permissions claim
```

### Firebase Authentication

```toml
# orbit.toml
[auth]
enabled = true

[[auth.providers]]
name = "firebase"
type = "oidc"
issuer = "https://securetoken.google.com/your-project-id"
audience = "your-project-id"
jwks_url = "https://www.googleapis.com/service_accounts/v1/metadata/x509/securetoken@system.gserviceaccount.com"

# Firebase-specific validation
[auth.providers.validation]
allow_unverified_email = false
require_email_verified = true
```

### AWS Cognito

```toml
# orbit.toml
[auth]
enabled = true

[[auth.providers]]
name = "cognito"
type = "oidc"
issuer = "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_xxxxx"
audience = "your-client-id"
jwks_url = "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_xxxxx/.well-known/jwks.json"

# Cognito groups as roles
[auth.providers.claims]
roles = "cognito:groups"
```

### Custom JWKS

```toml
# orbit.toml
[auth]
enabled = true

[[auth.providers]]
name = "internal"
type = "jwks"
jwks_url = "https://auth.internal.company.com/.well-known/jwks.json"
# Or inline JWKS for testing
# jwks = """{"keys": [...]}"""
```

## Admin Scopes and Rotation (Specified)
- Admin tokens are scoped to a deployment or environment.
- Admin tokens are issued with expiration and can be rotated.
- Control-plane admin keys should not be used by application clients.

Rotation rules (MVP):

- New admin keys can be issued without invalidating existing keys.
- Keys can be revoked immediately; revocation propagates within minutes.
- Admin tokens include `scope` claims (e.g. `deployments:write`).

Provider integrations: `docs/03-auth/providers/auth_providers.md`.
Token service: `docs/03-auth/advanced/token_service.md`.

## Multi-tenant Isolation

- Each deployment is a separate tenant boundary.
- Auth configuration is per deployment.
- Data is scoped to deployment and optionally per project namespace.

## Testing

### Test Coverage Requirements

| Test Type | Target | Files |
|-----------|--------|-------|
| Unit Tests | 90%+ | `crates/auth/src/**/*.test.rs` |
| Integration Tests | 100% | `crates/auth/tests/integration_*.rs` |
| Provider Tests | All providers | `crates/auth/tests/provider_*.rs` |

### Test Requirements

#### JWT Validation Tests

| ID | Description | Priority |
|----|-------------|----------|
| JWT-001 | Valid token accepted | Required |
| JWT-002 | Expired token rejected | Required |
| JWT-003 | Invalid signature rejected | Required |
| JWT-004 | Wrong issuer rejected | Required |
| JWT-005 | Wrong audience rejected | Required |
| JWT-006 | Malformed token rejected | Required |
| JWT-007 | Clock skew tolerance works | Required |
| JWT-008 | Key rotation handled | Required |

#### Identity Tests

| ID | Description | Priority |
|----|-------------|----------|
| ID-001 | Subject extracted correctly | Required |
| ID-002 | Claims accessible via API | Required |
| ID-003 | Anonymous requests have no identity | Required |
| ID-004 | Token identifier stable | Required |
| ID-005 | Custom claims accessible | Required |

#### Auth Change Tests

| ID | Description | Priority |
|----|-------------|----------|
| CH-001 | Auth change increments version | Required |
| CH-002 | Query key changes with auth | Required |
| CH-003 | Client re-authenticates on token change | Required |
| CH-004 | Cache invalidated on auth change | Required |

#### Admin Token Tests

| ID | Description | Priority |
|----|-------------|----------|
| AD-001 | Admin token validates | Required |
| AD-002 | Admin scope enforced | Required |
| AD-003 | Impersonation works in dev | Required |
| AD-004 | Impersonation blocked in prod | Required |
| AD-005 | Token rotation works | Required |
| AD-006 | Revocation propagates | Required |

### Test Vectors

```rust
/// JWT test tokens (non-sensitive, for testing only)
pub static JWT_TEST_VECTORS: &[JwtTestCase] = &[
    JwtTestCase {
        name: "valid_token",
        token: "eyJhbGciOiJSUzI1NiIs...",
        expected: ValidationResult::Valid {
            subject: "user_123",
            issuer: "https://auth.example.com",
        },
    },
    JwtTestCase {
        name: "expired_token",
        token: "eyJhbGciOiJSUzI1NiIs...",
        expected: ValidationResult::Expired,
    },
    JwtTestCase {
        name: "invalid_signature",
        token: "eyJhbGciOiJSUzI1NiIs...",
        expected: ValidationResult::InvalidSignature,
    },
];
```

### Example Test Implementations

#### Unit Test: JWT Validation

```rust
#[cfg(test)]
mod jwt_tests {
    use super::*;

    /// Test: JWT-001 - Valid token accepted
    #[test]
    fn test_valid_token_accepted() {
        let validator = JwtValidator::with_jwks(TEST_JWKS);
        let token = create_test_token(
            Claims {
                sub: "user_123",
                iss: "https://auth.example.com",
                aud: "my-app",
                exp: future_timestamp(),
            },
            TEST_KEY_ID,
        );

        let result = validator.validate(&token);

        assert!(result.is_valid());
        assert_eq!(result.subject(), "user_123");
    }

    /// Test: JWT-002 - Expired token rejected
    #[test]
    fn test_expired_token_rejected() {
        let validator = JwtValidator::with_jwks(TEST_JWKS);
        let token = create_test_token(
            Claims {
                sub: "user_123",
                iss: "https://auth.example.com",
                aud: "my-app",
                exp: past_timestamp(), // Expired
            },
            TEST_KEY_ID,
        );

        let result = validator.validate(&token);

        assert!(!result.is_valid());
        assert!(matches!(result.error(), Some(ValidationError::Expired)));
    }

    /// Test: JWT-008 - Key rotation handled
    #[tokio::test]
    async fn test_key_rotation() {
        let jwks = Arc::new(Mutex::new(create_jwks_with_key(KEY_1)));
        let validator = JwtValidator::new(JwksSource::Dynamic(jwks.clone()));

        // Token signed with new key (not yet in cache)
        let new_key = create_key_pair();
        let token = create_token_with_key(&new_key);

        // Simulate key rotation
        jwks.lock().await.add_key(new_key.public());

        // Should fetch new JWKS and validate
        let result = validator.validate(&token).await;
        assert!(result.is_valid());
    }
}
```

#### Integration Test: Auth Flow

```rust
/// Integration test: Full auth flow
#[tokio::test]
async fn test_auth_flow() {
    let auth_service = TestAuthService::new().await;

    // 1. Issue token
    let token = auth_service
        .issue_token(Claims {
            sub: "user_456",
            email: "test@example.com",
        })
        .await;

    // 2. Validate token
    let identity = auth_service.validate(&token).await.unwrap();

    // 3. Verify identity
    assert_eq!(identity.subject(), "user_456");
    assert_eq!(identity.claim("email"), Some("test@example.com"));
}

/// Test: CH-003 - Client re-authentication
#[tokio::test]
async fn test_client_reauthenticate() {
    let mut client = TestSyncClient::new().await;

    // Connect and subscribe
    client.connect().await;
    client.subscribe("getUser").await;

    // Authenticate
    let token = create_test_token();
    client.authenticate(&token).await;

    // Should receive auth acknowledgment
    let msg = client.recv().await;
    assert!(matches!(msg, Message::Authenticated { .. }));

    // Change token
    let new_token = create_test_token();
    client.authenticate(&new_token).await;

    // Should trigger re-evaluation
    let msg = client.recv().await;
    assert!(matches!(msg, Message::Transition { .. }));
}
```

### Mock Implementations

```rust
/// Mock JWT validator for testing
pub struct MockJwtValidator {
    valid_tokens: HashSet<String>,
    claims: HashMap<String, Claims>,
}

impl JwtValidator for MockJwtValidator {
    async fn validate(&self, token: &str) -> ValidationResult {
        if self.valid_tokens.contains(token) {
            let claims = self.claims.get(token).cloned()
                .unwrap_or_default();
            ValidationResult::Valid(claims)
        } else {
            ValidationResult::Invalid(ValidationError::InvalidToken)
        }
    }
}

/// Mock identity provider
pub struct MockIdentityProvider {
    users: HashMap<String, Identity>,
}
```

### Coverage Exclusions

- Test token generation helpers
- JWKS fetch retry logic (covered by integration tests)
- Debug logging

## Related Specifications

- `auth_providers.md` - Provider configuration
- `auth_providers_spec.md` - Provider specification
- `auth_advanced.md` - Magic links, anonymous auth, device flow
- `token_service.md` - Token lifecycle
- `authorization_rbac.md` - RBAC and permissions
- `testing_strategy.md` - Testing standards
