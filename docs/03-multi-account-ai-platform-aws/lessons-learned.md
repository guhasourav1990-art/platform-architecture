# Lessons learned: patterns and anti-patterns

Generalised from building a multi-account platform. These are the mistakes that recur on platform programmes, written so another team can avoid them. None of them describes a particular organisation.

## 1. Treat the network path as a cost decision
Per-GB data-processing charges on a NAT gateway add up quietly when applications read object storage through it. A free gateway endpoint removes most of that line item. **Check how traffic flows before you accept the bill.**

## 2. Names are identities
Infrastructure names often feed IAM role names, cluster names and resource identifiers. A harmless-looking environment rename can recreate a cluster. **Read every line of a plan, especially names, and never describe a plan as "only tags" until you have.**

## 3. Write for every environment from the first day
Hard-coded values for one environment break the next. Build modules and pipelines for dev, stage and prod together, so promotion never meets a surprise.

## 4. Every out-of-pipeline exception becomes future drift
A repository applied from a laptop, a chart installed by hand, a release built outside CI: each is a debt that grows. If an exception is unavoidable, record it with an owner and an expiry date.

## 5. Scope machine identity tightly
A pipeline role whose trust allows any branch or pull request in a repository is far broader than it looks. **Scope OIDC trust to a branch or environment**, and prove with a test that a pull request cannot assume the role.

## 6. Check the system, not the design document
A control can be designed and documented while almost nothing actually follows it; secret rotation is the classic case. Status comes from clusters, pipelines and tickets, not from slides. **Verify controls by testing them.**

## 7. If a secret leaks, rotate first, then clean up
Keys can appear in plaintext configuration and in Git history. History has already been copied. Rotation is the fix; cleanup is housekeeping.

## 8. Identity is tier zero
A production identity service that runs as a single replica is a single point of failure for everything behind it. Give it replicas, a highly available database, a tested upgrade path and an SLO.

## 9. GitOps that fights you has two owners
A production setting that kept reverting had three causes: a stale cache in the GitOps server, two applications owning the same resources, and a wrong health-check path. **One owner per resource.** When a system keeps undoing your change, look for a second controller.

## 10. Understand every non-default sync flag
An "apply only out-of-sync resources" option skipped recreating a renamed secret resource. Flags exist for reasons; read what each one skips before you enable it.

## 11. Promote by digest, not by tag
Tags can be moved. A release built outside the pipeline produced a different image than the one that had been tested, and left production off GitOps with a stale overlay that a routine sync would have rolled backwards. **Put production on GitOps from day one, promote by content hash, and never let one person release alone.**

## 12. A bad disruption budget blocks every upgrade
Pod Disruption Budgets protect availability during node upgrades, but a wrong budget can stop all of them. Test an upgrade drill in a lower environment.

## 13. Boring checks prevent embarrassing outages
Expired TLS certificates reached production load balancers. Certificate expiry, disk full and "did the backup succeed" are unglamorous monitors that earn their keep.

## 14. A plan you have not drilled is a hope
A real failover drill beat its recovery-time target and still found gaps: applications pointing at the primary, a missing cache, an undersized standby, a failed warm-up, and failback that left systems on the recovery side. **Test restores, not just backups, and plan the way home.**

## 15. Block new, burn down old
Blocking every existing security finding stops all work. Blocking only newly introduced critical findings stops things getting worse while the backlog shrinks. A finding with no owner never gets fixed, so route every finding to one.

## 16. Pin third-party CI actions to a commit
Tags can be repointed by whoever owns them. Pinning to a SHA turns an upstream change into a reviewed change.

## 17. A launch is not adoption
A preview-environment mechanism can be built and still be used by almost nobody. Measure how many pull requests use it, not how many times it ran.

## 18. Build the platform and the AI layer together
Designing the governed foundation at the same time as the AI delivery lifecycle means AI-generated changes flow through the same modules, gates and GitOps as human ones. The alternative, "platform first, AI later", creates a second, ungoverned path.

## 19. AI reports sound confident and can be wrong
AI-written status summaries were polished and sometimes inaccurate. **Verify against the source system**, and label impact numbers as estimates until they are measured.

## 20. Designed versus done is the most important habit
Keep one inventory as the source of truth, close work on adoption rather than delivery, give every important stream a second owner, and write down where the next person will look. Calling a design "done" is the most common way platform programmes lose credibility.
