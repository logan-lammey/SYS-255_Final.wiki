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

## NAT Mapping

Possibly the most troubleshoot-intensive aspect of this project was dealing with NAT. For a while, what would happen with our tunnel is the AWS server would send a packet to an on-premise device such as 10.0.0.6. We would see this incoming connection in the firewall rules, and it would be properly forwarded to 10.0.0.6, however when a reply is attempted, the device would have no idea where the 10.99.0.0/24 subnet is, causing the packet to drop. To fix this, we set the NAT mode to hybrid, and created a custom mapping in order to fix the issue. 

How it works is that whenever traffic from the tunnel (10.99.0.0/24) is destined for the LAN, the firewall rewrites the source IP to its own LAN address, which causes the following flow of data:

1. AWS sends a packet 10.99.0.1 -> 10.0.0.6
3. Firewall NATs it to 10.0.0.5 -> 10.0.0.6
4. Device replies to 10.0.0.5
5. Firewall de-NATs and sends the reply back through the tunnel

In practice, this was a very short fix, we just needed to add the mapping in PfSense, however the realization that it was an issue with packets finding their way back to the AWS server after having so much trouble with getting into the server took a bit of time for us to come to.

<img width="700" height="200" alt="image" src="https://github.com/user-attachments/assets/06a46b5e-fc41-4816-b5e8-6184e8a49996" />

## Connection Tests

Once everything is routed and the tunnel is established, we can configure the network adapter to give the AWS server an IP, assign the proper default gateway and DNS server, and it will be integrated into the network.

<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/5a1406ed-80db-432f-9b5a-4cfd7a825d43" />
