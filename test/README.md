# StreamGate Test Suite

Tests are organized by category, and acceptance evidence comes from CI or the Docker
stack — never a host build alone. See `CLAUDE.md` → Testing for the project rules and
`docs/development/testing-guide.md` for the long-form guide.

## Layout

```
test/
├── e2e/          # End-to-end suites by scenario (auth, upload, full flow, web3)
├── integration/  # Integration suites by feature (auth, content, gating, middleware,
│                 # models, streaming) + *_anvil_test.go (build tag `anvil`)
├── unit/         # Cross-package unit suites (auth, nft, postgres, redis)
├── performance/  # Component benchmarks with assertions (make bench)
├── security/     # Security audit checks
├── load/         # Authorized-media load harness and live test (build tag `load`)
├── benchmark/    # Go benchmarks for API, auth, content, storage, web3
├── grpcparity/   # HTTP/gRPC parity harness and credential fixtures
├── walletgrpc/   # Wallet gRPC client harness
├── testutil/     # Profile guard and shared test utilities
├── fixtures/     # JSON test data
└── helpers/      # Shared setup, assertions, fixtures
```

Most unit tests live beside the code (`pkg/**/*_test.go`); `test/unit/` holds the
cross-package ones.

## Running

```bash
make test           # all tests, -race, coverage HTML
make test-ci        # CI mode with the 60% coverage floor
make test-anvil     # Foundry/Anvil Web3 integration tests (tag `anvil`)
make test-testnet   # Sepolia tests (tag `testnet`, needs SEPOLIA_RPC)
make bench          # benchmarks

go test -v ./test/e2e/...                    # one category
go test -run TestAuthFlow ./test/e2e/        # one test
go test -tags anvil ./test/integration/...   # tagged suite
```

Anvil suites need a local chain (`make contracts-deploy-anvil`) or the Docker stack.
Testnet suites never run in default CI.

## Conventions

- `testify` assertions; Mocks are generated with `uber/mock` (`make mocks` /
  `go generate ./...`) and live beside their interfaces — there is no `test/mocks/` tree.
- Table-driven tests preferred; names follow `Test<Function>_<Scenario>`.
- `-race` is always on in the Makefile targets.
- Any test that cannot run in default CI must either carry a build tag (`anvil`,
  `testnet`, `load`) or be deleted — no permanently skipped cases.

## What these suites do not prove

- `test/benchmark` and scheduler-simulation tests measure single-machine behavior, not
  QPS or playback concurrency (see `TRANSITION_PLAN.md` SG-07).
- Real authorized-media load lives in `test/load/` (tag `load`) and needs a running stack.
- Capacity numbers from a fixed-budget Mac run are not production claims.

## CI

GitHub Actions runs build, lint, unit/integration tests with the 60% coverage floor,
and Trivy scans inside containers. Quote the CI run id or commit hash when citing
evidence; the acceptance record lives in `TRANSITION_PLAN.md` §C.
