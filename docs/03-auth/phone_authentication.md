# Phone Authentication (SMS/OTP)

**Status:** Specified  
**Priority:** HIGH  
**Target:** v0.1 MVP  
**Dependencies:** Auth system, SMS provider integration

Phone authentication enables users to sign in using SMS-based one-time passwords (OTP). This is critical for mobile applications and markets where email usage is low.

## Overview

Phone authentication uses SMS to deliver a time-limited verification code to the user's phone number. The user enters this code to authenticate.

### Supported Channels

| Channel | Description | Use Case |
|---------|-------------|----------|
| **SMS** | Standard text message delivery | Universal support |
| **WhatsApp** | WhatsApp Business API | Lower cost, higher engagement |

### Supported Providers

- **Twilio** (primary)
- **MessageBird**
- **AWS SNS**
- **Vonage (Nexmo)**

## Security Considerations

### Rate Limiting

| Limit | Default | Purpose |
|-------|---------|---------|
| Per number per minute | 1 | Prevent spam |
| Per number per hour | 3 | Prevent brute force |
| Per number per day | 10 | Prevent abuse |
| Per IP per hour | 10 | Prevent enumeration |

### Phone Number Validation

- Automatic formatting via [libphonenumber](https://github.com/google/libphonenumber)
- Country code detection
- Invalid number rejection before SMS send
- Disposable phone number detection (Twilio Lookup)

### OTP Security

- **Length:** 6 digits (configurable: 4-8)
- **Expiration:** 10 minutes (configurable: 5-30)
- **Format:** Numeric only (or alphanumeric for higher security)
- **Max attempts:** 3 attempts before requiring new code

## Configuration

### icing.toml

```toml
[auth.phone]
enabled = true

# Provider selection
provider = "twilio"  # or "messagebird", "aws_sns", "vonage"

# Twilio configuration
[auth.phone.twilio]
account_sid = "${TWILIO_ACCOUNT_SID}"
auth_token = "${TWILIO_AUTH_TOKEN}"
messaging_service_sid = "${TWILIO_MESSAGING_SERVICE_SID}"
# OR
from_number = "+1234567890"

# Rate limits
[auth.phone.rate_limits]
per_number_per_minute = 1
per_number_per_hour = 3
per_number_per_day = 10
per_ip_per_hour = 10

# OTP settings
[auth.phone.otp]
length = 6
expiration_minutes = 10
max_attempts = 3
format = "numeric"  # or "alphanumeric"

# WhatsApp (optional)
[auth.phone.whatsapp]
enabled = true
provider = "twilio"  # WhatsApp Business API via Twilio
```

### Environment Variables

```bash
# Required for Twilio
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_MESSAGING_SERVICE_SID=MGxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

## API Reference

### Client SDK

#### Request OTP

```typescript
// Request SMS OTP
const { success, error } = await client.auth.signInWithPhone({
  phoneNumber: "+1234567890",
  channel: "sms"  // or "whatsapp"
});

// With auto-formatting
const { success } = await client.auth.signInWithPhone({
  phoneNumber: "(234) 567-8900",  // Auto-formatted to +12345678900
  countryHint: "US"  // Optional: help with formatting
});
```

**Response:**
```typescript
{
  success: true,
  message: "OTP sent successfully",
  // Only in development:
  devCode: "123456"  // For testing without SMS
}
```

#### Verify OTP

```typescript
const { user, session, error } = await client.auth.verifyOTP({
  phoneNumber: "+1234567890",
  code: "123456"
});

if (user) {
  // Successfully authenticated
  console.log(user.id);
  console.log(user.phone);
}
```

#### Resend OTP

```typescript
const { success, error } = await client.auth.resendOTP({
  phoneNumber: "+1234567890",
  channel: "sms"
});
```

### React Hooks

```typescript
import { usePhoneAuth } from '@icing/react';

function PhoneAuthComponent() {
  const { 
    sendOTP, 
    verifyOTP, 
    resendOTP,
    loading, 
    error,
    cooldownSeconds 
  } = usePhoneAuth();

  const handleSubmit = async (phoneNumber: string) => {
    await sendOTP({ phoneNumber, channel: 'sms' });
  };

  const handleVerify = async (code: string) => {
    const { user } = await verifyOTP({ code });
    if (user) {
      // Authenticated!
    }
  };

  return (
    <div>
      {cooldownSeconds > 0 && (
        <p>Resend available in {cooldownSeconds}s</p>
      )}
      {/* UI components */}
    </div>
  );
}
```

## Database Schema

```sql
-- Phone authentication attempts
CREATE TABLE auth_phone_attempts (
    id TEXT PRIMARY KEY,
    phone_number TEXT NOT NULL,
    normalized_phone TEXT NOT NULL,  -- E.164 format
    country_code TEXT,
    channel TEXT CHECK (channel IN ('sms', 'whatsapp')),
    otp_hash TEXT NOT NULL,  -- bcrypt hashed
    expires_at TIMESTAMPTZ NOT NULL,
    attempts_count INTEGER DEFAULT 0,
    max_attempts INTEGER DEFAULT 3,
    verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    verified_at TIMESTAMPTZ,
    
    -- Rate limiting
    ip_address INET,
    user_agent TEXT
);

CREATE INDEX idx_phone_attempts_number 
    ON auth_phone_attempts(phone_number, created_at DESC);
CREATE INDEX idx_phone_attempts_expires 
    ON auth_phone_attempts(expires_at) 
    WHERE verified = FALSE;

-- Phone numbers linked to users
CREATE TABLE user_phone_numbers (
    id TEXT PRIMARY KEY,
    user_id TEXT REFERENCES users(id) ON DELETE CASCADE,
    phone_number TEXT NOT NULL,
    normalized_phone TEXT NOT NULL UNIQUE,
    is_primary BOOLEAN DEFAULT FALSE,
    is_verified BOOLEAN DEFAULT FALSE,
    verified_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    
    UNIQUE(user_id, phone_number)
);

CREATE INDEX idx_user_phones_user 
    ON user_phone_numbers(user_id);
CREATE INDEX idx_user_phones_number 
    ON user_phone_numbers(normalized_phone);
```

## Server-Side Implementation

### OTP Generation

```rust
use rand::Rng;

fn generate_otp(length: usize, format: OTPFormat) -> String {
    let mut rng = rand::thread_rng();
    
    match format {
        OTPFormat::Numeric => {
            (0..length)
                .map(|_| rng.gen_range(0..10).to_string())
                .collect()
        }
        OTPFormat::Alphanumeric => {
            let chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";  // No 0, O, 1, I
            (0..length)
                .map(|_| chars.chars().nth(rng.gen_range(0..chars.len())).unwrap())
                .collect::<String>()
        }
    }
}
```

### Rate Limiting Logic

```rust
async fn check_rate_limits(
    phone: &str,
    ip: &IpAddr,
    config: &PhoneAuthConfig
) -> Result<(), RateLimitError> {
    let now = Utc::now();
    
    // Check per-number limits
    let recent_attempts = db.query(
        "SELECT COUNT(*) FROM auth_phone_attempts 
         WHERE normalized_phone = $1 
         AND created_at > $2",
        &[&phone, &(now - Duration::minutes(1))]
    ).await?;
    
    if recent_attempts >= config.rate_limits.per_number_per_minute {
        return Err(RateLimitError::TooManyAttempts {
            retry_after: Duration::seconds(60),
        });
    }
    
    // Check per-IP limits
    let ip_attempts = db.query(
        "SELECT COUNT(*) FROM auth_phone_attempts 
         WHERE ip_address = $1 
         AND created_at > $2",
        &[&ip, &(now - Duration::hours(1))]
    ).await?;
    
    if ip_attempts >= config.rate_limits.per_ip_per_hour {
        return Err(RateLimitError::TooManyAttempts {
            retry_after: Duration::seconds(3600),
        });
    }
    
    Ok(())
}
```

### SMS Provider Interface

```rust
#[async_trait]
pub trait SMSProvider: Send + Sync {
    async fn send_sms(
        &self,
        to: &str,
        message: &str,
    ) -> Result<MessageId, SMSError>;
    
    async fn send_whatsapp(
        &self,
        to: &str,
        message: &str,
    ) -> Result<MessageId, SMSError>;
    
    async fn validate_number(
        &self,
        number: &str,
    ) -> Result<PhoneValidation, SMSError>;
}

// Twilio implementation
pub struct TwilioProvider {
    client: TwilioClient,
    messaging_service_sid: Option<String>,
    from_number: Option<String>,
}

#[async_trait]
impl SMSProvider for TwilioProvider {
    async fn send_sms(&self, to: &str, message: &str) -> Result<MessageId, SMSError> {
        let mut params = CreateMessageParams::new(to, message);
        
        if let Some(ref sid) = self.messaging_service_sid {
            params = params.with_messaging_service_sid(sid);
        } else if let Some(ref from) = self.from_number {
            params = params.with_from(from);
        }
        
        let message = self.client.messages().create(params).await?;
        Ok(message.sid.into())
    }
    
    // ...
}
```

## Testing

### Test Mode

In development, OTPs can be configured to not send actual SMS:

```toml
[auth.phone.test_mode]
enabled = true  # Set to false in production
default_code = "123456"  # All OTPs are this code
```

### Test Vectors

```typescript
// Test phone numbers (Twilio test credentials)
const TEST_NUMBERS = {
  valid: "+15005550006",
  invalid: "+15005550000",
  unavailable: "+15005550001",
};

// Test cases
describe('Phone Auth', () => {
  test('sends OTP to valid number', async () => {
    const result = await auth.signInWithPhone({ 
      phoneNumber: TEST_NUMBERS.valid 
    });
    expect(result.success).toBe(true);
  });
  
  test('rate limits after max attempts', async () => {
    // Attempt 4 times rapidly
    for (let i = 0; i < 4; i++) {
      await auth.signInWithPhone({ phoneNumber: TEST_NUMBERS.valid });
    }
    
    const result = await auth.signInWithPhone({ 
      phoneNumber: TEST_NUMBERS.valid 
    });
    expect(result.error?.code).toBe('rate_limited');
  });
  
  test('verifies correct OTP', async () => {
    await auth.signInWithPhone({ phoneNumber: TEST_NUMBERS.valid });
    
    const { user } = await auth.verifyOTP({
      phoneNumber: TEST_NUMBERS.valid,
      code: "123456"  // Test mode code
    });
    
    expect(user).toBeDefined();
  });
});
```

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `invalid_phone_number` | 400 | Phone number format is invalid |
| `unsupported_country` | 400 | SMS not supported in this country |
| `rate_limited` | 429 | Too many attempts, retry later |
| `sms_send_failed` | 500 | Provider failed to send SMS |
| `expired_code` | 400 | OTP has expired |
| `invalid_code` | 400 | OTP is incorrect |
| `max_attempts_exceeded` | 400 | Too many failed attempts |
| `whatsapp_not_enabled` | 400 | WhatsApp channel not configured |

## Cost Optimization

### WhatsApp vs SMS

| Channel | Cost (US) | Reliability | Notes |
|---------|-----------|-------------|-------|
| SMS | $0.0075 | 95% | Standard delivery |
| WhatsApp | $0.005 | 98% | Requires opt-in |

**Recommendation:** Use WhatsApp when available, fallback to SMS.

### Provider Selection

| Provider | Global Coverage | WhatsApp | Price |
|----------|----------------|----------|-------|
| Twilio | Excellent | Yes | Medium |
| MessageBird | Good | Yes | Low |
| AWS SNS | Good | No | Low |
| Vonage | Good | Yes | Medium |

## Migration from Firebase

```typescript
// Firebase
const confirmation = await signInWithPhoneNumber(auth, phoneNumber, appVerifier);
const result = await confirmation.confirm(code);

// Icing
await client.auth.signInWithPhone({ phoneNumber });
const { user } = await client.auth.verifyOTP({ phoneNumber, code });
```

## Future Enhancements

- **Silent push verification** (iOS/Android native)
- **Carrier verification** (skip SMS for trusted carriers)
- **Biometric binding** (link phone auth to device biometrics)
- **Fraud detection** (ML-based anomaly detection)

## Competitor Comparison

| Feature | Icing | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| SMS OTP | ✅ | ✅ | ✅ | ✅ |
| WhatsApp | ✅ | ❌ | ❌ | ❌ |
| Auto-format | ✅ | ✅ | ✅ | ✅ |
| Rate limiting | ✅ Configurable | ✅ Fixed | ✅ Fixed | ✅ Fixed |
| Test mode | ✅ | ✅ | ✅ | ✅ |
| Provider choice | ✅ Multiple | ✅ Twilio | Google-only | ✅ Multiple |
