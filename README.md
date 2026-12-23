# Active Directory Lab 

A hands-on IT infrastructure lab focused on **Active Directory administration, Windows Server 2022, network services, Group Policy, file sharing, PowerShell automation, and IT Service Desk operations**.

This project simulates a small corporate environment where users, departments, network resources, and IT support requests are centrally managed through an Active Directory domain.

The lab was built using Oracle VirtualBox, Windows Server 2022, and Windows 11 Pro virtual machines.

---

## Project Objectives

The main objective of this project is to build and document a functional Windows Server infrastructure while practicing common System Administrator and IT Support tasks.

Key objectives:

- Deploy and configure a Windows Server 2022 Domain Controller.
- Create and manage an Active Directory domain.
- Organize users, groups, and Organizational Units (OUs).
- Configure a secondary Domain Controller and Active Directory replication.
- Implement DHCP, DHCP Failover, RRAS, and NAT.
- Configure Group Policy Objects (GPOs).
- Deploy centralized SMB shared folders and NTFS permissions.
- Automate administrative tasks using PowerShell.
- Simulate IT Service Desk requests and resolve common support incidents.

---

##  Lab Architecture

The environment consists of Windows Server and Windows 11 virtual machines running in Oracle VirtualBox.


### Network Design

The lab uses two VirtualBox network interfaces on DC-01:

- **WAN:** VirtualBox NAT network for external connectivity.
- **LAN:** Internal Network for communication between domain controllers and Windows clients.


DC-01 provides routing and NAT services for the internal network.

![](./Attachments/7.png)

---

##  Infrastructure Components

|Server|Main Roles|
|---|---|
|DC-01|Active Directory, DNS, DHCP, RRAS, NAT, File Server|
|DC-02|Additional Domain Controller, DNS, AD Replication|
|Windows 11 Clients|Domain-joined workstations|

---

## 📂 Project Structure

```
Active-Directory-Lab/
│
├── README.md
│
├── 01-Jira-Ticket-System/
│   ├── 01-Setup/
│   └── 02-Resolved-Tickets/
│
├── 02-Windows-Server-&-Active-Directory/
│   ├── 01-Setup/
│   ├── 02-Structure/
│   └── 03-Replication-DC02/
│
├── 03-Network-Services/
│   ├── 01-DHCP-Server/
│   ├── 02-DHCP-FailOver/
│   └── 03-RRAS-&-NAT/
│
├── 04-Group-Policy/
│   └── 01-Policies/
│
├── 05-File-Services/
│   └── 01-File-Server/
│
├── 06-Powershell/
│   └── 01-Move-Disabled-Accounts/
```

---

## Project Documentation

### 01. Jira Ticket System

Documentation of the ticketing system used to simulate a corporate IT Service Desk environment.

- **Setup:** Ticketing portal configuration and user access.

- **Resolved Tickets:** Four support cases involving account creation, password reset, department transfer, and account deactivation.


### 02.  Windows Server & Active Directory

Deployment and administration of the Windows Server infrastructure.

- **Setup:** Windows Server 2022 installation and Active Directory Domain Services configuration.

- **Structure:** Organizational Units, users, security groups, and domain organization.

- **Replication DC02:** Additional Domain Controller configuration and Active Directory replication.


### 03.  Network Services

Configuration of network services required by the corporate environment.

- **DHCP Server:** IP address allocation and scope configuration.

- **DHCP Failover:** DHCP redundancy between DC-01 and DC-02.

- **RRAS & NAT:** Routing and internet connectivity for internal clients.


### 04.  Group Policy

Centralized security and configuration policies applied to domain users and workstations.

Implemented policies:

- `DisabledCmd` – Restricts Command Prompt access.

- `DisablePowershell` – Restricts PowerShell access.

- `PowershellLogs` – Enables PowerShell activity logging.

- `ScreenLock` – Configures automatic workstation locking.


### 05.  File Services

Centralized file sharing and departmental resource access.

- SMB shared folders for IT, HR, and Sales.

- NTFS folder permissions.

- Access management through Active Directory security groups.

- Network drive mapping through Group Policy.


### 06.  PowerShell Automation

PowerShell scripts used to automate Active Directory administration tasks.

- **Move Disabled Accounts:** Identifies disabled user accounts and moves them into the centralized `Disabled Accounts` OU.


---

##  IT Support Scenarios

The Service Desk section includes four practical support scenarios:

|Scenario|Description|
|---|---|
|New User Account|Creation of a new HR employee account.|
|Password Reset|Recovery of a user's corporate account access.|
|Department Transfer|Moving an employee from HR to Sales and updating access.|
|Account Deactivation|Disabling an employee account and moving it to the designated OU.|

These scenarios demonstrate how Active Directory administration supports common IT operations.

---

##  Technologies Used

|Technology|Purpose|
|---|---|
|Oracle VirtualBox|Virtual machine infrastructure|
|Windows Server 2022|Server operating system|
|Windows 11 Pro|Domain client operating system|
|Active Directory Domain Services|Centralized identity and domain management|
|DNS|Internal name resolution|
|DHCP|Automatic IP address assignment|
|DHCP Failover|DHCP service redundancy|
|RRAS|Routing and NAT|
|Group Policy|Centralized security and configuration management|
|SMB|Network file sharing|
|NTFS|File system access permissions|
|PowerShell|Administrative automation|
|Jira Service Management|IT ticket management|

---

##  Project Purpose

This lab was developed as a practical learning project to gain hands-on experience with Windows Server administration and enterprise IT infrastructure.

It demonstrates the implementation of core services commonly used in corporate environments and documents the administrative tasks performed throughout the project.