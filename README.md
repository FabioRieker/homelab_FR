<p align="center"><img src="docs/img/banner.png" alt="Homelab: a private cloud at home, built and run as code" width="100%"></p>

<p align="center">
  <a href="https://github.com/FabioRieker/homelab_FR/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/FabioRieker/homelab_FR/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://github.com/FabioRieker/homelab_FR/actions/workflows/codeql.yml"><img alt="CodeQL" src="https://github.com/FabioRieker/homelab_FR/actions/workflows/codeql.yml/badge.svg?branch=main"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-6db3ff"></a>
</p>

I run my own cloud on one server at home. It has a firewall, VPN, single sign-on, password manager, DNS, media library and monitoring. It is where I practise platform engineering on something real that has to keep working.

<a href="dashboard/README.md"><img src="docs/img/dashboard-services.png" alt="Dashboard with every service drawn as a metro map" width="100%"></a>

The [dashboard](dashboard/README.md) is a web app I built to see the whole server from a phone or a computer. Each service is a stop on a metro map, and its light turns red when it goes down.

## How it works

<img src="docs/img/how-it-works.png" width="100%" alt="Three routes drawn as metro lines. Opening an app: phone, VPN, firewall, Traefik, Authentik, server. Getting an alert: server, monitoring, ntfy, phone. Making a change: commit, checks, review, merge, apply from inside home, server.">

- **No open router ports.** I reach the apps through a VPN, and the dashboards also ask for a password and a second factor. Only the alert service is reachable from outside, through a tunnel and with a login.
- **GitHub cannot touch the server.** It checks every change, and I apply it from inside my network.
- **Problems reach my phone.** Failed checks, high usage and suspicious logins all arrive in the same place.

The map explains the idea. The real addresses and network layout are private.

## Explore

| | What you will find | Built with |
|---|---|---|
| **[Dashboard](dashboard/README.md)** | Live status, temperatures, backups and one-tap shutdown | React, Ionic, Node |
| **[Services](services/README.md)** | Ten stacks behind one reverse proxy with automatic HTTPS | Docker, Traefik, Authentik |
| **[Network](docs/network.md)** | Virtual firewall, separate networks and remote access | OPNsense, Tailscale, AdGuard |
| **[Operations](docs/operations.md)** | Monitoring, alerts, daily backups and maintenance | Beszel, Uptime Kuma, Ansible |
| **[Kubernetes](terraform/README.md)** | Three virtual machines for a K3s cluster, code ready | Terraform, Proxmox |
| **[Security](SECURITY.md)** | What protects each layer | CrowdSec, gitleaks, Trivy, CodeQL |

The reasons behind the main choices are in [design decisions](docs/architecture.md), and the way I work with Git is in [CONTRIBUTING](CONTRIBUTING.md).

## Roadmap

- [x] Segmented network, VPN and firewall
- [x] Single sign-on, core services and custom dashboard
- [x] Monitoring, alerts and daily backups
- [x] Automatic checks on every change
- [ ] **Next:** three virtual machines with Terraform ([lesson 1](docs/lessons/01-terraform.md))
- [ ] K3s cluster configured with Ansible
- [ ] Dashboard on Kubernetes, then Helm and GitOps with Argo CD
- [ ] Network policies, RBAC, Prometheus and Grafana
- [ ] Failure drills: lose a node, roll back a release, restore from backup
