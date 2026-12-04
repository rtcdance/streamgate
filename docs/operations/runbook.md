# StreamGate Operations Runbook

> **Scope note:** Commands below assume a Kubernetes deployment for production incidents. The active local portfolio/acceptance stack runs via Docker Compose (`DEPLOY.md`); Kubernetes production deployment manifests exist under `deploy/k8s/` but are not deployed.

## Index

1. [PostgreSQL Recovery](#1-postgresql-recovery)
2. [RPC Provider Failover](#2-rpc-provider-failover)
3. [NFT Verification False Positive](#3-nft-verification-false-positive)
4. [Cache Stampede / Redis Down](#4-cache-stampede--redis-down)
5. [Pod Crash Loop / OOM](#5-pod-crash-loop--oom)
6. [High Latency Degradation](#6-high-latency-degradation)
7. [Post-mortem Template](#7-post-mortem-template)

---

## 1. PostgreSQL Recovery

### Symptoms
- `/health` returns 503 (database dependency unhealthy)
- Error logs: `pq: connection refused`, `pq: SSL not enabled`
- Prometheus alert: `ServiceUnhealthy` with "database" in description

### Sev
SEV-1 if both read and write paths fail. SEV-2 if only writes fail.

### Check

```bash
# 1. Check pod status and restarts
kubectl get pods -n production -l app=postgresql
kubectl describe pod -n production -l app=postgresql

# 2. Check logs
kubectl logs -n production -l app=postgresql --tail=100

# 3. Check disk space
kubectl exec -n production deploy/postgresql -- df -h /var/lib/postgresql/data

# 4. Check replication lag (if replica exists)
kubectl exec -n production deploy/postgresql -- psql -c "SELECT * FROM pg_stat_replication;"
```

### Recovery

**Case A: PostgreSQL process crashed**

```bash
# Restart the pod
kubectl rollout restart deploy/postgresql -n production

# Wait for readiness
kubectl rollout status deploy/postgresql -n production --timeout=120s

# Verify connectivity
kubectl exec -n production deploy/api-gateway -- wget -qO- http://localhost:8080/health
```

**Case B: Disk full**

```bash
# Find large tables
kubectl exec -n production deploy/postgresql -- psql streamgate -c "
  SELECT relname, pg_size_pretty(pg_total_relation_size(relid))
  FROM pg_catalog.pg_statio_user_tables
  ORDER BY pg_total_relation_size(relid) DESC LIMIT 10;"

# Clear old migration logs or temp data. If urgent:
kubectl exec -n production deploy/postgresql -- psql streamgate -c "VACUUM FULL;"
```

**Case C: Connection pool exhausted**

```bash
# Check active connections
kubectl exec -n production deploy/postgresql -- psql -c "
  SELECT state, count(*) FROM pg_stat_activity GROUP BY state;"

# Kill idle transactions older than 5 minutes
kubectl exec -n production deploy/postgresql -- psql -c "
  SELECT pg_terminate_backend(pid)
  FROM pg_stat_activity
  WHERE state = 'idle in transaction'
  AND age(now(), query_start) > interval '5 minutes';"
```

### Escalation
If disk corruption is suspected → restore from the last PostgreSQL dump (`pg_dump` / `make migrate-reset` in dev). No WAL archiving is configured, so RTO equals dump age plus restore time.

---

## 2. RPC Provider Failover

### Symptoms
- `/metrics` shows the RPC error rate climbing (nothing scrapes it in the current stack)
- Error logs: `rpc timeout`, `connection refused` for RPC calls
- Users report: NFT verification fails, wallet login times out
- Logs show repeated provider failover

### Sev
SEV-1 if all RPC providers are down (no NFT verification possible). SEV-2 if primary degrades but failover works.

### Check

```bash
# 1. Check active RPC endpoints and health
curl -s http://localhost:8080/api/v1/web3/rpc-status | jq .

# 2. Check gate decisions (returns 403/503 breakdown in /metrics; set Bearer if STREAMGATE_METRICS_TOKEN is configured)
curl -s http://localhost:8080/metrics | grep streamgate_gate_decisions_total

# 3. Direct connectivity test
curl -s -X POST https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
```

### Recovery

**Case A: Primary RPC degraded (failover is working)**

```bash
# 1. Verify failover is operational — check metrics for successful fallback
#    The system auto-scores RPC endpoints. No immediate action needed.

# 2. If auto-failover is too slow, force next preferred endpoint in config:
#    Edit config.prod.yaml or K8s ConfigMap:
#      web3:
#        chains:
#          ethereum:
#            rpc_urls:
#              - https://eth-mainnet.g.alchemy.com/v2/${ALCHEMY_KEY}
#    Then: kubectl rollout restart deploy/api-gateway -n production
```

**Case B: All RPC providers down**

```bash
# 1. Check RPC provider status pages:
#    - Infura:   https://status.infura.io
#    - Alchemy:  https://status.alchemy.com
#    - QuickNode: https://status.quicknode.com

# 2. Switch to backup RPC provider (update config):
#    Edit config.prod.yaml:
#      web3:
#        chains:
#          ethereum:
#            rpc_urls:
#              - https://eth-mainnet.public.blastapi.io
#    Then restart API gateway.

# 3. If no RPC available, consider:
#    - Running a local node (geth --syncmode=snap)
#    - Accepting degraded mode (read NFT verification from cache only)
```

### Special notes (Web3)

- The system stores `NFTAccessEntry` for up to a 60-second TTL, **but enforces a strict 5-second evidence freshness bound (`defaultMaxEvidenceAge`) on streaming manifest checks** — cached entries older than 5s trigger a fresh RPC read and block-hash re-check, and a total RPC outage fails closed (`503`) rather than serving stale cache entries past 5s (`memory/20-security-invariants.md` S3/S5).
- Cache entries are bound to `BlockNumber + BlockHash`. If the underlying chain reorganizes or advances, re-check fails closed.
- **Do not lower the block tag from `safe` to `latest`** to improve RPC responsiveness. This trades correctness for latency — see `pkg/web3/nft/verifier.go` for details.
- Cost: `eth_call` is a read-only RPC and spends no gas; the cost is latency and provider rate limits. A failover spike may indicate a retry loop, not a chain issue.

---

## 3. NFT Verification False Positive

### Symptoms
- User reports: "Someone accessed content they shouldn't have"
- Reorg detected log: `reorg detected at block N, hash changed`
- Prometheus: spike in NFT verification successes from a known suspicious address

### Sev
SEV-1 (security incident). Escalate immediately.

### Check

```bash
# 1. Check reorg detector logs
kubectl logs -n production deploy/api-gateway --tail=200 | grep reorg

# 2. Check NFT verification audit trail
kubectl logs -n production deploy/api-gateway | grep nft_verify

# 3. Verify user's current NFT ownership
curl -s http://localhost:8080/api/v1/nft/<user-address>/<contract-address>/<token-id>
```

### Investigation

```bash
# 4. Query the transaction that the reorg affected
#    Note the block number and hash from reorg detector logs
#    Compare with current canonical chain

# 5. Check if the affected blocks were "safe" or "latest" reads
#    If BlockTagSafe was used: nearly impossible to exploit via reorg
#    If latest was used: possible vector
```

### Mitigation

| Cause | Action |
|-------|--------|
| `latest` block tag in reading code | Fix to `BlockTagSafe` + deploy hotfix |
| Correct `safe` tag but RPC lag | Verify RPC supports finalized tags |
| Reorg deeper than 1 epoch | Extremely rare on Ethereum mainnet (~1/year) |

### Prevention

The multi-layer protection in place (see `pkg/middleware/nft_gate.go`):
1. `BlockTagSafe` reading — prevents 99% of reorg bypass
2. `BlockHash` cache binding — detects reorgs even within safe window
3. JWT session binding — verification result tied to session
4. Short TTL (60s) — minimizes stale cache window

---

## 4. Cache Stampede / Redis Down

### Symptoms
- Latency spikes on NFT verification endpoints
- DB connection pool exhaustion
- Prometheus: cache hit rate drops below 50%

### Sev
SEV-2 (degraded, no data loss)

### Check

```bash
# 1. Check Redis pod status
kubectl get pods -n production -l app=redis
kubectl logs -n production deploy/redis --tail=50

# 2. Check Redis memory and hit rate
kubectl exec -n production deploy/redis -- redis-cli INFO stats | grep hits
kubectl exec -n production deploy/redis -- redis-cli INFO memory

# 3. Check if cache keyspace is under pressure
kubectl exec -n production deploy/redis -- redis-cli INFO keyspace
```

### Recovery

```bash
# 1. Restart Redis (clears cache, may cause brief load spike)
kubectl rollout restart deploy/redis -n production

# 2. If restart is not possible, flush expired keys
kubectl exec -n production deploy/redis -- redis-cli MEMORY PURGE

# 3. If CPU/memory is maxed, scale Redis
kubectl scale deploy/redis -n production --replicas=3
```

### Application-level fallback

The cache module (`pkg/storage/cache.go`) uses singleflight pattern:
- Concurrent cache misses coalesce into one DB/RPC call
- If Redis is down, falls back to in-process LRU cache (limited by memory)
- If both caches fail, falls through to direct RPC/DB call with rate limiting

---

## 5. Pod Crash Loop / OOM

### Symptoms
- `kubectl get pods` shows CrashLoopBackOff
- Prometheus alert: `ServiceUnhealthy` + `kube_pod_container_status_restarts_total` rising

### Sev
SEV-2 (unless all replicas crash)

### Check

```bash
# 1. View crash reason
kubectl describe pod -n production <pod-name> | tail -20

# 2. Check previous pod logs
kubectl logs -n production <pod-name> --previous --tail=50

# 3. Check OOM
kubectl describe pod -n production <pod-name> | grep -A5 OOMKilled

# 4. Check resource usage trend
kubectl top pods -n production --sort-by=memory
```

### Recovery

**Case A: OOMKilled**

```bash
# Increase memory limit
kubectl set resources deploy/<name> -n production \
  --limits=memory=2Gi \
  --requests=memory=1Gi

# Or trigger GC earlier in Go:
# Set GOGC=50 as environment variable
```

**Case B: Panic in startup**

```bash
# 1. Read the panic trace from previous logs
kubectl logs -n production <pod-name> --previous | grep panic

# 2. Rollback to previous working version
kubectl rollout undo deploy/<name> -n production

# 3. Pin the working version
kubectl rollout history deploy/<name> -n production
```

**Case C: Liveness probe failing**

```bash
# Check probe configuration
kubectl describe deploy/<name> -n production | grep -A10 Liveness

# If too aggressive, update probe:
kubectl patch deploy/<name> -n production -p '{
  "spec":{"template":{"spec":{"containers":[{
    "name":"<container>",
    "livenessProbe":{"httpGet":{"path":"/health","port":8080},"initialDelaySeconds":15,"periodSeconds":30}
  }]}}}}'
```

---

## 6. High Latency Degradation

### Symptoms
- Latency thresholds breached (P99 > 2000ms in `/metrics`) — no automatic alerting is wired
- User reports slow page loads or video buffering
- `/metrics` histogram shows P99 above 2000ms

### Sev
SEV-2 if P95 > 2s. SEV-3 if only P99 affected.

### Check

```bash
# 1. Check service request latency histograms
curl -s http://localhost:8080/metrics | grep streamgate_service_latency_ms

# 2. Check goroutine count (leak indicator)
curl -s http://localhost:8080/metrics | grep go_goroutines

# 3. Check GC pressure
curl -s http://localhost:8080/metrics | grep go_gc_duration_seconds

# 4. Check RPC endpoint health/latency status
curl -s http://localhost:8080/api/v1/web3/rpc-status
```

### Recovery

| Cause | Check | Fix |
|-------|-------|-----|
| RPC latency spike | `/api/v1/web3/rpc-status` | failover to backup RPC |
| DB query slowdown | `pg_stat_activity` | add index / tune query |
| GC thrashing | GC duration > 10% of CPU | reduce allocation rate, increase GOGC |
| Goroutine leak | goroutine count > 100k | fix missing channel close / context cancel |
| Connection pool full | active connections = max | increase pool or add replicas |

---

## 7. Post-mortem Template

```markdown
# Post-mortem: [Title]

**Date**: YYYY-MM-DD
**Incident ID**: INC-XXX
**Severity**: SEV-[1-4]
**Duration**: [start] – [end] ([duration])
**Detected by**: [alert / user report / monitoring]
**Responders**: [names]

## Summary

[1-2 sentence summary of what happened]

## Timeline

| Time (UTC) | Event |
|------------|-------|
| HH:MM | Alert fired: [alert name] |
| HH:MM | Responder acknowledged |
| HH:MM | Initial assessment: [finding] |
| HH:MM | Mitigation applied: [action] |
| HH:MM | Service restored |
| HH:MM | Monitoring confirmed healthy |

## Root Cause

[What was the underlying cause? 3-5 sentences max.]

## Impact

- **Users affected**: [count or percentage]
- **Requests failed**: [count]
- **Error budget consumed**: [% of the monthly 0.1% availability budget]
- **RPC costs incurred**: [estimated cost]

## Action Items

| Priority | Action | Owner | Ticket |
|----------|--------|-------|--------|
| P0 | [immediate fix] | @name | #123 |
| P1 | [prevention] | @name | #124 |
| P2 | [monitoring improvement] | @name | #125 |

## Lessons Learned

### What went well
- [ ]

### What went wrong
- [ ]

### What to improve
- [ ]

## Follow-up

- [ ] Post-mortem reviewed by team
- [ ] Action items triaged in sprint planning
- [ ] SLO adjustment considered (if recurring)
```
