# ADR-0003: Plan on PR for all environments, gated apply, reviewed plan applied to prod

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
Infrastructure changes need speed in lower environments and strong control in production, with an audit trail.

## Decision
1. **On pull request:** format, validate and **plan for dev, stage and prod**; post all three plans to the PR so reviewers see the production impact up front.
2. **Required review:** the platform team approves each PR; nothing applies until it is approved and merged.
3. **After merge:** automatic apply to **dev, then stage**.
4. **Prod:** requires an approved **change request**, then a **manual workflow run** (inputs include the CR number; environment protection requires named reviewers). The workflow **applies the saved, reviewed plan**; if prod has drifted so a fresh plan would differ, it fails and asks for a new review. *(Later phase: a first version can regenerate the plan at apply and rely on review; storing and enforcing the reviewed plan closes that gap.)*
5. Pipelines authenticate with short-lived federated credentials; no long-lived keys.

## Consequences
- ✅ Fast, safe lower environments; deliberate, auditable production.
- ✅ The thing reviewed is the thing applied, once the saved plan is enforced (see the note in the decision).
- ⚠️ Review load on the platform team grows with products; see ADR-0004 to automate routine checks.
- ⚠️ Saved plans go stale; set an expiry and require re-plan when it passes.
- 🔁 Revisit approval thresholds (e.g., auto-approve changes limited to low-risk module bumps) once policy checks are trusted.
