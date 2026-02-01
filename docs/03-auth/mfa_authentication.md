# Multi-Factor Authentication (MFA)

**Status:** Specified  
**Priority:** HIGH  
**Target:** v0.1 MVP  
**Dependencies:** Auth system

Multi-factor authentication adds an additional layer of security by requiring users to provide two or more verification factors to gain access. This specification covers TOTP (Time-based One-Time Password) and WebAuthn (FIDO2) authentication methods.

## Overview

MFA protects against password-based attacks by requiring a second factor that an attacker is unlikely to possess, even if they have the user's password.

### Supported Factors

| Factor Type | Description | Security Level | User Experience |
|-------------|-------------|----------------|-----------------|
| **TOTP** | Time-based codes from authenticator apps | High | Good (Google Authenticator, Authy, etc.) |
| **WebAuthn** | Hardware keys, biometrics | Very High | Excellent (Touch ID, Face ID, YubiKey) |
| **Backup Codes** | Single-use recovery codes | High | Emergency only |

### MFA Flows

```
Primary Auth (Password) → MFA Challenge → Access Granted
                                ↓
                    ┌───────────┼───────────┐
                    ↓           ↓           ↓
                  TOTP      WebAuthn    Backup Code
```

## Security Model

### Enrollment Requirements

- MFA enrollment requires verified primary authentication
- Users must verify the factor immediately after enrollment
- Grace period: 7 days to complete enrollment (configurable)
- Minimum factors required: 1 (configurable to 2 for high-security)

### Challenge Requirements

- MFA challenge required on every login (configurable)
- Remember device: 30 days max (configurable)
- New device/location always requires MFA
- Failed MFA attempts: max 3, then lockout for 15 minutes

### Recovery

- Backup codes generated at enrollment (10 codes)
- Single-use per code
- Must be stored securely (encrypted at rest)
- Admin can reset MFA with verified identity proof

## Configuration

### icing.toml

```toml
[auth.mfa]
enabled = true

# Factor configuration
[auth.mfa.factors]
totp = { enabled = true }
webauthn = { enabled = true }
backup_codes = { enabled = true, count = 10 }

# Enforcement
[auth.mfa.enforcement]
mode = "optional"  # or "required" for all, "conditional" for roles
grace_period_days = 7

# Challenge settings
[auth.mfa.challenge]
max_attempts = 3
lockout_minutes = 15
remember_device_days = 30

# Recovery
[auth.mfa.recovery]
backup_code_count = 10
code_length = 10  # alphanumeric
```

### Per-User Enforcement

```typescript
// Require MFA for specific users or roles
export default mutation({
  handler: async (ctx, args) => {
    await ctx.auth.mfa.requireForUser(args.userId);
    
    // Or require for role
    await ctx.auth.mfa.requireForRole('admin');
  }
});
```

## TOTP (Time-based One-Time Password)

### How TOTP Works

1. User scans QR code with authenticator app
2. App generates 6-digit codes based on shared secret + current time
3. Server validates code against same secret + time window
4. Codes rotate every 30 seconds

### Enrollment Flow

```typescript
// 1. Start enrollment
const { factorId, qrCode, secret, backupCodes } = 
  await client.auth.mfa.enroll({
    factorType: 'totp',
    friendlyName: 'My iPhone'  // For user identification
  });

// 2. Display QR code to user
// qrCode is a base64-encoded PNG

// 3. User enters code from authenticator app
const { verified } = await client.auth.mfa.verify({
  factorId,
  code: '123456'
});

// 4. Store backup codes securely!
// backupCodes: ['abcd-efgh-ijkl', 'mnop-qrst-uvwx', ...]
```

### QR Code Format

```
otpauth://totp/Icing:user@example.com?secret=JBSWY3DPEHPK3PXP&issuer=Icing&algorithm=SHA1&digits=6&period=30
```

Parameters:
- `secret`: Base32-encoded shared secret
- `issuer`: Application name
- `algorithm`: SHA1 (default), SHA256, or SHA512
- `digits`: 6 (default) or 8
- `period`: 30 seconds (default)

### Implementation

```rust
use otp::TOTP;

pub struct TOTPFactor {
    pub id: String,
    pub user_id: String,
    pub secret: Vec<u8>,  // Encrypted at rest
    pub algorithm: Algorithm,
    pub digits: u8,
    pub period: u32,
    pub verified: bool,
}

impl TOTPFactor {
    pub fn generate_code(&self, timestamp: u64) -> String {
        let totp = TOTP::new(
            self.algorithm,
            self.digits,
            1,  // skew
            self.period,
            &self.secret,
        );
        
        totp.generate(timestamp)
    }
    
    pub fn verify_code(&self, code: &str, timestamp: u64) -> bool {
        let totp = TOTP::new(
            self.algorithm,
            self.digits,
            1,  // Allow 1 step before/after for time drift
            self.period,
            &self.secret,
        );
        
        totp.check(code, timestamp)
    }
}
```

### Time Window Tolerance

| Scenario | Action |
|----------|--------|
| Current window (±30s) | ✅ Accept code |
| Previous window (30-60s ago) | ✅ Accept once (prevent drift issues) |
| Next window (future) | ❌ Reject (prevent replay) |
| Already used code | ❌ Reject (prevent replay) |

## WebAuthn (FIDO2)

### How WebAuthn Works

1. Browser prompts user to register authenticator (Touch ID, YubiKey, etc.)
2. Authenticator generates public/private key pair
3. Public key stored on server, private key never leaves authenticator
4. Future logins challenge authenticator to sign data with private key

### Registration Flow

```typescript
// 1. Start registration
const { options } = await client.auth.mfa.webauthn.startRegistration({
  factorType: 'webauthn',
  friendlyName: 'MacBook Touch ID'
});

// 2. Pass options to browser's WebAuthn API
const credential = await navigator.credentials.create({ 
  publicKey: options 
});

// 3. Send credential to server
const { verified } = await client.auth.mfa.webauthn.finishRegistration({
  factorId: options.factorId,
  credential
});
```

### Authentication Flow

```typescript
// 1. User enters password
await client.auth.signIn({ email, password });
// Returns: { requiresMFA: true, availableFactors: [...] }

// 2. Start WebAuthn challenge
const { options } = await client.auth.mfa.webauthn.startAuthentication({
  factorId: 'factor_123'
});

// 3. Browser prompts for biometrics/hardware key
const assertion = await navigator.credentials.get({ 
  publicKey: options 
});

// 4. Verify assertion
const { session } = await client.auth.mfa.webauthn.finishAuthentication({
  factorId: 'factor_123',
  assertion
});
```

### Server Implementation

```rust
use webauthn_rs::prelude::*;

pub struct WebAuthnService {
    webauthn: WebAuthn,
}

impl WebAuthnService {
    pub fn new(config: &WebAuthnConfig) -> Self {
        let rp_origin = Url::parse(&config.rp_origin).unwrap();
        
        let builder = WebAuthnBuilder::new(
            &config.rp_id,
            &rp_origin,
        ).unwrap();
        
        Self {
            webauthn: builder.build(),
        }
    }
    
    pub fn start_registration(
        &self,
        user: &User,
        factor_id: &str,
    ) -> Result<CreationChallengeResponse, WebAuthnError> {
        let exclude_credentials = vec![];  // Optionally exclude existing keys
        
        let (ccr, state) = self.webauthn.start_passkey_registration(
            Uuid::parse_str(&user.id)?,
            &user.email,
            &user.name,
            exclude_credentials,
        )?;
        
        // Store state temporarily (5 minutes)
        cache.set(format!("webauthn_reg:{}", factor_id), state, 300)?;
        
        Ok(ccr)
    }
    
    pub fn finish_registration(
        &self,
        factor_id: &str,
        credential: &RegisterPublicKeyCredential,
    ) -> Result<Passkey, WebAuthnError> {
        let state: PasskeyRegistration = cache
            .get(format!("webauthn_reg:{}", factor_id))?
            .ok_or(WebAuthnError::Expired)?;
        
        let passkey = self.webauthn.finish_passkey_registration(
            credential,
            &state,
        )?;
        
        Ok(passkey)
    }
}
```

## Backup Codes

### Generation

```rust
use rand::Rng;

fn generate_backup_codes(count: usize, length: usize) -> Vec<String> {
    let mut rng = rand::thread_rng();
    let chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";  // No confusing chars
    
    (0..count)
        .map(|_| {
            (0..length)
                .map(|_| chars.chars().nth(rng.gen_range(0..chars.len())).unwrap())
                .collect::<Vec<_>>()
                .chunks(4)
                .map(|c| c.iter().collect::<String>())
                .collect::<Vec<_>>()
                .join("-")
        })
        .collect()
}

// Example: ["ABCD-EFGH-IJKL", "MNOP-QRST-UVWX", ...]
```

### Usage

```typescript
// During MFA challenge
const { session } = await client.auth.mfa.challengeWithBackupCode({
  code: 'ABCD-EFGH-IJKL'
});

// Code is consumed after use
// User should regenerate if running low
```

### Storage

```rust
pub struct BackupCode {
    pub id: String,
    pub user_id: String,
    pub code_hash: String,  // bcrypt hash
    pub used_at: Option<DateTime<Utc>>,
    pub used: bool,
}
```

## Database Schema

```sql
-- MFA factors table
CREATE TABLE auth_mfa_factors (
    id TEXT PRIMARY KEY,
    user_id TEXT REFERENCES users(id) ON DELETE CASCADE,
    factor_type TEXT CHECK (factor_type IN ('totp', 'webauthn')),
    friendly_name TEXT,
    
    -- TOTP-specific
    secret_encrypted TEXT,  -- For TOTP
    algorithm TEXT DEFAULT 'SHA1',
    digits INTEGER DEFAULT 6,
    period INTEGER DEFAULT 30,
    
    -- WebAuthn-specific
    credential_id TEXT,  -- For WebAuthn
    public_key TEXT,
    counter INTEGER DEFAULT 0,
    aaguid TEXT,
    
    -- Common
    verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    verified_at TIMESTAMPTZ,
    last_used_at TIMESTAMPTZ,
    
    UNIQUE(user_id, credential_id)
);

CREATE INDEX idx_mfa_factors_user 
    ON auth_mfa_factors(user_id);
CREATE INDEX idx_mfa_factors_type 
    ON auth_mfa_factors(factor_type);

-- Backup codes
CREATE TABLE auth_mfa_backup_codes (
    id TEXT PRIMARY KEY,
    user_id TEXT REFERENCES users(id) ON DELETE CASCADE,
    code_hash TEXT NOT NULL,  -- bcrypt
    used BOOLEAN DEFAULT FALSE,
    used_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_backup_codes_user 
    ON auth_mfa_backup_codes(user_id, used);

-- MFA challenges (for tracking)
CREATE TABLE auth_mfa_challenges (
    id TEXT PRIMARY KEY,
    user_id TEXT REFERENCES users(id) ON DELETE CASCADE,
    factor_id TEXT REFERENCES auth_mfa_factors(id),
    challenge_type TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    expires_at TIMESTAMPTZ,
    verified_at TIMESTAMPTZ,
    verified BOOLEAN DEFAULT FALSE,
    ip_address INET,
    user_agent TEXT
);

CREATE INDEX idx_mfa_challenges_user 
    ON auth_mfa_challenges(user_id, created_at DESC);
```

## Client SDK API

### React Hook

```typescript
import { useMFA } from '@icing/react';

function MFASettings() {
  const {
    factors,
    enrollTOTP,
    enrollWebAuthn,
    verifyFactor,
    removeFactor,
    generateBackupCodes,
    loading,
    error
  } = useMFA();

  const handleEnrollTOTP = async () => {
    const { qrCode, secret } = await enrollTOTP({ 
      friendlyName: 'Authenticator App' 
    });
    // Display QR code to user
  };

  const handleEnrollWebAuthn = async () => {
    await enrollWebAuthn({ 
      friendlyName: 'MacBook Touch ID' 
    });
    // Browser will prompt for biometrics
  };

  return (
    <div>
      <h2>Two-Factor Authentication</h2>
      
      {factors.map(factor => (
        <div key={factor.id}>
          <span>{factor.friendlyName}</span>
          <span>{factor.type}</span>
          <button onClick={() => removeFactor(factor.id)}>
            Remove
          </button>
        </div>
      ))}
      
      <button onClick={handleEnrollTOTP}>
        Add Authenticator App
      </button>
      
      <button onClick={handleEnrollWebAuthn}>
        Add Security Key
      </button>
    </div>
  );
}
```

### During Login

```typescript
const handleLogin = async () => {
  const result = await client.auth.signIn({ email, password });
  
  if (result.requiresMFA) {
    // Show MFA challenge UI
    navigate('/mfa-challenge', { 
      state: { availableFactors: result.availableFactors } 
    });
  }
};

// MFA Challenge Page
function MFAChallenge() {
  const { availableFactors } = useLocation().state;
  const [selectedFactor, setSelectedFactor] = useState(availableFactors[0]);
  
  const handleSubmit = async (code: string) => {
    if (selectedFactor.type === 'totp') {
      const { session } = await client.auth.mfa.verifyTOTP({
        factorId: selectedFactor.id,
        code
      });
      // Authenticated!
    } else if (selectedFactor.type === 'webauthn') {
      // WebAuthn handles its own flow
      await client.auth.mfa.authenticateWebAuthn(selectedFactor.id);
    }
  };
  
  // ...
}
```

## Error Codes

| Code | Description |
|------|-------------|
| `mfa_required` | MFA is required but not enrolled |
| `mfa_already_enrolled` | Factor already exists |
| `mfa_invalid_code` | TOTP code is incorrect or expired |
| `mfa_max_attempts` | Too many failed attempts |
| `mfa_factor_not_found` | Factor ID doesn't exist |
| `mfa_backup_code_used` | Backup code already consumed |
| `webauthn_not_supported` | Browser doesn't support WebAuthn |
| `webauthn_cancelled` | User cancelled the prompt |

## Testing

### Test Mode

```toml
[auth.mfa.test_mode]
enabled = true
totp_code = "123456"  # Static code for testing
skip_webauthn = true  # Auto-succeed WebAuthn
```

### Test Cases

```typescript
describe('MFA', () => {
  test('enrolls TOTP factor', async () => {
    const { factorId, qrCode } = await auth.mfa.enrollTOTP();
    expect(qrCode).toBeDefined();
    
    // Verify with test code
    const { verified } = await auth.mfa.verify({
      factorId,
      code: '123456'  // Test mode
    });
    expect(verified).toBe(true);
  });
  
  test('requires MFA after enrollment', async () => {
    await auth.mfa.enrollTOTP();
    
    const result = await auth.signIn({ email, password });
    expect(result.requiresMFA).toBe(true);
  });
  
  test('locks out after max attempts', async () => {
    // Fail 3 times
    for (let i = 0; i < 3; i++) {
      await auth.mfa.verify({ factorId, code: '000000' });
    }
    
    // 4th attempt should be locked
    const result = await auth.mfa.verify({ factorId, code: '123456' });
    expect(result.error?.code).toBe('mfa_max_attempts');
  });
});
```

## Competitor Comparison

| Feature | Icing | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| TOTP | ✅ | ✅ | ✅ | ❌ |
| WebAuthn | ✅ | ✅ | ❌ | ✅ |
| Backup codes | ✅ | ✅ | ✅ | ❌ |
| SMS MFA | 📝 | ✅ | ✅ | ❌ |
| Force MFA by role | ✅ | ⚠️ | ⚠️ | ❌ |
| Grace period | ✅ | ❌ | ❌ | ❌ |

## Future Enhancements

- **SMS MFA** - Use phone as second factor
- **Push notifications** - One-tap approval
- **Email MFA** - Code via email
- **Location-based** - Require MFA from new locations
- **Risk-based** - Adaptive MFA based on login risk score
- **Hardware token support** - RSA SecurID, etc.
