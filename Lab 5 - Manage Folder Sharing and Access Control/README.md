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

## Administrative Workflow

### Step 1: Open the Invoice Folder Properties

- Sign in to the Windows Server.
- Open **File Explorer**.
- Navigate to the `Invoice` folder.
- Right-click the folder and select **Properties**.
- Open the **Sharing** tab.

The `Invoice` folder will be used as the shared folder for this lab.

<img width="1920" height="983" alt="1_Invoice file" src="https://github.com/user-attachments/assets/7655c01e-130c-49bd-b221-855ba172bb89" />

<img width="1920" height="983" alt="1_Properties" src="https://github.com/user-attachments/assets/c2042cf7-d27b-4aa9-b26d-b1e6b907f04b" />

### Step 2: Configure Share Permissions

- Open **Advanced Sharing**.
- Enable **Share this folder**.
- Open the Share Permissions settings.
- Add the Active Directory group `HR-Users`.
- Assign **Change** and **Read** permissions.
- Apply the changes.

Share Permissions determine the level of access users have when accessing the folder over the network.

<img width="1920" height="983" alt="1_sharing tab" src="https://github.com/user-attachments/assets/63cab396-ce8f-4fc2-8d25-a9142a0f77a3" />

<img width="1920" height="983" alt="1_add hr users group" src="https://github.com/user-attachments/assets/241d7635-c5fe-4105-9c5c-be59dd839c82" />

<img width="1920" height="983" alt="1_permission and apply" src="https://github.com/user-attachments/assets/51bd3b2e-89ad-478f-9e77-e461af8eee38" />

### Step 3: Configure NTFS Permissions

- Open the **Security** tab in the folder Properties.
- Select **Edit** to modify the permissions.
- Add the Active Directory group `HR-Users`.
- Assign **Modify** permission.
- Apply the changes.

NTFS Permissions control access to the folder and its contents. The `HR-Users` group is granted Modify permission to manage the shared folder contents.

<img width="1920" height="983" alt="2_Security tab" src="https://github.com/user-attachments/assets/0bc52688-e78e-4ace-bb2b-28dfafa841b8" />

<img width="1920" height="983" alt="2_add hr users group" src="https://github.com/user-attachments/assets/8ffefeb8-5be7-4b62-b2ea-bba461e59028" />

<img width="1920" height="983" alt="2_set permission and apply" src="https://github.com/user-attachments/assets/a019eec3-e5ef-472f-bdf1-6337426dcd70" />



