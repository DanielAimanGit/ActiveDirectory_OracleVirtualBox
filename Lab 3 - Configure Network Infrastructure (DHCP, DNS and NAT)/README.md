# Lab 03 - Configure Routing, NAT and DHCP

## Table of Contents
- [Overview](#overview)
- [Scenario](#scenario)
- [Objectives](#objectives)
- [Tools and Services Used](#tools-and-services-used)
- [Network Configuration](#network-configuration)
- [Administrative Workflow](#administrative-workflow)
- [Expected Outcome](#expected-outcome)
- [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)
- [What I Learned](#what-i-learned)

## Overview

This lab extends the existing Active Directory environment by configuring Routing and Remote Access, Network Address Translation, and the Dynamic Host Configuration Protocol on the domain controller, DC01.

RAS with NAT allows devices on the internal network to use the server's upstream network connection. DHCP automatically assigns IP configuration to client devices, including an IP address, subnet mask, and default gateway.

## Scenario

The lab environment uses two network interfaces on DC01. One interface connects to the upstream network, while the other connects to the internal lab network.

RRAS is configured to use NAT so internal clients can access the upstream network through DC01. A DHCP scope is then created to assign addresses to devices on the internal network.

## Objectives

- Install the Remote Access role and the Routing role service.
- Configure RRAS with Network Address Translation (NAT).
- Select the correct upstream network interface for NAT.
- Install the DHCP Server role and its management tools.
- Create a DHCP scope for the internal network.
- Configure the DHCP scope's address range, subnet mask, and default gateway.
- Authorize the DHCP server in Active Directory.

## Tools and Services Used

- Windows Server 2025
- Oracle VirtualBox
- Server Manager
- Routing and Remote Access (RRAS)
- Network Address Translation (NAT)
- DHCP Server
- Active Directory Domain Services (AD DS)
- DHCP management console

## Network Configuration

The following values are visible in the lab screenshots:

- **Server:** `DC01.DanLab.com`
- **Upstream interface:** `Ethernet`
- **Upstream IPv4 address:** `10.0.2.15` (DHCP)
- **Internal interface:** `Ethernet 2`
- **Internal IPv4 address:** `172.16.0.1`
- **DHCP scope name:** `172.16.0.100-200`
- **DHCP start address:** `172.16.0.100`
- **DHCP end address:** `172.16.0.200`
- **Subnet mask:** `255.255.255.0` (`/24`)
- **Default gateway distributed by DHCP:** `172.16.0.1`

The internal network uses the private IPv4 range `172.16.0.0/24`. The DHCP address range provides IP addresses between `172.16.0.100` and `172.16.0.200` to client devices.

### Step 1: Install the Remote Access Role

- Open **Server Manager**.
- Select **Manage > Add Roles and Features**.
- Choose **Role-based or feature-based installation**.
- Select the local server, `DC01`.
- Select the **Remote Access** server role.
- Under Role Services, select **Routing**.
- Add the required features when prompted.
- Continue to the confirmation page and select **Install**.

The Remote Access role provides routing capabilities. The Routing role service is required for configuring RRAS and NAT.

<img width="1920" height="983" alt="1_Add roles and features" src="https://github.com/user-attachments/assets/c9ca41b9-430b-4ea4-924e-825d59683e7e" />

<img width="1920" height="983" alt="1_Installation type" src="https://github.com/user-attachments/assets/5a031694-4a35-4ee6-b4fb-b2c31e4eb6b1" />

<img width="1920" height="983" alt="1_Remote access" src="https://github.com/user-attachments/assets/9c1e209e-a2a9-483e-9657-2c00a778a88a" />

<img width="1920" height="983" alt="1_routing" src="https://github.com/user-attachments/assets/00722266-f69f-45f4-be4e-b5938cf38665" />

<img width="1920" height="983" alt="1_Install" src="https://github.com/user-attachments/assets/2ceae0ff-4525-4ba2-ba9c-8b58b4d7e0d1" />

### Step 2: Configure Routing and Remote Access with NAT

- Open **Server Manager > Tools > Routing and Remote Access**.
- Right-click the server name, `DC01`, and select **Configure and Enable Routing and Remote Access**.
- Select **Network address translation (NAT)**.
- Choose **Use this public interface to connect to the Internet**.
- Continue through the wizard and complete the configuration.

The NAT configuration allows internal network devices to share the server's external network connection.

The `Ethernet` interface is selected as the external connection, while `Ethernet 2` is used for the internal lab network.

<img width="1920" height="983" alt="2_tools" src="https://github.com/user-attachments/assets/dbbe6ea9-1905-46f6-97eb-a5cdf063b5ce" />

<img width="1920" height="983" alt="2_tabs" src="https://github.com/user-attachments/assets/953911ab-6262-4c3c-93bf-b6e9b41b95df" />

<img width="1920" height="983" alt="2_Nat Configuration" src="https://github.com/user-attachments/assets/eccb3b1e-7ffc-4b02-a49a-7d7f40f80d6c" />

<img width="1920" height="983" alt="2_internet connection" src="https://github.com/user-attachments/assets/9760cf75-b4d8-405c-a987-d6c98266ecf1" />

<img width="1920" height="983" alt="2_Finish" src="https://github.com/user-attachments/assets/c8a809f6-5ebc-43cd-bf6e-3b435f6538d8" />

### Step 3: Install the DHCP Server Role

- Open **Server Manager**.
- Select **Manage > Add Roles and Features**.
- Choose **Role-based or feature-based installation**.
- Select the local server, `DC01`.
- Select the **DHCP Server** role.
- Add the required DHCP management tools when prompted.
- Continue to the confirmation page and select **Install**.

The DHCP Server role allows the server to automatically assign IP addresses and network configuration to client devices.

<img width="1920" height="983" alt="3_add roles dhcp" src="https://github.com/user-attachments/assets/a94a49e8-afc0-46ca-aaac-0244c50cc373" />

<img width="1920" height="983" alt="3_dhcp server" src="https://github.com/user-attachments/assets/a5011074-f78e-4422-b8f7-e7260384e86d" />

<img width="1920" height="983" alt="3_install" src="https://github.com/user-attachments/assets/7d1c8251-c17d-49b0-8ba1-dc552fe41ced" />

### Step 4: Open DHCP Management and Create a Scope

- Open **Server Manager > Tools > DHCP**.
- Expand the DHCP server, `dc01.danlab.com`.
- Right-click **IPv4** and select **New Scope**.
- Enter `172.16.0.100-200` as the scope name.
- Set the start IP address to `172.16.0.100`.
- Set the end IP address to `172.16.0.200`.
- Set the subnet mask to `255.255.255.0`.
- Continue to the lease duration page.

A DHCP scope defines the range of IP addresses that the DHCP server can distribute to client devices.

<img width="1920" height="983" alt="4_dchp tools" src="https://github.com/user-attachments/assets/dca7a2ad-6cf7-49ab-9d45-f7febb472d63" />

<img width="1920" height="983" alt="4_New Scope" src="https://github.com/user-attachments/assets/531f54ce-aff2-4fb8-94c9-d2903df39f38" />

<img width="1920" height="983" alt="4_Scope name" src="https://github.com/user-attachments/assets/29278c7c-356b-4351-902f-cc3035f28ce9" />

<img width="1920" height="983" alt="4_Ip Address Range" src="https://github.com/user-attachments/assets/1063c0a0-298b-4162-98e0-33b6f0fd0eac" />

<img width="1920" height="983" alt="4_lease Duration" src="https://github.com/user-attachments/assets/009774d8-9db2-4d9e-9385-7b343a5d75f6" />

### Step 5: Configure DHCP Scope Options

- Select **Yes, I want to configure these options now**.
- On the **Router (Default Gateway)** page, enter `172.16.0.1`.
- Select **Add** to include the address in the list.
- Continue through the remaining wizard pages.
- Complete the New Scope Wizard.

The default gateway tells client devices where to send traffic when communicating with devices outside their local network.

<img width="1920" height="983" alt="4_Dhcp options" src="https://github.com/user-attachments/assets/02b55838-efa9-42f1-9486-9d5cfd70764e" />

<img width="1920" height="983" alt="4_Add Ip Address" src="https://github.com/user-attachments/assets/1d801faa-062a-4c0c-b7cc-e3efbc953438" />

<img width="1920" height="983" alt="4_Finish" src="https://github.com/user-attachments/assets/97d8ba5f-e064-430d-b916-a502c3febf19" />

### Step 6: Authorize the DHCP Server

- In the DHCP console, right-click the server name, `dc01.danlab.com`.
- Select **Authorize**.
- Right-click the server again and select **Refresh**.
- Check that the server displays an authorized status.

DHCP authorization is required in an Active Directory environment. It prevents unauthorized DHCP servers from distributing IP addresses on the domain network.

If the DHCP server has already been authorized, there is no need to authorize it again.

<img width="1920" height="983" alt="4_Authorize and refresh" src="https://github.com/user-attachments/assets/0ad3c459-0593-4c86-8199-806c844395fc" />

## Expected Outcome

- The Remote Access role and Routing role service are installed on DC01.
- RRAS is configured using Network Address Translation (NAT).
- The `Ethernet` interface is selected as the external network connection.
- The DHCP Server role and management tools are installed.
- A DHCP scope is created using the range `172.16.0.100` to `172.16.0.200`.
- The subnet mask is configured as `255.255.255.0`.
- The default gateway is configured as `172.16.0.1`.
- The DHCP server is authorized in Active Directory.

## Common Issues and Troubleshooting

### Issue 1: Client Does Not Receive an IP Address

Possible causes:
- The DHCP server has not been authorized.
- The DHCP scope is inactive.
- The DHCP Server service is not running.
- The client is connected to the wrong VirtualBox network.

Check the DHCP server authorization status, scope activation, service status, and client network adapter configuration.

### Issue 2: Client Receives an IP Address but Cannot Access the Internet

Possible causes:
- NAT is configured on the wrong network interface.
- The external interface does not have an upstream connection.
- The client has an incorrect default gateway.
- RRAS is not running correctly.

Check that `Ethernet` is selected as the external interface and that the client receives `172.16.0.1` as its default gateway.

### Issue 3: Client Cannot Locate the Active Directory Domain

Possible causes:
- The DHCP scope provides an incorrect DNS server address.
- The DNS domain name is missing or incorrect.
- The client is using an external DNS server instead of the domain controller.

Check that the client uses `172.16.0.1` as its DNS server and that the DNS domain name is `DanLab.com`.

---

## What I Learned

This lab helped me understand how routing, NAT, and DHCP work together in a network environment.

I learned that RRAS provides routing capabilities, while NAT allows multiple internal devices to share an external network connection. DHCP simplifies network administration by automatically assigning IP addresses and other network settings to client devices.

I also learned that a DHCP server in an Active Directory environment needs to be authorized before it can distribute IP addresses. In addition, DHCP scope options are important because they provide clients with the correct default gateway and DNS server.

These configurations are important for managing client connectivity and providing network services in a domain environment.
