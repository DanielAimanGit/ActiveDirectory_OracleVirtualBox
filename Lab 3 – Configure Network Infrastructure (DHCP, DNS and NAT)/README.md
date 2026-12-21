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

This lab extends the existing Active Directory environment by configuring Routing and Remote Access (RAS), Network Address Translation (NAT), and the Dynamic Host Configuration Protocol (DHCP) on the domain controller, DC01.

RAS with NAT allows devices on the internal network to use the server's upstream network connection. DHCP automatically assigns IP configuration to client devices, including an IP address, subnet mask, and default gateway.

## Scenario

The lab environment uses two network interfaces on DC01. One interface connects to the upstream network, while the other connects to the internal lab network.

RAS is configured to use NAT so internal clients can access the upstream network through DC01. A DHCP scope is then created to assign addresses to devices on the internal network.
