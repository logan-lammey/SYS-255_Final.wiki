# Overview

On the EC2 instance, we are going to promote to the RRAS role, in order to finish the two way route that will allow the replication of DNS and additional services.

## Static Route

After configuring the hostname and date/time of the cloud server, we install the remote server role before doing any promotion, and configure it the same way the local ADDS server was configured.

In static routes, we create a new one, this time being configured to route to the local server through the firewall.