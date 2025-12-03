# Overview

Now that everything is networked, we want to promote the AWS server to an ADDS server to act as a secondary Domain Controller.

## Installation

The role promotion and installation is the same as we've done before, simply add roles and features, select ADDS, promote to Domain Controller, and restart whenever prompted.

<img width="397" height="178" alt="image" src="https://github.com/user-attachments/assets/55512613-ddbd-4170-b6f6-624f2a773e45" />

The only difference in the install is that we want to select "Replicate from:" and chose our existing AD, that way we mirror it.

<img width="543" height="65" alt="image" src="https://github.com/user-attachments/assets/6dcdd629-0eb0-4470-b7aa-13c11cfefaf6" />

## Verification

On the on-premise ADDS server, we can now add the server to our server pool, and see that it is successfully being identified as an ADDS server.

<img width="1516" height="449" alt="image" src="https://github.com/user-attachments/assets/f6e191ff-9e7b-416f-9280-be2fc74d4f78" />

On the AWS side, we can also see our duplicated DNS records, indicating that the replication was successful.

<img width="751" height="428" alt="image" src="https://github.com/user-attachments/assets/07371dd5-9786-43fc-8360-651f2bed9ba8" />

In Wireguard, we can now remove the specified DNS, as the intention is redundancy, and we now have our own records, so there is no need to rely on the original ADDS server.

Now for the important part, actually using the DNS server. As we can see on our workstation, if we change the DNS server to the Wireguard IP for our AWS server, we are successfully able to send and receive DNS information.

<img width="1221" height="444" alt="image" src="https://github.com/user-attachments/assets/6f2c2301-7053-402f-82fe-af88584226b7" />
