# Headless CLI Automation & Scripting Guide
### Unattended Directory Exports, Scheduled Hygiene Audits, LDAP-SQL & LDIF Batch Processing

**Active Directory Management Studio v2.5** provides a robust, non-interactive command-line automation tier designed for Systems Administrators, DevOps engineers, and SecOps operators. Engineered for headless execution in **CI/CD deployment pipelines**, **Windows Task Scheduler jobs**, and **automated compliance reporting**, the CLI delivers full feature parity with dedicated enterprise utilities such as Softerra's `laimex.exe`.

---

## 🌟 CLI Architecture & Execution Model

The automation suite consists of two complementary command-line tools located in the application repository:

```mermaid
graph TD
    Trigger["⏱️ Automation Trigger<br/>(Task Scheduler / CI/CD / PowerShell Console)"]

    subgraph CLITools ["Command-Line Entrypoints"]
        StudioCli["⚡ tools/ad-studio-cli.ps1<br/>Multi-Engine Automation Orchestrator"]
        ExportCli["📤 Export-ADToolCli.ps1<br/>High-Throughput Batch Exporter (laimex parity)"]
    end

    subgraph Modes ["Operational Execution Modes"]
        ExportMode["📦 Batch Directory Export<br/>(-Export / -Format CSV|JSON|LDIF|SCIM|DSML)"]
        AuditMode["🛡️ Security & Hygiene Audits<br/>(-Audit -Category All|Inactive|AdminCount)"]
        SqlMode["💻 Headless LDAP-SQL Query<br/>(-QuerySQL -Query 'SELECT...')"]
        LdifMode["📝 Scripted RFC 2849 LDIF<br/>(-ImportLDIF -DryRun)"]
    end

    subgraph ServiceLayer ["Dual-Engine Service Core"]
        Engine["Dual-Engine Directory Access<br/>(RSAT ActiveDirectory + ADSI / S.DS.P Fallback)"]
        ExportSvc["Modules/ExportService.psm1"]
        ValidSvc["Modules/ValidationService.psm1"]
        ConfigSvc["Modules/ConfigService.psm1"]
    end

    subgraph Targets ["Active Directory & Infrastructure"]
        DC["Target Domain Controller<br/>(Port 389 LDAP / 636 LDAPS / 3268 GC)"]
        Reports["📄 High-Contrast Executive HTML Reports<br/>& Formatted CSV/JSON/LDIF Datasets"]
    end

    Trigger --> StudioCli
    Trigger --> ExportCli
    StudioCli --> ExportMode
    StudioCli --> AuditMode
    StudioCli --> SqlMode
    StudioCli --> LdifMode
    ExportCli --> ExportMode

    ExportMode --> ServiceLayer
    AuditMode --> ServiceLayer
    SqlMode --> ServiceLayer
    LdifMode --> ServiceLayer

    ServiceLayer --> DC
    DC --> Reports
```

### Core Design Philosophy
- **Unattended Execution**: Zero interactive GUI popups, modal confirmation dialogs, or hanging prompts. All operations are controlled strictly via flags and configuration files.
- **Dual-Engine Auto-Fallback**: Seamlessly operates on domain controllers and administrative workstations with the RSAT `ActiveDirectory` module, and automatically transitions to native .NET `System.DirectoryServices.Protocols` (S.DS.P) and ADSI on minimal member servers or Windows 10/11 endpoints without RSAT.
- **Deterministic Exit Codes**: Returns distinct process exit codes (`0`, `1`, `2`, `3`, `99`) for straightforward evaluation within PowerShell scripts, bash runners, Jenkins, GitLab CI, and GitHub Actions.
- **High-Performance Memory Paging**: Utilizes LDAP server-side paging (RFC 2696) with configurable page sizes (default: 1,000 objects), enabling uninterrupted extraction of directory partitions containing hundreds of thousands of objects without memory exhaustion.

---

## 1. Quick-Reference: Command-Line Utilities

| Utility | Location | Primary Purpose & Capabilities |
| :--- | :--- | :--- |
| **`ad-studio-cli.ps1`** | `tools/ad-studio-cli.ps1` | The master automation orchestrator. Executes 4 primary modes: `-Export` (LDAP search export), `-Audit` (Security posture audit + HTML report), `-QuerySQL` (Headless SQL execution), and `-ImportLDIF` (LDIF script execution with `-DryRun` validation). |
| **`Export-ADToolCli.ps1`** | `./Export-ADToolCli.ps1` | High-speed dedicated directory data exporter providing exact behavioral equivalence to Softerra's `laimex.exe`. Supports CSV, JSON, RFC 2849 LDIF, and RFC 7643 SCIM 2.0 with argument file (`@args.txt`) parameter splatting. |

---

## 2. Command-Line Syntax & Parameters

### 2.1. Parameter Reference Matrix (`tools/ad-studio-cli.ps1`)

```powershell
.\tools\ad-studio-cli.ps1 [-Export | -ImportLDIF | -Audit | -QuerySQL] [Options]
```

| Parameter | Mode | Type | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`-Export`** | Export | `[switch]` | False | Activates Directory Query & Export mode. |
| **`-Filter`** | Export | `[string]` | `(objectClass=*)` | RFC 4515 LDAP search filter string. |
| **`-BaseDN`** | Export / SQL | `[string]` | RootDSE | Search root container Distinguished Name. |
| **`-Scope`** | Export | `[string]` | `Subtree` | LDAP search scope: `Subtree`, `OneLevel`, or `Base`. |
| **`-Format`** | Export | `[string]` | `CSV` | Output serialization format: `CSV`, `JSON`, `LDIF`. |
| **`-OutFile`** | Export / SQL | `[string]` | Stdout | Destination file path. If omitted, streams to stdout. |
| **`-Properties`** | Export | `[string[]]`| All | Array or comma-delimited list of AD attributes to load. |
| **`-Delimiter`** | Export / Audit| `[string]`| `;` | Delimiter character for CSV output formats. |
| **`-ImportLDIF`** | LDIF | `[switch]` | False | Activates RFC 2849 LDIF script processing mode. |
| **`-InFile`** | LDIF | `[string]` | (Required)| Source path to the `.ldif` file to parse and apply. |
| **`-DryRun`** | LDIF | `[switch]` | False | Simulates LDIF modifications without committing writes. |
| **`-Audit`** | Audit | `[switch]` | False | Activates Automated Security Posture & Hygiene mode. |
| **`-Category`** | Audit | `[string]` | `All` | Target audit category (e.g., `InactiveUsers`, `AdminCount`). |
| **`-Days`** | Audit | `[int]` | `90` | Inactivity or cutoff threshold in days. |
| **`-OutReport`** | Audit | `[string]` | Stdout | Destination file path for generated audit report. |
| **`-ReportFormat`**| Audit | `[string]` | `HTML` | Report format: `HTML`, `CSV`, `JSON`, or `Text`. |
| **`-QuerySQL`** | SQL | `[switch]` | False | Activates Headless LDAP-SQL execution mode. |
| **`-Query`** | SQL | `[string]` | (Required)| ANSI-style SQL query string to parse and execute. |
| **`-QueryFormat`** | SQL | `[string]` | `Table` | Display format: `Table` (console), `CSV`, or `JSON`. |
| **`-Server`** | Global | `[string]` | Auto-detect| Target Domain Controller hostname or IP override. |
| **`-Profile`** | Global | `[string]` | Default | Named connection profile loaded from `config.json`. |
| **`-ConfigPath`** | Global | `[string]` | `config.json`| Path to custom configuration JSON file. |
| **`-Quiet`** | Global | `[switch]` | False | Suppresses ASCII banners and logs; outputs data only. |
| **`-Help`** | Global | `[switch]` | False | Displays syntax reference, parameters, and examples. |

---

## 3. Batch Directory Exporting

The export subsystem extracts directory objects based on RFC 4515 LDAP search filters and serializes them into enterprise formats.

### 3.1. Supported Export Formats
1. **CSV (Comma/Semicolon Separated Values)**: Optimized for spreadsheets, database ingestion, and SIEM ingestion. Supports multi-valued attributes and customizable delimiters (`-Delimiter ";"`).
2. **JSON (JavaScript Object Notation)**: Structured hierarchical JSON arrays with nested attribute mappings.
3. **RFC 2849 LDIF**: Standard LDAP Data Interchange Format, complete with Base64 encoding for binary/UTF-8 attributes.
4. **RFC 7643 SCIM 2.0 JSON**: Formatted for cloud identity federation (Azure AD, Okta, PingFederate, AWS IAM Identity Center).
5. **OASIS DSML v2 XML**: Directory Services Markup Language v2 for enterprise SOAP/XML identity bus architectures.

### 3.2. Exporting with `tools/ad-studio-cli.ps1`
```powershell
# Export all active user accounts to a semicolon-delimited CSV
.\tools\ad-studio-cli.ps1 -Export `
    -Filter "(&(objectCategory=person)(objectClass=user)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))" `
    -Properties sAMAccountName,displayName,mail,department,title `
    -Format CSV `
    -Delimiter ";" `
    -OutFile "C:\Exports\active_users.csv"

# Export security groups and their descriptions to JSON
.\tools\ad-studio-cli.ps1 -Export `
    -Filter "(&(objectCategory=group)(groupType:1.2.840.113556.1.4.803:=2147483648))" `
    -BaseDN "OU=Security Groups,DC=corp,DC=example,DC=com" `
    -Scope Subtree `
    -Format JSON `
    -OutFile "C:\Exports\security_groups.json"

# Export computer accounts to standard RFC 2849 LDIF format
.\tools\ad-studio-cli.ps1 -Export `
    -Filter "(objectCategory=computer)" `
    -Format LDIF `
    -OutFile "C:\Exports\domain_computers.ldif"
```

### 3.3. High-Throughput Exporting with `Export-ADToolCli.ps1`
`Export-ADToolCli.ps1` is optimized for high-volume batch extraction with automatic naming context resolution and argument file support:

```powershell
# Export engineering department to RFC 7643 SCIM 2.0 format
.\Export-ADToolCli.ps1 -Format SCIM `
    -Filter "(department=Engineering)" `
    -FilePath "C:\Exports\scim_engineering.json"

# Argument File Splatting (@args.txt)
# args.txt contents:
#   -Format
#   CSV
#   -Filter
#   (&(objectClass=user)(lockoutTime>=1))
#   -FilePath
#   C:\Exports\locked_users.csv
.\Export-ADToolCli.ps1 @args.txt
```

---

## 4. Automated Security Posture & Hygiene Auditing

The `-Audit` mode runs enterprise-grade hygiene and vulnerability scans across the directory domain and generates styled, high-contrast HTML executive reports.

```
+-------------------------------------------------------------------------------+
| ACTIVE DIRECTORY ENTERPRISE SECURITY & HYGIENE REPORT                         |
+-------------------------------------------------------------------------------+
| Generated: 2026-10-14 02:00:15 | Domain: corp.example.com | Server: DC01      |
+-------------------------------------------------------------------------------+
| SUMMARY METRICS                                                               |
|  - Inactive User Accounts (>90 days):               42 account(s)             |
|  - Passwords Configured to Never Expire:            128 account(s)            |
|  - Currently Locked Out Accounts:                   3 account(s)              |
|  - Privileged Protected Accounts (adminCount=1):    18 principal(s)           |
|  - Empty Security Groups:                           9 group(s)                |
|  - Organizational Units Lacking Deletion Guard:     2 OU(s)                   |
+-------------------------------------------------------------------------------+
| FINDINGS TABLE                                                                |
| Category       | Principal / DN            | Last Logon | Actionable Guidance |
|----------------+---------------------------+------------+---------------------|
| InactiveUsers  | CN=b.smith,OU=Sales,DC=...| 2025-11-04 | Disable or archive  |
| AdminCount     | CN=svc-backup,OU=App,DC=..| 2026-09-12 | Clear orphan flag   |
+-------------------------------------------------------------------------------+
```

### 4.1. Supported Audit Categories

| Category Name | Scope & Detection Criteria | Security Risk Addressed |
| :--- | :--- | :--- |
| **`All`** | Executes all 8 security audits sequentially and compiles an aggregated executive report. | Full domain hygiene baseline. |
| **`InactiveUsers`** | Accounts with `lastLogonTimestamp` or `pwdLastSet` older than `-Days` threshold (default: 90 days). | Lingering abandoned credentials. |
| **`PasswordsNeverExpire`** | Accounts with the `DONT_EXPIRE_PASSWORD` flag (`0x10000`) set in `userAccountControl`. | Stale password vulnerabilities. |
| **`LockedAccounts`** | Accounts with active lockout flags (`lockoutTime >= 1`). | Active brute-force or service lockouts. |
| **`PrivilegedAccounts`** | Members of privileged groups (`Domain Admins`, `Enterprise Admins`, `Schema Admins`). | Privileged credential exposure. |
| **`AdminCount`** | Principals retaining `adminCount=1` where DACL inheritance may remain un-propagated. | Broken ACL inheritance orphans. |
| **`EmptyGroups`** | Security groups with zero members (`!(member=*)`). | Directory clutter and abandoned ACLs. |
| **`UnprotectedOUs`** | Containers lacking accidental deletion protection (`ProtectedFromAccidentalDeletion`). | Catastrophic accidental OU deletion. |
| **`DisabledAccounts`** | Stale disabled user accounts awaiting deletion or deprovisioning. | Unauthorized reactivation risks. |
| **`ServiceAccounts`** | Accounts with registered Service Principal Names (`servicePrincipalName=*`). | Kerberoasting attack surface. |
| **`InactiveComputers`** | Domain-joined workstations or servers inactive for over `-Days` threshold. | Orphaned machine accounts. |

### 4.2. Running Audits via Command Line
```powershell
# Run complete comprehensive domain audit and generate an executive HTML report
.\tools\ad-studio-cli.ps1 -Audit `
    -Category All `
    -Days 90 `
    -OutReport "C:\Reports\Weekly_Domain_Audit.html" `
    -ReportFormat HTML

# Audit locked out accounts and output directly to CSV
.\tools\ad-studio-cli.ps1 -Audit `
    -Category LockedAccounts `
    -OutReport "C:\Reports\Locked_Accounts.csv" `
    -ReportFormat CSV

# Audit AdminSDHolder orphaned accounts and stream to console
.\tools\ad-studio-cli.ps1 -Audit `
    -Category AdminCount `
    -Quiet
```

---

## 5. Headless LDAP-SQL Engine

The `-QuerySQL` mode allows administrators and automation scripts to execute standard ANSI-SQL queries against Active Directory endpoints without authoring complex RFC 4515 LDAP filters.

```mermaid
graph LR
    SQLQuery["SELECT sAMAccountName, mail, department<br/>FROM 'OU=Users,DC=corp,DC=com'<br/>WHERE objectClass = 'user' AND title LIKE 'Senior%'"]
    
    Parser["LDAP-SQL Parser<br/>(Grammar Validator)"]
    Translator["RFC 4515 AST Translator<br/>(&(objectClass=user)(title=Senior*))"]
    Executor["Invoke-LdapQuery<br/>(Paged Directory Search)"]
    Projector["Attribute Projection & Formatter<br/>(Table / CSV / JSON)"]

    SQLQuery --> Parser
    Parser --> Translator
    Translator --> Executor
    Executor --> Projector
```

### 5.1. SQL Syntax Reference
```sql
SELECT <column1>, <column2>, ... 
FROM '<Distinguished_Name>' [SUBTREE | ONELEVEL | BASE]
WHERE <condition1> [AND <condition2> ...]
[LIMIT <n>]
```

### 5.2. Supported SQL Operators & Functions
- **Comparison**: `=`, `!=`, `>`, `>=`, `<`, `<=`
- **Pattern Matching**: `LIKE 'prefix%'`, `LIKE '%suffix'`, `LIKE '%contains%'`
- **Null Checking**: `IS NULL` (attribute absent), `IS NOT NULL` (attribute present)
- **String Concatenation**: `UPPER(givenName) || ' ' || UPPER(sn)`
- **Scalar String Functions**: `UPPER()`, `LOWER()`, `SUBSTRING(field, start, len)`, `LENGTH()`

### 5.3. Executing LDAP-SQL from Scripts
```powershell
# Query user contact information and format as an ASCII console table
.\tools\ad-studio-cli.ps1 -QuerySQL `
    -Query "SELECT sAMAccountName, displayName, mail, title FROM 'OU=Employees,DC=corp,DC=com' WHERE objectClass = 'user' AND mail IS NOT NULL" `
    -QueryFormat Table

# Extract department administrators and save directly to JSON
.\tools\ad-studio-cli.ps1 -QuerySQL `
    -Query "SELECT sAMAccountName, department, directReports FROM 'DC=corp,DC=com' WHERE title LIKE 'Director%'" `
    -QueryFormat JSON `
    -OutFile "C:\Exports\directors.json"
```

---

## 6. Scripted RFC 2849 LDIF Execution & Dry-Run Safety

The `-ImportLDIF` mode parses and commits batch directory modifications using RFC 2849 LDIF change files.

### 6.1. Dry-Run Syntax Simulation (`-DryRun`)
Applying erroneous LDIF scripts to production directories can result in irreversible account corruption or schema conflicts. The `-DryRun` flag performs a non-destructive simulation:
- Validates LDIF header syntax, mandatory `dn:` records, and valid `changetype:` directives (`add`, `modify`, `delete`, `moddn`).
- Verifies that target objects exist in Active Directory before applying modifications.
- Checks attribute values against directory schema syntaxes without writing changes.
- Emits detailed line-by-line syntax diagnostics.

```powershell
# Perform safe dry-run syntax validation
.\tools\ad-studio-cli.ps1 -ImportLDIF `
    -InFile "C:\Deployments\provision_q4.ldif" `
    -DryRun
```

### 6.2. Live Unattended Execution
Once validated, execute the change script against the target domain controller:

```powershell
# Apply changes with execution logging
.\tools\ad-studio-cli.ps1 -ImportLDIF `
    -InFile "C:\Deployments\provision_q4.ldif" `
    -Server "DC01.corp.example.com"
```

Sample LDIF change file (`provision_q4.ldif`):
```text
dn: CN=Jane Doe,OU=Users,DC=corp,DC=example,DC=com
changetype: modify
replace: title
title: Principal Systems Architect
-
add: telephoneNumber
telephoneNumber: +1 555-0144
-
replace: department
department: Cloud Infrastructure
-

dn: CN=Contractor-Temp,OU=Staging,DC=corp,DC=example,DC=com
changetype: delete
```

---

## 7. Windows Task Scheduler Integration

Automate directory maintenance, auditing, and backup tasks by registering headless CLI jobs in Windows Task Scheduler.

```mermaid
graph TD
    Trigger["⏱️ Scheduled Trigger<br/>(e.g., Nightly at 02:00)"] --> Task["Windows Task Scheduler Engine"]
    Task --> Runner["powershell.exe -ExecutionPolicy Bypass"]
    Runner --> Script["tools/ad-studio-cli.ps1"]
    
    subgraph JobActions ["Automated Pipeline Actions"]
        Script --> RunAudit["1. Execute Security Hygiene Audit"]
        Script --> GenReport["2. Generate High-Contrast HTML Report"]
        Script --> BackupCSV["3. Export Stale Accounts to CSV Archive"]
        Script --> EmailDispatch["4. Dispatch Alert / Email to SecOps"]
    end
```

### 7.1. Automated Nightly Security Audit Recipe
Deploy a scheduled task via PowerShell to execute every night at 02:00 AM, generating an HTML report and storing it in a central audit share:

```powershell
# Define Task Parameters
$taskName    = "ADStudio_Nightly_Security_Audit"
$scriptPath  = "C:\Scripts\ad-management-studio\tools\ad-studio-cli.ps1"
$reportDir   = "C:\AuditReports\$(Get-Date -Format 'yyyy-MM')"
$arguments   = "-ExecutionPolicy Bypass -NoProfile -File `"$scriptPath`" -Audit -Category All -Days 90 -OutReport `"$reportDir\Audit_%date:~-4,4%-%date:~-10,2%-%date:~-7,2%.html`" -Quiet"

# Ensure report directory exists
if (-not (Test-Path "C:\AuditReports")) {
    New-Item -ItemType Directory -Path "C:\AuditReports" -Force | Out-Null
}

# Create Scheduled Task Action
$action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument $arguments

# Create Daily Trigger at 02:00 AM
$trigger = New-ScheduledTaskTrigger -Daily -At "02:00AM"

# Configure Task Settings & Security Principal (SYSTEM or gMSA)
$principal = New-ScheduledTaskPrincipal -UserId "NT AUTHORITY\SYSTEM" -LogonType ServiceAccount -RunLevel Highest
$settings  = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable

# Register Task
Register-ScheduledTask -TaskName $taskName `
                       -Action $action `
                       -Trigger $trigger `
                       -Principal $principal `
                       -Settings $settings `
                       -Description "Nightly automated Active Directory security and hygiene audit via AD Studio CLI."
```

### 7.2. Weekly Inactive Account Archiving Recipe
Extract all accounts inactive for 180+ days into an archive CSV every Sunday at midnight:

```powershell
$taskName   = "ADStudio_Weekly_Stale_Accounts_Export"
$scriptPath = "C:\Scripts\ad-management-studio\tools\ad-studio-cli.ps1"
$arguments  = "-ExecutionPolicy Bypass -NoProfile -File `"$scriptPath`" -Audit -Category InactiveUsers -Days 180 -OutReport `"C:\AuditReports\Stale_Users_180Days.csv`" -ReportFormat CSV -Quiet"

$action  = New-ScheduledTaskAction -Execute "powershell.exe" -Argument $arguments
$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Sunday -At "12:00AM"
$principal = New-ScheduledTaskPrincipal -UserId "NT AUTHORITY\SYSTEM" -LogonType ServiceAccount -RunLevel Highest

Register-ScheduledTask -TaskName $taskName -Action $action -Trigger $trigger -Principal $principal
```

---

## 8. Process Exit Codes & Troubleshooting

All headless scripts return standard numeric exit codes indicating execution outcome:

| Exit Code | Meaning | Typical Root Cause & Resolution |
| :---: | :--- | :--- |
| **`0`** | **Success** | Query, export, audit, or LDIF execution completed with zero errors. |
| **`1`** | **Syntax / Input Error** | Invalid RFC 4515 LDAP filter, malformed LDIF syntax, missing input file, or invalid SQL query string. |
| **`2`** | **Search Execution Error** | Target Domain Controller unreachable, network socket timeout (port 389/636), or directory access denied (`0x5`). |
| **`3`** | **Export / Write Error** | Unable to write output report to destination path (disk full, invalid path, or file locked by another process). |
| **`99`** | **Unhandled Exception** | Fatal .NET runtime exception. Inspect `logs/errors_*.log` for detailed call stack traces. |

### 8.1. Evaluating Exit Codes in Automation Scripts
```powershell
# Example PowerShell CI/CD step
& .\tools\ad-studio-cli.ps1 -Audit -Category InactiveUsers -Days 90 -OutReport "C:\Reports\inactive.html"
$exitCode = $LASTEXITCODE

if ($exitCode -eq 0) {
    Write-Host "Audit completed successfully." -ForegroundColor Green
} else {
    Write-Error "Audit failed with exit code $exitCode! Review logs in logs/ directory."
    exit $exitCode
}
```

---

## 9. Related Documentation Links

- [🏠 Wiki Home Page](Home)
- [🖥️ Workspace & Navigation Guide](Workspace-and-Navigation-Guide)
- [🔍 LDAP Filter & SQL Guide](LDAP-Filter-and-SQL-Guide)
- [⚖️ Object Compare & LDIF Studio](LDIF-Studio-and-Compare)
- [📊 Security Audits & Reports](Security-Audits-and-Reports)
- [🏛️ Architecture & Technical Design](Architecture-and-Design)
- [❓ Troubleshooting & FAQ](Troubleshooting-and-FAQ)
