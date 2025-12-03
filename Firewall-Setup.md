# Overview

In order for the AWS server and the on-premise LAN to interact with eachother, there are a number of firewall rules that need to be put in place on both platforms.

To be clear, it essentially boiled down to letting in Wireguard traffic on both sides.

## Side Note

One of our larger troubleshooting issues was actually do to an accidental click when creating our firewall rules. When specifying the destination for our WG firewall rule, there is a button labeled "Invert match". What this does, is that instead of allowing only that specified IP address, it allows everything **besides** the IP address. We didn't realize we enabled this until triple-checking the firewall rules and noticing a little "!" character next to our rules.

<img width="700" height="150" alt="image" src="https://github.com/user-attachments/assets/080d1238-a583-4377-a091-2e5ac1c530bf" />


## PfSense

### LAN

| Protocol | Source      | Port | Destination   | Port    |
|----------|-------------|------|---------------|---------|
| *        | *           | *    | LAN Addresses | 443, 80 |
| IPv4 *   | LAN Subnets | *    | *             | *       |

### Wireguard

| Protocol | Source       | Port | Destination | Port |
|----------|--------------|------|-------------|------|
| IPv4 *   | 10.99.0.0/24 | *    | 10.0.0.0/24 | *    |

### WAN

| Protocol | Source | Port  | Destination | Port |
|----------|--------|-------|-------------|------|
| IPv4 UDP | *      | *     | *           | *    |

## AWS

### Security Group

| Protocol | Source | Port  | Destination | Port |
|----------|--------|-------|-------------|------|
| IPv4 *   | *      | 51820 | *           | *    |

### Windows Firewall

| Protocol | Source | Port  | Destination | Port |
|----------|--------|-------|-------------|------|
| IPv4 *   | *      | 51820 | *           | *    |

## Connection Tests

Once everything is routed and the tunnel is established, we can configure the network adapter to give the AWS server an IP, assign the proper default gateway and DNS server, and it will be integrated into the network.

<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/5a1406ed-80db-432f-9b5a-4cfd7a825d43" />

> We later added the line "DNS = 10.0.0.6" to the Wireguard config to auto set the DNS server