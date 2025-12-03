# Overview

Wireguard is an alternative to RRAS that is generally better because of it's performance, inherent security and **much simpler** installation. 

Because of the nature of the proxmox environment we've been given, it's proven very difficult to route a RRAS site-to-site connection, so using Wireguard will be alleviate a lot of these routing issues and overall end up being more reliable.

## Tunneling

With Wireguard, a virtual network interface needs to get created for each tunnel, which will coincide with a peer (device interacting with the VPN). Because of this, two IPs are needed for each interface. In our case, we chose to use 10.99.0.0/24 as a dedicated tunnel subnet. Any traffic that the remote network gets, is routed through this interface, encrypted and then sent over UDP.

Wireguard uses Cryptokey Routing, which is where public keys are used in order to verify whether an IP should be accepted or dropped. This comes in the form of an AllowedIPs list, which acts like a routing table.

Below you'll find our network setup for Wireguard.

| Location     | WireGuard IP | LAN Subnet  | Endpoint    |
|--------------|--------------|-------------|-------------|
| AWS Instance | 10.99.0.1/24 | Varies      | 52.14.90.30 |
| On-Prem FW   | 10.99.0.2/24 | 10.0.0.0/24 | NAT         |

To achieve this, we installed Wireguard on our AWS server, and configured a tunnel to listen on port 51820 (default for Wireguard), and route the 10.0.0.0/24 LAN as well as the WireGuard IP address for the on-prem firewall.

<img width="485" height="288" alt="image" src="https://github.com/user-attachments/assets/568020c2-8a73-445f-82ae-3ff27397ee48" />

On the FW side, we installed Wireguard through PfSense and created a tunnel, associated peer, a gateway, network interface, and static route in order to communicate with the AWS server.

<img width="700" height="150" alt="image" src="https://github.com/user-attachments/assets/03968733-b2e5-44da-8c07-5379faa51f62" />

The interface got assigned the 10.99.0.2/24 IP address, and the gateway was set to 10.99.0.1/24 IP address. For our static route we simply set the destination network to the AWS LAN (172.31.32.0/20) and set the gateway to the newly created gateway which we named `WG_AWS_GW`