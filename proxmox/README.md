<p align="center"><img src="../docs/img/sections/proxmox.png" alt="Proxmox: what the host needs before Terraform" width="100%"></p>

Two scripts prepare the host for Terraform. Run them once, as root, on the Proxmox host. Both take the network bridge and the VLAN:

```bash
./create-template.sh vmbr1 24
./terraform-token.sh vmbr1 24
```

| Script | What it does |
|---|---|
| [`create-template.sh`](create-template.sh) | Downloads the official Debian 13 cloud image, verifies its checksum and turns it into a template |
| [`terraform-token.sh`](terraform-token.sh) | Creates the API token Terraform uses |

## What the token can do

| Resource | Permission |
|---|---|
| `k3s` pool | Create, change and destroy VMs |
| Template `9000` | Clone only |
| `local-lvm` storage | Allocate disks |
| One VLAN | Attach VMs |

Tested: reading another VM, editing the template and moving a node to a different VLAN all return `403`.

---

<p align="center"><a href="../README.md">Back to the start</a> &nbsp;|&nbsp; Next: <a href="../terraform/README.md">Kubernetes nodes</a></p>
