# AI Enablement, Governed MCP Integrations & Ops Tooling

**Layer 7 · AI Enablement**

## Overview / Function

AI assistants are useful when they can reach the systems operators already
use, and risky when that reach is unbounded. This element covers governed
Model Context Protocol (MCP) integrations that connect assistants to IT and
business systems, the custom Python and systemd tooling that already runs
the lab, and the rollout practices used when introducing managed AI tooling
to a team.

## Architecture & Stack

| Piece | Role |
|---|---|
| MCP integrations | Connect AI assistants to IT and business systems under policy |
| Governance | Scoped tools, documented allowed use, no standing secret sprawl in prompts |
| Ops tooling | Custom Python and systemd jobs for scanning, verified file movement, monitoring, and alerting |
| Local AI guests | Ollama and Open-WebUI run as SOD containers when needed (see [element 15](15-service-on-demand-and-lifecycle-automation.md)) |
| Enablement | Usage guidance and training so teams can use managed AI tooling safely |

## Key Engineering Decisions & Tradeoffs

- MCP is treated as an integration boundary, not a shortcut around existing
  access control. Assistants get the tools a workflow needs.
- Lab automation stays in Python and systemd because those jobs must run
  whether or not an assistant is in the loop. Quarantine scan/pull and the
  netmon timers are examples.
- Local model runtimes are SOD guests. They wake on visit and stop when
  idle, which fits a 32 GiB host.
- Enterprise rollout work is procedural: managed tooling, written guidance,
  and training. It is separate from the home-lab GPU story.

## Security & Operational Hardening

- MCP connections follow least privilege. Credentials stay in the host or
  secret store, not in published docs or chat transcripts.
- Assistants do not replace Authentik, the PAM broker, or guest firewalls.
- Ops scripts that notify via ntfy read tokens from the environment.
- Public repositories stay sanitized: no keys, no internal addresses, no
  personal data in prompts or examples.

## Resume-Ready Highlights

- Integrated AI assistants with IT and business systems through governed
  MCP connections.
- Kept operational automation in custom Python and systemd tooling for
  scanning, verified file movement, monitoring, and alerting.
- Ran local LLM services as Service-On-Demand guests so model hosting does
  not consume the hypervisor full time.
- Supported enterprise AI rollout: managed tooling, written usage guidance,
  and training for safe day-to-day use.

## Deep Dive & Navigation

- Homelab automation: [Custom scripts](https://github.com/zhilson11/homelab/blob/main/scripts/README.md)
- Homelab overview: [Layered infrastructure portfolio](https://github.com/zhilson11/homelab/blob/main/README.md)
- [Previous: Off-Site Cloud](16-offsite-always-free-cloud.md) · [Back to Profile](../README.md) · [Portfolio index](README.md)
