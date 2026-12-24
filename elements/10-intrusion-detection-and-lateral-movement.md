# IDS, Security Log Pipeline & Lateral-Movement Monitoring

**Layer 4 · Security Operations**

## Overview / Function

Prevention is default-deny firewalls and isolation. Detection watches what
those controls block. CrowdSec runs in detection-and-alerting mode. Two
custom Python/systemd monitors cover the download container and the IoT
VLAN. Alerts go to ntfy. Router and auth-adjacent logs land in Loki so the
same events can be searched after the page.

## Architecture & Stack

| Control | Role |
|---|---|
| CrowdSec | Defensive IDS in detection-and-alerting mode |
| `ct197-netmon` | Watches blocked outbound probes from the download container; also checks client drift and VPN health |
| `iot-netmon` | Watches EdgeRouter IoT VLAN firewall drops for lateral probes and scan bursts |
| Loki + Alloy | Central store for EdgeRouter syslog and related logs |
| ntfy | Alert delivery, with cooldown to limit noise |
| systemd timers | Run the custom monitors on a short interval |

## Key Engineering Decisions & Tradeoffs

- CrowdSec is used for detection and alerting. The lab does not treat it as
  a substitute for default-deny policy.
- `ct197-netmon` tails the Proxmox firewall log with an inode/offset cursor
  so rotation does not drop or replay events. Multicast and broadcast noise
  is ignored.
- Probes that never leave the Gluetun network namespace are blocked by
  Gluetun itself and may not create a Proxmox log line. The monitor also
  checks VPN health and LAN allow-list drift for that reason.
- `iot-netmon` queries Loki rather than scraping the router live. It depends
  on IoT drop logging being enabled.
- Burst detection (many ports or many targets in a short window) raises
  higher-priority alerts than a single deny.
- Friendly names come from DHCP ACK lines, not from publishing device
  inventories.

## Security & Operational Hardening

- Download-container outbound drops toward internal ranges are logged on
  purpose so lateral probes are visible.
- IoT-to-IoT chatter is ignored unless it targets the router. Management
  port probes are tagged at higher priority.
- Monitors support dry-run / self-test modes in the published copies.
- Alert cooldowns prevent a single noisy host from flooding ntfy.
- Scripts read notification credentials from the environment. Tokens are
  never committed.

## Resume-Ready Highlights

- Ran CrowdSec in detection-and-alerting mode as a defensive IDS layer.
- Wrote `ct197-netmon` to watch blocked outbound probes from the download
  container and alert through ntfy.
- Wrote `iot-netmon` to watch EdgeRouter IoT VLAN firewall drops for lateral
  probes and scan bursts.
- Tied detection to the existing syslog → Alloy → Loki pipeline instead of
  a separate log island.

## Deep Dive & Navigation

- Homelab doc: [Layer 4 — Security and monitoring](https://github.com/zhilson11/homelab/blob/main/docs/05-security-and-monitoring.md)
- Sanitized monitors: [ct197-netmon](https://github.com/zhilson11/homelab/tree/main/scripts/ct197-netmon) · [iot-netmon](https://github.com/zhilson11/homelab/tree/main/scripts/iot-netmon)
- [Previous: Download Quarantine](09-isolated-download-quarantine-pipeline.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: ProxMon RF Monitoring](11-proxmon-wifi-ble-proximity-and-esp32.md)
