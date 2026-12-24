# Passive RF/Wi-Fi/BLE Proximity Radar & Embedded ESP32 Sensors

**Layer 4 · Security Operations & RF Monitoring**

## Overview / Function

ProxMon is a custom passive Wi-Fi/BLE proximity monitor written in Python
with SQLite storage. It observes nearby radios without joining client
networks. Watchdog mode covers Who's Home presence and Unknown Lingerer
detection, filtering thousands of transient random-MAC devices. Sensors
include UniFi APs, a Raspberry Pi, and custom dual-mode ESP32-D0WD-V3
firmware.

## Architecture & Stack

| Piece | Role |
|---|---|
| ProxMon | Pure-Python + SQLite passive Wi-Fi/BLE proximity monitor |
| Watchdog | Who's Home presence and Unknown Lingerer detection |
| UniFi APs | Infrastructure RF vantage points |
| Raspberry Pi | Additional sensor / collector host |
| ESP32-D0WD-V3 | Custom dual-mode firmware: ProxMon sensor mode and portable Lab UI mode |
| Lab UI tools | Foxhunt, BLE classifier, channel utilization chart, Evil-Twin detector, watchlist tripwire |
| Export / survey | PCAP/JSON/CSV export, RF fingerprinting, room pinning, corner calibration |

## Key Engineering Decisions & Tradeoffs

- Passive monitoring fits a home lab better than active probing of neighbor
  networks. The collector records what it hears.
- Random-MAC churn would drown presence logic. Watchdog filters transient
  devices so linger and occupancy signals stay usable.
- Multi-sensor fusion across APs, Pi, and ESP32 beats a single USB dongle
  for room-level confidence.
- Dual-mode ESP32 firmware keeps a fixed sensor image and a portable lab
  toolkit on the same hardware class.
- Room pinning and corner calibration are survey steps, not automatic
  claims of indoor positioning accuracy.

## Security & Operational Hardening

- Evil-Twin detection and watchlist tripwires are defensive observations of
  the local RF environment.
- Exports (PCAP/JSON/CSV) stay operator-controlled. Public write-ups omit
  MAC addresses, SSIDs tied to the household, and device nicknames.
- ProxMon data is local SQLite, not a cloud telemetry product.
- Sensors follow the same sanitization rules as the rest of the published
  lab: no real identifiers.

## Resume-Ready Highlights

- Built ProxMon, a pure-Python + SQLite passive Wi-Fi/BLE proximity monitor
  with Watchdog presence and Unknown Lingerer detection.
- Filtered thousands of transient random-MAC devices so occupancy logic
  stays usable.
- Fused observations from UniFi APs, Raspberry Pi, and custom ESP32-D0WD-V3
  sensors.
- Wrote dual-mode ESP32 firmware covering fixed sensor duty and a portable
  Lab UI (Foxhunt, BLE classifier, channel utilization, Evil-Twin detector,
  watchlist tripwire, export, fingerprinting, room pinning, calibration).

## Deep Dive & Navigation

- Related security monitoring: [IDS, Security Logs & Lateral-Movement Monitoring](10-intrusion-detection-and-lateral-movement.md)
- Homelab security context: [Layer 4 — Security and monitoring](https://github.com/zhilson11/homelab/blob/main/docs/05-security-and-monitoring.md)
- [Previous: IDS & Lateral Movement](10-intrusion-detection-and-lateral-movement.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: Observability & Status](12-observability-kiosk-and-public-status.md)
