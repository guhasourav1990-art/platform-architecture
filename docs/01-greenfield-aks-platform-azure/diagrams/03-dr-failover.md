# Diagram 3: DR failover (sequence) and tiers

Active-passive, warm standby, **semi-automated** failover (see ADR-0002).

```mermaid
sequenceDiagram
    autonumber
    participant Probe as Health probes
    participant Steer as Global traffic steering
    participant OnCall as On-call engineer
    participant Run as DR runbook (scripted)
    participant DB as Data tier (DR replica)
    participant K8s as DR AKS (scaled down)
    participant Users

    Probe->>Steer: Primary unhealthy (multi-location, sustained)
    Steer-->>Users: Primary removed from rotation
    Probe->>OnCall: Page: regional failure suspected
    OnCall->>OnCall: Decide: real failure vs false positive
    OnCall->>Run: Declare DR and start runbook
    Run->>DB: Promote replica to primary
    Run->>K8s: Scale up node pools and workloads
    Run->>K8s: Verify health checks and smoke tests
    Run->>Steer: Confirm DR endpoints healthy
    Steer-->>Users: Traffic served from DR region
    Note over Users,K8s: RTO clock stops here (target 60 min tier 1)
    OnCall->>OnCall: Communicate status and watch SLO burn
    Note over OnCall,DB: Later: rebuild primary, re-replicate, planned failback
```

## Tiering (cost vs recovery)
| Tier | Example services | RTO target | Standby posture |
|---|---|---|---|
| 1 | Checkout, authentication | < 1 h | Warm standby, replicated data |
| 2 | Core internal services | < 4 h | Scaled-to-zero compute, replicated data |
| 3 | Reporting, batch | < 24 h | Rebuild from IaC and backups |

## Why semi-automated
Automatic data promotion on a false positive risks split-brain. Detection and traffic removal are automatic; promotion is a **deliberate, scripted, rehearsed** step.

## Verification
Quarterly failover exercise per tier. Measure time-to-detect, time-to-decide, time-to-recover. Results feed the error-budget review.
