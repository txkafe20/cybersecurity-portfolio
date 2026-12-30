# Lab 1: Active Directory Home Lab

## Overview
In this lab, I built an isolated Active Directory (AD) environment inside Oracle VirtualBox to practice core Windows system administration and identity management tasks. I configured a Domain Controller, joined a Windows 10 client to the domain, and used PowerShell to automate creating multiple user accounts.

## Objective
- Build a functional Windows domain environment in a safe, virtualized home lab.
- Practice installing and configuring Active Directory Domain Services (AD DS).
- Automate repetitive user account creation using PowerShell instead of manual entry.
- Verify that a client workstation can join the domain and authenticate with newly created accounts.

## Tools & Environment
- **Hypervisor:** Oracle VirtualBox
- **Domain Controller:** Windows Server 2019
- **Client Machine:** Windows 10 VM
- **Automation:** Windows PowerShell / PowerShell ISE

## Steps Taken

### 1. Virtual Lab Setup
- Created two virtual machines in Oracle VirtualBox: one running **Windows Server 2019** (to act as the Domain Controller) and one running **Windows 10** (to act as a domain workstation).
- Configured internal/host-only networking so the client VM could communicate directly with the Domain Controller without affecting my home network.

### 2. Active Directory Domain Services (AD DS)
- Installed the **Active Directory Domain Services** role on Windows Server 2019 via Server Manager.
- Promoted the server to a Domain Controller, establishing a new local domain forest.
- Organized the domain structure using **Organizational Units (OUs)** to keep accounts easy to manage.

### 3. Automated User Provisioning with PowerShell
- Prepared a text file containing sample test user names (`names.txt`) and PowerShell provisioning scripts (`1_CREATE_USERS.ps1` and `Generate-Names-Create-Users.ps1`).
- Adjusted the session execution policy in PowerShell ISE (`Set-ExecutionPolicy Unrestricted -Scope Process`) to run the local lab scripts safely for that session only.
- Executed the script to automatically generate multiple Active Directory user accounts in bulk.

### 4. Client Join & Verification
- Pointed the Windows 10 VM's DNS settings to the Windows Server 2019 Domain Controller IP address.
- Joined the Windows 10 VM to the Active Directory domain and restarted the machine.
- Logged into the Windows 10 client using one of the newly provisioned Active Directory accounts to verify authentication worked.

## What I Learned
- **DNS matters in AD:** A Windows client cannot find or join a domain unless its DNS is pointed to the Domain Controller.
- **Automation saves time and reduces errors:** Creating users one by one in the GUI is slow and error-prone; PowerShell makes onboarding consistent and repeatable.
- **Safe scripting practices:** Scoping `Set-ExecutionPolicy` to `-Scope Process` limits the policy change to the current PowerShell window instead of leaving the whole system relaxed.

## Screenshots

### Domain Controller & AD Users and Computers
![Active Directory Users and Computers](./screenshots/01-ad-users-and-computers.png)

### PowerShell Bulk User Provisioning
![PowerShell User Creation](./screenshots/02-powershell-script-output.png)

### Windows 10 Client Joined to Domain
![Windows 10 Domain Login](./screenshots/03-win10-domain-login.png)
