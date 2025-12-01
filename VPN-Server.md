# Overview

In order to ensure proper redundancy, we can't use a client VPN connection, we need a proper site-to-site/demand-dial VPN tunnel.

## Creating the VPN Interface

To start, we open the Routing and Remote Access application, right-click on "Network Interface" and select "New Demand-dial Interface"

<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/d20ba740-3297-4d4b-89e6-6b7f59afaefc" />

We name the interface "EC2SiteToSite", choose VPN as the connection type, and choose IKEv2, as it is commonly used for site-to-site connections.

For the destination address, we choose the public IP address of the firewall, and created the credentials to finish the setup.

We will soon need to add a static route, but before we can do that, we should set up our EC2 instance.