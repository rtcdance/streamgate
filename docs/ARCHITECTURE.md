# StreamGate Architecture

> **Date**: 2026-06-05, updated 2026-12-04
> **Source**: Direct code analysis (not from any pre-existing doc)
> **Status**: Single source of truth for system architecture
> **Last verified against**: `master` (re-verified 2026-12-04 @ `master`)

This document is the entry point for understanding StreamGate's architecture. It covers the **current** state of the code — not aspirational or planned features. For detailed deep-dives, see:

- [architecture/microkernel.md](architecture/microkernel.md) — plugin system, lifecycle, registry
- [architecture/microservices.md](architecture/microservices.md) — 9 microservices, why api-gateway is different
- [architecture/data-flow.md](architecture/data-flow.md) — auth, NFT, streaming, transcoding flows
- [architecture/communication.md](architecture/communication.md) — HTTP, gRPC, event bus, token propagation
- [operations/monitoring.md](operations/monitoring.md) — health, metrics, what's deployed vs what's missing

---

## 1. What StreamGate Is

A Go-based NFT-gated video streaming platform. The business flow is:

```
User holds NFT  →  wallet sign-in  →  NFT ownership verified  →  HLS playback unlocked
```

Two deployment modes share the same codebase:

| Mode | Use case | Containers | API port | Frontend |
|------|----------|-----------|----------|----------|
| **Monolith** | Dev, demo, interview | 7 | `:18080` | `:18000` |
| **Microservices** | Prod-like, scaling, service-level debugging | 16 | `:28080` (api-gateway) | `:18001` |
| **Full-chain (dual)** | Both running side-by-side | 17 (6 infra + 1 web + 1 monolith + 9 microservices) | `:18080` + `:28080` | `:18000` + `:18001` |

See [DEPLOY.md](../DEPLOY.md) for boot instructions.

---

## 2. System Context (C4 Level 1)

```mermaid
flowchart LR
    User[End User<br/>browser + MetaMask]
    Creator[Content Creator<br/>uploads video]
    Operator[SRE / Operator<br/>monitors stack]

    subgraph StreamGate["StreamGate Platform"]
        H5Demo[h5-demo<br/>nginx :18000 / :18001]
        Gateway[API Gateway<br/>:18080 monolith / :28080 microservices]
        Services[9 Service Plugins<br/>auth, cache, metadata, monitor,<br/>streaming, transcoder, upload, worker + api]
        Storage[Storage Layer<br/>PostgreSQL + Redis + MinIO + NATS]
        Web3[Web3 Layer<br/>multichain RPC + NFT verifier]
    end

    subgraph External["External Dependencies"]
        Anvil[Anvil<br/>local testnet :18545]
        Chains[Ethereum / Sepolia / Polygon /<br/>BSC / Arbitrum / Optimism]
    end

    User -->|HTTPS, JWT| H5Demo
    H5Demo -->|REST /api/v1/*| Gateway
    Gateway --> Services
    Services --> Storage
    Services <-->|balanceOf, ownerOf| Web3
    Web3 --> Anvil
    Web3 --> Chains
    Creator -->|upload, transcode submit| H5Demo
    Operator -->|curl /health, /metrics| Gateway
    Operator -->|docker ps, verify-deploy.sh| Services
```

---

## 3. Dual Deployment Mode (Same Code, Different Topology)

```mermaid
flowchart TB
    subgraph Monolith["MONOLITH MODE (7 containers)"]
        direction TB
        M1[nginx :18000]
        M2[monolith binary :18080]
        M3[(postgres :15432)]
        M4[(redis :16379)]
        M5[(minio :19000)]
        M6[(nats :14222)]
        M7[anvil :18545]
        M1 -->|proxies| M2
        M2 --> M3
        M2 --> M4
        M2 --> M5
        M2 --> M6
        M2 --> M7
    end

    subgraph Microservices["MICROSERVICES MODE (16 containers)"]
        direction TB
        N1[nginx :18001]
        N2[api-gateway :28080]
        N3[auth]
        N4[cache]
        N5[metadata]
        N6[monitor]
        N7[streaming]
        N8[transcoder]
        N9[upload]
        N10[worker]
        N11[(consul :28500)]
        N12[(postgres)]
        N13[(redis)]
        N14[(minio)]
        N15[(nats)]
        N16[anvil]
        N1 -->|proxies| N2
        N2 --> N3
        N2 --> N4
        N2 --> N5
        N2 --> N6
        N2 --> N7
        N2 --> N8
        N2 --> N9
        N2 --> N10
        N3 -.->|registers| N11
        N4 -.->|registers| N11
        N5 -.->|registers| N11
        N6 -.->|registers| N11
        N7 -.->|registers| N11
        N8 -.->|registers| N11
        N9 -.->|registers| N11
        N10 -.->|registers| N11
        N2 --> N12
        N2 --> N13
        N2 --> N14
        N2 --> N15
        N2 --> N16
    end
```

**Key insight**: The 8 non-gateway services (auth, cache, metadata, monitor, streaming, transcoder, upload, worker) all run **inside** the monolith binary in monolith mode (with HTTP servers skipped to avoid port conflicts) and run as **separate binaries** in microservices mode. Same code, different wiring.

---

## 4. Microkernel + Plugin Architecture (C4 Level 2)

```mermaid
flowchart TB
    subgraph Microkernel["pkg/core/ — Microkernel"]
        MK[Microkernel<br/>+ topo sort + lifecycle]
        EP[EventBus<br/>Memory or NATS]
        CM[ConfigManager<br/>Viper + hot reload]
        REG[PluginFactory Registry<br/>init()-based]
        GC[GracefulShutdown<br/>drain + signal]
    end

    subgraph Plugins["pkg/plugins/ — 9 Plugin Packages"]
        P1[api-gateway<br/>full custom, 236 + 159 lines]
        P2[auth<br/>GenericPlugin, 18 lines]
        P3[cache<br/>manual, 98 lines]
        P4[metadata<br/>manual, 98 lines]
        P5[monitor<br/>manual, 98 lines]
        P6[streaming<br/>manual + DependsOn, 103 lines]
        P7[transcoder<br/>manual, 98 lines]
        P8[upload<br/>manual, 98 lines]
        P9[worker<br/>manual, 98 lines]
    end

    subgraph Servers["pkg/service/ — Server Structs"]
        S1[GatewayServer]
        S2[AuthServer]
        S3[CacheServer]
        S4[MetadataServer]
        S5[MonitorServer]
        S6[StreamingServer]
        S7[TranscoderServer]
        S8[UploadServer]
        S9[WorkerServer]
    end

    REG -.->|init() registers factory| MK
    P1 -->|Init returns| S1
    P2 -->|Init returns| S2
    P3 -->|Init returns| S3
    P4 -->|Init returns| S4
    P5 -->|Init returns| S5
    P6 -->|Init returns| S6
    P7 -->|Init returns| S7
    P8 -->|Init returns| S8
    P9 -->|Init returns| S9
    MK -->|Start, Shutdown| EP
    MK -->|hot reload| CM
    MK -->|drain state| GC
```

**Lifecycle** (in order): `topoSort(plugins, deps)` → register with Consul (microservice mode) → `Init(ctx, kernel)` for each → `Start(ctx)` for each (HTTP start skipped for non-api-gateway in monolith) → `Shutdown(ctx)` in reverse order with 30s drain.

See [architecture/microkernel.md](architecture/microkernel.md) for full details.

---

## 5. Core Data Flow: Auth → NFT → Streaming

```mermaid
sequenceDiagram
    autonumber
    actor U as User<br/>(MetaMask)
    participant H as h5-demo<br/>(browser)
    participant G as API Gateway
    participant Auth as auth plugin
    participant N as nft verify<br/>(gateway handler)
    participant S as streaming<br/>(plugin)
    participant W as web3 layer
    participant R as Redis<br/>(challenge store)
    participant BC as Anvil<br/>(chain 31337)

    U->>H: Click "Sign & Login"
    H->>G: POST /api/v1/auth/challenge {wallet, chain_id}
    G->>Auth: GenerateWalletChallenge
    Auth->>R: SaveChallenge(nonce, wallet)
    Auth-->>G: {challenge_id, message, expires_at}
    G-->>H: 200 {nonce, msg}
    H->>U: MetaMask personal_sign(message)
    U-->>H: signature
    H->>G: POST /api/v1/auth/login {challenge_id, sig}
    G->>Auth: AuthenticateWithWallet
    Auth->>R: GetChallenge + MarkUsed (atomic)
    Auth->>W: VerifySignature (secp256k1)
    W-->>Auth: valid
    Auth-->>G: JWT (HS256, 2h)
    G-->>H: 200 {token, wallet_address, expires_at}

    H->>G: POST /api/v1/nft/verify {wallet, contract}<br/>Authorization: Bearer JWT
    G->>N: NFT verify handler
    N->>W: balanceOf(wallet, contract)
    W->>BC: eth_call
    BC-->>W: balance
    W-->>N: 1
    N->>R: cache(wallet → has_nft=true, TTL 60s)
    N-->>G: {has_nft: true, balance: 1}
    G-->>H: 200

    H->>G: GET /api/v1/streaming/:id/manifest.m3u8<br/>Authorization: Bearer JWT
    G->>G: PlaybackTokenAuth (no token on playlists)
    G->>G: JWT middleware ✓
    G->>N: NFT gate: resolve server-side rules for content
    N->>R: evidence cache (<=60s, freshness bound 5s)
    alt rules missing / not holding / gate error
        N-->>G: 403 GATING_REQUIRED or 5xx (fail closed)
        G-->>H: denied
    else holding verified
        N-->>G: authorization granted
        G->>S: GenerateManifest + mint playback capability
        S->>S: LRU cache lookup (manifest)
        S-->>G: HLS manifest with ?playback_token= per segment URL
        G-->>H: 200 manifest.m3u8
    end

    H->>G: GET /api/v1/streaming/:id/segment/001.ts<br/>?playback_token=...
    G->>G: PlaybackTokenAuth validates the capability<br/>(HS256, token_type=playback, content bound)
    G->>G: JWT accepts the validated capability<br/>when no Authorization header is present
    G->>N: NFT gate skips non-playlist media
    G->>S: ServeSegment (no chain query)
    S-->>H: 200 video segment
```

### Contract-wallet (ERC-1271) variant

The same endpoints carry a second identity kind, added with the W3 extension. On login the server classifies the wallet **on its configured chain**: it reads account code at one pinned `safe` block, rechecks that block's hash, and routes signature verification accordingly — EOA recovery, or strict ERC-1271 `isValidSignature` ABI + magic-value checks. A failed contract check never falls back to EOA recovery.

A contract session carries a server-held proof, chain, kind, absolute lifetime (≤2h) and a short access lease (≤60s). Refresh revalidates the stored proof, then atomically compares session epoch, JTI and proof version in Redis. The playback capability never outlives the access token that minted it, and high-frequency segment requests add no ERC-1271 RPC call. Code path: `pkg/service/auth_contract_wallet.go`, `pkg/web3/signature/account.go`, `pkg/web3/signature/eip1271.go`, `pkg/storage/wallet_session.go`; fixture wallet `contracts/src/Study1271Wallet.sol`. Full protocol and acceptance record: `TRANSITION_PLAN.md` §10.

---

## 6. Media Pipeline: Upload → Transcode → HLS

```mermaid
flowchart LR
    A[Creator] -->|chunked upload<br/>POST /api/v1/upload/init<br/>POST /api/v1/upload/chunk<br/>POST /api/v1/upload/:id/complete| B(upload service<br/>MinIO storage)
    B -->|input.mp4 in bucket| C[transcoder queue<br/>NATS JetStream<br/>TRANSCODING stream]
    C -->|PullSubscribe<br/>jsConsumerName='transcoding-worker'| D[transcoder service<br/>FFmpeg worker pool]
    D -->|HLS output<br/>360p/480p/720p/1080p variants (+ abr)| E[MinIO bucket<br/>streamgate]
    D -->|progress events<br/>0-100% per profile| F[Status endpoint<br/>GET /api/v1/transcode/status/:id]
    F -->|polled by h5-demo<br/>every 2s| G[h5-demo<br/>progress bars per profile]
    E -->|manifest + segments| H[streaming service<br/>HLS delivery + token]
    H -->|manifest.m3u8<br/>+ .ts segments| I[HLS.js player<br/>adaptive bitrate]
```

Profiles supported: `360p` (640x360, 600 Kbps), `480p` (854x480, 1 Mbps), `720p` (1280x720, 2.5 Mbps — default), `1080p` (1920x1080, 5 Mbps), plus `abr`. Output format: HLS (`.m3u8` + `.ts`).

---

## 7. Code Organization

| Path | Purpose | Lines (approx) |
|------|---------|----------------|
| `cmd/monolith/streamgate/` | Single binary entry | ~133 |
| `cmd/microservices/` | 9 service binaries (api-gateway 135, transcoder 206, 7 standard services 99 each) | 99–206 each |
| `cmd/migrate/` | Standalone migration tool | — |
| `cmd/learn/` | CLI learning tool | — |
| `pkg/core/` | Microkernel, plugin, config, event bus, graceful | ~3,790 total |
| `pkg/core/config/` | Viper-based config + hot reload | ~2,147 |
| `pkg/core/event/` | Event bus (Memory + NATS) | ~724 |
| `pkg/plugins/` | 9 plugin implementations | ~18–395 each |
| `pkg/service/` | Business logic (`auth`, `nft`, `content`, `gating`, `playbackstats`, `category`, `registry`, `sigchain`, `serviceerrors`, `streamingsvc`, `transcoding`, `upload`) | — |
| `pkg/service/streamingsvc/` | StreamingService (HLS manifest + segment) | — |
| `pkg/service/transcoding/` | TranscodingService (FFmpeg pipeline) | — |
| `pkg/gateway/` | REST API layer (Gin) — 25 files (+ tests) | — |
| `pkg/middleware/` | 14 implementations (12 global middlewares in `setupMiddleware` + `readinessGuard`, plus streaming-group `PlaybackTokenAuth`, `JWT`, `MediaRateLimit`, `NFTGate`) | — |
| `pkg/web3/` | Blockchain integration (49 files) | — |
| `pkg/web3/signature/` | EIP-191, EIP-712, SIWE, EIP-1271, ed25519, HD wallet | — |
| `pkg/web3/nft/` | ERC-721/1155/20, ERC-165 detection, multichain | — |
| `pkg/storage/` | PostgreSQL, Redis, MinIO, S3, NATS queue | — |
| `pkg/models/` | 10 data models (`audit_log`, `category`, `content`, `gating_rule`, `nft`, `playback_stats`, `task`, `transaction`, `transcoding`, `user`) | — |
| `pkg/monitoring/` | Prometheus metrics + tracing | — |
| `pkg/api/` | protobuf-generated gRPC stubs | — |
| `h5-demo/` | Admin console SPA (HTML + ethers.js + hls.js) | ~5,400 |
| `contracts/` | Foundry smart contracts (ContentRegistry, DemoNFT, DemoERC1155, Study1271Wallet) | — |
| `deploy/nginx/` | nginx config (dual-port, CSP, /metrics proxy) | — |
| `migrations/` | 44 versioned SQL migrations | — |
| `docker-compose.fullchain.yml` | 17-service compose for dual mode | 527 |
| `Dockerfile` | Multi-stage build (alpine + distroless) | 116 |

---

## 8. Key Architectural Decisions

### Why microkernel + plugin?

The 9 functional areas (api, auth, cache, metadata, monitor, streaming, transcoder, upload, worker) all share the same infrastructure: PostgreSQL, Redis, MinIO, NATS, config, logger, event bus. The microkernel extracts the shared parts; each plugin is a thin wrapper over its server struct. This means:

- **One codebase for both monolith and microservices** — no forking or code duplication
- **Consistent lifecycle** — topological dependency ordering, init/start/stop in correct order
- **Pluggable event bus** — Memory for monolith (low latency, in-process), NATS for microservices (cross-process, durable)
- **Hot config reload** — `ConfigManager` watches config file, all components re-read on change

### Why api-gateway bypasses the microkernel?

When the api-gateway runs as a standalone binary, it needs to:
- Bypass plugin registration (no factory needed)
- Directly wire `gateway.SetupRouter()` with all 25 handler files
- Directly wire `gateway.SetupGRPCServer()` with interceptors, TLS, reflection
- Skip Consul registration (it IS the gateway; other services register with it via Consul)

So `cmd/microservices/api-gateway/main.go` is 135 lines of custom code, not 99 lines of standard kernel boilerplate. The transcoder binary is also custom (`main.go` 206 lines): an isolated media worker that never handles JWTs. The remaining 7 microservices use the standard kernel pattern.

### Why three plugin styles (GenericPlugin / Manual / Custom)?

- **`GenericPlugin`** (1 plugin: auth) — boilerplate wrapper, 18 lines, perfect for stateless services
- **Manual Plugin** (7 plugins: cache, metadata, monitor, transcoder, upload, worker, streaming) — 98-103 lines, needed when the plugin has its own dependencies (e.g., `streaming` needs to register HTTP routes conditionally in monolith)
- **Custom Plugin** (1 plugin: api) — `gateway.go` 236 + `ratelimit.go` 159 lines, needed because the gateway is special (serves all routes, has dual HTTP+gRPC, has a unique startup sequence)

**Known tech debt**: `pkg/core/microservice.go:RunMicroservice()` is a helper that would reduce 8 of the 9 microservice main.go files to 5 lines each, but no binary actually uses it.

### Why dual deployment mode?

- **Monolith** is fast to boot (30s, 7 containers), simple to debug, perfect for dev/demo
- **Microservices** is how production runs (independent scaling, fault isolation, per-service resource limits)
- **Fullchain** (both running) is for interview prep and side-by-side comparison

The same code path through the codebase works in both modes. The only difference is whether 8 services share a process or each has their own.

### Why HLS (not DASH, not WebRTC)?

HLS has the best browser support (Safari native, all others via hls.js), the simplest CDN model, and works with standard video players. DASH has better codec flexibility but worse Safari support. WebRTC is for real-time (low latency, no VOD use case here). See [architecture/data-flow.md](architecture/data-flow.md) for the streaming flow details.

---

## 9. Cross-cutting Concerns

### Security

- **JWT secret**: injected via `AUTH_JWT_SECRET` (production / `config/config.yaml`) or `STREAMGATE_JWT_SECRET` (compose stacks); playback capability keys derive cleanly via HKDF (`streamgate/playback` / `auth.playback_secret`). In production, use 32+ random bytes from a secret manager — never a committed literal.
- **Replay protection**: `MarkChallengeUsed()` is atomic (Redis `SETNX` or in-memory `sync.Map` with `LoadOrStore`).
- **Contract-wallet identity (ERC-1271)**: the server classifies the wallet on its configured chain against one pinned `safe` block and rechecks that block's hash; an owner signature never substitutes for the contract's identity or policy, and a failed ERC-1271 check never falls back to EOA. Sessions carry a lease of at most 60s (absolute lifetime at most 2h); refresh consumes JTI/epoch/proof-version atomically, so revoked authority cannot be resurrected.
- **Policy snapshots**: HTTP and gRPC delegate to the business authorizer. Rule rows, rule version and original read time come from one PostgreSQL snapshot. A changed version requires a complete authorization retry; the issuer consumes the sealed authorization result.
- **Evidence age**: cached NFT evidence retains its original observation time. Cache reads cannot renew its age; issuance rechecks freshness after the final policy read.
- **Restore boundary**: access/refresh flows and playback capabilities bind to the login session, Redis session version and PostgreSQL `restore_epoch`. Recovery rotates the epoch before admitting traffic; unverifiable dependencies fail closed.
- **Circuit breaker**: 4 dependency breakers registered (`db`, `redis`, `s3`, `rpc`) with configurable thresholds; state exposed at `GET /circuit-breakers` (JWT).
- **CORS**: `STREAMGATE_CORS_ORIGINS` env var; the default list lives in `config/config.yaml` (`cors.allowed_origins`, localhost 3000/8080/18000/18080/19090/23000/28080/29090/29091)
- **CSP**: nginx serves h5-demo with strict Content-Security-Policy (no inline scripts in prod).
- **Auth-required reorg protection**: NFT cache invalidates on chain reorg events (event bus subscription).

### Observability

- **What's deployed**: `/health`, `/ready`, `/health/live`, `/metrics` (Prometheus text format) on every HTTP-exposed service
- **What's missing**: Full Prometheus + Grafana + Jaeger stack was removed during simplification. The `/metrics` endpoint exists but is not scraped by anything in the fullchain compose. See [operations/monitoring.md](operations/monitoring.md).
- **Manual monitoring**: `make deploy-status` (container health), `./scripts/verify-deploy.sh` (deployment checks), `./scripts/fullchain-acceptance.sh` (wallet, authorization and real media acceptance).

### Token Types

| Token | Issuer | Lifetime | Used for |
|-------|--------|----------|----------|
| Access JWT (HS256, `token_type=access`) | auth service | configured access lifetime | Authenticated HTTP/gRPC operations; session and restore epoch are checked |
| Playback capability (HS256, `token_type=playback`) | business authorization and auth services | default and maximum 60s; verifier tolerance at most 5s | Content and policy scoped protected media, bound to the caller's login session |
| Challenge nonce | auth service | 5min | One-time wallet signature |

### Candidate acceptance and portfolio evidence

```mermaid
flowchart LR
    Q[Source quality, security, Forge and Anvil] --> B[Build candidate once and scan its archives]
    B --> P[Registry receipts on non PR runs]
    B --> A[Complete Docker all on isolated runner]
    A --> E[Verify M0 to M8 and R01 to R12 evidence]
    P --> E
    E --> G[Publishable]
```

The acceptance controller imports the original CI archives and verifies image IDs, archive hashes, build tags, platform and revision before use. Its sequential stages cover real media in both deployment modes, durable faults, fresh-volume recovery, the full fixed-resource performance matrix and a newly measured reference, then temporary deployment with old-application/new-schema business smoke and three failure classes. Registry manifest digests remain distinct from image config IDs and archive hashes.

`publishable` requires this run's raw outer exit, all required jobs, the complete hashed gate index and matching build/publication identities. These are implemented gates, not a claim that the current candidate has passed them. Current completion and historical evidence are recorded only in `TRANSITION_PLAN.md`; personal demonstration and production deployment remain separate.

---

## 10. What This Doc Does Not Cover

- **Smart contracts** (Foundry: `DemoNFT`, `DemoERC1155`, `ContentRegistry`, `Study1271Wallet`) — see `contracts/src/` and `TRANSITION_PLAN.md` §C
- **Smart contract integration safety** — see [skills/INDEX.md](../skills/INDEX.md)
- **API reference** — see [api/openapi.yaml](api/openapi.yaml) (served at `/docs/openapi.yaml`)
- **Deployment operations** — see [DEPLOY.md](../DEPLOY.md) and [operations/runbook.md](operations/runbook.md)
- **H5 demo features** — see [h5-demo/README.md](../h5-demo/README.md)
- **CI/CD** — see [.github/](../.github/) workflows and [development/github-ci-cd-guide.md](development/github-ci-cd-guide.md)
- **Interview prep** — see [AGENTS.md](../AGENTS.md) (project knowledge base) and [README.md](../README.md) (talking points: wallet sign-in → NFT verify → protected HLS)

---

## 11. Known Issues & Tech Debt

1. **`RunMicroservice()` is unused** — `pkg/core/microservice.go` exists but no binary calls it. The 8 non-gateway services write 99 lines of boilerplate each.
2. **Plugin naming inconsistency** — `pkg/plugins/api/gateway.go` is named differently from the other 8 `pkg/plugins/*/plugin.go`.
3. **Service file location inconsistency** — `pkg/service/streamingsvc/` and `pkg/service/transcoding/` are subdirectories, but `pkg/service/auth_wallet.go` and `pkg/service/nft.go` are flat files. Other service areas live in subdirectories: `content/`, `upload/`, `gating/`, `playbackstats/`, `category/`, `serviceerrors/`, plus the newer `sigchain/` and `registry/`.
4. **Full Prometheus stack not deployed** — `/metrics` endpoint exists but isn't scraped. Re-add `prometheus` and `grafana` services to compose for production observability.
5. **8 microservice HTTP servers are untested in CI** — the per-service binaries (`cmd/microservices/{auth,cache,metadata,monitor,streaming,transcoder,upload,worker}/main.go`) may not have been run end-to-end.
6. **ERC-4337 types are defined but not wired** — `pkg/web3/account_abstraction.go` exists but isn't called from any handler. P2 feature.

Historical tech debt is recorded in `TRANSITION_PLAN.md`; live status is tracked there too.
