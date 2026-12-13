# platform-architecture

Production-grade reference architectures for cloud platforms, written from hands-on experience of greenfield platforms taken live, cloud migrations of regulated estates, and an organisation-wide multi-account platform with AI-assisted self-service on top.

Each architecture is designed to be **adopted**: it states the problem, the constraints, the decision and its trade-offs, the failure modes, and what would be revisited. Everything is original and generalized; nothing here reproduces any organisation's internal systems.

## Start here

| # | Architecture | Cloud | The question it answers | Status |
|---|---|---|---|---|
| 01 | [Greenfield Kubernetes platform: from zero to live](docs/01-greenfield-aks-platform-azure/README.md) | Azure (AWS equivalents) | How do you stand up a secure, resilient, measurable, cost-aware platform from nothing and take it live? | v1 |
| 02 | [On-premises to AWS for a regulated trading platform](docs/02-onprem-to-aws-regulated-trading/README.md) | AWS | How do you move a live, regulated estate to the cloud without losing control, and make many different products operate the same way? | v1 |
| 03 | [Multi-account platform with AI-assisted self-service](docs/03-multi-account-ai-platform-aws/README.md) | AWS | How do you run one platform for many products (IaC, GitOps, observability, security, FinOps, DR, ephemeral environments) and put AI on top safely? | v1 (all layers) |

## Ways in

| If you want to see… | Go to |
|---|---|
| **The whole platform as a product**: every repository, who owns it, one environment drawn, a team's journey | [Platform as a product](docs/platform-as-a-product.md) |
| **Standards to copy**: naming, directory structure, nine DevOps strategies as diagrams, hub-and-spoke in depth | [Standards](docs/standards/README.md) |
| **How decisions are made**: every architecture choice with options and trade-offs, grouped by the question it answers (starting with how infrastructure gets deployed) | [Decision map](docs/decisions/README.md) |
| **System design reasoning**: worked designs with numbers, failure modes and what I would revisit | [System design track](docs/system-design/README.md) |
| **What is being built next**: planned AI-infrastructure projects, ordered, with first milestones | [Project roadmap](docs/roadmap/projects.md) |

## The story in one page

Each architecture answers a harder version of the same question: **how do you make a platform safe, fast and cheap for many teams at once, and keep it that way?**

1. **01: Build it right from zero.** A greenfield Kubernetes platform taken live: network, cluster, reliability targets and cost model designed together, with the decision to choose a cloud early recorded as a decision rather than an accident.
2. **02: Move without losing control.** A regulated estate moved to the cloud in parallel with its old home, with gates and rollback, and a deliberate standard so that very different products operate the same way.
3. **03: Make the platform a product, then put AI on top.** One standard for many products and accounts, delivered as a **module library**, **GitOps**, **observability**, **security**, **FinOps**, **disaster recovery** and **ephemeral environments**. On top sits the **AI orchestrator (AIDLC)**, where plain-language requests become reviewed pull requests that pass the same controls as a human's, and a missing module is escalated, never improvised.

**What ties them together**
- **The platform is a product.** It has users, a roadmap, defaults that make the right thing easy, and measures of adoption.
- **Controls are code.** Prevent, check, detect: the same for people and for AI.
- **Every decision is recorded** with its options and trade-offs, and capabilities are placed in adoption phases (Foundation, Next, Later). Architecture 03 includes an [adoption roadmap](docs/03-multi-account-ai-platform-aws/README.md#adoption-roadmap) and a [lessons file](docs/03-multi-account-ai-platform-aws/lessons-learned.md), because knowing what to build first matters as much as the target.
- **Reliability and cost are designed in:** SLOs and recovery tiers on one side, attribution and consolidation on the other.

## Skills this portfolio demonstrates

| Area | Where to look |
|---|---|
| Multi-cloud architecture (Azure, AWS; GCP experience in the translation tables) | 01, 02, 03 |
| Landing zones and multi-account design | 03 layer 1, 03 diagrams |
| Infrastructure as Code governance and a module library as a product | 03 layer 1 and catalogue |
| GitOps, progressive delivery, build once and promote | 03 layer 2, 02 ADR 0003 |
| Observability strategy and cost-aware tooling decisions | 03 layer 3 |
| Zero-long-lived-credential security and controls as code | 03 layer 4 |
| FinOps and capacity engineering | 01 ADR 0005, 03 layer 5 |
| Reliability engineering: SLOs, error budgets, DR tiers and exercises | 01 ADR 0004, 03 layer 6 |
| Developer experience: ephemeral environments, paved roads | 03 layer 7 |
| Safe AI adoption in platform engineering (AIDLC) | 03 AI orchestrator |
| Migration strategy for regulated workloads | 02 |

## How to read each architecture

Every architecture is layered so that complex work stays easy to read:

1. **Level 0: the picture.** One page, one or two simple diagrams.
2. **Level 1: the system.** Detailed diagrams, each zooming into part of Level 0.
3. **Level 2: the decisions.** Architecture decision records (ADRs): options, trade-offs, consequences.
4. **Cross-cutting views:** requirements → decisions traceability, failure modes, and a Well-Architected view.

## Reading conventions

- **Foundation / Next / Later** are adoption phases for the pattern, not a report on any organisation. Numbers are design targets.
- Numbers (SLOs, recovery targets) are **design targets**, not reported results. Outcomes live in the author's profile.
- Diagram and ADR conventions are in [docs/conventions.md](docs/conventions.md); terms are in [docs/glossary.md](docs/glossary.md).

## Standards this repo follows

- **Decision records:** [MADR](https://adr.github.io/madr/)-style (context, drivers, considered options with pros and cons, outcome, consequences), immutable once accepted: supersede instead of rewriting.
- **Diagrams as code:** Mermaid in Markdown, structured in C4-style zoom levels, rendered natively by GitHub. See the conventions.
- **Review lens:** cloud Well-Architected pillars (reliability, security, cost, operational excellence, performance, sustainability).
- **Reliability practice:** SLOs, error budgets and burn-rate alerting, as described in the SRE literature.

## Repository map

```
platform-architecture/
├── README.md
├── docs/
│   ├── conventions.md            diagram + ADR conventions
│   ├── glossary.md
│   ├── decisions/                decision map: all ADRs by question
│   ├── system-design/            pointer to the system-design repository
│   ├── roadmap/                  planned projects
│   ├── design/                   how this portfolio itself is designed
│   ├── 01-greenfield-aks-platform-azure/
│   ├── 02-onprem-to-aws-regulated-trading/
│   └── 03-multi-account-ai-platform-aws/
└── templates/
    └── adr-template.md
```

## Implementation repositories

The platform is implemented as a set of repositories, each built and checked locally, currently private on GitHub and made public after review. The [platform-as-a-product map](docs/platform-as-a-product.md) shows how they fit together.

| Repository | What it proves | State |
|---|---|---|
| [aws-landing-zone](https://github.com/guhasourav1990-art/aws-landing-zone) | Account model, guardrails, shared VPC through RAM, state bucket per environment | ✅ validated, 9 mocked tests, scanned; 🎯 not applied |
| [terraform-modules](https://github.com/guhasourav1990-art/terraform-modules) | Central module library: contract-first, tagged releases (`v0.2.0`), eight AWS modules | ✅ validated, tested with a mocked cloud, scanned; 🎯 not applied |
| [platform-workflows](https://github.com/guhasourav1990-art/platform-workflows) | Shared pipelines: saved-plan Terraform, build once, sign, promote by digest, GitOps bump | ✅ YAML valid, actions pinned; 🎯 never run on GitHub |
| [infra-live](https://github.com/guhasourav1990-art/infra-live) | Platform-owned live stacks per environment: hub cluster and registry | ✅ validated, tested, scanned; 🎯 not applied |
| [argocd-platform](https://github.com/guhasourav1990-art/argocd-platform) | Hub ArgoCD per environment, add-ons, role-based cluster registration | ✅ rendered and checked; 🎯 not installed on a cluster |
| [gitops-apps](https://github.com/guhasourav1990-art/gitops-apps) | What runs: product, service and environment folders, digest-pinned images | ✅ rendered and scanned; 🎯 not run on a cluster |
| [example-product](https://github.com/guhasourav1990-art/example-product) | How a team pulls modules by tag and uses the pipelines | ✅ validated, tested, scanned; 🎯 not applied |
| [learn-by-building](https://github.com/guhasourav1990-art/learn-by-building) | Learning guides and projects | ✅ 55 projects with diagrams |
| [ai-infra-projects](https://github.com/guhasourav1990-art/ai-infra-projects) | Eight in-depth AI infrastructure and AIDLC guides: gateway, serving, GPU fair share, incident copilot, agent guardrails, eval-gated rollout, observability and cost, infrastructure copilot | ✅ written with diagrams, structure checked; 🎯 not built |

Nothing in these repositories has been applied to real infrastructure, and each README says so.
