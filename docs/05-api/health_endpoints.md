# Health and Readiness Endpoints

**Status:** Ready for Implementation
**Priority:** High
**Dependencies:** Storage backends, runtime, gateway

This document specifies comprehensive health check endpoints for monitoring system health, readiness, and diagnostics.

## Overview

Health endpoints provide visibility into system state for:
- **Load balancers** - Route traffic only to healthy instances
- **Kubernetes** - Pod lifecycle management (liveness, readiness, startup probes)
- **Monitoring** - Alert on degraded components
- **Debugging** - Identify failing subsystems

## Endpoint Summary

| Endpoint | Method | Purpose | Auth Required |
|----------|--------|---------|---------------|
| `/healthz` | GET | Liveness probe | No |
| `/readyz` | GET | Readiness probe | No |
| `/healthz/startup` | GET | Startup probe | No |
| `/healthz/deep` | GET | Deep health check | No |
| `/healthz/metrics` | GET | Health metrics | Optional |

## Liveness Probe (`/healthz`)

Returns 200 if the process is alive. Failing this causes the orchestrator to restart the pod.

### Request
```http
GET /healthz HTTP/1.1
Host: api.orbit.io
```

### Response - Healthy
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "ok": true,
  "status": "alive",
  "timestamp": "2024-01-15T10:30:00Z",
  "instance_id": "instance-abc123"
}
```

### Response - Unhealthy
```http
HTTP/1.1 503 Service Unavailable
Content-Type: application/json

{
  "ok": false,
  "status": "dead",
  "timestamp": "2024-01-15T10:30:00Z",
  "instance_id": "instance-abc123",
  "reason": "runtime_panic"
}
```

### Checks Performed
- Process is running
- Runtime thread is responsive
- No fatal errors

## Readiness Probe (`/readyz`)

Returns 200 if the instance is ready to accept traffic. Failing this removes the instance from the load balancer.

### Request
```http
GET /readyz HTTP/1.1
Host: api.orbit.io
```

### Response - Ready
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "ok": true,
  "status": "ready",
  "timestamp": "2024-01-15T10:30:00Z",
  "instance_id": "instance-abc123",
  "checks": {
    "database": { "ok": true, "latency_ms": 5 },
    "runtime": { "ok": true },
    "cache": { "ok": true, "latency_ms": 2 }
  }
}
```

### Response - Not Ready
```http
HTTP/1.1 503 Service Unavailable
Content-Type: application/json

{
  "ok": false,
  "status": "not_ready",
  "timestamp": "2024-01-15T10:30:00Z",
  "instance_id": "instance-abc123",
  "checks": {
    "database": { "ok": false, "error": "connection_timeout", "latency_ms": 5000 },
    "runtime": { "ok": true },
    "cache": { "ok": true, "latency_ms": 2 }
  },
  "unready_reasons": ["database"]
}
```

### Checks Performed

| Component | Check | Timeout |
|-----------|-------|---------|
| Database | Ping query | 5s |
| Runtime | Wasm engine ready | 1s |
| Cache | Connection test | 2s |
| Message Queue | Connection test | 3s |
| Storage Backend | Availability check | 5s |

## Startup Probe (`/healthz/startup`)

Used during initial startup when the application may take time to initialize.

### Request
```http
GET /healthz/startup HTTP/1.1
```

### Response
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "ok": true,
  "status": "started",
  "startup_duration_ms": 1250,
  "initialized_components": [
    "database",
    "runtime",
    "cache",
    "subscriptions"
  ]
}
```

## Deep Health Check (`/healthz/deep`)

Comprehensive health check that validates all dependencies. May be slower (up to 10s).

### Request
```http
GET /healthz/deep HTTP/1.1
```

### Response
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "ok": true,
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:00Z",
  "instance_id": "instance-abc123",
  "version": "1.2.3",
  "checks": {
    "database": {
      "ok": true,
      "latency_ms": 5,
      "details": {
        "pool_size": 10,
        "active_connections": 3,
        "idle_connections": 7
      }
    },
    "runtime": {
      "ok": true,
      "details": {
        "wasm_engine": "wasmtime",
        "fuel_enabled": true
      }
    },
    "cache": {
      "ok": true,
      "latency_ms": 2,
      "details": {
        "backend": "redis",
        "hit_rate": 0.85
      }
    },
    "subscriptions": {
      "ok": true,
      "details": {
        "active_connections": 150,
        "subscribed_queries": 450
      }
    },
    "storage": {
      "ok": true,
      "latency_ms": 8,
      "details": {
        "backend": "postgres",
        "migrations_current": true
      }
    }
  },
  "resource_usage": {
    "cpu_percent": 25.5,
    "memory_mb": 512,
    "memory_limit_mb": 2048,
    "goroutines": 150
  }
}
```

## Health Metrics (`/healthz/metrics`)

Returns health-related metrics for monitoring systems.

### Request
```http
GET /healthz/metrics HTTP/1.1
```

### Response
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "uptime_seconds": 86400,
  "request_count": 1234567,
  "error_rate": 0.001,
  "average_latency_ms": 45,
  "p99_latency_ms": 250,
  "active_connections": 150,
  "queue_depth": 0,
  "circuit_breaker_states": {
    "database": "closed",
    "external_api": "closed",
    "storage": "closed"
  },
  "rate_limit_hits_per_minute": 5
}
```

## Implementation

### Health Checker

```rust
pub struct HealthChecker {
    checks: Vec<Box<dyn HealthCheck>>,
    config: HealthConfig,
}

#[async_trait]
pub trait HealthCheck: Send + Sync {
    fn name(&self) -> &str;
    async fn check(&self) -> CheckResult;
    fn is_critical(&self) -> bool;
}

pub struct CheckResult {
    pub ok: bool,
    pub latency: Duration,
    pub error: Option<String>,
    pub details: Option<serde_json::Value>,
}

pub struct HealthStatus {
    pub ok: bool,
    pub status: HealthState,
    pub checks: HashMap<String, CheckResult>,
    pub timestamp: Timestamp,
}

pub enum HealthState {
    Healthy,
    Degraded,
    Unhealthy,
}

impl HealthChecker {
    pub async fn liveness(&self) -> HealthStatus {
        // Minimal check - just verify we're alive
        HealthStatus {
            ok: true,
            status: HealthState::Healthy,
            checks: HashMap::new(),
            timestamp: now(),
        }
    }

    pub async fn readiness(&self) -> HealthStatus {
        let mut checks = HashMap::new();
        let mut all_ok = true;

        for check in &self.checks {
            if check.is_critical() {
                let result = check.check().await;
                if !result.ok {
                    all_ok = false;
                }
                checks.insert(check.name().to_string(), result);
            }
        }

        HealthStatus {
            ok: all_ok,
            status: if all_ok { HealthState::Healthy } else { HealthState::Unhealthy },
            checks,
            timestamp: now(),
        }
    }

    pub async fn deep_check(&self) -> HealthStatus {
        let mut checks = HashMap::new();
        let mut all_ok = true;

        for check in &self.checks {
            let result = check.check().await;
            if !result.ok && check.is_critical() {
                all_ok = false;
            }
            checks.insert(check.name().to_string(), result);
        }

        HealthStatus {
            ok: all_ok,
            status: if all_ok {
                HealthState::Healthy
            } else if checks.values().any(|r| !r.ok) {
                HealthState::Degraded
            } else {
                HealthState::Unhealthy
            },
            checks,
            timestamp: now(),
        }
    }
}
```

### Database Health Check

```rust
pub struct DatabaseHealthCheck {
    pool: Pool<PostgresConnection>,
}

#[async_trait]
impl HealthCheck for DatabaseHealthCheck {
    fn name(&self) -> &str {
        "database"
    }

    async fn check(&self) -> CheckResult {
        let start = Instant::now();

        match self.pool.acquire().await {
            Ok(conn) => {
                match conn.query("SELECT 1").await {
                    Ok(_) => CheckResult {
                        ok: true,
                        latency: start.elapsed(),
                        error: None,
                        details: Some(json!({
                            "pool_size": self.pool.size(),
                            "active": self.pool.active(),
                            "idle": self.pool.idle()
                        })),
                    },
                    Err(e) => CheckResult {
                        ok: false,
                        latency: start.elapsed(),
                        error: Some(e.to_string()),
                        details: None,
                    }
                }
            }
            Err(e) => CheckResult {
                ok: false,
                latency: start.elapsed(),
                error: Some(format!("Pool error: {}", e)),
                details: None,
            }
        }
    }

    fn is_critical(&self) -> bool {
        true
    }
}
```

## Kubernetes Configuration

### Liveness Probe
```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3
```

### Readiness Probe
```yaml
readinessProbe:
  httpGet:
    path: /readyz
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
  timeoutSeconds: 5
  failureThreshold: 3
```

### Startup Probe
```yaml
startupProbe:
  httpGet:
    path: /healthz/startup
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 30  # Allow 2.5 minutes for startup
```

## Monitoring Integration

### Prometheus Metrics

```
# Health check results
health_check_status{name="database"} 1
health_check_status{name="cache"} 1
health_check_status{name="runtime"} 1

# Health check latency
health_check_latency_seconds{name="database"} 0.005

# Uptime
health_uptime_seconds 86400
```

### Alerting Rules

```yaml
groups:
  - name: health
    rules:
      - alert: InstanceDown
        expr: health_check_status == 0
        for: 1m
        labels:
          severity: critical

      - alert: HighLatency
        expr: health_check_latency_seconds > 1
        for: 5m
        labels:
          severity: warning

      - alert: DegradedService
        expr: health_uptime_status == 2  # Degraded state
        for: 2m
        labels:
          severity: warning
```

## Related Specifications

- `gateway.md` - Gateway health integration
- `observability.md` - Metrics and monitoring
- `storage_interface.md` - Storage health checks
- `runtime.md` - Runtime health
- `connection_lifecycle.md` - Connection health
