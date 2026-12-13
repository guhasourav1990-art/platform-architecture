# ADR-0003: Kustomize base plus per-environment overlays; platform-provided workflows

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
Services differ per environment only slightly (replicas, resources, config, endpoints). Copy-pasting manifests per environment drifts; heavy templating hides what is actually deployed. Application teams also should not each invent their own pipeline.

## Options
1. **Copy manifests per environment:** explicit, drifts.
2. **Helm charts everywhere:** powerful, but values files and templates hide the final YAML.
3. **Kustomize base + overlays:** plain YAML, patches show exactly what differs.

## Decision
Kustomize. Each service has a `base/` (common) and `overlays/` for dev, stage and prod. The platform team provides and maintains the **reusable CI workflows** that every application repository calls, so build, scan, tag, push and promote behave identically for every product.

## Consequences
- ✅ What is deployed is readable and diffable; differences between environments are small, explicit patches.
- ✅ One pipeline to harden, improve and audit instead of one per team.
- ⚠️ Kustomize has limits for large conditional logic; use Helm for third-party charts that ship that way.
- ⚠️ Shared workflows are a shared dependency: version them and roll changes out progressively.
- 🔁 Revisit ApplicationSets to generate per-service Applications and reduce repetitive manifests.
