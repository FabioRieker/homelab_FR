<p align="center"><img src="../docs/img/sections/dashboard.png" alt="Dashboard: the whole server on one screen" width="100%"></p>

An installable web app for phone and computer. It answers one question at a glance: is everything all right?

<img src="../docs/img/dashboard-overview.png" alt="Overview page with CPU, memory, disk, temperatures and backups" width="100%">

<p>
  <img src="../docs/img/dashboard-services.png" alt="Services page drawn as a metro map" width="72%">
  <img src="../docs/img/dashboard-mobile.png" alt="Overview page on a phone" width="24%">
</p>

Services are drawn as a metro map. Each group is a line and each service a stop, with a light that turns red when it goes down.

## How it works

```mermaid
flowchart LR
  app[Ionic React app] --> api[Node API]
  api --> proxmox[Proxmox<br>usage, backups, disk health, updates, machines]
  api --> beszel[Beszel<br>temperatures]
  api --> adguard[AdGuard and CrowdSec<br>security stats]
  api --> kuma[Uptime Kuma<br>availability]
  api --> jellyfin[Jellyfin<br>library]
  api --> weather[Open-Meteo<br>weather]
```

- **Front end:** React 19, Ionic 9 and Vite.
- **API:** one Node file with no dependencies.

## Security

- Credentials stay on the server and are read-only. The browser never sees them.
- The API only answers to the reverse proxy, which requires single sign-on.
- Powering the server off uses a separate token that can do nothing else.
- The container has a read-only file system, no capabilities and no root user.

## Run it

Start the [Beszel](../services/beszel/compose.yaml), [AdGuard](../services/adguard/compose.yaml) and [CrowdSec](../services/crowdsec/compose.yaml) stacks first: the dashboard joins their networks to read stats. Then:

```bash
cp .env.example .env                   # addresses and tokens
mkdir -p certs data                    # put your Proxmox CA in certs/pve-ca.crt
sudo chown 1000 data
docker compose up -d --build
```

Edit the list of services in [`web/src/data.js`](web/src/data.js).

---

<p align="center"><a href="../README.md">Back to the start</a> &nbsp;|&nbsp; Next: <a href="../services/README.md">Services</a></p>
