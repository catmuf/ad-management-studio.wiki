# Diagnostics & NetTools Forensic Guide
### Incident Scratchpad, Account Lockout Forensics, GPO Registry.pol, ASN.1 Decoding, Deep SID Resolution & Directory Partitions

Active Directory Management Studio integrates a comprehensive directory diagnostics suite designed to achieve full competitor parity with the renowned **NetTools** application (`nettools.net`). Built to address high-urgency administrative incidents and complex directory troubleshooting, this guide documents the Incident Scratchpad, cross-DC lockout tracing, binary GPO registry inspection, ASN.1 decoding, deep SID error resolution, and tombstone reanimation.

---

## 1. Overview & NetTools Competitor Parity Architecture

In enterprise Windows environments, identity and systems engineers frequently face operational friction when diagnosing incidents across multiple disconnected tools (e.g. Active Directory Users and Computers, Event Viewer, Repadmin, LDP, and command-line scripts).

Active Directory Management Studio unifies these capabilities into an integrated, hardware-accelerated WPF/XAML workspace with keyboard-driven accelerators:

```mermaid
graph TD
    Trigger["Global Incident Trigger"] --> Scratchpad["📋 Incident Scratchpad (Ctrl+R)<br/>Multi-Entity Classification Engine"]
    
    subgraph Investigations ["Diagnostic Tooling Suite"]
        Scratchpad --> Lockout["🔒 Lockout Investigator<br/>Find-ADAccountLockoutSource<br/>Cross-DC Event ID 4740 Parser"]
        Scratchpad --> SIDRes["🧬 Deep SID Resolver<br/>Resolve-ADSecurityIdentifierEx<br/>Error 1332 Authority Fallback"]
        Scratchpad --> ErrDict["📖 Error Code Dictionary<br/>Resolve-ADErrorCode<br/>Win32, LDAP &amp; Kerberos Codec"]
        Scratchpad --> ASN1["🔬 ASN.1 / BER Hex Viewer<br/>Convert-ASN1Structure<br/>Certificates, Tokens &amp; Security Descriptors"]
    end

    subgraph DeepDirectory ["Advanced Directory Engines"]
        Scratchpad --> GPO["📜 GPO Explorer &amp; Registry.pol<br/>Read-GpoRegistryPol<br/>Binary PReg Parser &amp; WMI Filters"]
        Scratchpad --> PSO["🔑 Fine-Grained Password Policies<br/>Get-ADResultantPSO<br/>msDS-ResultantPSO Evaluation"]
        Scratchpad --> Recycle["♻️ AD Recycle Bin<br/>Get-ADDeletedObjects<br/>Tombstone Reanimation Engine"]
        Scratchpad --> NDNC["🌐 Directory Partitions (NDNC)<br/>Get-ADDirectoryPartitions<br/>DNS Zones &amp; Custom Partitions"]
    end
```

### Universal "Use With..." Diagnostic Pivoting
Every entity grid in Active Directory Management Studio (`GridUsers`, `GridGroups`, `GridComputers`, `GridSearchResults`) features a context submenu allowing 1-click diagnostic pivoting:
* **Users**: Check ACL $\rightarrow$ Calculate PAC Token Size $\rightarrow$ Trace Lockout (Event 4740) $\rightarrow$ Multi-DC Last Logon $\rightarrow$ Send to Scratchpad.
* **Groups**: Check Security Descriptor $\rightarrow$ Circular Group Reference Scan $\rightarrow$ Compare Group Memberships $\rightarrow$ Send to Scratchpad.
* **Computers**: Check Object ACL $\rightarrow$ Test Kerberos SPN Ticket $\rightarrow$ Multi-DC Last Logon $\rightarrow$ Send to Scratchpad.

---

## 2. Diagnostics Toolbox & Incident Scratchpad (`Ctrl+R` / `ResolverDialog.xaml`)

The **Incident Scratchpad & Multi-Entity Resolver** is a modeless, multi-purpose scratchpad accessible anywhere via the global keyboard accelerator `Ctrl+R` or the header ribbon button.

```
+---------------------------------------------------------------------------------------------------+
| 📋 Active Directory Incident Resolver & Scratchpad (Ctrl+R)                                - [X]  |
+---------------------------------------------------------------------------------------------------+
| Paste arbitrary lists of Usernames, SIDs, IPs, DNs, or GUIDs to auto-classify and launch:       |
| +-----------------------------------------------------------------------------------------------+ |
| | jsmith                                                                                        | |
| | S-1-5-21-10023485-98234012-88123901-1105                                                      | |
| | 10.0.10.42                                                                                    | |
| | {31B2F340-016D-11D2-945F-00C04FB984F9}                                                        | |
| | CN=Finance-OU-Admins,OU=Groups,DC=corp,DC=local                                               | |
| +-----------------------------------------------------------------------------------------------+ |
| Actions: [ 🔍 Resolve & Classify ]  [ 🛡️ Check ACL ]  [ 🔒 Lockout Trace ]  [ 🎫 Token Bloat ]      |
+---------------------------------------------------------------------------------------------------+
| Results:                                                                                          |
| Input Term       | Entity Type | Resolved Name       | Status          | Details / DN             |
|------------------|-------------|---------------------|-----------------|--------------------------|
| jsmith           | User        | John Smith          | Active (OK)     | CN=John Smith,OU=Users...|
| S-1-5-21-..-1105 | SID         | CORP\svc-sql-agent  | Active Account  | Service Account (SPN)    |
| 10.0.10.42       | IPv4        | WORKSTATION-42.corp | Online (DHCP)   | Lease: Site HQ-Primary   |
| {31B2F340-...}   | GUID        | Default Domain Pol  | Synchronized    | CN=Policies,CN=System... |
+---------------------------------------------------------------------------------------------------+
```

### Incident Workflow
1. An administrator receives a security alert or ticket with a jumble of raw IP addresses, user accounts, and SIDs.
2. Press `Ctrl+R`, paste the raw text into the scratchpad, and click **"🔍 Resolve & Classify Entities"**.
3. The engine parses each line, detects its data type, resolves the identity in Active Directory, and reports live directory status.
4. Select any entity in the results grid and click **"🛡️ Check ACL"**, **"🔒 Lockout Trace"**, or **"🎫 Token Bloat"** to launch deep investigations instantly.

---

## 3. Account Lockout Investigator & Cross-DC Unlocker

Account lockouts are among the most frequent high-priority helpdesk tickets. Because lockouts are often triggered by stale saved credentials, automated scripts, mobile devices, or background Windows services, identifying the actual originating device is critical.

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Helpdesk / SysAdmin
    participant Studio as Active Directory Management Studio
    participant DCs as All Domain Controllers (DC01, DC02, DC03)
    participant Culprit as Culprit DC (DC01)
    participant Client as Offending Workstation (10.0.10.42)

    Admin->>Studio: Input username 'jsmith' & Click "Find Lockout Source"
    Studio->>DCs: Concurrently query badPwdCount, badPasswordTime, lockoutTime
    DCs-->>Studio: DC01 reports badPwdCount = 5 & lockoutTime = 08:14:22
    Note over Studio: DC01 identified as Culprit DC!
    Studio->>Culprit: Query Security Event Log for Event ID 4740 (FilterXml)
    Culprit-->>Studio: Return Event ID 4740 XML Payload
    Note over Studio: Extracts CallerComputerName: WORKSTATION-CORP-42<br/>Caller IP: 10.0.10.42
    Studio-->>Admin: Display Culprit DC, Caller Hostname, Timestamp & Unlock Trigger
    Admin->>Studio: Click "Unlock Across All DCs"
    Studio->>DCs: Unlock-ADUserAcrossDCs (Expedited Sync)
    DCs-->>Studio: Account Successfully Unlocked Everywhere
```

### Forensic Tracing Mechanics (`Find-ADAccountLockoutSource`)

The `Find-ADAccountLockoutSource` cmdlet performs a two-stage automated investigation:

1. **Multi-DC Scan**:
   - Queries all domain controllers concurrently for `badPwdCount`, `badPasswordTime`, `lockoutTime`, and the boolean `LockedOut` state.
   - Identifies the **Culprit Domain Controller** where the bad password threshold was exceeded.

2. **Security Event Log Inspection (Event ID 4740)**:
   - Connects to the culprit DC and queries the Security Event Log using high-performance XPath XML filtering:
     ```xml
     <QueryList>
       <Query Id="0" Path="Security">
         <Select Path="Security">
           *[System[(EventID=4740) and TimeCreated[timediff(@SystemTime) &lt;= 86400000]]] 
           and *[EventData[Data[@Name='TargetUserName']='jsmith']]
         </Select>
       </Query>
     </QueryList>
     ```
   - Extracts the `CallerComputerName` and timestamp of the bad password attempt that locked the account.

```powershell
Import-Module .\Modules\DiagnosticService.psm1

# Trace the lockout source for user 'jsmith'
$lockout = Find-ADAccountLockoutSource -SamAccountName "jsmith"

Write-Host "Is Locked: $($lockout.IsCurrentlyLocked)"
Write-Host "Lockout Time: $($lockout.LockoutTime)"
Write-Host "Culprit DC: $($lockout.CulpritDomainController)"
Write-Host "Caller Computer: $($lockout.CallerComputerName)"

# Display status across all domain controllers
$lockout.DCQueryResults | Format-Table DCName, Site, StatusBadge, BadPwdCount, LastBadPasswordTime -AutoSize
```

### Cross-DC Instant Unlocker (`Unlock-ADUserAcrossDCs`)

Unlocking an account on a local DC can take time to replicate across WAN links. The `Unlock-ADUserAcrossDCs` cmdlet unlocks the account immediately with priority replication:

```powershell
# Unlock user across domain controllers
Unlock-ADUserAcrossDCs -SamAccountName "jsmith"
```

---

## 4. GPO Explorer & Binary Registry.pol Inspector (`GpoExplorerDialog.xaml`)

Group Policy Objects (GPOs) configure critical security baselines, but understanding which GPO applies to which OU and inspecting raw registry settings inside SYSVOL files is notoriously difficult.

```
+---------------------------------------------------------------------------------------------------+
| 📜 Group Policy Explorer & Registry.pol Inspector                                          - [X]  |
+---------------------------------------------------------------------------------------------------+
| Target GPO: Workstations Hardening Baseline | GUID: {A8B42910-184E-4392-B812-709012489102}        |
| File Path:  \\corp.local\SYSVOL\corp.local\Policies\{A8B42910...}\Machine\registry.pol            |
+---------------------------------------------------------------------------------------------------+
|  [ Decoded Registry Policies ]   [ OU Hierarchy Links ]   [ WMI Filters ]   [ GPOTool Multi-DC ]  |
| +-----------------------------------------------------------------------------------------------+ |
| | Registry Key                           | Value Name          | Type      | Configured Data    | |
| |----------------------------------------|---------------------|-----------|--------------------| |
| | Software\Policies\Microsoft\Windows... | EnableSmartScreen   | REG_DWORD | 1 (Enabled)        | |
| | Software\Policies\Microsoft\Windows... | DontDisplayLastUser | REG_DWORD | 1 (Enabled)        | |
| | Software\Policies\Microsoft\Windows NT | fDenyTSConnections  | REG_DWORD | 0 (RDP Allowed)    | |
| | Software\Policies\Microsoft\Windows NT | UserAuthentication  | REG_DWORD | 1 (NLA Required)   | |
| | Software\Policies\Microsoft\Windows... | ScreenSaveTimeOut   | REG_SZ    | 900 (15 Minutes)   | |
| +-----------------------------------------------------------------------------------------------+ |
+---------------------------------------------------------------------------------------------------+
```

### High-Performance Binary Registry.pol Parser (`Read-GpoRegistryPol`)

Group Policy settings applied through Administrative Templates (ADMX/ADML) are stored in binary files named `registry.pol` under `Machine\` or `User\` in the GPO's SYSVOL folder.

#### PReg Binary Format Specification:
* **Header**: 8 bytes: Signature `PReg` (`0x50 0x52 0x65 0x67`) followed by version `0x0001` (`0x01 0x00 0x00 0x00`).
* **Records**: Consecutive UTF-16 null-terminated brackets containing:
  `[Key;Value;Type;Size;Data]`

The `Read-GpoRegistryPol` cmdlet parses raw binary bytes directly into structured objects:

```powershell
Import-Module .\Modules\GpoService.psm1

# Parse a GPO's registry.pol file
$polPath = "\\corp.local\SYSVOL\corp.local\Policies\{31B2F340-016D-11D2-945F-00C04FB984F9}\Machine\registry.pol"
$policies = Read-GpoRegistryPol -Path $polPath
$policies | Select-Object Key, Value, Type, DataFormatted | Format-Table -AutoSize
```

### GPO OU Link Hierarchy (`Get-ADGpoHierarchy`)

```powershell
# Discover all GPO links and enforcement status across the domain tree
$gpoLinks = Get-ADGpoHierarchy
$gpoLinks | Format-Table Scope, DisplayName, TargetOU, Order, Enforced, StatusBadge -AutoSize
```

### WMI Filter Inspector (`Get-ADWmiFilters`)

WMI Filters allow GPOs to dynamically evaluate client attributes (e.g., target only 64-bit Windows 11 systems). Active Directory stores WMI filters under `CN=SOM,CN=WMIFilter,CN=System`:

```powershell
# Inspect all WMI filters and their underlying WQL query expressions
$wmiFilters = Get-ADWmiFilters
$wmiFilters | Format-Table Name, Description, Query, Author -AutoSize
```

---

## 5. ASN.1 / BER Decoder & Hex Dump Viewer (`Asn1ViewerDialog.xaml`)

Many of Active Directory's most sensitive attributes are stored as binary octet strings encoded in **Abstract Syntax Notation One (ASN.1)** using **Basic Encoding Rules (BER)** or **Distinguished Encoding Rules (DER)**:
* `userCertificate` (X.509 Digital Certificates)
* `nTSecurityDescriptor` (Windows Security Descriptors)
* `userParameters` (Terminal Services Configuration)
* Kerberos TGT and PAC authorization data payloads

```mermaid
graph LR
    Input["Binary Octet Input<br/>(Hex, Base64, or PEM)"] --> Parse["Convert-ASN1Structure<br/>BER / DER Parser"]
    Parse --> Tree["Interactive ASN.1 Tree<br/>Tag / Class / Length / Value"]
    Parse --> HexDump["Synchronized 16-Byte Hex Dump<br/>Offset | Hex Bytes | ASCII"]
```

```powershell
Import-Module .\Modules\DiagnosticService.psm1

# Parse raw hex-encoded certificate or binary attribute
$hexData = "30 82 02 4A 30 82 01 B3 A0 03 02 01 02 02 10 4A 89 ..."
$asn1Result = Convert-ASN1Structure -InputData $hexData

# Display hex dump lines
$asn1Result.HexDumpLines | Select-Object -First 10
```

The **ASN.1 Viewer Dialog** displays a dual-pane layout: on the left, an expandable visual tree representing ASN.1 tags (Sequence, Set, Integer, OctetString, UTF8String); on the right, a 16-byte aligned Hex dump with synchronized offset highlighting.

---

## 6. Deep SID Resolver & Error 1332 Authority Fallback (`Resolve-ADSecurityIdentifierEx`)

When inspecting access control lists or parsing event logs, administrators frequently encounter unresolvable SIDs (displayed as raw strings like `S-1-5-21-12345678-87654321-11223344-1045`).

Attempting to resolve these SIDs in Windows typically throws:
```text
ERROR_NONE_MAPPED (Win32 Error 1332): No mapping between account names and security IDs was done.
```

### The Error 1332 Parent Authority Fallback Algorithm

Standard tools give up when Error 1332 is returned. Active Directory Management Studio executes an intelligent fallback algorithm:

```mermaid
flowchart TD
    Input["Input SID: S-1-5-21-X-Y-Z-RID"] --> Attempt["Attempt Native Translation<br/>(System.Security.Principal.NTAccount)"]
    Attempt -- "Success" --> Active["✅ Active Principal<br/>Mapped to Active Account"]
    Attempt -- "Error 1332 (ERROR_NONE_MAPPED)" --> Strip["Strip Trailing Object RID (-RID)<br/>Extract Parent Domain SID: S-1-5-21-X-Y-Z"]
    
    Strip --> TestDomain["Translate Parent Domain Authority SID"]
    TestDomain -- "Domain Resolves Successfully" --> Deleted["🗑️ DELETED / TOMBSTONED ACCOUNT<br/>Account existed in verified local domain<br/>but was deleted/purged from NTDS.dit"]
    TestDomain -- "Domain Fails to Resolve" --> Orphan["⚠️ ORPHANED EXTERNAL TRUST<br/>SID originates from decommissioned domain,<br/>severed forest trust, or foreign principal"]
```

```powershell
Import-Module .\Modules\DiagnosticService.psm1

# Resolve active, deleted, or orphaned SIDs
$res = Resolve-ADSecurityIdentifierEx -Identity "S-1-5-21-10023485-98234012-88123901-5042"

Write-Host "SID: $($res.Sid)"
Write-Host "Account: $($res.Account)"
Write-Host "Status: $($res.StatusBadge)"
Write-Host "Diagnosis: $($res.Diagnosis)"
```

### Supported Input Formats
`Resolve-ADSecurityIdentifierEx` automatically recognizes and converts:
1. **String SIDs**: `S-1-5-21-...`
2. **Raw Hex Binary Bytes**: `01 05 00 00 00 00 00 05 15 00 00 00 ...`
3. **SDDL Well-Known Token Aliases**: `DA` (Domain Admins), `EA` (Enterprise Admins), `BA` (Builtin Admins), `AU` (Authenticated Users), `WD` (Everyone), `SY` (Local System).
4. **Account Names**: `CORP\jsmith` or `jsmith`.

---

## 7. Win32, HRESULT, LDAP & Kerberos Error Code Dictionary (`Resolve-ADErrorCode`)

Troubleshooting Active Directory often produces obscure decimal or hexadecimal error codes. The `Resolve-ADErrorCode` cmdlet translates these codes into clear human diagnostics:

```powershell
Import-Module .\Modules\DiagnosticService.psm1

# Translate error codes
Resolve-ADErrorCode -ErrorCode "0x80072030"
Resolve-ADErrorCode -ErrorCode "1326"
Resolve-ADErrorCode -ErrorCode "49"
```

### Essential Active Directory Error Code Reference

| Error Code (Hex / Dec) | Symbolic Name | Error Domain | Technical Meaning & Root Cause |
| :--- | :--- | :--- | :--- |
| `0x5` / `5` | `ERROR_ACCESS_DENIED` | Win32 | Access denied. Caller lacks required DACL rights or token privileges. |
| `0x52e` / `1326` | `ERROR_LOGON_FAILURE` | Win32 | Unknown username or bad password. |
| `0x775` / `1909` | `ERROR_ACCOUNT_LOCKED_OUT` | Win32 | Account is currently locked out due to bad password attempts. |
| `0x6b5` / `1717` | `RPC_S_UNKNOWN_IF` | RPC | RPC interface unknown. Service not registered on DC. |
| `0x6ba` / `1722` | `RPC_S_SERVER_UNAVAILABLE` | RPC | The RPC server is unavailable. Port 135 or dynamic RPC ports blocked by firewall. |
| `0x6e7` / `1767` | `RPC_S_CALL_FAILED` | RPC | RPC call failed in transit across network. |
| `0x534` / `1332` | `ERROR_NONE_MAPPED` | Win32 | No mapping between account names and security IDs was done. |
| `0x80072030` | `ERROR_DS_NO_SUCH_OBJECT` | HRESULT | Target Distinguished Name does not exist in the directory. |
| `0x80072035` | `ERROR_DS_UNWILLING_TO_PERFORM`| HRESULT | Directory server refused operation (e.g. password policy violation). |
| `LDAP 0` | `LDAP_SUCCESS` | LDAP | Operation completed successfully. |
| `LDAP 32` | `LDAP_NO_SUCH_OBJECT` | LDAP | Target object not found in search base. |
| `LDAP 49` | `LDAP_INVALID_CREDENTIALS` | LDAP | Bind credentials rejected (bad password or disabled user). |
| `LDAP 50` | `LDAP_INSUFFICIENT_RIGHTS` | LDAP | Caller lacks write permissions on requested attributes. |
| `LDAP 53` | `LDAP_UNWILLING_TO_PERFORM`| LDAP | Server refused the operation (complexity rules or read-only replica). |
| `0x18` | `KDC_ERR_PREAUTH_FAILED` | Kerberos | Pre-authentication failed (invalid password entered). |
| `0x25` | `KDC_ERR_PREAUTH_REQUIRED` | Kerberos | Additional pre-authentication (e.g. PKINIT / Smart Card) required. |

---

## 8. Active Directory Recycle Bin & Tombstone Reanimation

When an object is deleted in Active Directory, it is not immediately purged from `NTDS.dit`.

### Recycle Bin Enabled vs. Legacy Tombstone
* **Legacy Tombstone (Pre-Recycle Bin)**: The object's `isDeleted` attribute is set to `TRUE`, most attributes are stripped, the object is renamed, and it is moved to `CN=Deleted Objects`. Reanimating a tombstone object leaves it stripped of group memberships, passwords, and custom attributes.
* **Active Directory Recycle Bin (Windows Server 2008 R2+)**: The object's `isDeleted` attribute is set to `TRUE`, but **ALL attributes, group memberships, and security descriptors are preserved intact** for the duration of the Deleted Object Lifetime (default: 180 days).

```powershell
Import-Module .\Modules\ADService.psm1

# 1. Search for deleted objects in the Recycle Bin
$deleted = Get-ADDeletedObjects -SearchFilter "*Finance*"
$deleted | Format-Table Name, SamAccountName, ObjectClass, WhenChanged, LastKnownParent -AutoSize

# 2. Restore a deleted user object back to its original parent OU
Restore-ADDeletedObject -Identity "CN=Finance-Lead\0ADEL:8f3e91a2-11d0...", -TargetOU "OU=Finance,DC=corp,DC=local"
```

---

## 9. Fine-Grained Password Policies (FGPP / PSO) Calculator

In legacy Active Directory domains, password policies (length, complexity, lockout threshold) could only be configured at the domain root via the Default Domain Policy, applying uniformly to all users.

**Fine-Grained Password Policies (FGPP)** allow organizations to apply strict password policies to specific users and groups using **Password Settings Objects (PSOs)** (`objectClass = msDS-PasswordSettings`) stored in `CN=Password Settings Container,CN=System,DC=corp,DC=local`.

```mermaid
graph TD
    User["Target User: jsmith"] --> CheckDirect{"Direct PSO Assignment?<br/>msDS-PSOAppliesTo"}
    
    CheckDirect -- "Yes" --> DirectPSO["Apply Directly Assigned PSO"]
    CheckDirect -- "No" --> GroupPSO{"Group PSO Assignments?<br/>Evaluate All Groups"}
    
    GroupPSO -- "Multiple PSOs Found" --> Precedence{"Compare msDS-PasswordSettingsPrecedence<br/>Lowest Integer Wins!"}
    Precedence --> WinPSO["Apply Winning PSO<br/>(e.g., Precedence = 10 beats Precedence = 20)"]
    
    GroupPSO -- "No PSOs Found" --> DomainDefault["Fallback to Default Domain Password Policy<br/>(minPwdLength = 7, maxPwdAge = 42 days)"]
```

### Resultant Policy Discovery (`msDS-ResultantPSO`)

Active Directory provides a constructed operational attribute named `msDS-ResultantPSO` that dynamically calculates which policy applies to a user:

```powershell
Import-Module .\Modules\DiagnosticService.psm1

# Calculate effective password policy and lockout settings for a user
$pso = Get-ADResultantPSO -Identity "jsmith"

Write-Host "Policy Source: $($pso.PolicySource)"
Write-Host "Policy Name: $($pso.PsoName)"
Write-Host "Precedence: $($pso.Precedence)"
Write-Host "Minimum Length: $($pso.MinPasswordLength)"
Write-Host "Complexity Enabled: $($pso.ComplexityEnabled)"
Write-Host "Lockout Threshold: $($pso.LockoutThreshold) attempts"
Write-Host "Lockout Duration: $($pso.LockoutDurationMin) minutes"
```

---

## 10. Non-Domain Naming Contexts (NDNC) & Directory Partitions

Application Directory Partitions (NDNCs) store application-specific data without replicating across the entire domain or forest.

Active Directory creates two DNS partitions by default:
1. `DC=DomainDnsZones,DC=corp,DC=local`: Replicated to all DNS servers in the domain.
2. `DC=ForestDnsZones,DC=corp,DC=local`: Replicated to all DNS servers across the entire forest.

```powershell
Import-Module .\Modules\ADService.psm1

# Enumerate all directory partitions and their replica locations
$partitions = Get-ADDirectoryPartitions
$partitions | Format-Table Name, PartitionType, DnsRoot, ReplicaCount, Replicas -AutoSize

# Create a new application directory partition
New-ADDirectoryPartition -PartitionDN "DC=CustomApp,DC=corp,DC=local"
```

---

## 11. PowerShell Function Quick Reference

| Function Name | Primary Parameters | Description |
| :--- | :--- | :--- |
| `Find-ADAccountLockoutSource` | `-SamAccountName <string>` | Queries all DCs and parses Event ID 4740 to pinpoint the calling computer and IP. |
| `Unlock-ADUserAcrossDCs` | `-SamAccountName <string>` | Unlocks an account with immediate synchronization across domain controllers. |
| `Get-ADGpoHierarchy` | *(None)* | Maps the complete domain OU hierarchy and GPO link enforcement order. |
| `Read-GpoRegistryPol` | `-Path <string>` | High-performance binary decoder for PReg `registry.pol` files. |
| `Get-ADWmiFilters` | *(None)* | Queries and decodes WMI filters (`msWMI-SomFilter`) and WQL queries. |
| `Convert-ASN1Structure` | `-InputData <string>` | Parses BER/DER/PEM data into an interactive ASN.1 tree and synchronized hex dump. |
| `Resolve-ADSecurityIdentifierEx` | `-Identity <string>` | Resolves SIDs, SDDL tokens, hex bytes, and deleted SIDs with Error 1332 fallback. |
| `Resolve-ADErrorCode` | `-ErrorCode <string>` | Decodes Win32, HRESULT, LDAP, and Kerberos error codes into plain English. |
| `Get-ADDeletedObjects` | `[-SearchFilter <string>]` | Enumerates deleted objects in the Active Directory Recycle Bin. |
| `Restore-ADDeletedObject` | `-Identity <string>`, `[-TargetOU <string>]` | Reanimates deleted directory objects with preserved GUIDs and attributes. |
| `Get-ADResultantPSO` | `-Identity <string>` | Evaluates `msDS-ResultantPSO` to discover effective password policies. |
| `Get-ADDirectoryPartitions` | *(None)* | Queries `CN=Partitions` for domain, configuration, and DNS application partitions. |

---

## 12. Best Practices & Troubleshooting Playbook

> [!TIP]
> **Trace Persistent Lockouts to Saved Windows Credentials**: If `Find-ADAccountLockoutSource` repeatedly points to a user's workstation even after they changed their password, check Windows Credential Manager (`control keymgr.dll`) on that workstation. Users frequently have stale passwords saved for mapped network drives, Outlook, or printers.

> [!WARNING]
> **Check Error 1332 Before Deleting SIDs from ACLs**: When encountering unresolved SIDs in an ACL, do not immediately delete them. Use `Resolve-ADSecurityIdentifierEx` to verify whether the SID belongs to an external partner domain whose trust link is temporarily offline.

> [!CAUTION]
> **Reanimating Objects in the Recycle Bin**: When restoring an object with `Restore-ADDeletedObject`, always specify `-TargetOU` if the original parent container was also deleted. If the parent container no longer exists, the restore operation will fail.

> [!NOTE]
> **Global Incident Scratchpad Shortcut**: Use `Ctrl+R` from anywhere inside Active Directory Management Studio to immediately launch the Incident Scratchpad.
