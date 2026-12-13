# Naming conventions

Names are an interface. A good name tells you the **environment, owner and purpose** without opening the console, sorts together with its siblings, and can be parsed by a script. A bad name is the first thing an on-call engineer trips over at 3 a.m.

All examples use placeholders: organization `acme`, product `orders`, account id `111111111111`.

## Principles

1. **Lowercase, hyphen-separated** (`kebab-case`) for anything that touches DNS, URLs or object stores. Mixed case breaks in surprising places.
2. **Most general first, most specific last.** `acme-prod-orders-uploads` sorts all of prod, then all of orders.
3. **Environment is always explicit** in names that exist in more than one environment, never implied.
4. **Names carry no secrets, personal data or "temporary"/"test"/"new".** Temporary things become permanent.
5. **Respect service limits.** S3 buckets 63 characters, IAM role names 64, load balancers 32, target groups 32. Plan the pattern for the shortest limit you will meet.
6. **One pattern per resource type, written down once**, enforced by modules (the module builds the name; callers supply the parts).
7. **Do not encode what tags already say** (team, cost centre). Names identify; tags classify.

## Short codes

| Part | Values |
|---|---|
| `env` | `dev`, `stage`, `prod` (and `shared` for security and log accounts) |
| `region` | `use1` us-east-1 · `usw2` us-west-2 · `euw1` eu-west-1 · `aps1` ap-south-1 |
| `product` | short noun, 3 to 12 characters: `orders`, `billing` |
| `component` | what it is for: `uploads`, `events`, `api` |

## Pattern table

| Resource | Pattern | Example | Notes |
|---|---|---|---|
| AWS account | `<product>-<env>` · `platform-<env>` | `orders-prod` | Shared accounts: `security`, `log-archive` |
| Organizational unit | `Title-Case-Hyphen` | `Products-Prod` | Human-facing, few of them |
| Account email | `aws+<account>@<domain>` | `aws+orders-prod@example.com` | One mailbox, plus-addressing, unique per account |
| VPC (shared) | `platform-<env>` | `platform-prod` | Owned by the platform account |
| Subnet | `<vpc>-<tier>-<az-index>` | `platform-prod-private-az1` | Tier: `private`, `public`, `data` |
| Security group | `<product>-<env>-<role>` | `orders-prod-api` | Role = what attaches to it |
| IAM role, pipeline | `PascalCase` purpose | `TerraformPipeline` | Humans read these in trust policies |
| IAM role, workload | `<env>-<product>-<service>` | `prod-orders-api` | One role per workload identity |
| KMS alias | `alias/<env>-<product>-<purpose>` | `alias/prod-orders-data` | Alias is stable, keys are not |
| S3 bucket | `<org>-<env>-<product>-<purpose>-<account-id>` | `acme-prod-orders-uploads-333333333333` | Globally unique; no dots (breaks TLS wildcard) |
| Terraform state key | `<product>/<stack>/terraform.tfstate` | `orders/product/terraform.tfstate` | One bucket per environment, so env is in the bucket |
| ECR repository | `<product>/<service>` | `orders/api` | One registry per environment; same repo name everywhere |
| EKS cluster | `<env>-<region>-<purpose>` | `prod-use1-apps` | Purpose: `apps`, `platform`, `ai` |
| RDS / database | `<env>-<product>-<engine-purpose>` | `prod-orders-pg-main` | |
| Secret (Secrets Manager or parameter) | `/<env>/<product>/<service>/<name>` | `/prod/orders/api/db-url` | Path lets IAM policies match a prefix |
| DNS name | `<service>.<env>.<domain>` (prod may drop `<env>`) | `api.stage.example.com` | |
| Alarm | `<env>-<product>-<service>-<symptom>` | `prod-orders-api-5xx-rate` | Name the symptom users feel |
| CloudWatch log group | `/<env>/<product>/<service>` | `/prod/orders/api` | |
| Load balancer / target group | `<env>-<product>-<service>` (≤ 32) | `prod-orders-api` | Watch the 32-character limit |

## Tags (required on every taggable resource)

| Key | Example | Purpose |
|---|---|---|
| `environment` | `prod` | Filtering, policy |
| `product` | `orders` | Grouping |
| `owner` | `orders-team` | Who gets paged and who pays |
| `cost-center` | `cc-1234` | Showback and chargeback |
| `managed-by` | `terraform` | Tells humans not to click-edit |
| `repo` | `infra-live` | Where the code lives |
| `data-classification` | `internal` | Drives encryption and access rules |

Set the common tags once with provider `default_tags`; modules add resource-specific ones. Activate `product`, `owner` and `cost-center` as cost-allocation tags.

## Terraform code naming

| Thing | Rule | Example |
|---|---|---|
| Resource address | `snake_case`; `this` when a module makes just one; never repeat the type | `aws_s3_bucket.this`, not `aws_s3_bucket.s3_bucket` |
| Variables and outputs | `snake_case`, noun first, unit in the name when relevant | `retention_days`, `private_subnet_ids` |
| Module folder | `kebab-case`, the capability, not the vendor | `object-storage`, `kubernetes-cluster` |
| Booleans | positive and specific | `enable_flow_logs`, not `disable_logging` |
| Files | `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf` | |
| Test files | `<behaviour>.tftest.hcl` | `sharing.tftest.hcl` |

## Kubernetes and GitOps naming

| Thing | Rule | Example |
|---|---|---|
| Namespace | `<product>` or `<product>-<group>` (one cluster per environment, so env is not repeated) | `orders` |
| Labels | the Kubernetes recommended set | `app.kubernetes.io/name: api`, `app.kubernetes.io/part-of: orders` |
| ArgoCD application | `<service>-<env>` | `orders-api-prod` |
| ArgoCD project | `<product>` | `orders` |
| Kustomize overlay folder | the environment name | `overlays/prod` |
| Service account | same as the workload role, minus the environment | `orders-api` |

## Git, releases and images

| Thing | Rule | Example |
|---|---|---|
| Repository | `kebab-case`, purpose first | `platform-workflows`, `aws-landing-zone` |
| Branch | short-lived, `type/short-description` | `feat/add-queue-module` |
| Commit | Conventional Commits: `type(scope): summary` | `fix(network): lock default security group` |
| Release tag | `vMAJOR.MINOR.PATCH`, immutable | `v1.4.2` |
| Moving major tag | only for workflow libraries, so callers can follow `@v1` | `v1` |
| Image tag at build | `sha-<commit>` | `sha-4f9c2ab…` |
| Image tag after promotion | `<env>-<run-number>` | `prod-218` |
| What deployments reference | **the digest**, never a tag | `orders/api@sha256:…` |
| GitHub environment | `dev`, `stage`, `prod` | required reviewers on `prod` |

## Anti-patterns

| Anti-pattern | Why it hurts |
|---|---|
| `test`, `new`, `final`, `v2` in names | They outlive the moment |
| Environment only in a tag, not the name | Console and logs become ambiguous |
| Names that include the team | Teams reorganize; resources do not |
| Different pattern per team | Cost reports and policies stop working |
| Account ids and secrets in names | Leaks into logs and screenshots |
| Free-form names accepted by modules | Convention decays; let the module compose names |

## Make it enforceable

1. **Modules build names** from `product`, `environment` and `component` inputs.
2. **Validation blocks** reject unknown environments and over-long names.
3. **Policy as code** (a CI check) fails resources missing required tags.
4. **Guardrail:** an SCP or tag policy rejects untagged creation where the service supports it.
