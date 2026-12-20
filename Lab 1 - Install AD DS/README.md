# Lab 01 - Install Active Directory Domain Services

## Table of Contents
- [Overview](#overview)
- [Scenario](#scenario)
- [Objectives](#objectives)
- [Tools and Services Used](#tools-and-services-used)
- [Administrative Workflow](#administrative-workflow)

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

  - IP address: **170.16.0.1**
  - Subnet mask: **255.255.255.0**
  - Default gateway: **Leave blank**
  - Preferred DNS server: **127.0.0.1**
    
A Domain Controller should use a static IP address to maintain consistent network communication and DNS registration.

<img width="1920" height="983" alt="1_Ethernet" src="https://github.com/user-attachments/assets/8d93435f-e733-4a3e-a87d-278d1ed100a3" />

<img width="1920" height="983" alt="1_Ethernet Properties" src="https://github.com/user-attachments/assets/96da5087-f44c-4ded-bb71-e5ef7d6cf2f4" />

<img width="1920" height="983" alt="1_IPv4 Properties" src="https://github.com/user-attachments/assets/ccee4154-6977-4789-bdd9-0871bbd239e6" />

<img width="1920" height="983" alt="1_Ip_Config" src="https://github.com/user-attachments/assets/8bd473e6-130f-44ff-8f28-80a3d9b0ab4d" />

