# ★ The AI orchestrator (AIDLC): plain language to a reviewed, governed pull request

**One sentence:** an engineer describes the infrastructure they need in plain language, and an AI orchestrator turns it into a standards-compliant change by composing the platform's approved modules, then opens a pull request that goes through exactly the same checks and human review as any other change.

**AIDLC (AI Development Lifecycle)** is the name for this operating model: AI accelerates every step that is mechanical, humans keep every decision that is a judgement, and the platform's controls apply to both without exception.

> **Two parts, adopted in order.**
> - **Foundation:** the AIDLC lifecycle for *application* changes. An orchestrator moves work through shaping, planning, development and release with human sign-off at each phase. The agent opens pull requests but cannot merge them, runs the full security gate, and is audited.
> - **Later:** *infrastructure* self-service. The plain-language request that composes approved modules and opens a pull request builds on the same controls, which is why it comes second. Its adoption and quality have to be measured, not assumed.

## Why it is the crown of the architecture

The AI is not impressive on its own; it is safe and useful because of the six layers beneath it.

| Layer beneath | What the AI inherits from it |
|---|---|
| 1 IaC | A **module library** to compose from, and a **gated pipeline** as the only way anything is applied |
| 2 GitOps | A repository where every deployment is a reviewed change |
| 3 Observability | Telemetry to ground diagnosis, and a record of what the AI did |
| 4 Security | Workload identity with narrow scope, policy checks, secret handling |
| 5 FinOps | Cost estimates and tags in every proposal |
| 6 DR | Tier-aware defaults for stateful requests |
| 7 Ephemeral environments | A safe place to try a change before it merges |

## The core principle

> **The AI can only do what a human with the same role could do through the same door.** It opens pull requests. It cannot apply, cannot bypass review, cannot hold standing credentials, and cannot invent infrastructure the module library does not offer.

## Adoption phases

**Foundation**: build first; everything else depends on it. **Next**: add once the foundation is in use. **Later**: when scale, risk or regulation justifies the cost. This is a suggested order for adopting the pattern, not a report on any organisation.

| Capability | Phase |
|---|---|
| AIDLC lifecycle for application changes: shape, plan, develop, release, with human sign-off at each phase | Next |
| Agent opens pull requests but cannot merge; review-only on pull requests from forks | Foundation |
| Full security gate on AI-authored pull requests: dependency, secret and static analysis, an AI security review, and a block on newly introduced critical findings; capped turns per run | Foundation |
| Per-product knowledge packs (facts only, never secrets) as grounding, versioned separately from the product | Foundation |
| Single sign-on, per-work-item access control, an append-only record of messages and artifacts, cost per user (estimated from list prices) | Foundation |
| Plain-language request converted into an infrastructure change from the approved module library | Later |
| Module lookup, with a missing module becoming a tracked request for the platform team | Later |
| Retrieval over module documentation and standards | Later |
| Evaluation suite: scored requests, regression tests on every prompt or model change | Later |
| Measured adoption and quality (acceptance rate, reviewer-change rate) | Later |
| Cost estimate and recovery tier included in each proposal | Later |
| Ephemeral preview of the change before review | Later |
| Threat model and rate limiting for the orchestrator itself | Later |
| Operational assistance: diagnosis and runbook automation with read-only tools | Later |

## 1. The lifecycle (AIDLC)

```mermaid
flowchart LR
    R["1. Request<br/>plain language"] --> U["2. Understand<br/>intent · product · environment"]
    U --> S["3. Select<br/>module library lookup"]
    S -->|"module exists"| G["4. Generate<br/>compose modules · pin version"]
    S -->|"module missing"| T["Tracked request to platform team<br/>never improvised"]
    G --> V["5. Verify<br/>format · validate · policy · security scan · plan"]
    V --> P["6. Propose<br/>pull request + cost + tier"]
    P --> H["7. Human review<br/>focused on judgement"]
    H --> A["8. Gated apply<br/>same pipeline as every change"]
    A --> N["9. Notify<br/>outputs back to the requester"]
    N --> L["10. Learn<br/>feedback and evaluations"]
```

Steps 5 to 8 are the platform's, not the AI's. The AI contributes steps 2 to 4 and 6.

## 2. Trust boundaries

```mermaid
flowchart TB
    subgraph UNTRUSTED["Untrusted input"]
      REQ["User request text"]
      DOCS["Retrieved documents"]
    end
    subgraph AIZ["AI orchestrator"]
      PLAN["Plan and generate<br/>(no credentials to cloud accounts)"]
      TOOLS["Tools: search modules · open PR · read-only queries"]
    end
    subgraph PLATFORM["Platform controls (apply to AI and humans alike)"]
      CHK["Checks and policy"]
      REV["Human approval"]
      PIPE["Gated pipeline"]
    end
    UNTRUSTED --> PLAN --> TOOLS --> CHK --> REV --> PIPE
```

| Risk | Control |
|---|---|
| Prompt injection through a request or a retrieved document | Treat all text as data; the AI has no write access beyond a PR; every PR is checked and reviewed |
| Hallucinated resources or module inputs | Generation is constrained to the module library with typed inputs; plan and validate catch the rest |
| Over-broad permissions in the output | Modules ship least-privilege; policy-as-code on the plan; reviewer sees the diff |
| Data exposure to the model provider | Only module documentation and the request go to the model; no secrets, state or customer data |
| Runaway cost or abuse | Rate limits, per-user budgets, cost estimate in each proposal |
| Skipped review because "the AI did it" | Required review is enforced by the repository, not by convention |

## 3. Two paths

**Module exists (the happy path).** The orchestrator maps the request to one or more catalogue items (see the [paved-road catalogue](../01-iac/paved-road-catalog.md)), fills typed inputs, pins the module version, runs the same checks the pipeline will run, and opens a PR with the plan summary. The platform reviews a small, well-formed change. Provisioning that took days of tickets and back-and-forth becomes hours.

**Module missing (the honest path).** The orchestrator says so, opens a tracked request for the platform team with the original ask attached, and tells the requester it is blocked. When the module ships, the request is retried. The platform grows by demand, and the library stays the single path.

## 4. How quality is kept honest **(target state)**

1. **A fixed evaluation set** of representative requests with expected modules and inputs, scored on every change to prompts, retrieval or model.
2. **Review outcomes as data:** how often reviewers change the AI's output, and why.
3. **Regression gates:** a drop in scores blocks a rollout.
4. **Model changes are releases:** they are staged, compared and rolled back like any other.

## 5. Failure modes

| What fails | How it is detected | Mitigation |
|---|---|---|
| Wrong module chosen | Reviewer feedback, evaluations | Retrieval tuning, clearer module docs, ask-before-guess behaviour |
| Plausible but insecure output | Policy checks, security scan, review | Modules enforce defaults; findings block the PR |
| Model or provider outage | Error and latency monitors | Fall back to manual path; nothing is blocked from humans |
| Stale module docs in retrieval | Docs freshness check | Index rebuilt on each module release |
| Review fatigue from many AI PRs | Review queue time, change rate | Auto-approve only for low-risk module bumps after policy trust |
| Drift between AI-proposed and applied | Plan comparison in the pipeline | Pipeline applies the reviewed plan only |

## 6. Decisions

| ADR | Decision | Status |
|---|---|---|
| [0001](adr/0001-ai-operates-only-through-the-pull-request-path.md) | The AI operates only through the pull request path, with no apply rights | Accepted |
| [0002](adr/0002-module-grounded-generation-and-missing-module-escalation.md) | Generation is grounded in the module library; missing modules escalate, never improvise | Proposed (infrastructure self-service is target state) |
| [0003](adr/0003-security-review-framework-and-evaluations.md) | Automated checks plus focused human review; quality governed by evaluations | Accepted (gate in place for application changes; evaluations 🎯) |
