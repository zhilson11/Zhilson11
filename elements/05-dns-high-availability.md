# High-Availability DNS & Network Filtering

**Layer 1 · Network & Zero-Trust**

## Overview / Function

DNS is both a dependency and a control plane. AdGuard Home runs as a
primary/secondary pair behind a keepalived virtual IP so clients keep one
resolver address. The edge router forces selected networks onto that VIP.
`dns-pi` adds an off-hypervisor DNS path when the Proxmox host is down.

## Architecture & Stack

| Piece | Role |
|---|---|
| `dns` | AdGuard Home primary |
| `dns-ha` | AdGuard Home secondary / hot backup |
| keepalived VIP | Stable resolver address for clients |
| Config sync | Scheduled sync from primary to secondary |
| Forced DNS | Router DNAT of port 53 on filtered networks to the VIP |
| Client groups | Workstations, Kids, and a default group with distinct filtering |
| `dns-pi` | Secondary off-host DNS resilience on Raspberry Pi |

## Key Engineering Decisions & Tradeoffs

- A VIP is simpler for DHCP and static clients than teaching every device
  about two resolver addresses.
- Primary/secondary AdGuard plus scheduled sync is enough HA for a single-site
  lab. The Pi covers the case where the hypervisor itself is unavailable.
- Forced DNS is applied where filtering must stick (IoT, Guest, Kids, and
  similar networks). Workstations can prefer AdGuard with a documented
  fallback policy.
- Query logs give domain-level visibility without intercepting HTTPS.

## Security & Operational Hardening

- Guest DNS egress in `zt-base` is limited to the AdGuard VIP.
- Filtered VLANs cannot trivially bypass AdGuard because the router redirects
  port 53.
- Kids VLAN filtering is a separate client group from workstation policy.
- AdGuard query logs are collected into the logging stack for review.
- Resolver addresses in public docs use the `10.x.20.0/24` documentation
  pattern, never live LAN IPs.

## Resume-Ready Highlights

- Built an AdGuard Home HA pair (`dns` + `dns-ha`) behind a keepalived VIP.
- Synchronized filtering configuration from primary to secondary on a
  schedule so failover does not serve a stale policy.
- Enforced forced-DNS interception on filtered VLANs at the edge router.
- Kept `dns-pi` as off-host DNS resilience for hypervisor maintenance or
  outage.

## Deep Dive & Navigation

- Homelab doc: [Layer 1 — Network, VLANs and zero-trust firewall](https://github.com/zhilson11/homelab/blob/main/docs/02-network-and-vlans.md)
- [Previous: Zero-Trust Firewall](04-zero-trust-firewall-and-remote-access.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: Virtualization Platform](06-virtualization-and-container-platform.md)
