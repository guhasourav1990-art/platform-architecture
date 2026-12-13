# Layer 1: Infrastructure as Code

**One sentence:** infrastructure is a versioned product (a module library) consumed by product teams through reviewed pull requests, applied by pipelines, with state and networking owned by the platform.

## Adoption phases

**Foundation**: build first; everything else depends on it. **Next**: add once the foundation is in use. **Later**: when scale, risk or regulation justifies the cost. This is a suggested order for adopting the pattern, not a report on any organisation.

| Capability | Phase |
|---|---|
| Versioned module library; products consume pinned release tags | Foundation |
| One infra repo per product; dev / stage / prod accounts per product | Foundation |
| Platform accounts per environment hold state, shared VPCs (subnet sharing), registry and the ArgoCD hub | Foundation |
| PR checks: format, validate, policy scan, and a plan for dev, stage and prod; platform-team approval required before any apply | Foundation |
| Destroy gate: a PR whose plan deletes anything fails until it is reviewed on purpose | Foundation |
| Account baseline module applied to every new account | Foundation |
| Automatic apply to dev and stage after merge | Foundation |
| Prod via approved change request + manual workflow in a protected environment | Foundation |
| Prod applies the saved plan that was reviewed and fails if it differs | Later |
| Module-only enforcement: prevent (org policies) / check (policy-as-code) / detect (drift, tags) | Later |
| Automated module-version bump PRs and deprecation windows | Later |
| Automated module tests | Later |
| Protected release tags on the module library | Later |
| Scheduled drift plans, so drift is found before the next PR plan | Later |
| Every product on the module library | Later |

## 1. Account and state model

```mermaid
flowchart LR
    MOD[("Central module library<br/>semver release tags")] --> R1["Product 1 infra repo<br/>pins module versions"]
    MOD --> R2["Product 2 infra repo<br/>pins module versions"]

    subgraph ENV["Same shape in every environment: dev · stage · prod"]
      direction TB
      subgraph PLAT["Platform account (this environment)"]
        VPC["Shared VPCs"]
        SS["Shared services"]
        STATE[("Terraform state<br/>all products, this env only")]
        ECR[("Container registry")]
        ARGO["ArgoCD hub (EKS)"]
      end
      subgraph P1["Product 1 account"]
        W1["Workloads · own EKS"]
      end
      subgraph P2["Product 2 account"]
        W2["Workloads · own EKS"]
      end
      VPC -. "subnets shared (RAM)" .-> P1
      VPC -. "subnets shared (RAM)" .-> P2
      ARGO -->|"manages"| W1
      ARGO -->|"manages"| W2
    end

    R1 -->|"pipeline applies"| P1
    R2 -->|"pipeline applies"| P2
    R1 -.->|"state"| STATE
    R2 -.->|"state"| STATE
```

**Why this shape**
- **Environments never mix:** each environment's state, network and registry live in that environment's platform account. A mistake in dev cannot reach prod.
- **Products don't own networking:** VPCs exist only in the platform accounts and are shared to product accounts; product teams cannot create their own.
- **State is controlled:** one place per environment, encrypted, locked, readable only by pipeline roles.
- **One door for deploys:** the per-environment ArgoCD manages the product clusters (see GitOps layer).

## 2. Change flow (how a change reaches production)

```mermaid
flowchart TB
    PR["Product team opens PR in their infra repo"] --> CI["CI: fmt · validate · plan for dev, stage and prod<br/>all three plans posted to the PR"]
    CI --> POL["Policy checks on the plan<br/>modules only · pinned versions · tags (target state)"]
    POL --> REV{"Platform team review<br/>required to merge"}
    REV -->|"approved + merged"| AUTO["Automatic apply: dev then stage"]
    REV -->|"changes requested"| PR
    AUTO --> CR["Prod: change request raised and approved"]
    CR --> MAN["Manual workflow run<br/>input: CR number · environment protection reviewers"]
    MAN --> APPLY["Apply to prod in a protected job<br/>🎯 saved plan applied · fail if it differs"]
```

**Properties**
- **Four eyes on every change** and the prod plan is visible at PR time.
- **Nothing applies without approval.**
- **Prod is deliberate:** gated by a change request, a manual run and required reviewers, and the target is that it applies exactly the plan that was reviewed.

## 3. Guardrails: making the module path the only path **(target state)**

```mermaid
flowchart LR
    subgraph PREVENT["1. Prevent: who can write"]
      P1A["Org policies (SCPs): only the pipeline role may create or change infrastructure"]
      P1B["Humans: read-only + logged break-glass role"]
    end
    subgraph CHECK["2. Check: what may be written"]
      C1["Policy-as-code on every plan"]
      C2["Governed resource types must come from approved, version-pinned module releases"]
      C3["Exceptions: a file with an expiry date"]
    end
    subgraph DETECT["3. Detect: what slipped through"]
      D1["Scheduled drift plans"]
      D2["Config rules: resources missing managed-by + module-version tags"]
      D3["Alert → ticket → fix"]
    end
    PREVENT --> CHECK --> DETECT
```

**Rollout:** detect first (visibility) → warn in the pipeline → enforce in dev and stage → enforce in prod.
**Same path for everyone:** humans and the AI orchestrator both open PRs; neither applies directly.
**Measures:** % of resources managed by modules, open exceptions, drift count, module-version currency.

## 4. What the library offers

The modules are organised as a [paved-road catalogue](paved-road-catalog.md): databases, caches, streaming, lakehouse-style data services, registries, package repositories, identity and the cluster add-ons, each with security, observability, cost-tag and recovery-tier defaults built in.

## 5. Decisions

| ADR | Decision |
|---|---|
| [0001](adr/0001-module-library-as-a-product.md) | The module library is a versioned product |
| [0002](adr/0002-account-state-network-topology.md) | Platform accounts own state, network and registry; products own workloads |
| [0003](adr/0003-gated-apply-pipeline.md) | Plan on PR for all environments, gated apply, reviewed plan applied to prod |
| [0004](adr/0004-enforcing-the-module-path.md) | Enforce the module-only path with prevent / check / detect (target state) |
