# ADR-0001: Recovery tiers, a multi-AZ baseline, cross-region only where the tier justifies it

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
Treating every service as critical makes DR unaffordable. Treating none as critical makes an outage a crisis. The platform serves many products with very different needs.

## Options
1. **One DR standard for all:** simple, either too costly or too weak.
2. **Each team decides alone:** inconsistent, untested.
3. **Defined tiers with recovery targets, a platform-wide multi-AZ baseline, and cross-region protection reserved for tier 1.**

## Decision
Option 3. Three tiers (see the layer README) with target recovery time and recovery point. Every service has a tier recorded at onboarding and reviewed at least annually. The multi-AZ baseline is provided by the modules by default. Cross-region replication or standby is required for tier 1 and optional for tier 2 where the owner funds it.

## Consequences
- ✅ Spend on DR is proportionate and explainable.
- ✅ Tier is a shared language for incident severity, cost and design reviews.
- ⚠️ Tier inflation: owners ask for tier 1 by default. Show the cost of each tier with the request.
- ⚠️ Dependencies between services of different tiers must be reviewed: a tier-1 service cannot rely on a tier-3 dependency.
- 🔁 Revisit targets after each exercise with measured results.

## Verification
Every production service has a tier; exercise results compared to the target for that tier; dependency review shows no tier inversion.
