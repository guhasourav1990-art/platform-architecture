# ADR-0003: AKS cluster topology, isolation and identity

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
Many teams share the platform. We need isolation that is strong enough to trust, cheap enough to sustain, and simple enough for one platform team to operate.

## Options considered
1. **One cluster per team:** best isolation, highest cost and operational load.
2. **Few shared clusters, namespace-per-team with guardrails:** efficient; isolation depends on policy discipline.
3. **Virtual clusters / sandboxing per tenant:** stronger tenant isolation, extra complexity.

## Decision
- **Prod:** a dedicated prod cluster per region (primary + DR). **Non-prod:** one shared cluster, namespace-per-team.
- **Isolation inside clusters:** namespace per team/service; RBAC least-privilege; resource quotas and limit ranges; default-deny network policies; pod security "restricted" profile enforced by policy.
- **Cluster hardening:** private API server; managed identity; cluster API reachable only from the management network.
- **Pod identity:** workload identity (federated OIDC), never static credentials. Secrets live in the key vault and are synced by an operator.
- **Node pools:** *system* (critical add-ons only, tainted), *user on-demand* (stateful and latency-critical), *user spot* (fault-tolerant, interruptible). Autoscaling per pool; non-prod scales down off-hours.
- **Ingress:** the WAF gateway in the hub forwards to an internal ingress controller; no workload gets a public address.
- **Delivery:** GitOps (pull-based) with per-environment overlays; image promotion by tag ("build once, promote everywhere").

## Consequences
- ✅ Good cost efficiency with a clear isolation model teams can reason about.
- ✅ No long-lived secrets in the cluster; identities are auditable.
- ⚠️ Shared non-prod means noisy-neighbor and blast-radius risk: enforce quotas and keep risky experiments in ephemeral environments.
- ⚠️ Namespace isolation is policy-based; it must be tested continuously (policy conformance checks in CI and in-cluster).
- 🔁 Revisit per-team clusters for regulated or high-risk tenants, or virtual clusters for stronger multi-tenancy.
