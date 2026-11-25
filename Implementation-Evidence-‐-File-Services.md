# File Services Implementation Evidence

This page contains implementation evidence for file services deployed within the One Ring Identity Platform (ORIP).

---

## ME-FS01 Deployment

### Server Information

```text
Hostname: ME-FS01

Role:
File Services
SMB Shares
Resource Authorization
AGDLP Demonstration Platform
```

---

## Domain Membership

### Joined to Domain

```text
middleearth.local
```

### Evidence

[Insert Screenshot]

---

## File Services Role

### Installed Roles

```text
FS-FileServer
```

### Evidence

[Insert Screenshot]

---

## Share Structure

### Folder Layout

```text
C:\Shares
├─ Council
├─ Gondor
└─ Hobbiton
```

### Evidence

<img width="875" height="682" alt="FS01" src="https://github.com/user-attachments/assets/98db1752-a924-4d54-841c-e35c85a60757" />


---

## SMB Shares

### Implemented Shares

```text
\\ME-FS01\Council

\\ME-FS01\Gondor

\\ME-FS01\Hobbiton
```

### Evidence

[Insert Screenshot]

---

## Resource Groups

### Implemented Groups

```text
DL_FS_COUNCIL_RW

DL_FS_GONDOR_RW
DL_FS_GONDOR_RO

DL_FS_HOBBITON_RW
DL_FS_HOBBITON_RO
```

### Purpose

- Resource authorization
- AGDLP implementation
- RBAC enforcement

---

## Future AGDLP Validation

```text
User
    ↓
Role Group
    ↓
Domain Local Group
    ↓
NTFS Permission
    ↓
SMB Share Access
```

Example:

```text
Frodo
    ↓
GG_ROLE_CITIZEN
    ↓
DL_FS_HOBBITON_RO
    ↓
Read Access to \\ME-FS01\Hobbiton
```

---

## Deployment Status

| Component | Status |
|------------|------------|
| Domain Joined | ✅ Implemented |
| File Services Installed | ✅ Implemented |
| Folder Structure | ✅ Implemented |
| SMB Shares | ✅ Implemented |
| AGDLP | 🚧 In Progress |
| NTFS Permissions | ⏳ Planned |
| Access Validation | ⏳ Planned |