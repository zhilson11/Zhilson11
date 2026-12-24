# Hi, I'm Zachary Hilson

Infrastructure, Systems & AI Enablement Engineer. I design and operate an
enterprise-grade zero-trust homelab and keep off-site resilience on
always-free cloud at **$0/month**.

The lab is documented here as individual resume-style pieces, from hardware
procurement through physical infrastructure, networking, virtualization,
storage, identity, security, observability, application services, off-site
cloud, and AI/automation. Each row links to a standalone sheet.

## Homelab portfolio

Lifecycle: **Hardware Procurement → Network & Zero-Trust → Virtualization & Storage → Identity & Access → Security Operations & RF Monitoring → Observability & Public Status → Application Services & Automation → Off-Site Cloud → AI Enablement**

### Hardware procurement

| Element | Core function | Stack | Engineering outcome |
|---|---|---|---|
| [Hardware Procurement, Sizing & Lifecycle](elements/01-hardware-procurement-and-lifecycle.md) | Size, buy, and retire the physical lab | Supermicro SYS-5019S-MR, TrueNAS, Synology DS220j, 2× Raspberry Pi 4, MikroTik / UniFi | Built a one-hypervisor lab with a dedicated 10 GbE storage path and a documented router replacement plan at $0/month recurring cost |
| [Physical IT Asset Inventory & Barcode CMDB](elements/02-asset-inventory-and-cmdb-homebox.md) | Track hardware from intake to location | Homebox v0.27.1, Debian 13 Incus, USB barcode scanner, ZFS snapshots | Stood up a self-hosted CMDB with barcode intake and daily snapshots so every device has a room-level record |

### Network & zero-trust

| Element | Core function | Stack | Engineering outcome |
|---|---|---|---|
| [10-VLAN Network Architecture & Edge Routing](elements/03-network-segmentation-and-vlans.md) | Segment, route, and observe the LAN | EdgeRouter X → MikroTik hEX S (2025), UniFi, 10 VLANs, SNMPv3, Loki | Split the home network into ten purpose VLANs with forced DNS, DHCP reservations, and a jumbo-frame storage bridge |
| [Zero-Trust Per-Guest Firewall & Tailscale Mesh](elements/04-zero-trust-firewall-and-remote-access.md) | Default-deny guests and remote admin | Proxmox firewall, `zt-base` / `zt-web`, Tailscale HA subnet routers | Closed inbound admin ports and limited each guest to named flows, including egress lockdown of RFC1918 and CGNAT destinations |
| [High-Availability DNS & Network Filtering](elements/05-dns-high-availability.md) | Keep filtering DNS available | AdGuard Home HA, keepalived VIP, `dns-pi` | Put primary and secondary resolvers behind one VIP and kept an off-hypervisor DNS path for Proxmox maintenance |

### Virtualization & storage

| Element | Core function | Stack | Engineering outcome |
|---|---|---|---|
| [Virtualization & Per-App Unprivileged LXC](elements/06-virtualization-and-container-platform.md) | Run one app per isolated guest | Proxmox VE 9.3.1, ~55 unprivileged LXCs, Incus on `incus-pi` | Migrated off k3s to per-app LXCs so firewalling, backups, and operations stay guest-scoped |
| [ZFS Storage, 3-2-1 Backups & Disaster Recovery](elements/07-storage-and-backup-resilience.md) | Store, snapshot, back up, and restore | ZFS `tank`, TrueNAS 10 GbE NFS, PBS, vzdump, Synology cold copy | Combined local ZFS, nightly guest backups, dual Pi copies, a scheduled cold target, and monthly restore drills |

### Identity & access

| Element | Core function | Stack | Engineering outcome |
|---|---|---|---|
| [Enterprise Identity, Internal PKI & PAM Broker](elements/08-identity-pki-and-access-control.md) | Authenticate users and issue internal TLS | Authentik, step-ca, Nginx Proxy Manager, Vaultwarden, PAM broker | Put SSO, internal certificates, a secrets vault, and least-privilege storage admin behind one reverse-proxy front door |

### Security operations & RF monitoring

| Element | Core function | Stack | Engineering outcome |
|---|---|---|---|
| [Isolated Download Quarantine & Verification](elements/09-isolated-download-quarantine-pipeline.md) | Treat downloads as untrusted until verified | ZFS `exec=off`, Gluetun, ClamAV, `ffprobe`, `pull.py` SHA-256 | Isolated untrusted media on a noexec dataset and admitted files to the library only after sandbox scan and read-back hash checks |
| [IDS, Security Logs & Lateral-Movement Monitoring](elements/10-intrusion-detection-and-lateral-movement.md) | Detect probes and alert | CrowdSec, `ct197-netmon`, `iot-netmon`, Loki, ntfy | Watched download-container egress drops and IoT VLAN firewall denies, then alerted on lateral probes and scan bursts |
| [Passive RF/Wi-Fi/BLE Proximity Radar & ESP32](elements/11-proxmon-wifi-ble-proximity-and-esp32.md) | Observe nearby radios without joining them | ProxMon, SQLite, UniFi APs, Raspberry Pi, ESP32-D0WD-V3 | Built a passive proximity monitor with Watchdog presence/linger detection and multi-sensor ESP32 firmware for lab RF work |

### Observability & public status

| Element | Core function | Stack | Engineering outcome |
|---|---|---|---|
| [Full-Stack Observability, NOC Kiosk & Public Status](elements/12-observability-kiosk-and-public-status.md) | Measure, log, page, and publish health | Grafana NOC kiosk, Prometheus, Loki + Alloy, LibreNMS, Uptime Kuma | Operated metrics, logs, SNMP, and uptime from one stack and published a sanitized public status page |

### Application services & automation

| Element | Core function | Stack | Engineering outcome |
|---|---|---|---|
| [Automated Media Delivery Stack](elements/13-media-delivery-and-automation-stack.md) | Request-to-playback media pipeline | Jellyseerr, Sonarr, Radarr, Prowlarr, Jellyfin, isolated LXCs | Ran the media stack as separate guests and kept untrusted downloads behind the quarantine pipeline |
| [Self-Hosted Productivity, Docs, Dev & Utilities](elements/14-self-hosted-core-applications.md) | Daily apps and controlled household controls | Immich, Paperless-ngx, Syncthing, Forgejo, Homepage, Kids VLAN kill-switch | Replaced hosted tools with self-hosted services and retired unused platforms without data loss |
| [Service-On-Demand Wake-on-Visit & Ops Automation](elements/15-service-on-demand-and-lifecycle-automation.md) | Wake heavy apps only when used | SOD waker on `incus-pi`, scoped Proxmox API, 48-hour idle stop | Kept intermittent services off until a URL visit, with a live wake screen and automatic idle shutdown |

### Off-site cloud

| Element | Core function | Stack | Engineering outcome |
|---|---|---|---|
| [Off-Site Resilience on Always-Free Cloud](elements/16-offsite-always-free-cloud.md) | Watch the lab from outside the house | 2× Oracle Always Free, 1× Google Cloud Always Free, Tailscale | Added geographic monitoring and dead-man checks on always-free instances with no recurring cloud bill |

### AI enablement

| Element | Core function | Stack | Engineering outcome |
|---|---|---|---|
| [AI Enablement, Governed MCP & Ops Tooling](elements/17-ai-enablement-and-mcp-governance.md) | Connect assistants to systems under policy | MCP, Python, systemd, enterprise AI rollout practices | Integrated AI assistants with IT and business systems through governed MCP connections and documented safe-use practices |

Full index: [`elements/`](elements/)

## Featured

- [**homelab**](https://github.com/zhilson11/homelab): the lab documented
  layer by layer, from hardware through networking, virtualization, identity,
  security, and services, with sanitized automation and infrastructure-as-code.
- [**Live status page**](https://zhilson11.github.io/Status/): a public,
  sanitized view of service health.

## Toolbox

`Proxmox VE` · `LXC` · `Incus` · `ZFS` · `TrueNAS` · `EdgeRouter / MikroTik / UniFi` ·
`Tailscale` · `AdGuard Home` · `Authentik` · `step-ca` · `CrowdSec` ·
`Nginx Proxy Manager` · `Grafana` · `Prometheus` · `Loki` · `Homebox` ·
`Python` · `Bash` · `systemd` · `MCP`

---

*Everything I publish is sanitized: no real internal addresses, credentials, or personal details.*
