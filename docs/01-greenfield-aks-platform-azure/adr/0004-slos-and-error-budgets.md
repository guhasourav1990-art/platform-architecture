# ADR-0004: SLOs, error budgets and the policy that gives them teeth

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
"High availability" without a number is a slogan. Product teams need a shared language for how reliable a service should be, and a rule for trading reliability against feature velocity.

## Decision
1. **Define SLIs from the user's point of view** per critical user journey: availability (successful requests ÷ valid requests), latency (share of requests under a threshold), and for data pipelines, freshness.
2. **Set SLOs per journey**, not per server. Example design target: 99.9% monthly availability → error budget of 0.1% = **43.2 minutes per 30 days**.
3. **Alert on burn rate, not on raw errors.** Multi-window, multi-burn-rate alerts (e.g., fast burn: 14.4× over 1 h and 5 min; slow burn: 6× over 6 h and 30 min) page only when the budget is genuinely at risk.
4. **Error-budget policy:**
   - Budget healthy → ship normally.
   - Budget at risk (≥ 50% consumed early in the window) → prioritize reliability work, tighter change review.
   - Budget exhausted → freeze risky releases for the service until it recovers; exceptions need an explicit sign-off.
5. **Reviews:** monthly SLO review per service with the owning team; blameless post-incident reviews feed the SLI definitions.
6. **Platform SLOs are separate from product SLOs:** the platform (cluster, ingress, CI/CD, DR) has its own SLOs that product SLOs depend on.

## Consequences
- ✅ Reliability becomes a negotiated, measurable contract.
- ✅ Fewer, better alerts; each page maps to user impact.
- ⚠️ Needs honest SLIs and instrumentation first; poor SLIs produce false comfort.
- ⚠️ A freeze policy only works with leadership agreement made *before* the first breach.
- 🔁 Tune targets with real data: too tight is expensive, too loose is meaningless.
