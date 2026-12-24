# Service-On-Demand (SOD) Wake-on-Visit & Ops Automation

**Layer 5 · Application Services & Automation**

## Overview / Function

Heavy or intermittent services stay stopped until someone opens their URL.
The SOD waker runs on `incus-pi`, off the main hypervisor, and uses narrowly
scoped Proxmox API access to start the matching container. Visitors see a
live wake progress screen. Idle guests shut down after 48 hours. Operators
can also stop a SOD guest gracefully. A separate update pipeline watches
versions and applies auto-safe updates in a window.

## Architecture & Stack

| Piece | Detail |
|---|---|
| Waker host | `incus-pi` (survives Proxmox maintenance) |
| Control plane | Proxmox API with narrowly scoped access |
| Wake trigger | URL visit to a stopped SOD service |
| UX | Live wake progress screen from URL open to app ready |
| Idle policy | 48-hour idle auto-shutdown |
| Manual stop | Graceful shut-off; containers are stopped, not deleted |
| Example SOD apps | Ollama, Open-WebUI, Guacdesk, DocuSeal, Gridfinity Studio, TV Remote, Kids Desktop |
| Updates | Daily version watch, weekly auto-safe apply with snapshot and rollback, weekly OS report |

## Key Engineering Decisions & Tradeoffs

- Always-on LLMs, remote desktop gateways, and similar guests waste RAM on a
  32 GiB host. SOD trades a short wake delay for headroom.
- Putting the waker on the Incus Pi means a stopped Proxmox guest can still
  be requested while supporting services on the Pi stay up. The hypervisor
  itself must be available to start the guest.
- Scoped API access is required because a waker that can do anything on
  Proxmox is a standing admin credential.
- Auto-shutdown is idle-based (48 hours), not a nightly kill of every SOD
  guest.
- Update automation snapshots first and rolls back on failure. Only apps
  marked auto-safe are touched in the weekly window.

## Security & Operational Hardening

- SOD guests keep the same default-deny firewalls as always-on guests.
- The waker's Proxmox API path is firewalled and limited to the calls it
  needs.
- Manual shut-off is graceful. SOD never deletes the container.
- Update notifications go to ntfy. Failed updates roll back from the
  pre-change ZFS snapshot.
- Published descriptions name the SOD apps and the policy. API tokens stay
  unpublished.

## Resume-Ready Highlights

- Built an off-hypervisor Service-On-Demand waker on `incus-pi` that starts
  stopped containers on URL visit through a scoped Proxmox API.
- Covered intermittent apps including Ollama, Open-WebUI, Guacdesk,
  DocuSeal, Gridfinity Studio, TV Remote, and Kids Desktop.
- Showed live wake progress and enforced 48-hour idle auto-shutdown plus
  manual graceful stop.
- Operated an update pipeline with daily version watch, snapshot-backed
  weekly apply for auto-safe apps, and rollback on failure.

## Deep Dive & Navigation

- Homelab doc: [Layer 5 — Services and apps](https://github.com/zhilson11/homelab/blob/main/docs/07-services-catalog.md)
- Update notes: [Layer 4 — Security and monitoring](https://github.com/zhilson11/homelab/blob/main/docs/05-security-and-monitoring.md)
- [Previous: Core Applications](14-self-hosted-core-applications.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: Off-Site Cloud](16-offsite-always-free-cloud.md)
