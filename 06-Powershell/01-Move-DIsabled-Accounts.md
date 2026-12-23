# Disabled Accounts Management – PowerShell Automation

##  Overview

This module documents a PowerShell script used to automate the organization of disabled user accounts in the `AZM.LAB` Active Directory environment.

The script searches for disabled user accounts across the domain and automatically moves them into a centralized Organizational Unit (OU) named `Disabled Accounts`.

###  Objectives

- Identify disabled user accounts.
- Centralize disabled accounts in a dedicated OU.
- Automate account organization using PowerShell.
- Simplify Active Directory administration.


---

##  PowerShell Script

The script searches for all disabled user accounts in the domain and moves them to the `Disabled Accounts` OU.

```
Import-Module ActiveDirectory

$usersDisabled = Search-ADAccount -AccountDisabled -UsersOnly

foreach ($user in $usersDisabled)
{
    Move-ADObject -Identity $user.DistinguishedName -TargetPath "OU=Disabled Accounts,OU=AZM,DC=AZM,DC=LAB"
}
```

---

##  Validation

After executing the script, the disabled user accounts are centralized in the `Disabled Accounts` OU.

The result can be verified through **Active Directory Users and Computers (dsa.msc)** by navigating to:

```
AZM.LAB
└── AZM
    └── Disabled Accounts
```

![](../Attachments/6.1.png)
---

