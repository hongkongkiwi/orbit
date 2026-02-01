# Frontend (Admin Dashboard)

This directory contains documentation for the Orbit Admin Dashboard - a web-based interface for managing and monitoring Orbit backend instances.

## Overview

The admin dashboard provides a visual interface for:

- Managing projects and environments
- Viewing and editing data
- Monitoring real-time metrics and logs
- Configuring authentication and security settings
- Managing background jobs and scheduled tasks
- Inspecting API usage and performance

## Technology Stack

| Component | Technology | Version |
|-----------|------------|---------|
| Framework | Leptos | 0.8 |
| Language | Rust | latest stable |
| Styling | Tailwind CSS | 3.x |
| Build | Trunk | latest |

## Project Structure

The frontend code lives in the `frontend/` directory at the repository root:

```
frontend/
├── Cargo.toml          # Rust dependencies
├── Trunk.toml          # Trunk build configuration
├── index.html          # HTML entry point
├── src/
│   ├── main.rs         # Application entry
│   ├── app.rs          # Root app component
│   ├── components/     # Reusable UI components
│   ├── pages/          # Page-level components
│   ├── stores/         # State management
│   └── api/            # Backend API client
└── style/              # CSS/Tailwind styles
```

## Development

### Prerequisites

- Rust toolchain (latest stable)
- Trunk: `cargo install trunk`
- Tailwind CSS CLI

### Local Development

```bash
cd frontend/
trunk serve
```

The development server will start at `http://localhost:8080`.

### Building for Production

```bash
cd frontend/
trunk build --release
```

## Documentation

### Core Specifications

| Document | Description |
|----------|-------------|
| [features.md](./features.md) | **Comprehensive feature specification** - complete feature list based on competitor analysis |
| [ui-components.md](./ui-components.md) | UI component specifications and design system |
| [ABSTRACT_DATA_VISION.md](./ABSTRACT_DATA_VISION.md) | SQL-free data access vision and design principles |

### Phase Specifications

| Document | Description |
|----------|-------------|
| [phases/phase-1-mvp.md](./phases/phase-1-mvp.md) | **Phase 1: MVP** - Core data management with error handling & accessibility |
| [phases/phase-2-operations.md](./phases/phase-2-operations.md) | **Phase 2: Operations** - Schema designer, functions, observability |

### Detailed Specifications

| Document | Description |
|----------|-------------|
| [API_SPECIFICATIONS.md](./API_SPECIFICATIONS.md) | Complete API request/response specifications |
| [STATE_MANAGEMENT.md](./STATE_MANAGEMENT.md) | State management patterns with Leptos signals |
| [ROUTING_SPECIFICATION.md](./ROUTING_SPECIFICATION.md) | Route definitions and navigation |
| [SECURITY_SPECIFICATION.md](./SECURITY_SPECIFICATION.md) | Security requirements and guidelines |
| [TESTING_STRATEGY.md](./TESTING_STRATEGY.md) | Testing approach and patterns |
| [DATA_TYPES.md](./DATA_TYPES.md) | Data type display, editing, and validation |
| [FORMS_SPECIFICATION.md](./FORMS_SPECIFICATION.md) | Form system specifications |
| [ERROR_HANDLING_SPEC.md](./ERROR_HANDLING_SPEC.md) | Error handling, retry logic, offline queue |
| [ACCESSIBILITY_SPEC.md](./ACCESSIBILITY_SPEC.md) | WCAG 2.1 AA compliance specifications |
| [BULK_OPERATIONS_SPEC.md](./BULK_OPERATIONS_SPEC.md) | Bulk selection, actions, progress tracking |
| [MOBILE_UX_SPEC.md](./MOBILE_UX_SPEC.md) | Mobile responsive design and touch gestures |
| [FEATURE_ADDITIONS.md](./FEATURE_ADDITIONS.md) | Convex-inspired features (health insights, cache analytics) |
| [WEB_UI_GAP_ANALYSIS.md](./WEB_UI_GAP_ANALYSIS.md) | Gap analysis - issues and recommendations |
| [REVIEW_FINDINGS_SUMMARY.md](./REVIEW_FINDINGS_SUMMARY.md) | Summary of review findings |

### Planning & Review

| Document | Description |
|----------|-------------|
| [COMPREHENSIVE_REVIEW.md](./COMPREHENSIVE_REVIEW.md) | **Complete documentation review** with findings |
| [IMPLEMENTATION_ROADMAP.md](./IMPLEMENTATION_ROADMAP.md) | Prioritized implementation plan with timeline |
| [REVIEW_AND_IMPROVEMENTS.md](./REVIEW_AND_IMPROVEMENTS.md) | Detailed review with improvement recommendations |
| [REVIEW_SUMMARY.md](./REVIEW_SUMMARY.md) | Executive summary of review findings |
| [UPDATES_SUMMARY.md](./UPDATES_SUMMARY.md) | Summary of all documentation updates |

## Status

📝 Design/specification phase. No implementation yet.
