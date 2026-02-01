# UDF Metrics

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies per-function metrics for UDFs.

## Metrics

- Invocation count
- Error rate
- Latency percentiles
- CPU time

## Cardinality

- Function path labels are capped by top N.
- Overflow functions are grouped as `other`.
