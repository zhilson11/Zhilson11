# 10-VLAN Network Architecture & Edge Routing

**Layer 1 · Network & Zero-Trust**

## Overview / Function

The LAN is split into ten VLANs so infrastructure, management, servers,
workstations, household clients, IoT, cameras, guests, VPN users, and
application containers do not share one flat network. The EdgeRouter X
currently routes and filters between those VLANs; the planned replacement is
the MikroTik hEX S (2025). UniFi switching and access points carry the
segments, with per-VLAN SSIDs.

## Architecture & Stack

| VLAN | Name | Documentation subnet | Purpose |
|---|---|---|---|
| 10 | Infra | `10.x.10.0/24` | NAS units, Pis, UniFi devices, hypervisor management |
| 11 | Mgmt | `10.x.11.0/24` | Network device management |
| 20 | Servers | `10.x.20.0/24` | Front door, identity, DNS, Tailscale router |
| 30 | Workstations | `10.x.30.0/24` | Trusted PCs and personal devices |
| 40 | Kids | `10.x.40.0/24` | Kids VLAN with filtered DNS |
| 50 | IoT | `10.x.50.0/24` | Smart-home devices; isolated from internal networks |
| 60 | Cameras | `10.x.60.0/24` | IP cameras |
| 70 | Guest | `10.x.70.0/24` | Guest Wi-Fi |
| 80 | VPN | `10.x.80.0/24` | VPN clients |
| 90 | Apps | `10.x.90.0/24` | Application containers |

Supporting controls:

- DHCP reservations on the edge router
- Forced DNS redirection on filtered networks
- SNMPv3 polling for LibreNMS
- Syslog export from the router into Loki
- Dedicated 10 GbE storage bridge `vmbr1` with MTU 9000
- VLAN-aware LAN bridge `vmbr0` on the Proxmox host
- UniFi Network Application in an unprivileged LXC

## Key Engineering Decisions & Tradeoffs

- Ten VLANs cost more firewall and SSID work than a flat LAN, and they make
  lateral movement a policy problem instead of a default path.
- Front-door and identity containers sit on Servers (VLAN 20) because they
  must reach other networks. Application containers stay on Apps (VLAN 90).
- Physical hosts (Pis, NAS) stay on the infrastructure side.
- Jumbo frames on `vmbr1` keep NFS and backup traffic on the storage link.
- The EdgeRouter X remains in production during the hEX S transition so
  routing policy can move deliberately.

## Security & Operational Hardening

- Inter-VLAN policy defaults to deny between untrusted and internal networks.
  IoT, Cameras, and Guest cannot initiate into internal VLANs.
- Forced DNS stops clients on filtered networks from skipping AdGuard.
- Router syslog lands in Loki for dashboards and `iot-netmon`.
- SNMPv3 replaces community-string SNMP for device monitoring.
- Published diagrams use `10.x.<vlan>.0/24` placeholders only.

## Resume-Ready Highlights

- Designed and operated a 10-VLAN home network (Infra, Mgmt, Servers,
  Workstations, Kids, IoT, Cameras, Guest, VPN, Apps) with documented
  placement rules.
- Enforced DHCP reservations, forced DNS redirection, SNMPv3, and syslog
  export from the edge router into the logging stack.
- Built a dedicated 10 GbE MTU 9000 storage bridge so bulk traffic stays off
  the 1 GbE LAN.
- Managed UniFi switching and indoor/outdoor APs with per-VLAN SSIDs from a
  containerized controller.

## Deep Dive & Navigation

- Homelab doc: [Layer 1 — Network, VLANs and zero-trust firewall](https://github.com/zhilson11/homelab/blob/main/docs/02-network-and-vlans.md)
- [Previous: Asset Inventory & CMDB](02-asset-inventory-and-cmdb-homebox.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: Zero-Trust Firewall](04-zero-trust-firewall-and-remote-access.md)
