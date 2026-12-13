# ADR-0006: Choosing Azure early, after an initial start elsewhere

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
Early prototyping began on Google Cloud (GKE and managed services). Before the production platform was built, the team had to decide where it would live. Cloud choices are cheapest to change *before* data and operational habits accumulate ("data gravity" and "habit gravity" both grow with every month in production).

## Decision drivers
**Primary: cost and commercial terms.** The organisation could obtain materially better pricing and commercial terms (an enterprise agreement, committed-spend benefits, credits) from Azure than from the alternative. For a platform expected to scale to millions of users, the cost curve and the negotiated deal outweighed other differences.

**Also weighed:**
- Managed-service parity for what the platform needs (Kubernetes, SQL, cache, secrets, networking, monitoring).
- Region and data-residency availability for the target user base.
- Skills the team can hire and retain, and the support ecosystem.
- Portability: how much of the work survives a future change of mind.

## Options considered
1. **Stay on the initial cloud:** zero switching cost; accept the fit gaps above.
2. **Switch early, build production from scratch on the chosen cloud:** small switching cost now; clean foundation.
3. **Run both (multi-cloud from day one):** maximum optionality, highest complexity and cost; not justified at this stage.

## Decision
Switch early (option 2) and build the production platform **greenfield on Azure**. Treat the initial prototype as a learning environment, not a migration source.

**What carried over unchanged:** container images, Kubernetes manifests (via Kustomize overlays), Terraform patterns and module conventions, CI/CD concepts, observability and SLO practices.
**What was rebuilt:** identity binding, network topology, managed data services, ingress, secrets, policy, monitoring integration.

## GCP → Azure → AWS translation (for the rebuilt parts)

| Concern | GCP | Azure | AWS |
|---|---|---|---|
| Kubernetes | GKE | AKS | EKS |
| Pod → cloud identity | Workload Identity | Workload Identity (federated OIDC) | IRSA / Pod Identity |
| Container registry | Artifact Registry | ACR | ECR |
| Object storage | GCS | Blob Storage | S3 |
| Managed relational DB | Cloud SQL | Azure SQL / Flexible Server | RDS / Aurora |
| Cache | Memorystore | Azure Cache for Redis | ElastiCache |
| L7 ingress | Cloud Load Balancing | App Gateway (WAF) + ingress controller | ALB + ingress controller |
| Secrets | Secret Manager | Key Vault | Secrets Manager |
| Monitoring | Cloud Operations | Azure Monitor / managed Prometheus | CloudWatch / managed Prometheus |

## Consequences
- ✅ Clean foundation designed for the final topology, with no migration risk or double-running cost.
- ✅ Portable building blocks (containers, manifests, Terraform conventions) keep a future change of cloud affordable.
- ⚠️ Some prototype learning is thrown away; the rebuilt parts must be re-verified.
- ⚠️ Early choice is made with limited production data; mitigate with the portability rules above.
- ⚠️ A commercial deal is a moving target: the discount that tipped the decision can change at renewal, so keep exit costs low (portability) and track unit economics.
- 🔁 Revisit when commercial, regulatory or regional factors change materially, using the same drivers.
