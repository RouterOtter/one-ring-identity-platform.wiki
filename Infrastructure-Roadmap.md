---

# 🖥️ Infrastructure Roadmap

## Current Infrastructure

| Hostname | Role | Status |
|------------|------------|------------|
| MINAS-TIRITH | Primary Domain Controller | ✅ Active |
| ME-FS01 | File Services | 🚧 Under Construction |

---

## Planned Infrastructure

| Hostname | Role |
|------------|------------|
| OSGILIATH | Secondary Domain Controller |
| RIVENDELL | Identity Provider (Keycloak) |
| WHITE-COUNCIL | Identity Governance Platform (MidPoint) |
| PRANCING-PONY | Service Management (GLPI) |
| PALANTIR | Security Monitoring (Wazuh) |
| MORIA | Secrets Management (Vault) |
| MORDOR-RED01 | Adversary Simulation Platform |

---

## Platform Roles

### MINAS-TIRITH

**Purpose:** Core Identity Infrastructure

```text
Primary Domain Controller
DNS Server
Authentication Authority
Group Policy Management
Identity Source of Authority
```

---

### OSGILIATH

**Purpose:** Directory Resilience

```text
Secondary Domain Controller
DNS Redundancy
Disaster Recovery
Authentication Failover
Replication Services
```

---

### ME-FS01

**Purpose:** Resource Services

```text
File Services
SMB Shares
NTFS Permissions
AGDLP Demonstration Platform
Department Resource Hosting
```

---

### RIVENDELL

**Purpose:** Identity Provider

```text
Keycloak
Single Sign-On (SSO)
Federation Services
MFA Integration
External Identity Management
```

---

### WHITE-COUNCIL

**Purpose:** Identity Governance Administration

```text
MidPoint
Identity Lifecycle Management
Role Management
Access Reviews
Certification Campaigns
Approval Workflows
```

---

### PRANCING-PONY

**Purpose:** Service Management

```text
GLPI
Service Desk
Access Requests
Change Management
Ticket Management
Approval Tracking
```

---

### PALANTIR

**Purpose:** Security Operations

```text
Wazuh
Security Monitoring
Threat Detection
Identity Monitoring
Audit Collection
Alert Management
```

---

### MORIA

**Purpose:** Secrets Management



## Infrastructure Lifecycle

```text
MINAS-TIRITH
        │
        ▼
ME-FS01
        │
        ▼
OSGILIATH
        │
        ▼
PRANCING-PONY
        │
        ▼
RIVENDELL
        │
        ▼
WHITE-COUNCIL
        │
        ▼
PALANTIR
        │
        ▼
MORDOR-RED01





