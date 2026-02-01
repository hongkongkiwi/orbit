# Load Testing and Replay

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies load generation and traffic replay tooling.

## Goals

- Validate performance under load.
- Replay captured traffic for regression testing.

## Load Generator

- Supports query/mutation/action mixes.
- Configurable concurrency and duration.

## Traffic Replay

- Accepts a JSON trace of requests.
- Replays with original timing or scaled intervals.
