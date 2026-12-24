# Off-Site Resilience on $0/Month Always-Free Cloud

**Layer 6 · Off-Site Cloud**

## Overview / Function

Home hardware cannot observe its own outage from outside the house. Two
Oracle Cloud Always Free instances and one Google Cloud Always Free micro
instance provide off-site monitoring, external health checks, and
geographic redundancy. They join the lab over Tailscale. Recurring cloud
cost stays at $0/month by using only always-free shapes and billing
safeguards.

## Architecture & Stack

| Instance | Provider | Role |
|---|---|---|
| Oracle Always Free ×2 | Oracle Cloud AMD micro | Off-site monitoring and redundancy |
| Google Cloud Always Free ×1 | e2-micro | Off-site config vault, git mirror, dead-man alerting |
| Overlay | Tailscale mesh via home subnet routers | Admin SSH only over Tailscale |
| Pull path | Forced-command, read-only SSH export from the Proxmox host | Nightly config vault and git bundle |
| Alerts | ntfy, including dead-man checks | Notifications still work if home services are down |

## Key Engineering Decisions & Tradeoffs

- Always-free tiers are enough for observers, a config vault, and a git
  mirror. They are not a second production site for the media library.
- Tailscale avoids publishing SSH on the cloud instances. Oracle security
  lists allow no public SSH.
- The Google Cloud instance pulls with a restricted key that can only invoke
  a forced-command export. The export is read-only with respect to home
  state.
- Dead-man checks alert when expected heartbeats or pulls stop arriving.
- Billing alerts and budget safeguards keep the accounts from incurring
  charges if a resource is created outside the free shape.

## Security & Operational Hardening

- Administrative SSH to cloud instances is reachable only over Tailscale.
- Remaining public ingress is limited to what Tailscale needs for direct
  connections plus path-MTU ICMP.
- Off-site copies of configuration and git bundles reduce the chance that a
  home-only disk failure also loses the recovery notes.
- Public docs name providers, roles, and the Tailscale pattern. Account
  identifiers, public IPs, and keys stay unpublished.

## Resume-Ready Highlights

- Deployed two Oracle Cloud Always Free instances and one Google Cloud
  Always Free micro instance for off-site monitoring and health checks.
- Connected all three to the home lab over Tailscale with no public admin
  SSH.
- Ran a nightly forced-command, read-only pull of configuration and git
  bundles to the Google Cloud instance, with dead-man alerting.
- Kept off-site cloud at $0/month using always-free shapes and billing
  safeguards.

## Deep Dive & Navigation

- Homelab doc: [Layer 6 — Off-site always-free cloud](https://github.com/zhilson11/homelab/blob/main/docs/08-offsite-cloud.md)
- [Previous: Service-On-Demand](15-service-on-demand-and-lifecycle-automation.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: AI Enablement](17-ai-enablement-and-mcp-governance.md)
