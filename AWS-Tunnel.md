# Overview

We now need to configure the demand-dial interface and static routes on the AWS server.

## RRAS Config

After installing the Remote Access role and mirroring the steps on the on-premise server, we can create a new network interface, which will be our demand-dial interface.

As we progress through the setup wizard, we need to ensure we're using L2TP, or Layer 2 Tunneling Protocol, as this is what will be easiest to configure alongside a PfSense firewall.

<img width="503" height="398" alt="image" src="https://github.com/user-attachments/assets/09af46f2-b97c-4698-9fb6-be7069689aaf" />

We also want to add a static route, specifying the LAN for our on-premise network.

<img width="480" height="497" alt="image" src="https://github.com/user-attachments/assets/d3359995-6b37-495e-8f60-dbf303d33998" />

Once this has been created, we need to now setup the firewall rules for the AWS server. This will be much simpler than the on-premise network as we don't need to configure PfSense.

In Windows Firewall on the AWS server, we create three inbound rules to allow for the IPsec connection and key exchange.

<img width="396" height="115" alt="image" src="https://github.com/user-attachments/assets/91d5718a-1807-4d72-ab77-d5404d362680" />

Along with this, we need to mimic the firewall rules in the AWS web console.

<img width="1646" height="272" alt="image" src="https://github.com/user-attachments/assets/eab12e3d-0914-4ca7-8dae-525e4a23706c" />
