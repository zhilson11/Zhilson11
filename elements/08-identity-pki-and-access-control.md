# Enterprise Identity, Internal PKI & PAM Broker

**Layer 3 · Identity & Access**

## Overview / Function

Internal services share one front door and one identity provider. Nginx
Proxy Manager terminates TLS with certificates from an internal step-ca.
Authentik provides SSO. Vaultwarden holds passwords and secrets. A custom
PAM broker gates privileged storage administration so TrueNAS access is
least-privilege and source-restricted.

## Architecture & Stack

| Component | Role |
|---|---|
| Nginx Proxy Manager | Reverse-proxy front door for internal services; TLS termination |
| Authentik | SSO / identity provider; OIDC or forward-auth through NPM |
| step-ca | Internal PKI; issues and renews certificates for internal TLS |
| Vaultwarden | Self-hosted password and secrets vault behind Authentik |
| PAM broker | Privileged access broker for sensitive systems such as TrueNAS |
| Placement | Unprivileged LXCs on the Servers VLAN (`10.x.20.0/24`) |

## Key Engineering Decisions & Tradeoffs

- Identity and proxy containers sit on Servers rather than Apps because they
  must reach backends on other networks. That exception is documented.
- Internal names use certificates from step-ca so internal TLS does not
  depend on a public domain or public ACME.
- Authentik in front of tools such as Vaultwarden, Loki, and network
  monitoring keeps local app passwords from becoming the only control.
- The PAM broker exists because hypervisor or NAS admin should not be a
  standing shared login from every workstation.
- There is no owned public domain. Private apps stay internal. A few
  intentional public endpoints use Tailscale Funnel with sign-ups disabled.

## Security & Operational Hardening

- NPM firewall rules limit which backends the proxy can reach.
- step-ca renewal keeps internal certificates from expiring unnoticed.
- Vaultwarden is reachable through SSO, not as an open password UI.
- PAM broker access is limited to the admin workstation path.
- These guests attach `zt-base` and only the peer flows they need.
- Paperless-ngx and similar private services are not published through
  Tailscale Funnel.

## Resume-Ready Highlights

- Deployed Authentik SSO with Nginx Proxy Manager as the internal TLS front
  door for lab services.
- Operated an internal step-ca PKI with automated renewal for internal
  certificates.
- Self-hosted Vaultwarden behind SSO for password and secrets storage.
- Built a PAM broker so privileged storage administration is least-privilege
  and limited to the admin path.

## Deep Dive & Navigation

- Homelab doc: [Layer 3 — Identity, proxy and PKI](https://github.com/zhilson11/homelab/blob/main/docs/04-identity-and-proxy.md)
- [Previous: Storage & Backup Resilience](07-storage-and-backup-resilience.md) · [Back to Profile](../README.md) · [Portfolio index](README.md) · [Next: Download Quarantine](09-isolated-download-quarantine-pipeline.md)
