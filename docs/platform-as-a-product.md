# Platform as a product

A platform is a **product whose customers are engineers.** It succeeds when a team can go from "we need a service" to "it is running in production" without a ticket, and fails when it becomes a gate. This page is the map of the whole platform: what each repository is, who changes it, and how a team uses it.

## The map

```mermaid
flowchart TB
    subgraph FOUNDATION["Foundation: changes rarely, reviewed by platform security"]
      LZ["aws-landing-zone<br/>accounts · guardrails · shared VPC<br/>state bucket per environment"]
    end
    subgraph PRODUCTPARTS["Platform product: what teams consume"]
      MOD["terraform-modules<br/>central module library, tagged releases"]
      WF["platform-workflows<br/>shared pipelines for infrastructure and images"]
      LIVE["infra-live<br/>platform EKS (hub) and registry per environment"]
      ARGO["argocd-platform<br/>hub ArgoCD, add-ons, registration"]
    end
    subgraph TEAMS["Teams"]
      EX["example-product<br/>the pattern a team copies"]
      GITOPS["gitops-apps<br/>what runs, per product and environment"]
    end
    subgraph KNOW["Knowledge"]
      ARCH["platform-architecture<br/>why · standards · hero stories"]
      LBB["learn-by-building<br/>learning guides and projects"]
    end
    LZ --> LIVE
    MOD --> LIVE
    MOD --> EX
    WF --> LIVE
    WF --> EX
    LIVE --> ARGO
    ARGO --> GITOPS
    EX -. "cluster registered with the hub" .-> ARGO
```

## One environment, drawn

Each environment (dev, stage, prod) repeats this shape. Environments never share accounts.

```mermaid
flowchart LR
    subgraph PLAT["Platform account"]
      VPC["Shared VPC"]
      STATE[("Terraform state bucket")]
      REG[("Container registry")]
      HUB["Platform EKS: hub ArgoCD"]
    end
    subgraph PA["Product account A"]
      CA["Product EKS cluster"]
      DA["Database · queue · bucket"]
    end
    subgraph PB["Product account B"]
      CB["Product EKS cluster"]
    end
    VPC -- "shared subnets" --> CA
    VPC -- "shared subnets" --> CB
    CA -- "pulls images" --> REG
    CB -- "pulls images" --> REG
    HUB -- "manages" --> CA
    HUB -- "manages" --> CB
    PA -. "pipeline writes its own state key" .-> STATE
```

**The rule that makes it a product:** the platform owns the shared parts (network, state, registry, GitOps controller, pipelines, modules). Teams own workloads. Neither edits the other's repositories.

## What each repository is for

| Repository | Owner | Changes | Customers see |
|---|---|---|---|
| [`aws-landing-zone`](https://github.com/guhasourav1990-art/aws-landing-zone) | platform security | rarely | Accounts appear; a network is shared to them |
| [`terraform-modules`](https://github.com/guhasourav1990-art/terraform-modules) | platform | weekly, as tagged releases | A menu of things they can ask for |
| [`platform-workflows`](https://github.com/guhasourav1990-art/platform-workflows) | platform | rarely | Ten-line pipeline files that do the right thing |
| [`infra-live`](https://github.com/guhasourav1990-art/infra-live) | platform | on request | Registry repositories, a hub that exists |
| [`argocd-platform`](https://github.com/guhasourav1990-art/argocd-platform) | platform | on request | Their cluster is managed; add-ons just appear |
| [`gitops-apps`](https://github.com/guhasourav1990-art/gitops-apps) | product teams | many times a day | Their deployments |
| [`example-product`](https://github.com/guhasourav1990-art/example-product) | platform, copied by teams | rarely | The pattern to start from |
| [`platform-architecture`](https://github.com/guhasourav1990-art/platform-architecture) | platform | as decisions are made | The reasoning |
| [`learn-by-building`](https://github.com/guhasourav1990-art/learn-by-building) | platform | steadily | How to learn all of this |
| [`ai-infra-projects`](https://github.com/guhasourav1990-art/ai-infra-projects) | platform | steadily | AI infrastructure and AIDLC, in depth |

## A team's journey

```mermaid
flowchart LR
    A["1. Copy example-product<br/>rename the product"] --> B["2. Pull request to the landing zone<br/>add the product's accounts"]
    B --> C["3. Pull request to infra-live<br/>request image repositories"]
    C --> D["4. Merge example-product<br/>cluster, database, queue created by the shared pipeline"]
    D --> E["5. Pull request to argocd-platform<br/>register the cluster"]
    E --> F["6. Add a service folder in gitops-apps<br/>the hub creates the Application"]
    F --> G["7. App repo copies the build workflow<br/>push, scan, sign, deploy to dev"]
    G --> H["8. Promote to stage, then prod<br/>with a change request"]
```

No tickets, no waiting for a person to click in a console. Every step is a pull request that is reviewed and recorded.

## How a change reaches production

```mermaid
flowchart LR
    DEV["Developer merges to main"] --> BUILD["Shared workflow:<br/>build once · scan · sign"]
    BUILD --> DREG[("Dev registry")]
    DREG --> BUMP["Pull request sets the digest<br/>in gitops-apps"]
    BUMP --> HUBD["Dev hub syncs<br/>automatically"]
    HUBD --> TEST{"Tested"}
    TEST -- "promote" --> SREG[("Stage registry<br/>same digest copied")]
    SREG --> HUBS["Stage hub syncs"]
    HUBS --> TEST2{"Tested"}
    TEST2 -- "promote + change request" --> PREG[("Prod registry<br/>same digest copied")]
    PREG --> HUBP["Prod hub:<br/>manual sync"]
```

Strategy detail: [DevOps strategies](standards/devops-strategies.md).

## Principles of the product

| Principle | What it looks like here |
|---|---|
| **Paved road, not a cage** | Modules and workflows make the safe path the easy path; a module can be requested if one is missing |
| **Self-service by pull request** | Accounts, repositories, cluster registration: all data in Git |
| **Same shape everywhere** | Environments differ by inputs only |
| **Versioned and boring** | Modules, workflows and add-ons are pinned, tagged and upgraded deliberately |
| **Guardrails over gates** | Prevent in the account, check in the pipeline, detect afterwards |
| **Honest status** | Every repository states what is proven and what is only designed |

## Measure it like a product

| Metric | Why |
|---|---|
| Time from "new product" to first production deploy | The headline promise |
| Share of teams using the paved road | Adoption |
| Lead time of a change, and rollback time | Delivery health |
| Platform tickets per product per month | Self-service quality |
| Cost per product per environment | FinOps visibility |

> These are measures to adopt. This portfolio reports **designs and checked artifacts**, not outcomes; the verified-status table in each repository says exactly what was run.
