# ADR-0002: Rebuild the platform from code; focus effort on data and replicated dependencies

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
Infrastructure is defined in Terraform and delivered by GitOps, so compute and configuration are reproducible. State that cannot be regenerated is different: databases, queues, identity data, secrets and the artefacts needed to rebuild (registry images, infrastructure state).

## Options
1. **Warm standby of everything:** fast, expensive, doubles drift risk.
2. **Backups only, rebuild everything on demand:** cheap, slow for stateful tiers.
3. **Rebuild stateless layers from code on demand; replicate or back up the stateful and dependency layers according to tier.**

## Decision
Option 3. The foundation, platform and application layers are recreated from Git. Effort and money go to: databases (replicas or restorable backups), streaming data for critical topics, secrets, the container registry, and infrastructure state, each replicated cross-region according to tier. Caches are treated as rebuildable. Dependencies that would stop a rebuild (registry, state, secrets, DNS, identity) are explicitly listed and replicated before they are needed.

## Consequences
- ✅ Recovery stays reproducible and drift-free because it uses the normal path.
- ✅ Cost concentrates where it buys recovery.
- ⚠️ The rebuild path must be exercised, or a missing dependency appears during the event.
- ⚠️ Replication has its own consistency and lag characteristics: set the data-loss expectation per tier.
- 🔁 Revisit warm standby for tier-1 services whose recovery time target the rebuild path cannot meet.

## Verification
Exercise demonstrates a rebuild from code in the recovery region; list of replicated dependencies is current; restore and promotion steps are timed.
