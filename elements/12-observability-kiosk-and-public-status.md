# Full-Stack Observability, NOC Kiosk & Public Status Page

**Layer 4 · Observability & Public Status**

## Overview / Function

The lab is operated from metrics, logs, SNMP, and uptime checks rather than
from SSH archaeology. Grafana includes a dedicated NOC kiosk view.
Prometheus scrapes host and custom probe metrics. Loki with Alloy holds
central logs. LibreNMS polls network gear over SNMPv3. Uptime Kuma plus an
off-host Pi watchdog cover service health, with a public ntfy fallback if
in-house alerting is down. A sanitized public status page is published on
GitHub Pages.

## Architecture & Stack

| Component | Role |
|---|---|
| Grafana | Dashboards and NOC kiosk for an always-on display |
| Prometheus | Metrics, including custom closet network and Wi-Fi probe exporters |
| Loki + Alloy | Central logs: router syslog, proxy logs, AdGuard queries, system logs |
| LibreNMS | SNMPv3 monitoring of network devices and hosts |
| Uptime Kuma | Service uptime checks |
| Off-host watchdog | Incus Pi Kuma watchdog; public ntfy fallback if home ntfy is down |
| ntfy | Infra alerts plus a quiet critical-only phone topic |
| Public status | [https://zhilson11.github.io/Status/](https://zhilson11.github.io/Status/) |

## Key Engineering Decisions & Tradeoffs

- One observability stack is enough for a single-site lab. Extra products
  would add maintenance without adding a second failure domain.
- Custom probe exporters exist because closet network and Wi-Fi quality are
  operational signals, not just host CPU graphs.
- The NOC kiosk is a dedicated view, not a rotated copy of every dashboard.
- The public status page is a one-way hourly push of sanitized, generic
  service names. It has no connection back into the home network.
- Off-host Kuma on the Pi covers the case where Proxmox, and therefore
  in-house Kuma, is down.

## Security & Operational Hardening

- LibreNMS uses SNMPv3, not community strings.
- Grafana and related UIs sit behind the reverse proxy and SSO where
  configured.
- Status page content is sanitized: generic names, no internal addresses.
- Alerting has a public ntfy fallback so a home ntfy outage does not silence
  the watchdog.
- Backup freshness, WAN counters, and thin-pool usage are exported as
  metrics so capacity and backup failures are visible.

## Resume-Ready Highlights

- Operated Grafana with a dedicated NOC kiosk, Prometheus metrics, and
  custom closet network and Wi-Fi probe exporters.
- Centralized logs with Loki and Alloy, including EdgeRouter syslog and
  AdGuard query logs.
- Monitored network devices with LibreNMS over SNMPv3 and tracked service
  uptime with Uptime Kuma plus an off-host Pi watchdog.
- Published an automated, sanitized public status page at
  [zhilson11.github.io/Status](https://zhilson11.github.io/Status/).

## Deep Dive & Navigation

- Homelab doc: [Layer 4 — Security and monitoring](https://github.com/zhilson11/homelab/blob/main/docs/05-security-and-monitoring.md)
- Live status: [https://zhilson11.github.io/Status/](https://zhilson11.github.io/Status/)
- [Previous: ProxMon RF Monitoring](11-proxmon-wifi-ble-proximity-and-esp32.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: Media Delivery Stack](13-media-delivery-and-automation-stack.md)
