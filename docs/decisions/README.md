# Decision map

31 architecture decision records, grouped by the question each one answers. Read the group that matches the problem you have. Each record states the options considered, the trade-offs and the consequences; see [conventions](../conventions.md) for the format and the ✅ in place / 🎯 target-state labels.

## 1. How does infrastructure get deployed?

The thread: **one paved road, reviewed changes, no one applies from a laptop.**

| Decision | The call it makes |
|---|---|
| [Module library as a product](../03-multi-account-ai-platform-aws/layers/01-iac/adr/0001-module-library-as-a-product.md) | Reusable modules are versioned, tested and owned like a product |
| [Platform accounts own state, network, registry](../03-multi-account-ai-platform-aws/layers/01-iac/adr/0002-account-state-network-topology.md) | Products own workloads only; shared foundations have one owner |
| [Gated apply pipeline](../03-multi-account-ai-platform-aws/layers/01-iac/adr/0003-gated-apply-pipeline.md) | Plan on every pull request, gated apply, reviewed plan to prod |
| [Enforce the module-only path](../03-multi-account-ai-platform-aws/layers/01-iac/adr/0004-enforcing-the-module-path.md) | Prevent, check, detect: raw resources are the exception (🎯 target) |
| [Delivery platform: Terraform + OIDC + GitOps](../02-onprem-to-aws-regulated-trading/adr/0003-delivery-platform-oidc-gitops.md) | Pipelines use short-lived identity, no stored keys |
| [Hub per environment, app-of-apps](../03-multi-account-ai-platform-aws/layers/02-gitops/adr/0001-hub-per-environment-app-of-apps.md) | One ArgoCD hub per environment manages product clusters remotely |
| [Build once, promote by copy](../03-multi-account-ai-platform-aws/layers/02-gitops/adr/0002-build-once-promote-by-copy.md) | The same image artefact moves through environments |
| [Kustomize base and overlays](../03-multi-account-ai-platform-aws/layers/02-gitops/adr/0003-kustomize-base-and-overlays.md) | Only inputs differ between environments |

Working code for this group: [terraform-modules](https://github.com/guhasourav1990-art/terraform-modules) (modules), [infra-live](https://github.com/guhasourav1990-art/infra-live) (product infrastructure), [gitops-apps](https://github.com/guhasourav1990-art/gitops-apps) (delivery).

## 2. How is the network and the cluster shaped?

| Decision | The call it makes |
|---|---|
| [Hub-and-spoke with a central firewall](../01-greenfield-aks-platform-azure/adr/0001-hub-spoke-topology.md) | Shared inspection point, isolated spokes |
| [Cluster topology, isolation and identity](../01-greenfield-aks-platform-azure/adr/0003-aks-cluster-topology.md) | How many clusters, what is shared, how workloads authenticate |
| [Standard paths by workload type](../02-onprem-to-aws-regulated-trading/adr/0002-workload-types-and-standards.md) | A few paved paths, one set of shared standards |

## 3. How does it stay up?

| Decision | The call it makes |
|---|---|
| [Active-passive DR with priority routing](../01-greenfield-aks-platform-azure/adr/0002-active-passive-dr-routing.md) | Cheap failover that can be rehearsed |
| [Recovery tiers and a multi-AZ baseline](../03-multi-account-ai-platform-aws/layers/06-disaster-recovery/adr/0001-recovery-tiers-and-multi-az-baseline.md) | Cross-region only where the tier justifies the cost |
| [Rebuild from code, replicate the hard parts](../03-multi-account-ai-platform-aws/layers/06-disaster-recovery/adr/0002-rebuild-from-code-and-replicate-the-hard-parts.md) | Effort goes to data and dependencies, not servers |
| [SLOs and error budgets](../01-greenfield-aks-platform-azure/adr/0004-slos-and-error-budgets.md) | A policy that gives reliability targets teeth |
| [Symptom-based alerting and paging](../03-multi-account-ai-platform-aws/layers/03-observability/adr/0003-symptom-based-alerting-and-paging.md) | Page on user-visible symptoms; chat for the rest |
| [Platform-delivered agent and default monitors](../03-multi-account-ai-platform-aws/layers/03-observability/adr/0001-platform-delivered-agent-and-default-monitors.md) | Telemetry arrives with the platform, not per team |
| [Evidence-based backend evaluation](../03-multi-account-ai-platform-aws/layers/03-observability/adr/0002-evidence-based-backend-evaluation-and-log-tiering.md) | Evaluate a cheaper backend on data, tier logs, keep an exit |

## 4. How does it stay secure?

| Decision | The call it makes |
|---|---|
| [Three identity planes, no long-lived credentials](../03-multi-account-ai-platform-aws/layers/04-security/adr/0001-three-identity-planes-no-long-lived-credentials.md) | People, application users and machines are separate |
| [One secrets plane, automatic certificates](../03-multi-account-ai-platform-aws/layers/04-security/adr/0002-one-secrets-plane-and-automatic-certificates.md) | Secrets synced by an operator; certificates renew themselves |
| [Security as code: prevent, check, detect](../03-multi-account-ai-platform-aws/layers/04-security/adr/0003-security-as-code-prevent-check-detect.md) | Same controls for people and for AI |

## 5. What does it cost?

| Decision | The call it makes |
|---|---|
| [Tag contract and attribution](../03-multi-account-ai-platform-aws/layers/05-finops/adr/0001-tag-contract-and-attribution.md) | Attribution before chargeback |
| [Measure idle capacity, then consolidate](../03-multi-account-ai-platform-aws/layers/05-finops/adr/0002-measure-then-consolidate-capacity.md) | Evidence first, then autoscaler and flexible capacity |
| [Showback to chargeback](../01-greenfield-aks-platform-azure/adr/0005-finops-chargeback.md) | Tagging, cost allocation, then showing teams their bill |

## 6. How do teams move faster safely?

| Decision | The call it makes |
|---|---|
| [Namespace per pull request, with expiry](../03-multi-account-ai-platform-aws/layers/07-ephemeral-environments/adr/0001-namespace-per-pr-with-ttl.md) | Preview environments driven by Git, gone automatically |
| [Disposable data, shared dependencies](../03-multi-account-ai-platform-aws/layers/07-ephemeral-environments/adr/0002-disposable-data-and-shared-dependencies.md) | Isolation rules for what cannot be disposable |
| [Parallel-run migration with gates](../02-onprem-to-aws-regulated-trading/adr/0001-parallel-run-migration.md) | Move without losing control; always a rollback path |
| [Choosing a cloud early](../01-greenfield-aks-platform-azure/adr/0006-choosing-azure-early.md) | Recording a platform choice as a decision, not an accident |

## 7. How does AI fit in safely?

| Decision | The call it makes |
|---|---|
| [AI works only through the pull request path](../03-multi-account-ai-platform-aws/layers/08-ai-orchestrator/adr/0001-ai-operates-only-through-the-pull-request-path.md) | No apply rights; same controls as a human |
| [Module-grounded generation](../03-multi-account-ai-platform-aws/layers/08-ai-orchestrator/adr/0002-module-grounded-generation-and-missing-module-escalation.md) | A missing module escalates, never improvises |
| [Automated checks plus focused human review](../03-multi-account-ai-platform-aws/layers/08-ai-orchestrator/adr/0003-security-review-framework-and-evaluations.md) | Quality governed by evaluations |

## Reading order if you have 15 minutes

1. Module library as a product → 2. Gated apply pipeline → 3. Recovery tiers → 4. AI works only through the pull request path.

Then see the [system-design track](../system-design/README.md) for the same reasoning applied to classic design problems.
