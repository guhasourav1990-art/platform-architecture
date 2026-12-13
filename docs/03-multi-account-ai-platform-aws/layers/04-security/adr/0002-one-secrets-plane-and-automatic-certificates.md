# ADR-0002: One secrets plane, synced by an operator; certificates renew themselves

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
Secrets scattered across repositories, CI variables and cluster manifests cannot be rotated, audited or revoked. Manually renewed certificates expire at the worst moment.

## Options
1. **Secrets in Git, encrypted:** convenient, hard to rotate centrally, a long-lived blast radius.
2. **Each team picks its own store:** inconsistent, un-auditable.
3. **One managed secrets store; an operator in each cluster syncs only the paths it is allowed to read; rotation automated. A certificate manager issues and renews certificates.**

## Decision
Option 3.
- The managed secrets store is the single source of truth. Applications reference secrets by name.
- A per-cluster operator reads with its own scoped role and materialises secrets in the owning namespace only.
- Rotation is scheduled and automatic; failures alert.
- Encryption uses managed keys, with key policies owned by the platform.
- Certificates are issued and renewed by a certificate manager; expiry monitoring is a backstop.

## Consequences
- ✅ Rotation and revocation are routine, so incidents involving a secret are cheap.
- ✅ No secret values in Git, CI configuration or images.
- ✅ Certificates stop being a calendar item.
- ⚠️ The store and operator are critical dependencies: monitor sync health; define behaviour when the store is unreachable (workloads keep the last synced value).
- ⚠️ Rotation can break consumers that cache secrets; require rotation-aware clients and test them.
- 🔁 Revisit dynamic, short-lived credentials for databases.

## Verification
Secret scanning finds no values in repositories; rotation job success rate; certificate renewal metrics; a drill that rotates a secret and confirms consumers recover.
