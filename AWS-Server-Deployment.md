## Overview

In order to create our second ADDS server, we need to create a cloud-based virtual private server. In order to do this, we use a web service named "Elastic Compute Cloud", otherwise referred to as EC2.

EC2 provides users the ability to quickly create scalable virtual servers utilizing the AWS cloud. For our purposes, we can use this to create a Windows Server virtual server, which we will be integrating with our private network.

## Creating The Server

To start, we navigate to the search bar in the AWS web console, and search for "EC2".

<img width="1013" height="204" alt="image" src="https://github.com/user-attachments/assets/ac59844e-0d71-43b7-94aa-cd883f9635e8" />

On the dashboard, there is a section titled "Launch instance", this will provide a guided setup for creating a new instance.

<img width="537" height="229" alt="image" src="https://github.com/user-attachments/assets/5be52805-ed70-450f-8c29-6d60b1f4c4a4" />

For our instance name, we choose "ad2-devoops" as this is what the hostname will be eventually. We then choose a Windows Server 2022 Base AMI, which will be the OS the new instance is installed with.

<img width="1053" height="297" alt="image" src="https://github.com/user-attachments/assets/6f890335-8e03-4999-87b3-6ff361d66bb4" />

AMIs, or Amazon Machine Images are essentially templates that include the operating system, application server, and applications. AMIs are interesting in the fact that multiple instances can be launched from a single AMI, allowing for quick deployment of servers with the same configurations.

Aside from creating an RSA key pairing, we just make sure that RDP traffic is allowed and then launch our instance.

<img width="685" height="74" alt="image" src="https://github.com/user-attachments/assets/3f62a684-7006-4498-a867-6810c10f5b47" />
