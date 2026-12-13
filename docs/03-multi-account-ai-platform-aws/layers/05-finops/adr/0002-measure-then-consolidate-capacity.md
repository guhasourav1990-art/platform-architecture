# ADR-0002: Measure idle capacity, then consolidate with the autoscaler and flexible capacity

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
Kubernetes clusters are routinely over-provisioned: workloads request far more than they use, and static node groups hold capacity for peaks that rarely come. Teams fear trimming because the cost of an outage outweighs a saving.

## Options
1. **Ask teams to rightsize:** slow, rarely done.
2. **Fixed node groups, tuned by hand:** works until workloads change.
3. **Measure requested versus used, then run a node autoscaler that provisions to what pods need and consolidates when they leave; use flexible capacity (including spot) for tolerant workloads.**

## Decision
Option 3.
- Measure requested versus used per workload and publish the gap.
- Run a node autoscaler that picks instance types from the pending pods, consolidates underused nodes, and refreshes nodes on a schedule.
- Allow spot only for fault-tolerant workloads; keep stateful and tier-1 workloads on stable capacity.
- Protect availability with pod disruption budgets and consolidation windows.
- Fix requests at source with owners, using the measured gap as the conversation.

## Consequences
- ✅ Capacity follows demand; savings persist rather than being a one-off clean-up.
- ✅ Fewer, fuller nodes also reduce operational surface.
- ⚠️ Consolidation moves pods: require disruption budgets and graceful shutdown.
- ⚠️ Spot interruptions need diversification and tolerant workloads.
- 🔁 Revisit scheduling, topology spread and commitment coverage as the baseline stabilises.

## Verification
Cluster utilisation (requested versus used) before and after; node count versus demand; disruption and SLO-burn events during consolidation.
