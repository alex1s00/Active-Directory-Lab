#  RRAS Routing and NAT Configuration

##  Description

This section documents the configuration of Routing and Remote Access Service (RRAS) on DC-01 to provide network routing and Network Address Translation (NAT) services.

DC-01 is configured with two network interfaces:

- **WAN:** Connected to the VirtualBox NAT network, providing external network connectivity.
- **LAN:** Connected to the VirtualBox Internal Network, providing connectivity to domain clients.


RRAS allows internal Windows 11 clients to access external networks through DC-01 without requiring individual public IP addresses.

##  Objectives

- Configure two network interfaces on DC-01.
    
- Install the Remote Access role.
    
- Enable the Routing role service.
    
- Configure RRAS for LAN routing and NAT.
    
- Define the WAN interface as the public interface.
    
- Define the LAN interface as the private interface.
    
- Configure DHCP clients to use DC-01 as their default gateway.
    
- Validate internal and external network connectivity.


##  Environment

|Component|Configuration|
|---|---|
|Server|DC-01|
|Operating System|Windows Server 2022|
|Domain|AZM.LAB|
|LAN IP Address|192.168.1.10|
|LAN Subnet Mask|255.255.255.0|
|WAN Interface|VirtualBox NAT|
|LAN Interface|VirtualBox Internal Network|
|Default Gateway for Clients|192.168.1.10|
|DNS Server|192.168.1.10|

##  Implementation

### 1. Configure Network Interfaces in VirtualBox

DC-01 requires two network adapters.

Open the VirtualBox configuration for DC-01 and configure:

|Adapter|Network Mode|Purpose|
|---|---|---|
|Adapter 1|NAT|External network connectivity|
|Adapter 2|Internal Network|Internal domain network|

The internal network must also be configured on the Windows 11 client virtual machines.

![](../Attachments/3.3.1.png)


![](../Attachments/3.3.2.png)
### 2. Configure DC-01 Network Settings

Inside Windows Server 2022, configure the network interfaces.

**WAN Interface:**

- Obtain an IP address automatically.
- Obtain DNS server address automatically, if provided by the VirtualBox NAT network.
    

**LAN Interface:**

|Setting|Value|
|---|---|
|IP Address|192.168.1.10|
|Subnet Mask|255.255.255.0|
|Default Gateway|Leave blank|
|Preferred DNS|192.168.1.10|

The LAN interface uses a static IP address because it provides connectivity to the internal domain network.

![](../Attachments/3.3.3.png)

### 3. Install the Remote Access Role

1. Open **Server Manager**.
    
2. Select **Manage → Add Roles and Features**.
    
3. Choose **Role-based or feature-based installation**.
    
4. Select DC-01.
    
5. Enable **Remote Access**.
    
6. Add the required features.
    
7. Under Role Services, select **Routing**.
    
8. Complete the installation.
    

![](../Attachments/3.3.4.png)

### 4. Configure Routing and Remote Access

After installing the role:

1. Open **Server Manager → Tools → Routing and Remote Access**.
    
2. Right-click DC-01.
    
3. Select **Configure and Enable Routing and Remote Access**.
    
4. Choose **Network Address Translation (NAT)**.
    
5. Continue with the configuration wizard.
    
6. Select the WAN interface as the public interface connected to the Internet.
    
7. Enable NAT on the public interface.
    
8. Select the LAN interface as the private network interface.
    
9. Complete the wizard.
    
10. Start the RRAS service if it is not already running.
    

The WAN interface provides external connectivity, while the LAN interface connects the internal domain network.

![](../Attachments/3.3.5.png)


### 5. Configure DHCP Default Gateway

The DHCP scope on DC-01 must distribute its LAN IP address as the default gateway for domain clients.

Open the DHCP management console:

1. Navigate to **DHCP → DC-01 → IPv4**.
    
2. Right-click the `CLIENT` scope.
    
3. Select **Scope Options**.
    
4. Configure **003 Router** with the value `192.168.1.10`.
    

The DNS server option should continue pointing to the internal DNS server at `192.168.1.10`.

|DHCP Option|Value|
|---|---|
|003 Router|192.168.1.10|
|006 DNS Servers|192.168.1.10|
|015 DNS Domain Name|AZM.LAB|

![](../Attachments/3.3.6.png)

## 🔍 Validation

### 3. Test Internal & External Connectivity

From the Windows 11 client, test connectivity with DC-01:

This verifies communication between the client and the internal network gateway.

```
ping 192.168.1.10
```


Test connectivity to an external IP address:

```
ping 8.8.8.8
```

A successful response indicates external IP connectivity.

![](../Attachments/3.3.7.png)

### 4. Test External DNS Resolution

Test external domain name resolution:

```
nslookup google.com
```

![](../Attachments/3.3.8.png)


