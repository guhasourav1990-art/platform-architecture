# Diagram 2: AKS platform (inside the prod spoke)

Zoom-in of the "AKS" box. This is what a product team actually lands on.

```mermaid
flowchart TB
    FW["From hub: inspected HTTPS"] --> ILB["Internal load balancer"]
    ILB --> ING["Ingress controller"]

    subgraph CLUSTER["AKS cluster (private API server)"]
      direction TB
      subgraph SYS["System pool (tainted, critical add-ons only)"]
        ING
        CORE["Core add-ons<br/>DNS · metrics · CSI"]
        GITOPS["GitOps controller"]
        POL["Policy engine<br/>pod security · registries · limits"]
        ESO["Secrets operator"]
        OBS["Observability agents"]
      end
      subgraph UOD["User pool: on-demand"]
        TEAMA["Namespace: team-a<br/>quota · network policy · RBAC"]
        TEAMB["Namespace: team-b<br/>quota · network policy · RBAC"]
      end
      subgraph USPOT["User pool: spot (interruptible)"]
        BATCH["Batch and tolerant workloads"]
      end
    end

    ING --> TEAMA
    ING --> TEAMB
    GITOPS -->|"reconciles"| TEAMA
    GITOPS -->|"reconciles"| TEAMB
    POL -.->|"admission checks"| TEAMA
    ESO -->|"federated identity"| KV[("Key Vault")]
    ESO -->|"creates secrets"| TEAMA
    TEAMA -->|"workload identity"| DATA[("Managed data tier<br/>private endpoints")]
    OBS --> MON[("Metrics · logs · traces")]
    GIT[("GitOps repo<br/>per-environment overlays")] --> GITOPS
```

## How to read it
1. **System pool is protected:** only platform components run there; user workloads cannot starve them.
2. **Teams get namespaces, not clusters:** each has quotas, default-deny network policy and least-privilege RBAC.
3. **No long-lived secrets in pods:** workloads authenticate to cloud services with workload identity; secrets come from the key vault through an operator.
4. **Everything arrives through Git:** the GitOps controller reconciles namespaces from per-environment overlays; the policy engine rejects non-compliant manifests at admission.
5. **Spot is opt-in:** only fault-tolerant workloads tolerate the spot pool.
