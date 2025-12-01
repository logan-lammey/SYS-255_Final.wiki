# Overview

Remote Desktop Protocol is a protocol developed by Microsoft to allow for remote connection to a workstation with full GUI integration. AWS provides an easy setup for connecting to Windows instances using RDP, which we will be utilizing to interact with our cloud server.

## Getting the RDP File

To start, we navigate to our EC2 instance and select the "Connect" button.

<img width="642" height="111" alt="image" src="https://github.com/user-attachments/assets/4d37d191-8b33-4a97-902c-a3d9faf9644d" />

By selecting the "RDP client" tab, and the "Download remote desktop file" button, we can retrieve the RDP shortcut file.

<img width="1237" height="481" alt="image" src="https://github.com/user-attachments/assets/6ae4aaff-9d91-4004-bd30-6f0aab492331" />

## Signing In

When you first open the RDP shortcut file, you'll be prompted with a password. This password will need to be retrieved using your RSA key pairing.

For us, we downloaded the RSA key pairing as a ".ppk" file so we needed to convert it before we could enter the private key. To do this, load the ".ppk" into "PuTTY Key Generator" and selecting "Conversions", "Export OpenSSH key"

<img width="436" height="174" alt="image" src="https://github.com/user-attachments/assets/a469aeb9-5c1c-416f-bc5d-9fdf6f06da27" />

Save the file, and drag and drop it into the form you've been presented with. The password should now be revealed to you and you'll be able to login.

<img width="1338" height="406" alt="image" src="https://github.com/user-attachments/assets/bc4010b7-5cbe-4410-8d92-0da6fd8613b8" />
