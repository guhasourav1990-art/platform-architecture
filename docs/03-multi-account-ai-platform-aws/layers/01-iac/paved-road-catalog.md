# Paved-road catalogue: the services the platform offers

The module library (ADR-0001) is how teams get infrastructure. This catalogue is **what** it offers: the shared services and cluster add-ons that make up the paved road. A product team picks an item, the platform provides a tested module with security, observability, cost tags and recovery tier built in.

> **Tenancy is a design choice per service**, recorded in the table below. Services for a later adoption phase are marked 🎯.

## Data and messaging services

| Service | What it is for | Default tenancy | Module provides | Recovery tier (typical) | Cost attribution |
|---|---|---|---|---|---|
| Relational database (managed Postgres with instant copy-on-write branching; classic managed instances where needed, e.g. for the identity service) | Transactional data for services; branches also power ephemeral environments | Dedicated per product | Multi-AZ, encryption, backups, parameter defaults, alarms, secret rotation | T1 to T3 per service | Instance tagged to the owning product |
| In-memory cache (Redis or Valkey) | Caching, sessions, queues | Shared per environment in the platform account, one logical database per product | Multi-AZ replicas, encryption in transit and at rest, eviction defaults, alarms | Treated as rebuildable data | Shared cost split by usage; dedicated tagged to product |
| Lakehouse-style operational database | Analytical and operational data for data and AI workloads | Dedicated project or workspace per product, governed by platform standards | Network access pattern, identity federation, access policy, tagging | Per data classification | Tagged to product; usage reviewed by the platform |
| Streaming (Kafka: managed or in-cluster operator) | Event backbone | Dedicated per environment, topics per product 🎯 | Multi-AZ, authentication, topic templates, quotas, monitoring | T1 for critical topics | Throughput and storage allocation |
| Object storage | Artefacts, logs, backups | Per product bucket from a module | Encryption, lifecycle, access logging, no public access | Cross-region replication for T1 data | Bucket tags |

## Delivery and platform services

| Service | What it is for | Where it lives | Notes |
|---|---|---|---|
| Container registry | Images, promoted between environments | One per environment (layer 2) | Replicated cross-region for tier 1 |
| Package repository (e.g. CodeArtifact) | Private packages and cached public dependencies, and a controlled supply chain | Platform account per environment | One managed repository per team; platform owns the infrastructure, teams publish from CI. Upstream caching and dependency governance are target state 🎯 |
| Workforce identity provider | People's sign-in | External service | Layer 4 |
| Application identity service (e.g. an open-source identity provider) | Sign-in for hosted applications | Platform-run, highly available | Layer 4 |
| Secrets store and operator | Secrets for everything | Managed service, operator per cluster | Layer 4 |
| Observability agent and collector | Telemetry | Add-on, delivered by GitOps | Layer 3 |
| Cost allocation (e.g. Kubecost) | Per-namespace and workload cost | Add-on, delivered by GitOps | Layer 5 |

## Cluster add-ons delivered by GitOps

| Add-on | Purpose |
|---|---|
| Node autoscaler with consolidation (e.g. Karpenter) | Capacity that follows demand; layer 5 |
| Certificate manager 🎯 | Automatic in-cluster certificates (load-balancer certificates come from the cloud CA); layer 4 |
| External secrets operator | Sync from the secrets store; layer 4 |
| Ingress (managed load balancer controller, internal by default) | Entry to services; an edge WAF is target state 🎯 |
| Service mesh (e.g. Istio) 🎯 | Mutual TLS and traffic shifting; a later phase |
| Policy engine and admission controls | Pod standards; layer 4 🎯 |
| Telemetry agent | Layer 3 |

## Adding to the catalogue

An item is added when at least two products need it, with: a module (README, examples, tests), security and observability defaults, a recovery tier recommendation, a cost tag contract, and an owner. Items without an owner are retired.
