# Diagram 4: Delivery, reliability and cost loops

Three feedback loops that run on top of the platform. Together they turn "a cluster" into "a product teams can trust".

## Delivery: build once, promote by tag

```mermaid
flowchart LR
    DEV["Developer<br/>pull request"] --> CI["CI: build · test · scan · sign"]
    CI --> REG[("Container registry<br/>immutable tag")]
    CI --> GITOPS_DEV["GitOps repo<br/>dev overlay: new tag"]
    GITOPS_DEV --> CD1["GitOps controller → dev"]
    CD1 -->|"checks pass"| PROMO1["Promote: same tag in staging overlay"]
    PROMO1 --> CD2["GitOps controller → staging"]
    CD2 -->|"approval + SLO healthy"| PROMO2["Promote: same tag in prod overlay"]
    PROMO2 --> CD3["GitOps controller → prod"]
```
The image is built **once**; each environment only changes which tag it points to. What runs in prod is exactly what was tested in staging.

## Reliability: SLO → burn rate → policy

```mermaid
flowchart LR
    SLI["SLIs from user journeys<br/>availability · latency"] --> SLO["SLO<br/>e.g. 99.9% monthly"]
    SLO --> BUDGET["Error budget<br/>43.2 min / 30 days"]
    BUDGET --> BURN{"Burn rate alerts<br/>multi-window"}
    BURN -->|"fast burn"| PAGE["Page on-call"]
    BURN -->|"slow burn"| TICKET["Ticket + review"]
    BUDGET --> POLICY{"Budget status"}
    POLICY -->|"healthy"| SHIP["Ship normally"]
    POLICY -->|"at risk"| FOCUS["Reliability work first<br/>tighter change review"]
    POLICY -->|"exhausted"| FREEZE["Freeze risky releases"]
```

## Cost: tag → allocate → showback → chargeback

```mermaid
flowchart LR
    TAGS["Mandatory tags<br/>product · owner · cost-center · env<br/>(enforced by policy)"] --> BILL[("Cloud billing data")]
    LABELS["Namespace + labels<br/>per team"] --> ALLOC["Kubernetes cost allocation"]
    BILL --> MODEL["Cost model<br/>direct + shared (hub · DR · platform)"]
    ALLOC --> MODEL
    MODEL --> SHOW["Showback dashboards<br/>monthly review"]
    SHOW -->|"≥ 90% attributed and trusted"| CHARGE["Chargeback with finance"]
    SHOW --> LEVERS["Levers: right-size · spot ·<br/>commitments · off-hours scale-down"]
```
