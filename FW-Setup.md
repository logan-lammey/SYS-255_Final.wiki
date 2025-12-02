# Overview

Because we have a PfSense firewall in our on-premise network, we need to configure the firewall to know how to handle the VPN connection coming from the AWS server. To do this we will set up site-to-site IPsec

## PfSense Config

To start, we log into the PfSense web panel as admin, navigate to the IPsec section, and create phase 1.

We set the protocol as IKEv2, as this is what we selected earlier, and then enter the public IP address of the EC2 instance.

<img width="909" height="492" alt="image" src="https://github.com/user-attachments/assets/fa5574e1-3d39-4ff1-8604-1da6c3ca4bc1" />

For the proposal, we choose mutual PSK, and generate a pre-shared key that will need to be specified on in the RRAS application on the AWS server.

<img width="897" height="468" alt="image" src="https://github.com/user-attachments/assets/2fc0097b-e587-40ae-8a54-c9467071a0f0" />

Back on the AWS server, we once again open the properties of the interface, this time specifying the preshared key that we just generated.

<img width="383" height="464" alt="image" src="https://github.com/user-attachments/assets/35fda11a-f34b-43e3-a4c3-23d169679b73" />
