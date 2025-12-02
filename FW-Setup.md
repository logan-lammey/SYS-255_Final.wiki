# Overview

Because we have a PfSense firewall in our on-premise network, we need to configure the firewall to know how to handle the IPsec connections and VPN tunnel we are going to set up shortly.

## Phase 1

To start, we open the PfSense web panel as an admin, navigate to the IPsec panel and select "Add P1".

<img width="1443" height="396" alt="image" src="https://github.com/user-attachments/assets/cb164867-c60e-4f3b-8a59-4856fc57448a" />

For the IKE endpoint configuration, we specify our key exchange as IKEv1.

> IKEv2 is another option, however it is much more involved and requires setting up the AD as a certificate authority

<img width="913" height="516" alt="image" src="https://github.com/user-attachments/assets/87b164a1-b18e-4f15-9e7b-c649f02f1601" />

We then create a strong pre-shared key. This will need to be set on both the on-premise server and AWS server.

<img width="932" height="574" alt="image" src="https://github.com/user-attachments/assets/c25330ff-e0b0-4c64-b56a-c4d22d6d3afa" />

For encryption, we choose AES-256 hashed by SHA256, and leave everything else default.

<img width="1417" height="295" alt="image" src="https://github.com/user-attachments/assets/95280814-5dd1-4c74-b6d0-643df2f38073" />
