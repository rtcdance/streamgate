# GitHub CI/CD Pipeline Guide

> Verified 2026-11-30 against `.github/workflows/` @ `55455f3c`. If a workflow changes,
> update this file in the same change — do not describe pipelines that do not exist.

## Workflows

| File | Trigger | Purpose |
|---|---|---|
| `ci.yml` | push to `master`/`main`, PRs, `workflow_dispatch` | The gate: lint, tests, contracts, build, security scan, Docker, acceptance candidate |
| `build.yml` | reusable (`workflow_call`) + push/tags via callers | Builds monolith/transcoder/microservice images, Trivy-scans them, retains the scanned candidate in GHCR |
| `deploy.yml` | `workflow_dispatch` | Resolves a target, then deploys via Docker Compose or Kubernetes, then reports |
| `release-please.yml` | push to `master` | Conventional-commit release PRs and tags |
| `auto-fix.yml` | scheduled/manual | Mechanical fix-ups (formatting); never merges security-relevant code |
| `acceptance-controller-diag.yml` | manual | Diagnostics for the Mac acceptance controller |

## `ci.yml` jobs

| Job | What it does |
|---|---|
| `lint` | golangci-lint (`make lint`) |
| `test-go` | Unit/integration tests with `-race`; 60% coverage floor |
| `test-contracts` | Foundry contract tests |
| `build` | All 11 binaries (monolith + 9 services + `cmd/learn`) |
| `security` | Security scan (Trivy/gosec family) |
| `test-anvil` | Anvil-backed Web3 integration suites |
| `test-suite` | Same-SHA end-to-end gate |
| `candidate` | Acceptance capsule frozen for the commit |
| `docker` | Image build and compose-stack checks |

Notes that matter operationally:

- `concurrency` cancels superseded runs on the same ref — a rapid second push kills the
  first run, so quote the run id you actually want to cite.
- Non-PR runs retain the scanned candidate in GHCR (`packages: write`); fork PRs scan the
  same bytes but never push.
- Runner selection honors `vars.STREAMGATE_LINUX_RUNNER` (the Mac acceptance runner is
  `streamgate-mac-01`); otherwise `ubuntu-latest`.
- `workflow_dispatch` accepts `mutex_takeover` to release a stale acceptance daemon lock;
  it is refused while the owning run still has containers up.

## Rules

- Acceptance evidence comes from CI or the Docker stack, never a host build. Cite the
  run id or commit hash; the record lives in `TRANSITION_PLAN.md` §C.
- A PR must pass build + lint + test; nobody merges on a local green run alone.
- Push only when asked — every push cancels the previous run.
- Never add a workflow that duplicates `ci.yml` coverage; extend the existing jobs.
