# ADR-0002: Evaluate a cheaper backend on evidence, tier logs, keep an exit path

- **Status:** Proposed
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
The current backend is powerful, well managed and widely adopted, which is a strength. Its cost is dominated by logs. A candidate backend promises lower cost. Moving a tool that every engineer uses daily is expensive in people terms (dashboards, monitors, habits), so the decision must be made on measured evidence, and the cost problem should be attacked at its source too.

## Options
1. **Do nothing:** zero migration risk, cost keeps growing with volume.
2. **Switch everything to the cheaper backend:** maximum saving, maximum risk and disruption.
3. **Reduce and tier logs, evaluate the candidate on one tier, and decide on measured results.**

## Decision
Option 3.
- **Measure first:** volume by service, level and source.
- **Fix at the source:** remove noise and cap debug logging outside development, with the owning teams.
- **Tier:** hot (short retention, fully searchable) · cheaper searchable (longer retention) · archive (object storage, restore on demand).
- **Evaluate** the candidate against the criteria in the layer README, using real volume, on the logs tier first.
- **Keep an exit path:** introduce an OpenTelemetry collector as a routing layer so applications never depend on a specific backend, and switching or splitting is a routing change.
- **Record the outcome** (stay, split, or move) with its numbers as an update to this ADR.

## Consequences
- ✅ Savings come from two places: less waste, and a cheaper tier for what remains.
- ✅ Product teams are not asked to change their code.
- ✅ The collector reduces vendor lock-in permanently, whichever backend wins.
- ⚠️ Running two systems during evaluation adds operational load and can split attention; time-box the trial.
- ⚠️ A cheaper backend that teams will not use saves nothing. Parity and adoption count as much as price.
- ⚠️ **Put the security review first:** a self-hosted candidate that cannot pass the review for production data cannot replace anything, however good the pilot looks. Run the review first in an evaluation, not last.
- ⚠️ The collector is a new critical component; give it redundancy and its own monitoring.
- 🔁 Revisit after the evaluation window with measured cost per GB and parity results.

## Verification
Before/after log volume and cost per service; a scored comparison against the criteria; a tested rollback to the previous routing.
