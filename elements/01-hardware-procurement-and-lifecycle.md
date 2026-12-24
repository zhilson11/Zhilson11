# Hardware Procurement, Sizing & Lifecycle Engineering

**Layer 0 · Hardware & Procurement**

## Overview / Function

This element covers how the physical lab was specified, bought, and planned
for replacement. The design keeps one primary hypervisor, dedicated storage
appliances, and two off-hypervisor Raspberry Pi nodes, with a documented path
from the current EdgeRouter X to a MikroTik hEX S (2025). Recurring software
and cloud cost stays at $0/month.

## Architecture & Stack

| Device | Role | Notes |
|---|---|---|
| Supermicro SYS-5019S-MR (X11SSH-F) | Proxmox VE host | Xeon E3-1230 v6 (4C/8T), 32 GiB RAM, 256 GB NVMe boot, 4× 500 GB SATA HDD in ZFS striped mirrors |
| Host NICs | LAN + storage | Dual Intel X550 10 GbE and dual Intel I210 GbE |
| TrueNAS | Bulk storage | Media, photos, sync data, and PBS datastore over a dedicated 10 GbE link |
| Synology DS220j | Cold backup target | Powered for scheduled backup windows, then powered down |
| Raspberry Pi 4 ×2 | Off-hypervisor edge | 8 GB RAM, 256 GB NVMe, Debian 13: `dns-pi` and `incus-pi` |
| EdgeRouter X | Current edge router | VLAN routing and inter-VLAN firewall; replacement planned |
| MikroTik hEX S (2025) E60iUGS | Selected replacement | Chosen after a price / performance / longevity comparison |
| UniFi switch and APs | Switching and Wi-Fi | Indoor and outdoor coverage, controller in a container |
| Dell OptiPlex 5070 Micro | NAS replacement roadmap | Build parked until ready |

Router evaluation set: MikroTik RB5009, MikroTik L009, UniFi Cloud Gateway
Ultra, fanless N100 OPNsense, retired Cisco C1111-4P, retired USG-PRO-4, and
the selected MikroTik hEX S (2025) E60iUGS.

## Key Engineering Decisions & Tradeoffs

- One hypervisor keeps operations simple. Resilience comes from the Pis,
  TrueNAS, the cold Synology copy, and always-free cloud, not a second
  Proxmox node.
- Dual 10 GbE on the host exists so bulk storage and backup traffic can leave
  the 1 GbE LAN.
- The Pis are sized as always-on edge nodes (DNS, Incus, backup copies,
  watchdog) so Proxmox maintenance does not take every supporting service
  down with it.
- Router replacement was a procurement exercise, not a brand swap: evaluate
  current and retired options, then pick the hEX S on price, performance, and
  expected service life versus the EdgeRouter X.
- The OptiPlex 5070 Micro is the planned smaller NAS host. The build stays
  parked until it is ready, rather than running a half-migrated storage path.

## Security & Operational Hardening

- Physical hosts live on the infrastructure side of the VLAN plan; application
  containers live on the Apps VLAN.
- The Synology target stays offline except during scheduled backup windows.
- Hardware intake is recorded in the Homebox CMDB (see
  [element 02](02-asset-inventory-and-cmdb-homebox.md)).
- Published inventory uses model names and roles only. Serial numbers, MAC
  addresses, and site-specific identifiers stay unpublished.

## Resume-Ready Highlights

- Specified and operated a Supermicro 1U Proxmox host (Xeon E3-1230 v6,
  32 GiB RAM, NVMe boot, ZFS striped-mirror HDDs, dual 10 GbE + dual GbE).
- Separated bulk storage onto TrueNAS over a dedicated 10 GbE link and kept a
  scheduled cold copy on a Synology DS220j.
- Deployed two Raspberry Pi 4 edge nodes on Debian 13 with NVMe so DNS,
  Incus, backups, and watchdogs survive hypervisor maintenance.
- Ran a structured router procurement comparison and selected MikroTik hEX S
  (2025) to replace the EdgeRouter X while holding recurring cost at $0/month.

## Deep Dive & Navigation

- Homelab doc: [Layer 0 — Hardware](https://github.com/zhilson11/homelab/blob/main/docs/01-hardware.md)
- [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: Asset Inventory & CMDB](02-asset-inventory-and-cmdb-homebox.md)
