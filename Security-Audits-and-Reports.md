# Security Audits & Executive Reports Guide

The **Security Audits** workspace automates vulnerability discovery, hygiene inspections, and directory compliance reporting.

```mermaid
graph TD
    Select["Select Audit Category &amp; Inactivity Threshold"] --> Run["Click 'Run Audit'"]
    Run --> Findings["Findings Grid Displays Violations"]
    Findings --> HTML["Click 'HTML Executive Report'"]
    Findings --> CSV["Click 'Export CSV'"]
    HTML --> Browser["Interactive HTML Report with Severity Badges &amp; Remediation Guidance"]
```

---

## 1. Automated Audit Categories

Active Directory Management Studio includes 8 automated security assessments:

| Audit Category | Threat / Risk Addressed | Risk Level | Detection Mechanism |
| :--- | :--- | :--- | :--- |
| **Inactive Users** | Stale accounts left behind by terminated contractors or employees. | 🟠 Medium | `lastLogonTimestamp` or `pwdLastSet` older than threshold days (30, 60, 90, 180). |
| **Passwords Never Expire** | Accounts immune to password aging policies; prone to credential stuffing. | 🔴 High | `userAccountControl` bitmask has `DONT_EXPIRE_PASSWORD` flag (`0x10000`). |
| **Locked Out Accounts** | Accounts targeted by brute force attacks or broken service dependencies. | 🟡 Low | `lockoutTime >= 1` and account status locked. |
| **Privileged Accounts (Admins)**| AdminSDHolder protected accounts with elevated directory permissions. | 🟣 Critical | `adminCount = 1` across Domain Admins, Enterprise Admins, and Schema Admins. |
| **Empty Groups** | Orphaned groups that clutter ACLs and permission delegation models. | 🟢 Low | `objectClass = 'group'` where `member` attribute is empty/null. |
| **Unprotected OUs** | Containers susceptible to accidental deletion disasters. | 🟠 High | `ProtectedFromAccidentalDeletion = $false` on Organizational Units. |
| **Service Accounts (SPNs)** | Accounts vulnerable to offline Kerberoasting attacks. | 🔴 High | Non-computer user accounts possessing a valid `servicePrincipalName`. |
| **Inactive Computers** | Stale computer join objects whose trust relationship may be severed. | 🟠 Medium | Computer accounts with `lastLogonTimestamp` exceeding threshold. |

---

## 2. Generating HTML Executive Reports

Clicking **📄 HTML Executive Report** compiles a standalone, executive-ready HTML document:

### Executive Report Elements
- **Executive Summary Header**: Details the target domain, scan timestamp, total findings count, and risk level.
- **Risk Severity Badge**: Color-coded indicator (Critical, High, Medium, Low).
- **Audit Findings Table**: Full details on all flagged objects, including SamAccountName, DisplayName, OU Location, and Last Activity date.
- **Remediation Plan**: Prescriptive, actionable steps for SysAdmins to remediate the identified risks.

```
+-----------------------------------------------------------------------------+
|  🛡️ ACTIVE DIRECTORY SECURITY AUDIT REPORT                                  |
|  Target Domain: corp.example.com | Audit: Passwords Never Expire            |
|  Status: 14 Findings Detected | Severity: HIGH RISK                         |
+-----------------------------------------------------------------------------+
|  Findings Manifest:                                                         |
|  - jsmith (John Smith) - OU=Staff,DC=corp,DC=example,DC=com                |
|  - svc_backup (Backup Service) - OU=Services,DC=corp,DC=example,DC=com      |
+-----------------------------------------------------------------------------+
|  Remediation Recommendations:                                               |
|  1. Review all flagged user accounts with business owners.                  |
|  2. Enforce standard password aging or migrate service accounts to gMSAs.   |
+-----------------------------------------------------------------------------+
```
