# ADR-0001: Namespace per pull request, driven by Git, expiring automatically

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
A single shared development environment serialises testing, hides interference between changes and breaks unpredictably. A full cluster or account per branch is too slow and too costly.

## Options
1. **One shared dev environment:** cheap, contended.
2. **Cluster or account per PR:** strong isolation, slow and expensive.
3. **Namespace per PR in a non-production cluster, created and removed by the GitOps mechanism, with a time-to-live.**

## Decision
Option 3. A platform workflow builds the image and records the environment in Git; an ApplicationSet with a pull-request generator creates and removes the Application and namespace. Environments carry an expiry; a sweep removes stragglers. Quotas bound each environment and each team. The same manifests apply with an `ephemeral` overlay.

## Consequences
- ✅ Parallel testing, fast feedback, and no special tooling beyond what GitOps already provides.
- ✅ Cost tracks usage because environments are short-lived on flexible capacity.
- ⚠️ Namespace isolation is soft: cluster-wide components are shared. Do not run security-sensitive tests here.
- ⚠️ Dependencies are the hard part (ADR-0002).
- 🔁 Revisit virtual clusters if teams need stronger isolation or cluster-scoped resources.

## Verification
Time from PR to a reachable environment; teardown completeness (no orphans after the sweep); environment cost per day trending low.
