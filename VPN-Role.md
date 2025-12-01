# Overview

In order to integrate our EC2 instance into our private network, we're going to utilize a Virtual Private Network connection, which we can set up through our ad-devoops Windows server.

## Adding the Role

In Windows Server manager, we start by adding the "Remote Access" role to our internal ADDS server.

<img width="773" height="457" alt="Screenshot 2025-12-01 at 3 55 14 PM" src="https://github.com/user-attachments/assets/730b9aa6-b7be-4129-bfc3-3a8ab93a356a" />

For the "Role Services" section, we only choose "DirectAccess and VPN (RAS)". The other options are not needed as although this is technically a site-to-site setup, we only need LAN routing, which will be configured later, and we will not be needing RIP, OSPF or BGP.

Once the role is successfully installed, we open the configuration helper, and ensure to select "Deploy VPN Only" as we have no need for DirectAccess.

<img width="648" height="533" alt="Screenshot 2025-12-01 at 4 11 51 PM" src="https://github.com/user-attachments/assets/98e3cb0b-d5d7-4271-873e-bd8544beb091" />

## Configuration

Now that the role is installed, we can configure it by right-clicking our AD server and selecting the configure button.

<img width="1060" height="466" alt="image" src="https://github.com/user-attachments/assets/800bd997-2cd4-4214-95f2-d5ca876cd5ee" />