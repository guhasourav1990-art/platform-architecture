# Diagram 2: End-to-end lifecycle (infrastructure change and application change)

Two flows share one principle: **nothing reaches production without review, a recorded decision, and the same artifact that was tested.**

## A. Infrastructure change

```mermaid
sequenceDiagram
    autonumber
    actor Team as Product team
    participant Repo as Product infra repo
    participant CI as CI pipeline
    actor Plat as Platform team
    participant Dev as Dev + Stage accounts
    participant CR as Change request
    participant Prod as Prod account

    Team->>Repo: Open PR (modules pinned to a release)
    Repo->>CI: Run checks
    CI-->>Repo: Plans for dev, stage and prod posted to the PR
    Note over CI,Repo: Policy checks on the plan (target state)
    Plat->>Repo: Review and approve
    Team->>Repo: Merge to main
    Repo->>CI: Apply
    CI->>Dev: Apply dev, then stage (automatic)
    Team->>CR: Raise change request for prod
    CR-->>Team: Approved
    Team->>CI: Run manual prod workflow (CR number as input)
    CI->>Prod: Apply the SAME reviewed plan
    Note over CI,Prod: Fails if prod drifted and the plan differs
```

## B. Application change

```mermaid
sequenceDiagram
    autonumber
    actor Dev as App developer
    participant App as App repo (platform workflow)
    participant RD as Dev registry
    participant GD as GitOps hub (dev)
    participant RS as Stage registry
    participant GS as GitOps hub (stage)
    participant RP as Prod registry
    participant GP as GitOps hub (prod)

    Dev->>App: Merge PR to main
    App->>RD: Build once, scan, tag, push
    RD-->>GD: New image detected
    GD->>GD: Deploy to dev clusters
    Dev->>App: Run "promote to stage" after testing in dev
    App->>RS: Copy the same image
    RS-->>GS: New image detected, deploy to stage
    Dev->>App: Run "promote to prod" after testing in stage
    App->>RP: Copy the same image
    RP-->>GP: New image detected, deploy to prod
    Note over App,RP: Digest check, signature verify, CR link (target state)
```

## How to read it
- **A** governs *what exists* (accounts, clusters, data). **B** governs *what runs* (application versions).
- Both have **fast lower environments and deliberate production**.
- Both **apply or promote the exact thing that was reviewed or tested**, never a rebuild or a fresh, unreviewed plan.
