# ADR-0002: Build once, promote by copying the image between per-environment registries

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
Rebuilding an image per environment risks "it worked in stage" differences and weakens provenance. Promoting by retagging inside one shared registry makes it easy to run an unpromoted image in prod by mistake.

## Options
1. **Rebuild per environment:** simple, not the same artifact.
2. **One registry, promote by tag:** one artifact, but prod can pull anything.
3. **One registry per environment; promote by copying the same image forward.**

## Decision
Option 3. CI builds, scans and pushes once to the **dev registry** on merge to main. After dev testing, a manual **promote-to-stage** workflow copies the approved image to the **stage registry**; after stage testing, a manual **promote-to-prod** workflow copies it to the **prod registry**. CI then commits the new image tag into that environment's overlay in the GitOps repository, and the environment's hub polls Git and deploys it (no image-updater: Git stays the single record). Clusters pull only from their environment's registry.

## Consequences
- ✅ Same artifact everywhere; promotion is explicit and auditable.
- ✅ Prod can only run what was deliberately promoted to its registry.
- ⚠️ Registry storage and replication cost; set lifecycle and retention policies.
- ⚠️ A copy must preserve the digest: verify equality on every promotion **(target state)**. Tags can be moved, so promoting by digest is the hardening step after tag-based promotion.
- ⚠️ Promotion is manual; add records, change-request linkage and signature checks **(target state)**.
- 🔁 Revisit automated promotion for low-risk services once verification and rollback are trusted.
