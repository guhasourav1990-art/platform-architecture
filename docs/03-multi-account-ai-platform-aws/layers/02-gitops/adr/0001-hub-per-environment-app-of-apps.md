# ADR-0001: One ArgoCD hub per environment, app-of-apps, product clusters managed remotely

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
Many products, each with a cluster per environment. We need one consistent way to deploy to all of them, strong environment isolation, and a small number of control points to secure and operate.

## Options
1. **ArgoCD in every product cluster:** autonomy, but N control planes to patch, secure and keep consistent.
2. **One ArgoCD for all environments:** fewest components, but one compromised or misconfigured control plane reaches production.
3. **One hub per environment in the platform account, managing the product clusters of that environment.**

## Decision
Option 3. Each environment's platform account runs a hub ArgoCD on EKS. It manages the product clusters of **that environment only**. A **root-bootstrap** application starts an **app-of-apps** tree: the bootstrap folder holds one Application per product microservice, each pointing at that service's overlay for the environment. **AppProjects** per product bound which sources, clusters and namespaces each product's applications may use.

## Consequences
- ✅ Environment isolation is structural: the dev hub cannot deploy to prod clusters.
- ✅ A small, well-secured set of control planes (three) instead of one per product.
- ✅ Adding a product or service is adding folders and manifests, reviewed in Git.
- ⚠️ A hub is a critical, high-privilege system: harden it, back it up, monitor it, and design its own DR.
- ⚠️ Remote cluster credentials are sensitive: use short-lived, least-privilege access and rotate.
- 🔁 Revisit with ApplicationSets to generate Applications from templates as the service count grows.
