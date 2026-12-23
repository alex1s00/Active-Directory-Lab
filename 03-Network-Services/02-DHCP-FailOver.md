#  DHCP Failover Configuration

##  Description

This section documents the configuration of DHCP Failover between DC-01 and DC-02 within the `AZM.LAB` domain.

DHCP Failover provides redundancy by allowing two DHCP servers to share scope configuration and lease information.

If one DHCP server becomes unavailable, the partner server can continue providing DHCP services according to the configured failover relationship.

##  Objectives

- Configure DHCP Failover between DC-01 and DC-02.
- Establish a failover relationship between both DHCP servers.
- Synchronize DHCP scope configuration and lease information.
- Provide DHCP service redundancy.
- Validate the failover relationship and its operational status.

##  Environment

|Component|DC-01|DC-02|
|---|---|---|
|Operating System|Windows Server 2022|Windows Server 2022|
|Domain|AZM.LAB|AZM.LAB|
|Server Role|DHCP Server|DHCP Server|
|IP Address|192.168.1.10|192.168.1.11|
|DHCP Scope|CLIENT|CLIENT|

##  Implementation

### 1. Configure DHCP Failover

On DC-01:

1. Open the DHCP management console.
    
2. Expand **IPv4**.
    
3. Right-click the `CLIENTS` scope.
    
4. Select **Configure Failover**.
    
5. Select the scope to include in the failover relationship.
    
6. Add DC-02 as the partner server.
    
7. Configure the failover relationship according to the laboratory requirements.
    
8. Review the configuration.
    
9. Complete the wizard.
    

The configuration establishes a relationship between DC-01 and DC-02, allowing DHCP scope and lease information to be synchronized.

![](../Attachments/3.2.1.png)

### 4. Verify the Failover Relationship

After completing the wizard:

1. Open the DHCP management console.
    
2. Expand **IPv4** on DC-01.
    
3. Locate the `CLIENTS` scope.
    
4. Open the scope's failover configuration.
    
5. Verify that DC-02 is listed as the partner server.
    

![](../Attachments/3.2.2.png)


DHCP Failover synchronizes scope configuration and lease information between the partner servers.


![](../Attachments/3.2.3.png)

##  Validation

### Failover Test

To validate service continuity:

1. Verify that the failover relationship is healthy.
    
2. Confirm that DC-01 and DC-02 are communicating.
    
3. Temporarily make DC-01 unavailable.
    
4. Request or renew a DHCP lease from a test client.
    
5. Verify whether DC-02 responds and provides the expected network configuration.


**Client-side commands:**

```
ipconfig /release
ipconfig /renew
ipconfig /all
```

![](../Attachments/3.2.4.png)

