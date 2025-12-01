## Overview

In order to create our second ADDS server, we need to create a cloud-based virtual private server. In order to do this, we use a web service named "Elastic Compute Cloud", otherwise referred to as EC2.

EC2 provides users the ability to quickly create scalable virtual servers utilizing the AWS cloud. For our purposes, we can use this to create a Windows Server virtual server, which we will be integrating with our private network.

## Creating The Server

To start, we navigate to the search bar in the AWS web console, and search for "EC2".

<img width="1013" height="204" alt="image" src="https://github.com/user-attachments/assets/ac59844e-0d71-43b7-94aa-cd883f9635e8" />

Under the "Images->AMIs" section, there is an assortment of private and public images available. In the case of a virtual server, the AMI will boil down to which operating system we want to use. We chose to use Windows Server 2022, which is the same version our ADDS VM is currently running.

After selecting the AMI we want to use, we can then select the "Launch instance from AMI" button.

<img width="919" height="343" alt="image" src="https://github.com/user-attachments/assets/c1ab7c39-09ca-4dbc-9886-ecb540dbaeb9" />
