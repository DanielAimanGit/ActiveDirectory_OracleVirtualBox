# Lab 01 - Install Active Directory Domain Services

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

This lab documents the initial deployment of Active Directory Domain Services (AD DS) in a Windows Server environment.

The purpose of this lab is to demonstrate the administrative workflow required to prepare a Windows Server virtual machine, configure its network settings, install AD DS, and promote the server to a Domain Controller.

## Scenario

A small organization wants to establish its first internal Windows domain environment to centralize authentication and user management.

As the IT administrator, I need to configure a Windows Server virtual machine as the first Domain Controller for the organization.

## Objectives

- Configure a static IP address for the server
- Install the Active Directory Domain Services role
- Promote the server to a Domain Controller
- Create a new Active Directory forest
- Verify the Domain Controller configuration

## Tools and Services Used

- Oracle VirtualBox
- Windows Server 2025
- Active Directory Domain Services (AD DS)
- DNS
- Server Manager

### Step 1: Configure a Static IP Address

- Go to Server Manager > Local Server
- Open **Network Connections**
- Right-click **Ethernet 2** and select **Properties**
- Select **Internet Protocol Version 4 (TCP/IPv4)**
- Click **Properties**
- Select **Use the following IP address**

  - IP address: **172.16.0.1**
  - Subnet mask: **255.255.255.0**
  - Default gateway: **Leave blank**
  - Preferred DNS server: **127.0.0.1**
    
A Domain Controller should use a static IP address to maintain consistent network communication and DNS registration.

<img width="1920" height="983" alt="1_Ethernet" src="https://github.com/user-attachments/assets/8d93435f-e733-4a3e-a87d-278d1ed100a3" />

<img width="1920" height="983" alt="1_Ethernet Properties" src="https://github.com/user-attachments/assets/96da5087-f44c-4ded-bb71-e5ef7d6cf2f4" />

<img width="1920" height="983" alt="1_IPv4 Properties" src="https://github.com/user-attachments/assets/ccee4154-6977-4789-bdd9-0871bbd239e6" />

<img width="1920" height="983" alt="1_Ip_Config" src="https://github.com/user-attachments/assets/4cb9b3d3-738e-41f8-bccf-4da68fa63434" />


### Step 2: Install the AD DS Role

- Open **Server Manager**
- Select **Add Roles and Features**
- Choose **Role-based or feature-based installation**
- Select the local server, **DC01**
- Under **Server Roles**, select **Active Directory Domain Services**
- Click **Add Features** when prompted
- Continue through the wizard and select **Install**

This step installs the Windows Server role required to support Active Directory in the environment.

<img width="1920" height="983" alt="2_Add Roles and Features" src="https://github.com/user-attachments/assets/d9e25f0c-ce3a-4ee6-ad88-33520df15eda" />

<img width="1920" height="983" alt="2_Installation Type" src="https://github.com/user-attachments/assets/34e68472-e961-46d2-b815-a3777503f8ab" />

<img width="1920" height="983" alt="2_Server Roles" src="https://github.com/user-attachments/assets/d21e597e-b353-4f8a-b030-56e3c5a19615" />

<img width="1920" height="983" alt="2_Install" src="https://github.com/user-attachments/assets/072f6690-996e-43ac-ba98-d081130def75" />

<img width="1920" height="983" alt="2_Install" src="https://github.com/user-attachments/assets/97b62021-56ac-487d-9ff6-bec780b96833" />

### Step 3: Promote the Server to a Domain Controller

- After the AD DS role installation finishes, open **Server Manager**
- Select the notification flag
- Click **Promote this server to a domain controller**
- The Active Directory Domain Services Configuration Wizard will open

This step begins the process of configuring the server as a Domain Controller.

<img width="1920" height="983" alt="3_Promote Domain" src="https://github.com/user-attachments/assets/0e165c92-c72f-489f-a9ff-130edab676d3" />

### Step 4: Create a New Active Directory Forest

- Under **Deployment Configuration**, select **Add a new forest**
- Enter the root domain name: **DanLab.com**
- Click **Next** to continue

A forest is the highest-level structure in Active Directory. It contains one or more domains that share a common directory structure and configuration.

<img width="1920" height="983" alt="3_New Forest" src="https://github.com/user-attachments/assets/94e771d7-1452-44e6-9c83-2c6844e627cc" />

### Step 5: Configure Domain Controller Options

- Keep **DNS Server** selected
- Keep **Global Catalog (GC)** selected
- Leave **Read Only Domain Controller (RODC)** unchecked
- Configure the DRSM password 
- Continue through the wizard
- Select **Install** to begin the promotion process
- Allow the server to restart automatically
   
DNS allows domain devices to locate Active Directory services, while the Global Catalog helps users and services search directory information across the forest.

<img width="1920" height="983" alt="3_Add Password" src="https://github.com/user-attachments/assets/a4390d95-183b-493e-9668-412b6cded165" />

<img width="1920" height="983" alt="3_Install" src="https://github.com/user-attachments/assets/56a6bb48-ce15-4f08-aac7-028f001361d1" />

### Step 7: Restart and Verify the Configuration

- Sign in after the server restarts
- Open **Server Manager**
- Navigate to **Local Server**
- Verify the computer name and domain information
- Confirm that the server is configured with the correct IP address

The following configuration should be visible:

- Computer name: **DC01**
- Domain: **DanLab.com**
- IPv4 address: **172.16.0.1**

<img width="1920" height="983" alt="4_Verify Configuration" src="https://github.com/user-attachments/assets/90c87e8a-9ef3-4af9-aaa0-a18f813922fc" />

## Expected Outcome

At the end of this lab:

- The Windows Server virtual machine has a static IP address
- The Active Directory Domain Services role is installed
- The server is promoted to a Domain Controller
- A new Active Directory forest named **DanLab.com** is created
- The environment is ready for domain user and client management

## Common Issues and Troubleshooting

### Issue 1: Static IP Configuration Problems

Possible causes:

- Incorrect IPv4 settings
- Wrong network adapter selected
- DNS server address configured incorrectly

### Issue 2: AD DS Role Installation Problems

Possible causes:

- Required server features are unavailable
- Installation was interrupted
- Incorrect server selected during installation

### Issue 3: Server Cannot Be Promoted to a Domain Controller

Possible causes:

- Static IP address is not configured
- DNS settings are incorrect
- AD DS role installation did not complete successfully

### Issue 4: Domain Configuration Validation Fails

Possible causes:

- Incorrect domain name configuration
- Network configuration problems
- DNS-related issues

## What I Learned

I learned how to prepare a Windows Server environment for Active Directory by configuring a static IP address, installing the AD DS role, and promoting the server to a Domain Controller.

This lab also helped me understand the relationship between Active Directory, DNS, forests, domains, and Global Catalog services when building a Windows domain environment.
