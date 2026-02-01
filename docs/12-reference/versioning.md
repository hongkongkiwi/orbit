# Versioning Specification

**Status:** Ready for Implementation
**Priority:** Critical
**Dependencies:** All subsystems

This document defines the versioning strategy for the Icing system, ensuring compatibility and smooth upgrades across all components.

## Version Types Overview

| Version Type | Scope | Format | Example |
|--------------|-------|--------|---------|
| **Protocol Version** | Sync protocol compatibility | `u16` | `1` |
| **ABI Version** | Wasm host/guest interface | `major.minor` | `1.0` |
| **Module Version** | User code deployment | `git-sha` or `semver` | `abc123d` |
| **Schema Version** | Database schema | `u32` | `42` |
| **Component Version** | Individual component | `semver` | `2.1.0` |

## Protocol Version (Sync Protocol)

Used in WebSocket sync protocol between client and server.

```rust
pub const CURRENT_PROTOCOL_VERSION: u16 = 1;
```

### Negotiation
```text
Client -> Server:
{ "type": "connect", "protocol_version": 1, ... }

Server -> Client:
{ "type": "server_info", "protocol_version": 1, ... }
```

### Compatibility Rules
- **Major changes**: Increment version, incompatible
- **Minor changes**: Same version, forward compatible
- Server rejects incompatible versions with `unavailable` error

### Version History
| Version | Changes | Status |
|---------|---------|--------|
| 1 | Initial protocol | Current |

## ABI Version (Wasm Interface)

Defines compatibility between host runtime and guest Wasm modules.

```rust
pub struct AbiVersion {
    pub major: u16,
    pub minor: u16,
}

pub const CURRENT_ABI_VERSION: AbiVersion = AbiVersion { major: 1, minor: 0 };
```

### Version Semantics
- **Major**: Breaking changes to host function signatures
- **Minor**: Additive changes (new functions, new fields)

### Module Declaration
```json
{
  "functions": [...],
  "abi_version": "1.0",
  "module_version": "abc123d"
}
```

### Compatibility Matrix
| Host \ Guest | 1.0 | 1.1 | 2.0 |
|--------------|-----|-----|-----|
| 1.0 | ✅ | ✅ (ignores new) | ❌ |
| 1.1 | ✅ | ✅ | ❌ |
| 2.0 | ✅ (back compat) | ✅ (back compat) | ✅ |

## Module Version (Deployment)

Unique identifier for a deployed set of functions.

```rust
pub type ModuleVersion = String;  // Git SHA or UUID
```

### Usage
- Cache invalidation on changes
- Client cache drops when module_version changes
- Rollback target identification

### Generation
```rust
pub fn generate_module_version() -> ModuleVersion {
    // Option 1: Git commit SHA
    env!("VERGEN_GIT_SHA").to_string()

    // Option 2: Content hash
    sha256::digest(functions_json_content())[..16].to_string()
}
```

## Schema Version (Database)

Tracks database schema evolution.

```rust
pub type SchemaVersion = u32;
```

### Management
- Increment on every schema change
- Stored in database: `SELECT version FROM schema_migrations`
- Migrations run sequentially from current to target

### Schema Registry
```rust
pub struct SchemaRegistry {
    pub current_version: SchemaVersion,
    pub migrations: Vec<Migration>,
}

pub struct Migration {
    pub from: SchemaVersion,
    pub to: SchemaVersion,
    pub up: String,   // SQL to apply
    pub down: String, // SQL to rollback
}
```

## Component Version

Individual component releases following semantic versioning.

```rust
pub struct ComponentVersion {
    pub major: u32,
    pub minor: u32,
    pub patch: u32,
    pub pre_release: Option<String>,
}
```

### Semver Rules
- **Major**: Breaking API changes
- **Minor**: New features, backward compatible
- **Patch**: Bug fixes, backward compatible

### Dependency Resolution
```rust
pub struct Dependency {
    pub name: String,
    pub version_requirement: VersionReq,  // e.g., "^1.2.0"
}
```

## Version Negotiation Flow

### Client Connection
```
1. Client sends: protocol_version, max_observed_schema_version
2. Server responds: server_info with all version info
3. If protocol_version mismatch: connection closed
4. If schema_version mismatch: client drops cache
5. If module_version mismatch: client resubscribes
```

### Wasm Module Loading
```
1. Host reads abi_version from functions.json
2. Host checks if abi_version is supported
3. If unsupported: deployment rejected
4. If supported: module loaded with version adapter if needed
```

## Breaking Change Policy

### What Constitutes Breaking

**Protocol (Major Bump)**
- Removed message types
- Changed required fields
- Altered state machine behavior

**ABI (Major Bump)**
- Removed host functions
- Changed function signatures
- Changed memory layout requirements

**Schema (Always Migration)**
- Column type changes
- Table renames
- Index changes

**API (Major Bump)**
- Removed functions
- Changed parameter types
- Changed return types

### Deprecation Process
1. Mark as deprecated in current version
2. Maintain backward compatibility for 2 versions
3. Remove in next major version
4. Document migration path

## Version Storage and Retrieval

### Server Info Response
```json
{
  "type": "server_info",
  "deployment_id": "dep_123",
  "protocol_version": 1,
  "module_version": "abc123d",
  "schema_version": 42,
  "instance_id": "node-7",
  "server_time": 1234567890
}
```

### Deployment Metadata
```rust
pub struct DeploymentMetadata {
    pub deployment_id: String,
    pub protocol_version: u16,
    pub abi_version: AbiVersion,
    pub module_version: ModuleVersion,
    pub schema_version: SchemaVersion,
    pub deployed_at: Timestamp,
    pub previous_version: Option<ModuleVersion>,
}
```

## Compatibility Testing

### Version Matrix Testing
```rust
#[test]
fn test_abi_compatibility() {
    // Test all supported version combinations
    for host_version in SUPPORTED_ABI_VERSIONS {
        for guest_version in TEST_GUEST_VERSIONS {
            assert!(check_compatibility(host_version, guest_version));
        }
    }
}
```

### Forward Compatibility
- Guests must ignore unknown fields
- Hosts must provide defaults for missing fields
- New enum variants must have fallback handling

## Related Specifications

- `sync_protocol.md` - Protocol version negotiation
- `runtime_abi.md` - ABI version and compatibility
- `schema_migrations.md` - Schema version management
- `components.md` - Component versioning
- `deployments.md` - Deployment versioning

---

**Note**: This document is the single source of truth for versioning. All version numbers must be documented here when changed.
