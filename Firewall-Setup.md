# Overview

In order for the AWS server and the on-premise LAN to interact with eachother, there are a number of firewall rules that need to be put in place on both platforms.

To be clear, it essentially boiled down to letting in Wireguard traffic on both sides.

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