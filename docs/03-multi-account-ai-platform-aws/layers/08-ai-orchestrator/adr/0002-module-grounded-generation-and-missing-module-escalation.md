# ADR-0002: Generation is grounded in the module library; missing modules escalate, never improvise

- **Status:** Proposed
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
Language models are good at writing plausible infrastructure code, including code that quietly violates the organisation's standards or invents inputs that do not exist. Free-form generation would recreate, at AI speed, the inconsistency the module library exists to remove.

## Options
1. **Free-form generation of raw resources:** flexible, inconsistent and hard to review.
2. **Generation from examples only:** better, still drifts from the library.
3. **Constrained composition of approved modules, grounded by retrieval over module documentation and standards; if no module fits, stop and escalate.**

## Decision
Option 3. The orchestrator first resolves the request to catalogue items. It retrieves the module documentation and standards relevant to the request, fills typed inputs, and pins an approved module version. Only the module library is a valid source of infrastructure. When no module fits, the orchestrator records a tracked request to the platform team with the original ask and tells the requester the request is blocked.

## Consequences
- ✅ Every AI-generated change inherits the module's security, observability, tagging and recovery defaults.
- ✅ Demand for missing modules becomes visible, which drives the roadmap.
- ✅ Output is small and reviewable: module calls, not hundreds of lines of resources.
- ⚠️ Capability is bounded by the library; some requests are refused. That is intentional.
- ⚠️ Retrieval quality depends on module documentation quality: treat docs as part of the product.
- 🔁 Revisit controlled escape hatches (for example a reviewed, time-boxed raw-resource path) only if the blocked queue becomes a bottleneck.

## Verification
Generated changes only reference approved module sources and versions (policy check); a request with no matching module results in a tracked ticket and no code; evaluation set includes unsupported requests.
