# ADR-0003: Automated checks plus focused human review; quality governed by evaluations

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
Reviewing AI-drafted infrastructure by reading every line does not scale and wastes expert attention. Skipping review is unsafe. A model or prompt change can silently degrade quality.

## Options
1. **Full manual review of every line:** safe, slow, burns reviewers.
2. **Automated checks only:** fast, misses design judgement.
3. **Automated checks do the mechanical work; the human review is short and focused on what machines cannot judge; evaluations govern the AI itself.**

## Decision
Option 3.
- **Automated:** format, validate, plan, static security scanning, policy-as-code, tag and cost checks. Failures block the pull request.
- **Human, focused:** a short checklist: is this the right module and size, does the blast radius make sense, are access scopes reasonable, does the recovery tier fit, is the cost acceptable. The reviewer sees a summary, the plan and the diff.
- **Evaluations:** a fixed set of representative requests with expected outcomes is scored on every change to prompts, retrieval or model. Reviewer decisions are captured as data to improve the set.
- Model, prompt and retrieval changes are released like code: staged, compared, reversible.

## Consequences
- ✅ Expert time goes to judgement, not syntax or checklists.
- ✅ Quality is measured rather than asserted.
- ✅ A regression in the AI is caught before users see it.
- ⚠️ Evaluations need curation; a stale set gives false comfort.
- ⚠️ Reviewers can over-trust a green check: keep the human checklist explicit.
- 🔁 Revisit the human checklist as automated policy coverage grows.

## Verification
Percentage of AI PRs passing automated checks first time; reviewer-change rate; evaluation scores trended per release; a seeded insecure request is rejected by checks or review.
