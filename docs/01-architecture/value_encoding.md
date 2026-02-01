# Value Encoding and IDs

**Status:** Specified
**Priority:** High
**Dependencies:** See document content

This document specifies value encoding for cross-language stability and
storage efficiency.

**Schema:** [value_encoding_schema.json](../12-reference/schemas/value_encoding_schema.json)  
**Example:** [value_encoding_example.json](../12-reference/schemas/value_encoding_example.json)

## Goals

- Preserve type fidelity across JS/TS and Rust.
- Provide deterministic encoding for hashing and caching.
- Allow efficient packed storage formats.

## Canonical Value Types

- `null`, `bool`
- `int64` (signed 64-bit)
- `float64`
- `string`
- `bytes` (base64)
- `timestamp` (RFC 3339)
- `array`
- `object`
- `id` (typed record id)

## JSON Encoding

Values are encoded as JSON with tagged objects for non-JSON primitives:

```text
{ "$type": "bytes", "value": "base64..." }
{ "$type": "int64", "value": "9223372036854775807" }
{ "$type": "timestamp", "value": "2026-01-01T00:00:00Z" }
{ "$type": "id", "table": "projects", "value": "p_abc123" }
```

## ID Encoding

- IDs are opaque strings stable across languages.
- Default format: `p_<base64url>` with table prefix.
- IDs are validated against table names at runtime.

## Packed Encoding (for storage)

Packed values use a binary format:

- 1-byte type tag
- Varint lengths for strings/bytes
- Little-endian for numeric types

This encoding is for internal storage and indexes; JSON remains the wire format.
