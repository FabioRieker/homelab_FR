<p align="center"><img src="docs/img/banner.svg" alt="Homelab: a private cloud at home, built and run as code" width="100%"></p>

<p align="center">
  <a href="https://github.com/FabioRieker/homelab_FR/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/FabioRieker/homelab_FR/actions/workflows/ci.yml/badge.svg?branch=develop"></a>
  <a href="https://github.com/FabioRieker/homelab_FR/actions/workflows/codeql.yml"><img alt="CodeQL" src="https://github.com/FabioRieker/homelab_FR/actions/workflows/codeql.yml/badge.svg?branch=develop"></a>
  <img alt="Conventional Commits" src="https://img.shields.io/badge/Conventional_Commits-1.0.0-4fd1b3">
  <img alt="MIT license" src="https://img.shields.io/badge/license-MIT-6db3ff">
</p>

<p align="center">
  <img alt="Proxmox" src="https://img.shields.io/badge/Proxmox-E57000?logo=proxmox&logoColor=white">
  <img alt="OPNsense" src="https://img.shields.io/badge/OPNsense-D94F00?logo=opnsense&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
  <img alt="Traefik" src="https://img.shields.io/badge/Traefik-24A1C1?logo=traefikproxy&logoColor=white">
  <img alt="Authentik" src="https://img.shields.io/badge/Authentik-FD4B2D?logo=authentik&logoColor=white">
  <img alt="Tailscale" src="https://img.shields.io/badge/Tailscale-242424?logo=tailscale&logoColor=white">
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white">
  <img alt="Ansible" src="https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB">
</p>

This is where I practise platform engineering on real infrastructure: Kubernetes, Terraform, Ansible, CI/CD and network security.

One server at home runs my own firewall, VPN, single sign-on, password manager, DNS, media library and monitoring. Next comes a K3s cluster, and the dashboard below will be the first application deployed on it.

<a href="dashboard/README.md"><img src="docs/img/dashboard-services.png" alt="Dashboard with every service drawn as a metro map" width="100%"></a>

<p align="center"><em>The <a href="dashboard/README.md">dashboard</a>, a custom Ionic React app, showing the live state of the server.</em></p>

## Skills

| Area | Tools | Where | Status |
|---|---|---|---|
| Infrastructure as code | Terraform, Proxmox API | [`terraform/`](terraform/README.md) | Code ready |
| CI/CD | GitHub Actions, Trivy, CodeQL | [`.github/`](.github/workflows/ci.yml) | Running |
| Containers | Docker, Traefik | [`services/`](services/README.md) | Running |
| Networking and security | OPNsense, VLANs, Authentik, CrowdSec | [Network](docs/network.md) | Running |
| Observability | Beszel, Uptime Kuma, ntfy | [Operations](docs/operations.md) | Running |
| Configuration management | Ansible, Semaphore | [Operations](docs/operations.md) | Running for Docker, K3s next |
| Kubernetes | K3s, Helm | | Next |
| GitOps | Argo CD | | Planned |

## Architecture

```mermaid
flowchart LR
  user([Laptop and phone]) -->|VPN| entry[Entry point]
  subgraph server[Proxmox VE]
    entry --> fw{{Firewall<br>denies by default}}
    fw --> proxy[Reverse proxy<br>and single sign-on]
    proxy --> apps[Services<br>Docker]
    proxy --> k8s[Applications<br>Kubernetes, in progress]
    code[Automation<br>Terraform and Ansible] -.->|builds| apps & k8s
  end
  apps -.->|metrics and alerts| mon[Monitoring]
```

The diagram is a simplified reference: it explains the design, not the exact layout of my network. Each purpose has its own VLAN, closed by default. Read more about the [network](docs/network.md) and the [design decisions](docs/architecture.md).

## Highlights

| | |
|---|---|
| **[Network](docs/network.md)** | Virtual OPNsense firewall, one VLAN per purpose and remote access without opening router ports |
| **[Security](SECURITY.md)** | Single sign-on with 2FA, attack detection, least-privilege tokens |
| **[Services](services/README.md)** | Ten Docker stacks behind one reverse proxy with automatic HTTPS |
| **[Dashboard](dashboard/README.md)** | Custom web app for phone and desktop, with live status, temperatures and backups |
| **[Operations](docs/operations.md)** | Metrics, availability checks, phone alerts, daily backups and one-click maintenance |
| **[Kubernetes](terraform/README.md)** | K3s cluster on machines created with Terraform, in progress |

## Pipeline

Every change goes through a pull request and these checks:

| Check | Tool |
|---|---|
| Branch names and commit messages | Conventional Commits |
| Formatting, validation, linting | Terraform, TFLint, ShellCheck, actionlint |
| Leaked secrets, full history | gitleaks |
| Vulnerabilities and insecure configuration | Trivy, CodeQL |
| Dashboard image | Build, scan and smoke test |

Releases publish the dashboard image with its SBOM and provenance. GitHub has no access to the server: changes are applied from inside the network. The Git workflow is in [CONTRIBUTING](CONTRIBUTING.md).

## Roadmap

- [x] Segmented network, VPN and firewall
- [x] Single sign-on, core services and custom dashboard
- [x] Monitoring, alerts and daily backups
- [ ] Three virtual machines with Terraform ([lesson 1](docs/lessons/01-terraform.md))
- [ ] K3s cluster with Ansible
- [ ] Dashboard on Kubernetes: Deployment, Service, Ingress, Secrets and probes
- [ ] Helm chart and GitOps with Argo CD
- [ ] Network policies and RBAC
- [ ] Prometheus and Grafana
- [ ] Failure drills: lose a node, roll back a release, restore from backup
