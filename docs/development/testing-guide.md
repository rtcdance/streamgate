# StreamGate Testing Guide

> **Last Verified**: 2026-12-04 @ `master` · **Authoritative Acceptance**: Docker / CI (`make verify-docker` + `.github/workflows/ci.yml`), never host builds alone.

---

## 1. Test Layout & Categories

Most Go unit tests live beside their implementation (`pkg/**/*_test.go`). Cross-package, chain-tagged, load, and acceptance harnesses live under `test/`, `contracts/test/`, `scripts/cd/`, and `scripts/h5-demo-acceptance/`:

| Category | Location | Build Tag / Runner | Purpose |
|---|---|---|---|
| **Package unit** | `pkg/**/*_test.go`, `test/unit/` | default (`make test`) | Auth, signature/ERC-1271, NFT gate, streaming, transcoding, upload, storage |
| **Cross-package integration** | `test/integration/` | default + `anvil` | Service, DB/Redis, gating rule isolation, middleware |
| **Anvil chain integration** | `test/integration/**/*_anvil_test.go`, `test/integration/web3/anvil_test.go` | `-tags anvil` (`make test-anvil`) | Real EVM chain: EOA & ERC-1271 login, pinned `safe`/`finalized` evidence, reorg, RPC failover |
| **Testnet diagnostics** | `test/integration/web3/testnet_test.go` | `-tags testnet` (`make test-testnet`) | Sepolia RPC reachability / diagnostic checks (requires `SEPOLIA_RPC`) |
| **E2E & regression** | `test/e2e/` | default / stack | End-to-end flows (`auth_flow`, `upload_flow`, `transcoding_flow`, `wallet_auth`, `web3_integration`) |
| **gRPC / parity harnesses** | `test/grpcparity/`, `test/walletgrpc/` | standalone / `verify-docker` | HTTP/gRPC authorization parity and contract-wallet lease revocation bounds |
| **Security & benchmarks** | `test/security/`, `test/benchmark/`, `test/performance/` | default / `-bench` (`make bench`) | Security audits and single-host micro-benchmarks (not capacity proof) |
| **Authorized-media load** | `test/load/` | `-tags load` (`verify-docker` `perf`) | Multi-viewer HLS + NFT gate load matrix against a live stack |
| **Smart contracts** | `contracts/test/` | Foundry (`make contracts-test`) | Solidity unit and invariant tests (`Study1271Wallet`, `DemoNFT`, `DemoERC1155`, `ContentRegistry`) |
| **H5 & CD harness** | `scripts/h5-demo-acceptance/`, `scripts/cd/test_*` | Node / `python3 -m unittest` | Playwright H5 smoke (`make h5-demo-acceptance`) and CI/extension verification suites |

---

## 2. Running Tests

### Fast host pre-checks (NOT acceptance evidence)

```bash
# Unit & integration with race detector + HTML coverage report
make test

# CI coverage gate (enforces 60% floor across unit packages)
make test-ci

# Anvil-backed Web3 integration suites (needs Foundry `anvil` + `forge`)
make contracts-test
make test-anvil

# Benchmarks
make bench
```

### Targeted Go invocations

```bash
go test -race -v ./pkg/service -run TestAuthWallet
go test -race -v ./pkg/middleware -run TestNFTGate
go test -race -tags anvil -v ./test/integration/web3/...
```

### Authoritative Docker & CI acceptance (`VERIFY_STAGE`)

Acceptance evidence comes from containerized runs via `scripts/verify-docker.sh`:

```bash
# Single stage (works on a dirty checkout during development)
VERIFY_STAGE=unit make verify-docker
VERIFY_STAGE=chain,durability,media make verify-docker

# Full 9-stage DAG (requires a clean checkout and desktop-local / native-linux capacity)
# Stages: unit -> chain -> durability -> ops -> faults -> media -> recovery -> perf -> release
make verify-docker
```

---

## 3. Conventions & Tooling

- **Module path**: `github.com/rtcdance/streamgate` (Go `1.26.0`).
- **Assertions & Mocks**: `github.com/stretchr/testify` for assertions; `go.uber.org/mock` (`make mocks` / `go generate ./...`) for mocks placed beside their interfaces (there is no `test/mocks/` directory).
- **Test style**: Table-driven tests preferred (`Test<Function>_<Scenario>`), always run with `-race`.
- **No silent skips in default CI**: Chain- or stack-dependent tests carry explicit build tags (`anvil`, `testnet`, `load`); security regressions must fail cleanly if the underlying guard is removed.
- **Boundary on capacity numbers**: Host benchmarks (`test/benchmark/`) and Mac `desktop-local` runs measure fixed-budget single-host behavior, not production capacity.
