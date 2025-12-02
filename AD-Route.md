# Overview

In order to ensure proper redundancy, we can't use a client VPN connection, we need a proper site-to-site/demand-dial VPN tunnel. We will start by making the tunnel from the AD to the AWS server

## Creating the VPN Interface

To start, we open the Routing and Remote Access application, right-click on "Network Interface" and select "New Demand-dial Interface"

<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/d20ba740-3297-4d4b-89e6-6b7f59afaefc" />

We name the interface "EC2SiteToSite", choose VPN as the connection type, and choose IKEv2, as it is commonly used for site-to-site connections.

For the destination address, we choose the public IP address of the AWS server, and created the credentials to finish the setup.

Lastly, we need to add a static route to our EC2 server. We will need a destination and subnet mask for this, which we can retrieve by using the "ipconfig" command on the secondary AD server.

<img width="609" height="238" alt="image" src="https://github.com/user-attachments/assets/5c8d82bc-21ed-44e3-8407-ccf74994ea26" />

<img width="401" height="329" alt="image" src="https://github.com/user-attachments/assets/98e54982-ffef-4cff-8b10-e666df1f6f70" />

> Metric set to 1 because we don't want do compete with other routes

Finally, we open the properties of the interface, and ensure that the connection is persistent.

<img width="496" height="150" alt="image" src="https://github.com/user-attachments/assets/6cd7d0ad-d2c9-4512-a28d-476c39834d3f" />
