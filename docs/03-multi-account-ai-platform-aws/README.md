# 03: Multi-account platform on AWS with AI-assisted, self-service infrastructure

**Scenario (illustrative):** an organization with many products, hundreds of repositories and many AWS accounts inherits inconsistent infrastructure, inconsistent delivery and weeks-long account provisioning. One platform owner defines a single architecture, security and delivery standard, then builds an **AI orchestrator** on top so engineers can request infrastructure in plain language and receive reviewed, governed, standards-compliant results.

> **Ownership:** I own this platform's architecture, standards and roadmap, and make the calls recorded here: what is centralized, what is delegated, what is enforced, what is merely recommended.
>
> **How to read it:** every capability is placed in an adoption phase: **Foundation** (build first), **Next** or **Later**. The patterns are written to be adopted by other teams as they are. They are generalized and original, and nothing here reproduces any organisation's internal artefacts. Outcomes and metrics live in my profile, not in this repo; the numbers here are design targets.

## Level 0: the layer map

```mermaid
flowchart TB
    subgraph AI["AI orchestrator: plain language → reviewed pull request"]
      A1["Understand request"] --> A2["Pick approved modules"] --> A3["Generate Terraform + GitOps change"] --> A4["Open PR · same checks · human review"]
    end
    AI --> L1
    subgraph PLATFORM["The platform (seven layers)"]
      direction TB
      L1["1. Infrastructure as Code<br/>module library · state · pipelines"]
      L2["2. GitOps<br/>hub ArgoCD · promotion"]
      L3["3. Observability<br/>one stack"]
      L4["4. Security<br/>identity · secrets · baselines · guardrails"]
      L5["5. FinOps<br/>tags · visibility · optimization"]
      L6["6. Disaster recovery<br/>tiers · testing"]
      L7["7. Ephemeral environments<br/>namespace per PR · TTL"]
    end
    L1 --- L2 --- L3 --- L4 --- L5 --- L6 --- L7
    BASE["Multi-account foundation: platform accounts + product accounts, per environment"] --- PLATFORM
```

## Level 1: the big pictures

| # | Diagram | Shows |
|---|---|---|
| 1 | [Multi-account topology](diagrams/01-multi-account-topology.md) | the whole platform on one page |
| 2 | [End-to-end lifecycle](diagrams/02-end-to-end-lifecycle.md) | an infrastructure change and an application change, step by step |

## Layers (deep-dives)

| # | Layer | Status |
|---|---|---|
| 1 | [Infrastructure as Code](layers/01-iac/README.md): modules, accounts and state, pipeline, guardrails | v1 |
| 2 | [GitOps](layers/02-gitops/README.md): hub per environment, app-of-apps, build once and promote by copy | v1 |
| 3 | [Observability](layers/03-observability/README.md): platform-delivered agent, default monitors, log cost and backend evaluation, SLO-based paging | v1 |
| 4 | [Security](layers/04-security/README.md): three identity planes, one secrets plane, controls as code | v1 |
| 5 | [FinOps](layers/05-finops/README.md): tag contract, visibility, capacity consolidation | v1 |
| 6 | [Disaster recovery](layers/06-disaster-recovery/README.md): recovery tiers, rebuild from code, exercises | v1 |
| 7 | [Ephemeral environments](layers/07-ephemeral-environments/README.md): namespace per pull request with expiry | v1 |
| ★ | [AI orchestrator (AIDLC)](layers/08-ai-orchestrator/README.md): plain language to a reviewed, governed pull request | v1 |
| + | [Paved-road catalogue](layers/01-iac/paved-road-catalog.md): the shared services and add-ons the platform offers | v1 |
| + | [Lessons learned](lessons-learned.md): twenty patterns and anti-patterns, generalised | v1 |

## Adoption roadmap

A platform like this is adopted in phases, not switched on at once. This is the order I would take it in, with the same Foundation / Next / Later labels the layer deep-dives use. It describes the pattern, not any organisation's current state.

| Area | Foundation (build first) | Next | Later |
|---|---|---|---|
| **Accounts and network** | A platform account per environment, a product account per environment, an isolated security account, one shared VPC per environment shared to product accounts | Landing-zone controls on every account | Organisation tree with enforced guardrail policies, IP address management |
| **Infrastructure as code** | Versioned module library, pinned versions, plan for every environment on each PR, destroy gate, gated prod apply under a change request | Module adoption by every product | Module-only enforcement, automated module tests, scheduled drift plans, version-bump bots, enforced saved plan |
| **GitOps** | Hub per environment, CI commits the image tag, build once and promote, manual prod sync under a change request, rollback by revert | Uniform add-on rollout and sync policies | Promotion by digest, image signing, hub backup, automated cluster registration |
| **Observability** | Agent shipping logs and metrics from every cluster, certificate and uptime monitors, log-cost controls | Paging with named responders for every product | Default per-service monitors, SLOs and error budgets, dashboards as code, a cheaper second backend |
| **Security** | Short-lived human access through a broker, OIDC pipelines, per-pod roles, secrets synced by an operator, posture scanning, restricted pod standards, audit logs | Pipeline role trust scoped to branch and environment | Automated rotation, in-cluster certificate manager, admission policy, network policy, signing, identity-provider configuration as code |
| **FinOps** | Tag defaults, daily bill review, the high-yield fixes, autoscaler consolidation on the largest cluster | One autoscaler policy everywhere | Cluster cost allocation, budgets and anomaly alerts, showback, commitment management |
| **Disaster recovery** | A written standard (tiers, targets, cadence); platform defined as code | Tier assigned per product | Cross-region replication, restore tests, timed drills |
| **Ephemeral environments** | Namespace per PR, a database branch per environment with synthetic data, automatic teardown | Adoption measured, not assumed | Self-service, automated smoke tests |
| **AI orchestrator (AIDLC)** | Lifecycle for application changes with sign-off, a security gate and an audit trail | Per-product knowledge packs kept current automatically | Infrastructure self-service from the module library, evaluations, measured adoption and quality |

**What to take from it**
- The "Later" items are the hard, cross-cutting ones: guardrails, DR, SLOs, rotation. They need many teams to change, not one team to build.
- Calling a "Later" item done because it is designed is the most common way platform programmes lose credibility.
- The [lessons](lessons-learned.md) explain why the order matters.

## Failure modes

| What fails | How it is detected | Mitigation |
|---|---|---|
| A module release has a bug | Plan diff on the PR; tests in the library | Products pin versions, so blast radius is the adopters; patch release and notify |
| Terraform state lost or corrupted | State access errors; failed plans | Versioned, encrypted state storage, locking, backups, restore runbook |
| Saved prod plan goes stale | Plan expiry; apply fails on drift | Re-plan and re-review before prod |
| Environment ArgoCD hub is down | Hub health and sync alerts | Running workloads continue; deployments pause; hub has its own backup and DR |
| Wrong image promoted | Digest and signature checks 🎯 | Verify digest equality and signature before deploying |
| Shared VPC runs out of addresses | IP-utilization alerts | IP planning, secondary ranges, capacity reviews |
| Organization policy locks out operators | Access failures | Tested break-glass role, staged policy rollout |
| Production outage goes unnoticed | Missing paging on user-visible symptoms | Symptom and SLO-based paging with named owners ([layer 3](layers/03-observability/README.md)) |
| Identity provider unavailable | Sign-in failures | Break-glass role, highly available identity services ([layer 4](layers/04-security/README.md)) |
| Cost drifts up unnoticed | Anomaly alerts, allocation reports | Tag contract, budgets, consolidation ([layer 5](layers/05-finops/README.md)) |
| A backup does not restore | Automated restore tests, exercises | Restore failures treated as incidents ([layer 6](layers/06-disaster-recovery/README.md)) |
| Ephemeral environments pile up | Expiry sweep, count alert | Time-to-live, quotas ([layer 7](layers/07-ephemeral-environments/README.md)) |
| AI proposes an unsafe change | Checks, policy, human review, evaluations | AI can only open pull requests; missing modules escalate ([AI orchestrator](layers/08-ai-orchestrator/README.md)) |

Each layer has its own detailed failure-mode table.

## Well-Architected view

| Pillar | How this design addresses it |
|---|---|
| Operational excellence | IaC and GitOps as the only change paths, shared workflows, gated promotion, SLO-based alerting, AIDLC for repeatable self-service |
| Security | Identity planes without long-lived credentials, one secrets plane, per-environment accounts, controls as code (prevent / check / detect), AI limited to pull requests |
| Reliability | Environment isolation, reviewed apply, rollback by Git, recovery tiers with a multi-AZ baseline, rehearsed DR |
| Performance efficiency | Shared, right-sized network and registry; autoscaled capacity; per-product scaling |
| Cost optimization | Tag contract, allocation, capacity consolidation, shared services, short-lived environments, estimates before change |
| Sustainability | Shared infrastructure, fewer and fuller nodes, ephemeral environments that expire |

## Requirements traced to decisions

| Requirement | Where it is met |
|---|---|
| Weeks-long provisioning becomes a short, self-service flow | Module library ([layer 1](layers/01-iac/README.md)), AI orchestrator |
| One consistent standard across hundreds of repositories | Module-only path, shared workflows, paved-road catalogue |
| Production changes are deliberate and auditable | Gated apply, build once and promote, change-request tied prod |
| Teams find out about problems before users do | Platform-delivered monitoring and SLO paging ([layer 3](layers/03-observability/README.md)) |
| No long-lived credentials, secrets never in Git | [Layer 4](layers/04-security/README.md) |
| Cost is attributable and falling toward need | [Layer 5](layers/05-finops/README.md) |
| Critical services survive a region loss | [Layer 6](layers/06-disaster-recovery/README.md) |
| Testing in parallel without a shared queue | [Layer 7](layers/07-ephemeral-environments/README.md) |
| AI helps without weakening any control | [AI orchestrator](layers/08-ai-orchestrator/README.md) |
