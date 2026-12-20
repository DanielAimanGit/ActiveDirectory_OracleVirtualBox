# Lab 02 - Create Organizational Units, Groups and Users

## Table of Contents
- [Overview](#overview)
- [Scenario](#scenario)
- [Objectives](#objectives)
- [Tools and Services Used](#tools-and-services-used)
- [Administrative Workflow](#administrative-workflow)
- [Expected Outcome](#expected-outcome)
- [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)
- [What I Learned](#what-i-learned)

## Overview

This lab focuses on managing users, groups, and Organizational Units in an existing Active Directory domain.

The purpose of this lab is to demonstrate how administrators can organize directory objects, create user accounts and manage group membership using Active Directory Users and Computers.

## Scenario

An organization has successfully deployed its first Domain Controller and now needs to organize its employees according to their departments.

As the IT administrator, I need to create Organizational Units for different departments, configure security groups, and create user accounts within the domain.

## Objectives

- Open Active Directory Users and Computers
- Create Organizational Units for different departments
- Create security groups
- Create domain user accounts
- Add users to security groups
- Verify user group membership

## Tools and Services Used

- Oracle VirtualBox
- Windows Server 2025
- Active Directory Domain Services 
- Active Directory Users and Computers
- Organizational Unit
- Active Directory Security Groups

## Administrative Workflow

### Step 1: Open Active Directory Users and Computers

- Open **Server Manager**
- Select **Tools**
- Click **Active Directory Users and Computers**
- Expand the **DanLab.com** by right clicking

Active Directory Users and Computers is a management tool used to create and manage directory objects such as users, groups, computers, and Organizational Units.

<img width="1920" height="983" alt="1_Tools" src="https://github.com/user-attachments/assets/b9a2c628-3c6b-4593-b840-86bfa2f221d2" />

<img width="1920" height="983" alt="1_Active Directory User and Computers" src="https://github.com/user-attachments/assets/3334e3bf-448a-40c0-8ae3-0fdbd29b96a5" />

### Step 2: Create Organizational Units

- Right-click the **DanLab.com** domain
- Select **New** > **Organizational Unit**
- Enter the name of the department
- Keep **Protect container from accidental deletion** selected
- Click **OK**
- Repeat the process for the remaining departments

The following Organizational Units were created:

- **Admin**
- **HR**
- **IT**

Organizational Units help administrators organize users and other directory objects according to departments or administrative requirements.

<img width="1920" height="983" alt="2_Organizational Unit" src="https://github.com/user-attachments/assets/347e6670-52c1-4f13-ba91-6b816eebb5f2" />

<img width="1920" height="983" alt="2_Department" src="https://github.com/user-attachments/assets/f71305c3-0bb3-492c-81ee-59cb365010fe" />

<img width="1920" height="983" alt="2_New Object" src="https://github.com/user-attachments/assets/58d2a27d-fc5d-4145-8540-9256fb7d2e90" />

### Step 3: Create a Security Group

- Navigate to the **HR** Organizational Unit
- Right-click the OU and select **New** > **Group**
- Enter the group name: **HR-Users**
- Set the Group scope to **Global**
- Set the Group type to **Security**
- Click **OK**

Security groups allow administrators to assign permissions and manage access for multiple users without configuring each user individually.

<img width="1920" height="983" alt="3_Add security group" src="https://github.com/user-attachments/assets/88057446-4562-4a12-bd9f-fa6911f58c1a" />

<img width="1920" height="983" alt="3_Add security Object Group" src="https://github.com/user-attachments/assets/f112873a-d58f-4847-8773-614eef76a0db" />

### Step 4: Create a Domain User Account

- Navigate to the Organizational Unit where the account should be created
- Right-click the OU and select **New** > **User**
- Enter the user's first name and last name
- Set the user logon name
- Click **Next**
- Enter and confirm a password
- Click **Finish**

This creates a domain user account that can be used to authenticate within the Active Directory environment.

<img width="1920" height="983" alt="4_User Tab" src="https://github.com/user-attachments/assets/6025af72-74b6-4f99-8ee6-9968a77563d6" />

<img width="1920" height="983" alt="4_Create User" src="https://github.com/user-attachments/assets/9cdf924c-f808-4794-856b-5c184294bcd3" />

<img width="1920" height="983" alt="4_Create User 2" src="https://github.com/user-attachments/assets/16c2050a-7dbb-4eac-8fd3-867dfe814d7a" />

### Step 5: Add the User to a Security Group

- Locate the **Daniel Aiman** user account
- Right-click the account and select **Properties**
- Open the **Member Of** tab
- Click **Add**
- Enter the security group name: **IT-Users**
- Click **Check Names** to verify the group
- Click **OK**
- Select **Apply** to save the changes

Adding users to security groups allows administrators to manage permissions based on group membership instead of assigning access individually.

<img width="1920" height="983" alt="5_Add User to Security" src="https://github.com/user-attachments/assets/13bc565a-36fe-4cca-ba6f-12c714031997" />

<img width="1920" height="983" alt="5_Add Security" src="https://github.com/user-attachments/assets/706805f9-3df0-48f7-b092-ab75538759d2" />

<img width="1920" height="983" alt="5_Add Security" src="https://github.com/user-attachments/assets/0ecdbd40-94be-403f-bae7-a2cff84653fc" />

## Expected Outcome

- Three Organizational Units are created: **Admin**, **HR**, and **IT**
- A security group named **HR-Users** is created
- A domain user account named **Daniel Aiman** is created
- The user account is added to the **IT-Users** security group
- Group membership is verified through the Member Of tab
- The Active Directory domain is organized for further user and group management

## Common Issues and Troubleshooting

### Issue 1: Active Directory Users and Computers Is Unavailable

Possible causes:

- AD DS management tools are not installed
- The required Windows Server tools are unavailable

### Issue 2: Unable to Create an Organizational Unit

Possible causes:

- Insufficient account permissions
- Incorrect domain or parent OU selected
- Existing OU with the same name

### Issue 3: Security Group Cannot Be Found

Possible causes:

- Incorrect group name entered
- Security group was created in a different OU
- Group was not created successfully

## What I Learned

I learned how to use Active Directory Users and Computers to manage users, groups, and Organizational Units within a domain.

This lab helped me understand how Organizational Units organize directory objects and how security groups simplify user and permission management. I also gained practical experience creating domain user accounts and verifying their group membership.
