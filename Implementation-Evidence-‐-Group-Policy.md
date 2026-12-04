# Group Policy Implementation Evidence

This page contains implementation evidence demonstrating centralized endpoint management through Microsoft Group Policy within the One Ring Identity Platform (ORIP).

---

## Overview

Group Policy was implemented to provide centralized management of domain-joined systems and user environments.

The first policy deployment focused on validating ORIP's ability to manage user workstations through Active Directory.

---

## Environment

### Domain

```text
middleearth.local
```

### Domain Controller

```text
ME-DC01
```

### Workstation

```text
SHIRE-WS01
```

### Test User

```text
middleearth\frodobaggins
```

---

## Group Policy Object

### Policy Name

```text
ORIP - Interactive Logon Banner
```

Purpose:

```text
Display organizational security and governance messaging
prior to user authentication.
```

---

## Configuration
<img width="725" height="481" alt="image" src="https://github.com/user-attachments/assets/30106547-e060-4f07-8c39-d9a3cec93eb4" />
<img width="954" height="720" alt="image" src="https://github.com/user-attachments/assets/5841cc30-a4cd-483a-b747-061f96b7667a" />
<img width="1140" height="739" alt="image" src="https://github.com/user-attachments/assets/db32da30-9380-41a0-ba50-873ba83bd2b2" />
<img width="751" height="523" alt="image" src="https://github.com/user-attachments/assets/e8504f18-e1fc-4ae0-a26b-8d9250471b6f" />


### Policy Location

```text
Computer Configuration
 └─ Policies
     └─ Windows Settings
         └─ Security Settings
             └─ Local Policies
                 └─ Security Options
```

### Interactive Logon Title

```text
One Ring Identity Platform
```

### Interactive Logon Message

```text
Welcome to Middle-Earth.

This system is managed by the One Ring Identity Platform.

Access is monitored and governed through RBAC policies.
```

---

## Deployment

### GPO Link

```text
middleearth.local
```

### Target Endpoint

```text
SHIRE-WS01
```

### Policy Refresh

```cmd
gpupdate /force
```

---

## Validation Evidence

### Interactive Logon Banner

The following screenshot demonstrates successful policy application on SHIRE-WS01.

> <img width="1366" height="866" alt="image" src="https://github.com/user-attachments/assets/acd5d6be-ef1b-40ce-933f-54fe039ef3d0" />

---

## Validation Results

### Expected Result

```text
Group Policy applies security banner
prior to interactive user logon.
```

### Actual Result

```text
Security banner displayed successfully.
```

### Status

✅ Passed

---

## Impact

This implementation validates:

```text
ME-DC01
    ↓
Group Policy
    ↓
SHIRE-WS01
    ↓
User Experience
```

The successful deployment confirms:

- Domain trust functionality
- Group Policy processing
- Active Directory management
- Centralized endpoint administration

---

## Future Policies

### Planned

```text
Drive Mapping

Desktop Wallpaper

Password Policies

Security Baselines

Folder Redirection

Role-Based Endpoint Restrictions
```

### Example

```text
SG_ROLE_CITIZEN
    ↓
GPO Targeting
    ↓
H: Drive Mapping
    ↓
\\ME-FS01\Hobbiton
```

---

## Lessons Learned

- Group Policy is an effective method for centralized workstation management.
- Domain-joined endpoints successfully process policies from Active Directory.
- GPO validation provides a foundation for future RBAC-based user experience customization.
- Endpoint management complements Identity Governance and Access Management capabilities within ORIP.

---

> One Policy to Rule Them All.