# Hi, I'm Zachary Hilson

I build and run infrastructure the way a small enterprise would: segmented
networks, default-deny firewalls, layered security, full observability, and
automation that keeps it all boring. Most of it runs on a single Proxmox host
at home, with redundancy in always-free cloud tiers.

## What I work on

### Systems and homelab engineering
- **Zero-trust Proxmox and VLAN architecture.** Ten VLANs behind an EdgeRouter,
  and per-guest Proxmox firewalls that drop by default. Shared `zt-*` security
  groups give each container only the flows it needs, and egress tiers keep a
  compromised container from reaching other internal hosts.
- **Isolated download quarantine pipeline.** Untrusted downloads land on a
  locked-down ZFS dataset and are scanned inside a network-less systemd sandbox.
  They move to the media library only after size and read-back SHA-256 checks.
- **Intrusion detection and lateral-movement monitoring.** CrowdSec in
  detection-and-alerting mode plus small Python and systemd monitors watch
  firewall drops and auth logs across the network, then alert through ntfy.
- **Full observability.** Grafana (including a NOC kiosk), Prometheus,
  Loki with Alloy, LibreNMS over SNMPv3, and Uptime Kuma, plus a sanitized
  public status page.
- **Identity and access.** Authentik SSO, an internal step-ca PKI, a PAM broker
  for privileged storage access, and Tailscale with HA subnet routers, so no
  admin ports are opened inbound.
- **Resilience on a $0/month budget.** Nightly backups, Proxmox Backup Server,
  ZFS snapshots, restore drills, and always-free Oracle Cloud and Google Cloud
  micro instances for off-site monitoring.

### AI enablement and automation
- **MCP integrations** that connect AI assistants to IT and business systems in
  a governed way.
- **Governed enterprise AI workflows:** rolling out managed AI tooling, writing
  usage guidance, and training teams to use it safely.
- **Python and systemd ops tooling** for scanning, verified file movement,
  monitoring, and alerting.

## Featured

- [**homelab**](https://github.com/zhilson11/homelab): my home lab documented
  layer by layer, from hardware through networking, virtualization, identity,
  security, and services, with sanitized automation and infrastructure-as-code.
- [**Live status page**](https://zhilson11.github.io/Status/): a public,
  sanitized view of service health.

## Toolbox

`Proxmox VE` · `LXC` · `ZFS` · `TrueNAS` · `EdgeRouter / UniFi` ·
`Tailscale` · `Authentik` · `CrowdSec` · `Nginx Proxy Manager` · `Grafana` ·
`Prometheus` · `Loki` · `Python` · `Bash` · `systemd` · `MCP`

---

*Everything I publish is sanitized: no real internal addresses, credentials, or personal details.*
