# Conventions

## Diagrams
- **Text, not images:** Mermaid blocks in Markdown, so diagrams are reviewable, diffable and render on GitHub.
- **Zoom levels (C4-style):** Level 0 = the whole thing in one or two pictures; Level 1 = system diagrams that zoom into Level 0; deeper views live inside each layer.
- **Every diagram** sits under a heading that says what it zooms into and is followed by a short "how to read it".
- **Plain flowcharts with subgraphs** are used instead of Mermaid's C4 syntax, because GitHub does not render that syntax.

### Legend (applies to all diagrams)
| Notation | Meaning |
|---|---|
| Solid arrow | Primary traffic, deployment or control flow |
| Dotted arrow | Optional, replicated, sharing or failure-only path |
| Rounded box / `([ ])` | A person, a start or an end state |
| Cylinder `[( )]` | A data store or registry |
| Double-bordered `[[ ]]` | A manual, human-triggered step |
| Diamond `{ }` | A decision or a gate |
| 🎯 | Planned or later phase |

## Architecture decision records (ADRs)
- One decision per file, numbered, next to the architecture it belongs to.
- Header: **Status** (Proposed / Accepted / Superseded by ADR-N), **Deciders**, **Last reviewed**.
- Body: **Context**, **Options considered** (with pros and cons), **Decision**, **Consequences** (positive, negative, follow-ups).
- Accepted ADRs are not edited in substance; a new ADR supersedes them.
- Titles state the decision (e.g. "Warm standby with priority routing"), not a topic ("DR").
- Use [templates/adr-template.md](../templates/adr-template.md).

## Status tags
- In architecture 03, capabilities are placed in adoption phases: **Foundation** (build first), **Next**, **Later**. In the code repositories, ✅ means checked (see each verified-status table) and 🎯 means planned.
- Never present a target-state capability as in place.

## Numbers
- SLOs, RTO/RPO, cost ratios are **design targets**. Results and outcomes are not claimed in this repository.

## Safety
- No secrets, account IDs, hostnames or real address ranges. Examples use documentation or placeholder values.
