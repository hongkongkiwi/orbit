# Auth Provider Specification

**Status:** Ready for Implementation
**Priority:** Medium
**Dependencies:** See document content

Comprehensive authentication provider integrations with OIDC discovery, JWKS, and provider-specific implementations.

## Overview

The auth provider system supports multiple authentication methods with standardized interfaces for OIDC, custom JWT, and provider-specific integrations.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Auth Provider Architecture                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                       Auth Provider Manager                         │   │
│  │                                                                     │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐          │   │
│  │  │  OIDC    │  │ Custom   │  │  WorkOS  │  │  Vercel  │          │   │
│  │  │ Provider │  │   JWT    │  │  Client  │  │  Claims  │          │   │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘          │   │
│  │       │             │             │             │                  │   │
│  │       └─────────────┴─────────────┴─────────────┘                  │   │
│  │                     │                                              │   │
│  │                     ▼                                              │   │
│  │          ┌─────────────────────┐                                  │   │
│  │          │   Token Validator   │                                  │   │
│  │          │                     │                                  │   │
│  │          │ - JWKS fetching     │                                  │   │
│  │          │ - Signature verify  │                                  │   │
│  │          │ - Claims extraction │                                  │   │
│  │          └─────────────────────┘                                  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                              │                                               │
│                              ▼                                               │
│                    ┌──────────────────┐                                     │
│                    │   Auth Context   │                                     │
│                    │                  │                                     │
│                    │ - User ID        │                                     │
│                    │ - Organization   │                                     │
│                    │ - Permissions    │                                     │
│                    └──────────────────┘                                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Provider Types

```rust
/// Authentication provider types
#[derive(Clone, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum AuthProviderType {
    /// OpenID Connect (OIDC) provider
    Oidc {
        /// Provider domain (e.g., "auth0.com", "workos.com")
        domain: String,
        /// Client/application ID
        client_id: String,
        /// Additional scopes to request
        scopes: Vec<String>,
    },
    /// Custom JWT validation
    CustomJwt {
        /// Expected issuer
        issuer: String,
        /// Expected audience
        audience: String,
        /// JWKS endpoint or data URL
        jwks: JwksSource,
        /// Signing algorithm
        algorithm: JwtAlgorithm,
    },
    /// WorkOS-specific provider
    WorkOs {
        /// WorkOS client ID
        client_id: String,
        /// API key for server-side validation
        api_key: String,
    },
    /// Auth0-specific provider
    Auth0 {
        /// Auth0 domain
        domain: String,
        /// Client ID
        client_id: String,
    },
    /// Clerk-specific provider
    Clerk {
        /// Clerk instance domain
        domain: String,
        /// JWT key (PEM)
        jwt_key: String,
    },
}

/// JWKS source configuration
#[derive(Clone, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum JwksSource {
    /// JWKS endpoint URL
    Endpoint { url: String },
    /// Inline JWKS data
    Inline { jwks: String },
    /// JWKS file path
    File { path: String },
}

/// JWT signing algorithms
#[derive(Clone, Copy, Debug, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "UPPERCASE")]
pub enum JwtAlgorithm {
    Rs256,
    Rs384,
    Rs512,
    Es256,
    Es384,
    EdDsa,
}
```

## JWKS (JSON Web Key Set) Support

```rust
use jsonwebtoken::{decode, decode_header, Algorithm, DecodingKey, Validation};
use reqwest::Client;
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;

/// JWKS cache with automatic refresh
pub struct JwksCache {
    /// Cached JWKS by source URL
    cache: Arc<RwLock<HashMap<String, CachedJwks>>>,
    /// HTTP client
    http_client: Client,
    /// Cache TTL
    ttl: Duration,
}

#[derive(Clone, Debug)]
struct CachedJwks {
    jwks: Jwks,
    fetched_at: Instant,
}

/// JSON Web Key Set
#[derive(Clone, Debug, Deserialize)]
pub struct Jwks {
    pub keys: Vec<Jwk>,
}

/// JSON Web Key
#[derive(Clone, Debug, Deserialize)]
pub struct Jwk {
    pub kty: String,
    pub kid: Option<String>,
    pub alg: Option<String>,
    pub n: Option<String>,  // RSA modulus
    pub e: Option<String>,  // RSA exponent
    pub x: Option<String>,  // EC/EdDSA x coordinate
    pub y: Option<String>,  // EC y coordinate
    pub crv: Option<String>, // EC curve
}

impl JwksCache {
    pub fn new(ttl: Duration) -> Self {
        Self {
            cache: Arc::new(RwLock::new(HashMap::new())),
            http_client: Client::new(),
            ttl,
        }
    }

    /// Fetch JWKS from source
    pub async fn fetch_jwks(&self,
        source: &JwksSource,
    ) -> Result<Jwks, AuthError> {
        let cache_key = match source {
            JwksSource::Endpoint { url } => url.clone(),
            JwksSource::Inline { jwks } => {
                return serde_json::from_str(jwks)
                    .map_err(|e| AuthError::InvalidJwks(e.to_string()));
            }
            JwksSource::File { path } => {
                let content = tokio::fs::read_to_string(path).await
                    .map_err(|e| AuthError::JwksFetch(e.to_string()))?;
                return serde_json::from_str(&content)
                    .map_err(|e| AuthError::InvalidJwks(e.to_string()));
            }
        };

        // Check cache
        {
            let cache = self.cache.read().await;
            if let Some(cached) = cache.get(&cache_key) {
                if cached.fetched_at.elapsed() < self.ttl {
                    return Ok(cached.jwks.clone());
                }
            }
        }

        // Fetch from endpoint
        let jwks = self.fetch_from_endpoint(&cache_key).await?;

        // Update cache
        {
            let mut cache = self.cache.write().await;
            cache.insert(cache_key, CachedJwks {
                jwks: jwks.clone(),
                fetched_at: Instant::now(),
            });
        }

        Ok(jwks)
    }

    async fn fetch_from_endpoint(&self,
        url: &str,
    ) -> Result<Jwks, AuthError> {
        let response = self.http_client
            .get(url)
            .timeout(Duration::from_secs(10))
            .send()
            .await
            .map_err(|e| AuthError::JwksFetch(e.to_string()))?;

        if !response.status().is_success() {
            return Err(AuthError::JwksFetch(
                format!("HTTP {}", response.status())
            ));
        }

        let jwks: Jwks = response.json().await
            .map_err(|e| AuthError::InvalidJwks(e.to_string()))?;

        Ok(jwks)
    }

    /// Get decoding key for a specific key ID
    pub fn get_decoding_key(
        jwks: &Jwks,
        kid: Option<&str>,
    ) -> Result<DecodingKey, AuthError> {
        let jwk = if let Some(kid) = kid {
            jwks.keys.iter()
                .find(|k| k.kid.as_deref() == Some(kid))
                .ok_or(AuthError::KeyNotFound(kid.to_string()))?
        } else {
            // Use first key if no kid specified
            jwks.keys.first()
                .ok_or(AuthError::NoKeysAvailable)?
        };

        Self::jwk_to_decoding_key(jwk)
    }

    fn jwk_to_decoding_key(jwk: &Jwk) -> Result<DecodingKey, AuthError> {
        match jwk.kty.as_str() {
            "RSA" => {
                let n = jwk.n.as_ref()
                    .ok_or(AuthError::InvalidJwk("Missing n".to_string()))?;
                let e = jwk.e.as_ref()
                    .ok_or(AuthError::InvalidJwk("Missing e".to_string()))?;
                DecodingKey::from_rsa_components(n, e)
                    .map_err(|e| AuthError::InvalidJwk(e.to_string()))
            }
            "EC" => {
                let x = jwk.x.as_ref()
                    .ok_or(AuthError::InvalidJwk("Missing x".to_string()))?;
                let y = jwk.y.as_ref()
                    .ok_or(AuthError::InvalidJwk("Missing y".to_string()))?;
                DecodingKey::from_ec_components(x, y)
                    .map_err(|e| AuthError::InvalidJwk(e.to_string()))
            }
            "OKP" => {
                let x = jwk.x.as_ref()
                    .ok_or(AuthError::InvalidJwk("Missing x".to_string()))?;
                DecodingKey::from_ed_components(x)
                    .map_err(|e| AuthError::InvalidJwk(e.to_string()))
            }
            _ => Err(AuthError::InvalidJwk(
                format!("Unsupported key type: {}", jwk.kty)
            )),
        }
    }
}
```

## OIDC Discovery

```rust
/// OIDC discovery document
#[derive(Clone, Debug, Deserialize)]
pub struct OidcDiscovery {
    pub issuer: String,
    pub authorization_endpoint: String,
    pub token_endpoint: String,
    pub userinfo_endpoint: Option<String>,
    pub jwks_uri: String,
    pub scopes_supported: Option<Vec<String>>,
    pub claims_supported: Option<Vec<String>>,
    pub id_token_signing_alg_values_supported: Option<Vec<String>>,
}

/// OIDC provider client
pub struct OidcProvider {
    domain: String,
    client_id: String,
    discovery: Option<OidcDiscovery>,
    jwks_cache: JwksCache,
    http_client: Client,
}

impl OidcProvider {
    pub fn new(domain: String, client_id: String) -> Self {
        Self {
            domain,
            client_id,
            discovery: None,
            jwks_cache: JwksCache::new(Duration::from_secs(3600)),
            http_client: Client::new(),
        }
    }

    /// Perform OIDC discovery
    pub async fn discover(&mut self) -> Result<&OidcDiscovery, AuthError> {
        if self.discovery.is_some() {
            return Ok(self.discovery.as_ref().unwrap());
        }

        let discovery_url = format!(
            "https://{}/.well-known/openid-configuration",
            self.domain
        );

        let response = self.http_client
            .get(&discovery_url)
            .timeout(Duration::from_secs(10))
            .send()
            .await
            .map_err(|e| AuthError::Discovery(e.to_string()))?;

        if !response.status().is_success() {
            return Err(AuthError::Discovery(
                format!("HTTP {}", response.status())
            ));
        }

        let discovery: OidcDiscovery = response.json().await
            .map_err(|e| AuthError::Discovery(e.to_string()))?;

        self.discovery = Some(discovery);
        Ok(self.discovery.as_ref().unwrap())
    }

    /// Validate ID token
    pub async fn validate_id_token(
        &self,
        token: &str,
    ) -> Result<TokenClaims, AuthError> {
        let discovery = self.discovery.as_ref()
            .ok_or(AuthError::NotDiscovered)?;

        // Decode header to get key ID
        let header = decode_header(token)
            .map_err(|e| AuthError::InvalidToken(e.to_string()))?;

        // Fetch JWKS
        let jwks_source = JwksSource::Endpoint {
            url: discovery.jwks_uri.clone(),
        };
        let jwks = self.jwks_cache.fetch_jwks(&jwks_source).await?;

        // Get decoding key
        let decoding_key = JwksCache::get_decoding_key(&jwks, header.kid.as_deref()
        )?;

        // Determine algorithm
        let algorithm = header.alg;

        // Set up validation
        let mut validation = Validation::new(algorithm);
        validation.set_issuer(&[discovery.issuer.as_str()]);
        validation.set_audience(&[self.client_id.as_str()]);
        validation.validate_exp = true;
        validation.leeway = 5; // 5 seconds clock skew

        // Decode and validate
        let token_data = decode::<TokenClaims>(token, &decoding_key, &validation)
            .map_err(|e| AuthError::InvalidToken(e.to_string()))?;

        Ok(token_data.claims)
    }
}

/// Standard token claims
#[derive(Clone, Debug, Deserialize)]
pub struct TokenClaims {
    /// Subject (user ID)
    pub sub: String,
    /// Issuer
    pub iss: String,
    /// Audience
    pub aud: String,
    /// Expiration time
    pub exp: i64,
    /// Issued at
    pub iat: i64,
    /// Email (optional)
    pub email: Option<String>,
    /// Name (optional)
    pub name: Option<String>,
    /// Picture URL (optional)
    pub picture: Option<String>,
    /// Organization ID (custom claim)
    pub org_id: Option<String>,
    /// Additional claims
    #[serde(flatten)]
    pub extra: HashMap<String, serde_json::Value>,
}
```

## WorkOS Integration

```rust
/// WorkOS-specific claims
#[derive(Clone, Debug, Deserialize)]
pub struct WorkOsClaims {
    #[serde(flatten)]
    pub standard: TokenClaims,
    /// WorkOS organization ID
    pub org_id: Option<String>,
    /// WorkOS connection ID
    pub connection_id: Option<String>,
    /// WorkOS connection type
    pub connection_type: Option<String>,
    /// SSO team ID
    pub sso_team_id: Option<String>,
}

/// Vercel-specific claims (via WorkOS)
#[derive(Clone, Debug, Deserialize)]
pub struct VercelClaims {
    #[serde(flatten)]
    pub standard: TokenClaims,
    /// Vercel installation ID
    pub installation_id: Option<String>,
    /// Vercel account ID
    pub account_id: Option<String>,
    /// User role
    pub user_role: Option<String>,
}

/// WorkOS client for server-side validation
pub struct WorkOsClient {
    client_id: String,
    api_key: String,
    http_client: Client,
    base_url: String,
}

impl WorkOsClient {
    pub fn new(client_id: String, api_key: String) -> Self {
        Self {
            client_id,
            api_key,
            http_client: Client::new(),
            base_url: "https://api.workos.com".to_string(),
        }
    }

    /// Validate session token with WorkOS API
    pub async fn validate_token(
        &self,
        token: &str,
    ) -> Result<WorkOsProfile, AuthError> {
        let response = self.http_client
            .post(format!("{}/sso/token", self.base_url))
            .header("Authorization", format!("Bearer {}", self.api_key))
            .json(&serde_json::json!({
                "client_id": self.client_id,
                "token": token,
            }))
            .send()
            .await
            .map_err(|e| AuthError::Provider(e.to_string()))?;

        if !response.status().is_success() {
            let error: WorkOsError = response.json().await
                .map_err(|e| AuthError::Provider(e.to_string()))?;
            return Err(AuthError::Provider(error.message));
        }

        let result: WorkOsTokenResponse = response.json().await
            .map_err(|e| AuthError::Provider(e.to_string()))?;

        Ok(result.profile)
    }
}

#[derive(Clone, Debug, Deserialize)]
pub struct WorkOsProfile {
    pub id: String,
    pub email: String,
    pub first_name: Option<String>,
    pub last_name: Option<String>,
    pub organization_id: Option<String>,
    pub connection_id: String,
    pub connection_type: String,
}

#[derive(Clone, Debug, Deserialize)]
pub struct WorkOsTokenResponse {
    pub profile: WorkOsProfile,
}

#[derive(Clone, Debug, Deserialize)]
pub struct WorkOsError {
    pub message: String,
}
```

## Auth0 Integration

```rust
/// Auth0 provider with specific configurations
pub struct Auth0Provider {
    domain: String,
    client_id: String,
    oidc: OidcProvider,
}

impl Auth0Provider {
    pub fn new(domain: String, client_id: String) -> Self {
        let oidc = OidcProvider::new(
            format!("{}.{}", domain, "auth0.com"),
            client_id.clone(),
        );

        Self {
            domain,
            client_id,
            oidc,
        }
    }

    /// Validate Auth0 token
    pub async fn validate_token(
        &mut self,
        token: &str,
    ) -> Result<Auth0Claims, AuthError> {
        // Use standard OIDC validation
        let claims = self.oidc.validate_id_token(token).await?;

        // Map to Auth0-specific claims
        Ok(Auth0Claims {
            sub: claims.sub,
            email: claims.email,
            email_verified: claims.extra.get("email_verified")
                .and_then(|v| v.as_bool())
                .unwrap_or(false),
            nickname: claims.extra.get("nickname")
                .and_then(|v| v.as_str().map(String::from)),
            picture: claims.picture,
            app_metadata: claims.extra.get("app_metadata")
                .cloned()
                .unwrap_or(serde_json::Value::Null),
            user_metadata: claims.extra.get("user_metadata")
                .cloned()
                .unwrap_or(serde_json::Value::Null),
        })
    }
}

#[derive(Clone, Debug, Deserialize)]
pub struct Auth0Claims {
    pub sub: String,
    pub email: Option<String>,
    pub email_verified: bool,
    pub nickname: Option<String>,
    pub picture: Option<String>,
    pub app_metadata: serde_json::Value,
    pub user_metadata: serde_json::Value,
}
```

## Clerk Integration

```rust
/// Clerk provider with JWT verification
pub struct ClerkProvider {
    domain: String,
    jwt_key: String,
    decoding_key: DecodingKey,
}

impl ClerkProvider {
    pub fn new(domain: String, jwt_key: String) -> Result<Self, AuthError> {
        let decoding_key = DecodingKey::from_rsa_pem(jwt_key.as_bytes())
            .map_err(|e| AuthError::InvalidKey(e.to_string()))?;

        Ok(Self {
            domain,
            jwt_key,
            decoding_key,
        })
    }

    /// Validate Clerk session token
    pub fn validate_token(
        &self,
        token: &str,
    ) -> Result<ClerkClaims, AuthError> {
        let mut validation = Validation::new(Algorithm::RS256);
        validation.set_issuer(&[format!("https://{}", self.domain)]);
        validation.validate_exp = true;

        let token_data = decode::<ClerkClaims>(
            token,
            &self.decoding_key,
            &validation
        ).map_err(|e| AuthError::InvalidToken(e.to_string()))?;

        Ok(token_data.claims)
    }
}

#[derive(Clone, Debug, Deserialize)]
pub struct ClerkClaims {
    pub sub: String,
    pub email: Option<String>,
    pub email_verified: Option<bool>,
    pub username: Option<String>,
    pub first_name: Option<String>,
    pub last_name: Option<String>,
    pub image_url: Option<String>,
    pub org_id: Option<String>,
    pub org_role: Option<String>,
}
```

## Auth Provider Registry

```rust
/// Registry of configured auth providers
pub struct AuthProviderRegistry {
    providers: HashMap<String, Box<dyn AuthProvider>>,
    jwks_cache: Arc<JwksCache>,
}

#[async_trait]
pub trait AuthProvider: Send + Sync {
    /// Provider name
    fn name(&self) -> &str;

    /// Validate token and return auth context
    async fn validate_token(
        &self,
        token: &str,
    ) -> Result<AuthContext, AuthError>;
}

impl AuthProviderRegistry {
    pub fn new() -> Self {
        Self {
            providers: HashMap::new(),
            jwks_cache: Arc::new(JwksCache::new(Duration::from_secs(3600))),
        }
    }

    /// Register a provider
    pub fn register_provider(
        &mut self,
        name: String,
        provider: Box<dyn AuthProvider>,
    ) {
        self.providers.insert(name, provider);
    }

    /// Create provider from configuration
    pub fn create_provider(
        &self,
        config: AuthProviderType,
    ) -> Result<Box<dyn AuthProvider>, AuthError> {
        match config {
            AuthProviderType::Oidc { domain, client_id, .. } => {
                Ok(Box::new(OidcAuthProvider::new(
                    domain,
                    client_id,
                    self.jwks_cache.clone(),
                )))
            }
            AuthProviderType::CustomJwt { issuer, audience, jwks, algorithm } => {
                Ok(Box::new(CustomJwtProvider::new(
                    issuer,
                    audience,
                    jwks,
                    algorithm,
                    self.jwks_cache.clone(),
                )))
            }
            AuthProviderType::WorkOs { client_id, api_key } => {
                Ok(Box::new(WorkOsAuthProvider::new(client_id, api_key)))
            }
            AuthProviderType::Auth0 { domain, client_id } => {
                Ok(Box::new(Auth0AuthProvider::new(domain, client_id)))
            }
            AuthProviderType::Clerk { domain, jwt_key } => {
                let provider = ClerkProvider::new(domain, jwt_key)?;
                Ok(Box::new(ClerkAuthProvider::new(provider)))
            }
        }
    }

    /// Validate token with any provider
    pub async fn validate_token(
        &self,
        token: &str,
    ) -> Result<AuthContext, AuthError> {
        // Try each provider in order
        for (name, provider) in &self.providers {
            match provider.validate_token(token).await {
                Ok(context) => return Ok(context),
                Err(e) => {
                    tracing::debug!(
                        "Token validation failed for provider {}: {}",
                        name, e
                    );
                }
            }
        }

        Err(AuthError::InvalidToken("No provider could validate token".to_string()))
    }
}

/// Authentication context after validation
#[derive(Clone, Debug)]
pub struct AuthContext {
    /// User ID
    pub user_id: String,
    /// Email
    pub email: Option<String>,
    /// Organization ID
    pub organization_id: Option<String>,
    /// Provider that validated the token
    pub provider: String,
    /// Raw claims
    pub claims: HashMap<String, serde_json::Value>,
}
```

## Error Types

```rust
#[derive(Debug, thiserror::Error)]
pub enum AuthError {
    #[error("OIDC discovery failed: {0}")]
    Discovery(String),

    #[error("JWKS fetch failed: {0}")]
    JwksFetch(String),

    #[error("Invalid JWKS: {0}")]
    InvalidJwks(String),

    #[error("Key not found: {0}")]
    KeyNotFound(String),

    #[error("No keys available in JWKS")]
    NoKeysAvailable,

    #[error("Invalid JWK: {0}")]
    InvalidJwk(String),

    #[error("Invalid token: {0}")]
    InvalidToken(String),

    #[error("Token expired")]
    TokenExpired,

    #[error("Token not yet valid")]
    TokenNotYetValid,

    #[error("Invalid audience")]
    InvalidAudience,

    #[error("Invalid issuer")]
    InvalidIssuer,

    #[error("Provider not discovered")]
    NotDiscovered,

    #[error("Provider error: {0}")]
    Provider(String),

    #[error("Invalid key: {0}")]
    InvalidKey(String),
}
```

## Configuration

```toml
# icing.toml - Auth provider configuration

[[auth.providers]]
type = "oidc"
name = "google"
domain = "accounts.google.com"
client_id = "${GOOGLE_CLIENT_ID}"
scopes = ["openid", "email", "profile"]

[[auth.providers]]
type = "auth0"
name = "auth0"
domain = "myapp"
client_id = "${AUTH0_CLIENT_ID}"

[[auth.providers]]
type = "workos"
name = "workos"
client_id = "${WORKOS_CLIENT_ID}"
api_key = "${WORKOS_API_KEY}"

[[auth.providers]]
type = "clerk"
name = "clerk"
domain = "clerk.myapp.com"
jwt_key = """${CLERK_JWT_KEY}"""

[[auth.providers]]
type = "custom_jwt"
name = "internal"
issuer = "https://auth.internal.com"
audience = "icing-api"
algorithm = "RS256"

[auth.providers.jwks]
type = "endpoint"
url = "https://auth.internal.com/.well-known/jwks.json"
```
