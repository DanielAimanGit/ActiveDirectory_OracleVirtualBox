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

### Step 1: Open Group Policy Management

- Sign in to the Windows Server.
- Open Server Manager.
- Select Tools.
- Open Group Policy Management.

Group Policy Management is used to create, manage, and configure Group Policy Objects within the Active Directory environment.

<img width="1920" height="983" alt="1_Tools Gp" src="https://github.com/user-attachments/assets/00f9e869-ab2b-4006-8241-14fc0fbcc001" />

### Step 2: Create and Link a Group Policy Object

- Navigate to the `danlab.com` domain.
- Right-click the `HR` organizational unit.
- Select Create a GPO in this domain, and Link it here.
- Enter `Invoice Map` as the GPO name.
- Click OK to create the GPO.

The `Invoice Map` GPO is created and linked to the `HR` organizational unit so that the policy can apply to users within that organizational unit.

<img width="1920" height="983" alt="1_create Gp" src="https://github.com/user-attachments/assets/e2c78115-f925-45f2-9cd5-e0d7c5131438" />

<img width="1920" height="983" alt="1_map" src="https://github.com/user-attachments/assets/0bbc1c01-b0cd-4421-a804-722e2fbe4633" />

### Step 3: Edit the Group Policy Object

- Locate the `Invoice Map` GPO.
- Right-click the GPO and select Edit.
- Navigate to User Configuration.
- Open Preferences.
- Select Windows Settings.
- Open Drive Maps.

Drive Maps is located under Group Policy Preferences and allows administrators to configure network drives for domain users.

<img width="1920" height="983" alt="2_edit gpo" src="https://github.com/user-attachments/assets/a7dfe8c9-a748-4024-8c1e-f6e082b2f65c" />

<img width="1920" height="983" alt="2_drive map" src="https://github.com/user-attachments/assets/f52379b2-af6e-43ec-b6db-50c648daea1f" />

### Step 4: Create and Configure a Mapped Drive

- Right-click Drive Maps.
- Select New and choose Mapped Drive.
- Set the Action to Update.
- Enter the shared folder network path `\\DC01\Invoice`.
- Assign the drive letter `A:`.
- Apply the configuration.

The mapped drive configuration allows the shared `Invoice` folder to be automatically assigned to users receiving the Group Policy.

<img width="1920" height="983" alt="2_tabs" src="https://github.com/user-attachments/assets/11c73f47-b6c0-41d6-96b8-ffdf956c2433" />

<img width="1920" height="983" alt="2_tabs" src="https://github.com/user-attachments/assets/6291c8cc-d286-43b1-ac3b-dc3fdbd2720b" />

### Step 5: Verify the Mapped Drive

- Sign in to the Windows client using a domain account within the `HR` organizational unit.
- Open File Explorer.
- Navigate to This PC.
- Check the Network locations section.
- Verify that the mapped network drive appears.

The mapped network drive appears in File Explorer, confirming that the shared folder has been mapped on the Windows client.

<img width="1280" height="960" alt="3_check mapped drive" src="https://github.com/user-attachments/assets/50802ae1-c61b-4379-836a-1f7e3b88e91a" />

## Expected Outcome

- The `Invoice Map` GPO is created and linked to the `HR` organizational unit.
- Drive Maps is configured using Group Policy Preferences.
- The shared `Invoice` folder is assigned to drive letter `A:`.
- The mapped network drive appears on the Windows client.

## Common Issues and Troubleshooting

### Issue 1: The Mapped Drive Does Not Appear

Possible causes:
- The GPO is not linked to the correct organizational unit.
- The user account is outside the GPO scope.
- Group Policy has not been applied to the client.

### Issue 2: The Network Path Cannot Be Accessed

Possible causes:
- The network path is incorrect.
- The shared folder is unavailable.
- The Windows client cannot communicate with the server.

### Issue 3: The Mapped Drive Cannot Be Opened

Possible causes:
- The user does not have permission to access the shared folder.
- Share Permissions are incorrectly configured.
- NTFS Permissions do not allow access.

### Issue 4: The Mapped Drive Is Not Assigned Correctly

Possible causes:
- The wrong drive letter was selected.
- The mapped drive configuration is incorrect.
- Another drive is already using the assigned letter.

## What I Learned

This lab helped me understand how to create and link Group Policy Objects to organizational units in Active Directory. I learned how to configure Drive Maps using Group Policy Preferences to automatically assign shared network folders to domain users.

I also learned how to verify mapped network drives on a Windows client and understand how Group Policy simplifies the management of shared network resources.
