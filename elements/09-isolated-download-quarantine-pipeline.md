# Isolated Download Quarantine & Verification Pipeline

**Layer 4 · Security Operations**

## Overview / Function

Media downloads are untrusted until they have been isolated, scanned, and
copied with integrity checks. The download client writes only to a locked
ZFS dataset. A network-less systemd sandbox inspects files. A trusted
one-way puller admits content to the media library only after byte-size and
read-back SHA-256 verification.

## Architecture & Stack

| Stage | Control |
|---|---|
| Landing zone | Dedicated ZFS dataset mounted `exec=off`, `setuid=off`, `devices=off` |
| Download client | qBittorrent behind Gluetun VPN |
| VPN posture | Port forwarding off; seeding disabled |
| LAN egress | Restricted to four specific `/32` hosts |
| Scanner | Unprivileged `PrivateNetwork=yes` systemd sandbox running `file`, ClamAV, and `ffprobe` |
| Admission | `pull.py` one-way pull with size and read-back SHA-256 checks |
| Reject path | Move aside, drop the torrent entry, alert via ntfy |

## Key Engineering Decisions & Tradeoffs

- The download container never writes directly into library incoming
  folders. Only host-side `pull.py` moves approved files.
- `exec=off` / `setuid=off` / `devices=off` means a downloaded binary cannot
  be executed or gain privileges from the quarantine dataset.
- Scanning runs with `PrivateNetwork=yes` so the verdict process has no
  network of its own.
- `ffprobe` requires a real video stream and a minimum duration, which
  catches fake video lures that pass a naive extension check.
- Stability wait (unchanged size and mtime) avoids scanning a file that is
  still being written.
- Low-space guards pause downloads before quarantine fills the pool.

## Security & Operational Hardening

- Gluetun carries download traffic; LAN allow-list is four `/32` hosts
  (DNS VIP, reverse proxy, Sonarr, Radarr), not whole subnets.
- qBittorrent is configured for zero seeding: DHT/PEX/LSD/UPnP disabled,
  upload limited, filename blocklist enabled.
- Scanner rejects path traversal, symlinks, special files, external
  hardlinks, executables, scripts, archives, and disk images.
- Failed verification deletes the `.partial` copy and keeps the source.
- `ct197-netmon` watches blocked outbound probes from this container
  (see [element 10](10-intrusion-detection-and-lateral-movement.md)).
- Published scripts use placeholders. Tokens and live addresses stay out of
  the repo.

## Resume-Ready Highlights

- Isolated untrusted downloads on a ZFS dataset mounted `exec=off`,
  `setuid=off`, `devices=off`.
- Locked qBittorrent behind Gluetun with port forwarding off, seeding
  disabled, and LAN egress limited to four `/32` hosts.
- Ran `file`, ClamAV, and `ffprobe` as an unprivileged user in a
  `PrivateNetwork=yes` systemd sandbox.
- Admitted files to the media library only after a one-way pull with
  byte-size and read-back SHA-256 verification.

## Deep Dive & Navigation

- Homelab doc: [Layer 4 — Isolated download quarantine pipeline](https://github.com/zhilson11/homelab/blob/main/docs/06-quarantine-pipeline.md)
- Sanitized scripts: [quarantine-pipeline](https://github.com/zhilson11/homelab/tree/main/scripts/quarantine-pipeline)
- [Previous: Identity, PKI & Access](08-identity-pki-and-access-control.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: IDS & Lateral Movement](10-intrusion-detection-and-lateral-movement.md)
