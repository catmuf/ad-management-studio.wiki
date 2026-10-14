# Security Audits & Executive Reports Guide

The **Security Audits** workspace in Active Directory Management Studio provides automated security posture auditing, directory hygiene scanning, privilege escalation forensics, and executive compliance reporting.

```mermaid
graph TD
    Select["Select Audit Category &amp; Threshold<br/>(21+ Automated Categories)"] --> Run["Click 'Run Audit'"]
    Run --> Engine["Audit Engine (ADService.psm1 &amp; AclService.psm1)"]
    Engine --> Findings["Interactive Findings Grid Displays Violations"]
    Findings --> HTML["Click 'HTML Executive Report'"]
    Findings --> CSV["Click 'Export CSV'"]
    Findings --> Remediate["1-Click Remediation<br/>(e.g. Reset AdminSDHolder Orphans, Enable OU Protection)"]
    HTML --> Browser["High-Contrast Executive Report with Remediation Guidance"]
```

---

## 🛡️ Comprehensive Audit Categories (21+ Assessments)

Active Directory Management Studio expands directory auditing far beyond basic checks, delivering 21 specialized audit assessments implemented across `ADService.psm1` and `AclService.psm1`:

| # | Audit Category | Threat / Security Risk | Severity | Detection Mechanism & Rule |
| :---: | :--- | :--- | :---: | :--- |
| **1** | **Inactive Users** | Stale accounts left behind by terminated personnel; high risk of credential harvesting. | 🟠 Medium | `lastLogonTimestamp` or `pwdLastSet` older than threshold days (30, 60, 90, 180). |
| **2** | **Passwords Never Expire** | Accounts immune to regular password expiration policies; susceptible to credential stuffing. | 🔴 High | `userAccountControl` bitmask contains `DONT_EXPIRE_PASSWORD` flag (`0x10000` / `65536`). |
| **3** | **Password Expiring Soon** | Accounts approaching expiration based on domain policy, risking sudden lockouts. | 🟡 Low | Evaluates `pwdLastSet` against domain `maxPwdAge` ticks to project impending expiration dates. |
| **4** | **Expired Accounts** | Contractor or temporary accounts past their designated expiration date that remain enabled. | 🟠 Medium | Evaluates `accountExpires` FileTime timestamp against current UTC time (`accountExpires <= now`). |
| **5** | **Disabled Accounts** | Dormant disabled accounts cluttering groups and containers. | ⚪ Low | `userAccountControl` bitmask contains `ACCOUNTDISABLE` flag (`0x0002` / `2`). |
| **6** | **Password Not Required** | Critical vulnerability: accounts permitted to have blank/empty passwords. | 🟣 Critical | `userAccountControl` bitmask contains `PASSWD_NOTREQD` flag (`0x0020` / `32`). |
| **7** | **Locked Out Accounts** | Accounts locked out due to brute-force credential attacks or broken service dependencies. | 🟡 Low | `lockoutTime >= 1` and `badPwdCount > 0`. |
| **8** | **Privileged Accounts (Admins)** | Broad administrative footprint across tier-0 security groups. | 🟣 Critical | Principals in `Domain Admins`, `Enterprise Admins`, `Schema Admins`, `Administrators`, or with `adminCount=1`. |
| **9** | **Empty Groups** | Abandoned groups that clutter ACL delegations and access reviews. | ⚪ Low | `objectClass = 'group'` where `member` attribute is empty or null. |
| **10** | **Unprotected OUs** | Organizational Units vulnerable to accidental deletion disasters. | 🔴 High | Organizational Units where `ProtectedFromAccidentalDeletion = $false`. |
| **11** | **Service Accounts (SPNs)** | User accounts with Service Principal Names vulnerable to offline Kerberoasting. | 🔴 High | Non-computer user accounts possessing valid `servicePrincipalName` attributes. |
| **12** | **Inactive Computers** | Stale computer accounts whose machine trust relationship with the domain may be broken. | 🟠 Medium | Computer objects where `lastLogonTimestamp` exceeds the inactivity cutoff threshold. |
| **13** | **Recently Created Users** | Audits unauthorized onboarding and validates recent account creation velocity. | 🔵 Informational | `whenCreated` timestamp falls within the specified evaluation window (e.g. past 7, 30, or 60 days). |
| **14** | **Incomplete Profiles** | Provisioned active accounts missing essential identity metadata (email, department, phone, title). | 🟡 Low | Active accounts (`!(UAC & 2)`) where `mail`, `department`, `telephoneNumber`, or `title` is null. |
| **15** | **AdminCount=1 Orphan Accounts** | Former administrative accounts removed from groups where DACL inheritance remains severed. | 🔴 High | Accounts with `adminCount=1` that no longer belong to any protected group and have inheritance blocked. |
| **16** | **Password Settings Objects (PSO)** | Audits Fine-Grained Password Policies (FGPP) and password policy precedence. | 🔵 Informational | Catalogs all `msDS-PasswordSettings` objects, lockout thresholds, complexity rules, and precedence. |
| **17** | **Circular Group Memberships** | Infinite recursion loops in nested group structures causing Kerberos PAC bloat and LSASS crashes. | 🔴 High | Depth-First Search (DFS) cycle detection scanning nested groups to find recursion chains (A ➔ B ➔ A). |
| **18** | **Orphaned Accounts** | Active user accounts whose `manager` attribute points to a non-existent or deleted DN. | 🟡 Low | Evaluates `manager` DN references against the live directory database to isolate broken pointers. |
| **19** | **Never Logged In Users** | Staged or forgotten accounts that were provisioned but have never established a logon session. | 🟠 Medium | Accounts where `lastLogon` and `lastLogonTimestamp` are null or 0. |
| **20** | **Pre-Win 2000 Compatible Access** | Legacy security hole: Anonymous or unauthenticated users granted broad directory read rights. | 🔴 High | Audits members of the built-in `Pre-Windows 2000 Compatible Access` group (`Everyone`, `Anonymous`). |
| **21** | **Tombstoned Deleted Objects** | Inspects deleted objects retained in the Active Directory Recycle Bin awaiting lifetime expiration. | ⚪ Low | Queries `CN=Deleted Objects` container using the LDAP show-deleted control (OID `1.2.840.113556.1.4.417`). |

---

## 🔒 Deep Dive: AdminSDHolder & SDProp Orphan Remediation

The **Security Descriptor Propagator (SDProp)** is a built-in Active Directory background process running every 60 minutes on the Primary Domain Controller (PDC) Emulator. Its role is to protect privileged accounts by stamping `adminCount = 1`, breaking DACL inheritance, and enforcing the permissions defined on the `CN=AdminSDHolder,CN=System,DC=...` container.

```mermaid
flowchart TD
    UserInAdmin["User added to Domain Admins"] --> SDPropRuns["SDProp Runs on PDC Emulator<br/>(Every 60 Minutes)"]
    SDPropRuns --> Enforce["AdminSDHolder ACL Applied:<br/>1. adminCount set to 1<br/>2. DACL Inheritance Disabled"]
    
    UserRemoved["User REMOVED from Domain Admins"] --> TheOrphanProblem{"Does Active Directory<br/>Restore Inheritance?"}
    TheOrphanProblem -->|No! Default AD Behavior| OrphanedState["Account Remains an 'Orphan':<br/>- adminCount stays 1<br/>- Inheritance stays DISABLED<br/>- Cannot be managed by Helpdesk"]
    
    OrphanedState --> ADStudioScan["AD Management Studio<br/>Find-AdminSDHolderOrphans"]
    ADStudioScan --> ResetOrphan["1-Click Remediation<br/>Reset-AdminSDHolderOrphan<br/>1. Clears adminCount<br/>2. Re-enables Inheritance"]
    ResetOrphan --> TriggerSDProp["Instant PDC Force Trigger<br/>Invoke-ADSDPropTask<br/>runProtectAdminGroupTask=1"]
```

### The AdminSDHolder Orphan Problem
When a user is removed from a protected administrative group (e.g. a technician leaves the `Domain Admins` or `Account Operators` team):
* **Active Directory DOES NOT clear `adminCount`**: The attribute remains set to `1`.
* **Active Directory DOES NOT restore inheritance**: The account retains a custom, uninherited security descriptor.
* **Operational Consequence**: OU-level Helpdesk staff cannot reset the user's password, update contact information, or unlock the account, creating administrative friction.

### Diagnostic & Remediation Cmdlets in `AclService.psm1`:
1. **`Find-AdminSDHolderOrphans`**:
   Scans the directory for objects with `adminCount=1`, verifies their current group memberships against all protected group templates, and inspects whether DACL inheritance is blocked (`SE_DACL_PROTECTED`). Returns all true orphaned principals.
2. **`Reset-AdminSDHolderOrphan -Identity <DN>`**:
   Atomically clears the `adminCount` attribute and invokes .NET DirectoryEntry `SetAccessRuleProtection($false, $true)` to re-enable ACL inheritance while preserving explicit ACEs.
3. **`Reset-AllAdminSDHolderOrphans`**:
   Executes bulk remediation across all discovered orphans in the domain, logging the outcome of each principal.
4. **`Invoke-ADSDPropTask`**:
   Bypasses the default 60-minute background wait cycle by sending an operational modification to the PDC Emulator's RootDSE:
   ```powershell
   # Forces immediate execution of SDProp on the PDC
   $de = [System.DirectoryServices.DirectoryEntry]::new("LDAP://$pdcServer/RootDSE")
   $de.Put("runProtectAdminGroupTask", 1)
   $de.SetInfo()
   ```

---

## 📊 High-Contrast HTML Executive Reports

Clicking **📄 HTML Executive Report** compiles a standalone, executive-ready HTML document with responsive high-contrast styling:

```
+------------------------------------------------------------------------------------+
|  🛡️ ACTIVE DIRECTORY SECURITY POSTURE & HYGIENE REPORT                              |
|  Target Domain: corp.example.com | PDC Emulator: DC01.corp.example.com             |
|  Scan Date: 2026-10-14 09:30 UTC | Overall Risk Rating: HIGH RISK                   |
+------------------------------------------------------------------------------------+
|  EXECUTIVE SUMMARY METRICS:                                                        |
|  [Critical: 2]   [High: 14]   [Medium: 28]   [Low: 5]   [Clean: 8 Categories]      |
+------------------------------------------------------------------------------------+
|  VIOLATIONS MANIFEST:                                                              |
|  Identity: svc_sql_report | Category: Service Accounts (SPNs) | Risk: HIGH         |
|  Identity: bsmith         | Category: AdminCount=1 Orphan     | Risk: HIGH         |
|  Identity: test_temp      | Category: Password Not Required   | Risk: CRITICAL     |
+------------------------------------------------------------------------------------+
|  ACTIONABLE SYSADMIN REMEDIATION GUIDANCE:                                         |
|  1. Passwords Not Required: Immediately enforce strong passwords or disable test.  |
|  2. AdminCount Orphans: Run 1-click Reset-AllAdminSDHolderOrphans in AclService.   |
|  3. Kerberoasting SPNs: Migrate high-privilege service accounts to Group Managed   |
|     Service Accounts (gMSAs) with 128-character rolling passwords.                 |
+------------------------------------------------------------------------------------+
```

### Report Architecture & Features:
* **Severity Matrix**: Categorizes violations into **Critical**, **High**, **Medium**, and **Low** tiers based on exploitability and impact.
* **High-Contrast Dark/Light Responsive CSS**: Renders cleanly on screens and compiles into crisp, formatted pages when printed to PDF or physical media.
* **Full Object Context**: Lists SamAccountName, Display Name, Container Location (OU), Last Logon date, and specific offending attribute values.
* **Prescriptive Remediation**: Every audit category includes concrete, actionable PowerShell commands and step-by-step administrative remediation guidance.

---

## ⚙️ Scheduled Headless Execution via CLI (`ad-studio-cli.ps1`)

Active Directory Management Studio provides full unattended execution capabilities via the headless command-line interface in `tools/ad-studio-cli.ps1`.

### Command Syntax & Examples

```powershell
# 1. Run all 21 security audits and generate an executive HTML report
.\tools\ad-studio-cli.ps1 -Audit -Category All -OutReport "C:\Reports\AD_Security_Audit.html"

# 2. Run Inactive Users audit with a custom 60-day threshold and export to CSV
.\tools\ad-studio-cli.ps1 -Audit -Category InactiveUsers -Days 60 -OutReport "C:\Reports\Stale_Users.csv" -ReportFormat CSV

# 3. Audit high-risk accounts with Passwords Never Expire targeting a specific DC
.\tools\ad-studio-cli.ps1 -Audit -Category PasswordsNeverExpire -Server "dc01.corp.example.com" -OutReport "C:\Reports\NeverExpire.json" -ReportFormat JSON

# 4. Quiet unattended execution for monitoring and alert pipelines
.\tools\ad-studio-cli.ps1 -Audit -Category AdminCount -Quiet -OutReport "C:\Reports\AdminCount_Orphans.html"
```

### Automation via Windows Task Scheduler

To generate automated weekly security compliance reports:

```powershell
$action = New-ScheduledTaskAction -Execute "powershell.exe" `
    -Argument "-NoProfile -ExecutionPolicy Bypass -Command `"& 'C:\Path\To\ad-management-studio\tools\ad-studio-cli.ps1' -Audit -Category All -OutReport 'C:\AuditReports\Weekly_AD_Report.html'`""

$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At 06:00AM

$principal = New-ScheduledTaskPrincipal -UserId "SYSTEM" -LogonType ServiceAccount -RunLevel Highest

Register-ScheduledTask -TaskName "AD Studio - Weekly Security Audit" -Action $action -Trigger $trigger -Principal $principal -Description "Automated weekly Active Directory security posture and hygiene audit."
```

---

## 🔗 Related Documentation
* [Architecture & Technical Design](Architecture-and-Design)
* [Configuration & Customization Guide](Configuration-and-Customization)
* [Installation and Prerequisites](Installation-and-Prerequisites)
* [Troubleshooting & FAQ](Troubleshooting-and-FAQ)
