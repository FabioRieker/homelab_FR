<p align="center"><img src="../docs/img/sections/architecture.png" alt="Architecture: one server, and the reasons behind it" width="100%"></p>

## Hardware and base

| Component | Details |
|---|---|
| CPU and memory | AMD Ryzen 7 5800X, 32 GB |
| GPU | NVIDIA RTX 3070, used by Jellyfin for transcoding |
| Storage | 2 TB NVMe for machines, ZFS mirror for media and backups |
| Hypervisor | Proxmox VE 9 |
| Firewall | OPNsense, as a virtual machine |
| Remote access | Tailscale VPN, no open ports on the router |

## Decisions

### A virtual machine for Docker

It has its own kernel, so a container escape does not reach the host.

### Single sign-on, with exceptions

Proxmox, the firewall and the password manager keep their own login, so they still work if single sign-on is down.

### Media runs apart from the core services

A problem in the media server cannot reach passwords or single sign-on.

### One control plane node

All nodes share one physical server, so three would use more memory without surviving a hardware failure.

### Core services stay on Docker

Passwords and single sign-on must not depend on a cluster I experiment with.

### Local Terraform state

One person works on this, and the state is included in the daily VM backups. A team would need a remote backend with locking.

---

<p align="center"><a href="../README.md">Back to the start</a> &nbsp;|&nbsp; Next: <a href="network.md">Network</a></p>
