 # Group Policy Management – GPO Configuration

##  Overview

This module documents the Group Policy Objects (GPOs) implemented in the `AZM.LAB` Active Directory environment to manage user restrictions, PowerShell activity logging, and workstation security.

The following GPOs were created and configured through Group Policy Management.

###  Objectives

- Restrict access to command-line tools.
- Disable PowerShell access for targeted users.
- Enable PowerShell activity logging.
- Configure automatic workstation screen locking.


---

##  Implemented Group Policies

### 1. DisabledCmd

**Purpose:** Restricts access to the Windows Command Prompt (CMD) for targeted domain users.

This policy prevents users from opening and using the Command Prompt.

![](../Attachments/4.1.png)

### 2. DisablePowershell

**Purpose:** Restricts access to Windows PowerShell for targeted domain users.

This policy helps limit the use of PowerShell by users who do not require administrative or scripting capabilities.

![](../Attachments/4.2.png)

### 3. PowershellLogs

**Purpose:** Enables PowerShell activity logging to improve visibility and auditing.

This policy configures PowerShell logging features, allowing administrators to review script execution activity through Windows Event Viewer.

**Log location:**

```
Event Viewer
└── Applications and Services Logs
    └── Microsoft
        └── Windows
            └── PowerShell
                └── Operational
```

![](../Attachments/4.3.png)


![](../Attachments/4.4.png)
### 4. ScreenLock

**Purpose:** Configures automatic workstation locking after a period of user inactivity.

This policy improves workstation security by requiring users to unlock their sessions after the configured inactivity period.

![](../Attachments/4.5.png)

---

##  Validation

The GPO configurations were validated on domain-joined Windows 11 clients.

To refresh Group Policy settings, run:

```
gpupdate /force
```

To review the policies applied to the current user and computer:

```
gpresult /r
```

### Expected Results

| GPO               | Expected Result                                           |
| ----------------- | --------------------------------------------------------- |
| DisabledCmd       | CMD access is restricted.                                 |
| DisablePowershell | PowerShell access is restricted.                          |
| PowershellLogs    | PowerShell activity is recorded in the configured logs.   |
| ScreenLock        | Workstation locks after the configured inactivity period. |

![](../Attachments/4.6.png)

![](../Attachments/4.7.png)

![](../Attachments/4.8.png)

---

## Summary

The implemented GPOs provide centralized control over user access, PowerShell activity monitoring, and workstation security.

These policies help enforce consistent security configurations across the `AZM.LAB` domain.

---