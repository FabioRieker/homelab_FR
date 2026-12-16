<p align="center"><img src="../docs/img/sections/services.png" alt="Services: ten stacks behind one front door" width="100%"></p>

Each folder is one Docker Compose stack. They all run in the same virtual machine, on their own VLAN.

## The stacks

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Stack | What it does |
|:---:|---|---|
| <img src="../docs/img/icons/traefik.png" width="40" alt=""> | **[Traefik](traefik/compose.yaml)** | Reverse proxy and certificates |
| <img src="../docs/img/icons/authentik.png" width="40" alt=""> | **[Authentik](authentik/compose.yaml)** | Single sign-on, defined [as code](authentik/blueprints/homelab.yaml) |
| <img src="../docs/img/icons/vaultwarden.png" width="40" alt=""> | **[Vaultwarden](vaultwarden/compose.yaml)** | Password manager |
| <img src="../docs/img/icons/adguard.png" width="40" alt=""> | **[AdGuard Home](adguard/compose.yaml)** | Internal DNS |
| <img src="../docs/img/icons/crowdsec.png" width="40" alt=""> | **[CrowdSec](crowdsec/compose.yaml)** | Attack detection |
| <img src="../docs/img/icons/beszel.png" width="40" alt=""> | **[Beszel](beszel/compose.yaml)** | Metrics and history |
| <img src="../docs/img/icons/uptime-kuma.png" width="40" alt=""> | **[Uptime Kuma](uptime-kuma/compose.yaml)** | Availability checks |
| <img src="../docs/img/icons/ntfy.png" width="40" alt=""> | **[ntfy](ntfy/compose.yaml)** | Push notifications |
| <img src="../docs/img/icons/dockge.png" width="40" alt=""> | **[Dockge](dockge/compose.yaml)** | Container management |
| <img src="../docs/img/icons/semaphore.png" width="40" alt=""> | **[Semaphore](semaphore/compose.yaml)** | Ansible from a web page |

## The way in

Every request passes through the same two doors, and both leave a record.

```mermaid
flowchart TB
  user([VPN or management network]) --> traefik[Traefik<br>HTTPS, headers, rate limit]
  traefik -->|1. who are you?| authentik[Authentik<br>password and 2FA]
  traefik -->|2. allowed| apps[Dashboards and tools]
  traefik -.->|access log| crowdsec[CrowdSec]
  authentik -.->|login log| crowdsec
  crowdsec -->|alert| ntfy[ntfy] --> phone([Phone])
```

## Rules every stack follows

- **Separate networks.** Each stack has its own, and the monitoring tools share one. Traefik connects them to users.
- **Pinned version.** Nothing updates by surprise.
- **Few privileges.** `no-new-privileges` by default, and no direct Docker socket unless the tool manages containers.
- **No secrets in the file.** They live in an ignored `.env`.

These files come from the running server, with example domains, addresses and DNS provider.

---

<p align="center"><a href="../README.md">Back to the start</a> &nbsp;|&nbsp; Next: <a href="../docs/network.md">Network</a></p>
