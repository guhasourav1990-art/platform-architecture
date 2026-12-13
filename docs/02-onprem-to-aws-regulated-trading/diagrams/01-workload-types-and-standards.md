# Diagram 1: Workload types and the shared standards layer

Different products, different workloads, one operating model.

```mermaid
flowchart TB
    subgraph INV["Workload inventory"]
      W1["Stateless services"]
      W2["Vendor / legacy middleware"]
      W3["Simple web apps"]
      W4["File transfer · search · relational data"]
    end

    W1 --> P1["Path 1: EKS + GitOps"]
    W2 --> P2["Path 2: EC2 + auto scaling<br/>golden image · config as code"]
    W3 --> P3["Path 3: Elastic Beanstalk<br/>(illustrative)"]
    W4 --> P4["Path 4: Managed services"]

    subgraph STD["Shared standards (the same for every path)"]
      direction LR
      S1["Landing zone<br/>accounts · guardrails"]
      S2["Terraform modules"]
      S3["CI/CD templates<br/>reusable workflows"]
      S4["Identity<br/>OIDC · roles · IRSA"]
      S5["Logging + audit"]
      S6["Tagging + cost"]
      S7["Access management"]
    end

    P1 --> STD
    P2 --> STD
    P3 --> STD
    P4 --> STD
    STD --> OUT(["Consistent, auditable, repeatable operations<br/>across products"])
```

## How to read it
1. **Left to right:** every workload is classified once; the type decides its path, not the team's preference.
2. **Bottom bar:** the standards are identical for all paths. This is where the platform team's leverage comes from.
3. **Exceptions:** a workload that fits no path needs a short written justification and a named owner.

## What "standard" means in practice
- One account layout and one set of baseline controls.
- One Terraform module set (compute, network, data, identity).
- One pipeline template per path, parameterized per product.
- One logging, tagging and access convention, enforced by policy.
