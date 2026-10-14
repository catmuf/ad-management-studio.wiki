# Troubleshooting & Frequently Asked Questions (FAQ)

This guide provides solutions to operational issues, application diagnostics, account lockout forensics, in-process detached window behavior, and the comprehensive Active Directory error code dictionary.

---

## ❓ Frequently Asked Questions (FAQ)

### Does AD Management Studio require the RSAT Active Directory module?
**No.** Active Directory Management Studio features a built-in **Dual-Engine Directory Bridge**. If the Microsoft RSAT `ActiveDirectory` PowerShell module is absent, the application automatically activates native .NET `System.DirectoryServices` (ADSI) and `System.DirectoryServices.Protocols` (S.DS.P) mode. All 19 workspaces—including User Management, LDIF Studio, Raw Attribute Editor, and Security Audits—remain fully operational.

### Does the application modify the Active Directory Schema?
**No.** Active Directory Management Studio does not install schema extensions, register auxiliary classes, or modify directory partitions. It utilizes standard RFC 4511 LDAP v3 operations and default Active Directory schema definitions.

### Do I need Domain Admin credentials to launch the application?
**No.** Any standard domain user can launch the tool to browse directory objects permitted by Active Directory's default read permissions. Write actions (creating users, resetting passwords, editing attributes, or relocating OUs) only require standard delegated permissions on the target Organizational Units.

### Can Helpdesk staff use the application safely?
**Yes.** High-impact operations (such as deleting objects, resetting AdminSDHolder orphans, or moving OUs) are guarded by interactive confirmation modals detailing the target Distinguished Names and requiring explicit confirmation. Furthermore, accidental deletion protection is enabled by default on all newly created containers.

### Does the application work through firewalls and over VPNs?
**Yes.** As long as standard Active Directory ports are routed through your firewall or VPN tunnel (Port 389 for LDAP, Port 636 for LDAPS, Port 3268 for Global Catalog, Port 88 for Kerberos, and Port 53 for DNS), the application operates seamlessly.

---

## 📝 Application Logging Service (`LoggingService.psm1`)

Active Directory Management Studio includes an automated application logging service with zero-configuration startup.

```mermaid
flowchart TD
    ErrorOccurs["Error or Unhandled Exception Occurs"] --> Trap["Interception Layer<br/>- WPF Dispatcher Trap (Register-WpfExceptionHandler)<br/>- AppDomain Global Trap (Register-GlobalAppDomainExceptionHandler)"]
    Trap --> WriteLog["Logging Service (LoggingService.psm1)<br/>Synchronized File Lock [Monitor]"]
    WriteLog --> SessionLog["logs/YYYY-MM-DD_HH-mm.log<br/>(Full Operational Trace)"]
    WriteLog --> ErrorLog["logs/errors_YYYY-MM-DD_HH-mm.log<br/>(Errors &amp; Fatal Stack Traces)"]
    ErrorLog --> FastView["Operator Shortcut: Press Ctrl+Shift+L<br/>Opens Active Error Log in Notepad"]
```

### Log File Location & Format:
* **Log Directory**: Stored in `logs/` at the root of the project.
* **Session Log File**: `logs/YYYY-MM-DD_HH-mm.log` (All operations, LDAP queries, timing metrics, and information).
* **Dedicated Error Log File**: `logs/errors_YYYY-MM-DD_HH-mm.log` (Warnings, errors, inner exception chains, and PowerShell script stack traces).

### Quick Diagnostic Actions:
* **Open Error Log**: Press `Ctrl+Shift+L` anywhere in the application to open the current error log immediately in Notepad.
* **Open Logs Folder**: Click the status indicator at the bottom-left of the main window and choose **Open Logs Folder** to open `logs/` in Windows Explorer.
* **Log Retention**: Log files rotate automatically per session. Old logs can be purged via `Clear-AppLogs -OlderThanDays 30` or directly from the Settings workspace.

---

## 📖 Directory & Security Error Code Dictionary

The **Error Code Decoder** (`Resolve-ADErrorCode` in `DiagnosticService.psm1`) decodes numeric, hexadecimal, and symbolic errors across Win32, HRESULT, LDAP, and Kerberos subsystems:

| Error Code | Category | Symbolic Name | Meaning & Corrective SysAdmin Action |
| :--- | :--- | :--- | :--- |
| `5` / `0x80070005` | Win32 / HRESULT | `ERROR_ACCESS_DENIED` | **Access Denied**: The executing Windows user lacks permissions on the target object. Elevate PowerShell or verify OU delegation permissions. |
| `1326` / `0x52e` | Win32 / Kerberos | `ERROR_LOGON_FAILURE` | **Logon Failure**: Invalid username or bad password entered during authentication or simple bind. |
| `1330` | Win32 | `ERROR_PASSWORD_EXPIRED` | **Password Expired**: The account's password has reached the domain maximum password age and must be reset. |
| `1331` | Win32 | `ERROR_ACCOUNT_DISABLED` | **Account Disabled**: The user account has the `ACCOUNTDISABLE` flag set in its `userAccountControl` bitmask. |
| `1332` | Win32 | `ERROR_NONE_MAPPED` | **None Mapped**: A Security Identifier (SID) could not be resolved to an account name. Indicates a deleted/tombstoned account or an unreachable external domain trust. |
| `1909` / `0x775` | Win32 | `ERROR_ACCOUNT_LOCKED_OUT` | **Account Locked Out**: The account exceeded domain bad password thresholds and is currently locked out. |
| `1722` | Win32 | `RPC_S_SERVER_UNAVAILABLE` | **RPC Server Unavailable**: TCP Port 135 or dynamic RPC ports (49152–65535) are blocked by a firewall between workstation and DC. |
| `0x80072030` | HRESULT | `ERROR_DS_NO_SUCH_OBJECT` | **No Such Object**: The requested Distinguished Name does not exist in Active Directory. |
| `LDAP 0` | LDAP v3 | `LDAP_SUCCESS` | Operation completed successfully. |
| `LDAP 32` | LDAP v3 | `LDAP_NO_SUCH_OBJECT` | Target object or container DN was not found in the directory hierarchy. |
| `LDAP 34` | LDAP v3 | `LDAP_INVALID_DN_SYNTAX` | Malformed Distinguished Name syntax (e.g. unescaped commas or missing RDN prefixes). |
| `LDAP 49` | LDAP v3 | `LDAP_INVALID_CREDENTIALS` | Authentication credentials rejected by the directory server. |
| `LDAP 50` | LDAP v3 | `LDAP_INSUFFICIENT_RIGHTS` | Caller lacks write permissions or attribute-level rights on the target directory object. |
| `LDAP 51` / `0x51` | LDAP v3 | `LDAP_SERVER_DOWN` | TCP connection to Domain Controller failed or timed out. Verify port 389/636 connectivity. |
| `LDAP 53` | LDAP v3 | `LDAP_UNWILLING_TO_PERFORM` | Directory rejected operation due to constraints (e.g. password history, complexity, or minimum length violations). |
| `LDAP 68` | LDAP v3 | `LDAP_ALREADY_EXISTS` | An object with the specified `sAMAccountName`, `cn`, or RDN already exists in the destination container. |
| `0x18` | Kerberos KDC | `KDC_ERR_PREAUTH_FAILED` | Kerberos pre-authentication failed due to an invalid password. |
| `0x25` | Kerberos KDC | `KDC_ERR_PREAUTH_REQUIRED` | Clock skew error: Time divergence between workstation and Domain Controller exceeds 5 minutes (`KRB_AP_ERR_SKEW`). |

---

## 🔍 Account Lockout Source Forensics

When an account repeatedly locks out, identifying the source device is essential. Active Directory Management Studio provides automated lockout tracing via `Find-ADAccountLockoutSource` in `DiagnosticService.psm1`.

```mermaid
sequenceDiagram
    participant Admin as SysAdmin
    participant Studio as Active Directory Studio
    participant DCs as All Domain Controllers
    participant BadDC as Culprit Domain Controller
    participant Workstation as Offending Workstation

    Admin->>Studio: Enter Locked Account & Click 'Trace Lockout'
    Studio->>DCs: Query badPwdCount & lockoutTime in Parallel
    DCs-->>Studio: Report Highest badPwdCount on DC02
    Studio->>BadDC: Read Security Event Log (Event ID 4740)
    BadDC-->>Studio: Return Caller Computer Name: 'DESKTOP-FIN04'
    Studio-->>Admin: Display Culprit Workstation & Timestamp
    Admin->>Studio: Click 'Unlock on All DCs' (Expedited Sync)
    Studio->>DCs: Clear lockoutTime Across All Reachable DCs
```

### Forensic Investigation Steps:
1. Navigate to **Diagnostics Toolbox** (or right-click the user in **Users** and choose **Use With... > Trace Lockout Source**).
2. Enter the target `sAMAccountName` and click **Investigate Lockout Source**.
3. The engine contacts all domain controllers concurrently, queries bad password counts, and queries the Security Event Log of the culprit DC for **Event ID 4740** (*A user account was locked out*).
4. The output reveals:
   * **Originating Workstation**: Hostname or IP address generating the bad authentication attempts (e.g. stale mapped drive, old Windows service, or smartphone with outdated ActiveSync profile).
   * **Lockout Timestamp**: Exact millisecond timestamp of the triggering attempt.
   * **Bad Password Count**: Breakdown across all DCs.
5. Click **⚡ Unlock on All DCs** (`Unlock-ADUserAcrossDCs`) to unlock the account concurrently across all controllers, bypassing Active Directory replication delays.

---

## 🪟 In-Process Detached Windows & Multi-Monitor Diagnostics

Active Directory Management Studio supports detaching any workspace panel into an independent, modeless window for multi-monitor workstations (`Detach-PanelToWindow`).

### Common Detached Window Scenarios:

#### 1. "Multi-Window workspace is currently disabled in Settings"
* **Cause**: `UI.AllowMultiWindow` is set to `false` in `config.json`.
* **Fix**: Navigate to **⚙️ Settings**, check **Allow Window Detachment**, and click **Save Configuration**.

#### 2. Re-docking a Detached Window
* **Action**: Click **📥 Dock Back** in the top-right header of `DetachedPanelWindow.xaml` or close the window.
* **Mechanism**: The visual panel element is safely unmounted from the child window host and reparented back into `MainWindow.ViewportContainer`. Cached scroll positions, active filters, and selection states are restored seamlessly.

#### 3. Exception Isolation on Shared Dispatcher
* **Guarantee**: Both the main window and all detached windows run on the shared application Dispatcher. If an unhandled exception occurs inside a detached window, `Register-WpfExceptionHandler` traps the error, writes a full stack trace to `logs/errors_YYYY-MM-DD_HH-mm.log`, and prevents the main application process from crashing.

---

## 🌐 Common Environmental Scenarios & Troubleshooting

### 1. `The server is not operational` or `Unable to contact the server`

```mermaid
flowchart LR
    Workstation["Client Workstation"] --"❌ Connection Failed"--> PortTest{"Test TCP Connectivity"}
    PortTest -->|Port 389/636 Closed| Firewall["Inspect Network Firewalls / VPN Gateway"]
    PortTest -->|DNS Failed| DNS["Verify DNS Points to Domain Controller IP"]
    PortTest -->|Success| Config["Specify Preferred DC in config.json"]
```

#### Cause:
The workstation cannot resolve the Active Directory domain name via DNS or network firewalls are blocking TCP ports 389 (LDAP), 636 (LDAPS), or 9389 (ADWS).

#### Verification & Remediation:
1. **Verify DNS Resolution**:
   ```powershell
   Resolve-DnsName corp.example.com
   ```
2. **Test LDAP TCP Socket**:
   ```powershell
   Test-NetConnection -ComputerName "dc01.corp.example.com" -Port 389
   ```
3. **Hardcode Preferred DC**: If your environment has unreachable domain controllers, open `config.json` and set a reachable DC in `"DomainController"`:
   ```json
   "Domain": {
     "DomainController": "dc01.corp.example.com"
   }
   ```

---

### 2. `Access is denied` (Win32 Error 5 / LDAP 50)

#### Cause:
The active Windows user lacks write rights on the target container or directory object.

#### Solutions:
1. **Inspect Object ACL**: Open the **Security & ACLs** tab, enter the object DN, and review the DACL ACEs and Effective Permissions.
2. **AdminSDHolder Orphan Check**: If the target user was previously in `Domain Admins`, Active Directory has severed DACL inheritance. Go to **Security & ACLs > AdminSDHolder**, click **Scan Protected Orphans**, and click **Restore Inheritance**.
3. **Launch with Alternate Credentials**:
   ```powershell
   Start-Process powershell.exe -Credential (Get-Credential) -ArgumentList "-STA -NoProfile -ExecutionPolicy Bypass -File .\main.ps1"
   ```

---

### 3. Kerberos Clock Skew (`0x25` / `KRB_AP_ERR_SKEW`)

#### Cause:
Kerberos v5 authentication strictly forbids time drift greater than 5 minutes (300 seconds) between client workstations and Domain Controllers to protect against replay attacks.

#### Solution:
Synchronize your workstation's system clock with the domain time hierarchy:
```cmd
w32tm /resync /force
```

---

### 4. `Execution of scripts is disabled on this system`

#### Cause:
The Windows PowerShell execution policy restricts running unsigned `.ps1` files.

#### Solution:
Enable script execution for the current user process:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
Or launch using the process bypass parameter:
```powershell
powershell.exe -STA -NoProfile -ExecutionPolicy Bypass -File .\main.ps1
```

---

### 5. `The specified identity already exists` (LDAP Error 68)

#### Cause:
Attempting to provision a user or group whose `sAMAccountName`, `userPrincipalName`, or CN is already assigned to another object.

#### Solution:
Click **Auto Suggest** in the user creation dialog. The engine checks the directory for conflicts and automatically appends a numeric increment to guarantee identity uniqueness across the domain.

---

## 🔗 Related Documentation
* [Architecture & Technical Design](Architecture-and-Design)
* [Security Audits & Executive Reports Guide](Security-Audits-and-Reports)
* [Configuration & Customization Guide](Configuration-and-Customization)
* [Installation and Prerequisites](Installation-and-Prerequisites)
