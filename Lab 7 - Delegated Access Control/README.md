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
