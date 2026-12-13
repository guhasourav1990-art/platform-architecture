# ADR-0002: Disposable data and minimum dependencies, with isolation rules for shared services

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
An environment is only as useful as its data and dependencies. Cloning real databases per environment is slow, costly and risks leaking real data. Pointing at shared development services risks collisions between environments.

## Options
1. **Shared development data services, no isolation:** cheap, flaky and polluted.
2. **A full copy of each dependency per environment:** isolated, slow and costly.
3. **Seeded, disposable data in the environment for what the service owns; shared services only with enforced isolation (per-environment prefix, schema or database); mocks for third parties.**

## Decision
Option 3.
- Services declare their data needs. Each environment gets its **own database branch**: an instant copy-on-write clone of an empty, migrated schema, filled with synthetic seed data and dropped on teardown. This is in place. Other small stateful dependencies run inside the namespace with seed data.
- Where a shared service is used (for example the platform's shared cache or database), isolation is enforced by convention that the platform checks: per-environment key prefix, schema or database, with cleanup on teardown.
- Third-party dependencies are mocked.
- No production data and no production secrets, enforced by overlay policy.

## Consequences
- ✅ Environments are reproducible, safe and fast.
- ✅ Teams get realistic data without the risk of using real data.
- ⚠️ Seed data needs maintenance; treat it like test code.
- ⚠️ Prefix and schema isolation depends on discipline; add checks in the teardown and in the shared services' monitoring.
- 🔁 Revisit snapshots or branching of data for services where seeded data is not representative.

## Verification
No ephemeral environment resolves a production endpoint or secret path; shared-service cleanup leaves no residue; seed data refresh is part of the service's CI.
