# Identity Governance & RBAC

```mermaid
flowchart TD

    Traveler([Traveler])

    Traveler --> Council[PRANCING-PONY<br>Council Requests]

    Council --> WhiteCouncil[WHITE-COUNCIL<br>Identity Governance]

    WhiteCouncil --> MinasTirith[MINAS-TIRITH<br>Realm Directory]

    MinasTirith <-- Replication --> Osgiliath[OSGILIATH<br>Backup Directory]

    MinasTirith --> Rivendell[RIVENDELL<br>Authentication Gateway]

    Rivendell --> Applications[Kingdom Applications]

    Applications --> Palantir[PALANTIR<br>The Seeing Stone]

    MinasTirith --> Palantir
    Rivendell --> Palantir

    Moria[MORIA<br>Vault of Secrets]

    Moria --> MinasTirith
    Moria --> Rivendell
    Moria --> WhiteCouncil
```

---

## 🌍 Access Tiers

| Tier | Role | Purpose |
|--------|--------|--------|
| Tier 0 | 👑 King | Full Platform Administration |
| Tier 1 | 🧙 Wizard | IAM Engineering |
| Tier 1 | 📜 LoreMaster | Security & Compliance |
| Tier 2 | 🛡️ Steward | Business Approvals |
| Tier 2 | 🏹 Ranger | Infrastructure Operations |
| Tier 2 | ⚒️ Smith | Systems Engineering |
| Tier 2 | 🎖️ Commander | Military Operations |
| Tier 3 | 🏘️ Citizen | Standard User |
| Tier 3 | 🤝 Ally | Contractor |
| Tier 4 | 🎒 Traveler | Guest |
| Tier X | 👻 Wraith | Adversary Simulation |
| Tier X | 🔥 Dark Lord | Executive Adversary |

---

## 👥 Role Assignments

| User | Role |
|--------|--------|
| Aragorn | 👑 King |
| Gandalf | 🧙 Wizard |
| Elrond | 📜 LoreMaster |
| Faramir | 🛡️ Steward |
| Legolas | 🏹 Ranger |
| Gimli | ⚒️ Smith |
| Éomer | 🎖️ Commander |
| Frodo | 🏘️ Citizen |
| Samwise | 🏘️ Citizen |
| Gollum | 🎒 Traveler |
| Witch-King | 👻 Wraith |
| Sauron | 🔥 Dark Lord |

---

## 🏰 Systems

| System | Purpose |
|----------|----------|
| MINAS-TIRITH | Active Directory |
| OSGILIATH | Secondary Domain Controller |
| ME-FS01 | Resource & File Services |
| RIVENDELL | Identity Provider |
| WHITE-COUNCIL | Identity Governance |
| PRANCING-PONY | Ticketing |
| PALANTIR | Security Monitoring |
| MORIA | Secrets Management |
| MORDOR-RED01 | Adversary Simulation |

---

## 🔑 Access Matrix

| Role | Active Directory | Ticketing | IAM | Security |
|---------|---------|---------|---------|---------|
| 👑 King | Admin | Admin | Admin | Admin |
| 🧙 Wizard | Admin | User | Admin | Admin |
| 📜 LoreMaster | Read | User | Read | Admin |
| 🛡️ Steward | None | Approver | None | Read |
| 🏹 Ranger | Limited | User | None | Read |
| ⚒️ Smith | Limited | User | None | None |
| 🎖️ Commander | Limited | User | None | Read |
| 🏘️ Citizen | None | Submit | None | None |
| 🤝 Ally | None | Submit | None | None |
| 🎒 Traveler | None | Limited | None | None |
| 👻 Wraith | Limited | None | None | Read |
| 🔥 Dark Lord | Admin | Admin | Admin | Admin |

---

## 📁 Resource Access Model

Resource access is provisioned through Active Directory security groups.

### Resource Groups

```text
DL_FS_COUNCIL_RW

DL_FS_GONDOR_RW
DL_FS_GONDOR_RO

DL_FS_HOBBITON_RW
DL_FS_HOBBITON_RO
```

### Resource Mapping

| Resource Group | Resource |
|----------------|----------|
| DL_FS_COUNCIL_RW | \\ME-FS01\Council |
| DL_FS_GONDOR_RW | \\ME-FS01\Gondor |
| DL_FS_GONDOR_RO | \\ME-FS01\Gondor |
| DL_FS_HOBBITON_RW | \\ME-FS01\Hobbiton |
| DL_FS_HOBBITON_RO | \\ME-FS01\Hobbiton |

---

## 🏰 AGDLP Model

The One Ring Identity Platform follows Microsoft's AGDLP access control model.

```text
Account
    ↓
Global Group
    ↓
Domain Local Group
    ↓
Permissions
```

### Example

```text
Frodo
    ↓
GG_ROLE_CITIZEN
    ↓
DL_FS_HOBBITON_RO
    ↓
Read Access to Hobbiton Share
```

### Benefits

- Centralized administration
- Simplified auditing
- Reduced permission sprawl
- Scalable RBAC implementation

---

## 📋 Request Approval Matrix

### Standard Access

```text
Citizen
    ↓
Steward Approval
    ↓
Access Granted
```

### Administrative Access

```text
Ranger
    ↓
Steward Approval
    ↓
Wizard Approval
    ↓
Access Granted
```

### Emergency Access

```text
Requester
    ↓
Council Review
    ↓
King Approval
    ↓
Temporary Access Granted
```

---

## 📦 Entitlements

### PRANCING-PONY

**Ticketing System**

| Entitlement | Permission |
|-------------|------------|
| PP_USER | Submit Tickets |
| PP_APPROVER | Approve Requests |
| PP_ADMIN | Platform Administration |

### PALANTIR

**Security Operations**

| Entitlement | Permission |
|-------------|------------|
| PAL_READ | View Security Events |
| PAL_ANALYST | Investigate Events |
| PAL_ADMIN | Full Administration |

### RIVENDELL

**Identity Provider**

| Entitlement | Permission |
|-------------|------------|
| RIV_USER | Standard Authentication |
| RIV_ADMIN | Identity Administration |

---

## ⚔️ Segregation of Duties (SoD)

The following role combinations are prohibited.

| Role | Cannot Also Have |
|---------|---------|
| 👑 King | Auditor |
| 🧙 Wizard | Compliance Reviewer |
| Requester | Approver |
| PAL_ADMIN | PAL_AUDITOR |
| RIV_ADMIN | RIV_AUDITOR |

---

## 🔄 Identity Lifecycle

### Joiner

```text
Traveler Arrives
    ↓
Citizen Created
    ↓
Role Assigned
    ↓
Access Granted
```

### Mover

Examples:

```text
Strider
    ↓
Aragorn Elessar

Ranger
    ↓
King
```

```text
Gandalf the Grey
    ↓
Gandalf the White
```

Workflow:

```text
Role Change
    ↓
Access Review
    ↓
Group Membership Update
    ↓
Entitlements Recalculated
    ↓
Approval Recorded
```

### Leaver

Examples:

```text
Bilbo Baggins
    ↓
Sails West
```

```text
Saruman
    ↓
Removed from the Order
```

Workflow:

```text
Account Disabled
    ↓
Access Removed
    ↓
Group Memberships Revoked
    ↓
Identity Archived
```

---

## 🎯 Active Directory Group Naming Standards

### Role Groups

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

### Application Groups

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

### Resource Groups

```text
DL_FS_COUNCIL_RW

DL_FS_GONDOR_RW
DL_FS_GONDOR_RO

DL_FS_HOBBITON_RW
DL_FS_HOBBITON_RO
```

---

## 🎯 Governance Objectives

The One Ring Identity Platform is designed to demonstrate:

- Role-Based Access Control (RBAC)
- Active Directory Administration
- Identity Governance & Administration (IGA)
- Joiner / Mover / Leaver Processes
- Access Request Management
- Approval Workflows
- Segregation of Duties Enforcement
- Resource Permission Management
- Security Monitoring
- Identity-Centric Security Operations

---

## 🧙 Governance Principles

- Access is granted through Roles, not individual permissions.
- Access requests must follow the approval matrix.
- Privileged access requires additional approval.
- All access changes must be auditable.
- Segregation of Duties conflicts must be enforced.
- Leaver processes must remove access immediately upon termination.
- Resource access must be managed through group membership.
- Direct permissions on user accounts are prohibited.

---

> One Identity to Rule Them All.
>
> Even the smallest person can change the course of history.