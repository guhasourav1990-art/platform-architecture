# Design: Architecture portfolio (three reference architectures + hero story)

Status: **approved to build** (author: Sourabh Guha; drafted with Claude Code on 2026-11-04). Local only; repo is private until reviewed.

## Intent and why
Show, through three deep reference architectures, the breadth and depth of platform work the author has owned across a career: running mission-critical systems, building a platform from zero to launch, moving a regulated estate to the cloud, and building an organisation-wide platform with AI-assisted self-service on top. A reader (hiring manager, interviewer, peer) should come away believing: *this person has done large, complex platform work and is still doing it.*

## The hero story (the spine of the repo README)
Operate critical systems → build a platform from zero to launch → migrate a regulated estate to the cloud → make infrastructure self-service with AI. Each architecture proves one stage.

## The three architectures
| # | Folder | Scenario (original, generalized) | Cloud |
|---|---|---|---|
| 01 | `01-greenfield-aks-platform-azure` | A consumer-scale platform built from scratch and taken live: hub-and-spoke network, DR region, AKS, CI/CD, SLOs and error budgets, FinOps. Includes a short decision record on choosing Azure early. | Azure (AWS equivalents table) |
| 02 | `02-onprem-to-aws-regulated-trading` | A regulated trading platform moved from on-premises bare metal to AWS: **(a)** migration strategy (parallel run, readiness gates, cutover, rollback) **and (b)** the modernized delivery platform (landing zone, Terraform, GitOps, CI/CD with OIDC, access management). | AWS |
| 03 | `03-multi-account-ai-platform-aws` | An organisation-wide multi-account platform in seven layers (IaC, GitOps, observability, security, FinOps, DR, ephemeral environments) with an AI orchestrator on top that turns plain-language requests into reviewed, governed infrastructure. | AWS |

## Goals
- Every architecture opens with a **simple one-page picture**, then a system picture, then deep-dives (progressive disclosure: complex work, easy to read).
- Decisions are explicit: ADRs with options, trade-offs, consequences.
- Honest framing: designs are original and illustrative; numbers are design targets, not reported results.

## Non-goals
- Not a copy or description of any organisation's real systems.
- Not runnable infrastructure (that is the later modules / infra / GitOps repos).
- Not a complete security hardening guide (security is shown as design + governance).

## Anti-goals (would make this a failure)
- Any employer-internal information appearing in the repo (names, repo names, hostnames, account IDs, address ranges, configs, real diagrams, metrics beyond the public resume).
- Claiming something the author did not do or cannot confirm.
- Diagrams so dense nobody can read them.

## Constraints
- Local only; stays private until the author reviews it.
- Diagrams are text-based (Mermaid) so they diff well and render on GitHub; polished exported images may come later for the "hero" pictures.
- Folder names are neutral. The folder-to-employer mapping is kept **outside** this repo.
- A pre-commit leak check against a local denylist (kept outside the repo) must pass before any commit.

## Decisions already made by the author
- Order: 01 → 02 → 03 → top-level hero story last.
- Start with simple flow diagrams, then design over them.
- 02 gives equal weight to migration strategy and modernized delivery platform.
- 03 is presented as layers; security is shown as design + governance (implementation is shared).
- Separate repo from the Terraform modules repo (this repo = architecture only).

## Left to the builder
Exact diagram layouts, ADR wording, which trade-offs to highlight, and the content of the operations notes, all subject to the author's review.

## Next
Build 01 in full, review with the author, then 02, then 03, then the README hero story.
