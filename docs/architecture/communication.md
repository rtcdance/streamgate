# Communication

> **Date**: 2026-06-05
> **Source**: Code analysis of `pkg/gateway/`, `pkg/middleware/`, `pkg/core/event/`, `pkg/storage/`
> **Status**: Single source of truth for inter-service communication
> **Last verified against**: re-verified 2026-12-04 @ `master`

This document describes the 3 communication protocols, token propagation, CORS configuration, and middleware stack. Master context: [ARCHITECTURE.md](../ARCHITECTURE.md#8-key-architectural-decisions). See also [microservices.md](microservices.md) for service discovery topology and [data-flow.md](data-flow.md) for request sequences.

---

## 1. Protocol Layers

```mermaid
flowchart TB
    subgraph CLIENT["Client Layer"]
        H5[h5-demo nginx :18000 / :18001]
        EXT[External HTTP clients]
    end

    subgraph HTTP["REST over HTTP (Gin)"]
        GW[api-gateway<br/>port from config, default :8080]
        MW[12-middleware stack<br/>recovery, rate limit, drain, trace/request ID,<br/>logging, security headers, content type, body size,<br/>CORS, tracing, metrics]
        ROUTES[25 handler files<br/>/api/v1/auth, /nft, /streaming,<br/>/transcode, /upload, /content]
    end

    subgraph GRPC["gRPC (microservice mode only)"]
        GS[gRPC server :9090<br/>pkg/gateway/grpc_server.go<br/>~1,400 lines]
        INT[Interceptors:<br/>logging, recovery, tracing,<br/>auth, rate limit, validation]
        HEALTH[Health protocol<br/>grpc.health.v1.Health]
        TLS[TLS certificate<br/>server-side auth]
    end

    subgraph EVENT["Event Bus"]
        MEM[MemoryEventBus<br/>monolith mode only<br/>in-process pub/sub]
        NATS[NATS JetStream<br/>microservice mode<br/>cross-process pub/sub]
        TYPES[14 event types<br/>cache.warmed, nft.verified,<br/>streaming.started, job.*, alert.*]
    end

    subgraph DISCOVERY["Service Discovery"]
        CONSUL[Consul :28500<br/>microservice mode only]
        REG[8 services register<br/>on startup]
        CHK[Health checks<br/>TTL-based]
    end

    EXT -->|REST| H5
    H5 -->|nginx proxy_pass| GW
    GW --> HTTP
    HTTP --> ROUTES
    GW -.->|gRPC (discover via Consul)| GS
    GS -->|protobuf| MICRO[auth, cache, metadata,<br/>monitor, streaming, transcoder,<br/>upload, worker]
    GW -->|events| MEM
    GW -->|events| NATS
    MEM -.->|in-process| PLUGINS1[Local plugin handlers]
    NATS -.->|JetStream| PLUGINS2[Remote service handlers]
    MICRO -.->|registers| DISCOVERY
```

### HTTP (REST)

`pkg/gateway/gateway.go:22-233` (`SetupRouter`) builds the Gin router. The pattern is:

1. `SetupRouter(cfg, log, opts...)` creates all dependencies via `provide*()` functions
2. `setupMiddleware()` at `pkg/gateway/gateway.go:235` applies the 12-middleware stack, followed by `readinessGuard(resources.Readiness)` at `pkg/gateway/gateway.go:172`
3. `registerRoutes()` at `pkg/gateway/routes.go:50` registers all routes (with `MediaRateLimitMiddleware` on `streamGroup` at `:145`)

In monolith mode, the api-gateway plugin calls `SetupRouter()` via the microkernel. In microservice mode, the api-gateway binary calls it directly, bypassing the kernel.

### gRPC

`pkg/gateway/grpc_server.go` (~1,400 lines) implements:

- gRPC server with interceptors (logging, recovery, tracing, auth, rate limit, input validation)
- Health protocol (`grpc.health.v1.Health`) for Kubernetes probes and Consul checks
- TLS certificate support for server-side authentication
- gRPC reflection for `grpcurl` debugging

In microservice mode, the api-gateway uses gRPC to call the other 8 services. In monolith mode, gRPC is not used -- all calls happen in-process via Go function calls.

### Event Bus

`pkg/core/event/event.go:38-43` defines the interface. Two implementations:

| Implementation | File | When used | Latency | Durability |
|---|---|---|---|---|
| MemoryEventBus | `pkg/core/event/event.go:55-201` | Monolith mode | Sub-microsecond | None (in-memory) |
| NATS JetStream | `pkg/storage/nats_queue.go` | Microservice mode | Milliseconds | Persistent (disk) |

14 event types are defined in `pkg/core/event/event.go:19-34`, including:

- `cache.warmed`, `nft.verified` -- cache-related events
- `streaming.started`, `streaming.stopped` -- playback events
- `job.submitted`, `job.completed`, `job.failed` -- transcoding job lifecycle
- `alert.triggered`, `alert.resolved` -- monitoring alerts

The bus is selected in `NewMicrokernel()` at `pkg/core/microkernel.go:93-153`.

---

## 2. Token Propagation

Three token types circulate through the system:

```mermaid
flowchart LR
    subgraph AUTH["Authentication Tokens"]
        JWT[JWT HS256<br/>2h lifetime<br/>wallet_address claim]
        PT[Playback capability<br/>HS256 JWT, ≤60s<br/>content + policy scoped]
        CN[Challenge Nonce<br/>16 bytes hex<br/>5min, one-time]
    end

    subgraph FLOW["Token Flow"]
        F1[Challenge: none -> nonce]
        F2[Login: nonce -> JWT]
        F3[NFT verify: JWT -> cache]
        F4[Manifest: JWT -> NFT gate -> manifest + playback token]
        F5[Segment: playback token only]
    end

    F1 --> F2 --> F3 --> F4 --> F5
```

| Token | Issuer | Validated by | Lifetime | Storage |
|---|---|---|---|---|
| Access JWT (HS256, `token_type=access`) | auth service (`pkg/service/auth_wallet.go`, `auth_contract_wallet.go`) | JWT middleware (`pkg/middleware/auth.go`) | 2h (EOA) / ≤60s lease, ≤2h absolute (ERC-1271) | Client `sessionStorage` (`streamgate_token`, `h5-demo/js/api.js:54`) |
| Playback capability | business authorizer / auth service (`GeneratePlaybackToken`) | playback middleware (`ValidatePlaybackToken`) | ≤60s, default 60s | URL query param |
| Challenge nonce | auth service | auth service (`AuthenticateWithWallet`) | 5min, one-time | Redis or in-memory |

### Playback token design

The streaming group is created **before** the global JWT middleware, so its chain is
`[PlaybackTokenAuth, JWT, MediaRateLimit, NFTGate]` (`pkg/gateway/routes.go:125` creates the group,
`:128-129` adds JWT, `:145` adds `MediaRateLimit`, `:380` adds `NFTGate`, `:388-389` registers the media routes):

```go
streamGroup := router.Group("/")
streamGroup.Use(playbackAuth)                 // validates ?playback_token= if present
router.Use(middleware.JWTAuthMiddleware(...)) // global
streamGroup.Use(middleware.JWTAuthMiddleware(...))
streamGroup.Use(middleware.MediaRateLimitMiddleware(mediaRL))
// ... gate config, then:
RegisterStreamingSegmentRoute(streamGroup, ...)
RegisterStreamingRoutes(streamGroup, ...)
```

JWT stays in the chain, but it accepts a validated capability when the request carries no
`Authorization` header (`pkg/middleware/auth.go:243`); a capability's presence alone never
skips it. The gate then passes non-playlist media through without a chain query, so any
plain HTTP client — CDN edge cache or raw `<video>` element — can fetch segments.

---

## 3. CORS Configuration

`pkg/gateway/gateway.go:262`:

```go
router.Use(middlewareSvc.CORSMiddleware(cfg.CORS.AllowedOrigins...))
```

Configured via `STREAMGATE_CORS_ORIGINS` env var or `config.yaml`. Default values:

```
localhost:3000,localhost:8080,localhost:18000,localhost:18080,localhost:19090,localhost:23000,localhost:28080,localhost:29090,localhost:29091
```

The h5-demo SPA auto-detects the backend port at runtime. See `h5-demo/js/api.js`:

```javascript
const ACCEPTANCE_BACKEND_PORTS = new Set(['18080', '18000', '18001', '19090', '28080', '29091', '18500', '18501']);
```

---

## 4. Middleware Stack (12 Middlewares)

Applied in order at `pkg/gateway/gateway.go:253-264`:

| # | Middleware | File | Purpose |
|---|---|---|---|
| 1 | RequestIDMiddleware | `pkg/gateway/errors.go:142` | X-Request-ID header injection |
| 2 | RecoveryMiddleware | `pkg/middleware/recovery.go` | Panic recovery with structured logging |
| 3 | RateLimitMiddleware | `pkg/middleware/ratelimit.go` | Global rate limiting (configurable req/min) |
| 4 | DrainMiddleware | `pkg/core/graceful.go:33-47` | 503 during shutdown drain |
| 5 | TraceIDMiddleware | `pkg/middleware/traceid.go` | OpenTelemetry trace ID propagation |
| 6 | LoggingMiddleware | `pkg/middleware/logging.go` | Request/response logging with Zap |
| 7 | SecurityHeadersMiddleware | `pkg/middleware/request_safety.go:78` | CSP, HSTS, X-Frame-Options |
| 8 | ContentTypeMiddleware | `pkg/middleware/request_safety.go:14` | JSON content type enforcement |
| 9 | RequestSizeLimitMiddleware | `pkg/middleware/request_safety.go:52` | 10MB global body size limit |
| 10 | CORSMiddleware | `pkg/middleware/cors.go` | CORS from config |
| 11 | TracingMiddleware | `pkg/middleware/tracing.go` | OpenTelemetry span per request |
| 12 | PrometheusMiddleware | `pkg/gateway/gateway.go:267` | HTTP metrics: count, latency, status |

After `setupMiddleware()` (12 middlewares) plus `readinessGuard` (`pkg/gateway/gateway.go:172`), routes are registered in three tiers:

- **Public** (before JWT / `SkipPaths`): `/auth/challenge`, `/auth/login`, `/auth/register`, `/auth/refresh`, `/web3/rpc-status`, `/web3/supported-chains`, `/health`, `/ready`, `/metrics` (optional `STREAMGATE_METRICS_TOKEN`); `/docs` is debug-only (`app.debug=true`).
- **Streaming group** (`[PlaybackTokenAuth, JWT, MediaRateLimit, NFTGate]`): `/api/v1/streaming/:id/manifest.m3u8` and `/api/v1/streaming/:id/segment/:num`.
- **JWT-protected** (after global JWT middleware): `/circuit-breakers`, `/docs/openapi.yaml`, `/api/v1/content/*`, `/api/v1/transcode/*`, `/api/v1/upload/*`, `/api/v1/gating-rules/*`, `/api/v1/categories/*`, `/api/v1/stats/*`, `/api/v1/nft/*`.

---

## 5. Service Discovery

Consul (`:28500` in fullchain compose) is only active in microservice mode:

- Each of the 8 services registers on startup with a TTL health check
- The api-gateway discovers services via Consul DNS or API
- On shutdown, services deregister
- In monolith mode, service discovery is bypassed entirely -- all calls are in-process

---

## Cross-References

- Master architecture: [ARCHITECTURE.md](../ARCHITECTURE.md#8-key-architectural-decisions)
- Microservices: [microservices.md](microservices.md)
- Data flows: [data-flow.md](data-flow.md)
- Event bus: `pkg/core/event/event.go`
- gRPC server: `pkg/gateway/grpc_server.go`
- Route registration: `pkg/gateway/routes.go`
- Gateway setup: `pkg/gateway/gateway.go`
- Middleware: `pkg/middleware/`
- NATS queue: `pkg/storage/nats_queue.go`
