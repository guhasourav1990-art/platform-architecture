# DevOps strategies (as diagrams)

Nine strategies that together make delivery boring, which is the goal. Each has a picture, the decision behind it, the trade-off, and where to see it implemented. Diagram legend: see [conventions](../conventions.md).

| # | Strategy | One line |
|---|---|---|
| 1 | [Trunk-based development](#1-trunk-based-development) | Small changes, merged often, one main branch |
| 2 | [Environment ladder](#2-the-environment-ladder) | Same structure everywhere, only inputs differ |
| 3 | [Infrastructure as code layers](#3-infrastructure-as-code-layers) | Contract, module, live, state: four separate concerns |
| 4 | [Terraform delivery](#4-terraform-delivery) | Plan on PR for every environment, apply the reviewed plan |
| 5 | [Image delivery](#5-image-delivery) | Build once, promote by copying the digest |
| 6 | [GitOps](#6-gitops) | Git states what should run; the hub reconciles it |
| 7 | [Progressive delivery and rollback](#7-progressive-delivery-and-rollback) | Release to a few, watch, then widen |
| 8 | [Identity and secrets](#8-identity-and-secrets) | No long-lived credentials anywhere |
| 9 | [Guardrails: prevent, check, detect](#9-guardrails-prevent-check-detect) | Three layers, because each one leaks |

## 1. Trunk-based development

```mermaid
gitGraph
    commit id: "main"
    branch "feat/queue"
    checkout "feat/queue"
    commit id: "small change"
    checkout main
    merge "feat/queue" id: "PR merged same day"
    branch "fix/tags"
    checkout "fix/tags"
    commit id: "fix"
    checkout main
    merge "fix/tags" id: "merged"
    commit id: "tag v1.4.0" tag: "v1.4.0"
```

- **Decision:** one long-lived branch (`main`); short-lived branches that live hours or a day; releases are tags.
- **Why:** long branches hide integration problems until they are expensive.
- **Trade-off:** needs fast checks and feature flags for unfinished work.
- **See:** [`platform-workflows`](https://github.com/guhasourav1990-art/platform-workflows) runs the same checks on every pull request.

## 2. The environment ladder

```mermaid
flowchart LR
    DEV["dev<br/>cheap, disposable<br/>auto-deploy"] --> STG["stage<br/>production-shaped<br/>auto-deploy after merge"] --> PRD["prod<br/>protected<br/>human gate + change request"]
    DEV -. "same structure" .- STG -. "same structure" .- PRD
```

| What differs between environments | What never differs |
|---|---|
| Inputs: sizes, counts, retention, replica numbers | Folder structure and module calls |
| Access: wide in dev, narrow in prod | The pipeline path |
| Cost posture: one NAT in dev, one per zone in prod | The image (the same digest travels up) |

- **Decision:** environments differ only by inputs.
- **Why:** if stage is shaped differently from prod, stage proves nothing.
- **Trade-off:** stage costs real money; keep it small but the same shape.
- **See:** [`infra-live`](https://github.com/guhasourav1990-art/infra-live) `envs/` and `products/`.

## 3. Infrastructure as code layers

```mermaid
flowchart TB
    C["Contract<br/>cloud-neutral inputs and outputs"] --> M["Module<br/>one implementation per cloud"]
    M --> L["Live stack<br/>which modules, with which inputs"]
    L --> S[("State<br/>per environment, per product, per stack")]
    L --> CLOUD["Cloud account"]
```

- **Decision:** four layers, each in its place: the contract says *what*, the module says *how*, the live stack says *which and how much*, state records *what exists*.
- **Why:** a product that changes cloud keeps the same call; a module fix reaches everyone through a version bump.
- **Trade-off:** more indirection than a single flat directory.
- **See:** [`terraform-modules`](https://github.com/guhasourav1990-art/terraform-modules) contracts and modules, [`infra-live`](https://github.com/guhasourav1990-art/infra-live) stacks.

## 4. Terraform delivery

```mermaid
flowchart LR
    PR["Pull request"] --> P["Plan dev, stage and prod<br/>shown to reviewers"]
    P --> R{"Review"}
    R --> M["Merge"]
    M --> AD["Apply dev"] --> AS["Apply stage"]
    AS --> CR{"Change request<br/>approved"}
    CR --> AP[["Manual apply of the<br/>saved, reviewed prod plan"]]
```

- **Decision:** reviewers see the production impact of every change up front; production applies the saved plan, so the thing reviewed is the thing applied.
- **Why:** surprises in production come from plans that changed between review and apply.
- **Trade-off:** saved plans expire and need a re-plan; reviewers read three plans.
- **See:** [`platform-workflows`](https://github.com/guhasourav1990-art/platform-workflows) `terraform-plan.yml` and `terraform-apply.yml`. 🎯 Not yet run end to end.

## 5. Image delivery

```mermaid
flowchart LR
    SRC["Source commit"] --> B["Build once"] --> SC["Scan"] --> SG["Sign digest"] --> RD[("Dev registry")]
    RD -- "copy by digest" --> RS[("Stage registry")] -- "copy by digest" --> RP[("Prod registry")]
    RP --> K["Prod cluster pulls only from the prod registry"]
```

- **Decision:** one registry per environment; promotion is a **copy of the same digest**, with signature checked first and digest equality proven after.
- **Why:** what runs in prod is exactly what ran in stage; a prod cluster cannot run an image that was never promoted.
- **Trade-off:** registry cost and replication; promotion needs a human decision.
- **See:** [`platform-workflows`](https://github.com/guhasourav1990-art/platform-workflows) `image-build-push.yml` and `image-promote.yml`.

## 6. GitOps

```mermaid
flowchart LR
    DEVS["Developers"] -- "pull request" --> GIT[("GitOps repository<br/>base + overlays")]
    GIT --> HUB["Hub ArgoCD for the environment"]
    HUB -- "reconciles" --> C1["Product cluster A"]
    HUB -- "reconciles" --> C2["Product cluster B"]
    C1 -. "drift detected" .-> HUB
```

| Sync policy | dev | stage | prod |
|---|---|---|---|
| Auto-sync | yes | yes | **no**: manual, under a change request |
| Self-heal | yes | yes | alert, then decide |
| Prune | yes | yes | careful: off for infrastructure apps |

- **Decision:** Git is the only way to change a cluster; a hub per environment reconciles it.
- **Why:** audit trail, review, one-step rollback by revert, drift is visible.
- **Trade-off:** the hub is a critical dependency: back it up and monitor it.
- **See:** [`gitops-apps`](https://github.com/guhasourav1990-art/gitops-apps), [hub-and-spoke guide](hub-and-spoke.md).

## 7. Progressive delivery and rollback

```mermaid
flowchart LR
    NEW["New version"] --> C5["5% of traffic"] --> W{"Error rate and latency<br/>within SLO?"}
    W -- "yes" --> C25["25%"] --> C100["100%"]
    W -- "no" --> RB["Automatic rollback<br/>to the previous digest"]
```

- **Decision:** widen exposure only while the service-level indicators stay healthy; rollback is putting the previous digest back.
- **Why:** most outages are caused by changes; limit how many users a bad change can reach.
- **Trade-off:** needs good SLIs and traffic shifting; 🎯 automatic rollback on SLO burn is not in this portfolio yet.
- **Learn it:** [`learn-by-building`](https://github.com/guhasourav1990-art/learn-by-building) list 6, progressive delivery project.

## 8. Identity and secrets

```mermaid
flowchart TB
    subgraph H["Humans"]
      SSO["Single sign-on, short sessions<br/>role per task"]
    end
    subgraph P["Pipelines"]
      OIDC["Federated token per job<br/>role per environment"]
    end
    subgraph W["Workloads"]
      IRSA["Role per service account<br/>no keys in pods"]
    end
    SSO --> CLOUD["Cloud APIs"]
    OIDC --> CLOUD
    IRSA --> CLOUD
    SECRETS[("One secrets store<br/>synced to pods by an operator")] --> IRSA
```

- **Decision:** three identity planes (humans, pipelines, workloads), none with long-lived keys; one secrets store, never secrets in Git.
- **Why:** leaked long-lived keys are the most common cloud breach path.
- **See:** [`platform-workflows` OIDC guide](https://github.com/guhasourav1990-art/platform-workflows/blob/main/docs/oidc-trust.md), [security layer](../03-multi-account-ai-platform-aws/layers/04-security/README.md).

## 9. Guardrails: prevent, check, detect

```mermaid
flowchart LR
    PREV["Prevent<br/>SCPs, permission boundaries,<br/>modules with safe defaults"] --> CHK["Check<br/>CI scans, policy as code,<br/>plan review"] --> DET["Detect<br/>posture scanning, audit logs,<br/>drift plans"]
    DET -. "lessons become new rules" .-> PREV
```

- **Decision:** three layers, because each one leaks: prevention cannot foresee everything, checks can be skipped, detection is after the fact.
- **See:** [`aws-landing-zone` guardrail catalogue](https://github.com/guhasourav1990-art/aws-landing-zone/blob/main/docs/scp-catalogue.md).

## How the strategies fit together

```mermaid
flowchart LR
    TBD["1 Trunk-based"] --> LAD["2 Ladder"]
    LAD --> IAC["3 IaC layers"] --> TFD["4 Terraform delivery"]
    LAD --> IMG["5 Image delivery"] --> GO["6 GitOps"] --> PD["7 Progressive delivery"]
    ID["8 Identity"] -.-> TFD
    ID -.-> IMG
    GR["9 Guardrails"] -.-> IAC
    GR -.-> GO
```
