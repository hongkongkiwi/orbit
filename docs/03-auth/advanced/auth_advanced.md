# Advanced Authentication Methods

**Status:** Ready for Implementation
**Priority:** High
**Dependencies:** auth.md, auth_providers_spec.md, token_service.md

This document specifies advanced authentication methods: magic links (email), anonymous authentication, and device authorization flow. These complement the OIDC/JWT-based authentication in `auth_providers_spec.md`.

## Overview

| Method | Use Case | User Action | Session Type |
|--------|----------|-------------|--------------|
| **Magic Link** | Passwordless email auth | Click link in email | Convertible to permanent |
| **Anonymous** | Try-before-you-buy | None (automatic) | Must link to permanent |
| **Device Flow** | TV, CLI, IoT devices | Enter code on secondary device | Full session |

## Magic Link Authentication

Magic links allow passwordless authentication via email. The user receives an email with a single-use link that authenticates them.

### Flow Overview

```
┌─────────┐     Request Magic Link      ┌─────────┐
│  Client │ ───────────────────────────>│ Gateway │
│         │                             │         │
│         │<─────────────────────────── │         │
│         │     Email sent response     │         │
└─────────┘                             └────┬────┘
                                             │
                              ┌──────────────┼──────────────┐
                              │              │              │
                              ▼              ▼              ▼
                         ┌─────────┐   ┌─────────┐   ┌─────────┐
                         │  Email  │   │  Token  │   │  Rate   │
                         │ Service │   │  Store  │   │ Limiter │
                         └─────────┘   └─────────┘   └─────────┘

┌─────────┐     Click Magic Link        ┌─────────┐     Validate      ┌─────────┐
│  User   │────────────────────────────>│ Gateway │─────────────────>│  Token  │
│         │                             │         │                  │  Store  │
│         │<────────────────────────────│         │<─────────────────│         │
│ Browser │    Redirect with tokens     │         │   Token valid    └─────────┘
└─────────┘                             └─────────┘
```

### API Endpoints

#### Request Magic Link

```http
POST /api/auth/magic-link/request HTTP/1.1
Content-Type: application/json

{
  "email": "user@example.com",
  "redirectUrl": "https://app.example.com/auth/callback",
  "provider": "default"  // Optional: specific email provider
}
```

**Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "message": "If an account exists for this email, you will receive a magic link"
}
```

> **Security Note:** Always return success even if email doesn't exist to prevent enumeration attacks.

#### Verify Magic Link

```http
GET /api/auth/magic-link/verify?token=abc123...&redirectUrl=... HTTP/1.1
```

**Success Response (redirect):**

```http
HTTP/1.1 302 Found
Location: https://app.example.com/auth/callback?token=eyJhbG...&refresh=abc...
Set-Cookie: icing_session=eyJhbG...; HttpOnly; Secure; SameSite=Strict; Max-Age=86400
```

**Error Response:**

```http
HTTP/1.1 302 Found
Location: https://app.example.com/auth/error?code=token_expired
```

### Token Structure

```rust
pub struct MagicLinkToken {
    /// Unique token identifier
    pub token_id: String,
    /// User email address
    pub email: String,
    /// Token expiration time
    pub expires_at: Timestamp,
    /// Maximum number of uses (usually 1)
    pub max_uses: u32,
    /// Number of times used
    pub used_count: u32,
    /// Whether token is revoked
    pub revoked: bool,
    /// Associated user ID (if existing user)
    pub user_id: Option<String>,
    /// IP address that requested the link
    pub request_ip: IpAddr,
    /// Metadata for analytics
    pub metadata: MagicLinkMetadata,
}

pub struct MagicLinkMetadata {
    /// User agent of requester
    pub user_agent: Option<String>,
    /// Timestamp of request
    pub requested_at: Timestamp,
    /// Timestamp of verification (if used)
    pub verified_at: Option<Timestamp>,
}
```

### Configuration

```rust
pub struct MagicLinkConfig {
    /// Token expiration time (default: 15 minutes)
    pub token_expiry: Duration,
    /// Maximum uses per token (default: 1)
    pub max_uses: u32,
    /// Rate limit: requests per email per hour
    pub rate_limit_per_email: u32,
    /// Rate limit: requests per IP per hour
    pub rate_limit_per_ip: u32,
    /// Email template configuration
    pub email_template: EmailTemplateConfig,
    /// URL signing secret
    pub signing_secret: String,
}

pub struct EmailTemplateConfig {
    /// Template for magic link email
    pub template_id: String,
    /// From address
    pub from_address: String,
    /// From name
    pub from_name: String,
    /// Subject line
    pub subject: String,
    /// Custom branding
    pub branding: Option<BrandingConfig>,
}
```

### Email Template

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Sign in to {{app_name}}</title>
</head>
<body>
  <h1>Sign in to {{app_name}}</h1>

  <p>Click the button below to sign in:</p>

  <a href="{{magic_link_url}}"
     style="display: inline-block; padding: 12px 24px;
            background: #007bff; color: white; text-decoration: none;
            border-radius: 4px;">
    Sign In
  </a>

  <p>Or copy and paste this link:</p>
  <code>{{magic_link_url}}</code>

  <p>This link expires in {{expiry_minutes}} minutes and can only be used once.</p>

  <p>If you didn't request this email, you can safely ignore it.</p>

  <hr>
  <p><small>Requested from {{request_ip}} at {{request_time}}</small></p>
</body>
</html>
```

### Security Considerations

1. **Token Entropy:** Minimum 128 bits of randomness
2. **Short Expiry:** 15 minutes maximum
3. **Single Use:** Tokens invalidated after first use
4. **Rate Limiting:** Prevent abuse
5. **Secure Transport:** HTTPS only
6. **No Sensitive Data:** Tokens don't contain PII

### Implementation

```rust
pub struct MagicLinkService {
    token_store: Arc<dyn TokenStore>,
    email_service: Arc<dyn EmailService>,
    config: MagicLinkConfig,
    rate_limiter: Arc<RateLimiter>,
}

impl MagicLinkService {
    /// Request a magic link for the given email
    pub async fn request_magic_link(
        &self,
        email: String,
        redirect_url: Option<String>,
        request_context: RequestContext,
    ) -> Result<MagicLinkResponse, Error> {
        // Rate limit check
        self.check_rate_limits(&email, &request_context.ip).await?;

        // Generate secure token
        let token = self.generate_token();

        // Look up or create user
        let user = self.get_or_create_user(&email).await?;

        // Store token
        let magic_link = MagicLinkToken {
            token_id: token.clone(),
            email: email.clone(),
            expires_at: now() + self.config.token_expiry,
            max_uses: self.config.max_uses,
            used_count: 0,
            revoked: false,
            user_id: Some(user.id.clone()),
            request_ip: request_context.ip,
            metadata: MagicLinkMetadata {
                user_agent: request_context.user_agent,
                requested_at: now(),
                verified_at: None,
            },
        };

        self.token_store.store(&token, magic_link).await?;

        // Send email
        self.send_magic_link_email(&email, &token, redirect_url).await?;

        Ok(MagicLinkResponse {
            success: true,
        })
    }

    /// Verify a magic link token
    pub async fn verify_magic_link(
        &self,
        token: String,
    ) -> Result<AuthTokens, Error> {
        let mut magic_link = self.token_store
            .get::<MagicLinkToken>(&token)
            .await?
            .ok_or(Error::InvalidToken)?;

        // Validate token
        if magic_link.revoked {
            return Err(Error::TokenRevoked);
        }

        if magic_link.expires_at < now() {
            return Err(Error::TokenExpired);
        }

        if magic_link.used_count >= magic_link.max_uses {
            return Err(Error::TokenAlreadyUsed);
        }

        // Mark as used
        magic_link.used_count += 1;
        magic_link.metadata.verified_at = Some(now());

        self.token_store.store(&token, magic_link.clone()).await?;

        // Generate auth tokens
        let user = self.get_user(&magic_link.user_id.unwrap()).await?;
        let tokens = self.create_auth_tokens(user).await?;

        // Emit event for audit log
        self.emit_auth_event(AuthEvent::MagicLinkVerified {
            user_id: user.id,
            email: magic_link.email,
        }).await?;

        Ok(tokens)
    }

    fn generate_token(&self) -> String {
        // 32 bytes = 256 bits of entropy
        let bytes = generate_secure_random(32);
        base64_url_encode(&bytes)
    }
}
```

## Anonymous Authentication

Anonymous authentication allows users to interact with the application without providing credentials. The session can later be linked to a permanent account.

### Use Cases

- Guest checkout in e-commerce
- Try-before-you-buy features
- Reduced friction onboarding
- Temporary device access

### Flow Overview

```
┌─────────┐     Request Anonymous Token    ┌─────────┐
│  Client │ ─────────────────────────────> │ Gateway │
│         │                                │         │
│         │<────────────────────────────── │         │
│         │    {anonymous_token, expires}  │         │
└─────────┘                                └─────────┘
      │
      │ Use token for API calls
      ▼
┌─────────┐     Later: Link Account        ┌─────────┐
│  Client │ ─────────────────────────────> │ Gateway │
│         │   {anonymous_token, provider}  │         │
│         │<────────────────────────────── │         │
│         │    {linked: true, new_token}   │         │
└─────────┘                                └─────────┘
```

### API Endpoints

#### Create Anonymous Session

```http
POST /api/auth/anonymous HTTP/1.1
Content-Type: application/json
X-Client-Id: optional-client-identifier

{
  "deviceInfo": {
    "platform": "ios",
    "deviceId": "optional-device-identifier"
  }
}
```

**Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "def50200...",
  "expiresAt": "2024-01-15T11:30:00Z",
  "anonymousId": "anon_abc123",
  "isAnonymous": true
}
```

#### Link Anonymous Account

```http
POST /api/auth/anonymous/link HTTP/1.1
Content-Type: application/json
Authorization: Bearer {anonymous_token}

{
  "provider": "magic-link",
  "email": "user@example.com"
}
```

Or with OIDC:

```http
POST /api/auth/anonymous/link HTTP/1.1
Content-Type: application/json
Authorization: Bearer {anonymous_token}

{
  "provider": "oidc",
  "idToken": "eyJhbGciOiJSUzI1NiIs..."
}
```

**Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIs...",  // New permanent token
  "refreshToken": "def50200...",
  "expiresAt": "2024-01-15T11:30:00Z",
  "userId": "user_xyz789",
  "isAnonymous": false,
  "dataMerged": true  // Whether anonymous data was preserved
}
```

### Token Structure

```rust
pub struct AnonymousToken {
    /// Anonymous session ID
    pub anonymous_id: String,
    /// Session expiration
    pub expires_at: Timestamp,
    /// Device information
    pub device_info: DeviceInfo,
    /// Whether this session has been linked
    pub linked_to_user: Option<String>,
    /// Creation timestamp
    pub created_at: Timestamp,
}

pub struct DeviceInfo {
    /// Platform (ios, android, web, etc.)
    pub platform: Option<String>,
    /// Device identifier (if provided)
    pub device_id: Option<String>,
    /// User agent string
    pub user_agent: Option<String>,
}
```

### Anonymous Identity

```rust
pub struct AnonymousIdentity {
    /// Anonymous identifier (subject claim)
    pub anonymous_id: String,
    /// Token issuer
    pub issuer: String,
    /// Issued at timestamp
    pub issued_at: Timestamp,
    /// Expiration timestamp
    pub expires_at: Timestamp,
    /// Session ID
    pub session_id: String,
}

impl Identity for AnonymousIdentity {
    fn subject(&self) -> &str {
        &self.anonymous_id
    }

    fn is_anonymous(&self) -> bool {
        true
    }
}
```

### Configuration

```rust
pub struct AnonymousAuthConfig {
    /// Token expiration (default: 30 days)
    pub token_expiry: Duration,
    /// Maximum anonymous sessions per device
    pub max_sessions_per_device: u32,
    /// Whether to allow anonymous mutations
    pub allow_mutations: bool,
    /// Rate limits for anonymous requests
    pub rate_limits: AnonymousRateLimits,
    /// Data retention after linking (days)
    pub data_retention_days: u32,
}

pub struct AnonymousRateLimits {
    /// Requests per minute per anonymous session
    pub requests_per_minute: u32,
    /// Concurrent WebSocket connections
    pub max_websocket_connections: u32,
    /// Maximum data storage (bytes)
    pub max_storage_bytes: u64,
}
```

### Data Migration on Link

When an anonymous user links to a permanent account, their data must be migrated:

```rust
pub struct DataMigrationService {
    storage: Arc<dyn Storage>,
}

impl DataMigrationService {
    /// Migrate anonymous user data to permanent account
    pub async fn migrate_anonymous_data(
        &self,
        anonymous_id: &str,
        user_id: &str,
    ) -> Result<MigrationResult, Error> {
        // Get all data owned by anonymous user
        let anonymous_data = self.storage
            .query("SELECT * FROM user_data WHERE owner_id = ?", anonymous_id)
            .await?;

        // Begin transaction
        let mut tx = self.storage.begin_transaction().await?;

        // Transfer ownership
        for record in &anonymous_data {
            tx.execute(
                "UPDATE user_data SET owner_id = ? WHERE id = ?",
                &[user_id, &record.id],
            ).await?;
        }

        // Update user profile with merged data
        tx.execute(
            "UPDATE users SET
             preferences = COALESCE(preferences, '{}') || ?,
             updated_at = ?
             WHERE id = ?",
            &[merged_preferences, now(), user_id],
        ).await?;

        // Delete anonymous session
        tx.execute(
            "DELETE FROM anonymous_sessions WHERE anonymous_id = ?",
            &[anonymous_id],
        ).await?;

        tx.commit().await?;

        Ok(MigrationResult {
            records_migrated: anonymous_data.len(),
            anonymous_id: anonymous_id.to_string(),
            user_id: user_id.to_string(),
        })
    }
}
```

### Implementation

```rust
pub struct AnonymousAuthService {
    token_service: Arc<TokenService>,
    storage: Arc<dyn Storage>,
    config: AnonymousAuthConfig,
}

impl AnonymousAuthService {
    /// Create a new anonymous session
    pub async fn create_session(
        &self,
        device_info: DeviceInfo,
    ) -> Result<AnonymousTokens, Error> {
        // Check session limits for device
        if let Some(ref device_id) = device_info.device_id {
            let session_count = self.count_device_sessions(device_id).await?;
            if session_count >= self.config.max_sessions_per_device {
                return Err(Error::TooManySessions);
            }
        }

        // Generate anonymous ID
        let anonymous_id = format!("anon_{}", generate_id());
        let session_id = generate_id();

        // Create token
        let token = self.token_service.create_anonymous_token(
            &anonymous_id,
            &session_id,
            self.config.token_expiry,
        ).await?;

        // Store session
        let session = AnonymousSession {
            anonymous_id: anonymous_id.clone(),
            session_id: session_id.clone(),
            device_info,
            created_at: now(),
            expires_at: now() + self.config.token_expiry,
            linked_to_user: None,
        };

        self.storage.store_anonymous_session(session).await?;

        Ok(AnonymousTokens {
            token,
            anonymous_id,
            expires_at: now() + self.config.token_expiry,
        })
    }

    /// Link anonymous session to permanent account
    pub async fn link_account(
        &self,
        anonymous_token: &str,
        link_request: LinkRequest,
    ) -> Result<AuthTokens, Error> {
        // Validate anonymous token
        let anonymous_session = self.validate_anonymous_token(anonymous_token).await?;

        // Verify identity via requested provider
        let identity = match link_request {
            LinkRequest::MagicLink { email } => {
                self.verify_magic_link_and_get_identity(email).await?
            }
            LinkRequest::Oidc { id_token } => {
                self.verify_oidc_token(id_token).await?
            }
            LinkRequest::Password { email, password } => {
                self.verify_password(email, password).await?
            }
        }?;

        // Get or create user
        let user = self.get_or_create_user(identity).await?;

        // Migrate anonymous data
        self.migrate_data(&anonymous_session.anonymous_id, &user.id).await?;

        // Mark session as linked
        self.storage.link_anonymous_session(
            &anonymous_session.anonymous_id,
            &user.id,
        ).await?;

        // Generate permanent tokens
        let tokens = self.token_service.create_auth_tokens(&user).await?;

        // Emit event
        self.emit(AuthEvent::AnonymousLinked {
            anonymous_id: anonymous_session.anonymous_id,
            user_id: user.id,
        }).await?;

        Ok(tokens)
    }
}
```

## Device Authorization Flow

Device flow (RFC 8628) is designed for input-constrained devices (TVs, smart displays, CLI tools) where entering credentials is difficult.

### Flow Overview

```
Device                    Icing Backend              User's Phone/Computer
  │                              │                              │
  │  1. Request Device Code      │                              │
  │ ───────────────────────────> │                              │
  │                              │                              │
  │ <─────────────────────────── │                              │
  │     {device_code,            │                              │
  │      user_code,              │                              │
  │      verification_uri}       │                              │
  │                              │                              │
  │  2. Display user_code        │                              │
  │     and verification_uri     │                              │
  │                              │                              │
  │                              │  3. User navigates to        │
  │                              │     verification_uri         │
  │                              │ <────────────────────────────│
  │                              │                              │
  │                              │  4. Enters user_code         │
  │                              │ <────────────────────────────│
  │                              │                              │
  │                              │  5. Authenticates            │
  │                              │ <────────────────────────────│
  │                              │                              │
  │  6. Poll for token           │                              │
  │ ───────────────────────────> │                              │
  │                              │                              │
  │ <─────────────────────────── │                              │
  │     {pending}                │                              │
  │                              │                              │
  │  7. Poll for token           │                              │
  │ ───────────────────────────> │                              │
  │                              │                              │
  │ <─────────────────────────── │                              │
  │     {access_token,           │                              │
  │      refresh_token}          │                              │
  │                              │                              │
```

### API Endpoints

#### Request Device Code

```http
POST /api/auth/device/code HTTP/1.1
Content-Type: application/x-www-form-urlencoded

client_id=my_app&scope=openid profile
```

**Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "device_code": "GmRhmhcxhwEzkoEqiMEq_DyXEYuU6ioqR8bb",
  "user_code": "WDJB-MJHT",
  "verification_uri": "https://icing.io/activate",
  "verification_uri_complete": "https://icing.io/activate?user_code=WDJB-MJHT",
  "expires_in": 1800,
  "interval": 5
}
```

#### Poll for Token

```http
POST /api/auth/device/token HTTP/1.1
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:device_code&
device_code=GmRhmhcxhwEzkoEqiMEq_DyXEYuU6ioqR8bb&
client_id=my_app
```

**Pending Response:**

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": "authorization_pending",
  "error_description": "User has not yet completed authorization"
}
```

**Success Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "refresh_token": "def50200...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

#### Verify User Code (User Interface)

```http
POST /api/auth/device/verify HTTP/1.1
Content-Type: application/json
Cookie: session=authenticated_user_session

{
  "user_code": "WDJB-MJHT",
  "authorize": true  // or false to deny
}
```

**Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "device_name": "Living Room TV",
  "scopes": ["openid", "profile"]
}
```

### Device Code Structure

```rust
pub struct DeviceCode {
    /// Unique device code (backend-only)
    pub device_code: String,
    /// Short code for user to enter
    pub user_code: String,
    /// Client application ID
    pub client_id: String,
    /// Requested scopes
    pub scopes: Vec<String>,
    /// Device code expiration
    pub expires_at: Timestamp,
    /// Polling interval in seconds
    pub interval: u32,
    /// Current status
    pub status: DeviceCodeStatus,
    /// Authorized user (when status is Authorized)
    pub authorized_user: Option<String>,
    /// Device information
    pub device_info: DeviceInfo,
}

pub enum DeviceCodeStatus {
    Pending,
    Authorized { user_id: String },
    Denied,
    Expired,
}

pub struct DeviceInfo {
    /// Device name (if provided)
    pub name: Option<String>,
    /// IP address
    pub ip: IpAddr,
    /// User agent
    pub user_agent: Option<String>,
}
```

### User Code Generation

User codes must be easy to type and unlikely to be guessed:

```rust
pub fn generate_user_code() -> String {
    // Use memorable format: ABCD-EFGH
    // Exclude confusing characters: 0, O, 1, I, L
    const CHARSET: &[u8] = b"ABCDEFGHJKMNPQRSTUVWXYZ23456789";

    let mut rng = thread_rng();
    let chars: String = (0..8)
        .map(|_| CHARSET[rng.gen_range(0..CHARSET.len())] as char)
        .collect();

    format!("{}-{}", &chars[0..4], &chars[4..8])
}

pub fn normalize_user_code(input: &str) -> String {
    // Convert to uppercase, remove ambiguous chars
    input.to_uppercase()
        .replace('0', 'O')
        .replace('1', 'I')
        .replace('-', "")
        .replace(' ', "")
}
```

### Configuration

```rust
pub struct DeviceFlowConfig {
    /// Device code expiration (default: 30 minutes)
    pub device_code_expiry: Duration,
    /// Polling interval in seconds (default: 5)
    pub polling_interval: u32,
    /// Maximum polling attempts
    pub max_poll_attempts: u32,
    /// User code format
    pub user_code_format: UserCodeFormat,
    /// Rate limits
    pub rate_limits: DeviceFlowRateLimits,
}

pub struct UserCodeFormat {
    /// Length of user code (excluding separator)
    pub length: u8,
    /// Character grouping (e.g., 4-4)
    pub grouping: Vec<u8>,
    /// Separator character
    pub separator: char,
}

pub struct DeviceFlowRateLimits {
    /// Device codes per IP per hour
    pub codes_per_ip: u32,
    /// Token requests per device code
    pub polls_per_code: u32,
}
```

### Implementation

```rust
pub struct DeviceFlowService {
    store: Arc<dyn DeviceCodeStore>,
    token_service: Arc<TokenService>,
    config: DeviceFlowConfig,
}

impl DeviceFlowService {
    /// Initiate device authorization
    pub async fn initiate(
        &self,
        client_id: String,
        scopes: Vec<String>,
        device_info: DeviceInfo,
    ) -> Result<DeviceCodeResponse, Error> {
        // Generate codes
        let device_code = generate_secure_token(32);
        let user_code = generate_user_code();

        let device_code_entry = DeviceCode {
            device_code: device_code.clone(),
            user_code: user_code.clone(),
            client_id,
            scopes,
            expires_at: now() + self.config.device_code_expiry,
            interval: self.config.polling_interval,
            status: DeviceCodeStatus::Pending,
            authorized_user: None,
            device_info,
        };

        self.store.store(device_code_entry).await?;

        Ok(DeviceCodeResponse {
            device_code,
            user_code,
            verification_uri: "https://icing.io/activate".to_string(),
            verification_uri_complete: format!(
                "https://icing.io/activate?user_code={}",
                user_code
            ),
            expires_in: self.config.device_code_expiry.as_secs(),
            interval: self.config.polling_interval,
        })
    }

    /// Poll for access token
    pub async fn poll_token(
        &self,
        device_code: &str,
    ) -> Result<TokenResponse, PollError> {
        let entry = self.store.get(device_code).await?;

        if entry.is_none() {
            return Err(PollError::InvalidDeviceCode);
        }

        let entry = entry.unwrap();

        // Check expiration
        if entry.expires_at < now() {
            return Err(PollError::Expired);
        }

        match entry.status {
            DeviceCodeStatus::Pending => {
                Err(PollError::AuthorizationPending)
            }
            DeviceCodeStatus::Denied => {
                Err(PollError::AccessDenied)
            }
            DeviceCodeStatus::Authorized { user_id } => {
                // Generate and return tokens
                let user = self.get_user(&user_id).await?;
                let tokens = self.token_service.create_auth_tokens(&user).await?;

                // Mark as consumed
                self.store.mark_consumed(device_code).await?;

                Ok(TokenResponse {
                    access_token: tokens.access_token,
                    refresh_token: tokens.refresh_token,
                    token_type: "Bearer".to_string(),
                    expires_in: tokens.expires_in,
                })
            }
            DeviceCodeStatus::Expired => {
                Err(PollError::Expired)
            }
        }
    }

    /// Authorize a device code (called by user's browser)
    pub async fn authorize(
        &self,
        user_code: &str,
        user_id: String,
        authorize: bool,
    ) -> Result<AuthorizationResult, Error> {
        let entry = self.store.get_by_user_code(user_code).await?;

        if entry.is_none() {
            return Err(Error::InvalidUserCode);
        }

        let mut entry = entry.unwrap();

        if entry.expires_at < now() {
            return Err(Error::DeviceCodeExpired);
        }

        entry.status = if authorize {
            DeviceCodeStatus::Authorized { user_id }
        } else {
            DeviceCodeStatus::Denied
        };

        self.store.update(entry.clone()).await?;

        Ok(AuthorizationResult {
            success: true,
            device_name: entry.device_info.name,
            scopes: entry.scopes,
        })
    }
}
```

### Activation Page

The device activation page is a simple web interface:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Activate Device - Icing</title>
</head>
<body>
  <div class="container">
    <h1>Activate Your Device</h1>

    <div id="code-entry">
      <p>Enter the code displayed on your device:</p>
      <input type="text" id="userCode"
             placeholder="ABCD-EFGH"
             maxlength="9"
             pattern="[A-Z0-9]{4}-[A-Z0-9]{4}">
      <button onclick="submitCode()">Continue</button>
    </div>

    <div id="device-info" style="display: none;">
      <p>Device: <span id="deviceName"></span></p>
      <p>Requested permissions:</p>
      <ul id="scopes"></ul>

      <button onclick="authorize(true)">Authorize</button>
      <button onclick="authorize(false)">Deny</button>
    </div>
  </div>

  <script>
    // Pre-fill code from URL if present
    const params = new URLSearchParams(window.location.search);
    const userCode = params.get('user_code');
    if (userCode) {
      document.getElementById('userCode').value = userCode;
    }

    async function submitCode() {
      const code = document.getElementById('userCode').value;
      const response = await fetch('/api/auth/device/info', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ user_code: code })
      });

      if (response.ok) {
        const data = await response.json();
        document.getElementById('deviceName').textContent = data.device_name;
        // ... display scopes
      }
    }
  </script>
</body>
</html>
```

## Security Considerations

### Magic Links

1. **Short expiration** (15 minutes maximum)
2. **Single use** tokens
3. **Rate limiting** per email and IP
4. **Secure token generation** (256-bit entropy)
5. **HTTPS only**
6. **No sensitive data** in tokens

### Anonymous Auth

1. **Rate limiting** to prevent abuse
2. **Data quotas** for anonymous users
3. **Clear upgrade path** to permanent accounts
4. **Session limits** per device
5. **Audit logging** of anonymous activities
6. **Data retention policies**

### Device Flow

1. **Short user codes** (easier to type, harder to guess)
2. **Rate limiting** on polling
3. **Expiration** of device codes
4. **User confirmation** required
5. **Scope restrictions** for device tokens
6. **Device identification**

## Error Codes

| Error | Description | HTTP Status |
|-------|-------------|-------------|
| `invalid_token` | Token is malformed or invalid | 400 |
| `token_expired` | Token has expired | 401 |
| `token_revoked` | Token has been revoked | 401 |
| `token_used` | Single-use token already consumed | 400 |
| `rate_limited` | Too many requests | 429 |
| `invalid_user_code` | User code not found | 404 |
| `device_code_expired` | Device code has expired | 400 |
| `authorization_pending` | User hasn't authorized yet | 400 |
| `access_denied` | User denied authorization | 400 |
| `too_many_sessions` | Anonymous session limit reached | 429 |

## Testing

### Test Coverage Requirements

| Test Type | Target | Files |
|-----------|--------|-------|
| Unit Tests | 90%+ | `crates/auth/src/**/*.test.rs` |
| Integration Tests | 100% flows | `crates/auth/tests/integration_*.rs` |
| Security Tests | All auth methods | `crates/auth/tests/security_*.rs` |

### Test Requirements

#### Magic Link Tests

| ID | Description | Priority |
|----|-------------|----------|
| ML-001 | Magic link request creates token | Required |
| ML-002 | Magic link token has correct expiration | Required |
| ML-003 | Magic link email sent successfully | Required |
| ML-004 | Magic link verification returns tokens | Required |
| ML-005 | Used magic link cannot be reused | Required |
| ML-006 | Expired magic link rejected | Required |
| ML-007 | Revoked magic link rejected | Required |
| ML-008 | Invalid magic link returns error | Required |
| ML-009 | Rate limiting enforced per email | Required |
| ML-010 | Rate limiting enforced per IP | Required |
| ML-011 | Same success response for existing/non-existing email | Required |
| ML-012 | Magic link contains sufficient entropy | Required |
| ML-013 | User metadata tracked correctly | Required |

#### Anonymous Auth Tests

| ID | Description | Priority |
|----|-------------|----------|
| ANON-001 | Anonymous session created successfully | Required |
| ANON-002 | Anonymous token has correct expiration | Required |
| ANON-003 | Device info stored with session | Required |
| ANON-004 | Session limit enforced per device | Required |
| ANON-005 | Anonymous token validates successfully | Required |
| ANON-006 | Expired anonymous session rejected | Required |
| ANON-007 | Anonymous user can access allowed resources | Required |
| ANON-008 | Anonymous user blocked from restricted resources | Required |
| ANON-009 | Rate limiting enforced for anonymous requests | Required |
| ANON-010 | Data migration on account linking | Required |
| ANON-011 | Preferences merged during linking | Required |
| ANON-012 | Anonymous session deleted after linking | Required |
| ANON-013 | Linking with magic link works | Required |
| ANON-014 | Linking with OIDC works | Required |
| ANON-015 | Linking with password works | Required |

#### Device Flow Tests

| ID | Description | Priority |
|----|-------------|----------|
| DEV-001 | Device code request creates codes | Required |
| DEV-002 | User code has correct format | Required |
| DEV-003 | Device code has correct expiration | Required |
| DEV-004 | Polling interval returned correctly | Required |
| DEV-005 | Poll returns pending while unauthorized | Required |
| DEV-006 | Poll returns tokens after authorization | Required |
| DEV-007 | Poll returns error when denied | Required |
| DEV-008 | Poll returns error when expired | Required |
| DEV-009 | User code verification works | Required |
| DEV-010 | Device info displayed correctly | Required |
| DEV-011 | Scopes displayed correctly | Required |
| DEV-012 | Rate limiting on device code requests | Required |
| DEV-013 | Rate limiting on polling | Required |
| DEV-014 | Invalid user code returns error | Required |
| DEV-015 | Invalid device code returns error | Required |
| DEV-016 | User code normalization works | Required |
| DEV-017 | Ambiguous characters excluded from user code | Required |

#### Data Migration Tests

| ID | Description | Priority |
|----|-------------|----------|
| MIG-001 | Anonymous data ownership transferred | Required |
| MIG-002 | Records migrated count accurate | Required |
| MIG-003 | Migration is atomic | Required |
| MIG-004 | Failed migration rolls back | Required |
| MIG-005 | Preferences merged correctly | Required |

#### Security Tests

| ID | Description | Priority |
|----|-------------|----------|
| SEC-001 | Magic link tokens not guessable | Required |
| SEC-002 | Device codes not guessable | Required |
| SEC-003 | User codes have sufficient entropy | Required |
| SEC-004 | HTTPS enforced for all endpoints | Required |
| SEC-005 | No PII in tokens | Required |
| SEC-006 | Audit events emitted for all auth actions | Required |
| SEC-007 | Token entropy meets minimum (128 bits) | Required |

### Test Vectors

```rust
/// Magic link test vectors
pub static MAGIC_LINK_TEST_VECTORS: &[MagicLinkTestCase] = &[
    MagicLinkTestCase {
        name: "valid_email",
        email: "user@example.com",
        redirect_url: Some("https://app.example.com/callback"),
        expected_success: true,
    },
    MagicLinkTestCase {
        name: "no_redirect_url",
        email: "user@example.com",
        redirect_url: None,
        expected_success: true,
    },
    MagicLinkTestCase {
        name: "invalid_email_format",
        email: "not-an-email",
        redirect_url: None,
        expected_success: false,
        expected_error: Some("invalid_email"),
    },
];

/// Device flow test vectors
pub static DEVICE_FLOW_TEST_VECTORS: &[DeviceFlowTestCase] = &[
    DeviceFlowTestCase {
        name: "complete_flow",
        steps: vec![
            DeviceFlowStep::RequestCode { client_id: "app1", scopes: vec!["openid"] },
            DeviceFlowStep::VerifyUserCode { authorize: true },
            DeviceFlowStep::PollForToken,
        ],
        expected_result: DeviceFlowResult::Success,
    },
    DeviceFlowTestCase {
        name: "user_denies",
        steps: vec![
            DeviceFlowStep::RequestCode { client_id: "app1", scopes: vec!["openid"] },
            DeviceFlowStep::VerifyUserCode { authorize: false },
            DeviceFlowStep::PollForToken,
        ],
        expected_result: DeviceFlowResult::Denied,
    },
    DeviceFlowTestCase {
        name: "code_expires",
        steps: vec![
            DeviceFlowStep::RequestCode { client_id: "app1", scopes: vec!["openid"] },
            DeviceFlowStep::WaitForExpiry,
            DeviceFlowStep::PollForToken,
        ],
        expected_result: DeviceFlowResult::Expired,
    },
];

/// User code generation test vectors
pub static USER_CODE_TEST_VECTORS: &[UserCodeTestCase] = &[
    UserCodeTestCase {
        name: "valid_format",
        input: "ABCD-EFGH",
        normalized: "ABCDEFGH",
        valid: true,
    },
    UserCodeTestCase {
        name: "lowercase_normalized",
        input: "abcd-efgh",
        normalized: "ABCDEFGH",
        valid: true,
    },
    UserCodeTestCase {
        name: "spaces_removed",
        input: "ABCD EFGH",
        normalized: "ABCDEFGH",
        valid: true,
    },
    UserCodeTestCase {
        name: "zero_converted_to_o",
        input: "AB0D-EFGH",
        normalized: "ABODEFGH",
        valid: true,
    },
    UserCodeTestCase {
        name: "one_converted_to_i",
        input: "AB1D-EFGH",
        normalized: "ABIDEFGH",
        valid: true,
    },
];
```

### Example Test Implementations

#### Unit Test: Magic Link Service

```rust
#[cfg(test)]
mod magic_link_tests {
    use super::*;

    /// Test: ML-001, ML-002 - Magic link creation
    #[tokio::test]
    async fn test_magic_link_creation() {
        let service = MagicLinkService::new(
            Arc::new(MockTokenStore::new()),
            Arc::new(MockEmailService::new()),
            MagicLinkConfig::default(),
            Arc::new(MockRateLimiter::new()),
        );

        let result = service.request_magic_link(
            "user@example.com".into(),
            Some("https://app.example.com/callback".into()),
            RequestContext::default(),
        ).await;

        assert!(result.is_ok());
        assert!(result.unwrap().success);
    }

    /// Test: ML-005 - Used magic link cannot be reused
    #[tokio::test]
    async fn test_magic_link_single_use() {
        let store = Arc::new(MockTokenStore::new());
        let service = MagicLinkService::new(
            store.clone(),
            Arc::new(MockEmailService::new()),
            MagicLinkConfig::default(),
            Arc::new(MockRateLimiter::new()),
        );

        // Create and verify magic link
        let result = service.request_magic_link(
            "user@example.com".into(),
            None,
            RequestContext::default(),
        ).await.unwrap();

        let token = store.last_token().unwrap();

        // First verification succeeds
        let verify1 = service.verify_magic_link(token.clone()).await;
        assert!(verify1.is_ok());

        // Second verification fails
        let verify2 = service.verify_magic_link(token).await;
        assert!(matches!(verify2, Err(Error::TokenAlreadyUsed)));
    }

    /// Test: ML-009 - Rate limiting per email
    #[tokio::test]
    async fn test_rate_limiting_per_email() {
        let rate_limiter = Arc::new(MockRateLimiter::with_limit(2));
        let service = MagicLinkService::new(
            Arc::new(MockTokenStore::new()),
            Arc::new(MockEmailService::new()),
            MagicLinkConfig::default(),
            rate_limiter.clone(),
        );

        // First two requests succeed
        for _ in 0..2 {
            let result = service.request_magic_link(
                "user@example.com".into(),
                None,
                RequestContext::default(),
            ).await;
            assert!(result.is_ok());
        }

        // Third request is rate limited
        let result = service.request_magic_link(
            "user@example.com".into(),
            None,
            RequestContext::default(),
        ).await;

        assert!(matches!(result, Err(Error::RateLimited)));
    }

    /// Test: ML-011 - Same response for existing and non-existing email
    #[tokio::test]
    async fn test_no_email_enumeration() {
        let service = MagicLinkService::new(
            Arc::new(MockTokenStore::new()),
            Arc::new(MockEmailService::new()),
            MagicLinkConfig::default(),
            Arc::new(MockRateLimiter::new()),
        );

        let existing = service.request_magic_link(
            "existing@example.com".into(),
            None,
            RequestContext::default(),
        ).await.unwrap();

        let non_existing = service.request_magic_link(
            "new@example.com".into(),
            None,
            RequestContext::default(),
        ).await.unwrap();

        assert_eq!(existing.success, non_existing.success);
        assert_eq!(existing.message, non_existing.message);
    }
}
```

#### Unit Test: Anonymous Auth Service

```rust
/// Test: ANON-001, ANON-002 - Anonymous session creation
#[tokio::test]
async fn test_anonymous_session_creation() {
    let service = AnonymousAuthService::new(
        Arc::new(MockTokenService::new()),
        Arc::new(MockStorage::new()),
        AnonymousAuthConfig::default(),
    );

    let result = service.create_session(DeviceInfo {
        platform: Some("ios".into()),
        device_id: Some("device123".into()),
        user_agent: Some("TestApp/1.0".into()),
    }).await;

    assert!(result.is_ok());
    let tokens = result.unwrap();
    assert!(tokens.anonymous_id.starts_with("anon_"));
    assert!(tokens.expires_at > now());
}

/// Test: ANON-004 - Session limit per device
#[tokio::test]
async fn test_anonymous_session_limit() {
    let service = AnonymousAuthService::new(
        Arc::new(MockTokenService::new()),
        Arc::new(MockStorage::new()),
        AnonymousAuthConfig {
            max_sessions_per_device: 2,
            ..Default::default()
        },
    );

    let device_info = DeviceInfo {
        platform: Some("ios".into()),
        device_id: Some("device123".into()),
        user_agent: None,
    };

    // Create two sessions
    for _ in 0..2 {
        let result = service.create_session(device_info.clone()).await;
        assert!(result.is_ok());
    }

    // Third session fails
    let result = service.create_session(device_info.clone()).await;
    assert!(matches!(result, Err(Error::TooManySessions)));
}

/// Test: ANON-010, ANON-11, ANON-12 - Data migration on linking
#[tokio::test]
async fn test_anonymous_data_migration() {
    let storage = Arc::new(MockStorage::with_data(vec![
        ("user_data", vec![
            Row { id: "1".into(), data: HashMap::from([
                ("owner_id".into(), Value::String("anon_abc123".into())),
                ("content".into(), Value::String("test data".into())),
            ])},
        ]),
    ]));

    let migration_service = DataMigrationService::new(storage.clone());

    let result = migration_service.migrate_anonymous_data(
        "anon_abc123",
        "user_xyz789",
    ).await;

    assert!(result.is_ok());
    let migration_result = result.unwrap();
    assert_eq!(migration_result.records_migrated, 1);

    // Verify ownership transferred
    let rows = storage.query("SELECT * FROM user_data WHERE owner_id = ?", &["user_xyz789"])
        .await
        .unwrap();
    assert_eq!(rows.len(), 1);
}
```

#### Integration Test: Device Flow

```rust
/// Test: DEV-001 through DEV-006 - Complete device flow
#[tokio::test]
async fn test_device_flow_complete() {
    let store = Arc::new(MockDeviceCodeStore::new());
    let service = DeviceFlowService::new(
        store.clone(),
        Arc::new(MockTokenService::new()),
        DeviceFlowConfig::default(),
    );

    // Step 1: Device requests code
    let code_response = service.initiate(
        "my_app".into(),
        vec!["openid".into(), "profile".into()],
        DeviceInfo {
            name: Some("Living Room TV".into()),
            ip: "192.168.1.100".parse().unwrap(),
            user_agent: Some("SmartTV/1.0".into()),
        },
    ).await.unwrap();

    assert!(!code_response.device_code.is_empty());
    assert!(!code_response.user_code.is_empty());
    assert!(code_response.user_code.contains('-'));
    assert_eq!(code_response.interval, 5);

    // Step 2: Device polls (should be pending)
    let poll1 = service.poll_token(&code_response.device_code).await;
    assert!(matches!(poll1, Err(PollError::AuthorizationPending)));

    // Step 3: User authorizes
    let auth_result = service.authorize(
        &code_response.user_code,
        "user_123".into(),
        true,
    ).await;
    assert!(auth_result.is_ok());
    assert_eq!(auth_result.unwrap().device_name, Some("Living Room TV".into()));

    // Step 4: Device polls again (should get tokens)
    let poll2 = service.poll_token(&code_response.device_code).await;
    assert!(poll2.is_ok());
}

/// Test: DEV-007 - User denies authorization
#[tokio::test]
async fn test_device_flow_denied() {
    let service = DeviceFlowService::new(
        Arc::new(MockDeviceCodeStore::new()),
        Arc::new(MockTokenService::new()),
        DeviceFlowConfig::default(),
    );

    let code_response = service.initiate(
        "my_app".into(),
        vec!["openid".into()],
        DeviceInfo::default(),
    ).await.unwrap();

    // User denies
    service.authorize(
        &code_response.user_code,
        "user_123".into(),
        false,
    ).await.unwrap();

    // Polling returns denied
    let poll = service.poll_token(&code_response.device_code).await;
    assert!(matches!(poll, Err(PollError::AccessDenied)));
}

/// Test: DEV-008 - Device code expiration
#[tokio::test]
async fn test_device_code_expiration() {
    let service = DeviceFlowService::new(
        Arc::new(MockDeviceCodeStore::new()),
        Arc::new(MockTokenService::new()),
        DeviceFlowConfig {
            device_code_expiry: Duration::from_millis(1),
            ..Default::default()
        },
    );

    let code_response = service.initiate(
        "my_app".into(),
        vec!["openid".into()],
        DeviceInfo::default(),
    ).await.unwrap();

    // Wait for expiration
    tokio::time::sleep(Duration::from_millis(10)).await;

    // Polling returns expired
    let poll = service.poll_token(&code_response.device_code).await;
    assert!(matches!(poll, Err(PollError::Expired)));
}
```

#### Unit Test: User Code Generation

```rust
/// Test: DEV-002, DEV-017 - User code format and character set
#[test]
fn test_user_code_generation() {
    // Generate multiple codes and verify format
    for _ in 0..100 {
        let code = generate_user_code();

        // Should be 9 characters: XXXX-XXXX
        assert_eq!(code.len(), 9);
        assert_eq!(code.chars().nth(4), Some('-'));

        // Should not contain ambiguous characters
        assert!(!code.contains('0'));
        assert!(!code.contains('O'));
        assert!(!code.contains('1'));
        assert!(!code.contains('I'));
        assert!(!code.contains('L'));

        // Should be uppercase
        assert!(code.chars().filter(|c| c.is_ascii_alphabetic()).all(|c| c.is_ascii_uppercase()));
    }
}

/// Test: DEV-016 - User code normalization
#[test]
fn test_user_code_normalization() {
    assert_eq!(normalize_user_code("abcd-efgh"), "ABCDEFGH");
    assert_eq!(normalize_user_code("ABCD EFGH"), "ABCDEFGH");
    assert_eq!(normalize_user_code("AB0D-EFGH"), "ABODEFGH");
    assert_eq!(normalize_user_code("AB1D-EFGH"), "ABIDEFGH");
    assert_eq!(normalize_user_code("  abcd-efgh  "), "ABCDEFGH");
}
```

### Mock Implementations

```rust
/// Mock token store for testing
pub struct MockTokenStore {
    tokens: Arc<Mutex<HashMap<String, MagicLinkToken>>>,
    last_token: Arc<Mutex<Option<String>>>,
}

impl MockTokenStore {
    pub fn new() -> Self {
        Self {
            tokens: Arc::new(Mutex::new(HashMap::new())),
            last_token: Arc::new(Mutex::new(None)),
        }
    }

    pub fn last_token(&self) -> Option<String> {
        self.last_token.lock().unwrap().clone()
    }
}

#[async_trait]
impl TokenStore for MockTokenStore {
    async fn store<T: Serialize>(
        &self,
        token: &str,
        data: T,
    ) -> Result<(), Error> {
        let magic_link: MagicLinkToken = serde_json::from_value(
            serde_json::to_value(data).unwrap()
        ).unwrap();

        self.tokens.lock().unwrap().insert(token.to_string(), magic_link);
        *self.last_token.lock().unwrap() = Some(token.to_string());
        Ok(())
    }

    async fn get<T: DeserializeOwned>(
        &self,
        token: &str,
    ) -> Result<Option<T>, Error> {
        let tokens = self.tokens.lock().unwrap();
        if let Some(data) = tokens.get(token) {
            Ok(Some(serde_json::from_value(
                serde_json::to_value(data).unwrap()
            ).unwrap()))
        } else {
            Ok(None)
        }
    }
}

/// Mock device code store for testing
pub struct MockDeviceCodeStore {
    codes: Arc<Mutex<HashMap<String, DeviceCode>>>,
    user_codes: Arc<Mutex<HashMap<String, String>>>, // user_code -> device_code
}

#[async_trait]
impl DeviceCodeStore for MockDeviceCodeStore {
    async fn store(&self, code: DeviceCode) -> Result<(), Error> {
        self.user_codes.lock().unwrap().insert(
            code.user_code.clone(),
            code.device_code.clone(),
        );
        self.codes.lock().unwrap().insert(code.device_code.clone(), code);
        Ok(())
    }

    async fn get(&self, device_code: &str) -> Result<Option<DeviceCode>, Error> {
        Ok(self.codes.lock().unwrap().get(device_code).cloned())
    }

    async fn get_by_user_code(&self, user_code: &str) -> Result<Option<DeviceCode>, Error> {
        let codes = self.codes.lock().unwrap();
        let user_codes = self.user_codes.lock().unwrap();

        if let Some(device_code) = user_codes.get(user_code) {
            Ok(codes.get(device_code).cloned())
        } else {
            Ok(None)
        }
    }

    async fn update(&self, code: DeviceCode) -> Result<(), Error> {
        self.codes.lock().unwrap().insert(code.device_code.clone(), code);
        Ok(())
    }

    async fn mark_consumed(&self, device_code: &str) -> Result<(), Error> {
        let mut codes = self.codes.lock().unwrap();
        if let Some(code) = codes.get_mut(device_code) {
            code.status = DeviceCodeStatus::Expired;
        }
        Ok(())
    }
}

/// Mock email service for testing
pub struct MockEmailService {
    sent_emails: Arc<Mutex<Vec<SentEmail>>>,
}

impl MockEmailService {
    pub fn new() -> Self {
        Self {
            sent_emails: Arc::new(Mutex::new(Vec::new())),
        }
    }

    pub fn get_sent_emails(&self) -> Vec<SentEmail> {
        self.sent_emails.lock().unwrap().clone()
    }
}

#[async_trait]
impl EmailService for MockEmailService {
    async fn send_magic_link(
        &self,
        to: &str,
        token: &str,
        template_data: MagicLinkTemplateData,
    ) -> Result<(), Error> {
        self.sent_emails.lock().unwrap().push(SentEmail {
            to: to.to_string(),
            subject: template_data.subject,
            magic_link: template_data.magic_link_url,
        });
        Ok(())
    }
}

pub struct SentEmail {
    pub to: String,
    pub subject: String,
    pub magic_link: String,
}
```

### Coverage Exclusions

- Email template rendering
- HTML sanitization
- Rate limiter implementation
- Audit logging
- Test data generators

## Related Specifications

- `auth.md` - Core authentication model
- `auth_providers_spec.md` - OIDC/JWT provider configuration
- `token_service.md` - Token lifecycle management
- `auth_providers.md` - Provider setup and configuration
- `testing_strategy.md` - Testing standards
