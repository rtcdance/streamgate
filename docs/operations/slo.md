# Service Level Targets

StreamGate runs as a single-operator portfolio deployment, not a staffed service.
These are **targets verified manually**, not SLOs backed by automated measurement:
no Prometheus scraping, no paging and no error-budget automation is wired
(the alert-rule files under `config/alerts/` are retained but nothing evaluates them).

## Targets

| Area | Indicator | Target | How it is checked |
|------|-----------|--------|-------------------|
| API availability | 5xx rate on `/api/v1/*` | < 0.1% | `scripts/fullchain-acceptance.sh` (all checks) + `scripts/verify-deploy.sh` (8 checks) |
| Media latency | manifest + segment P99 | < 2000ms on the local stack | `h5-demo` timing panel, `/metrics` histograms |
| NFT verification | successful verification rate | ≥ 99.5% | acceptance suite; RPC failover exercised per chain read |
| Cache | NFT access cache hit rate | > 85% in steady playback | `/metrics` counter ratio after a demo run |
| Authorization correctness | gate regressions | 0 | `make test`; CI run id recorded in `TRANSITION_PLAN.md` §C |

## Operating rules

- **Measure with Docker or CI, never a host build.** Quote the run id or commit hash.
- A target breach is investigated ad hoc (see [runbook.md](runbook.md)); there is no
  automated alerting.
- Capacity numbers from fixed-budget local runs are **not** production capacity claims.
- Excluded endpoints: `/health`, `/ready`, `/metrics` (internal), 429s and 404s
  (client errors, not service failures).

## Related

- [runbook.md](runbook.md) — incident procedures
- [monitoring.md](monitoring.md) — what is actually deployed for observability
- `TRANSITION_PLAN.md` §C — acceptance evidence
