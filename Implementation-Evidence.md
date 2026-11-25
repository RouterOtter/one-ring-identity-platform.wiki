# AD Implementation Evidence

This page contains implementation evidence demonstrating the deployment of Active Directory within the One Ring Identity Platform (ORIP).

---

## Organizational Unit Structure

The following Organizational Unit structure has been implemented within:

```text
middleearth.local
```

### Design Goals

- Support RBAC
- Support Identity Governance
- Enable AGDLP
- Separate privileged identities
- Support future JML workflows

---

## Active Directory Users and Computers

### OU Hierarchy

![OU Structure](https://github.com/user-attachments/assets/3710e628-50a0-4833-9304-ed4c8f29ecb8)
<img width="618" height="515" alt="image" src="https://github.com/user-attachments/assets/c9819067-156b-4782-8cd9-1988bb2fa41f" />

### Implemented Structure

```text
middleearth.local
└─ Middle-Earth
    ├─ Computers
    ├─ Groups
    │   ├─ Application Access Groups
    │   ├─ Kingdom Groups
    │   ├─ Resource Groups
    │   └─ Role Groups
    ├─ Privileged Accounts
    ├─ Servers
    ├─ Service Accounts
    └─ Users
```

---

## OU Responsibilities




### Computers

Purpose:

- Domain-joined workstations
- Administrative workstations
- Future endpoint management
- Group Policy targeting

---

### Groups

Contains all access control objects used by the platform.

#### Application Access Groups

```text
GG_APP_PP_USER
GG_APP_PP_APPROVER
GG_APP_PP_ADMIN

GG_APP_PAL_READ
GG_APP_PAL_ANALYST
GG_APP_PAL_ADMIN

GG_APP_RIV_USER
GG_APP_RIV_ADMIN
```

Purpose:

- Application authorization
- Entitlement assignment
- RBAC implementation

#### Kingdom Groups

```text
GG_KINGDOM_GONDOR
GG_KINGDOM_ROHAN
GG_KINGDOM_RIVENDELL
GG_KINGDOM_HOBBITON
GG_KINGDOM_ISENGARD
GG_KINGDOM_MORDOR
```

Purpose:

- Organizational affiliation
- Identity classification
- Governance reporting

#### Resource Groups

```text
DL_FS_COUNCIL_RW

DL_FS_GONDOR_RW
DL_FS_GONDOR_RO

DL_FS_HOBBITON_RW
DL_FS_HOBBITON_RO
```

Purpose:

- AGDLP implementation
- Resource authorization
- File share permissions

#### Role Groups

```text
GG_ROLE_KING
GG_ROLE_WIZARD
GG_ROLE_LOREMASTER
GG_ROLE_STEWARD
GG_ROLE_COMMANDER
GG_ROLE_RANGER
GG_ROLE_SMITH
GG_ROLE_CITIZEN
GG_ROLE_ALLY
GG_ROLE_TRAVELER
GG_ROLE_WRAITH
GG_ROLE_DARKLORD
```

Purpose:

- Role-Based Access Control (RBAC)
- Identity governance
- Entitlement management

---

### Privileged Accounts

Purpose:

- Administrative access
- Privilege separation
- PAM demonstrations

Future Examples:

```text
aragorn.admin
gandalf.admin
elrond.admin
```

---

### Servers

Purpose:

- Infrastructure services
- Identity services
- Security services
- Governance services

Examples:

```text
MINAS-TIRITH
ME-FS01
OSGILIATH
PALANTIR
PRANCING-PONY
WHITE-COUNCIL
```

---

### Service Accounts

Purpose:

- Application authentication
- Service integrations
- Automation support

Future Examples:

```text
svc-keycloak
svc-midpoint
svc-glpi
svc-wazuh
svc-vault
```

---

### Users

The Users OU contains all managed identities organized by kingdom affiliation.

#### Gondor

```text
aragorn
boromir
faramir
denethor
beregond
```

#### Rohan

