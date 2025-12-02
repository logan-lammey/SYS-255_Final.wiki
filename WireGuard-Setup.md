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

Now, we need to copy that public key, and create a "peer" in the PfSense panel. A peer is essentially any device connected to a WireGuard VPN.

> The 10.100.0.2 IP will be the AWS WireGuard IP

<img width="1716" height="164" alt="image" src="https://github.com/user-attachments/assets/4a837d8e-e85e-4e55-acab-c425ae1a6cd6" />
