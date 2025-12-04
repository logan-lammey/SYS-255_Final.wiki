# Project Description

Devoops successfully integrated a cloud VPS into our NATed LAN, and created redundancy for our existing infrastructure, by creating a secondary ADDS server, networking and routing everything together manually through Wireguard.

# Overview

- Locally deployed a PfSense firewall, ADDS server, and a Windows workstation
- Created EC2 instance imaged with Windows Server 2022
- Established a site-to-site Wireguard tunnel between AWS and Proxmox environment
- Configured cryptokey routing using AllowedIPs to route between subnets
- Created firewall rules on both the AWS and PfSense firewall to allow for cross-site traffic
- Joined the AWS server to our on-LAN domain over the tunnel.
- Promoted AWS server to Domain Controller for AD redundancy
- Configured DNS replication between LAN and AWS domain controllers

# Video Demo

https://youtu.be/SXFW-TOUWUQ

# Discussion

## Colin

The largest issue I faced with this project was handling the NAT issue with the FW server. I tried around 4 different solutions before coming to the realization that it would be easier to set up the tunnel server on the AWS server instead of hosting it on the FW server. Aside from that the rest of the project was fairly simple, most of the setup I was familiar with, and AWS provides very good documentation for configuring IAM, EC2 and other services we needed over the course of the project.

## Logan

The biggest problem I had while working on this project was the NAT issue that we both had faced. The work arounds we attempted were numerous but we eventually came upon a fix but the troubleshooting was not that fun because we would go from checking our firewall rules to our NAT setup to everything. It was a problem I don't think either of us had ever had to deal with before. The rest of the project ran more smoothly with setup being fairly simple almost like its what we have been doing the entire class. I did get a better understanding of LAN routing because of this and I feel like this project in general was beneficial for it being something almost entirely unique to both me and Colin.