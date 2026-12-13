# ADR-0001: Parallel-run migration with readiness gates and a rollback path

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
The legacy platform is live and regulated. A big-bang replacement risks outage and compliance exposure; a never-ending migration burns cost and attention.

## Options
1. **Big-bang cutover:** simplest plan, highest risk.
2. **Parallel run with staged migration and gated cutover:** more effort, controlled risk.
3. **Rebuild and replay:** clean, but slowest and hardest to validate.

## Decision
Run legacy and AWS **in parallel**. Build the AWS target first (landing zone, standards), migrate workloads in waves (dev → stage → prod-like), and cut over only after **readiness gates** pass: functional parity, performance within agreed bounds, security and audit controls verified, runbooks rehearsed, rollback proven. Keep the legacy path viable until a defined cooling-off period ends, then decommission.

## Consequences
- ✅ Production cutover becomes a rehearsed, reversible event.
- ✅ Gate evidence doubles as audit evidence.
- ⚠️ Double running cost: set a time box and exit criteria up front.
- ⚠️ Data synchronization during parallel run is the riskiest piece; rehearse and measure the freeze window.
- 🔁 Revisit gate thresholds after the first wave with real data.
