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

```mermaid
sequenceDiagram
  participant P as Phone
  participant B as VPN entry point
  participant F as Firewall
  participant T as Traefik
  participant A as Authentik
  P->>B: Tailscale tunnel
  B->>F: HTTPS request
  F->>T: Allowed for this port only
  T->>A: Is this user signed in?
  A-->>T: Yes, password and 2FA
  T-->>P: Dashboard
```

The Internet provider uses CGNAT, so the home has no public address of its own. Tailscale solves it without opening ports on the router. Certificates use the DNS challenge for the same reason.

## DNS

AdGuard answers the internal networks over encrypted upstreams, with the firewall's resolver as backup. Internal names resolve only inside the network and through the VPN.

---

<p align="center"><a href="../README.md">Back to the start</a> &nbsp;|&nbsp; Next: <a href="operations.md">Operations</a></p>
