# ADR-0001: Hub-and-spoke with peering and a centralized firewall

- **Status:** Accepted
- **Deciders:** platform owner
- **Last reviewed:** 2026-11-04
- **Context scope:** per region

## Context
Many product teams need isolated networks, but security needs one place to inspect inbound, egress and east-west traffic, and the organization needs one place to attach shared services (DNS, bastion, log export). Flat networks make isolation and inspection impossible; fully meshed networks do not scale.

## Options considered
1. **Flat network / one big VNet:** simplest, weakest isolation, painful address management at scale.
2. **Hub-and-spoke with VNet peering + centralized firewall:** clear trust boundaries, one inspection point, simple mental model.
3. **Managed global network service (Virtual WAN / Transit Gateway / Cloud WAN):** best for many regions and branch connectivity; more cost and abstraction.
4. **Full mesh peering:** no central choke point but O(n²) relationships and no consistent inspection.

## Decision
Hub-and-spoke with peering in each region. One hub per region hosts the WAF-enabled gateway, the firewall, private DNS and bastion; prod and non-prod each get their own spoke; a separate management VNet hosts operations tooling. All spoke egress and cross-spoke traffic is forced through the hub firewall via user-defined routes.

## Consequences
- ✅ Clear blast-radius boundaries; one place for policy, logging and egress allow-listing.
- ✅ Spokes are cheap and fast to create from a module (landing-zone-as-code).
- ⚠️ The hub firewall is a shared choke point: size and test it, run it HA, define a fast-path for trusted internal flows.
- ⚠️ Peering is non-transitive: spoke-to-spoke needs explicit routing through the hub.
- 🔁 Revisit a managed global network service when region or connection count grows past what peering stays readable for.

## Address plan principle
Allocate a large block per region, a mid-size block per spoke, and keep DR-region ranges non-overlapping with primary ranges from day one (overlaps make later connectivity impossible). Real ranges are never published; examples use documentation placeholders.
