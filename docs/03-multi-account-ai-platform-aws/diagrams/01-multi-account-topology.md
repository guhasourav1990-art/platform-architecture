# Diagram 1: Multi-account topology (the whole platform on one page)

One environment is drawn in full; **dev, stage and prod each repeat the same shape**, and environments never share accounts.

```mermaid
flowchart TB
    subgraph ORG["AWS Organization"]
      direction TB
      POL["Organization policies (SCPs)<br/>guardrails 🎯"]
      SEC["Security account<br/>audit logs · security tooling"]

      subgraph ENV["One environment (×3: dev · stage · prod)"]
        direction TB
        subgraph PLAT["Platform account"]
          direction LR
          VPC["Shared VPCs<br/>+ subnets shared (RAM)"]
          SS["Shared services"]
          STATE[("Terraform state<br/>all products, this env")]
          ECR[("Container registry")]
          ARGO["ArgoCD hub (EKS)"]
        end
        subgraph PA["Product A account"]
          EKSA["EKS (spoke)"]
          DATAA[("Data services")]
        end
        subgraph PB["Product B account"]
          EKSB["EKS (spoke)"]
          DATAB[("Data services")]
        end
      end
    end

    VPC -. "shared subnets" .-> PA
    VPC -. "shared subnets" .-> PB
    ARGO -->|"deploys to"| EKSA
    ARGO -->|"deploys to"| EKSB
    ECR -->|"images pulled by"| EKSA
    ECR -->|"images pulled by"| EKSB
    PIPE["Pipelines (OIDC, short-lived credentials)"] -->|"apply infra"| PA
    PIPE -->|"apply infra"| PB
    PIPE -.->|"read/write state"| STATE
    POL -.->|"constrain"| ENV
    ENV -->|"audit and security logs"| SEC
```

## How to read it
1. **Platform account = shared concerns.** Network, state, registry, deployment hub, shared services.
2. **Product accounts = workloads.** Each product owns its clusters and data services, nothing else.
3. **Same shape × three.** The dev platform account never touches prod; isolation is structural.
4. **Two separate paths into a product account:** pipelines apply *infrastructure*; the hub ArgoCD deploys *applications*. Neither is a human with console access.
5. **Security sits outside the environments:** logs flow out to a security account; organization policies flow in (target state).
