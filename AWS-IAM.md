# Overview

AWS console has it's own **Identity Access Management** system which will be utilized over the course of this project. It is important to us because it allows each team member to have independent access to the web services we will be using.

## Creating Users

To create a user, we simply need to navigate to the IAM section of the AWS web console, select "Users" and "Create User"

<img width="1273" height="406" alt="image" src="https://github.com/user-attachments/assets/219cf1be-2270-4275-b63c-cfd2e9219e2a" />

## Creating Groups

By following the same process as creating users, we created an "Admin" group which was assigned the "AdministratorAccess" permission policy. This policy, according to the AWS documentation "Provides full access to AWS services and resources."

<img width="983" height="529" alt="image" src="https://github.com/user-attachments/assets/ac2851a3-3ef6-47c8-92f7-f839d97f3174" />

## Sign-in

It can be a little tricky to sign in with an IAM user account. What you need to do is navigate to the user you want to sign in with on the root account, and take note of the account ID, which will be part of the ARN.

<img width="378" height="258" alt="image" src="https://github.com/user-attachments/assets/979c283e-ad44-4563-8593-76420c3efeb9" /> 

Once you've taken note of this, you can access the AWS console sign-in, and specify account ID, IAM username, and your password.

<img width="357" height="551" alt="image" src="https://github.com/user-attachments/assets/21650830-734d-461f-ba4f-5c1fae826fa9" />
