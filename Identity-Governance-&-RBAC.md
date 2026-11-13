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




## 🌍 Access Tiers

| Tier | Role | Purpose |
|--------|--------|--------|
| Tier 0 | 👑 King | Full Platform Administration |
| Tier 1 | 🧙 Wizard | IAM Engineering |
| Tier 1 | 📜 LoreMaster | Security & Compliance |
| Tier 2 | 🛡️ Steward | Business Approvals |
| Tier 2 | 🏹 Ranger | Infrastructure Operations |
| Tier 2 | ⚒️ Smith | Systems Engineering |
| Tier 3 | 🏘️ Citizen | Standard User |
| Tier 3 | 🤝 Ally | Contractor |
| Tier 4 | 🎒 Traveler | Guest |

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
| Frodo | 🏘️ Citizen |
| Samwise | 🏘️ Citizen |
| Éomer | 🏹 Ranger |
| Gollum | 🎒 Traveler |

---

## 🏰 Systems

| System | Purpose |
|----------|----------|
| MINAS-TIRITH | Active Directory |
| OSGILIATH | Secondary Domain Controller |
| RIVENDELL | Identity Provider |
| WHITE-COUNCIL | Identity Governance |
| PRANCING-PONY | Ticketing |
| PALANTIR | Security Monitoring |
| MORIA | Secrets Management |

---

## 🔑 Access Matrix

| Role | Active Directory | Ticketing | IAM | Security |
|---------|---------|---------|---------|---------|
| 👑 King | Admin | Admin | Admin | Admin |
| 🧙 Wizard | Admin | User | Admin | Read |
| 📜 LoreMaster | Read | User | Read | Admin |
| 🛡️ Steward | None | Approver | None | None |
| 🏹 Ranger | Limited | User | None | Read |
| ⚒️ Smith | Limited | User | None | None |
| 🏘️ Citizen | None | Submit | None | None |
| 🎒 Traveler | None | Limited | None | None |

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

```text
Role Change
    ↓
Access Review
    ↓
Groups Updated
```

### Leaver

```text
Sails West
    ↓
Account Disabled
    ↓
Access Removed
    ↓
Identity Archived
```

---

## 🎯 Active Directory Group Naming Standard

### Role Groups

```text
SG_ROLE_KING
SG_ROLE_WIZARD
SG_ROLE_LOREMASTER
SG_ROLE_STEWARD
SG_ROLE_RANGER
SG_ROLE_SMITH
SG_ROLE_CITIZEN
SG_ROLE_ALLY
SG_ROLE_TRAVELER
```

### Application Groups

```text
SG_APP_PP_USER
SG_APP_PP_APPROVER
SG_APP_PP_ADMIN

SG_APP_PAL_READ
SG_APP_PAL_ANALYST
SG_APP_PAL_ADMIN

SG_APP_RIV_USER
SG_APP_RIV_ADMIN
```

---





## 🧙 Governance Principles

- Access is granted through Roles, not individual permissions.
- Access requests must follow the approval matrix.
- Privileged access requires additional approval.
- All access changes must be auditable.
- Segregation of Duties conflicts must be enforced.
- Leaver processes must remove access immediately upon termination.

---

> One Identity to Rule Them All.
>
> The right people should have the right access to the right resources at the right time, for the right reason.



