# 🧙 One Ring Identity Platform (ORIP)

> *One Identity to Rule Them All.*

One Ring Identity Platform (ORIP) is a Lord of the Rings themed enterprise Identity & Access Management environment designed to simulate real-world authentication, authorization, governance, provisioning, and security operations.

---

## 🌍 Environment Overview

| Component | Platform |
|------------|------------|
| Hypervisor | Microsoft Hyper-V |
| Domain | middleearth.local |
| Primary Directory | Active Directory |
| Identity Provider | Keycloak |
| Identity Governance | MidPoint |
| Service Management | GLPI |
| Security Monitoring | Wazuh |
| Secrets Management | Vault |

---

# 📚 Documentation

## 🏛️ Architecture

| Document | Description |
|-----------|-------------|
| [[Architecture]] | High-level platform architecture |
| [[Server Inventory]] | Complete server inventory and specifications |
| [[Roadmap]] | Deployment roadmap and milestones |

---

## 🔐 Identity & Governance

| Document | Description |
|-----------|-------------|
| [[Identity Governance & RBAC]] | Roles, responsibilities, and access model |
| [[Application Entitlement Catalog]] | Application permissions and entitlement mapping |
| [[Approval Matrix]] | Access request approval requirements |

---

## 🏰 Active Directory

| Document | Description |
|-----------|-------------|
| [[AD Design]] | Active Directory structure and OU hierarchy |
| [[Naming Standards]] | Naming conventions for users, groups, and systems |
| [[Group Strategy]] | Security group design and implementation |

---

## 🎫 Service Management

| Document | Description |
|-----------|-------------|
| [[Council Requests]] | Access request and approval workflows |
| [[Service Catalog]] | Available services and request types |

---

## ⚙️ Infrastructure

| Document | Description |
|-----------|-------------|
| [[Hyper-V Build]] | Hyper-V deployment and configuration |
| [[Network Design]] | IP addressing and network architecture |
| [[DNS Design]] | DNS architecture and records |

---

## 🛡️ Security Operations

| Document | Description |
|-----------|-------------|
| [[Security Monitoring]] | Logging, alerting, and monitoring strategy |
| [[Segregation of Duties]] | SoD conflict definitions |
| [[Audit Strategy]] | Audit controls and reporting |

---

## 📖 Project Management

| Document | Description |
|-----------|-------------|
| [[Build Log]] | Daily deployment journal |
| [[Lessons Learned]] | Issues encountered and resolutions |
| [[Change Log]] | Significant platform changes |

---

# 🏰 Server Inventory

| Hostname | Role |
|------------|------------|
| MINAS-TIRITH | Primary Domain Controller |
| OSGILIATH | Secondary Domain Controller |
| RIVENDELL | Identity Provider |
| WHITE-COUNCIL | Identity Governance |
| PRANCING-PONY | Service Management |
| PALANTIR | Security Operations |
| MORIA | Secrets Management |

---

# 🚀 Current Phase

## Phase 2: Identity Administration & RBAC

### Completed

- [x] Hyper-V Deployment
- [x] Virtual Network Configuration
- [x] MINAS-TIRITH Build
- [x] Active Directory Forest Deployment
- [x] Organizational Unit Design
- [x] User Population
- [x] Security Group Framework

### In Progress

- [ ] Role Assignment
- [ ] RBAC Implementation
- [ ] ME-FS01 Deployment
- [ ] AGDLP Design

### Upcoming

- [ ] Keycloak Deployment
- [ ] MidPoint Deployment
- [ ] GLPI Deployment
---

## Planned Infrastructure Expansion

| Hostname | Role |
|-----------|-----------|
| ME-FS01 | File Services |
| MORDOR-RED01 | Adversary Simulation |
| PALANTIR | Security Monitoring |
| WHITE-COUNCIL | Identity Governance |
| PRANCING-PONY | Service Desk |


# 🗺️ Project Roadmap

```text
Infrastructure
      ↓
Active Directory
      ↓
Service Management
      ↓
Identity Provider
      ↓
Identity Governance
      ↓
Security Operations
      ↓
Automation
      ↓
Production Simulation
```

---

> Even the smallest person can change the course of the future.