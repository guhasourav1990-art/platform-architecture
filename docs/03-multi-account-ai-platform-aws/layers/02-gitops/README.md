# Layer 2: GitOps

**One sentence:** application teams own their code and a platform-provided pipeline; the platform owns how it reaches clusters: one image is built once, copied between per-environment registries as it earns promotion, and a hub ArgoCD per environment reconciles it into the product clusters from a single Git repository.

## Adoption phases

**Foundation**: build first; everything else depends on it. **Next**: add once the foundation is in use. **Later**: when scale, risk or regulation justifies the cost. This is a suggested order for adopting the pattern, not a report on any organisation.

| Capability | Phase |
|---|---|
| One GitOps repository; a folder per environment hub (dev, stage, prod) | Foundation |
| Per-environment ArgoCD hub with app projects and a root bootstrap application (app-of-apps) | Foundation |
| One application per product microservice under each environment's bootstrap folder | Foundation |
| Manifests in Kustomize style: shared base plus per-environment overlays | Foundation |
| Platform-provided CI workflow in every application repo (build, tag, push to the dev registry on merge to main) | Foundation |
| CI commits the new image tag into the environment's overlay; the hub polls Git and deploys it (no image-updater: Git stays the single record) | Foundation |
| ApplicationSets: a pull-request generator for preview environments and a cluster generator for platform add-ons | Next |
| Rollback by reverting the Git commit or re-promoting the previous image | Foundation |
| Manual "promote to stage" and "promote to prod" workflows that copy the approved image between registries, then deploy the same way | Foundation |
| Promotion by digest instead of tag; digest-equality check on every promotion; image signing and verification on admission | Later |
| Vulnerability gate on promotion; promotion record (who, what digest, when, from which CR) | Later |
| Production sync is manual and tied to an approved change request | Foundation |
| Environment-protection reviewers on the prod promotion workflow | Later |
| Automatic rollback when the SLO burns after a release | Later |
| Hub backup and tested recovery | Later |
| Cluster registration automated through IaC and the secrets store | Later |
| One documented sync policy per environment: auto-sync and self-heal in lower environments, manual in prod, prune off for infrastructure apps | Later |
| Third-party CI actions pinned to commit SHAs everywhere | Later |

## 1. Repository layout

```
gitops-repo
├── infra-dev/                  ← environment hub: the ArgoCD for dev lives here
│   ├── argo/
│   │   ├── app-projects/       ← one per product: allowed sources, clusters, namespaces
│   │   └── root-bootstrap/     ← the root application (app-of-apps)
│   └── bootstrap/              ← one Application per product microservice for this environment
├── infra-stage/                ← same shape
├── infra-prod/                 ← same shape
└── microservices/              ← the manifests themselves (Kustomize)
    └── <service>/
        ├── base/               ← what is common
        └── overlays/ dev · stage · prod
```

```mermaid
flowchart LR
    ROOT["root-bootstrap<br/>(started once)"] --> BOOT["bootstrap/<br/>one Application per microservice"]
    BOOT --> OV["microservices/&lt;svc&gt;/overlays/&lt;env&gt;"]
    OV --> CLUSTER["Product EKS cluster<br/>(managed remotely by the hub)"]
    PROJ["app-projects<br/>per-product limits"] -.->|"constrain"| BOOT
```

## 2. How a change reaches production

```mermaid
flowchart LR
    PR["App team: PR merged to main"] --> CI["Platform-provided workflow<br/>build · test · scan · tag"]
    CI --> RD[("Dev registry")]
    RD --> GD["CI commits tag · hub syncs from Git"] --> D["Deploy to dev clusters"]
    D --> T{"Tested in dev"}
    T --> PS[["Manual workflow:<br/>promote to stage"]]
    PS --> RS[("Stage registry<br/>same image copied")]
    RS --> GS["CI commits tag · hub syncs"] --> S["Deploy to stage clusters"]
    S --> PP[["Manual workflow:<br/>promote to prod"]]
    PP --> RP[("Prod registry<br/>same image copied")]
    RP --> GP["CI commits tag · manual sync under a change request"] --> P["Deploy to prod clusters"]
```

**Properties**
- **Build once.** The image is never rebuilt. What runs in prod is byte-for-byte what ran in stage and dev.
- **A registry per environment is a control.** A production cluster can only pull from the production registry, and an image only gets there by being promoted. Provenance is a property of where the image lives.
- **Promotion is a human decision** at each step after dev testing; deployment after that is automatic and identical across environments.
- **Teams don't hand-craft pipelines.** The workflows are provided and maintained by the platform, so every product ships the same way.

## 3. Hardening roadmap **(target state)**
1. **Digest equality:** each promotion verifies the destination image digest equals the source digest.
2. **Sign and verify:** sign at build; verify the signature at admission so only promoted, signed images run.
3. **Gate on vulnerabilities:** block promotion past agreed severity thresholds, with an exceptions path.
4. **Tie prod to governance:** require a change request number and protected-environment reviewers on the prod promotion.
5. **Close the loop:** promotion records feed the audit trail; SLO-burn after a release triggers an automatic rollback (see Observability layer).

## 4. Decisions

| ADR | Decision |
|---|---|
| [0001](adr/0001-hub-per-environment-app-of-apps.md) | One ArgoCD hub per environment, app-of-apps, product clusters managed remotely |
| [0002](adr/0002-build-once-promote-by-copy.md) | Build once, promote by copying the image between per-environment registries |
| [0003](adr/0003-kustomize-base-and-overlays.md) | Kustomize base plus per-environment overlays; platform-provided workflows |
