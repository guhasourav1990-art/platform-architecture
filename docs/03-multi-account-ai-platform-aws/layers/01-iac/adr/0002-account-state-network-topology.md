# ADR-0002: Platform accounts own state, network and registry; products own workloads

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
Many products, each needing dev, stage and prod. Per-product networks and state buckets multiply operational load and inconsistency; a single shared environment destroys isolation.

## Options
1. **Everything per product account** (own VPC, state, registry): maximum autonomy, maximum duplication.
2. **One shared account for everything:** simple, no isolation.
3. **Platform accounts per environment owning shared concerns; product accounts per environment owning workloads.**

## Decision
Option 3. For each environment there is one **platform account** holding shared VPCs (shared to product accounts through AWS Resource Access Manager subnet sharing), shared services, the container registry, the Terraform state for all products in that environment, and the ArgoCD hub. Each product has its own account per environment for its workloads and clusters.

## Consequences
- ✅ Environment isolation with centralized, consistent network, state and registry.
- ✅ Product teams focus on workloads, not networking.
- ⚠️ The platform account is a high-value target and a shared dependency: tight access, strong monitoring, careful capacity and quota planning for shared VPCs.
- ⚠️ Shared subnets need clear ownership, IP planning and security-group conventions.
- 🔁 Revisit when an account outgrows its quotas or a product needs network autonomy.
