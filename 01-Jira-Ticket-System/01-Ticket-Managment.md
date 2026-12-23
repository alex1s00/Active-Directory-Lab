# Ticket Management System – Service Desk Configuration

##  Overview

This module documents the implementation and configuration of the ticket management system used in the `AZM.LAB` environment.

The system provides a centralized portal where users can submit IT support requests. These requests are resolved by IT, simulating a corporate Service Desk workflow.

Four service requests were created and used to test the ticket management process.


---

##  System Configuration

### 1. User Access

Users were added to the ticketing system to allow them to access the portal and submit support requests.

The configured users represent employees from the `AZM.LAB` environment.

![](../Attachments/1.1.1.png)
### 2. Service Requests

Four service requests were created to represent common IT support scenarios.

|Request|Category|Description|
|---|---|---|
|New User Account Creation|Account Provisioning|HR requests a new corporate account for an employee.|
|Password Reset|Account Access|A user reports being unable to access their account due to a forgotten password.|
|Department Transfer|Account Management|An employee moves from HR to Sales and requires updated account permissions.|
|Employee Account Deactivation|Account Deactivation|HR requests the deactivation of an employee account following termination.|

![](../Attachments/1.1.2.png)


---

##  Testing and Validation

The system was tested using the four created service requests.

Each request was submitted through the portal and subsequently handled as an IT support task.

The tests covered:

- New employee account creation.
- Password recovery.
- Employee department transfer.
- Employee account deactivation.


The resolution of each request is documented separately:



![](../Attachments/1.1.3.png)


---

##  Notes

The ticketing system was implemented as part of the Active Directory lab to simulate an IT Service Desk environment.

The requests were based on common corporate IT support scenarios and involved user account administration and access management.

---
