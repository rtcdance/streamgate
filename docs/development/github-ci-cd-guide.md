# GitHub CI/CD Pipeline Guide

> Verified 2026-12-04 against `.github/workflows/` on `master`. If a workflow changes,
> update this file in the same change — do not describe pipelines that do not exist.

## Workflows

| File | Trigger | Purpose |
|---|---|---|
| `ci.yml` | push to `master`/`main`, PRs, `workflow_dispatch` | Primary gate: lint, tests, contracts, build, security scan, Anvil, Docker acceptance, candidate manifest, evidence, publishable check |
| `build.yml` | reusable (`workflow_call`) + push/tags via callers | Builds monolith/transcoder/microservice images, Trivy-scans them, retains scanned candidates in GHCR |
| `test.yml` | `workflow_dispatch` / `workflow_call` from `ci.yml` | Comprehensive test suite (`test-suite` job) |
| `deploy.yml` | `workflow_dispatch` | Resolves a target, deploys via Docker Compose or Kubernetes (dormant unless a target is configured) |
| `release-please.yml` | push to `master` / `workflow_dispatch` | Conventional-commit release PRs and version tags |
| `release-validation.yml` | `workflow_dispatch` / `workflow_call` | Same-artifact release smoke/compat/rollback drills |
| `auto-fix.yml` | scheduled / manual | Mechanical fix-ups; never merges security-relevant changes |
| `acceptance-controller-diag.yml` | manual | Read-only post-mortem diagnostics for a failed acceptance controller |
| `runner-health.yml` | manual (admins) | Read-only Docker daemon & host health probe for self-hosted runner |
| `runner-start-docker.yml` | manual (admins) | Starts Docker Desktop on the self-hosted macOS runner after reboot |

## `ci.yml` jobs (16 jobs)

| Job | What it does |
|---|---|
| `lint` | `golangci-lint` (`make lint`) |
| `test-go` | Unit/integration tests with `-race`; 60% coverage floor |
| `test-contracts` | Foundry contract tests & Slither static analysis |
| `build` | All 11 binaries (monolith + 9 microservices + `cmd/learn`) |
| `security` | Security scan (`gosec` / Trivy family) |
| `test-anvil` | Anvil-backed Web3 integration suites (`-tags anvil`) |
| `test-suite` | Calls `test.yml` same-SHA end-to-end suite |
| `candidate` | Assembles frozen candidate manifest & build identity |
| `docker` | Same-SHA Docker stage checks |
| `durability` | Durable fault & crash-recovery verification |
| `ops` | Migrations, ops isolation, readiness/draining checks |
| `perf` | Load matrix & fixed-reference p95 comparison |
| `acceptance` | Runs `VERIFY_STAGE=all` controller DAG on acceptance runner |
| `manifest` | Verifies candidate gate index and artifact provenance |
| `evidence` | Bundles & validates signed/hashed CI evidence |
| `publishable` | Final promotion gate (requires raw outer exit 0 and all upstream gates) |

Operations notes:

- `concurrency` cancels superseded runs on the same ref — a rapid push kills the in-flight run, so always cite a specific CI `run id`.
- Non-PR runs retain scanned candidates in GHCR (`packages: write`); fork PRs scan identical bytes without pushing.
- Runner selection honors `vars.STREAMGATE_LINUX_RUNNER` / `vars.STREAMGATE_ACCEPTANCE_RUNNER` (`streamgate-mac-01` for self-hosted Mac); otherwise hosted `ubuntu-latest`.
- `workflow_dispatch` accepts `mutex_takeover` to recover from a stale acceptance daemon lock (refused if containers from the previous owner are still running).

## Rules

- Acceptance evidence comes from CI or the Docker stack, never a host build. Cite the run id or commit hash; the authoritative log lives in `TRANSITION_PLAN.md` §C / §10.
- A PR must pass build + lint + test; do not merge on a local green run alone.
- **Push only when asked** — every push triggers CI and cancels any running pipeline on the same branch.
- Extend existing `ci.yml` jobs rather than creating duplicate pipelines.
