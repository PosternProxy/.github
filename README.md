<div align="center">

# PosternProxy

### Self-hosted reverse proxy manager built on Caddy — with native multi-server control.

[![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Commercial License](https://img.shields.io/badge/Commercial-Available-success.svg)](mailto:licensing@posternproxy.com)
[![Status: Beta](https://img.shields.io/badge/Status-Beta-orange.svg)](#)
[![Built on Caddy](https://img.shields.io/badge/Built%20on-Caddy-1f88c0.svg)](https://caddyserver.com/)
[![Go](https://img.shields.io/badge/Go-00ADD8.svg?logo=go&logoColor=white)](https://go.dev/)
[![Vue 3](https://img.shields.io/badge/Vue-3-42b883.svg?logo=vue.js&logoColor=white)](https://vuejs.org/)

</div>

---

## What is PosternProxy?

**PosternProxy** is a reverse proxy manager for people who outgrew managing one box.
A single static Go controller with an embedded Vue 3 UI drives [Caddy](https://caddyserver.com/)
for all traffic — HTTP proxying, TLS, load balancing, rate limiting, and raw L4
TCP/UDP streams. Remote nodes run a lightweight agent that dials **outbound only**,
so you manage an entire fleet from one UI without opening an inbound agent port.

```
Browser → PosternProxy Controller → REST API → SQLite
                                        │
                                   WebSocket Hub
                              ┌──────────┴──────────┐
                           Agent (A)             Agent (B)
                              │                     │
                            Caddy                 Caddy
```

## Core capabilities

| Area | What you get |
|---|---|
| **HTTP proxying** | Domains, upstreams, load-balancing policies, active/passive health checks |
| **HTTPS** | Caddy-managed certificates and custom uploads |
| **Traffic forwarding** | Caddy L4 TCP/UDP forwarding with SNI passthrough — databases, SSH, game servers, MQTT |
| **Multi-server** | Outbound agents with persisted desired/applied config state, driven from one controller |
| **Provisioning** | SSH-based server setup from the UI |
| **Access control** | Per-host IP rules and rate limits |
| **Config history** | Proxy-host rollback with change history |
| **Audit logging** | Recorded management events with before/after snapshots |
| **Automation** | Scoped API tokens with role and CSRF enforcement |
| **Nginx import** | Preview-and-confirm import of existing configs |

## How it's built

- **Single static Go binary** controller with an embedded Vue 3 + TypeScript + Tailwind frontend
- **`posternproxy-agent`** — a minimal remote binary that maintains one outbound WebSocket connection
- **Caddy** (with the `l4` and `ratelimit` plugins) handles all proxying, TLS, and streams
- Full build bundles ship the controller, agent, custom Caddy, and checksums

> ⚠️ **Beta.** PosternProxy is under active development. Review the beta limitations in the
> documentation before relying on it for production.

## Licensing

PosternProxy is **dual-licensed**.

- **Open edition — [AGPLv3](https://www.gnu.org/licenses/agpl-3.0):** free to use, modify, and self-host.
  If you modify it and offer it over a network, you must share your source under the same terms.
- **Commercial license:** for proprietary/closed-source use, hosted or SaaS offerings,
  MSP/fleet management, and OEM embedding — without AGPL copyleft obligations.

Commercial licenses are available exclusively from **Cyclone Software Solutions, LLC**,
the copyright holder. Contact **[licensing@posternproxy.com](mailto:licensing@posternproxy.com)** for pricing and terms.

Contributions require signing a **Contributor License Agreement (CLA)** so they can be
included in both editions.

---

<div align="center">

**[Documentation](https://posternproxy.com)** · **[Commercial Licensing](mailto:licensing@posternproxy.com)** · **[Security Policy](#)**

<sub>© 2026 Cyclone Software Solutions, LLC. "PosternProxy" and associated logos are trademarks of Cyclone Software Solutions, LLC.</sub>

</div>
