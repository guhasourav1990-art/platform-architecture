# ADR-0001: The AI operates only through the pull request path, with no apply rights

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-05

## Context
An assistant that can change infrastructure directly is fast and dangerous: one bad inference, one injected instruction, one misread request becomes an incident. The value of AI here is speed of drafting, not authority to act.

## Options
1. **AI applies changes directly:** fastest, no review, unacceptable risk.
2. **AI applies to non-production only:** safer, still bypasses review and teaches teams to rely on it.
3. **AI drafts; the existing pipeline and people decide.** It can search modules, read documentation and open pull requests, nothing else.

## Decision
Option 3. The orchestrator's identity can open pull requests in product infrastructure repositories and read approved sources. It has no permissions to apply infrastructure, no standing credentials to cloud accounts, and no ability to merge. Branch protection and required reviews are enforced by the repository, identical for humans and the AI.

## Consequences
- ✅ The blast radius of an AI mistake is a rejected pull request.
- ✅ Audit is the Git history; the same trail as human changes.
- ✅ Trust can be built gradually: widen scope only with evidence.
- ⚠️ Review load grows with request volume; keep PRs small and well-formed, and automate routine checks.
- ⚠️ Slower than direct action by design; that is the point.
- 🔁 Revisit narrow auto-approval (for example module patch bumps) once policy checks and evaluations are trusted.

## Verification
The orchestrator's identity has no apply or merge permission (policy test); no change reaches an environment except through the pipeline; every AI PR shows the originating request.
