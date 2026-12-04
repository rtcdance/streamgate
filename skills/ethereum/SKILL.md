---
name: ethereum
description: Guidelines for StreamGate Ethereum smart contracts and Web3 security invariants using Solidity, OpenZeppelin, and Foundry (forge, anvil, cast) under contracts/.
---

# Ethereum & Foundry Development (StreamGate)

StreamGate's smart contracts live under `contracts/` and use **Foundry** (`forge`, `anvil`, `cast`) with pinned git submodules (`contracts/lib/forge-std`, `contracts/lib/openzeppelin-contracts`) — not Hardhat.

## Contracts Inventory (`contracts/src/`)

| Contract | Purpose | Key Invariants |
|---|---|---|
| `DemoNFT.sol` | ERC-721 demo gating fixture | Public mint in local Anvil (`0x6a627842`) |
| `DemoERC1155.sol` | ERC-1155 multi-token fixture | Token-ID scoped balances |
| `ContentRegistry.sol` | Platform content attestation | `onlyOwner` / platform publisher writes via Postgres outbox (`pkg/service/registry/`) |
| `Study1271Wallet.sol` | Demo/test ERC-1271 wallet fixture | Single-owner `isValidSignature(bytes32,bytes)` + `execute`; NOT audited for production |

## Non-Negotiable StreamGate Web3 Invariants

1. **Block-tag safety (`safe` / `finalized`, never `latest`)**: ownership and ERC-1271 reads must anchor to a safe/finalized block number + hash (`memory/20-security-invariants.md` S4).
2. **Strict ERC-1271 separation**: classify accounts on their server-configured chain at one pinned safe block; check exact ABI decoding and `0x1626ba7e`; never fall back to EOA recovery on revert, empty return, or bad magic value (S11).
3. **Reproducible bytecode**: keep `bytecode_hash = "none"` in `contracts/foundry.toml` so host and Docker builds produce identical runtime code; regenerate manifests after contract changes (`make contracts-manifest-anvil` or `scripts/registry-manifest.sh --rpc/--address`).
4. **Multi-RPC fallback**: every chain read must have at least two independent RPC endpoints (S10).
5. **Test-only vs production**: `ERC-4337`, `ERC-6492`, `EIP-7702`, and arbitrary Safe compatibility are explicitly out of scope.

## Commands (Foundry & Makefile)

```bash
git submodule update --init --recursive   # required before compiling contracts
make contracts-build                     # forge build
make contracts-test                      # forge test (unit + invariant tests in contracts/test/)
make contracts-gas-report                # forge test --gas-report
make contracts-deploy-anvil              # deploy DemoNFT/ContentRegistry to Anvil (chain 31337)
make contracts-manifest-anvil            # regenerate deployments/content-registry manifest
make test-anvil                          # Go Web3 integration suite with -tags anvil
```

## Security & Static Analysis

- Checks-Effects-Interactions, explicit visibility, custom errors, and `ReentrancyGuard` / OpenZeppelin primitives (`Ownable`, `AccessControl`, `ERC721`, `ERC1155`).
- Security-sensitive code in Solidity and `pkg/web3/` must carry concise comments explaining the threat / invariant.
- CI runs `Slither` static analysis, Foundry invariant tests (`invariant_NFTBalancesAndApproval`, `invariant_RegistryUniqueAndTerminalState`), and `test-anvil` inside containers.
