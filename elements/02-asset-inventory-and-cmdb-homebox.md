# Physical IT Asset Inventory & Barcode CMDB

**Layer 0 · Hardware & Procurement**

## Overview / Function

Homebox is the lab's physical IT asset inventory and lightweight CMDB. It
records hardware from intake through room-level location so procurement,
moves, and retirement have a single source of truth. A USB barcode scanner
speeds intake; the service itself runs off the main application path in a
dedicated container.

## Architecture & Stack

| Piece | Detail |
|---|---|
| Application | Homebox v0.27.1 |
| Runtime | Dedicated Debian 13 Incus container |
| Storage | NVMe-backed ZFS with automated daily snapshots |
| Intake | USB barcode scanner workflow |
| Tracking | Asset records plus room-level location |

## Key Engineering Decisions & Tradeoffs

- A dedicated inventory app is simpler than stretching a wiki or spreadsheet
  into a CMDB. Homebox already models locations, labels, and hardware records.
- Running it in its own Incus container keeps the CMDB isolated from media
  and identity guests.
- Barcode intake reduces transcription errors when hardware arrives or moves.
- Daily ZFS snapshots cover accidental edits and container mistakes without a
  separate inventory backup product.

## Security & Operational Hardening

- The container is a single-purpose guest, not a shared jump host.
- Snapshots are automated daily on the ZFS dataset that holds the inventory.
- Published notes describe the workflow only. Asset tags, serial numbers,
  purchase records, and location nicknames stay out of public docs.

## Resume-Ready Highlights

- Deployed self-hosted Homebox v0.27.1 as the lab CMDB in a dedicated
  Debian 13 Incus container on NVMe ZFS.
- Built a USB barcode scanner intake workflow for rapid hardware receiving
  and room-level location tracking.
- Automated daily snapshots of the inventory dataset so asset history can be
  recovered after operator error.
- Tied procurement and lifecycle work to a living inventory instead of ad-hoc
  notes.

## Deep Dive & Navigation

- Related hardware sheet: [Hardware Procurement, Sizing & Lifecycle](01-hardware-procurement-and-lifecycle.md)
- Homelab hardware context: [Layer 0 — Hardware](https://github.com/zhilson11/homelab/blob/main/docs/01-hardware.md)
- [Previous: Hardware Procurement](01-hardware-procurement-and-lifecycle.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: Network Segmentation](03-network-segmentation-and-vlans.md)
