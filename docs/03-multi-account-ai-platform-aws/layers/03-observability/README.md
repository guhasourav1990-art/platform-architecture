# Layer 3: Observability

**One sentence:** every cluster gets the same telemetry agent from the platform with no work from product teams, every service starts with sensible default monitors, and the layer is deliberately shaped so the expensive part (logs) can be tiered or moved to a cheaper backend without anyone rewriting their application.

## The story in three beats

1. **Collection is standardised and adoption is won.** A platform-delivered agent ships logs and metrics from every cluster with no work from product teams, and teams use the tool daily. Getting a whole organisation to *use* observability is the hard part, and it is largely done.
2. **Cost is the pressure.** Logs dominate the bill. A cheaper backend is being evaluated on evidence, not enthusiasm, because switching tools is a *people* problem (dashboards, muscle memory, monitors) before it is a technical one.
3. **Signal quality is the next step.** On a young platform alerts are mostly notifications and paging is patchy. The target is symptom-based alerts tied to SLOs that page a named owner, so the platform can say "users are affected" instead of "a pod restarted".

## Adoption phases

**Foundation**: build first; everything else depends on it. **Next**: add once the foundation is in use. **Later**: when scale, risk or regulation justifies the cost. This is a suggested order for adopting the pattern, not a report on any organisation.

| Capability | Phase |
|---|---|
| Telemetry agent on every cluster, delivered by the platform through GitOps | Foundation |
| Platform standards and monitors for certificate expiry and uptime checks | Foundation |
| Default per-service monitors (availability, errors, saturation) applied to every service | Later |
| Alerts delivered to team chat channels | Foundation |
| Teams use the tool day to day (dashboards, logs, monitors) | Foundation |
| Log cost reduction at the source: exclusion filters, tracing off in preview environments, unused indexes removed | Foundation |
| A second, self-hosted backend piloted for cost, gated on a security review before it sees production data | Next |
| Critical production alerts page an on-call rota | Next |
| Paging for every product with named first responders | Later |
| Log cost breakdown by service and volume driver | Later |
| Log tiering: hot, cheap searchable, and archive | Later |
| Vendor-neutral collection path (OpenTelemetry) alongside the agent | Later |
| Documented backend decision with measured cost and parity results | Later |
| Production alerts page a named first responder | Later |
| SLOs and burn-rate alerts for tier-1 services | Later |
| Monitors and dashboards as code, reviewed like any other change | Later |
| Release annotations and automatic rollback on SLO burn | Later |

## 1. How telemetry flows

```mermaid
flowchart LR
    subgraph CL["Every product cluster"]
      APP["Services"] --> AG["Telemetry agent<br/>(deployed by platform via GitOps)"]
    end
    AG --> BE1["Primary backend<br/>dashboards · monitors · logs"]
    AG -. "🎯 neutral collector path" .-> COL["OpenTelemetry collector<br/>filter · route · sample"]
    COL -.-> BE1
    COL -.-> BE2["Candidate backend<br/>(cheaper, evaluated)"]
    COL -.-> ARC[("Archive<br/>object storage")]
    BE1 --> SL["Chat channel<br/>ticket-grade signal"]
    BE1 -. "🎯 symptom alerts" .-> PD["Paging tool<br/>named first responder"]
```

Solid lines are in place. Dashed lines are target state.

## 2. Why logs are the lever

Logs usually cost more than metrics and traces together, because volume is driven by application behaviour nobody budgets for: debug levels left on, chatty health checks, retries, large payloads. The plan is to find out, then decide.

| Step | What it produces |
|---|---|
| Measure volume by service, level and source | A ranked list of what actually costs money |
| Remove waste at the source | Drop health-check noise, cap debug in non-dev, fix top offenders with their owners |
| Tier what remains | Hot (searchable, short retention) · cheap searchable (longer) · archive (compliance, restore on demand) |
| Evaluate a second backend on one tier | Measured cost per GB and query parity, not a vendor claim |

## 3. How the backend decision is made

Switching observability tools is mostly a people problem, so the evaluation is scored on adoption cost as well as price.

| Criterion | Question |
|---|---|
| Cost | Cost per GB ingested, stored and queried, at our real volume |
| Parity | Can teams do what they do today: search, dashboards, monitors, alert routing? |
| Migration effort | How many dashboards and monitors exist, and can they be converted as code? |
| Operations | Who runs it, how does it scale, what is the failure story? |
| Access and governance | SSO, RBAC, audit, data residency |
| Security review | Can it pass the organisation's review for production data? A pilot that cannot be approved for real data cannot replace anything |
| Reversibility | If it does not work, how fast can we go back? |

Possible outcomes are all legitimate: stay, move logs only, or move more. The deliverable is the recorded decision with its numbers.

## 4. From notification to page **(target state)**

Alerts that only reach a chat channel inform people during working hours; they do not wake anyone for a production outage.

1. **Page on symptoms, not causes.** Page when users are affected (availability, latency, error budget burn). Send CPU, memory and restart signals to chat or tickets.
2. **Every paging alert has an owner and a runbook link.** No owner, no page.
3. **Wire the paging tool** to production alerts with a clear first responder per service tier.
4. **Define SLOs for tier-1 services** and alert on burn rate. Same model as architecture 01, ADR 0004.
5. **Close the loop with delivery:** annotate releases on dashboards, and let SLO burn trigger rollback (see GitOps hardening roadmap).

## 5. Failure modes

| What fails | How it is detected | Mitigation |
|---|---|---|
| Agent not running on a cluster | Missing-data monitor on agent heartbeat | GitOps reconciles it back; platform alert for gaps |
| Log volume spike blows the budget | Daily volume and cost monitor per service | Per-service quotas, sampling and exclusion rules |
| Backend outage | Out-of-band check on the backend itself | Chat/paging fallback, archive retained, runbook for degraded mode |
| Alert fatigue | Alert volume and acted-on ratio | Prune, page only on symptoms, review monthly |
| Wrong default monitor floods teams | Feedback in review | Defaults are versioned code; roll back in Git |
| Sensitive data in logs | Pattern scanning at the collector | Redaction rules at the edge, not at the backend |

## 6. Decisions

| ADR | Decision | Status |
|---|---|---|
| [0001](adr/0001-platform-delivered-agent-and-default-monitors.md) | The platform delivers the agent and default monitors; product teams do no setup | Accepted |
| [0002](adr/0002-evidence-based-backend-evaluation-and-log-tiering.md) | Evaluate a cheaper backend on evidence; tier logs; keep an exit path | Proposed (evaluation in progress) |
| [0003](adr/0003-symptom-based-alerting-and-paging.md) | Page on user-visible symptoms tied to SLOs; chat for the rest | Proposed (target state) |
