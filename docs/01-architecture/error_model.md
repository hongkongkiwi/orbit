# Error Model

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** None (foundational)

This document specifies the **canonical error model** used across the runtime,
sync protocol, client SDKs, and developer tooling. This is the single source of
truth for all error handling in the Icing system.

## Goals

- Consistent error shape across queries, mutations, actions, and subscriptions.
- Clear separation of user errors vs internal errors.
- Safe redaction of sensitive details in production.

## Error Codes

The system uses a small, stable set of codes:

- `validation`: input validation failed.
- `not_found`: requested resource does not exist.
- `auth`: authentication or authorization failure.
- `conflict`: write conflict or constraint violation.
- `internal`: unexpected server failure (redacted in production).
- `rate_limit`: request throttled due to rate limiting.
- `quota_exceeded`: plan quota exceeded.
- `timeout`: request exceeded time limit.
- `unavailable`: temporary service unavailability.

## Error Payload

All errors are represented as:

```text
{
  "code": "validation" | "not_found" | "auth" | "conflict" | "internal" | "rate_limit" | "quota_exceeded" | "timeout" | "unavailable",
  "message": "human readable summary",
  "data": optional object,
  "retryable": optional boolean,
  "request_id": optional string
}
```

Notes:

- `data` is reserved for structured error details.
- `retryable` is a hint; callers may ignore it.
- `request_id` can be used to correlate logs and traces.

## Validation Errors

Validation errors may include field-level information:

```text
{
  "code": "validation",
  "message": "invalid arguments",
  "data": {
    "fields": [
      { "path": "name", "message": "required" },
      { "path": "limit", "message": "must be <= 100" }
    ]
  }
}
```

## Conflict Errors

Write conflicts return `conflict`:

```text
{
  "code": "conflict",
  "message": "write conflict",
  "data": { "reason": "serialization_failure" }
}
```

## Redaction Rules

- Internal errors are redacted in production.
- The redacted `message` should be a generic string such as
  "internal error" with a `request_id` for debugging.
- In development, full error messages may be returned.

Example (planned):

```text
// production
{ "code": "internal", "message": "internal error", "request_id": "req_1" }

// development
{ "code": "internal", "message": "null pointer", "request_id": "req_1" }
```

## Where Errors Appear

- **Queries**: returned via `query_failed` modifications.
- **Mutations/Actions**: returned in response objects with the request id.
- **Client SDK**: surfaced as typed exceptions or error objects.

## Retry Semantics

- `rate_limit`, `timeout`, and `unavailable` are generally retryable.
- `quota_exceeded` is not retryable until limits reset.
- `validation`, `auth`, and `conflict` are not retryable by default.

## AI-Specific Notes

- Embedding/inference APIs may return `rate_limit` or `quota_exceeded`.
- Long-running inference can return `timeout` and should be retried with backoff.

## Manifest Validation Errors

Manifest validation failures return `validation` with structured data:

```text
{
  "code": "validation",
  "message": "invalid manifest",
  "data": {
    "file": "functions.json",
    "errors": [
      { "path": "functions[0].path", "message": "unknown function path" }
    ]
  }
}
```

## Mapping to Rust Error Types

The Rust SDK should map these codes to structured enums:

```text
Validation(String)
NotFound
Auth(String)
Conflict
Internal
```

## Logging

- Errors are logged with request id and function path.
- Structured error logs avoid leaking secrets in production.

## Related Specifications

- `runtime.md` - Error semantics in runtime
- `runtime_abi.md` - Error serialization over ABI
- `sync_protocol.md` - Error delivery in sync protocol
- `api.md` - Error types in SDK
- `transaction_semantics.md` - Transaction-specific errors
- `gateway.md` - Error mapping in gateway
