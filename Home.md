# SYS-255 Cloud Hosting Final Project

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

## Important Links

- [[Submission Materials]]
- [[References]]

## Table of Contents

1. [[Configuration]]
2. [[AWS Identity & Access Management]]
3. [[AWS Server Deployment]]
4. [[RDP Setup]]
5. [[Wireguard Setup]]
6. [[Firewall Setup]]
7. [[Domain Joining]]
8. [[Promotion & Redundancy]]

## Additional Notes

- [[Creating AWS Snapshots]]
- [[AWS Elastic IPs]]