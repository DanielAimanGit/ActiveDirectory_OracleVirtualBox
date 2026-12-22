# Lab 07 - Delegate Administrative Control in Active Directory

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

This lab focuses on delegating administrative permissions to specific users and groups in an Active Directory environment.

The purpose of this lab is to demonstrate how administrators can delegate selected tasks to other domain users using the Delegation of Control Wizard, and verify that delegated permissions are working correctly.

## Scenario

An organization has successfully deployed its Active Directory Domain Controller and created organizational units for different departments.

As the IT administrator, I need to create an IT support account and assign it delegated administrative permissions over the `HR` organizational unit. I will then access Active Directory Users and Computers from a Windows client and verify the delegated permissions using the IT support account.

## Objectives

- Create an IT support user account and security groups.
- Assign the IT support account to the appropriate group.
- Delegate administrative permissions to an Active Directory group.
- Install Remote Server Administration Tools (RSAT) on a Windows client.
- Test delegated permissions using the IT support account.

## Administrative Workflow

### Step 1: Create the IT Support Account and Groups

- Sign in to the Windows Server.
- Open Active Directory Users and Computers.
- Navigate to the `IT` organizational unit.
- Create the `IT-Users` security group.
- Create a user account named `IT Support`.
- Create a security group named `Delegated Admins`.
- Add the `IT Support` account to the `Delegated Admins` group.

The IT support account and security groups are created to manage delegated administrative access within the Active Directory environment.

<img width="1920" height="983" alt="1_create group" src="https://github.com/user-attachments/assets/26e2490c-0ff5-4ef5-bfa6-addef804b60f" />

<img width="1920" height="983" alt="1_delegated admins" src="https://github.com/user-attachments/assets/ee154405-0d20-48d8-8c21-8c35c6f3e7ae" />

<img width="1920" height="983" alt="1_create user" src="https://github.com/user-attachments/assets/22d01a27-f486-4b1b-a011-a6c254e6df2a" />

<img width="1920" height="983" alt="1_apply group" src="https://github.com/user-attachments/assets/23a12258-3c6c-43ff-8272-6fc330c0b37c" />

### Step 2: Delegate Control to the HR Organizational Unit

- Open Active Directory Users and Computers.
- Right-click the `HR` organizational unit.
- Select Delegate Control.
- Add the `Delegated Admins` group.
- Select the appropriate administrative tasks.
- Complete the Delegation of Control Wizard.

The delegated permissions allow members of the `Delegated Admins` group to perform selected administrative tasks within the `HR` organizational unit without requiring full domain administrator privileges.

<img width="1920" height="983" alt="2_delegate control" src="https://github.com/user-attachments/assets/5f684a26-ae30-477e-a38f-a4b4bb3887bb" />

<img width="1920" height="983" alt="2_add group" src="https://github.com/user-attachments/assets/e488166d-b358-4d3c-9399-12aeb46d49c0" />

<img width="1920" height="983" alt="2_permission" src="https://github.com/user-attachments/assets/3fcc3bed-f978-4a7a-9192-81651d347f63" />

### Step 3: Install Remote Server Administration Tools

- Sign in to the Windows 11 client.
- Open Settings.
- Navigate to System.
- Select Optional Features.
- Open View Features.
- Find and install RSAT: Active Directory Domain Services and Lightweight Directory Services Tools.

RSAT allows administrators to manage Active Directory remotely from a Windows client without needing to perform administrative tasks directly on the Domain Controller.


<img width="1920" height="983" alt="3_admin account" src="https://github.com/user-attachments/assets/4de183f0-eef9-4820-83c8-628b2b6e103c" />

<img width="1920" height="983" alt="3_download Rsat" src="https://github.com/user-attachments/assets/75260aa1-0321-4c9b-bf5e-f7c0c72b19ea" />

### Step 4: Test Delegated Administrative Permissions

- Open Windows Tools on the Windows client.
- Launch Active Directory Users and Computers.
- Sign in using the `IT Support` domain account.
- Navigate to the `HR` organizational unit.
- Create a test user account.
- Attempt to delete a group without the required permissions.
- Verify the access denied message.

The IT support account can perform the delegated administrative tasks within the `HR` organizational unit but cannot perform actions outside the permissions assigned to it.

<img width="1920" height="983" alt="4_it support account" src="https://github.com/user-attachments/assets/a44b7382-25ff-416e-a2ec-30d76c67b4cb" />

<img width="1920" height="983" alt="4_windows tool" src="https://github.com/user-attachments/assets/2be9ae23-2654-471b-9798-24518c1539b4" />

<img width="1920" height="983" alt="4_create account" src="https://github.com/user-attachments/assets/5fd4ed5e-4750-42fc-a1d8-e90c9ff9335a" />

<img width="1920" height="983" alt="4_delete group test" src="https://github.com/user-attachments/assets/5e05c070-cdbc-4b7a-a926-4bc41843a01f" />

## Expected Outcome

- The `IT Support` account is created and added to the `Delegated Admins` group.
- The `Delegated Admins` group is assigned administrative permissions over the `HR` organizational unit.
- RSAT is installed on the Windows client.
- The IT support account successfully performs delegated administrative tasks.
- Actions outside the assigned permissions are restricted.

## Common Issues and Troubleshooting

### Issue 1: The Delegated Admins Group Cannot Be Added

Possible causes:
- The group name was entered incorrectly.
- The group does not exist in Active Directory.
- The wrong domain was selected.

### Issue 2: Delegated Permissions Are Not Working

Possible causes:
- The delegation was configured on the wrong organizational unit.
- The IT support account is not a member of the `Delegated Admins` group.
- The required administrative tasks were not selected.

### Issue 3: Active Directory Users and Computers Cannot Be Opened on the Client

Possible causes:
- RSAT has not been installed.
- The Active Directory tools were not selected during installation.
- The Windows client cannot communicate with the Domain Controller.

### Issue 4: The IT Support Account Cannot Perform Administrative Tasks

Possible causes:
- The account is not using the correct domain credentials.
- The account does not have the required delegated permissions.
- The task is outside the scope of the delegated organizational unit.

## What I Learned

This lab helped me understand how to delegate administrative control in Active Directory using security groups and the Delegation of Control Wizard. I learned how to assign specific administrative permissions to an IT support account without granting full domain administrator privileges.

I also learned how to install RSAT on a Windows client and use Active Directory Users and Computers to manage domain resources remotely. Testing the account helped me understand how delegated permissions restrict administrative actions according to the assigned privileges.
