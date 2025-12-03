# Overview

One of the issues we ran into was AWS changing our public IP address randomly, obviously breaking the tunnel as the endpoint IP address would become outdated. To fix this, we used "Elastic IPs" which are statically assigned IPs that AWS provides.

## Creating Elastic IPs

To allocate an Elastic IP, you simply need to navigate to the EC2 panel, the "Elastic IP Addresses" section under "Networking", and select "Allocate Elastic IP Address"

Once you've allocated an IP, you can open it, and click "Associate Elastic IP Address". This will let you assign an elastic IP address to a private IP address in your instance.