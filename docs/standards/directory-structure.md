# Directory structure standard

Every repository in a platform should look familiar. A new engineer should know where to look before opening anything. This page defines the standard layout for each repository type, and why the types are separate.

## Why separate repository types

They change at different speeds, need different reviewers and carry different risk.

```mermaid
flowchart LR
    LZ["Landing zone<br/>accounts · guardrails · shared network<br/>changes: rarely · reviewers: platform security"]
    MOD["Module library<br/>what you can ask for<br/>changes: weekly · reviewers: platform"]
    LIVE["Live infrastructure<br/>what each product asked for<br/>changes: daily · reviewers: product plus platform"]
    GIT["GitOps repository<br/>what runs on clusters<br/>changes: many times a day · reviewers: product"]
    APP["Application repositories<br/>the code and its Dockerfile<br/>changes: constantly · reviewers: product"]
    WF["Shared workflows<br/>how everything is delivered<br/>changes: rarely · reviewers: platform"]
    DOCS["Architecture docs<br/>why it is built this way"]
    MOD -- "tagged releases" --> LIVE
    LZ -- "network and state ids" --> LIVE
    APP -- "image digest by pull request" --> GIT
    WF -. "used by" .-> APP
    WF -. "used by" .-> LIVE
    DOCS -. "explains" .-> LZ
    DOCS -. "explains" .-> MOD
```

| Repository type | Example in this portfolio | Answers |
|---|---|---|
| Landing zone | [`aws-landing-zone`](https://github.com/guhasourav1990-art/aws-landing-zone) | Which accounts exist, what are they allowed to do |
| Module library | [`terraform-modules`](https://github.com/guhasourav1990-art/terraform-modules) | What can a team ask for, and what does it get |
| Live infrastructure | [`infra-live`](https://github.com/guhasourav1990-art/infra-live) | What has each product asked for, per environment |
| GitOps | [`gitops-apps`](https://github.com/guhasourav1990-art/gitops-apps) | What should be running right now |
| Shared workflows | [`platform-workflows`](https://github.com/guhasourav1990-art/platform-workflows) | How does a change reach production |
| Architecture docs | this repository | Why |

## Polyrepo or monorepo?

| | Polyrepo (this standard) | Monorepo |
|---|---|---|
| Access control | Per repository, simple | Needs path-based ownership rules |
| Blast radius of a bad change | One repo | Everything, unless tooling limits it |
| Cross-cutting refactor | Many pull requests | One pull request |
| Tooling | Standard | Needs build graph tooling at scale |
| Fit | Platforms with distinct owners and cadences | One team, one release train |

Choose polyrepo by **change cadence and ownership**, not by habit. The split should follow who reviews and how fast things change.

## 1. Module library

```
terraform-modules/
├── README.md                  what is here and how to use a module
├── modules/
│   └── <capability>/          one folder per capability (network, database, queue ...)
│       ├── main.tf
│       ├── variables.tf       typed, documented, validated
│       ├── outputs.tf
│       ├── versions.tf        required Terraform and provider versions
│       ├── README.md          inputs, outputs, an example call
│       └── tests/             *.tftest.hcl with a mocked cloud
├── contracts/<capability>.md  the cloud-neutral inputs and outputs
├── examples/<capability>/     a runnable call of each module
├── docs/adr/                  decisions
├── scripts/check.sh           fmt, validate, test, scan: same for local and CI
└── .github/workflows/         calls the shared workflows
```

**Rules:** modules never contain environment names or account ids; releases are immutable tags; a breaking change is a major version.

## 2. Live infrastructure (what each environment uses)

```
infra-live/
├── README.md                  how to onboard a product in five steps
├── stacks/
│   ├── platform/              shared concerns for an environment
│   └── product/               what one product gets
├── envs/<env>/                thin: inputs only (dev, stage, prod)
├── products/<name>/<env>/     thin: inputs only
├── docs/adr/
└── scripts/check.sh
```

**Rules:** structure never differs between environments, only inputs do; no raw resources unless a module is missing (and then request the module); no state, no `.tfvars` with secrets in Git.

## 3. Landing zone

```
aws-landing-zone/
├── modules/ organization · scp · account · ipam · shared-vpc · state-backend
├── live/
│   ├── management/            organization, OUs, guardrails, account list (YAML)
│   ├── ipam/                  address plan
│   └── platform/<env>/        shared VPC, state bucket per environment
├── docs/                      account model, RAM guide, bootstrap order, guardrails, ADRs
└── scripts/check.sh
```

## 4. GitOps repository

```
gitops/
├── README.md
├── base/<service>/            what is common to every environment
├── overlays/<env>/            per-environment patches (replicas, limits, image digest)
├── apps/                      ArgoCD applications, one per service per environment
├── hub/<env>/                 the hub ArgoCD's own bootstrap (app-of-apps) per environment
└── scripts/check.sh           kustomize build for every overlay, schema validation
```

**Rules:** only reviewed pull requests change it; the image **digest** is the only thing automation edits; rollback is a revert.

## 5. Application repository

```
orders-api/
├── README.md                  what it does, how to run it, who owns it
├── src/                       the code
├── tests/
├── Dockerfile                 small base image, non-root user
├── .github/workflows/         build.yml and promote.yml, copied from shared examples
├── deploy/                    optional: service-specific manifests proposed to the GitOps repo
├── CODEOWNERS
└── docs/runbook.md            alerts, dashboards, rollback, on-call notes
```

## 6. Shared workflows

```
platform-workflows/
├── .github/workflows/         reusable workflows (workflow_call)
├── examples/                  caller files to copy
└── docs/                      identity, hardening, rollout of new versions
```

## 7. Architecture documentation

```
platform-architecture/
├── README.md                  hero stories and map
├── docs/
│   ├── decisions/             decision map: every question and where it was answered
│   ├── standards/             this folder
│   ├── system-design/         pointer to the system-design repository
│   ├── 0N-<story>/            a complete architecture with diagrams and ADRs
│   └── roadmap/
└── templates/                 ADR and design templates
```

## Every repository, always

| File | Why |
|---|---|
| `README.md` with a **Verified status** table | Honest about what is proven and what is not |
| `scripts/check.sh` | One command for local and CI checks |
| `CODEOWNERS` | A named reviewer for every path |
| `.gitignore` for state and local files | No state or secrets committed |
| `docs/adr/` | Decisions next to the code they shape |
| `LICENSE` (public repos) | Clear reuse terms |
| Branch protection on `main` | Review and green checks required |
