# Virtualization & Per-App Unprivileged LXC Architecture

**Layer 2 · Virtualization & Storage**

## Overview / Function

Proxmox VE 9.3.1 is the compute platform. Workloads run as LXC containers,
almost all unprivileged, with one application per container. The lab moved
off k3s so firewalling, backups, and day-to-day operations stay scoped to a
single guest. `incus-pi` hosts ARM64 Incus containers for services that
should survive Proxmox maintenance.

## Architecture & Stack

| Piece | Detail |
|---|---|
| Hypervisor | Proxmox VE 9.3.1, single node |
| Guests | ~55 LXC containers, almost all unprivileged |
| Pattern | One app per container |
| Prior platform | k3s, retired after the LXC migration |
| Guest OS standard | Debian 13 templates for new unprivileged LXCs |
| Off-hypervisor runtime | Incus on `incus-pi` (ARM64) |
| Networks | VLAN-tagged NICs on `vmbr0`; per-guest firewall enabled |

## Key Engineering Decisions & Tradeoffs

- Kubernetes on a single home node added control-plane overhead without
  buying multi-node scheduling. Per-app LXCs map cleanly onto per-guest
  firewall files and per-guest backups.
- Unprivileged containers keep guest root from mapping to host root.
- Nesting is enabled only where an app needs Docker inside the LXC.
- Incus on the Pi is for always-on supporting services (waker, watchdog,
  small apps), not a second copy of the whole catalog.
- Heavy or intermittent apps stay stopped until Service-On-Demand wakes them
  (see [element 15](15-service-on-demand-and-lifecycle-automation.md)).

## Security & Operational Hardening

- New guests start with firewall enabled and `zt-base` only; extra flows are
  added on purpose.
- SSH on guests is key-only. Password authentication is disabled.
- Resource limits are set per container to contain noisy neighbors on one
  host.
- The retired k3s node is stopped and retained only until retirement is
  complete.
- Provisioning examples in the homelab repo are dry-run by default and use
  documentation addresses.

## Resume-Ready Highlights

- Operated Proxmox VE 9.3.1 with ~55 unprivileged LXC containers and a
  one-app-per-container standard.
- Migrated application hosting off k3s to simplify per-guest firewalling,
  backups, and operations.
- Standardized new guests on Debian 13 unprivileged LXCs with VLAN tags,
  explicit resource limits, and default-deny firewalls.
- Ran an ARM64 Incus host on `incus-pi` for off-hypervisor services that
  survive Proxmox maintenance.

## Deep Dive & Navigation

- Homelab doc: [Layer 2 — Virtualization, storage and backups](https://github.com/zhilson11/homelab/blob/main/docs/03-virtualization-and-storage.md)
- Provisioning standard: [Unprivileged LXC templates](https://github.com/zhilson11/homelab/blob/main/iac/lxc-templates/README.md)
- [Previous: DNS High Availability](05-dns-high-availability.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: Storage & Backup Resilience](07-storage-and-backup-resilience.md)
