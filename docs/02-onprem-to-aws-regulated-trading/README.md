# 02: On-premises to AWS for a regulated trading platform

**Scenario (illustrative):** an acquired trading platform runs on on-premises bare-metal virtualization. Several products share the estate, and each runs a different mix of workloads: containerizable services, vendor and middleware applications, simple web apps, file transfer and search. The platform is regulated, so auditability, change control and access separation are not optional. The goal is **not** to move servers; it is to land everything on a modern, standardized cloud platform without losing control of the legacy estate along the way.

> Design targets and patterns only. Nothing here describes a specific organization's systems, and no results or metrics are claimed.

## Goals and non-goals

**Goals**
- Every product lands on one of a few **standard paths**, on shared accounts, modules and pipelines.
- **No unplanned outage** during migration, and every cutover can be reversed until legacy is decommissioned.
- Regulators and auditors can see **who changed what, when, and with whose approval** for every production change.
- The legacy estate is **retired**, not kept as a permanent second platform.

**Non-goals**
- Re-architecting application code during the move. Workloads are re-platformed (containerized or re-hosted on a standard path), not rewritten.
- Lift-and-shift of individual servers as an end state. A server that does not fit a path is an exception with an owner and a deadline.
- Multi-region active-active. Recovery tiers are set per workload; see [system design 01](https://github.com/guhasourav1990-art/system-design/blob/main/01-multi-region-failover.md).

## Requirements and constraints

| Type | Requirement or constraint | Design consequence |
|---|---|---|
| Regulatory | Separation of duties between people who build and people who approve production changes | Separate prod and non-prod accounts and roles; protected branches with required reviewers |
| Regulatory | Change and access evidence retained and reviewable | Immutable pipeline logs, organization-wide audit trail, gate records kept with the change |
| Availability | Trading hours are fixed; cutovers only in agreed windows | Cutover runbook sized to fit a window, with a tested rollback inside the same window |
| Data | Relational data cannot be lost or diverge silently | Continuous replication during parallel run, reconciliation (counts and checksums) before cutover |
| People | Product teams have different skills and release habits | Standard paths and reusable workflows, so teams adopt a default instead of designing their own |
| Commercial | Running two estates in parallel doubles cost | Time-boxed overlap per wave, with explicit exit criteria |

## Level 0: two pictures

**A. Migration strategy: parallel run, then cutover**

```mermaid
flowchart LR
    L["LEGACY PLATFORM<br/>on-prem, stays live"] --> B1
    B1["Build AWS target<br/>landing zone"] --> B2["Classify workloads<br/>pick a standard path"]
    B2 --> B3["Migrate in waves<br/>dev → stage → prod-like"]
    B3 --> B4{"Readiness gates<br/>parity · performance · controls"}
    B4 -->|"pass"| B5(["CUTOVER<br/>with sign-off"])
    B4 -->|"fail"| B3
    B5 --> B6["Cooling-off period"] --> B7["Decommission legacy"]
    B5 -.->|"rollback path<br/>until decommission"| L
```

**B. Modernized delivery platform**

```mermaid
flowchart LR
    E["Engineer"] --> GH["GitHub<br/>protected branches · signed commits"]
    GH --> CI["CI: build · test · scan"]
    CI --> REG[("Container registry")]
    CI --> GOPS["GitOps repo"]
    GOPS --> ARGO["ArgoCD"] --> EKS["EKS<br/>prod and non-prod accounts"]
    GH --> TF["Terraform workflow"]
    TF --> OIDC["OIDC federation<br/>no long-lived keys"] --> AWS["AWS accounts<br/>VPC · IAM · EKS · data"]
```

## Level 1: workload types and the shared standards

The hard part of a multi-product estate is that **no two products look alike**. The answer is a small set of *standard paths*, one per workload type, all sitting on the same shared standards. See [diagram 1](diagrams/01-workload-types-and-standards.md).

| Workload type | Standard path | Why |
|---|---|---|
| Stateless services | EKS + GitOps | Fast, uniform delivery and scaling |
| Vendor / legacy middleware | EC2 (auto scaling, golden image, config as code) | Not container-friendly; still repeatable |
| Simple web apps | Elastic Beanstalk (managed platform) *(illustrative path)* | Less to operate where Kubernetes is overkill |
| File transfer, search, relational data | Managed services (SFTP service, OpenSearch, Aurora) | Offload undifferentiated operations |

**Shared standards for every path:** landing zone and account structure, Terraform modules, CI/CD templates (reusable workflows), identity (OIDC for pipelines, roles/IRSA for workloads), logging, tagging, and access management. The value delivered is *consistency across products*, not the individual technology.

## Level 2: decisions

| ADR | Decision |
|---|---|
| [0001](adr/0001-parallel-run-migration.md) | Parallel-run migration with readiness gates and a rollback path |
| [0002](adr/0002-workload-types-and-standards.md) | A few standard paths by workload type, one set of shared standards |
| [0003](adr/0003-delivery-platform-oidc-gitops.md) | Delivery platform: Terraform + GitHub Actions OIDC + GitOps |

## Wave plan

Workloads move in waves ordered by **risk and dependency**, not by team. Each wave proves something the next one relies on.

| Wave | What moves | What it proves |
|---|---|---|
| 0: Foundations | Landing zone, accounts, network, shared modules, pipelines, logging, identity | The platform exists and passes security review before any workload arrives |
| 1: Pathfinder | One low-risk stateless service, end to end through every environment | The EKS + GitOps path, OIDC deployment and observability all work |
| 2: Stateless services | Remaining containerizable services, product by product | The path scales to many teams; the reusable workflows hold |
| 3: Vendor and middleware | EC2-path workloads with golden images and config as code | Non-container workloads can be repeatable and audited too |
| 4: Data and integration | Databases, file transfer, search, with replication from legacy | Data can move with reconciliation and a rollback that still works |
| 5: Decommission | Legacy hosts, after the cooling-off period | The old estate is gone, not just idle |

## Readiness gates (exit criteria per workload)

A workload cuts over only when every gate passes, and the gate results are kept as evidence.

| Gate | Pass condition |
|---|---|
| Functional parity | Agreed test suite passes against AWS with the same results as legacy |
| Performance | Latency and throughput at or better than the legacy baseline under replayed load |
| Data | Replication lag within target; reconciliation counts and checksums match |
| Operability | Dashboards, alerts and runbooks exist; on-call has done a game day on the new path |
| Controls | Access reviewed, encryption verified, audit logging confirmed, no console-made changes |
| Rollback | Rollback rehearsed in a non-prod environment within the cutover window |

## Cutover runbook (per workload)

1. **T-7 days:** freeze non-essential changes to the workload; confirm all gates are green and signed off.
2. **T-1 day:** rehearse the runbook end to end in stage; record timings against the window.
3. **Window opens:** stop writes on legacy; wait for replication to drain; run reconciliation.
4. **Switch:** move traffic (DNS weight or load balancer target) to AWS; keep legacy warm and read-only.
5. **Verify:** smoke tests, error rate and latency against the baseline for an agreed observation period.
6. **Decide:** pass, and legacy stays read-only for the cooling-off period; fail, and traffic returns to legacy and writes resume there.
7. **After cooling-off:** final reconciliation, archive legacy data under retention policy, decommission.

## Regulated-environment considerations
- **Separation of duties:** separate prod and non-prod AWS accounts, separate access roles, peer-reviewed changes.
- **Auditability:** signed commits, protected branches, immutable pipeline logs, centralized cloud audit logs.
- **Change control:** every production change flows from Git through a pipeline; no console changes.
- **Data protection:** encryption at rest and in transit, key management, least-privilege access, retention policies.
- **Evidence:** readiness gates produce records that can be shown to auditors.

## AWS building blocks
| Concern | Service |
|---|---|
| Accounts and guardrails | AWS Organizations, SCPs, Control Tower patterns |
| Compute | EKS, EC2 + Auto Scaling, Elastic Beanstalk |
| Registry | ECR |
| Data | Aurora, S3, EFS, OpenSearch |
| File transfer | AWS Transfer Family (SFTP) |
| Identity | IAM roles, GitHub OIDC, IRSA, Secrets Manager |
| Network | VPC, security groups, VPC endpoints |
| IaC / delivery | Terraform, GitHub Actions, ArgoCD |

## Risks and what I would revisit
- **Parallel running costs double and splits attention:** keep the overlap window short and the exit criteria explicit.
- **Too many standard paths erodes the point:** hold the line at a handful; exceptions need justification.
- **Data synchronization between legacy and AWS is the riskiest part of cutover:** rehearse it, measure the freeze window, keep rollback viable.
- **Configuration-management migration is easy to underestimate:** inventory what the old tooling actually does before converting it.
- **Revisit:** a managed landing-zone service for account vending, and a single golden-path template per workload type.

## Requirements → decisions (traceability)

| Requirement | Satisfied by |
|---|---|
| No unplanned outage during migration; reversible cutover | [ADR-0001](adr/0001-parallel-run-migration.md) |
| Many different products operate the same way | [ADR-0002](adr/0002-workload-types-and-standards.md) |
| Auditable, least-privilege, no standing credentials | [ADR-0003](adr/0003-delivery-platform-oidc-gitops.md) |
| Separation of duties (prod vs non-prod) | [ADR-0003](adr/0003-delivery-platform-oidc-gitops.md), landing zone design |

## Failure modes

| What fails | How it is detected | Mitigation |
|---|---|---|
| Data diverges between legacy and AWS during parallel run | Reconciliation checks, row counts and checksums | Rehearsed sync, measured freeze window, rollback path |
| Cutover validation fails | Readiness gates fail | Stay on legacy; fix and re-run the gate |
| Over-permissive or broken OIDC trust | Pipeline auth failures; policy review | Scope trust by repo, branch and environment; review like code |
| Config-management conversion misses behaviour | Parity tests on migrated hosts | Inventory old tooling first; convert role by role with tests |
| A workload fits no standard path | Classification step | Time-boxed exception with a named owner |
| Signed-commit or branch-protection rules reject history | Push rejected | Plan history migration deliberately (squash or re-sign) |

## Well-Architected view

| Pillar | How this design addresses it |
|---|---|
| Operational excellence | Pipelines as the only change path, shared templates, runbooks and rehearsals |
| Security | Separate prod/non-prod accounts, OIDC (no long-lived keys), IAM least privilege, signed commits |
| Reliability | Parallel run, gated cutover, rollback until decommission |
| Performance efficiency | Right compute per workload type; managed services where they fit |
| Cost optimization | Time-boxed overlap, managed services over self-run, tagging |
| Sustainability | Retire on-prem estate after cooling-off; right-size on AWS |
