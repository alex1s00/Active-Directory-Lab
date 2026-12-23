# File Server – SMB Shares, NTFS Permissions and Drive Mapping

##  Overview

This module documents the configuration of the File Server in the `AZM.LAB` Active Directory environment.

The File Server provides centralized departmental storage through SMB shared folders. Access is controlled through Active Directory security groups, SMB share permissions, and NTFS permissions.

Network drives are mapped automatically for domain users based on their departmental group membership.

###  Objectives

- Create centralized departmental folders.
- Configure SMB shared folders.
- Set NTFS permissions through the Windows graphical interface.
- Assign access based on Active Directory security groups.
- Configure network drive mappings for IT, HR, and Sales.
- Validate access from domain-joined Windows 11 clients.


---

##  File Server Configuration

|Setting|Value|
|---|---|
|Server|DC-01|
|Domain|AZM.LAB|
|Protocol|SMB|
|Base Directory|`C:\Shares`|
|Shared Folders|IT, HR, Sales|

### 📁 Folder Structure

The following directory structure was created on DC-01:

```
C:\Shares
│
├── IT
├── HR
└── Sales
```

![](../Attachments/5.1.png)

---

##  SMB Shared Folders

Each departmental folder was shared over the network using SMB.

|Folder|Network Path|Access Group|
|---|---|---|
|IT|`\\DC-01\IT`|`IT-Team`|
|HR|`\\DC-01\HR`|`HR-Team`|
|Sales|`\\DC-01\Sales`|`Sales-Team`|

###  SMB Share Permissions

Each department has access only to its own team folder.


---

##  NTFS Permissions Configuration (GUI)

In addition to SMB share permissions, NTFS permissions were configured directly on each departmental folder through Windows File Explorer.

NTFS permissions control access to the actual files and folders stored on the server.

### 1. Open Folder Properties

On DC-01:

1. Open File Explorer.
    
2. Navigate to `C:\Shares`.
    
3. Right-click the `HR` folder.
    
4. Select **Properties**.
    
5. Open the **Security** tab.
    
6. Click **Edit** to modify permissions, or **Advanced** for detailed configuration.
    

![](../Attachments/5.2.png)

### 2. Configure Advanced Security Settings

In the **Advanced Security Settings** window:

1. Review the existing permissions.
    
2. Add the corresponding departmental security group.
    
3. Assign the required permissions.
    
4. Configure the scope to apply to the folder, subfolders, and files as appropriate.
    
5. Apply the changes.
    

Repeat the procedure for the `HR` and `Sales` folders using their respective security groups.


---

##  Network Drive Mapping (Group Policy)

Network drives provide users with direct access to their departmental shared folders without manually entering UNC paths.

Drive mappings are configured through Group Policy Preferences and assigned according to Active Directory security group membership.

### 1. Open Group Policy Management

On DC-01:

1. Open **Server Manager**.
    
2. Select **Tools**.
    
3. Open **Group Policy Management**.
    
4. Locate the domain `AZM.LAB`.
    
5. Create or edit a GPO linked to the OU containing the target user accounts.


### 2. Configure Drive Maps

Edit the GPO and navigate to:

```
User Configuration
  └── Preferences
      └── Windows Settings
          └── Drive Maps
```

Right-click **Drive Maps** and select:

**New → Mapped Drive**

Configure the following settings for each department.

### 3. Drive Mapping
 

| Setting      | Value        |
| ------------ | ------------ |
| Action       | Update       |
| Location     | `\\DC-01\IT` |
| Label as     | IT Share     |
| Drive Letter | T:           |
| Reconnect    | Enabled      |

![](../Attachments/5.3.png)



### 6. Assign Drive Maps Using Item-Level Targeting

Each mapped drive must be assigned only to users belonging to its corresponding security group.

For each Drive Map item:

1. Open the **Common** tab.
    
2. Enable **Item-level targeting**.
    
3. Click **Targeting**.
    
4. Add a **Security Group** targeting rule.
    
5. Select the corresponding group.
    
6. Confirm the configuration.
    

Configure the targeting rules as follows:

|Drive|Target Security Group|
|---|---|
|I:|`AZM\IT-Team`|
|H:|`AZM\HR-Team`|
|S:|`AZM\Sales-Team`|

This ensures that each user receives only the network drive associated with their department.

![](../Attachments/5.4.png)


---


### 5. Test Folder Access

From the client, open File Explorer and verify that the expected departmental drive is available.


![](../Attachments/5.5.png)

![](../Attachments/5.6.png)