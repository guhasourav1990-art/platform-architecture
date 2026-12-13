# Layer 6: Disaster recovery

**One sentence:** not every service deserves the same recovery, so services are placed in tiers with explicit recovery targets, a multi-AZ baseline for all and cross-region protection for the most critical, and the plan is proven by regular tests rather than assumed.

## The story in three beats

1. **Because everything is code, the platform is rebuildable.** Accounts, networks, clusters and add-ons come from Terraform and GitOps, so recovering a region is mostly re-running pipelines. The hard part, and the focus of this layer, is **data**.
2. **Tiers turn "how much resilience?" into a business conversation.** Cost scales with the tier, so each service owner chooses deliberately.
3. **Untested DR is a hope.** The standard says recovery is exercised on a schedule. First drills find gaps in every layer (section 4), so a platform's first timed drill is a milestone in its own right.

## Recovery tiers (design targets)

| Tier | Typical services | Recovery time objective | Recovery point objective | Protection |
|---|---|---|---|---|
| T1 | Customer-facing, revenue-critical, identity | under 1 hour | under about 15 minutes | Warm standby in the recovery region; exercised quarterly |
| T2 | Important internal and supporting | under 4 hours | about 1 hour | Pilot light (data replicated, compute started on demand); exercised twice a year |
| T3 | Non-critical, rebuildable | under 24 hours | up to 24 hours | Backup and restore; exercised yearly |

Containerised products default to tier 1 unless the owner argues otherwise.

Targets are starting points set per service with its owner, not guarantees.

## Adoption phases

**Foundation**: build first; everything else depends on it. **Next**: add once the foundation is in use. **Later**: when scale, risk or regulation justifies the cost. This is a suggested order for adopting the pattern, not a report on any organisation.

| Capability | Phase |
|---|---|
| Multi-AZ baseline for clusters and stateful services | Foundation |
| Written DR standard: tiers, targets, strategy and exercise cadence per tier | Foundation |
| Platform defined as code (accounts, network, clusters, add-ons), which is the rebuild path | Next |
| Learn from failover drills: the common gaps in section 4 become the first exercise's checklist | Foundation |
| Tier assigned and DR implemented for each product | Later |
| Cross-region replication of data, registry, secrets and state | Later |
| First timed DR exercise on this platform | Later |
| Backup restore tests automated and reported | Later |
| Per-service runbooks linked from alerts | Later |
| Registry, state and secrets replicated cross-region as a documented set | Later |
| Measured recovery time versus target after each exercise, trended | Later |
| Chaos and failure-injection in non-production | Later |

## 1. What it takes to recover a region

```mermaid
flowchart TB
    DECL["Declare event · pick the tier to recover"] --> FOUND["1. Foundation<br/>state · identity · network (from code)"]
    FOUND --> PLAT["2. Platform<br/>clusters · GitOps hub · add-ons (from Git)"]
    PLAT --> DATA["3. Data<br/>promote replica or restore backup"]
    DATA --> APPS["4. Applications<br/>GitOps syncs services of the tier"]
    APPS --> EDGE["5. Traffic<br/>shift routing · verify SLOs"]
    EDGE --> REV["6. Review<br/>record time vs target · update the plan"]
```

Steps 1, 2 and 4 are automated by the layers before this one. Steps 3 and 5 are where the time goes, so they are practised.

## 2. Protection by component

| Component | T1 | T2 | T3 |
|---|---|---|---|
| Infrastructure state | Versioned, replicated cross-region | Versioned | Versioned |
| Container registry | Replicated cross-region | Rebuild or restore | Rebuild |
| GitOps hub and clusters | Standby or fast rebuild from Git | Rebuild from Git | Rebuild from Git |
| Relational databases | Multi-AZ plus cross-region replica | Multi-AZ plus cross-region snapshots | Snapshots |
| Caches | Multi-AZ replicas; treated as rebuildable data | Rebuildable | Rebuildable |
| Streaming | Multi-AZ plus cross-region replication of critical topics | Multi-AZ | Multi-AZ |
| Secrets | Replicated cross-region | Replicated | Recreated from source |
| Identity providers | Highly available, documented fallback | Highly available | Rebuild |

## 3. Exercises

1. **Game day each quarter** for one tier-1 scenario, run against a non-production copy first, then on a planned production window when ready.
2. **Backup restore tests** run automatically; a restore that cannot be verified counts as a failed backup.
3. **Record** start, steps, blockers and elapsed time; compare with the target; open fixes.
4. **Rotate scenarios**: region loss, bad deployment, data corruption, identity outage, accidental deletion.

## 4. What failover drills commonly surface

A first failover drill usually meets its time target and still surfaces many gaps. These are the common ones, and they make a good checklist for a platform's first exercise:

| Gap | Lesson |
|---|---|
| Applications still point at the primary database, message bus or cache | Configuration must follow the active region, not be hard-coded |
| A small dependency, such as a cache, does not exist in the recovery region | Inventory every dependency, including the small ones |
| The recovery database is sized for cost and falls over under real load | Size the standby for real load, not for cost |
| A bulk data warm-up step fails | Test the warm-up path, not only the failover |
| Failback leaves applications running on the recovery database | **Plan the way home** as carefully as the way out |

## 5. Failure modes of the plan itself

| What fails | How it is detected | Mitigation |
|---|---|---|
| Backups exist but do not restore | Automated restore tests | Treat failing tests as incidents |
| Recovery depends on the failed region | Dependency review in each exercise | Replicate or relocate: registry, state, secrets, DNS |
| Runbook out of date | Exercise findings | Runbooks reviewed after every exercise |
| Tier assignment stale | Annual and on-change review | Tier is part of service onboarding |
| Human knowledge concentrated in a few people | Exercise participation tracking | Rotate who leads |

## 6. Decisions

| ADR | Decision | Status |
|---|---|---|
| [0001](adr/0001-recovery-tiers-and-multi-az-baseline.md) | Recovery tiers with a multi-AZ baseline and cross-region only where the tier justifies it | Accepted |
| [0002](adr/0002-rebuild-from-code-and-replicate-the-hard-parts.md) | Rebuild the platform from code; spend effort on data and the replicated dependencies | Accepted |
