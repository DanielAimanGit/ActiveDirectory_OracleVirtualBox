# Lab 5 - Manage Folder Sharing and Access Control

## Table of Contents
- [Overview](#overview)
- [Scenario](#scenario)
- [Objectives](#objectives)
- [Tools and Services Used](#tools-and-services-used)
- [Administrative Workflow](#administrative-workflow)
- [Expected Outcome](#expected-outcome)
- [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)
- [What I Learned](#what-i-learned)

---

## Overview

This lab focuses on configuring shared folder permissions and NTFS permissions in an existing Active Directory.

NTFS permissions are then configured through the Security tab to allow the `HR-Users` group to modify the folder contents.

After configuring the permissions, two different domain accounts are used to test access to the shared folder. The permitted account successfully creates a folder, while another account is unable to rename it because it does not have the required permission.

## Scenario

An organization has successfully deployed its Active Directory Domain Controller and created the necessary domain user accounts and security groups.

As the IT administrator, I need to configure a shared folder on the Windows Server and manage access using Share Permissions and NTFS Permissions. I will grant the `HR-Users` group the required permissions and test folder access using different domain user accounts to verify that access is properly controlled.

## Objectives

- Configure a folder for network sharing.
- Assign Share Permissions to an Active Directory group.
- Configure NTFS permissions for the shared folder.
- Test shared folder access using domain user accounts.
- Verify that folder access is restricted according to the assigned permissions.

## Tools and Services Used

- Windows Server 2025
- Windows 11 Client
- Oracle VirtualBox
- File Explorer
- Advanced Sharing
- Share Permissions
- NTFS Permissions
- Active Directory Domain Services (AD DS)
