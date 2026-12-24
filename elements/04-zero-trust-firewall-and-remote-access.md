# Zero-Trust Per-Guest Firewall & Tailscale Mesh

**Layer 1 · Network & Zero-Trust**

## Overview / Function

VLAN segmentation is only the first cut. Each Proxmox guest also runs a
default-deny firewall composed from shared security groups plus the flows
that guest actually needs. Remote administration rides a Tailscale mesh with
two HA subnet routers. No inbound admin ports are opened on the home edge.

## Architecture & Stack

| Control | Implementation |
|---|---|
| Datacenter policy | Proxmox firewall enabled, `policy_in: DROP` |
| Shared baseline | `zt-base`: admin SSH, monitoring in, DNS out |
| Update path | `zt-apt`: Debian mirrors only |
| Web egress tier | `zt-web`: drop RFC1918, CGNAT, and link-local first, then allow public web/apt |
| Naming | Aliases and IPSets so rules read as intent |
| Management plane | Hypervisor SSH and UI limited to admin sources |
| Remote access | Tailscale mesh; subnet routers `tailscale-router` (LXC) and `dns-pi` |
| Inbound admin | None on the public edge |

## Key Engineering Decisions & Tradeoffs

- Per-guest firewalls match the one-app-per-LXC model. A shared cluster
  policy plus small guest files is easier to review than one giant ruleset.
- `zt-web` exists because "allow HTTP/HTTPS" is otherwise a path back into
  internal networks. Internal, CGNAT, and link-local destinations drop first.
- Two subnet routers keep Tailscale LAN access alive if either the Proxmox
  LXC or `dns-pi` is down.
- Tailscale replaces port forwards for administration. Cloud instance SSH is
  reachable only over the mesh.

## Security & Operational Hardening

- Every guest attaches `zt-base`. Extra ports are explicit.
- Locked-down guests use `zt-apt` or `zt-web` so a compromised container
  cannot freely scan internal hosts.
- Inbound drops are logged. The download container also logs outbound drops
  toward internal ranges for `ct197-netmon`.
- Sanitized firewall examples live in the homelab IaC tree. Live addresses
  are not published.

## Resume-Ready Highlights

- Enabled a Proxmox datacenter firewall with `policy_in: DROP` and composed
  guests from reusable `zt-base` and egress-tier security groups.
- Wrote `zt-web` so public web access cannot be used to reach RFC1918, CGNAT,
  or link-local destinations.
- Operated Tailscale with dual HA subnet routers (`tailscale-router` LXC and
  `dns-pi`) and kept inbound admin ports closed.
- Restricted hypervisor management to named admin sources and logged drops
  for downstream detection.

## Deep Dive & Navigation

- Homelab doc: [Layer 1 — Network, VLANs and zero-trust firewall](https://github.com/zhilson11/homelab/blob/main/docs/02-network-and-vlans.md)
- Sanitized IaC: [Proxmox zero-trust firewall examples](https://github.com/zhilson11/homelab/blob/main/iac/proxmox-firewall/README.md)
- [Previous: Network Segmentation](03-network-segmentation-and-vlans.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: DNS High Availability](05-dns-high-availability.md)
