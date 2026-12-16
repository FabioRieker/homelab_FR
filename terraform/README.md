<p align="center"><img src="../docs/img/sections/terraform.png" alt="Kubernetes nodes: three machines described in one file" width="100%"></p>

Terraform clones a Debian 13 template three times and gives each copy its name, address and size. The code is ready; creating the cluster is the next step.

## The machines

| Node | Role | CPU | Memory | Disk |
|---|---|---|---|---|
| `k3s-server` | Control plane | 2 | 2–3 GB | 40 GB |
| `k3s-agent-1` | Worker | 2 | 1.5–2.5 GB | 40 GB |
| `k3s-agent-2` | Worker | 2 | 1.5–2.5 GB | 40 GB |

## The files

| File | Purpose |
|---|---|
| [`main.tf`](main.tf) | The virtual machines: one block creates them all |
| [`variables.tf`](variables.tf) | Inputs and their validation |
| [`outputs.tf`](outputs.tf) | Names and addresses for the next stage |
| [`versions.tf`](versions.tf) | Terraform and provider versions |
| [`terraform.tfvars.example`](terraform.tfvars.example) | Template for your own values |

## Run it

Prepare the [Proxmox host](../proxmox/README.md) first.

```bash
cp terraform.tfvars.example terraform.tfvars   # fill in your network
export PROXMOX_VE_API_TOKEN='terraform@pve!k3s=...'
terraform init
terraform plan                                 # preview, changes nothing
terraform apply
```

To add a node, add a line to `nodes` in `terraform.tfvars` and apply again.

New to Terraform? The [first lesson](../docs/lessons/01-terraform.md) explains it with this same code.

---

<p align="center"><a href="../README.md">Back to the start</a> &nbsp;|&nbsp; Next: <a href="../SECURITY.md">Security</a></p>
