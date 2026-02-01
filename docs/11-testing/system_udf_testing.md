# System UDF Testing

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies testing for system-owned UDFs.

## Goals

- Validate control-plane workflows.
- Ensure system UDFs remain backward compatible.

## Harness

- Uses an admin-authenticated test context.
- Runs against a local control-plane emulator.

## Coverage

- Schema validation UDFs
- Index backfill UDFs
- Usage accounting UDFs
