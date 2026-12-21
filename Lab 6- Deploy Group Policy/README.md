# Lab 06 - Map a Shared Folder Using Group Policy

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

This lab focuses on mapping a shared network folder using Group Policy.

The purpose of this lab is to demonstrate how administrators can create a Group Policy Object (GPO) and use Drive Maps preferences to automatically map a shared folder for domain users.

## Scenario

An organization has successfully deployed its Active Directory Domain Controller and configured a shared folder on the server.

As the IT administrator, I need to create a Group Policy Object and link it to the HR organizational unit. I will configure Drive Maps to map the shared `Invoice` folder and verify that the mapped drive appears on the Windows client.

## Objectives

- Open Group Policy Management.
- Create and link a GPO to an organizational unit.
- Configure Drive Maps using Group Policy Preferences.
- Assign a network path and drive letter.
- Verify the mapped drive on a Windows client.

## Tools and Services Used

- Windows Server
- Windows 11 Client
- Oracle VirtualBox
- Server Manager
- Group Policy Management
- Active Directory Domain Services (AD DS)
- Group Policy Preferences
- File Explorer
