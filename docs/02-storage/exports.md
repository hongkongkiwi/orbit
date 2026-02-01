# Storage Export and Import

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies exporting and importing object storage.

## Export

- Exports are packaged as zip bundles.
- Bundle contains object bytes and metadata JSON.
- Manifest lists all objects and checksums.

## Import

- Imports validate checksums before ingesting.
- Existing objects are overwritten only with explicit flags.

## Security

- Export bundles are encrypted at rest.
- Signed URLs are used for delivery.
