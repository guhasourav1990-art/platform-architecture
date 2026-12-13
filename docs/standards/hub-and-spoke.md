# Hub-and-spoke, in depth

"Hub and spoke" is one idea used in **three places** in a platform. Each time, shared, sensitive, expensive things sit in a central **hub** and many workloads connect as **spokes**. Understanding the same idea at three levels makes the whole platform easier to reason about.

| Hub type | Hub holds | Spokes are | Connection |
|---|---|---|---|
| **Network hub** | firewall, egress, DNS, edge, on-premises links | one network per workload group or environment | peering or a transit gateway |
| **Account hub** | shared VPC, state, registry, shared services | product accounts | resource sharing (RAM) |
| **Delivery hub** | the GitOps controller | product clusters | remote cluster registration |

```mermaid
flowchart TB
    subgraph NET["1. Network hub-and-spoke"]
      NH["Hub network<br/>edge · firewall · egress"] --- NS1["Spoke: prod"]
      NH --- NS2["Spoke: stage"]
      NH --- NS3["Spoke: shared tools"]
    end
    subgraph ACC["2. Account hub-and-spoke"]
      AH["Platform account<br/>VPC · state · registry"] --- AS1["Product account A"]
      AH --- AS2["Product account B"]
    end
    subgraph DEL["3. Delivery hub-and-spoke"]
      DH["Hub ArgoCD<br/>per environment"] --- DS1["Cluster A"]
      DH --- DS2["Cluster B"]
    end
```

---

## 1. Network hub-and-spoke

### The picture (Azure terms, with the AWS mapping)

```mermaid
flowchart LR
    U([Users]) --> EDGE["Edge<br/>CDN · WAF · DDoS protection"]
    EDGE --> DNS{"DNS steering<br/>priority routing"}
    DNS -- "priority 1" --> HUBP
    DNS -. "failure only" .-> HUBD
    subgraph PRIMARY["Primary region"]
      direction TB
      HUBP["Hub<br/>gateway subnets · firewall pair · internal load balancers"]
      HUBP --> PRODP["Prod spoke<br/>app tiers · data tier · private endpoints"]
      HUBP --> STGP["Stage spoke"]
      MGMT["Management network<br/>ops tooling · log export"] --- HUBP
    end
    subgraph DRR["DR region, warm standby"]
      direction TB
      HUBD["Hub"] --> PRODD["Prod spoke<br/>scaled down"]
    end
    PRODP -. "replication" .-> PRODD
```

| Concept | Azure | AWS equivalent |
|---|---|---|
| Hub network | Connectivity VNet | Inspection or egress VPC |
| Joining spokes | VNet peering or Virtual WAN | Transit Gateway attachments |
| Firewall in the hub | Network virtual appliances or Azure Firewall | Network Firewall, or a gateway load balancer with appliances |
| Edge | Front Door or CDN with WAF | CloudFront with WAF |
| Global steering | Traffic Manager priority routing | Route 53 failover or latency routing |
| Private access to PaaS | Private Link and private endpoints | Interface endpoints and PrivateLink |

### Rules that make it work

1. **Every packet between spokes passes the hub.** Spokes do not peer with each other, so the firewall sees all east-west traffic.
2. **Subnet tiers inside each spoke:** front end, ingress, application, data, private endpoints. A security rule on **every** subnet.
3. **Separate management network** for operations tooling, with logs exported to a security store.
4. **Prod and non-prod are different spokes,** never subnets of one network.
5. **One mirrored prod spoke in the DR region** (warm standby, scaled down), reached only on failure.
6. **A written address plan.** A larger range for hubs, a /20-ish range per spoke, no overlap with any other network that will ever connect.

### Decisions to record (and the trade-offs)

| Decision | Option A | Option B | Lean |
|---|---|---|---|
| Joining spokes | Peering (cheap, simple, many links) | Transit gateway or Virtual WAN (scales, costs per attachment and per GB) | Peering until about a dozen spokes, then a gateway |
| Firewall | Self-managed appliances (flexible) | Cloud-native firewall (managed, less flexible) | Cloud-native unless a feature is missing |
| Failover | DNS priority (simple, slow to switch) | Anycast or global load balancer (fast, costlier) | DNS priority for most; anycast for the strictest targets |
| DR posture | Active-passive warm standby | Active-active | Warm standby unless the business pays for active-active ([system design 01](https://github.com/guhasourav1990-art/system-design/blob/main/01-multi-region-failover.md)) |
| Private access | Private endpoints everywhere | Public endpoints with firewall rules | Private endpoints |

### Failure modes

| What fails | Symptom | Mitigation |
|---|---|---|
| The firewall pair is a bottleneck or single point of failure | All inter-spoke traffic slows or stops | Sized pair with health checks, load test it, plan scale-out |
| Address overlap discovered late | Cannot connect a new network | Address plan owned by one team, an IPAM tool |
| One spoke's rule change opens a path | Unexpected east-west access | Rules as code, review, flow-log alerts |
| The DR spoke has drifted | Failover works on paper only | Scheduled failover exercise, drift plans |
| DNS steering misconfigured | Traffic fails to switch | Health checks that test the user path, tested runbook |

Deeper walk-through with Azure naming: [01 greenfield platform on Azure](../01-greenfield-aks-platform-azure/README.md) and its [network diagram](../01-greenfield-aks-platform-azure/diagrams/01-network-hub-spoke.md).

---

## 2. Account hub-and-spoke (shared VPC)

The platform account of an environment **owns the network**; product accounts **use** it through resource sharing. This replaces "a network per product plus peering" with one network per environment.

```mermaid
flowchart LR
    subgraph PLAT["Platform account, one per environment"]
      VPC["Shared VPC"]
      REG[("Registry")]
      STATE[("State bucket")]
      HUB["GitOps hub"]
    end
    subgraph PA["Product account A"]
      CA["Cluster"] --- DA["Database"]
    end
    subgraph PB["Product account B"]
      CB["Cluster"]
    end
    VPC -- "RAM: private subnets" --> CA
    VPC -- "RAM: private subnets" --> DA
    VPC -- "RAM: private subnets" --> CB
    CA -- "pulls images" --> REG
    CB -- "pulls images" --> REG
    PA -. "pipeline writes own state prefix" .-> STATE
    PB -. "pipeline writes own state prefix" .-> STATE
```

**Full implementation, traps and decisions:** [`aws-landing-zone`](https://github.com/guhasourav1990-art/aws-landing-zone) ([RAM guide](https://github.com/guhasourav1990-art/aws-landing-zone/blob/main/docs/ram-shared-vpc.md), [account model](https://github.com/guhasourav1990-art/aws-landing-zone/blob/main/docs/account-model.md)).

**How the two hubs combine:** each environment's shared VPC is a spoke of the network hub. Traffic leaving the VPC to the internet or to on-premises goes through the hub's inspection layer.

```mermaid
flowchart LR
    PVPC["platform-prod shared VPC<br/>products' workloads live here"] -- "transit gateway attachment" --> TGW["Transit gateway"]
    SVPC["platform-stage shared VPC"] -- "attachment" --> TGW
    TGW --> INSP["Inspection and egress VPC<br/>firewall · NAT"]
    TGW --> ONP["On-premises link"]
    INSP --> NET(["Internet"])
```

---

## 3. Delivery hub-and-spoke (GitOps)

One ArgoCD **per environment** (the hub) manages many product clusters (the spokes) remotely.

```mermaid
flowchart TB
    GIT[("GitOps repository")]
    subgraph PLATPROD["platform-prod account"]
      HUBP["Prod hub ArgoCD"]
    end
    subgraph PRODS["Product accounts, prod"]
      C1["orders cluster"]
      C2["billing cluster"]
    end
    GIT --> HUBP
    HUBP -- "manages remotely" --> C1
    HUBP -- "manages remotely" --> C2
    HUBP -. "alerts on drift and sync failure" .-> OPS(["On-call"])
```

| Question | Hub per environment (this repo) | Controller per cluster | One global hub |
|---|---|---|---|
| Blast radius of a failure | One environment | One cluster | Everything |
| Credentials | Hub holds access to many clusters | Each cluster pulls from Git, no inbound access | One place holds all access |
| Operations | Few controllers | Many controllers to upgrade | One controller |
| Environment isolation | Strong | Strong | Weak |

**Decision:** a hub per environment. A dev mistake cannot touch prod; each hub has its own backup and recovery.

**Traps:** the hub holds credentials to its clusters (use short-lived credentials and automation instead of long-lived tokens), and if the hub is down, running workloads continue but deployments pause. 🎯 Hub backup and automated cluster registration are listed as target state.

**See:** [GitOps layer](../03-multi-account-ai-platform-aws/layers/02-gitops/README.md) and the sample repository [`gitops-apps`](https://github.com/guhasourav1990-art/gitops-apps).

---

## One request, all three hubs

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as GitOps repository
    participant Hub as Delivery hub per environment
    participant Spoke as Product cluster in a product account
    participant Net as Shared VPC and network hub
    Dev->>Git: Pull request sets the new image digest
    Git->>Hub: Hub sees the new commit
    Hub->>Spoke: Reconciles the cluster
    Spoke->>Net: Pods run in shared subnets
    Net-->>Spoke: Egress and inspection through the network hub
```

## Questions to ask in a design review

1. Which traffic must cross the hub, and what can bypass it?
2. What is the hub's capacity and failure behaviour, and is it tested?
3. What does a compromise of the hub give an attacker, in the network, account and delivery sense?
4. Who owns each hub, and how does a spoke team ask for a change?
5. At what number of spokes does the current joining method stop being the right one?
