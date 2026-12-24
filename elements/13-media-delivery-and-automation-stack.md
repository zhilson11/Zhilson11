# Automated Media Delivery Stack

**Layer 5 · Application Services**

## Overview / Function

The media stack is a request-to-playback pipeline. A request enters
Jellyseerr, library managers talk to indexers, the download client fetches
into quarantine, and Jellyfin plays verified files from the media library.
Each app runs as its own unprivileged LXC. Untrusted downloads stay behind
the quarantine pipeline until they pass scan and hash checks.

## Architecture & Stack

| App | Role |
|---|---|
| Jellyseerr | Request portal |
| Sonarr | TV library manager |
| Radarr | Movie library manager |
| Prowlarr | Indexer manager |
| FlareSolverr | Indexer helper proxy |
| Bazarr | Subtitle manager |
| Unpackerr | Archive extraction for imports |
| Recyclarr | Quality profile sync for Sonarr/Radarr |
| Batcharr | Batch media helper |
| Jellyfin | Playback |
| qBittorrent + Gluetun | Download client, isolated (see quarantine pipeline) |

Libraries live on TrueNAS and are bind-mounted into the guests that need
them. Application containers sit on the Apps VLAN (`10.x.90.0/24`).

## Key Engineering Decisions & Tradeoffs

- One LXC per media app matches the rest of the platform: independent
  firewall files, backups, and restarts.
- Recyclarr keeps quality profiles consistent instead of hand-editing
  Sonarr and Radarr after every preference change.
- The download client is intentionally not a peer of the library writers.
  Quarantine is the only path from fetch to incoming folders.
- Jellyfin reads the library; it does not participate in download trust
  decisions.

## Security & Operational Hardening

- Media guests attach `zt-base` plus only the peer ports they need (for
  example, Sonarr to the download client API).
- Download isolation, VPN lockdown, and verified pull are documented in
  [element 09](09-isolated-download-quarantine-pipeline.md).
- Library datasets on TrueNAS have their own snapshots.
- Guests are included in nightly `vzdump` and PBS jobs.

## Resume-Ready Highlights

- Built a request-to-playback media pipeline: Jellyseerr, Sonarr, Radarr,
  Prowlarr, FlareSolverr, Bazarr, Unpackerr, Recyclarr, Batcharr, Jellyfin.
- Ran each media service as an isolated unprivileged LXC on the Apps VLAN.
- Decoupled untrusted downloads from the library with the quarantine
  pipeline and verified one-way pull.
- Kept quality profiles and subtitle/archive helpers as first-class guests
  instead of sidecar processes on a shared media VM.

## Deep Dive & Navigation

- Homelab doc: [Layer 5 — Services and apps](https://github.com/zhilson11/homelab/blob/main/docs/07-services-catalog.md)
- Quarantine path: [Isolated Download Quarantine](09-isolated-download-quarantine-pipeline.md)
- [Previous: Observability & Status](12-observability-kiosk-and-public-status.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: Core Applications](14-self-hosted-core-applications.md)
