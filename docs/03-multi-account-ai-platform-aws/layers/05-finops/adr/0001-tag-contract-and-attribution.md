# ADR-0001: A mandatory tag contract enforced in modules and CI; attribution before chargeback

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
A bill that cannot be split by product, environment and owner cannot drive behaviour. Asking teams to tag manually produces partial, inconsistent data.

## Options
1. **Ask teams to tag:** cheap, inconsistent.
2. **Tag after the fact with scripts:** catches some, always behind.
3. **A contract (a small fixed set of tags) stamped by the module library and verified by static scanning in CI; unowned resources flagged by a detective scan.**

## Decision
Option 3. The contract covers product, environment, owner and managed-by, plus module version. Modules set the tags by default and refuse to create without them. CI scanning fails a change that bypasses them. A scheduled scan reports resources that escaped. In clusters, allocation uses the same product and owner labels. Start with **showback**; move to **chargeback** only when reconciliation against the bill is trusted.

## Consequences
- ✅ Spend is attributable by default, including for AI-generated changes.
- ✅ Same vocabulary for FinOps, security (ownership) and incident response.
- ⚠️ Shared costs (network, registry, observability) need an allocation rule agreed with product teams.
- ⚠️ Tag drift returns if the contract is changed casually: version it.
- 🔁 Revisit the allocation rule for shared services each quarter.

## Verification
Percentage of spend attributable to a product; untagged-resource count trending to zero; monthly reconciliation of allocation to the bill.
