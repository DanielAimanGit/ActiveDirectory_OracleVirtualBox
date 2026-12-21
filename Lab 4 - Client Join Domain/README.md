# Lab 04 - Join a Windows Client to an Active Directory Domain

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

This lab focuses on joining a Windows 11 client computer to an existing Active Directory domain.

The purpose of this lab is to demonstrate how administrators can connect client computers to a domain, authenticate using domain credentials, and verify domain membership using Command Prompt.

## Scenario

An organization has successfully deployed its Active Directory Domain Controller and created domain user accounts.

As the IT administrator, I need to connect a Windows 11 client computer to the existing `danlab.com` domain. After joining the domain, I will sign in using an existing domain user account and verify the domain authentication.

## Objectives

- Open the Windows computer name and domain membership settings
- Identify the client computer before joining the domain
- Change the computer's membership from a workgroup to the `danlab.com` domain
- Authenticate the domain join using an authorized domain account
- Restart the client computer after joining the domain
- Sign in using an existing domain user account.
- Verify the domain account using Command Prompt.
  
## Tools and Services Used

- Windows 11 Pro
- Oracle VirtualBox
- Windows Settings
- System Properties
- Command Prompt

## Administrative Workflow

### Step 1: Open Advanced System Settings

- Sign in to the Windows 11 client computer.
- Open the **Power User menu** by right-clicking the Start button or pressing **Windows + X**.
- Select **System**.
- From the System page, open **Advanced system settings**.
- In the System Properties window, select the **Computer Name** tab.

The Computer Name tab displays the computer name and its current workgroup or domain membership. The client computer is initially shown as a member of `WORKGROUP`.

<img width="1920" height="983" alt="1_system" src="https://github.com/user-attachments/assets/ce9996f9-81ed-4817-a20f-3c705f5d01f4" />

<img width="1920" height="983" alt="1_advance system setting" src="https://github.com/user-attachments/assets/504ccaca-afcd-4041-83c4-8c88c306cdcb" />

<img width="1920" height="983" alt="1_computer name change" src="https://github.com/user-attachments/assets/784514a3-f6b7-4c82-84f0-da4de8f3c8fe" />

### Step 2: Change the Computer's Domain Membership

- On the **Computer Name** tab, select **Change**.
- In the Computer Name/Domain Changes window, keep the existing computer name as `CLIENT001`.
- Under **Member of**, select **Domain**.
- Enter `danlab.com`.
- Select **OK** to continue.
- When the Windows Security prompt appears, enter the username and password of an account that is permitted to join computers to the domain.
- When Windows indicates that a restart is required, select **Restart Now**.
- Allow the client computer to restart completely.
  
Joining the domain changes the computer's membership from a workgroup to the selected Active Directory domain.

<img width="1920" height="983" alt="1_name and domain" src="https://github.com/user-attachments/assets/71dccd53-1812-4a32-9cfa-7cb42ad011d2" />

<img width="1920" height="983" alt="2_add using permitted account" src="https://github.com/user-attachments/assets/05490625-7cf2-437e-978b-e3ba351b00db" />

<img width="1920" height="983" alt="2_completed" src="https://github.com/user-attachments/assets/34dfb358-fba0-41c4-a7a1-25b25faef9c8" />

<img width="1920" height="983" alt="2_restart" src="https://github.com/user-attachments/assets/c9e42884-8aa7-477c-bf8e-ae15e20ecc21" />

### Step 3: Sign In with an Existing Domain Account

- Wait for the Windows sign-in screen to appear.
- Select **Other user** if the domain account option is not already displayed.
- Enter the existing domain user's credentials.
- Use the domain account shown in the lab: `daniel@danlab.com`.
- Sign in and wait for the Windows desktop to load.

A domain user account is different from a local account on the client computer. Signing in with the domain account allows the client to authenticate against Active Directory.

<img width="1920" height="983" alt="3_log in with existing account" src="https://github.com/user-attachments/assets/572b4980-51a1-4be9-add5-ac1529155c31" />

### Step 4: Verify the Domain Sign-In

- Open **Command Prompt** on the client computer.
- Enter the following command:
- Press **Enter**.
- Check the returned account identity.

The `whoami` command displays the account currently being used by the Windows session. The result `danlab\daniel` confirms that the user is signed in using the domain account rather than a local client account.

<img width="1920" height="983" alt="3_verify" src="https://github.com/user-attachments/assets/b0c381bb-975d-45c6-8c5b-3beea761f1a3" />

## Expected Outcome

- The Windows 11 Pro client computer is identified as `CLIENT001`.
- The client's membership is changed from `WORKGROUP` to the `danlab.com` domain.
- Windows displays a welcome message confirming successful domain membership.
- The client computer is restarted after joining the domain.
- The user successfully signs in using the existing domain account `daniel@danlab.com`.
- Running the `whoami` command returns `danlab\daniel`.

## Common Issues and Troubleshooting

### Issue 1: The Client Cannot Find the Domain

Possible causes:
- The client is not connected to the correct VirtualBox network.
- The client cannot communicate with the domain controller.
- The client is using an incorrect DNS server.
- The domain name was entered incorrectly.

### Issue 2: The Domain Join Credentials Are Rejected

Possible causes:
- The username or password is incorrect.
- The account does not have permission to join computers to the domain.
- The username is entered in an incorrect format.

### Issue 3: The Domain Join Succeeds but Domain Sign-In Fails

Possible causes:
- The username or password entered at sign-in is incorrect.
- The domain user account is disabled or locked.
- The client cannot communicate with a domain controller.
- A local account was selected instead of the domain account.

## What I Learned

This lab helped me understand how to join a Windows client computer to an existing Active Directory domain. I learned how to access the computer's domain membership settings, enter the domain name and authorize the domain join using an account with the required permissions.
