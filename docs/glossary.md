# Glossary

| Term | Meaning |
|---|---|
| **ADR** | Architecture decision record: a short document capturing one decision, its options and consequences |
| **AIDLC** | AI Development Lifecycle: an operating model where AI drafts the mechanical steps, humans decide the judgements, and the platform's controls apply equally to both |
| **AppProject** | An ArgoCD construct limiting which sources, clusters and namespaces a set of applications may use |
| **App-of-apps** | An ArgoCD pattern where one root application creates other applications |
| **Break-glass** | A heavily logged, emergency-only privileged access path |
| **Chargeback / showback** | Billing teams for their cloud spend / showing them the spend without billing |
| **DR (RTO / RPO)** | Disaster recovery; recovery time objective (how long to recover) / recovery point objective (how much data may be lost) |
| **Error budget** | The allowed unreliability implied by an SLO (e.g. 99.9% → 43.2 min per 30 days) |
| **FinOps** | Practice of managing and optimizing cloud cost with engineering, finance and product |
| **GitOps** | Operating infrastructure and applications by declaring desired state in Git and reconciling it automatically |
| **Hub-and-spoke** | A network/deployment topology with a shared central hub and isolated spokes attached to it |
| **IRSA / Workload identity** | Giving a Kubernetes workload a cloud identity without static credentials |
| **Kustomize overlay** | A patch layer applied over a base set of Kubernetes manifests |
| **OIDC federation** | Letting a CI system obtain short-lived cloud credentials via a trusted identity token instead of stored keys |
| **RAM** | AWS Resource Access Manager, used here to share VPC subnets across accounts |
| **SCP** | Service control policy: an AWS Organizations guardrail limiting what accounts may do |
| **SLI / SLO** | Service level indicator (a measurement) / objective (the target for it) |
| **Burn rate** | How fast an error budget is being consumed; fast burn pages, slow burn opens a ticket |
| **Ephemeral environment** | A short-lived, production-shaped environment (here a namespace per pull request) that expires automatically |
| **Paved road** | The supported, easiest-to-use path: tested modules and defaults that make the right thing the default |
| **Recovery tier** | A class of service (T1 to T3) with agreed recovery time and data-loss targets |
| **Warm standby** | A scaled-down but running copy of an environment, ready to scale up on failover |
