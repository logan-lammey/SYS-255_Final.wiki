## Overview

In order to create our second ADDS server, we need to create a cloud-based virtual private server. In order to do this, we use a web service named "Elastic Compute Cloud", otherwise referred to as EC2.

EC2 provides users the ability to quickly create scalable virtual servers utilizing the AWS cloud. For our purposes, we can use this to create a Windows Server virtual server, which we will be integrating with our private network.

## Creating The Server

To start, we navigate to the search bar in the AWS web console, and search for "EC2".

<img width="1013" height="204" alt="image" src="https://github.com/user-attachments/assets/ac59844e-0d71-43b7-94aa-cd883f9635e8" />

Under the "Images->AMIs" section, there is an assortment of private and public images available. In the case of a virtual server, the AMI will boil down to which operating system we want to use. We chose to use Windows Server 2022, which is the same version our ADDS VM is currently running.

After selecting the AMI we want to use, we can then select the "Launch instance from AMI" button.

<img width="919" height="343" alt="image" src="https://github.com/user-attachments/assets/c1ab7c39-09ca-4dbc-9886-ecb540dbaeb9" />

## Key Pairs

Key pairs are private/public key pairs that allow you to actually SSH into your instance, for our case, we created an RSA key in PuTTy's ".ppk" format.

<img width="616" height="607" alt="image" src="https://github.com/user-attachments/assets/0e522c7b-7a63-404e-bae0-90470186083c" />

## Virtual Server Type

AWS uses something called "Instance Types" or virtual server types, in order to specify the resource allocation/combination categorized into families for different workloads. 

For our purposes, the free tier "t3.micro" will suffice, so after making our selection we select "Launch instance"

<img width="530" height="518" alt="image" src="https://github.com/user-attachments/assets/699edf4c-814e-4a63-8498-f64c9ca160d1" />

## Verification

By navigating to "Instances" in the EC2 panel, we can see that our instance has been successfully created and is currently running.

<img width="698" height="163" alt="image" src="https://github.com/user-attachments/assets/352cb235-ddc6-43d5-a636-c112f2a0c8c6" />

