# ZFS Storage, 3-2-1 Backups & Disaster Recovery

**Layer 2 · Virtualization & Storage**

## Overview / Function

Local ZFS holds container roots and purpose datasets. TrueNAS holds bulk
libraries and the Proxmox Backup Server datastore over a dedicated 10 GbE
NFS link. Backups follow a 3-2-1 pattern: live data, local/PBS copies,
off-host Pi copies, and a scheduled cold Synology copy. Monthly restore
drills prove the backups boot.

## Architecture & Stack

| Piece | Detail |
|---|---|
| Local pool | ZFS `tank`, striped mirrors, ~928 GiB usable |
| Snapshots | Rolling child-dataset snapshots; pool root excluded |
| Bulk storage | TrueNAS NFS over dedicated 10 GbE (`vmbr1`, MTU 9000) |
| TrueNAS contents | Media library, Immich library, Syncthing data, PBS datastore |
| Guest backups | Nightly `vzdump` plus Proxmox Backup Server |
| Off-host copies | Dual nightly guest-backup copies to both Pis' NVMe drives |
| Cold copy | Scheduled Synology DS220j rsync window, then power-down |
| Recovery test | Monthly restore drill into a scratch container |

## Key Engineering Decisions & Tradeoffs

- Striped mirrors on four HDDs give local redundancy and usable capacity
  without pretending the single host is a storage cluster.
- TrueNAS stays on the 10 GbE link so media and backup traffic do not fight
  the 1 GbE LAN.
- Snapshotting child datasets, not the pool root, avoids pinning pruned
  `vzdump` archives and filling `tank`.
- PBS adds deduplicated snapshot backups beside simple `vzdump` archives.
- The Synology is a cold target: it is not another always-on NAS.
- Restore drills restore one rotating small LXC, boot-check it, then destroy
  only the scratch container.

## Security & Operational Hardening

- `tank/quarantine` is a separate dataset with `exec=off`, `setuid=off`,
  `devices=off` (see [element 09](09-isolated-download-quarantine-pipeline.md)).
- TrueNAS keeps its own ZFS snapshots of exported datasets.
- PBS task failures are watched and alerted.
- `/etc/pve` configuration is backed up on a schedule.
- Privileged TrueNAS administration goes through the PAM broker
  (see [element 08](08-identity-pki-and-access-control.md)).

## Resume-Ready Highlights

- Built local ZFS pool `tank` (~928 GiB usable) as striped mirrors for
  container storage, with rolling snapshots on child datasets.
- Served TrueNAS over a dedicated 10 GbE NFS link for media, Immich,
  Syncthing, and the PBS datastore, with TrueNAS-side snapshots.
- Combined nightly `vzdump`, Proxmox Backup Server, dual Pi NVMe copies, and
  a scheduled cold Synology copy.
- Ran monthly restore drills that boot-check a restored guest before
  destroying the scratch container.

## Deep Dive & Navigation

- Homelab doc: [Layer 2 — Virtualization, storage and backups](https://github.com/zhilson11/homelab/blob/main/docs/03-virtualization-and-storage.md)
- [Previous: Virtualization Platform](06-virtualization-and-container-platform.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: Identity, PKI & Access](08-identity-pki-and-access-control.md)
