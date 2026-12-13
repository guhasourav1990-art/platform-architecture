# ADR-0003: Security controls as code across prevent, check and detect

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
Security that depends on reviewers remembering a checklist does not scale across many products and many accounts. Controls must be applied the same way every time, be visible, and be testable.

## Options
1. **Manual review only:** flexible, inconsistent, slow.
2. **Periodic audits:** finds problems late.
3. **Controls as code in three layers:** prevent (organisation policies, secure module defaults), check (static analysis and policy-as-code on every plan), detect (posture service, benchmark scans, drift detection).

## Decision
Option 3.
- **Prevent:** secure defaults in modules (encryption on, least-privilege IAM, logging), and organisation policies limiting who can change what (see layer 1, ADR-0004).
- **Check:** static IaC scanning and policy-as-code on every plan; secret scanning on every PR.
- **Detect:** a posture service and periodic benchmark scans in an isolated security account, plus scheduled drift and tag compliance.
- Findings feed a ticket queue with owners and due dates; exceptions are time-boxed files in Git.
- Controls are developed with tests, like any other code.

## Consequences
- ✅ The same bar applies to every product, and to AI-generated changes.
- ✅ Review time goes to design judgement, not checklist items.
- ⚠️ Rules need owners and a fast exception path, or teams will route around them.
- ⚠️ Detective tooling produces findings: triage by severity and exposure, or it becomes noise.
- 🔁 Phase enforcement: detect, warn, enforce in dev and stage, enforce in prod.

## Verification
Control coverage by account; findings by severity and age; exception count and expiry; a seeded-misconfiguration test proves each layer catches it.
