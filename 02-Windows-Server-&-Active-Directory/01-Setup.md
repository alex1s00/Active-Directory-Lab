# Active Directory Domain Services Installation

## Description

This module documents the installation and initial configuration of **Active Directory Domain Services (AD DS)** on Windows Server 2022.

The process includes installing the AD DS server role, promoting the server to a Domain Controller, and creating a new Active Directory forest with the domain name `AZM.LAB`.

The Domain Controller, named `DC-01`, becomes the primary server responsible for centralized authentication and directory management within the lab environment.

## Objectives

- Install the Active Directory Domain Services role.
- Configure the server as a Domain Controller.
- Create a new Active Directory forest.
- Establish the `AZM.LAB` domain.
- Prepare the infrastructure for domain client integration.
    

##  Environment

| Component         | Configuration       |
| ----------------- | ------------------- |
| Virtualization    | Oracle VirtualBox   |
| Operating System  | Windows Server 2022 |
| Server Name       | DC-01               |
| Domain Name       | AZM.LAB             |
| Domain Controller | DC-01               |
| Network           | Internal Network    |
| Server IP Address | 192.168.1.10        |
| Subnet Mask       | 255.255.255.0       |


##  Implementation

### 1. Initial Server Configuration

Before installing Active Directory Domain Services, the Windows Server 2022 virtual machine was prepared with its initial network and system configuration.

The following settings were configured:

- Server hostname: `DC-01`.
- Static IP address: `192.168.1.10`.
- Subnet mask: `255.255.255.0`.

A static IP address ensures that the Domain Controller remains reachable through a consistent network address.

📸 **Initial Server Configuration**
![](../Attachments/2.1.1.png)
### 2. Install Active Directory Domain Services (AD DS)

The AD DS role was installed using Server Manager.

Installation steps:

1. Open **Server Manager**.
    
2. Select `Manage` → `Add Roles and Features`.
    
3. Select `Role-based or feature-based installation`.
    
4. Choose the local server (`DC-01`).
    
5. Select **Active Directory Domain Services**.
    
6. Accept the required additional features.
    
7. Continue through the wizard and click `Install`.
    

After installation, the AD DS role becomes available, but the server is not yet a Domain Controller.

📸 **AD DS Role Installation**

![](../Attachments/2.1.2.png)

### 3. Promote Server to Domain Controller

Once the AD DS role was installed, the server was promoted to a Domain Controller.

From Server Manager:

1. Select the notification flag.
    
2. Click `Promote this server to a domain controller`.
    
3. Choose `Add a new forest`.
    
4. Enter the root domain name: `AZM.LAB`.
    
5. Configure the Domain Controller Options:
    
    - Domain Name System (DNS) Server.
        
    - Global Catalog (GC).
        
6. Set the Directory Services Restore Mode (DSRM) password.
    
7. Review the DNS options and NetBIOS domain name.
    
8. Complete the prerequisite checks.
    
9. Click `Install` to begin the promotion process.
    

The server restarts automatically after the promotion is completed.

 **Domain Controller Promotion**


![](../Attachments/2.1.3.png)
