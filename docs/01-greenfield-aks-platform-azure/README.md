# 01: Greenfield Kubernetes platform on Azure: from zero to live

**Scenario (illustrative):** a consumer-scale digital platform, tens of millions of users across web and mobile, several business domains owned by separate product teams, strict availability expectations and a hard requirement to survive the loss of a region. The platform team must give product teams a safe, self-service runway on Kubernetes while keeping security, cost and reliability under control.

**Origin:** early prototyping started on Google Cloud, but the production platform was designed and built **from scratch on Azure (AKS)** and taken live. [ADR-0006](adr/0006-choosing-azure-early.md) records why choosing early was the cheap moment to choose.

This document designs the **network, compute, resilience, reliability and cost model**. It is written for Azure (AKS) with a full AWS (EKS) mapping.

## Level 0: the whole thing in two pictures

**A. How a request travels (run time)**

```mermaid
flowchart LR
    U([Users]) --> E["Edge<br/>CDN + WAF + DDoS"]
    E --> G{"Global steering<br/>priority routing"}
    G -->|"priority 1"| P
    G -.->|"priority 100<br/>(failure only)"| D
    subgraph P["Primary region"]
      direction TB
      PH["Hub<br/>gateway · firewall"] --> PA["Prod spoke<br/>AKS → data"]
    end
    subgraph D["DR region (warm standby)"]
      direction TB
      DH["Hub"] --> DA["Prod spoke<br/>scaled-down AKS → replica"]
    end
    PA -. "replication" .-> DA
```

**B. How it was built (zero to live)**

```mermaid
flowchart LR
    F["Foundation<br/>network · hub/spoke<br/>DR region"] --> PL["Platform<br/>AKS · identity<br/>policy"]
    PL --> DL["Delivery<br/>CI/CD · GitOps"]
    DL --> R["Reliability<br/>SLOs · error budgets<br/>DR tests"]
    R --> C["Cost<br/>tags · showback<br/>chargeback"]
    C --> L(["LAUNCH<br/>to millions of users"])
```

Everything below zooms into these two pictures.

## Level 1: the detailed diagrams

| # | Diagram | Zooms into |
|---|---|---|
| 1 | [Network: hub-and-spoke](diagrams/01-network-hub-spoke.md) | the "Primary region" box |
| 2 | [AKS platform](diagrams/02-aks-platform.md) | the "AKS" box |
| 3 | [DR failover sequence + tiers](diagrams/03-dr-failover.md) | the dotted DR path |
| 4 | [Delivery, reliability and cost loops](diagrams/04-delivery-reliability-cost.md) | picture B, steps Delivery → Cost |

## 1. Goals and non-goals

**Goals**
- A secure-by-default landing zone: one inspected path in, no direct internet exposure of workloads.
- Strong environment isolation (prod / non-prod) and team isolation inside clusters.
- Regional failure survivability with a defined RTO/RPO, tested regularly.
- Reliability as a measurable contract (SLOs, error budgets) rather than a slogan.
- Cost transparency per product team (showback first, chargeback when the data is trusted).

**Non-goals**
- Multi-region active-active (cost and data-consistency complexity not justified for the stated SLO; revisit per ADR-0002).
- Replacing application-level resilience (retries, idempotency, graceful degradation remain a product responsibility).

## 2. Requirements and constraints

| Quality attribute | Target (design target, not a claim of results) |
|---|---|
| Availability SLO (user-facing) | 99.9% monthly → **43.2 min** error budget |
| Regional failover | RTO ≤ 60 min, RPO ≤ 5 min for tier-1 data |
| Security | Private cluster API, workload identity, no static credentials, WAF + DDoS at the edge, egress allow-listing |
| Scalability | Node autoscaling per pool; ingress and data tier scale independently |
| Cost | Per-team attribution ≥ 90% of spend; idle capacity reviewed monthly |
| Operability | One platform team supporting many product teams → standards, guardrails and templates over tickets |

## 3. Architecture overview

```mermaid
flowchart TB
    U[Users] --> EDGE["Edge: CDN + WAF + DDoS + bot mgmt"]
    EDGE --> GLB["Global traffic steering<br/>priority routing + health probes"]

    subgraph R1["Primary region"]
      direction TB
      H1["Hub VNet<br/>App Gateway (WAF) · Firewall · Bastion · DNS"]
      M1["Management VNet<br/>ops tooling · log export"]
      subgraph S1["Spoke: prod"]
        AKS1["AKS (private)<br/>system / user / spot pools"]
        DATA1[("Managed SQL · Redis · Storage<br/>private endpoints")]
        KV1["Key Vault"]
      end
      subgraph S2["Spoke: non-prod"]
        AKS2["AKS (shared, namespaced)"]
      end
      H1 <-->|peering| S1
      H1 <-->|peering| S2
      H1 <-->|peering| M1
    end

    subgraph R2["DR region (warm standby)"]
      direction TB
      H2["Hub VNet (mirrored)"]
      subgraph S3["Spoke: prod-dr"]
        AKS3["AKS (scaled-down)"]
        DATA2[("Replicated data tier")]
      end
      H2 <-->|peering| S3
    end

    GLB -->|"priority 1"| H1
    GLB -.->|"priority 100"| H2
    H1 --> AKS1
    AKS1 --> DATA1
    DATA1 -. "geo-replication / failover group" .-> DATA2
    OBS["Central observability + security posture<br/>(metrics · logs · policy · Defender/Security Hub)"]
    R1 --- OBS
    R2 --- OBS
```

### Component walkthrough

- **Edge:** CDN with WAF, L7 DDoS and bot management absorbs the bulk of hostile and cacheable traffic before it reaches any region.
- **Global traffic steering:** DNS- or anycast-level routing with **priority** routing and health probes. Primary region carries all traffic; the DR region receives it only on failure (ADR-0002).
- **Hub VNet (per region):** the only network with a public ingress path. Contains the WAF-enabled application gateway, the centralized firewall for east-west and egress inspection, private DNS, and bastion. Spokes never expose workloads directly (ADR-0001).
- **Management VNet:** operations tooling and log export, separated so a compromised workload network cannot reach admin tooling.
- **Spokes:** prod and non-prod isolated at the network level; each has its own AKS cluster(s), a database tier reached only via private endpoints, and a Key Vault. Non-prod environments share a cluster with strong namespace isolation to control cost (ADR-0003).
- **DR spoke:** a mirrored, scaled-down prod spoke in the second region; data replicated asynchronously; compute scaled up on failover.
- **Cross-cutting:** centralized logging/metrics, policy-as-code, posture management, DDoS protection on VNets, NSGs on every subnet.

## 4. Decisions (ADRs)

| ADR | Decision |
|---|---|
| [0001](adr/0001-hub-spoke-topology.md) | Hub-and-spoke with peering and a centralized firewall |
| [0002](adr/0002-active-passive-dr-routing.md) | Active-passive DR with priority-based global routing |
| [0003](adr/0003-aks-cluster-topology.md) | AKS cluster topology, isolation and identity |
| [0004](adr/0004-slos-and-error-budgets.md) | SLOs, error budgets and the policy that gives them teeth |
| [0005](adr/0005-finops-chargeback.md) | FinOps: tagging, cost allocation, showback → chargeback |
| [0006](adr/0006-choosing-azure-early.md) | Choosing Azure early, after an initial start elsewhere |

## 5. Operating the platform

**Observability:** golden signals per service (rate, errors, latency, saturation) from Prometheus-compatible metrics; centralized logs; distributed tracing with correlation IDs; one dashboard per SLO. Alert on **symptoms (SLO burn rate)**, not causes; every page has a runbook.

**DR operations:** quarterly failover exercises (game days) per tier; runbooks automated where possible; DR region receives production-like change through the same pipeline, so it never drifts.

**Security:** private cluster API; workload identity (no secrets in pods); policy engine enforcing pod security standards, trusted registries and resource limits; egress allow-list through the firewall; secrets in the cloud key vault synced via an operator; image scanning and signed artifacts in CI.

**Cost:** see ADR-0005. Node pool strategy (system / on-demand user / spot for tolerant workloads), cluster autoscaler or node auto-provisioning, scheduled scale-down of non-prod.

## 6. Azure ↔ AWS equivalents

| Concern | Azure | AWS |
|---|---|---|
| Hub-and-spoke connectivity | VNet peering / Virtual WAN | Transit Gateway / Cloud WAN |
| Centralized inspection | Azure Firewall (or NVA) | Network Firewall / Gateway Load Balancer + appliances |
| Edge WAF + L7 | Front Door / App Gateway WAF | CloudFront + WAF / ALB + WAF |
| Global traffic steering | Traffic Manager / Front Door | Route 53 failover / Global Accelerator |
| Kubernetes | AKS | EKS |
| Pod → cloud identity | Workload Identity (federated OIDC) | IRSA / EKS Pod Identity |
| Secrets & keys | Key Vault | Secrets Manager + KMS |
| Private access to PaaS | Private Link / private endpoints | PrivateLink / VPC endpoints |
| Managed relational DB + DR | Azure SQL + failover groups | RDS/Aurora + Global Database |
| Cache | Azure Cache for Redis | ElastiCache |
| Policy-as-code | Azure Policy (+ Gatekeeper) | SCPs + Config + Kyverno/Gatekeeper |
| Posture / threat detection | Defender for Cloud | Security Hub + GuardDuty |
| Monitoring | Azure Monitor / managed Prometheus | CloudWatch / managed Prometheus |
| DDoS | DDoS Protection | Shield Advanced |

## 7. Risks, trade-offs and what I would revisit

- **Firewall as a shared choke point:** a single inspection tier concentrates throughput, cost and blast radius. Mitigate with HA, capacity tests, and a clear fast-path for trusted internal traffic; revisit cloud-native vs. appliance firewalls on throughput and operability.
- **Warm-standby cost:** the DR spoke costs money while idle. The right size is a business decision per tier (tiered RTO), not an engineering default.
- **Async replication means non-zero RPO:** the product must accept it (and reconcile) for tier-1 data.
- **Shared non-prod cluster:** cheap, but noisy-neighbor and blast-radius risk; needs quotas, network policies and a clear boundary for risky experiments.
- **Failover that is never tested is a hope, not a plan:** schedule and measure exercises; track time-to-recover as a first-class metric.
- **Revisit:** active-active for the most latency- and availability-critical services once the SLO justifies the data-consistency cost; node auto-provisioning (Karpenter-style) in place of fixed pools; a service mesh only where mTLS and traffic policy needs outweigh its operational weight.

## 8. Requirements → decisions (traceability)

| Requirement | Satisfied by |
|---|---|
| 99.9% availability SLO with an error budget | [ADR-0004](adr/0004-slos-and-error-budgets.md), [ADR-0002](adr/0002-active-passive-dr-routing.md) |
| Survive loss of a region (RTO ≤ 60 min, RPO ≤ 5 min tier 1) | [ADR-0002](adr/0002-active-passive-dr-routing.md) |
| One inspected path in; no public workloads | [ADR-0001](adr/0001-hub-spoke-topology.md) |
| Environment and team isolation | [ADR-0001](adr/0001-hub-spoke-topology.md), [ADR-0003](adr/0003-aks-cluster-topology.md) |
| Per-team cost attribution ≥ 90% | [ADR-0005](adr/0005-finops-chargeback.md) |
| Best cost and commercial terms for the cloud choice | [ADR-0006](adr/0006-choosing-azure-early.md) |

## 9. Failure modes

| What fails | How it is detected | Mitigation |
|---|---|---|
| Hub firewall saturates or fails | Latency and 5xx at the gateway; firewall health and throughput metrics | HA pair, load tests, a defined fast path for trusted traffic |
| Region outage | Multi-location health probes, sustained failure | DR runbook, warm standby ([ADR-0002](adr/0002-active-passive-dr-routing.md)) |
| Replication lag exceeds RPO | Replication-lag alert against the RPO threshold | Alert early, reduce write load, reconcile after failover |
| Noisy neighbour in shared non-prod cluster | Resource and throttling alerts per namespace | Quotas, limit ranges, network policy, ephemeral environments for risky work |
| Bad release | SLO burn-rate alert | GitOps rollback; error-budget policy freezes risky changes |
| Expired certificate or secret | Expiry monitoring | Automated rotation (cert and secrets operators) |
| Cost anomaly | Daily spend anomaly alerts, budgets | Tag enforcement, right-sizing, spot and commitment review |

## 10. Well-Architected view

| Pillar | How this design addresses it |
|---|---|
| Reliability | Warm-standby DR, SLOs with error budgets, tested failover, autoscaling |
| Security | Single inspected ingress, private clusters, workload identity, secrets in a vault, policy engine, egress allow-list |
| Cost optimization | Tagging and allocation, showback → chargeback, spot and scale-down, commercial terms driver |
| Operational excellence | GitOps, build once promote by tag, runbooks, game days, burn-rate alerting |
| Performance efficiency | Pool-per-workload-class, autoscaling, regional placement near users |
| Sustainability | Right-sizing, scale-to-zero for non-prod off-hours, fewer idle clusters via shared non-prod |
