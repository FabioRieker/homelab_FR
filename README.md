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

<p align="center">
  <a href="dashboard/README.md"><img src="docs/img/buttons/dashboard.png" alt="Dashboard: the whole server on one screen" width="49%"></a>
  <a href="services/README.md"><img src="docs/img/buttons/services.png" alt="Services: ten Docker stacks, one front door" width="49%"></a>
  <a href="docs/network.md"><img src="docs/img/buttons/network.png" alt="Network: virtual firewall, VPN, no open ports" width="49%"></a>
  <a href="docs/operations.md"><img src="docs/img/buttons/operations.png" alt="Operations: alerts, backups and maintenance" width="49%"></a>
  <a href="SECURITY.md"><img src="docs/img/buttons/security.png" alt="Security: what protects each layer" width="49%"></a>
  <a href="terraform/README.md"><img src="docs/img/buttons/kubernetes.png" alt="Kubernetes: three machines, ready to create" width="49%"></a>
</p>

## Worth a look

Short on time? These five files show how I work.

| File | Why |
|---|---|
| [`terraform-token.sh`](proxmox/terraform-token.sh) | A token that can only touch its own machines, on one network |
| [`homelab.yaml`](services/authentik/blueprints/homelab.yaml) | Single sign-on written as code instead of clicked by hand |
| [`traefik/compose.yaml`](services/traefik/compose.yaml) | One network per stack and read-only access to Docker |
| [`server.mjs`](dashboard/server.mjs) | An API over seven systems with no dependencies |
| [`ci.yml`](.github/workflows/ci.yml) | Every change is linted, scanned for secrets and tested |

## Structure

<pre>
homelab
├── <a href="dashboard/README.md">dashboard</a>          web app to see and control the server
│   ├── <a href="dashboard/server.mjs">server.mjs</a>     API, one file with no dependencies
│   └── <a href="dashboard/web">web</a>            React front end
├── <a href="docs/README.md">docs</a>               how it is built, and why
│   ├── <a href="docs/architecture.md">architecture</a>   hardware and design decisions
│   ├── <a href="docs/network.md">network</a>        firewall, VPN and DNS
│   └── <a href="docs/operations.md">operations</a>     monitoring, backups and maintenance
├── <a href="proxmox/README.md">proxmox</a>            template and token that Terraform needs
├── <a href="services/README.md">services</a>           one Docker Compose stack per folder
├── <a href="terraform/README.md">terraform</a>          virtual machines for Kubernetes
├── <a href="scripts">scripts</a>            checks shared by the hooks and the pipeline
└── <a href=".github/workflows">.github</a>            pipeline, security scans and releases
</pre>

How I work with Git is in [CONTRIBUTING](CONTRIBUTING.md).

## Roadmap

- [x] Segmented network, VPN and firewall
- [x] Single sign-on, core services and custom dashboard
- [x] Monitoring, alerts and daily backups
- [x] Automatic checks on every change
- [ ] **Next:** three virtual machines with Terraform
- [ ] K3s cluster configured with Ansible
- [ ] Dashboard on Kubernetes, then Helm and GitOps with Argo CD
- [ ] Network policies, RBAC, Prometheus and Grafana
- [ ] Failure drills: lose a node, roll back a release, restore from backup
