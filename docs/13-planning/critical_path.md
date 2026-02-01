# Critical Path Summary

**Status:** Specified
**Priority:** Low
**Dependencies:** See document content

This document lists the current critical-path items from
[spec_checklists.md](spec_checklists.md).

- Implement JSON tagged encoding for bytes/int64/timestamp (`value_encoding.md`) — owner: db
- Validate IDs against table names — owner: db
- Add value encoding conformance tests — owner: db
- Issue/refresh/revoke admin tokens — owner: control-plane
- Node registration + heartbeat — owner: control-plane
- Leader election for migrations/index builds — owner: control-plane
- Internal event queue for invalidations — owner: realtime
- JS SDK packaging + release automation — owner: sdk
- SDK versioning policy enforcement — owner: sdk
