# ADR-0001: The module library is a versioned product

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
Teams writing their own Terraform produce hundreds of slightly different VPCs, clusters and databases, each with its own security gaps. A shared library only helps if teams trust it and can adopt it safely.

## Decision
One central module library with **semantic-versioned releases** (git tags). Each module has: single responsibility, inputs/outputs documented, working examples, automated tests, security and observability defaults (encryption on, least-privilege IAM, logging and alarms). Breaking changes bump the major version and ship with a migration note. Product repos **pin** the version they use and upgrade deliberately; automation proposes version-bump PRs.

## Consequences
- ✅ One fix in a module reaches every product that adopts the release.
- ✅ Pinned versions keep products stable; upgrades are reviewed changes.
- ⚠️ The library team becomes a product team: roadmap, docs, support, deprecation policy.
- ⚠️ Version sprawl: set a minimum supported version and a deprecation window.
- 🔁 Revisit module granularity and test depth as the library grows.
