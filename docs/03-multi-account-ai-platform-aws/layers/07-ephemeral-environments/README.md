# Layer 7: Ephemeral environments

**One sentence:** every pull request can get its own short-lived, production-shaped environment in minutes, created and destroyed by the platform so that testing happens in parallel and cost stays near zero when nobody is using it.

## The story in three beats

1. **Shared dev is a queue; ephemeral is parallel.** One shared environment forces teams to take turns and hides interference. A namespace per pull request removes the queue.
2. **It reuses the platform instead of adding to it.** The same GitOps mechanism, the same manifests (an overlay for ephemeral), the same pipeline: no special tooling to maintain.
3. **Time-to-live makes it cheap.** Environments expire automatically and tear down on merge or close, so cost tracks use.

## Adoption phases

**Foundation**: build first; everything else depends on it. **Next**: add once the foundation is in use. **Later**: when scale, risk or regulation justifies the cost. This is a suggested order for adopting the pattern, not a report on any organisation.

| Capability | Phase |
|---|---|
| Namespace per pull request in a non-production cluster | Foundation |
| Environment created by a manually triggered CI action that builds a PR-tagged image and labels the PR (integration environment only) | Foundation |
| Automatic teardown on PR close and on expiry | Foundation |
| Same manifests with an ephemeral overlay; same deployment path | Foundation |
| Resource quotas per namespace; runs on the shared integration cluster | Foundation |
| Its own database branch per environment, seeded with synthetic data and never real data | Foundation |
| Reachable only over private network access | Foundation |
| Adoption across pull requests, measured, not assumed from launch | Later |
| Capacity cap on concurrent environments and a dedicated flexible-capacity pool | Later |
| Scoped, disposable credentials per environment | Later |
| Automated smoke and integration tests as a PR check against the environment | Later |
| Cost reported per environment and per team | Later |
| Ephemeral environments for infrastructure changes (not only applications) | Later |

> **Adoption is the measure:** building the mechanism is half the job. What counts is the share of pull requests that use it, not the number of launches.

## 1. Lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Developer
    participant PR as Pull request
    participant WF as Platform workflow
    participant Git as GitOps repo
    participant Argo as Environment hub (ArgoCD)
    participant K8s as Dev cluster
    Dev->>PR: Open or update PR (label: preview)
    PR->>WF: Build image, tag with PR number
    WF->>Git: Add ephemeral Application (overlay: ephemeral)
    Argo->>Git: Detect change (pull-request generator)
    Argo->>K8s: Create namespace, deploy service and its dependencies
    K8s-->>PR: Post environment URL and status
    Dev->>K8s: Test; checks run against it
    Dev->>PR: Merge or close
    PR->>WF: Trigger teardown
    WF->>Git: Remove Application
    Argo->>K8s: Delete namespace
    Note over WF,K8s: An expiry sweep removes anything left behind
```

## 2. Design choices

| Concern | Approach |
|---|---|
| Where it runs | A non-production cluster, in a dedicated pool of flexible capacity |
| How it is created | An ApplicationSet with a pull-request generator, so the Git repo drives it |
| What gets deployed | The service under test plus the minimum dependencies; everything else is shared or mocked |
| Data | A database branch per environment (an instant copy-on-write clone of an empty, migrated schema), seeded with synthetic data and dropped on teardown (see ADR-0002) |
| Access | Reachable only over private network access |
| Secrets | Scoped to the environment, synced by the secrets operator; never production |
| Limits | Namespace resource quotas and a maximum number of environments per team |
| Cost | Time-to-live (default hours), scheduled scale-down, spot-friendly nodes |

## 3. Failure modes

| What fails | How it is detected | Mitigation |
|---|---|---|
| Orphaned environments | Expiry sweep and count alert | TTL label enforced; sweep deletes expired |
| One environment starves the cluster | Quota breaches, pending pods | Quotas, per-team caps, dedicated pool |
| Shared dependency polluted by test data | Data checks in the shared service | Prefix or schema isolation; seeded disposable copies |
| Secret from a real environment leaks in | Policy check on secret paths | Ephemeral overlay can only reference ephemeral paths |
| Environment diverges from production shape | Overlay reviews | Keep the overlay small; differences are explicit patches |

## 4. Decisions

| ADR | Decision | Status |
|---|---|---|
| [0001](adr/0001-namespace-per-pr-with-ttl.md) | Namespace per pull request, driven by Git, expiring automatically | Accepted |
| [0002](adr/0002-disposable-data-and-shared-dependencies.md) | Disposable data (a database branch per environment) and minimum dependencies, with isolation rules for shared services | Accepted |
