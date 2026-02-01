# Competitive Analysis & Comparisons

This directory contains comparison documents analyzing Orbit against other backend platforms. These documents are for **reference and market positioning purposes only**.

> **Important:** Orbit is an original, clean-room implementation. It does not use or depend on any source code from the platforms compared herein.

## Documents

| File | Purpose |
|------|---------|
| [feature_comparison.md](./feature_comparison.md) | Feature-by-feature comparison with Convex |
| [feature_coverage.md](./feature_coverage.md) | Coverage analysis of Convex architecture |
| [competitive_landscape.md](./competitive_landscape.md) | Broader competitive analysis vs Supabase, Firebase, Appwrite |
| [quick_reference.md](./quick_reference.md) | One-page quick reference comparison |

## Related Planning Documents

For parity tracking and implementation planning:

- [13-planning/feature_parity.md](../13-planning/feature_parity.md) - Orbit feature parity checklist
- [13-planning/parity_backlog.md](../13-planning/parity_backlog.md) - Parity backlog items
- [13-planning/parity_target_list.md](../13-planning/parity_target_list.md) - Feature adoption decisions

## Philosophy

Orbit is inspired by the *capabilities* of modern realtime backends but is implemented as original work:

- **Clean-room implementation** - No third-party source code is used
- **Rust-first design** - Built from the ground up in Rust
- **WebAssembly runtime** - Deterministic execution via Wasm
- **Multi-backend storage** - Postgres, SQLite, MySQL, Cloudflare D1 support
- **Open-source control plane** - Kubernetes-native, self-hostable
