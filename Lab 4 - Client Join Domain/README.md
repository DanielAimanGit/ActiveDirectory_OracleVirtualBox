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
- Active Directory Domain Services (AD DS)
- Command Prompt
