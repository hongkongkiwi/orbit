# Architecture

Core system design, runtime implementation, and component specifications.

## Core Runtime

| File | Purpose |
|------|---------|
| [runtime.md](./runtime.md) | JavaScript/TypeScript UDF execution environment |
| [runtime_abi.md](./runtime_abi.md) | Application Binary Interface for UDFs |
| [js_runtime_spec.md](./js_runtime_spec.md) | JavaScript runtime specification |
| [determinism.md](./determinism.md) | Deterministic execution guarantees |

## Query System

| File | Purpose |
|------|---------|
| [query_planner.md](./query_planner.md) | Query optimization and planning |
| [shape_inference.md](./shape_inference.md) | Type inference for query results |

## Components

| File | Purpose |
|------|---------|
| [component_system_spec.md](./component_system_spec.md) | Component system architecture |
| [components.md](./components.md) | Component usage guide |
| [versioning.md](./versioning.md) | Schema and API versioning |

## Infrastructure

| File | Purpose |
|------|---------|
| [gateway.md](./gateway.md) | API gateway and routing |
| [connection_lifecycle.md](./connection_lifecycle.md) | Connection management |
| [control_plane.md](./control_plane.md) | Control plane operations |
| [event_bus.md](./event_bus.md) | Internal event system |
| [node_executor.md](./node_executor.md) | Node.js execution environment |

## Data Encoding

| File | Purpose |
|------|---------|
| [value_encoding.md](./value_encoding.md) | Data serialization format |
| [simulation.md](./simulation.md) | Simulation and testing utilities |

## UDF System

| File | Purpose |
|------|---------|
| [js_ts_udfs.md](./js_ts_udfs.md) | JavaScript/TypeScript UDFs |
| [system_udfs.md](./system_udfs.md) | System-defined UDFs |
| [udf_toolchain.md](./udf_toolchain.md) | UDF build and deployment |
