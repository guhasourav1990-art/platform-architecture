# ADR-0001: Separate identity planes for people, application users and machines; no long-lived credentials

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
Three very different kinds of identity touch the platform. Engineers need access to accounts and tools. End users need to sign in to the applications the platform hosts. Pipelines, pods and automation need to call cloud APIs. Mixing them (shared users, static keys, per-app login code) creates the usual failures: orphaned accounts, leaked keys and inconsistent authentication.

## Options
1. **One identity system for everything:** simple on paper, but workforce and customer-style requirements (MFA policy, realms, branding, scale, lifecycle) conflict.
2. **Each product handles its own sign-in and uses static cloud keys:** maximum autonomy, maximum risk.
3. **Three planes:** a workforce identity provider for people; a dedicated identity service for application users; federation (OIDC and workload identity) for machines.

## Decision
Option 3.
- **People:** single sign-on with MFA to cloud accounts, the GitOps hub and engineering tools; roles come from directory groups.
- **Application users:** a dedicated identity service with a realm per product, standard OIDC, so app teams integrate instead of building login.
- **Machines:** pipelines assume short-lived roles via OIDC with trust scoped to repository, branch and environment; pods use workload identity with one scoped role per service. Static keys are not issued.
- Identity provider configuration moves to code so changes are reviewed and reproducible (target state).

## Consequences
- ✅ Joiner, mover, leaver is a group change in one place.
- ✅ No keys to leak or rotate for machines.
- ✅ App teams ship features instead of authentication.
- ⚠️ The identity providers become critical shared dependencies: high availability, monitoring, tested break-glass.
- ⚠️ Two systems for people and app users means two sets of operations; federate where a product needs staff to use the same login.
- 🔁 Revisit federation between the planes and the case for managed versus self-run application identity.

## Verification
No IAM users with access keys exist; CI roles' trust conditions are scoped (policy check); a group removal revokes access on all tools in a test.
