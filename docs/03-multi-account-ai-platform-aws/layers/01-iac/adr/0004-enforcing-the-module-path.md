# ADR-0004: Enforce the module-only path with prevent / check / detect (target state)

- **Status:** Proposed
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04

## Context
Human review catches mistakes but does not stop someone applying outside the pipeline, and it does not scale as products grow. The module library only delivers value if it is the path of least resistance *and* the only sanctioned one.

## Options
1. **Detective only:** report resources not created by modules. Cheap; does not stop anything.
2. **Prevent + check + detect (defense in depth).**
3. **A portal or service catalog as the only entry point:** strong control, but heavy to build and rigid.

## Decision
Option 2, rolled out in phases:
- **Prevent:** organization policies (SCPs) allow create/change only for the pipeline role; humans are read-only plus a logged, alerting break-glass role.
- **Check:** policy-as-code runs on every plan; governed resource types must come from approved, version-pinned module releases; exceptions are files with an expiry date, reviewed by the platform team.
- **Detect:** scheduled drift plans; config rules flag resources missing the managed-by and module-version tags that modules stamp; alerts open tickets.
- The **AI orchestrator** uses the same path (it can only open PRs).

## Consequences
- ✅ Routine approvals move from people to policy; human review focuses on judgement and exceptions.
- ✅ "Created outside the modules" becomes visible and measurable.
- ⚠️ Policy rules need ownership, tests and a fast exception path, or teams will resent them.
- ⚠️ SCPs are powerful: stage them carefully, test in a sandbox organization unit, always keep break-glass.
- 🔁 Phase: detect → warn → enforce dev/stage → enforce prod. Revisit after each phase using exception and drift metrics.
