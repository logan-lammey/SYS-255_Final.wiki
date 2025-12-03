# Overview

Joining the AWS server to the domain is fairly simple, although there are some important things to keep in mind seeing as it is a remote server.

## Ensuring Wireguard Persistence

Before starting, we need to make sure Wireguard and the `aws-server` tunnel are set to start automatically. If not there will be issues caused on reboot.

<img width="647" height="155" alt="image" src="https://github.com/user-attachments/assets/cc2b7907-87ea-4c02-9f62-67d513bedb9c" />

## Joining the Domain

Once that's ensured, domain joining is the same as always, just change hostname, restart and you'll be on the domain.

<img width="320" height="323" alt="image" src="https://github.com/user-attachments/assets/f46c343e-f9d5-448e-955f-190a17f5a239" />

## Verifying Domain Joined

On our on-premise ADDS server, we can verify that the AWS server was joined successfully by opening the "Active Directory Users and Computers" application, and checking the "Computers" section under our AD.

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/3536bccb-653f-4f67-b846-fc3505acf769" />
