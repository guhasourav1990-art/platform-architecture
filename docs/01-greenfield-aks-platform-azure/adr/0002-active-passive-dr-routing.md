# ADR-0002: Active-passive DR with priority-based global routing

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
The platform must survive the loss of a region. The business accepts a bounded recovery time (RTO ≤ 60 min for tier-1) and bounded data loss (RPO ≤ 5 min), but not the cost and data-consistency complexity of running every service active-active.

## Options considered
| Option | Pros | Cons |
|---|---|---|
| Backup/restore only | Cheapest | RTO of hours; untested restores are fragile |
| Pilot light | Low cost | Slow to scale; many moving parts at failover |
| **Warm standby (active-passive)** | Fast recovery, moderate cost, testable | Idle spend; replication lag → non-zero RPO |
| Active-active | Best availability and latency | Hardest data consistency; highest cost and operational load |

## Decision
**Warm standby.** A mirrored prod spoke in a second region runs a scaled-down cluster and a replicated data tier. Global traffic steering uses **priority routing with health probes**: primary at priority 1, DR at a much lower priority. Data tier uses managed geo-replication / failover groups.

Failover is **semi-automated**: health probes remove the primary from rotation, but promoting the data tier and scaling the DR compute is a runbook step (scripted, rehearsed) to avoid split-brain from false positives.

## Consequences
- ✅ Meets the stated RTO/RPO at a fraction of active-active cost.
- ✅ The DR path is exercised regularly through game days; drift is prevented by deploying to DR through the same pipeline.
- ⚠️ RPO is not zero: products must tolerate and reconcile replication lag.
- ⚠️ DNS-level steering is bounded by TTLs and client caching; keep TTLs low and test real client behavior.
- ⚠️ Idle DR cost needs a conscious per-tier decision (tiered RTO: tier 1 < 1 h, tier 2 < 4 h, tier 3 < 24 h).
- 🔁 Revisit active-active for the few services whose SLO cannot be met otherwise.

## Verification
Quarterly failover exercise per tier; measure time-to-detect, time-to-decide and time-to-recover; feed results into the error-budget review (ADR-0004).
