# 70 — Glossary and Map

> **Type:** reference · **Last verified:** 2026-12-04 @ `master`

## Project IDs

| ID | Meaning |
|---|---|
| `SG-00` … `SG-17` | Work items indexed in `TRANSITION_PLAN.md` §D.1 (full task text: `git show be2e4e90:TRANSITION_PLAN.md` §5). P0 = blocking, P1 = required, P2 = conditional |
| `§8.x` | Legacy evidence numbers, now kept as anchors in plan §C (verdicts verbatim, the rest indexed). More trustworthy than the checkboxes |
| `R01` … `R12` | Requirement traceability ids used by SG-15 |

## Domain terms

| Term | Meaning here |
|---|---|
| **Gating rule** | A row in `content_gating_rules`: chain, contract, token id, standard, minimum balance, active flag |
| **Rule version** | Monotonic version of a content's rule set; bound into capabilities and read through the rule-version authority so a rule edit can invalidate authorization |
| **Anchor** | The block (number + hash) at which ownership was proven; re-checked before renewal |
| **Evidence age** | Maximum age of an ownership read before it must be re-fetched; default 5s |
| **Contract wallet (ERC-1271)** | An on-chain account whose signatures are validated by its code. Login classifies it server-side at one pinned `safe` block; strict ABI/magic check, never an EOA fallback |
| **Session lease / epoch** | A contract session's short access lease (≤60s, absolute lifetime ≤2h) plus a Redis-held epoch/JTI/proof version; refresh compares them atomically so revoked authority cannot be resurrected |
| **W3** | The contract-wallet extension workstream (W3-01…W3-09) recorded in `TRANSITION_PLAN.md` §10; deterministic exit on `d267ad44` (CI run 42548083086) and pragmatic Sepolia closeout at r35 (`controls` `BLOCKED`) |
| **ContentRegistry** | On-chain platform content attestation contract (`contracts/src/ContentRegistry.sol`) wired through a durable PostgreSQL outbox and publisher (`pkg/service/registry/`) |
| **Restore epoch** | PostgreSQL-backed epoch rotated during database recovery (`RestoreEpochValidator`) so pre-restore access, refresh and playback tokens fail closed |
| **MediaRateLimit** | Per-viewer media request budget (`MediaRateLimitMiddleware`, `pkg/gateway/routes.go:145`) applied ahead of `NFTGate` so over-budget viewers cost no chain reads |
| **Playback token / capability** | Short-lived JWT (`token_type=playback`, 60s default and ceiling) bound to wallet, content, rule version and optionally a session |
| **Access token** | Ordinary login JWT with `token_type=access`; must never pass playback validation |
| **Fail closed** | Errors and missing configuration deny access rather than allow it |
| **Safe / finalized** | Ethereum block tags used for ownership reads; `latest` is forbidden |
| **Reorg** | Chain reorganization that can invalidate a previously observed holding |
| **sigchain** | `pkg/service/sigchain` — routes signature verification to EVM (secp256k1/EIP-191) or Solana (ed25519) |
| **Anvil** | Local Foundry chain, id 31337, hosting DemoNFT, DemoERC1155 and ContentRegistry |
| **HLS** | HTTP Live Streaming; manifests (`.m3u8`) plus segments, served by `streamingsvc` |

## Core file map

```
cmd/monolith/streamgate/main.go         entry, plugin loading
pkg/plugins/auth/plugin.go              auth plugin, route registration
pkg/service/auth_wallet.go              wallet sign-in (EOA), playback tokens
pkg/service/auth_contract_wallet.go     contract-wallet (ERC-1271) sessions, lease
pkg/storage/wallet_session.go           epoch / JTI / proof-version compare
pkg/web3/signature/                     EIP-191 / EIP-712 / SIWE / EIP-1271 verification
pkg/middleware/nft_gate.go              gate, rule resolution, fail-closed policy
pkg/middleware/playback_token_auth.go   capability validation ahead of JWT
pkg/web3/nft/verifier.go                ownership, ERC-165 detection
pkg/gateway/routes.go                   the route table and middleware order
pkg/service/streamingsvc/streaming.go   manifest delivery
pkg/service/transcoding/transcoding.go  FFmpeg pipeline and worker pool
```

## Where to look

| Need | Location |
|---|---|
| Build, test, pitfalls | `CLAUDE.md` |
| Architecture deep dives | `docs/ARCHITECTURE.md`, `docs/architecture/` |
| Plan and evidence | `TRANSITION_PLAN.md` §A (active plan), §C (evidence), §D (completed mainline) |
| API contract | `docs/api/openapi.yaml` |
| Deployment | `DEPLOY.md` |
| Operations | `docs/operations/` |
| Web3 guidance | `docs/web3/` |
| Skills | `skills/INDEX.md` |
| Contracts | `contracts/src/` — `DemoNFT.sol`, `DemoERC1155.sol`, `ContentRegistry.sol`, `Study1271Wallet.sol` (ERC-1271 fixture) |
