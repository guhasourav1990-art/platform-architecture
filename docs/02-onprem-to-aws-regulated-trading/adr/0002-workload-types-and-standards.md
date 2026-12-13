# ADR-0002: A few standard paths by workload type, one set of shared standards

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
Multiple products with different workloads. Treating each as a special case produces N snowflake estates; forcing everything onto one platform (say, containers) fails for vendor middleware and simple apps.

## Options
1. **Everything on Kubernetes:** uniform, but forces awkward lifts and wastes effort on simple apps.
2. **Per-product freedom:** fast locally, chaos globally.
3. **A small set of standard paths, one per workload type, sharing the same underlying standards.**

## Decision
Option 3. Four paths: **EKS + GitOps** (stateless services), **EC2 with auto scaling and golden images** (vendor/legacy middleware), **managed platform** (simple web apps, illustrative: Elastic Beanstalk), **managed services** (file transfer, search, relational). Every path inherits the same landing zone, Terraform modules, pipeline templates, identity, logging, tagging and access conventions.

## Consequences
- ✅ Onboarding a new product is classification + parameters, not a new design.
- ✅ Cross-product operations (patching, audit, cost) work the same everywhere.
- ⚠️ Every extra path is a long-term support cost: resist adding more; require justification for exceptions.
- ⚠️ Standards must be easy to adopt (templates, docs, examples) or teams will route around them.
- 🔁 Revisit annually: retire paths nobody needs, promote exceptions that became common.
