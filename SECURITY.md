<p align="center"><img src="docs/img/sections/security.png" alt="Security: several layers, so one mistake is not enough" width="100%"></p>

| Layer | Measure |
|---|---|
| Access | Private services are only reachable through a VPN |
| Identity | Single sign-on with two-factor login for the dashboards |
| Network | [One VLAN per purpose](docs/network.md), with only the access it needs |
| Detection | CrowdSec on the firewall blocks attackers; on the services it sends alerts |
| Containers | [Separate networks, pinned versions, few privileges](services/README.md) |
| Proxmox | Terraform's token can only manage its own VM pool, on one VLAN |
| Secrets | Kept outside the repository; gitleaks runs before each commit and in CI |
| Supply chain | Actions pinned by commit, downloads verified by checksum, provider lock file |
| CI | No self-hosted runner: a public pull request can never run code in my network |

Addresses, domains, VLAN and VM numbers in this repository are invented, and the diagrams are simplified.

To report a problem, use **Security → Report a vulnerability** on GitHub.

---

<p align="center"><a href="README.md">Back to the start</a> &nbsp;|&nbsp; Next: <a href="CONTRIBUTING.md">Git workflow</a></p>
