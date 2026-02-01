# Secret Envelopes and KMS

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies secret encryption envelopes and KMS integration.

## Envelope Format

- Secrets are encrypted with a data key (AES-GCM).
- The data key is encrypted by a KMS master key.
- Envelope contains: `ciphertext`, `encrypted_key`, `nonce`, `key_id`.

## KMS Integration

- Support AWS KMS and GCP KMS.
- Rotate master keys quarterly.
- Decrypt requires control-plane permissions.
