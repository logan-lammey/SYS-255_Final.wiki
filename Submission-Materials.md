# Video Demo

https://youtu.be/SXFW-TOUWUQ

# Test Script

- Show DNS functionality with the Wireguard IP used as DNS server
- Show established tunnel on PfSense side as well as AD server pool showing the AD2 has been added
- Show established tunnel on AWS side, as well as proof of DNS record replication

# Discussion

## Colin

The largest issue I faced with this project was handling the NAT issue with the FW server. I tried around 4 different solutions before coming to the realization that it would be easier to set up the tunnel server on the AWS server instead of hosting it on the FW server. Aside from that the rest of the project was fairly simple, most of the setup I was familiar with, and AWS provides very good documentation for configuring IAM, EC2 and other services we needed over the course of the project.

## Logan

The biggest problem I had while working on this project was the NAT issue that we both had faced. The work arounds we attempted were numerous but we eventually came upon a fix but the troubleshooting was not that fun because we would go from checking our firewall rules to our NAT setup to everything. It was a problem I don't think either of us had ever had to deal with before. The rest of the project ran more smoothly with setup being fairly simple almost like its what we have been doing the entire class. I did get a better understanding of LAN routing because of this and I feel like this project in general was beneficial for it being something almost entirely unique to both me and Colin.