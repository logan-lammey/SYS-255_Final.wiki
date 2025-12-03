# Overview

Wireguard is an alternative to RRAS that is generally better because of it's performance, inherent security and **much simpler** installation. 

Because of the nature of the proxmox environment we've been given, it's proven very difficult to route a RRAS site-to-site connection, so using Wireguard will be alleviate a lot of these routing issues and overall end up being more reliable.

## Tunneling

With Wireguard, a virtual network interface needs to get created for each peer (device interacting with the VPN). Because of this, two IPs are needed for each interface. In our case, we chose to use 10.99.0.0/24 as a dedicated tunnel subnet. Any traffic that the remote network gets, is routed through this interface, encrypted and then sent over UDP.

Wireguard uses Cryptokey Routing, which is where public keys are used in order to verify whether an IP should be accepted or dropped. This comes in the form of an AllowedIPs list, which acts like a routing table.

Below you'll find our network setup for Wireguard.

| Location     | WireGuard IP | LAN Subnet  | Endpoint    |
|--------------|--------------|-------------|-------------|
| AWS Instance | 10.99.0.1/24 | Varies      | 52.14.90.30 |
| On-Prem FW   | 10.99.0.2/24 | 10.0.0.0/24 | NAT         |

 