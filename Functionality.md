This document provides information about the functionality provided by 4members.

#### Quick Links

- [Module Overview](#module-overview)
- [Use Cases](#use-cases)
  - [User Management & Authentication, Role Management, Access Codes (UM)](#user-management-authentication-role-management-access-codes-um)
  - [Address Management (AM)](#address-management-am)
  - [Membership Management (MM)](#membership-management-mm)
  - [Task Management & Issues (TM)](#task-management-issues-tm)
  - [Business Partner Management (BP)](#business-partner-management-bp)
  - [Financial Accounting (FA)](#financial-accounting-fa)
  - [Communication & CRM (CC)](#communication-crm-cc)
  - [Interfaces (IF)](#interfaces-if)

## Module Overview

4members is a multi-user/multi-tenant application. In order to grow functionality over time, development is divided into modules. Modules should be clearly divisible in functionality and should be able to be run pretty
independently from each other:

- User Management, Role Management & Authentication
- Address Management
- Membership Management & Invoicing
- Partnership Management
- Financial Accounting
- Communication & CRM
- Interfaces

## Use Cases

### User Management & Authentication, Role Management, Access Codes (UM)

Manage the users, authentication, roles and access codes.
_**NOTE**: Access codes probably wont have a user interface. The design
decision is postponed!_

- UM.001 Create user.
- UM.002 Delete user.
- UM.003 Deactivate user.
- UM.004 Activate user.
- UM.005 Set Password.
- UM.006 Change Password.
- UM.007 User signs in.
- UM.008 User logs in.
- UM.009 User logs out.
- UM.010 Search users.
- UM.011 Display list of users.
- UM.012 Display user in detail.
- UM.013 Assign role.
- UM.014 Revoke role.
- UM.015 (User Dashboard)
- UM.016 Create role.
- UM.017 Delete role.
- UM.018 Deactivate role.
- UM.019 Activate role.
- UM.020 Change (name, dsc) role.
- UM.021 Add access code to role.
- UM.022 Remove access code from role.
- UM.023 Search roles.
- UM.024 Display list of roles.
- UM.025 Display role in detail.
- UM.026 Create access code.
- UM.027 Delete access code.
- UM.028 Deactivate access code.
- UM.029 Activate access code.
- UM.030 Change an access code (name, dsc).
- UM.031 Search access codes.
- UM.032 Display list of access codes.
- UM.033 Display access code in detail.

### Address Management (AM)

Manage addresses and address types (home, delivery, invoicing, postal etc.).
Addresses can be used for any business partner (member, supplier, busiess
entity, etc.).

- AM.001 Create an address type (invoice, home etc.).
- AM.002 Delete an address type.
- AM.003 Deactivate an address type.
- AM.004 Activate an address type.
- AM.005 Change an address type.
- AM.006 Search address types.
- AM.007 Display list of address types.
- AM.008 Display address type in detail.
- AM.009 Create an address (incl. address type).
- AM.010 Delete an address.
- AM.014 Deactivate an address.
- AM.015 Activate an address.
- AM.016 Change an address (incl. address type).
- AM.011 Search addresses.
- AM.012 Display list of addresses.
- AM.013 Display address in detail.

### Membership Management (MM)

Manage members, membership roles, organizational units, hierarchy, official
roles, todos etc.

- MM.001 Create a membership role (normal, honorary, trial, candidate, ...)
- MM.002 Delete a membership role.
- MM.003 Deactivate a membership role.
- MM.004 Activate a membership role.
- MM.005 Change a membership role (name, dsc, ...)
- MM.006 Search membership roles.
- MM.007 Display list of membership roles.
- MM.008 Display membership role in detail.
- MM.009 Create an official role (president, member of the board, secretary, ...).
- MM.010 Delete an official role.
- MM.011 Inactivate an official role.
- MM.012 Activate an official role.
- MM.013 Change an official role.
- MM.014 Search official roles.
- MM.015 Display list of official roles.
- MM.016 Display official role in detail.
- MM.017 Create a member.
- MM.018 Delete a member.
- MM.019 Inactivate a member.
- MM.020 Activate a member.
- MM.021 Find a member.
- MM.022 Assign membership roles to member.
- MM.023 Revoke membership roles from member.
- MM.024 Assign official roles to member.
- MM.025 Revoke official roles from member.
- MM.026 Search members.
- MM.027 Display list of members.
- MM.028 Display member in detail.
- MM.029 Create organizational unit.
- MM.030 Delete organizational unit.
- MM.031 Deactivate organizational unit.
- MM.032 Activate organizational unit.
- MM.033 Change organizational unit.
- MM.034 Create hierarchy of organizational units.
- MM.035 Display hierarchy
- MM.036 Display member profile (transactions, open balance, roles ...)
- MM.037 Display member history (entry date, transaction history, roles history, exit date, ...)

### Task Management & Issues (TM)

Manage and organize tasks, todos and issues.

- TM.001 Create task type.
- TM.002 Delete task type.
- TM.003 Deactivate task type.
- TM.004 Activate task type.
- TM.005 Change task type.
- TM.006 Search task types.
- TM.007 Display list of task types
- TM.008 Display task type in detail.
- TM.009 Create task status.
- TM.010 Delete task status.
- TM.011 Deactivate task status.
- TM.012 Activate task status.
- TM.013 Change task status.
- TM.014 Search task statuses.
- TM.015 Display list of task statuses.
- TM.016 Display task status in detail.
- TM.017 Create task .
- TM.018 Delete task status.
- TM.019 Deactivate task .
- TM.020 Activate task .
- TM.021 Change task .
- TM.022 Search task.
- TM.023 Display list of task.
- TM.024 Display task in detail.
- TM.025 Assign task to user or users.
- TM.026 Revoke task from user or users.
- TM.027 ?Hierarchy of tasks and subtasks recursive?
- TM.028 Automatic notification of pending tasks.

### Business Partner Management (BP)

Manage business partners like suppliers and clients.

- PM.001 Create business partner.
- PM.002 Delete business partner.
- PM.003 Deactivate business partner.
- PM.004 Activate business partner.
- PM.005 Change business partner.
- PM.006 Search business partner.
- PM.007 Display list of business partners.
- PM.008 Display business partner in detail.
- PM.009 Display business partner profile (open balance, statistics, ...)
- PM.010 business partner history (transactions, ...)

### Financial Accounting (FA)

Manage financials, charts of accounts, accounts receivable, accounts payable,
inventory, depreciation, reporting and statistics, balance shee,
P/L statement, reconciliation etc.

- FA.001 Create account type.
- FA.001 Delete account type.
- FA.002 Deactivate account type.
- FA.003 Activate account type.
- FA.004 Change account type.
- FA.005 Search account types.
- FA.006 Display list of account types.
- FA.007 Display the details of account type.
- FA.008 Create account.
- FA.009 Delete account.
- FA.010 Deactivate account.
- FA.011 Activate account.
- FA.012 Change account.
- FA.013 Search accounts.
- FA.014 Display list of accounts.
- FA.015 Display the details of account.
- FA.016 Create chart of accounts.
- FA.017 Display chart of accounts.
- FA.018 Edit chart of accounts.
- FA.019 Move account within chart of accounts.
- FA.020 Display charts of accounts.
- FA.021 Create transaction type.
- FA.022 Delete transaction type.
- FA.023 Change transaction type.
- FA.024 Search transaction types.
- FA.025 Display list of transaction types.
- FA.026 Display the details of a transaction type.
- FA.027 Create transaction.
- FA.028 Delete transaction.
- FA.029 Change transaction.
- FA.030 Search transactions.
- FA.031 Display list of transactions.
- FA.032 Display the details of a transaction.
- FA.033 Create posting.
- FA.034 Delete posting.
- FA.035 Deactivate posting.
- FA.036 Activate posting.
- FA.037 Change posting.
- FA.038 Collective posting.
- FA.039 Accounts Receivable - FA.039.01 Invoicing - FA.039.02 Subscriptions (membership renewals) - FA.039.03 Products - FA.039.04 Services - FA.039.05 Open Balances - FA.039.06 Reconciliation
- FA.040 Accounts Payable - FA.040.01 Open Balances - FA.040.02 Reconciliation
- FA.041 Inventory - FA.041.01 Depreciation
- FA.042 Reporting & Statistics - FA.042.01 Balance Sheet - FA.042.02 P/L Statement
- FA.043 Opening Balance

### Communication & CRM (CC)

- CC.001 Event management
- CC.002 MailChimp Integration for Great Newsletters

### Interfaces (IF)

- IF.001 Import / Export (Data Migration)
- IF.002 API Specification
