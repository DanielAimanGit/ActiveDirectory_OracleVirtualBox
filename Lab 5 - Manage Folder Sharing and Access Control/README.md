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

