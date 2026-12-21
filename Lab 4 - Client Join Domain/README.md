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

