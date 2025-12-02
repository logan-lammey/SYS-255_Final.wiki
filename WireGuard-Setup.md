# Overview

Wireguard is an alternative to RRAS that is generally better because of it's performance, inherent security and **much simpler** installation. 

Because of the nature of the proxmox environment we've been given, it's proven very difficult to route a RRAS site-to-site connection, so using Wireguard will be alleviate a lot of these routing issues and overall end up being more reliable.

## Tunnel Creation

Before we even begin, the majority of this configuration is actually going to take place on our PfSense firewall. This is going to be very useful for redundancy purposes, as our other option would be the AD that we are trying to mirror.

Anyways, inside of the PfSense admin web panel, we start by installing the Wireguard package through the package manager.

<img width="1415" height="328" alt="image" src="https://github.com/user-attachments/assets/6c405b62-5284-4e7b-8c33-eea5042eff28" />

We then create a WireGuard tunnel which we will assign to the "wg0" interface.

<img width="1719" height="163" alt="image" src="https://github.com/user-attachments/assets/99510cb2-a14f-4b7c-9fb2-63a28cc9eb55" />

## Peer Creation

We now need to generate a public/private key for a tunnel on the client side, which will be the AWS server. To do this we simply install the WireGuard client, and select "Add Empty Tunnel".

<img width="772" height="608" alt="image" src="https://github.com/user-attachments/assets/1663aa23-4548-4bee-ae15-f4fb9028a5c9" />

Now, we need to copy that public key, and create two "peer"s in the PfSense panel. A peer is essentially any device connected to a WireGuard VPN, and since this is going to go two ways, we need two peers.

> The 10.100.0.2 IP will be the AWS WireGuard IP

<img width="1713" height="213" alt="image" src="https://github.com/user-attachments/assets/42e7a253-2a19-4825-9ae8-e96898745002" />

## Routing

We now need to add routing both on PfSense and the AWS server. We will start with PfSense. Before routing can be done we need to create the interface to use. So we create WG and assign it the IP 10.100.0.1/24 as specified in the tunnel configuration.

<img width="1478" height="257" alt="image" src="https://github.com/user-attachments/assets/d1c6e244-11c4-4391-ad59-9b121c043da8" />

We then need to create the gateway, where we will specify the interface we just created, and leave the IP blank (point-to-point tunnel).

<img width="1721" height="214" alt="image" src="https://github.com/user-attachments/assets/edf3c607-221b-4058-9ff0-fab3ba7b47a1" />

We then create a static route with the AWS server's LAN.

<img width="1718" height="164" alt="image" src="https://github.com/user-attachments/assets/2961c5f8-8832-40b5-802b-c597f79701ab" />

On the AWS server we now need to do the same thing just without a firewall. 

<img width="641" height="79" alt="image" src="https://github.com/user-attachments/assets/84977671-4ef0-49e7-ba1f-14bbdcf72ac6" />