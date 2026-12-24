# Self-Hosted Productivity, Docs, Dev & Utility Services

**Layer 5 · Application Services**

## Overview / Function

Day-to-day tools run as self-hosted services instead of a pile of SaaS
accounts. Photos, documents, file sync, git, dashboards, speech, mobile
builds, reading, and a Kids VLAN internet control each have a home in the
lab. Unused platforms are retired on purpose, with data kept intact.

## Architecture & Stack

| Service | Role |
|---|---|
| Immich | Photo library; database stays on TrueNAS by design |
| Paperless-ngx | OCR document management; internal only |
| Syncthing | File sync; replaced Nextcloud |
| Forgejo | Git hosting and issue tracking |
| Homepage | Unified dashboard |
| Kokoro TTS | Text-to-speech |
| Swift/xtool | iOS build environment |
| Reading Quest | Reading app |
| Kids VLAN kill-switch | Phone UI that toggles Kids VLAN internet through a forced-command-restricted SSH key to the edge router |

Kill-switch actions: immediate conntrack flush, firewall toggle, and cron
schedules.

Retired / sunset examples: FreePBX was shut down cleanly without data loss.
k3s was retired after the move to per-app LXCs.

## Key Engineering Decisions & Tradeoffs

- Syncthing replaced Nextcloud because the lab needed reliable file sync
  more than a bundled groupware suite.
- Paperless-ngx stays internal. It is not published through Tailscale
  Funnel.
- Forgejo covers git and issues, which also lets a separate ticket desk
  retire.
- The Kids VLAN kill-switch uses a forced-command SSH key so the phone UI
  can run three router actions and nothing else.
- Sunset work is part of operations: stop the service, keep the data, remove
  it from the live catalog.

## Security & Operational Hardening

- Private apps stay on internal VLANs behind NPM and, where configured,
  Authentik.
- Immich library data sits on TrueNAS snapshots; the app guest is backed up
  with the rest of the LXC fleet.
- The kill-switch key cannot open a general router shell. Forced command
  plus conntrack flush makes a disable take effect immediately.
- Published docs omit household names, phone identifiers, and live router
  addresses.

## Resume-Ready Highlights

- Self-hosted Immich, Paperless-ngx, Syncthing, Forgejo, Homepage, Kokoro
  TTS, a Swift/xtool iOS build environment, and Reading Quest as isolated
  services.
- Replaced Nextcloud with Syncthing for file sync and kept Paperless-ngx
  internal-only.
- Built a Kids VLAN internet kill-switch phone UI using a
  forced-command-restricted SSH key for conntrack flush, firewall toggle,
  and cron schedules.
- Retired unused platforms, including a clean FreePBX sunset without data
  loss and k3s retirement after the LXC migration.

## Deep Dive & Navigation

- Homelab doc: [Layer 5 — Services and apps](https://github.com/zhilson11/homelab/blob/main/docs/07-services-catalog.md)
- [Previous: Media Delivery Stack](13-media-delivery-and-automation-stack.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: Service-On-Demand](15-service-on-demand-and-lifecycle-automation.md)
