# ADR-0003: Delivery platform: Terraform + GitHub Actions OIDC + GitOps

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
The legacy delivery chain (older source control, older CI server, configuration-management tooling) is hard to audit and ties delivery to long-lived credentials and manual steps. The regulated context demands traceability, separation of duties and no standing secrets.

## Decision
- **Infrastructure:** Terraform with reusable modules; a reusable pipeline workflow runs plan on pull request and apply on merge, per environment (dev / stage / prod) with separate state and approvals.
- **Pipeline identity:** GitHub Actions authenticates to AWS through **OIDC federation**: short-lived credentials scoped per repo/environment; **no long-lived access keys**.
- **Applications on Kubernetes:** CI builds and publishes immutable images; **GitOps** (ArgoCD) reconciles desired state from per-environment overlays.
- **Source control controls:** protected branches, required reviews, **signed commits**, CODEOWNERS for sensitive paths.
- **Configuration management:** move legacy tooling to Ansible for the EC2 path (inventory first, then convert), with idempotent roles.

## Consequences
- ✅ Every production change is traceable from commit to deployment; no standing credentials.
- ✅ Reusable workflows give every product the same secure pipeline.
- ⚠️ Branch-protection rules (e.g., signed commits) will surface historical-commit problems; plan migration of history deliberately.
- ⚠️ OIDC trust policies are security-critical: scope by repo, branch and environment, and review them like code.
- 🔁 Revisit approval and promotion rules after the first production releases.
