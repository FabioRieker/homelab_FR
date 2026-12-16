<p align="center"><img src="../docs/img/sections/network.png" alt="Network: closed by default, reached through a VPN" width="100%"></p>

The firewall is a virtual machine and all internal traffic between networks goes through it.

| Principle | How |
|---|---|
| Separate by purpose | Administration, services, cluster and remote access live in different VLANs |
| Closed by default | A new network reaches nothing until a rule allows it |
| Small exceptions | Each rule names one source, one destination and one port |
| Rules as code | The firewall is configured with scripts, so it can be rebuilt |

This page explains the approach. The real layout, addresses and rules are private.

## Remote access

<img src="../docs/img/diagrams/remote-access.png" alt="The route from the phone to a service: Tailscale tunnel, VPN entry point, firewall, Traefik, Authentik and the service." width="100%">

The Internet provider uses CGNAT, so the home has no public address of its own. Tailscale solves it without opening ports on the router. Certificates use the DNS challenge for the same reason.

## DNS

AdGuard answers the internal networks over encrypted upstreams, with the firewall's resolver as backup. Internal names resolve only inside the network and through the VPN.

---

<p align="center"><a href="../README.md">Back to the start</a> &nbsp;|&nbsp; Next: <a href="operations.md">Operations</a></p>
