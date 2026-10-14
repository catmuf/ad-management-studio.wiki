# Kerberos & Token Bloat Forensic Guide
### Kerberos Ticket Lifecycle, PAC Token Size Calculation, SID History Bloat & RID Pool Telemetry

Active Directory Management Studio incorporates an enterprise authentication diagnostics suite delivering deep visibility into Kerberos tickets, Privilege Attribute Certificate (PAC) token bloat, Windows security token privileges, and Forest Relative Identifier (RID) pool capacity. Built to match and exceed the forensic capabilities of **NetTools** and native Windows utilities (`klist`, `whoami`), this guide details the architectural mechanics, mathematical formulas, and operational remediation strategies for identity operators.

---

## 1. Kerberos Ticket Lifecycle & Cryptographic Foundations

Authentication in an Active Directory domain is governed by the **Kerberos v5** protocol (RFC 4120) with Microsoft extensions (MS-KILE and MS-PAC).

```mermaid
sequenceDiagram
    autonumber
    participant Client as Workstation / User Client
    participant KDC as Key Distribution Center<br/>(Domain Controller)
    participant Target as Target Service / Server<br/>(e.g., CIFS, HTTP, MSSQL)

    Note over Client,KDC: Phase 1: Authentication Service (AS) Exchange
    Client->>KDC: AS-REQ: Username + Timestamp encrypted with User Password Hash
    KDC->>Client: AS-REP: Ticket Granting Ticket (TGT) + Client/TGT Session Key

    Note over Client,KDC: Phase 2: Ticket Granting Service (TGS) Exchange
    Client->>KDC: TGS-REQ: TGT + Authenticator + Target Service Principal Name (SPN)
    KDC->>Client: TGS-REP: Service Ticket (ST) + Client/Service Session Key

    Note over Client,Target: Phase 3: Application Exchange (AP)
    Client->>Target: AP-REQ: Service Ticket (ST) + Authenticator
    Target->>Client: AP-REP: Mutual Authentication (Optional) & Session Established
```

### The Three Operational Phases

1. **Authentication Service (AS) Exchange**:
   - The client initiates authentication by sending an `AS-REQ` containing pre-authentication data (timestamp encrypted with the user's password-derived key).
   - If pre-authentication succeeds, the KDC issues an `AS-REP` returning the **Ticket Granting Ticket (TGT)** (encrypted with the domain's secret `krbtgt` account key) and a temporary Logon Session Key.

2. **Ticket Granting Service (TGS) Exchange**:
   - When the user accesses a network service (e.g., `cifs/fileserver.corp.local`), the client presents its TGT to the KDC in a `TGS-REQ` specifying the target **Service Principal Name (SPN)**.
   - The KDC verifies the TGT, extracts the user's authorization data, and issues a **Service Ticket (ST)** encrypted with the target service account's secret key.

3. **Application Exchange (AP)**:
   - The client delivers the Service Ticket directly to the target server in an `AP-REQ`.
   - The target server decrypts the Service Ticket using its own password hash and extracts the embedded user authorization context without needing to contact the DC.

### The Privilege Attribute Certificate (PAC)

The **Privilege Attribute Certificate (MS-PAC)** is the authorization payload embedded inside the Kerberos ticket. It contains:
- User Primary SID and Relative Identifier (RID).
- Group SIDs (Direct and Transitive security group memberships).
- Extra-domain SIDs and **SID History** attributes.
- User Account Control (UAC) flags and password expiration telemetry.
- Cryptographic signatures: **Server Signature** (signed by the service account) and **KDC Signature** (signed by `krbtgt`) protecting against PAC manipulation.

### Encryption Types & Security Deprecation

| Encryption Code | Kerberos Encryption Type | Hex Identifier | Security Posture |
| :--- | :--- | :--- | :--- |
| `AES256_CTS_HMAC_SHA1_96` | AES 256-bit with SHA-1 HMAC | `0x12` (18) | 🟢 **Modern Default**: High security standard for Windows Server 2016-2025. |
| `AES128_CTS_HMAC_SHA1_96` | AES 128-bit with SHA-1 HMAC | `0x11` (17) | 🟢 **Modern Secure**: Supported across all supported OS versions. |
| `RC4_HMAC` | ARCFOUR with MD5/HMAC | `0x17` (23) | 🔴 **Deprecated / Vulnerable**: Prone to offline Kerberoasting attacks. |
| `DES_CBC_MD5` / `CRC` | Single DES | `0x1` / `0x3` | ⛔ **Obsolete / Disabled**: Cryptographically broken; disabled by default. |

---

## 2. LSA Ticket Cache Manager (`Modules/KerberosService.psm1`)

Active Directory Management Studio provides native cmdlets wrapping the Local Security Authority (LSA) ticket cache (`klist.exe`), allowing administrators to inspect cached credentials, purge expired tickets, and test SPN authentication without leaving the console.

```
+---------------------------------------------------------------------------------------------------+
| 🎫 Kerberos Ticket Cache Explorer (klist parity)                                                  |
+---------------------------------------------------------------------------------------------------+
| # | Client                  | Server Principal              | Encryption Type       | Status      |
|---|-------------------------|-------------------------------|-----------------------|-------------|
| 0 | jsmith @ CORP.LOCAL     | krbtgt/CORP.LOCAL             | AES-256-CTS-HMAC-SHA1 | Valid (TGT) |
| 1 | jsmith @ CORP.LOCAL     | cifs/dc01.corp.local          | AES-256-CTS-HMAC-SHA1 | Valid (ST)  |
| 2 | jsmith @ CORP.LOCAL     | HTTP/intranet.corp.local      | RC4-HMAC              | Expired     |
| 3 | jsmith @ CORP.LOCAL     | MSSQLSvc/sql01.corp.local:1433| AES-256-CTS-HMAC-SHA1 | Valid (ST)  |
+---------------------------------------------------------------------------------------------------+
| Actions: [ 🔄 Refresh Tickets ]   [ ⚡ Test SPN Ticket ]   [ 🗑️ Purge Ticket Cache (klist purge) ]  |
+---------------------------------------------------------------------------------------------------+
```

### Inspecting Cached Tickets (`Get-KerberosTicketCache`)

```powershell
Import-Module .\Modules\KerberosService.psm1

# Query cached tickets in current logon session
$tickets = Get-KerberosTicketCache
$tickets | Format-Table Index, Client, Server, EncryptionType, StatusBadge, EndTime -AutoSize
```

Each returned ticket object includes:
* `Client`: Authenticated principal and Kerberos realm.
* `Server`: Target SPN or `krbtgt` ticket.
* `EncryptionType`: Negotiated cipher suite (e.g. `AES-256-CTS-HMAC-SHA1-96`).
* `StartTime` / `EndTime` / `RenewTime`: Ticket lifetime and renewal windows.
* `TicketFlags`: Parsed hex flags (`0x40a10000 -> forwardable renewable pre-authent`).
* `StatusBadge`: Live status indicator (`Valid` vs. `Expired`).

### Purging the Ticket Cache (`Clear-KerberosTicketCache`)

Purging the ticket cache flushes all cached TGTs and service tickets from the current Windows logon session. This is critical when testing permission changes, group membership updates, or testing SPN encryption policies.

```powershell
# Flush cached tickets
$purgeResult = Clear-KerberosTicketCache
Write-Host "Purge Result: $($purgeResult.Message)"
```

### Testing SPN Ticket Acquisition (`Test-KerberosSpnTicket`)

The `Test-KerberosSpnTicket` cmdlet validates the Kerberos authentication path for an arbitrary SPN, verifies KDC response times, and records the negotiated encryption type:

```powershell
# Test Kerberos ticket acquisition for a remote file server
$test = Test-KerberosSpnTicket -Spn "cifs/fs01.corp.local"

Write-Host "Status: $($test.Status)"
Write-Host "Encryption: $($test.EncryptionType)"
Write-Host "Latency: $($test.Latency)"
Write-Host "Diagnostic Output: $($test.Message)"
```

---

## 3. PAC Token Size Calculator & Bloat Forensics (`Measure-ADUserTokenSize`)

### The Token Bloat Phenomenon

When an Active Directory user logs on, the domain controller queries all groups to which the user belongs—both directly and transitively through nested memberships—and compiles their SIDs into the user's PAC authorization token.

As organizations grow, users accumulate memberships across hundreds of security groups, departmental roles, and legacy migrated domains. When the PAC token expands beyond specific memory buffer thresholds, authentication across domain servers fails abruptly.

```mermaid
graph TD
    User["User Logon Request"] --> Calc["Compile Token Groups<br/>(Direct + Nested Groups)"]
    Calc --> AddSID["Append SID History Entries"]
    AddSID --> PAC["Build PAC Authorization Buffer"]
    
    PAC --> CheckSize{"Evaluate PAC Token Size<br/>1200 + 40d + 8s"}
    
    CheckSize -- "&lt; 12,000 bytes" --> Green["🟢 HEALTHY<br/>Normal Authentication Everywhere"]
    CheckSize -- "12,000 - 48,000 bytes" --> Orange["🟠 WARNING: HTTP 400 BUFFER OVERFLOW<br/>IIS / Web Apps Fail (MaxFieldLength Exceeded)"]
    CheckSize -- "&gt;= 300 Groups" --> Yellow["🟡 WARNING: SHAREPOINT &amp; RPC BLOAT<br/>Claims &amp; DCOM Buffer Truncation"]
    CheckSize -- "&gt;= 48,000 bytes OR &gt;= 1015 Groups" --> Red["🔴 CRITICAL: MAXTOKENSIZE EXHAUSTED<br/>Complete Authentication Failure Across Forest<br/>STATUS_TOO_MANY_CONTEXT_IDS"]
```

### Microsoft PAC Token Size Formula

Active Directory Management Studio calculates token sizes using the exact Microsoft engineering formula:

$$\text{EstimatedTokenSize} = 1200 + (40 \times d) + (8 \times s)$$

#### Formula Parameter Definitions:

| Symbol | Parameter Name | Calculation Breakdown | Contribution |
| :---: | :--- | :--- | :--- |
| **$1200$** | **Base Ticket Overhead** | Fixed overhead containing the PAC header, user primary SID, logon timestamps, domain SID, and KDC/Server cryptographic signatures. | **$1,200\text{ bytes}$** |
| **$d$** | **Domain Security Groups** | Number of **Domain Local groups** plus **Universal groups** within the user's home domain. Each entry occupies 40 bytes (4-byte RID pointer + 36-byte SID context). | **$40\text{ bytes each}$** |
| **$s$** | **Cross-Domain & Global SIDs** | Number of **Global groups**, domain security principals, cross-domain Universal groups, and **SID History** items. Each entry occupies 8 bytes (or 40 bytes when crossing forest trust boundaries). | **$8\text{ bytes each}$** |

$$\text{Total Inherited Size} = (40 \times d) + (8 \times s)$$

### Operational Thresholds & Failure Modes

#### 1. The IIS HTTP 400 Bad Request Threshold ($12,000\text{ bytes}$)
When users access web applications (such as Outlook Web App, SharePoint, or internal portals) hosted on Microsoft Internet Information Services (IIS) using Windows Integrated Authentication (HTTP Negotiate/Kerberos), the client sends the Kerberos ticket inside the HTTP request header:

```http
Authorization: Negotiate YIIGeQYGKwYBBQUCoIIGbTCCBmig...
```

The Windows HTTP protocol stack (`HTTP.sys`) enforces strict maximum request header buffer limits:
* `MaxFieldLength`: Maximum size of any single HTTP request header field (Default: `16,384\text{ bytes}`).
* `MaxRequestBytes`: Maximum total size of all request headers combined (Default: `16,384\text{ bytes}`).

Because Base64 encoding increases data size by approximately **33%**, a PAC token exceeding **$12,000\text{ bytes}$** translates to an HTTP authorization header exceeding $16,000\text{ bytes}$, triggering an immediate failure:
```
HTTP/1.1 400 Bad Request (Request Header Too Long)
```

#### 2. The SharePoint & Multi-Tier Service Limit ($300\text{ groups}$)
Services utilizing DCOM, RPC, or SharePoint Claims-to-Windows Token Service (cWTS) experience performance degradation, thread pooling bottlenecks, and intermittent authentication failures when a single account belongs to more than 300 security groups.

#### 3. The Absolute Kerberos Limit ($48,000\text{ bytes}$ / $1,015\text{ groups}$)
By default on Windows Server 2012 through Windows Server 2025, the system-wide Kerberos buffer limit (`MaxTokenSize`) is capped at **$48,000\text{ bytes}$**.
Furthermore, the LSA security subsystem cannot assemble an access token with more than **$1,015\text{ security groups}$** due to architectural kernel buffer allocations.

When a user breaches this ceiling:
* Interactive workstation and RDP logons fail completely.
* Network drive mappings disconnect.
* Windows Event Viewer logs **Event ID 4** or **Event ID 6** (Source: `Kerberos-Key-Distribution-Center`).
* The system returns `STATUS_TOO_MANY_CONTEXT_IDS` (`0xC00000BB`).

---

### Executing Token Size Forensics with `Measure-ADUserTokenSize`

```powershell
Import-Module .\Modules\KerberosService.psm1

# Calculate PAC token size for a specific user
$report = Measure-ADUserTokenSize -Identity "jsmith"

# Output summary metrics
Write-Host "SamAccountName: $($report.SamAccountName)"
Write-Host "Direct Groups: $($report.DirectGroupsCount)"
Write-Host "Nested (Transitive) Groups: $($report.NestedGroupsCount)"
Write-Host "Total Security Groups: $($report.TotalSecurityGroups)"
Write-Host "Domain Local/Universal (d): $($report.DomainLocalAndUnivCount)"
Write-Host "Global/Foreign/SIDHistory (s): $($report.GlobalAndForeignCount)"
Write-Host "SID History Count: $($report.SidHistoryCount)"
Write-Host "Estimated Token Size: $($report.EstimatedTokenSizeBytes) bytes"
Write-Host "Risk Level: $($report.BloatRiskLevel)"
Write-Host "Risk Description: $($report.RiskDescription)"

# Review groups breakdown
$report.GroupsBreakdown | Select-Object GroupName, GroupScope, FormulaCategory, Contribution | Format-Table -AutoSize
```

---

## 4. SID History Bloat: Causes, Risks & Remediation

The `sIDHistory` attribute stores previous security identifiers of an object when it is migrated from one Active Directory domain or forest to another (e.g. using the Active Directory Migration Tool - ADMT).

```
+---------------------------------------------------------------------------------------------------+
| 🧬 SID History Inheritance Breakdown                                                              |
+---------------------------------------------------------------------------------------------------+
| User Account: CN=jsmith,OU=Users,DC=corp,DC=local                                                 |
| Primary SID:  S-1-5-21-1000-2000-3000-1105                                                        |
|                                                                                                   |
| sIDHistory Entries (Legacy Migrated SIDs):                                                        |
| 1. S-1-5-21-9999-8888-7777-512  (Former Domain: LEGACY_CORP\Domain Admins)  <- 🚨 HIGH PRIVILEGE  |
| 2. S-1-5-21-9999-8888-7777-1042 (Former Domain: LEGACY_CORP\Finance-Users)                       |
| 3. S-1-5-21-9999-8888-7777-1088 (Former Domain: LEGACY_CORP\VPN-Access)                          |
+---------------------------------------------------------------------------------------------------+
```

### Why SID History Causes Severe Bloat
1. **Compounding PAC Size**: Every SID History entry is included in the user's access token on every logon, expanding the `$s$` parameter in the token size formula.
2. **Hidden Security Vulnerability**: If a user's SID History includes SIDs from privileged groups in the source domain (e.g., `-512` Domain Admins or `-519` Enterprise Admins), the user retains administrative access across any surviving legacy domain or forest trusting that SID!

### Detecting SID History Across the Domain

```powershell
# Find all domain users retaining SID History
Get-ADUser -Filter 'sIDHistory -like "*"' -Properties sIDHistory, memberOf | ForEach-Object {
    [PSCustomObject]@{
        SamAccountName  = $_.SamAccountName
        SidHistoryCount = @($_.sIDHistory).Count
        SidHistorySIDs  = ($_.sIDHistory -join ', ')
    }
} | Format-Table -AutoSize
```

### Remediating SID History Bloat
Once domain consolidation is finalized and legacy access control lists have been re-permissioned, remove stale `sIDHistory` entries to streamline tokens:

```powershell
# Clear SID History from an account
Set-ADUser -Identity "jsmith" -Clear "sIDHistory"
```

---

## 5. Forest Relative Identifier (RID) Pool Telemetry (`Get-ADRidPoolStatus`)

Every security principal (user, group, computer) in an Active Directory domain has a unique **Security Identifier (SID)** composed of:
1. The **Domain Identifier** (common to all objects in the domain).
2. The **Relative Identifier (RID)** (a unique sequential 30-bit integer).

$$\text{Object SID} = \underbrace{\text{S-1-5-21-123456789-987654321-1122334455}}_{\text{Domain Identifier}} - \underbrace{1042}_{\text{Relative Identifier (RID)}}$$

```mermaid
graph TD
    subgraph Forest ["Domain Infrastructure"]
        FSMO["RID Master FSMO Role Owner<br/>(Manages Global RID Space)"]
        Pool["Global RID Pool<br/>~1.07 Billion Total RIDs (30-bit)"]
        FSMO --- Pool
    end

    subgraph Alloc ["Per-DC RID Allocations"]
        FSMO -- "Issues 500-RID Block" --> DC1["DC01 NTDS RID Set<br/>Pool: 48,000 - 48,500"]
        FSMO -- "Issues 500-RID Block" --> DC2["DC02 NTDS RID Set<br/>Pool: 47,500 - 48,000"]
        FSMO -- "Issues 500-RID Block" --> DC3["DC03 NTDS RID Set<br/>Pool: 47,000 - 47,500"]
    end

    subgraph Creation ["Object Provisioning"]
        DC1 -- "Assigns next available RID" --> NewUser["New User Object<br/>RID: 48,001"]
        DC1 -- "Assigns next available RID" --> NewGroup["New Group Object<br/>RID: 48,002"]
    end
```

### The 30-Bit RID Ceiling
The global RID pool space is capped at **$2^{30} - 1 = 1,073,741,823$** (approximately **$1.07\text{ billion}$** RIDs).

If a domain exhausts its global RID pool:
> [!CAUTION]
> **RID POOL EXHAUSTION HALTS THE DOMAIN**: No new users, groups, computers, or trust relationships can be created anywhere in the Active Directory domain. The domain must be migrated to a brand new forest.

### Monitoring RID Pool Status with `Get-ADRidPoolStatus`

The `Get-ADRidPoolStatus` cmdlet inspects `CN=RID Manager$,CN=System` and queries all domain controllers to evaluate global and per-DC pool health:

```powershell
Import-Module .\Modules\KerberosService.psm1

# Query RID pool telemetry
$ridStatus = Get-ADRidPoolStatus
$ridStatus | Format-Table Metric, Value, StatusBadge, Description -AutoSize
```

### Telemetry Output Breakdown:
* **RID Master FSMO Role Owner**: Hostname of the DC actively managing global allocations.
* **Remaining Forest RID Space**: Number of unallocated RIDs remaining before total exhaustion.
* **Global RID Space Consumed**: Percentage of the 30-bit allocation space consumed (typically $< 0.1\%$ in healthy environments).
* **Next Global RID to Allocate**: The starting integer for the next 500-RID block issued to a DC.
* **Per-DC Allocations**: Range of RIDs reserved locally on each DC (e.g. `48000 - 48500`).

---

## 6. User Rights & Windows Token Privileges (`Get-UserRightsPrivileges`)

In the Windows security model, **User Rights and Privileges** govern system-wide actions that bypass standard object-level DACLs. While object permissions dictate whether a user can read or write a specific directory attribute, token privileges determine whether an execution context can backup files, debug processes, or load device drivers.

```powershell
Import-Module .\Modules\KerberosService.psm1

# Query active user token privileges
$privileges = Get-UserRightsPrivileges
$privileges | Format-Table PrivilegeName, State, IsActive, Description -AutoSize
```

### High-Risk Token Privileges Catalog

| Windows Privilege Name | Display Name | Operational & Security Risk |
| :--- | :--- | :--- |
| `SeDebugPrivilege` | Debug Programs | Allows attaching to arbitrary running processes (including `lsass.exe`) to dump memory and extract plaintext credentials. |
| `SeBackupPrivilege` | Back Up Files and Directories | Bypasses all file system and registry read DACLs; permits copying `NTDS.dit` or SAM databases. |
| `SeRestorePrivilege` | Restore Files and Directories | Bypasses all file system and registry write DACLs; permits replacing system binaries. |
| `SeTcbPrivilege` | Act as Part of the Operating System | Identifies execution context as part of the Trusted Computer Base (TCB); can forge identity tokens. |
| `SeTakeOwnershipPrivilege` | Take Ownership of Files/Objects | Overrides object owner and security descriptors across the operating system. |
| `SeImpersonatePrivilege` | Impersonate a Client After Authentication | Common local privilege escalation vector (e.g., RottenPotato/JuicyPotato exploits). |
| `SeLoadDriverPrivilege` | Load and Unload Device Drivers | Permits loading kernel-mode drivers, enabling ring-0 rootkit execution. |

---

## 7. PowerShell Function Quick Reference

| Function Name | Primary Parameters | Description |
| :--- | :--- | :--- |
| `Get-KerberosTicketCache` | *(None)* | Inspects cached Kerberos TGT and Service Tickets for the current logon session. |
| `Clear-KerberosTicketCache` | *(None)* | Purges all cached Kerberos tickets from the local LSA session (`klist purge`). |
| `Test-KerberosSpnTicket` | `-Spn <string>` | Requests a service ticket for target SPN and measures acquisition latency. |
| `Measure-ADUserTokenSize` | `-Identity <string>` | Calculates estimated PAC token size, group breakdown, and bloat risk level. |
| `Get-ADRidPoolStatus` | *(None)* | Queries RID Master and DCs for global pool capacity and per-DC allocations. |
| `Get-UserRightsPrivileges` | *(None)* | Queries active token privileges and states assigned to the current process. |

---

## 8. SysAdmin Best Practice Guide & Troubleshooting Callouts

> [!TIP]
> **Use Universal Groups Sparingly in Multi-Domain Forests**: In multi-domain forests, Universal groups are stored in the Global Catalog and are replicated forest-wide. In the token size formula, Universal groups in the user's home domain contribute **40 bytes** ($d$), whereas Global groups contribute only **8 bytes** ($s$). Sticking to standard **AGDLP** (Accounts $\rightarrow$ Global $\rightarrow$ Domain Local $\rightarrow$ Permissions) keeps tokens lean.

> [!WARNING]
> **Adjusting IIS MaxFieldLength as a Tactical Stopgap**: If users experience HTTP 400 errors due to token bloat while group remediation is underway, increase the IIS registry buffers on web servers:
> ```registry
> HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\HTTP\Parameters
> "MaxFieldLength"=dword:0000ffff (65535)
> "MaxRequestBytes"=dword:01000000 (16777216)
> ```
> *Note: This is a temporary tactical workaround; long-term remediation requires cleaning up nested groups.*

> [!CAUTION]
> **Monitor Rogue Script RID Consumption**: Broken administrative provisioning scripts running in rapid loops (e.g. creating and deleting thousands of temporary service accounts) consume RIDs permanently. Once assigned, a RID cannot be reclaimed or reused. Check `Get-ADRidPoolStatus` to verify the global consumption percentage remains $< 1\%$.

> [!NOTE]
> **Pivoting to Token Bloat from Any Grid**: You can calculate token size for any user in Active Directory Management Studio by right-clicking the user in the **Users Grid** $\rightarrow$ **"🎫 Use With..."** $\rightarrow$ **"Calculate PAC Token Size"**.
