# Active Directory Lab Environment

## Overview

This repository documents a hands-on Active Directory environment built using Oracle VirtualBox. It covers the setup and administration of a Windows domain, from deploying the first Domain Controller to managing users, network resources, access permissions, and administrative policies.

## Lab Contents

| Lab | Topic | Summary |
|---|---|---|
| [Lab 01]([[./Lab%201%20-%20Install%20AD%20DS/README.md](https://github.com/DanielAimanGit/ActiveDirectory_OracleVirtualBox/tree/main/Lab%201%20-%20Install%20AD%20DS)](https://github.com/DanielAimanGit/ActiveDirectory_OracleVirtualBox/tree/b273c4f51d59f29d9166ed398b28844977364555/Lab%201%20-%20Install%20AD%20DS)) | Install Active Directory Domain Services | Configure the server, install AD DS, and create the domain forest. |
| [Lab 02]([./Lab%202%20-%20Users,%20Group,%20OU/README.md](https://github.com/DanielAimanGit/ActiveDirectory_OracleVirtualBox/tree/main/Lab%202%20-%20Users%2C%20Group%2C%20OU)) | Create Users, Groups, and OUs | Organize the domain with Organizational Units, security groups, and user accounts. |
| [Lab 03]([./Lab%203%20-%20Configure%20Network%20Infrastructure%20%28DHCP,%20DNS%20and%20NAT%29/README.md](https://github.com/DanielAimanGit/ActiveDirectory_OracleVirtualBox/tree/main/Lab%203%20-%20Configure%20Network%20Infrastructure%20(DHCP%2C%20DNS%20and%20NAT))) | Configure Network Infrastructure | Set up network services, including DHCP and Routing and Remote Access with NAT. |
| [Lab 04](./Lab%204%20-%20Client%20Join%20Domain/README.mdhttps://github.com/DanielAimanGit/ActiveDirectory_OracleVirtualBox/tree/main/Lab%204%20-%20Client%20Join%20Domain) | Join a Windows Client to the Domain | Connect a Windows 11 client to the Active Directory domain and verify domain sign-in. |
| [Lab 05]([./Lab%205%20-%20Manage%20Folder%20Sharing%20and%20Access%20Control/README.md](https://github.com/DanielAimanGit/ActiveDirectory_OracleVirtualBox/tree/main/Lab%205%20-%20Manage%20Folder%20Sharing%20and%20Access%20Control)) | Manage Folder Sharing and Access Control | Configure shared folder and NTFS permissions, then test access with domain accounts. |
| [Lab 06]([./Lab%206%20-%20Deploy%20Group%20Policy/README.md](https://github.com/DanielAimanGit/ActiveDirectory_OracleVirtualBox/tree/main/Lab%206%20-%20Deploy%20Group%20Policy)) | Deploy Group Policy | Use a Group Policy Object (GPO) to automatically map a shared network drive. |
| [Lab 07]([./Lab%207%20-%20Delegated%20Access%20Control/README.md](https://github.com/DanielAimanGit/ActiveDirectory_OracleVirtualBox/tree/main/Lab%207%20-%20Delegated%20Access%20Control)) | Delegate Administrative Control | Delegate selected permissions to an IT support group and verify access from a client. |

## Environment

- **Virtualization:** Oracle VirtualBox
- **Server:** Windows Server 2025 (`DC01`)
- **Client:** Windows 11 Pro (`CLIENT001`)
- **Domain:** `DanLab.com`
- **Services and tools:** Active Directory Domain Services (AD DS), DNS, DHCP, RRAS/NAT, Group Policy Management, and Remote Server Administration Tools (RSAT)

## Repository Structure

Each lab has its own folder containing a `README.md` with the lab documentation and a `Screenshots` folder showing the configuration and verification steps.

## Getting Started

Start with **Lab 01** and continue through the labs in numerical order. Each lab builds on the Active Directory environment established in the previous labs.
