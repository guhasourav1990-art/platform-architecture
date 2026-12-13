# Diagram 1: Network (hub-and-spoke, one region)

Zoom-in of the "Primary region" box in the Level-0 picture. The DR region is the same shape (see diagram 3).

```mermaid
flowchart TB
    INET([Internet]) --> EDGE["Edge: CDN + WAF + DDoS"]

    subgraph HUB["Hub VNet (only network with a public path in)"]
      direction TB
      AGW["Application Gateway<br/>WAF v2"]
      FW["Central firewall<br/>inspect · egress allow-list"]
      BAS["Bastion"]
      PDNS["Private DNS"]
    end

    subgraph MGMT["Management VNet"]
      OPS["Ops tooling<br/>jump hosts"]
      LOGX["Log / telemetry export"]
    end

    subgraph PROD["Prod spoke VNet"]
      direction TB
      PING["Ingress subnet<br/>internal load balancer"]
      PAPP["AKS node subnets"]
      PDATA["Data subnet<br/>private endpoints"]
      PKV["Key Vault<br/>private endpoint"]
    end

    subgraph NONPROD["Non-prod spoke VNet"]
      NAPP["AKS (shared, namespaced)"]
      NDATA["Data subnet<br/>private endpoints"]
    end

    EDGE --> AGW
    AGW -->|"HTTPS, inspected"| FW
    FW -->|"peering + routes"| PING
    PING --> PAPP --> PDATA
    PAPP --> PKV
    PAPP -.->|"egress via hub"| FW
    FW -.-> NONPROD
    HUB <-->|"peering"| MGMT
    OPS -->|"private access only"| PAPP
    LOGX --> SIEM[("Central logging / SIEM")]
```

## How to read it
1. **One door in:** internet traffic reaches workloads only through the edge, the WAF gateway and the firewall.
2. **Spokes never face the internet:** prod and non-prod are separate networks; data and secrets are reached over private endpoints.
3. **Egress is controlled:** outbound traffic is forced through the hub firewall (allow-list), so a compromised pod cannot call out freely.
4. **Admin access is separate:** the management network is the only place operators work from; it reaches clusters privately.

## Controls on every subnet
Network security groups (default deny), flow logs, and policy that blocks public IPs on spoke resources.

## Address plan principle
Large block per region, mid-size block per spoke, **non-overlapping ranges between primary and DR from day one**. Real ranges are never published; use documentation ranges in examples.
