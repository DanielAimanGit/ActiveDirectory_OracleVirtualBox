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
