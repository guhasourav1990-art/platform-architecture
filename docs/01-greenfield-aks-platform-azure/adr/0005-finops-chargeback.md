# ADR-0005: FinOps: tagging, cost allocation, showback → chargeback

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
Shared platforms hide who spends what. Without attribution, nobody owns cost; with crude attribution, teams distrust the numbers and chargeback becomes a political fight.

## Decision
1. **Mandatory tags enforced by policy** on every resource: `product`, `owner`, `cost-center`, `environment`. Enforced in infrastructure-as-code and by cloud policy (deny or audit), not by convention.
2. **Kubernetes cost allocation:** namespace-per-team and consistent labels let a cost allocation tool (OpenCost-style) attribute node, storage and network cost to teams based on requested/used resources.
3. **Shared cost model:** hub, firewall, observability, DR standby and platform overhead are pooled and distributed with a published rule (e.g., proportional to each team's usage), so no team is surprised.
4. **Phased maturity:**
   - **Showback first:** dashboards per team and per product, reviewed monthly; no money moves.
   - **Chargeback later:** only once tag coverage and allocation accuracy are trusted (target ≥ 90% attributed spend) and finance agrees on the rules.
5. **Levers reviewed on a cadence:** right-sizing requests and limits, spot for tolerant workloads, commitment discounts for steady baseline, off-hours scale-down for non-prod, storage lifecycle and egress paths.
6. **Guardrails:** budgets with alerts per product; anomaly detection on daily spend; idle-capacity review monthly.

## Consequences
- ✅ Teams see and own their spend; platform overhead is visible and defensible.
- ✅ Optimization becomes a routine, not a project.
- ⚠️ Shared-cost allocation will never be perfect; be transparent and consistent rather than precise.
- ⚠️ Chargeback changes behavior and politics: start with showback, earn trust, then move.
- 🔁 Revisit the allocation rule yearly as the platform and teams change.
