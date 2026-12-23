#  Active Directory Domain Controller Replication

##  Description

This section documents the configuration of a second Domain Controller (DC-02) within the `AZM.LAB` Active Directory domain.

DC-02 was configured as an additional Domain Controller to provide redundancy and improve the availability of Active Directory services.

The configuration includes Active Directory Domain Services (AD DS), DNS Server, and Active Directory replication between DC-01 and DC-02.

##  Objectives

- Configure DC-02 as an additional Domain Controller.
- Join DC-02 to the existing `AZM.LAB` domain.
- Install and configure Active Directory Domain Services.
- Install DNS Server on DC-02.
- Enable Active Directory replication between DC-01 and DC-02.
- Provide redundant DNS services.
- Validate domain controller availability and replication health.
    

## Environment

|Component|DC-01|DC-02|
|---|---|---|
|Operating System|Windows Server 2022|Windows Server 2022|
|Role|Primary Domain Controller|Additional Domain Controller|
|Domain|AZM.LAB|AZM.LAB|
|IP Address|192.168.1.10|192.168.1.11|
|DNS Server|192.168.1.10|192.168.1.10|

##  Implementation

### 1. Configure DC-02 Network Settings

Before promoting DC-02, configure its network settings.

The server must use a static IP address and point to the existing Domain Controller for DNS resolution.

Network configuration:

|Setting|Value|
|---|---|
|IP Address|192.168.1.11|
|Subnet Mask|255.255.255.0|
|Preferred DNS|192.168.1.10|



![](../Attachments/2.3.1.png)


### 2. Install Active Directory Domain Services

On DC-02:

1. Open **Server Manager**.
    
2. Select **Manage → Add Roles and Features**.
    
3. Choose **Role-based or feature-based installation**.
    
4. Select DC-02.
    
5. Enable **Active Directory Domain Services**.
    
6. Add the required management tools.
    
7. Complete the installation.
    

![](../Attachments/2.3.2.png)

### 3. Promote DC-02 to an Additional Domain Controller

After installing AD DS:

1. Open the notification flag in Server Manager.
    
2. Select **Promote this server to a domain controller**.
    
3. Select **Add a domain controller to an existing domain**.
    
4. Enter `AZM.LAB`.
    
5. Provide domain administrator credentials.
    
6. Enable the following options:
    
    - Domain Name System (DNS) Server.
        
    - Global Catalog (GC).
        
7. Configure the Directory Services Restore Mode (DSRM) password.
    
8. Select the appropriate replication source.
    
9. Complete the prerequisite checks.
    
10. Select **Install**.
    

The server will restart after the promotion process.

![](../Attachments/2.3.3.png)


### 4. Verify Active Directory Replication

Active Directory replication synchronizes directory changes between DC-01 and DC-02.

To check replication status, run:

```
repadmin /replsummary
```

To display replication partners and status:

```
repadmin /showrepl
```



![](../Attachments/2.3.4.png)

