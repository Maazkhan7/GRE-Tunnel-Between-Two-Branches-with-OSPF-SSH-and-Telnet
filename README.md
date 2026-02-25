<div align="center">

# My First GRE Tunnel: Two Branches with OSPF, SSH and Telnet

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-GRE-2ea44f)

</div>

---

## Overview

Two branch routers build a GRE tunnel over a serial link. This is an early lab, and it also shows a common mistake: the tunnel is up, but the routes still use the serial link.

| Item | Detail |
|---|---|
| **Lab date** | 26 February 2026 |
| **Tunnel** | Tunnel0, 100.100.100.0/30, source S0/0/0 |
| **WAN** | 1.1.1.0/24 |
| **Routing** | OSPF area 0 |
| **VLANs** | 10, 20, 30 and 40 |
| **Management** | SSH on R-1, Telnet on R-2 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
! R-1
interface Tunnel0
 ip address 100.100.100.1 255.255.255.252
 tunnel source Serial0/0/0
 tunnel destination 1.1.1.1
!
! R-2
interface Tunnel0
 ip address 100.100.100.2 255.255.255.252
 tunnel source Serial0/0/0
 tunnel destination 1.1.1.2
```

## Verification

### Tunnel0 status

Tunnel0 is up, and the transport is GRE/IP.

![Tunnel0 status](01-tunnel0-status.png)

### R1 interfaces

Tunnel0 on R-1 with 100.100.100.1.

![R1 interfaces](02-r1-interfaces.png)

### R2 interfaces

Tunnel0 on R-2 with 100.100.100.2.

![R2 interfaces](03-r2-interfaces.png)

### OSPF neighbor

The OSPF neighbor is seen on Serial0/0/0.

![OSPF neighbor](04-ospf-neighbor.png)

### R1 route table

192.168.3.0 and 192.168.4.0 are learned via Serial0/0/0, not via Tunnel0.

![R1 route table](05-r1-route-table.png)

### Telnet OSPF routes

The same on R-2, checked over Telnet.

![Telnet OSPF routes](06-telnet-ospf-routes.png)

### Ping branches

Ping between the branches: 0% loss.

![Ping branches](07-ping-branches.png)

### SSH user1

SSH to R-1.

![SSH user1](08-ssh-user1.png)

### SSH user2

Two SSH users at once.

![SSH user2](09-ssh-user2.png)

> 📝 **Note:** The note on the diagram says IPsec, but the output shows a plain GRE tunnel (`Tunnel protocol/transport GRE/IP`). GRE does not encrypt. For the encrypted version see my IPsec labs.

## Key Takeaways

- A tunnel that is up is not always a tunnel that is used. Check the outgoing interface in `show ip route`.
- To move traffic into the tunnel, advertise the LANs in OSPF over Tunnel0 and keep the WAN link out of that process.
- GRE carries multicast, so routing protocols work inside it, but it gives no encryption.

## Files

| File | Description |
|---|---|
| `GRE-Tunnel-Between-Two-Branches-with-OSPF-SSH-and-Telnet.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-tunnel0-status.png` to `09-ssh-user2.png` | Verification screenshots |

*Lab completed on 26 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
