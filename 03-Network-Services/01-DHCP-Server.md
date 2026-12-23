#  DHCP Server Configuration

## Description

This section documents the installation and configuration of the Dynamic Host Configuration Protocol (DHCP) Server role on DC-01.

DHCP automatically assigns IP addresses and network configuration parameters to domain clients, allowing them to communicate within the `AZM.LAB` network and access external resources through the configured gateway.

##  Objectives

- Install the DHCP Server role on DC-01.
- Authorize the DHCP server in Active Directory.
- Create and configure a DHCP scope.
- Define the IP address range available to clients.
- Configure the subnet mask, default gateway, DNS server, and DNS domain.
- Validate automatic IP address assignment on domain clients.


##  Environment

|Component|Configuration|
|---|---|
|Server|DC-01|
|Operating System|Windows Server 2022|
|Domain|AZM.LAB|
|DHCP Server IP|192.168.1.10|
|Network|192.168.1.0/24|
|DHCP Scope Name|CLIENT|
|DHCP Range|192.168.1.100 - 192.168.1.100|

##  Implementation

### 1. Install the DHCP Server Role

1. Log in to DC-01 using a domain administrator account.
    
2. Open **Server Manager**.
    
3. Select **Manage → Add Roles and Features**.
    
4. Choose **Role-based or feature-based installation**.
    
5. Select DC-01 as the destination server.
    
6. Enable **DHCP Server**.
    
7. Add the required management tools.
    
8. Complete the installation.


### 2. Complete DHCP Post-Installation Configuration

After installing the DHCP role:

1. Open the notification flag in Server Manager.
    
2. Select **Complete DHCP configuration**.
    
3. Follow the configuration wizard.
    
4. Use domain administrator credentials to authorize the DHCP server in Active Directory.
    
5. Complete the configuration.
    

Authorizing the DHCP server allows it to provide IP addresses within the Active Directory domain.

![](../Attachments/3.1.1.png)

### 3. Create a New DHCP Scope

1. Open **Server Manager → Tools → DHCP**.
    
2. Expand DC-01.
    
3. Right-click **IPv4**.
    
4. Select **New Scope**.
    
5. Enter the scope name `CLIENT`.
    
6. Define the IP address range.
    

Scope configuration:

|Setting|Value|
|---|---|
|Scope Name|CLIENT|
|Start IP Address|192.168.1.100|
|End IP Address|192.168.1.100|
|Subnet Mask|255.255.255.0|

Complete the wizard to create the scope.

![](../Attachments/3.1.2.png)

### 4. Configure DHCP Scope Options

Configure the following options for the `CLIENT` scope:

|DHCP Option|Description|Value|
|---|---|---|
|003 Router|Default Gateway|192.168.1.10|
|006 DNS Servers|Internal DNS Server|192.168.1.10|
|015 DNS Domain Name|Domain Suffix|AZM.LAB|

These settings provide clients with the information required to communicate with the domain and access external networks through DC-01.

![](../Attachments/3.1.3.png)



### DHCP Validation

On a Windows 11 domain client, open Command Prompt and execute:

**Release the current IP configuration:**

```
ipconfig /release
```

**Request a new IP address:**

```
ipconfig /renew
```

**Display the assigned network configuration:**

```
ipconfig /all
```

Verify that the client receives the expected IP configuration:

- IP address from the DHCP scope.
    
- Subnet mask `255.255.255.0`.
    
- Default gateway `192.168.1.10`.
    
- DNS server `192.168.1.10`.
    
- DNS suffix `AZM.LAB`.
    

![](../Attachments/3.1.4.png)

