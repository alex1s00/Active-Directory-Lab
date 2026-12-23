
# Service Desk – Resolved Tickets
##  Overview

This section documents the service desk requests handled during the `AZM.LAB` Active Directory lab.

The tickets represent common IT support scenarios involving user account provisioning, password recovery, department transfers, and employee account deactivation.

Each request was received through the ticketing portal and handled using the appropriate Active Directory administration procedures.

## Ticket Handling Process

Each support request was submitted through the ticketing portal and handled manually by IT.

The following process was followed:

1. **Request Submission:** The user submits a support request through the portal.
2. **Request Review:** IT reviews the request and identifies the required actions.
3. **Resolution:** The corresponding administrative changes are performed in Active Directory.
4. **Validation:** The changes are verified to ensure the issue has been resolved.
5. **Documentation:** The actions performed and their results are documented.

---

## 🎫 Ticket 01 – New User Account Creation

<text color="secondary" size="sm">Category: Account Provisioning · Department: HR</text>

### Request Details

| Field                 | Information          |
| --------------------- | -------------------- |
| Requested by          | Bob Smith            |
| Requesting department | HR                   |
| Employee              | John Smith           |
| Email                 | john.smith@azm.lab   |
| Department            | HR                   |
| Request type          | New Account Creation |

**Description:**

The HR department requested the creation of a new corporate account for an incoming employee.

The employee requires access to the appropriate Active Directory group and departmental shared resources.

### Resolution

The following actions were performed:

- Created a new Active Directory user account for John Smith.
- Assigned the account to the HR organizational structure.
- Added the user to the `HR-Team` security group.
- Verified the account information and group membership.

###  Validation

Verify the user account and group membership in Active Directory Users and Computers.



![](../Attachments/1.2.1.png)

![](../Attachments/1.2.2.png)

###  Expected Outcome

John Smith has a corporate account associated with the HR department and the appropriate departmental access.

---

## 🎫 Ticket 02 – Password Reset

<text color="secondary" size="sm">Category: Account Access · Department: HR</text>

###  Request Details

|Field|Information|
|---|---|
|Requested by|Sarah Wilson|
|Employee|Sarah Wilson|
|Username|swilson|
|Department|HR|
|Request type|Password Reset|

**Description:**

Sarah Wilson reported being unable to access her corporate account because she had forgotten her password.

### Resolution

The following actions were performed:
- Located the user account in Active Directory.
- Reset the account password.
- Verified that the account was enabled.
- Confirmed that the account was available for authentication.

### Validation

Verify the account:

![](../Attachments/1.2.3.png)

![](../Attachments/1.2.4.png)

### Expected Outcome

Sarah Wilson can regain access to her corporate account using the reset credentials.

---

## 🎫 Ticket 03 – Department Transfer

<text color="secondary" size="sm">Category: Account Management · HR → Sales</text>
###  Request Details

|Field|Information|
|---|---|
|Requested by|Bob Smith|
|Employee|Olivia Martin|
|Username|omartin|
|Email|[olivia.martin@azm.lab](mailto:olivia.martin@azm.lab)|
|Previous Department|HR|
|New Department|Sales|
|Request type|Department Transfer|

**Description:**

HR requested an update to Olivia Martin's organizational information due to an internal department transfer.

The employee is moving from HR to Sales. Her account permissions and access rights must be reviewed and updated according to her new responsibilities.

###  Resolution

The following actions were performed:

- Updated Olivia Martin's department information.
- Moved the user account to the Sales organizational structure.
- Updated the corresponding Active Directory group membership.
- Reviewed the user's access to departmental shared resources.
- Verified the account's new organizational information.

###  Validation

Verify the user's department and group membership:

![](../Attachments/1.2.5.png)

![](../Attachments/1.2.6.png)

### Expected Outcome

Olivia Martin's account reflects her new department and has the appropriate Sales group membership.

---

## 🎫 Ticket 04 – Employee Account Deactivation

<text color="secondary" size="sm">Category: Account Deactivation · Department: HR</text>

### Request Details

|Field|Information|
|---|---|
|Requested by|Bob Smith|
|Employee|Michael Davis|
|Username|mdavis|
|Email|[michael.davis@azm.lab](mailto:michael.davis@azm.lab)|
|Department|HR|
|Request type|Account Deactivation|

**Description:**

HR requested the deactivation of Michael Davis's corporate account following the termination of his employment.

The IT department must prevent further unauthorized access to corporate systems and resources.

###  Resolution

The following actions were performed:

- Disabled Michael Davis's Active Directory account.
- Moved the account to the centralized `Disabled Accounts` OU.
- Verified that the account was disabled.

![](../Attachments/1.2.7.png)
### Validation

Verify that the account is disabled:

```
Get-ADUser mdavis -Properties Enabled,DistinguishedName
```

Expected account status:

```
Enabled: False
```



![](../Attachments/1.2.8.png)

### Expected Outcome

Michael Davis's corporate account is disabled and centralized in the `Disabled Accounts` OU, preventing normal account authentication.

---

## Ticket Summary

|Ticket|Request|Department|Resolution|
|---|---|---|---|
|01|New User Account|HR|Account created|
|02|Password Reset|HR|Password reset|
|03|Department Transfer|HR → Sales|Account and access updated|
|04|Account Deactivation|HR|Account disabled and moved|

---

## Final Notes

These tickets demonstrate the practical use of the Service Desk portal to manage common IT support requests.

Each request was manually reviewed and resolved by performing the corresponding administrative tasks in Active Directory.

The documented cases cover the main stages of user account management, including account creation, password recovery, department transfers, and employee account deactivation.

---
