# Standards

The conventions a platform team writes down once so every team builds the same way. Each page is a reference to copy from.

| Page | Use it when |
|---|---|
| [Naming conventions](naming-conventions.md) | Creating any resource, repository, tag, image or branch |
| [Directory structure](directory-structure.md) | Starting a repository, or reviewing whether one follows the standard |
| [DevOps strategies](devops-strategies.md) | Explaining or choosing how changes reach production, with nine strategy diagrams |
| [Hub-and-spoke, in depth](hub-and-spoke.md) | Designing networks, accounts or GitOps controllers with shared centres |

## The implementations behind them

| Repository | Shows |
|---|---|
| [`aws-landing-zone`](https://github.com/guhasourav1990-art/aws-landing-zone) | Account model, guardrails, shared VPC through RAM, state backend |
| [`terraform-modules`](https://github.com/guhasourav1990-art/terraform-modules) | The centralized module library |
| [`infra-live`](https://github.com/guhasourav1990-art/infra-live) | How products call modules per environment |
| [`gitops-apps`](https://github.com/guhasourav1990-art/gitops-apps) | Base and overlays, ArgoCD applications |
| [`platform-workflows`](https://github.com/guhasourav1990-art/platform-workflows) | The shared infrastructure and image delivery workflows |

> All names, accounts and ranges are placeholders. Capabilities not yet run are marked 🎯 in each repository's verified-status table.
