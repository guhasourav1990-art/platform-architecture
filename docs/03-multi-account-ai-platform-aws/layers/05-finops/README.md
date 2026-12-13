# Layer 5: FinOps

**One sentence:** make cost visible to the people who cause it, make waste a platform default to remove rather than a hunt, and keep every environment and shared service attributable to a product and an owner.

## The story in three beats

1. **Attribution first.** Every resource carries the same tags, enforced by the module library and checked in CI, so a bill can be split by product, environment and owner.
2. **Waste is found by measurement, then removed by automation.** Cluster capacity utilisation exposes over-provisioning; a node autoscaler that consolidates and uses cheaper capacity turns that finding into a lasting saving.
3. **Cost shows up before the change, not after.** Estimates appear on the PR and in the AI orchestrator's response, so the cheapest design is also the easiest to see.

## Adoption phases

**Foundation**: build first; everything else depends on it. **Next**: add once the foundation is in use. **Later**: when scale, risk or regulation justifies the cost. This is a suggested order for adopting the pattern, not a report on any organisation.

| Capability | Phase |
|---|---|
| Mandatory tags stamped by default through the IaC provider configuration and modules | Foundation |
| Organisation tag policy and an independent tag-coverage audit | Later |
| Per-namespace and per-workload cost allocation inside clusters | Later |
| Cluster capacity review: requested versus used | Foundation |
| Node autoscaling with consolidation, starting with the largest cluster; spot capacity for non-production | Next |
| The same autoscaler configuration and disruption rules on every cluster | Later |
| Ephemeral environments expire automatically (layer 7) | Foundation |
| Daily cost review catching anomalies, and the high-yield fixes in section 3 | Foundation |
| Commitment (savings plan) management with an owner | Later |
| Per-product budgets and anomaly alerts routed to owners | Later |
| Cost estimate posted on every infrastructure PR | Later |
| Showback reports per product, then chargeback by agreement | Later |
| Commitment coverage targets reviewed monthly | Later |
| Idle-resource and storage-lifecycle sweeps | Later |
| Cost per request or per tenant for the AI orchestrator | Later |

## 1. The cost loop

```mermaid
flowchart LR
    TAG["Tags stamped by modules<br/>checked in CI"] --> VIS["Visibility<br/>account · namespace · workload"]
    VIS --> FIND["Findings<br/>idle · oversized · unattached"]
    FIND --> ACT["Action<br/>consolidate · rightsize · expire · commit"]
    ACT --> TAG
    EST["Estimate on the PR"] -.-> TAG
    BUD["Budgets and anomaly alerts"] -.-> VIS
```

## 2. Where cost is controlled in the platform

| Place | Lever |
|---|---|
| Module library (layer 1) | Cost-sensible defaults; mandatory tags |
| Shared services (layer 1 catalogue) | Shared, right-sized capacity instead of one per team |
| Clusters (layer 2) | Requests and limits reviewed; autoscaler consolidation |
| Observability (layer 3) | Log volume is often the largest line; see ADR-0002 there |
| Ephemeral environments (layer 7) | Time-to-live and small footprints |
| Commitments | Coverage managed centrally for steady baseline |

## 3. Where cloud bills usually leak

Most savings on a platform like this come from a few unglamorous fixes found by reading the bill, not from a large programme. These are the common ones:

| Finding | Lesson |
|---|---|
| A per-resource charge (for example, per certificate or per secret) quietly multiplies with scale | Review the daily bill; cost anomalies are visible within a day |
| Applications read object storage through a NAT gateway, which charges per GB processed; a free gateway endpoint removes most of that line item | **A network path is a cost decision** |
| A self-run proxy fleet for ingress costs more than a managed load balancer once operations are counted | Managed is often cheaper once operations are counted |
| Nodes sized up "to be safe" | Measure requested versus used before you buy capacity |
| Container registries without lifecycle rules keep every image forever | Retention rules are free money |
| Duplicate estates and licensed engines where an open alternative exists | Consolidation and licensing matter at scale |

## 4. Ownership model

- Platform owns the tooling, tag contract and shared-service cost.
- Product teams own their service-level spend and respond to anomalies.
- Showback first (visibility without billing friction), then chargeback once the numbers are trusted.

## 5. Failure modes

| What fails | How it is detected | Mitigation |
|---|---|---|
| Untagged resources | Tag compliance scan; CI static check | Block in CI; remediate by owner discovery |
| Autoscaler consolidation causes disruption | Pod disruption metrics, SLO burn | Disruption budgets, windowed consolidation, stateful workloads excluded |
| Spot capacity reclaimed | Interruption events | Spot only for tolerant workloads, diversified instance types |
| Cost data trusted too early | Reconciliation against the bill | Validate allocation monthly before chargeback |
| Savings commitments over-bought | Utilisation of commitments | Commit to the steady baseline only |

## 6. Decisions

| ADR | Decision | Status |
|---|---|---|
| [0001](adr/0001-tag-contract-and-attribution.md) | A mandatory tag contract enforced in modules and CI; attribution before chargeback | Accepted |
| [0002](adr/0002-measure-then-consolidate-capacity.md) | Measure idle capacity, then use autoscaler consolidation and flexible capacity to remove it | Accepted |
