# ADR-0003: Page on user-visible symptoms tied to SLOs; chat for the rest

- **Status:** Proposed
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
When most alerts reach a chat channel, they inform people during working hours but page nobody. Without paging for every product, a documented rota and SLOs, an outage outside hours can go unnoticed. Connecting every existing alert to paging would solve that and create alert fatigue.

## Options
1. **Page on every alert:** nothing missed, people burn out and start ignoring pages.
2. **Keep chat only:** quiet, and misses real incidents.
3. **Page only on user-visible symptoms tied to SLOs; send causes and warnings to chat or tickets.**

## Decision
Option 3.
- Define **SLOs** (availability, latency) for tier-1 services; alert on **burn rate** with a fast window (page) and a slow window (ticket).
- **Page** only for production, only when users are affected or the error budget is burning fast.
- Every paging alert has a **named owner** and a **runbook link**. No owner, no page.
- Resource signals (CPU, memory, restarts) go to **chat or tickets**.
- Monitors, SLOs and routing are **code** in Git, reviewed like any change.
- Start with a small set of tier-1 services and expand.

## Consequences
- ✅ A production outage reaches a person, and a non-urgent signal does not wake anyone.
- ✅ Teams get a shared definition of "healthy" instead of a pile of thresholds.
- ✅ Error budgets give a principled way to slow releases when reliability drops.
- ⚠️ Writing good SLOs takes effort and product input; start narrow.
- ⚠️ Requires an on-call rota and agreed first responders per tier.
- ⚠️ Poorly tuned burn alerts will be noisy at first; review weekly during rollout.
- 🔁 Revisit tiering of services and thresholds quarterly.

## Verification
Paging volume per week and share acted on; time to acknowledge; an incident replay confirms the right person was paged without noise.
