# 10 — Architecture

> **Type:** architecture · **Last verified:** 2026-12-04 @ `master`
> **Authority:** `docs/ARCHITECTURE.md` and the code. This file is the recall summary.

## Shape

Microkernel plus plugins. `pkg/core` owns the kernel, `GenericPlugin`, config, the
event bus and logging. `pkg/plugins/*` are thin wrappers; business logic lives in
`pkg/service/`. Auxiliary binaries `cmd/migrate` and `cmd/learn` live alongside the servers.

```
cmd/monolith/streamgate        all 9 plugins in one process     :8080  (compose :18080)
cmd/microservices/<name>       9 standalone mains, own wiring    api-gateway :28080
cmd/migrate, cmd/learn         standalone migration CLI + learner tool
pkg/plugins/<name>/plugin.go   lifecycle + route registration
pkg/service/<domain>/          business logic — the real layer
pkg/gateway/routes.go          THE route table; middleware order lives here
```

## Auth: one endpoint, two identity kinds

Login classifies the wallet **server-side on its configured chain**: account code is
read at one pinned `safe` block and the block hash rechecked. EOAs use secp256k1
recovery; contract wallets use strict ERC-1271 ABI + magic-value checks and never
fall back to EOA. Contract sessions carry a server proof, chain, kind, absolute
lifetime (≤2h) and a short access lease (≤60s); refresh compares epoch/JTI/proof
version atomically in Redis (`pkg/service/auth_contract_wallet.go`,
`pkg/web3/signature/account.go`, `eip1271.go`, `pkg/storage/wallet_session.go`).

## Request path that matters

```
gateway.go
  └─ global 12 middlewares + readinessGuard (:172) → routes.go
       └─ streaming group: PlaybackTokenAuth (:106) → JWT (:128-129) → MediaRateLimit (:145) → NFTGate (:380)
            ├─ segment / init / key : a valid capability is sufficient (no chain query)
            └─ manifest.m3u8        : re-resolve rules + re-verify holding (renewal point)
                 └─ web3/nft verifier → RPC at safe/finalized
                      └─ streamingsvc delivers HLS
```

The asymmetry is deliberate: playback is cheap, renewal is strict. See D-007.

JWT stays in the chain: a validated capability is accepted **in place of** the
Authorization header (`pkg/middleware/auth.go:243`), and a capability's presence alone never
skips JWT (`:230`). Missing or invalid capability → 401 before any storage read; the gate
fails closed (`403 GATING_REQUIRED` when no rule applies, 5xx on resolver error) and passes
non-playlist media through without a chain query.

## Layering rules

1. Business logic never lives in a plugin or an HTTP handler. Plugins wire; services decide.
2. Every route registers in `pkg/gateway/routes.go`. A route added elsewhere is a bug.
3. The authorization subject (chain, contract, token id, minimum balance) comes from
   `content_gating_rules` in PostgreSQL — never from the request.
4. Microservice mains wire themselves. `core.RunMicroservice()` exists but has no callers.

## Topology

| Mode | Containers | API | Frontend |
|---|---|---|---|
| Monolith | 7 | `:18080` | `:18000` |
| Microservices | 16 (9 services + 7 infra/web) | `:28080` | `:18001` |
| Full chain | 17 (`docker-compose.fullchain.yml`, both side by side) | both | both |

Backing services: PostgreSQL 15, Redis 7, MinIO/S3, NATS, Consul (microservices only).
Async: `MemoryEventBus` in the monolith, `NATSEventBus` in microservices (built with
`-tags nats_integration`).

## Extension recipe

- **New domain**: `pkg/service/<domain>/` + `pkg/plugins/<name>/plugin.go` + a route in
  `routes.go` + a migration. Keep the plugin to wiring only.
- **New chain**: add it under `web3.chains` in `config/config.yaml` with an
  `rpc_urls` fallback list. A single endpoint is not acceptable.
- **New gate rule type**: extend `pkg/service/gating/` and `pkg/middleware/nft_gate.go`
  together. The gate must remain fail-closed.

## Deliberate absences

`pkg/web3/account_abstraction.go` and `pkg/web3/contract/registry.go` are complete
but never constructed. They are not dead code waiting to be wired up — they are out
of scope (see D-011). ERC-1271 contract-wallet **sign-in** is implemented and in
scope (see Auth above); it is not account abstraction.
