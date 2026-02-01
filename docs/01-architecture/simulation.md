# Simulation and Scenario Runner

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies simulated clusters and scenario testing.

## Goals

- Test failover and replication behavior.
- Validate subscription correctness under load.

## Scenario Runner

- Defines a scenario as steps and assertions.
- Supports injecting failures (node crash, network partition).

## Cluster Simulation

- Simulates gateways, runtimes, and storage nodes.
- Allows deterministic replay of events.
