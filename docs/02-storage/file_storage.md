# File Storage

**Status:** Partially Specified
**Priority:** Critical
**Dependencies:** See document content

This document specifies file storage APIs for user content.

## Goals

- Store binary files and metadata.
- Provide signed URLs for client access.
- Keep storage access controlled by backend functions.

## Storage IDs

- Files are referenced by opaque `StorageId` strings.
- IDs are stable and can be stored in tables.

## API (Specified)
Backend functions can:

- `store(content_type, bytes) -> StorageId`
- `get(storage_id) -> { content_type, data }`
- `get_metadata(storage_id) -> { size, content_type, created_at }`
- `delete(storage_id)`
- `generate_url(storage_id, options) -> signed url`
- `generate_upload_url(options) -> { upload_url, upload_id }`
- `finalize_upload(upload_id, metadata) -> StorageId`
- `abort_upload(upload_id)` (optional)

Metadata shape (planned):

```text
{
  storage_id: "s_...",
  size: 12345,
  content_type: "image/png",
  etag: "sha256:...",
  created_at: "...",
  owner_id: optional string,
  acl: "private" | "public",
  retention: "temporary" | "permanent"
}
```

### URL Options (Specified)
Signed URLs support:

- `expires_in`: TTL in seconds
- `method`: `GET` | `PUT`
- `content_type`: optional content type lock
- `content_length`: optional size limit
- `content_md5`: optional integrity check
- `cache_control`: optional cache header override
- `content_disposition`: optional download filename
- `acl`: `private` | `public` (optional; defaults to private)
- `metadata`: optional key/value tags to store with the object

Signature format (planned):

```
url?expires=<ts>&method=GET&signature=<hmac>
```

The signature covers method, path, query params, and expiry.

The server may include an `etag` and `cache_control` header in the URL metadata
response so clients can set proper caching semantics after upload.

Checksum verification (planned):

- If `content_md5` or `etag` is provided, the server verifies integrity.
- Mismatches return `validation` during finalize.

### ACLs (Specified)
- Objects are private by default.
- Signed URLs grant time-limited access for a single object.
- `acl: public` allows unauthenticated GET access via a stable public URL.
- Public access is gated by an allowlist per deployment (e.g. specific buckets
  or prefixes).
- Metadata can include `owner_id` and `visibility` fields for application
  policies; storage itself does not enforce row-level policies beyond ACL.

Public URL format (planned):

- `https://<deployment>/storage/public/<storage_id>`
- Public URLs are cacheable; invalidation is asynchronous after deletes.

### Retention (Specified)
- Retention policies can delete unreferenced objects after a grace period.
- Optional lifecycle rules for archiving or cold storage.
- Retention classes:
  - `temporary`: eligible for GC as soon as unreferenced.
  - `permanent`: only deleted on explicit `delete`.

Unreferenced objects can be detected by scanning tables for `StorageId` values
and running periodic GC. Advanced deployments may maintain a reference table
to avoid full scans.

### CDN Semantics (Specified)
- Signed URLs may be served via CDN.
- Cache headers can be set per URL (default: `Cache-Control: private, max-age=0`).
- Public objects may include immutable caching (e.g. `max-age=31536000`) if
  content-addressed.
- Deletions invalidate CDN cache asynchronously; clients should handle stale
  reads until invalidation propagates.

### Upload Flow (Specified)
1. Backend generates an upload URL and `upload_id`.
2. Client uploads bytes to the URL.
3. Backend finalizes the upload and receives a `StorageId`.

Finalize request (planned):

```text
finalize_upload(upload_id, {
  content_type: "image/png",
  content_length: 12345,
  etag: "sha256:...",
  acl: "private",
  retention: "permanent"
})
```

Finalize errors:

- `validation` if metadata mismatches the uploaded object.
- `not_found` if `upload_id` is unknown or expired.
- `conflict` if the upload was aborted.

### Provider Abstraction (Specified)
- S3-compatible storage for production.
- Local filesystem for development.

Listing (planned):

- Listing by prefix is not supported in v1.
- Applications should store `StorageId` references in tables.

S3 requirements (planned):

- Support presigned URLs with `PUT`.
- Server-side encryption enabled (SSE-S3 or SSE-KMS).

### Retention and GC (Specified)
- Periodic scan for unreferenced `StorageId` values in tables.
- Orphaned objects are deleted after a retention window.

GC cadence (planned):

- Run daily for standard tiers.
- Run hourly for high-churn deployments.

Reference table option (planned):

- Maintain a `storage_refs` table to avoid full scans.
- Tradeoff: extra write overhead on every insert/update/delete.

### Upload Finalization (Specified)
- Uploads are staged until finalized by the backend.
- Finalization attaches metadata and makes the object readable.
- If finalization is not called within a timeout window, the upload is discarded.
- Finalization is idempotent; repeated calls return the same `StorageId`.
- Abort deletes the staged upload and invalidates the `upload_id`.

Metadata updates (planned):

- Metadata is immutable after finalize in v1.
- To change metadata, clients must re-upload and update references.

Example finalize response (planned):

```text
{
  "storage_id": "s_123",
  "content_type": "image/png",
  "size": 12345,
  "etag": "sha256:..."
}
```

### Multi-Region Replication (Specified)
- Objects are replicated asynchronously to read regions.
- Signed URLs include a region hint for nearest access when available.
- Metadata is replicated ahead of large object bytes when possible.
- In failover, reads may fall back to the primary region until replication catches up.

Delete propagation (planned):

- Deletes are replicated asynchronously to all regions.
- Public URLs may serve stale content until invalidation completes.

## Access Control

- Only backend functions can generate signed URLs.
- Client access is via signed URLs with expiry.
- Storage is scoped to a deployment.

## Limits (Specified)
- Max file size per upload.
- Max total storage per deployment.
- URL TTL and download limits.

Download limits (planned):

- Signed URLs have a max TTL (e.g. 24h).
- Public URLs may be cached up to a max TTL.
- Downloads may be throttled per IP and per deployment.

Storage export/import: [storage_exports.md](storage_exports.md).
