# Layer 4: Security

**One sentence:** three identity planes (people, application users, machines) and one secrets plane, so that nobody holds a long-lived credential, every access is granted by group or role and revoked in one place, and the controls that matter are enforced by the platform rather than remembered by engineers.

> **Ownership:** the platform owner designs the security architecture and its standards; implementation is shared with a security-focused teammate. This layer is written so that the design stays coherent while the work is distributed.

## The story in three beats

1. **Identity is the perimeter.** One workforce identity provider fronts AWS, the GitOps hub and the tooling. A separate identity service signs users into the applications the platform hosts. Machines never use passwords: they federate in.
2. **Secrets are never in Git.** A single secrets store, synced into clusters on demand, rotated automatically; certificates renew themselves.
3. **Controls are code.** Baselines, policy checks and detection run on every change and continuously. The AI orchestrator is held to the same controls as a human (see the AI layer).

## Adoption phases

**Foundation**: build first; everything else depends on it. **Next**: add once the foundation is in use. **Later**: when scale, risk or regulation justifies the cost. This is a suggested order for adopting the pattern, not a report on any organisation.

| Capability | Phase |
|---|---|
| Workforce single sign-on to AWS accounts, mapped from directory groups | Foundation |
| Workforce single sign-on to the GitOps hub and engineering tools | Foundation |
| Humans receive short-lived (about an hour) credentials through an access broker into boundary-limited roles; sensitive actions need just-in-time approval | Foundation |
| Application sign-in handled by a dedicated identity service for hosted apps | Foundation |
| Pipelines authenticate by OIDC federation to short-lived roles; no stored keys | Foundation |
| Every pipeline role's trust scoped to a branch or environment | Later |
| Pods assume cloud roles through workload identity (IRSA); no node-wide permissions | Foundation |
| Secrets in a managed secrets store, synced into clusters by an operator | Foundation |
| Load-balancer certificates issued by the cloud certificate authority, DNS-validated, with expiry monitors | Foundation |
| Automated secret rotation, designed per secret type | Later |
| In-cluster certificate manager with automatic renewal | Later |
| Encryption at rest with managed keys | Foundation |
| Isolated security and audit account, separate from workload accounts | Foundation |
| Security posture service plus periodic benchmark scans; static IaC scanning in CI | Foundation |
| Findings become de-duplicated tickets routed to the owning product's security champion | Foundation |
| Pod Security Standards set to restricted | Foundation |
| Organisation policies that prevent changes outside the pipeline role | Later |
| Identity provider configuration (apps, groups, role mappings) managed as code | Later |
| Image signing and admission verification; admission policy for pod standards; default-deny network policy; service mesh with mutual TLS | Later |
| Periodic access reviews with evidence; break-glass drill | Later |
| Threat model per layer, reviewed on change | Later |

## 1. The identity planes

```mermaid
flowchart LR
    subgraph H["People (workforce)"]
      P["Engineer"] --> IDP["Workforce identity provider<br/>MFA · groups"]
      IDP --> AWSSSO["AWS accounts<br/>via SSO permission sets"]
      IDP --> ARGO["GitOps hub<br/>group → role"]
      IDP --> TOOLS["Observability · CI · tickets"]
    end
    subgraph A["Application users"]
      U["End user"] --> KC["Application identity service<br/>realms · OIDC"]
      KC --> APPS["Hosted applications"]
    end
    subgraph M["Machines"]
      GHA["CI pipeline"] -- "OIDC token" --> ROLE["Short-lived cloud role"]
      POD["Pod"] -- "workload identity" --> ROLE2["Scoped cloud role"]
    end
    SM[("Secrets store")] -. "operator syncs" .-> POD
    IDP -. "🎯 optional federation" .-> KC
```

| Plane | Who | Mechanism | Rule |
|---|---|---|---|
| Workforce | Engineers, operators | SSO with MFA, group-to-role mapping | Access is group membership; leaving the group removes access everywhere |
| Application users | End users of hosted apps | A dedicated identity service with realms per product | App teams never build their own login |
| Machines | Pipelines, pods, the AI orchestrator | OIDC federation and workload identity | No long-lived keys anywhere; trust is scoped to repository, branch and environment |

## 2. Secrets and certificates

```mermaid
flowchart LR
    SRC["Secret created or rotated<br/>in the secrets store"] --> ESO["Operator in each cluster<br/>reads with its own scoped role"]
    ESO --> K8S["Kubernetes secret<br/>in the owning namespace only"]
    K8S --> APP["Application"]
    CM["Certificate manager"] --> ING["Ingress / mesh certificates<br/>auto-renewed"]
```

- Secrets are referenced by name in Git; values never are.
- Each cluster's operator can read only the paths for its environment and product.
- Rotation is scheduled and automatic; a failed rotation alerts.
- Certificates are issued and renewed by the certificate manager; expiry is monitored as a backstop.

## 3. Defence in depth

| Stage | Control | Where it lives |
|---|---|---|
| Before merge | Static IaC scanning, policy-as-code on the plan, secret scanning | CI on every PR (layer 1) |
| At change time | Reviewed plan applied by the pipeline role only | Gated apply (layer 1, ADR-0003) |
| At runtime | Admission policy, workload identity, network policy | Cluster add-ons (layer 2) 🎯 for signing |
| Continuously | Security posture service, benchmark scans, drift and tag detection | Security account, detective controls |
| On the account boundary | Organisation policies, isolated audit account, centralised logs | Layer 1, ADR-0004 🎯 |

## 4. Failure modes

| What fails | How it is detected | Mitigation |
|---|---|---|
| Workforce IdP outage | Sign-in failures | Tested break-glass role with alerting; critical paths documented |
| Application identity service down | Login errors, availability SLO | Replicated deployment, SLO and runbook (layer 3) |
| CI role trust too broad | Policy check on trust conditions | Trust scoped to repo, branch, environment; reviewed in module |
| Secret leaked in a repo | Secret scanning on PR and history | Rotate immediately; rotation is routine, so it is safe |
| Certificate expires | Expiry monitor | Auto-renew; alert at a safe margin |
| Over-broad IAM from generated code | Plan policy checks, review | Modules ship least-privilege defaults; AI uses modules only |

## 5. Decisions

| ADR | Decision | Status |
|---|---|---|
| [0001](adr/0001-three-identity-planes-no-long-lived-credentials.md) | Separate identity planes for people, application users and machines; no long-lived credentials | Accepted |
| [0002](adr/0002-one-secrets-plane-and-automatic-certificates.md) | One secrets store, synced by an operator, rotated and renewed automatically | Accepted |
| [0003](adr/0003-security-as-code-prevent-check-detect.md) | Security controls as code across prevent, check and detect | Accepted (enforcement phases 🎯) |
