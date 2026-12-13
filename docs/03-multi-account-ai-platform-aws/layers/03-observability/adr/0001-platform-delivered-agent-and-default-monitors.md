# ADR-0001: The platform delivers the telemetry agent and default monitors

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
If each product team installs and configures its own monitoring, coverage is uneven, tags differ, and nobody can compare services. Teams under delivery pressure skip it. Observability only helps when it is present *before* the incident.

## Options
1. **Each team installs and configures its own:** flexible, inconsistent, often missing when needed.
2. **Platform provides a library and docs, teams opt in:** better, still uneven.
3. **Platform delivers the agent and default monitors to every cluster through GitOps; teams extend, not set up.**

## Decision
Option 3. The telemetry agent is deployed to every cluster by the same GitOps mechanism as every other platform component. A baseline set of monitors (availability, error rate, saturation, restarts, missing data) is applied automatically to every service, with standard tags (environment, product, service, owner) so telemetry is comparable and cost can be attributed.

## Consequences
- ✅ A new service is observable on day one with no team effort.
- ✅ Consistent tags make dashboards, ownership and cost attribution possible.
- ✅ The agent is reconciled by GitOps, so a missing agent heals itself.
- ⚠️ Defaults can be noisy for some services; provide an override path and review monitor quality regularly.
- ⚠️ The platform team owns agent upgrades across all clusters: roll out progressively, dev first.
- 🔁 Revisit when a vendor-neutral collection layer is added (ADR-0002).

## Verification
Every cluster reports an agent heartbeat; a missing-data monitor fires if one stops. New services appear in the default monitor set without manual steps.
