#  Active Directory Structure, Users, Groups and File Shares

##  Description

This section documents the automated configuration of the Active Directory environment using PowerShell.

A script was developed to create the Organizational Unit (OU) structure, departmental security groups, user accounts, and SMB file shares.

The automation organizes users by department, assigns them to their corresponding security groups, and establishes shared folders for departmental file access.

##  Objectives

- Create and organize the Active Directory Organizational Units.
- Create departmental security groups.
- Create user accounts for IT, HR, and Sales departments.
- Automatically assign users to their corresponding departmental groups.
- Create departmental shared folders.
- Configure SMB share permissions.
- Establish a centralized structure for managing workstations and disabled accounts.

##  Environment

|Component|Configuration|
|---|---|
|Server|DC-01|
|Operating System|Windows Server 2022|
|Domain|AZM.LAB|
|Domain Controller|DC-01|
|PowerShell Module|ActiveDirectory|
|File Sharing|SMB|
|Departments|IT, HR, Sales|

##  Implementation

### 1. Load the Active Directory Module

The script begins by importing the Active Directory PowerShell module.

```
Import-Module ActiveDirectory
```

This module provides the cmdlets required to create and manage Organizational Units, users, and security groups.

### 2. Create Organizational Units

The script creates a main OU named `AZM` inside the `AZM.LAB` domain.

Within this OU, it creates the departmental structure:

- IT
- HR
- Sales


Each department contains a dedicated `Users` OU.

The script also creates three centralized OUs:

- `Workstations`
- `Groups`
- `Disabled Accounts`

The resulting structure is:

```
AZM.LAB
│
├── Domain Controllers
│
└── AZM
    ├── IT
    │   └── Users
    ├── HR
    │   └── Users
    ├── Sales
    │   └── Users
    ├── Workstations
    ├── Groups
    └── Disabled Accounts
```

![](../Attachments/2.2.1.png)

### 3. Create Security Groups

The script creates three Global Security Groups inside the `Groups` OU:

|Group|Department|
|---|---|
|IT-Team|IT|
|HR-Team|HR|
|Sales-Team|Sales|

Before creating each group, the script checks whether it already exists.

If the group is found, the creation process is skipped.

The groups are configured with:

- Group Scope: Global
- Group Category: Security


These groups are later used to manage departmental access to shared folders.

![](../Attachments/2.2.2.png)

### 4. Create Departmental File Shares

The script creates a main directory:

```
C:\Shares
```

Inside this directory, it creates three departmental folders:

```
C:\Shares
│
├── IT
├── HR
└── Sales
```

Each folder is published as an SMB network share.

|Share Name|Local Path|
|---|---|
|IT|C:\Shares\IT|
|HR|C:\Shares\HR|
|Sales|C:\Shares\Sales|

Before creating each SMB share, the script checks whether a share with the same name already exists.

### 5. Configure SMB Share Permissions

Each shared folder receives the following share-level permissions:

| Share | Full Access    |
| ----- | -------------- |
| IT    | AZM\IT-Team    |
| HR    | AZM\HR-Team    |
| Sales | AZM\Sales-Team |

Departmental security groups receive Full Access to their corresponding shares.

![](../Attachments/2.2.3.png)

### 6. Define and Create User Accounts

The script defines ten user accounts distributed across the three departments.

|First Name|Last Name|Department|
|---|---|---|
|Alice|Johnson|IT|
|Bob|Smith|HR|
|Dan|Lee|Sales|
|Emily|Brown|IT|
|Michael|Davis|HR|
|Sarah|Wilson|Sales|
|James|Taylor|IT|
|Olivia|Martin|HR|
|David|Clark|Sales|
|Emma|Thomas|IT|

For each user, the script generates a username using the first letter of the first name followed by the last name.
The script also generates the User Principal Name (UPN) using the domain suffix `@AZM.LAB`.
Each account is configured with:

- Department attribute.
- Account enabled.
- Password expiration disabled.
- Change password at next logon disabled.


![](../Attachments/2.2.4.png)


### 7. Assign Users to Departmental OUs and Groups

The script determines the correct OU and security group based on each user's department.

For example:

|User|Organizational Unit|Security Group|
|---|---|---|
|Alice Johnson|IT\Users|IT-Team|
|Bob Smith|HR\Users|HR-Team|
|Dan Lee|Sales\Users|Sales-Team|

Before creating an account, the script checks whether the user already exists.

If the account exists, it skips the creation process.

Afterward, the script checks whether the user is already a member of the corresponding departmental group.

If the user is not a member, the script adds the account to the group.

This helps avoid duplicate group membership when the script is executed again.



