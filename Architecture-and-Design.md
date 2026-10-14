# Architecture & Technical Design

This document details the internal design, threading model, modular service layer, and software architecture of **Active Directory Management Studio**.

---

## 🏛️ High-Level System Architecture

Active Directory Management Studio adopts a **three-tier decoupled architecture** with a hardware-accelerated WPF presentation layer, an in-process controller orchestrator, and an 11-module service tier capable of dual-engine execution.

```mermaid
graph TD
    subgraph Presentation ["Presentation Layer (WPF / XAML)"]
        UI_Main["MainWindow.xaml"]
        UI_Detached["DetachedPanelWindow.xaml / DetachedGridDialog.xaml"]
        UI_User["UserDialog.xaml / UserDetailDialog.xaml / PasswordDialog.xaml"]
        UI_Grp["GroupDialog.xaml / MemberDialog.xaml"]
        UI_OU["OUDialog.xaml / MoveDialog.xaml"]
        UI_Acl["AclBrowserDialog.xaml / ResolverDialog.xaml"]
        UI_Tools["AttributeEditDialog.xaml / Asn1ViewerDialog.xaml / CompareValuesDialog.xaml"]
        UI_Gpo["GpoExplorerDialog.xaml / ColumnChooserDialog.xaml / ConnectionDialog.xaml"]
    end

    subgraph Controller ["Controller / Event Orchestration Layer"]
        MainScript["main.ps1<br/>STA Thread Launcher, Window Dispatcher &amp; Event Handlers"]
    end

    subgraph Business ["Service / Business Logic Layer (11 Service Modules)"]
        ADService["ADService.psm1<br/>Core Directory Operations &amp; Dual-Engine Bridge"]
        AclService["AclService.psm1<br/>Access Control, Security Descriptors &amp; SDProp"]
        ConfigService["ConfigService.psm1<br/>Configuration Persistence, Profiles &amp; Bookmarks"]
        DiagnosticService["DiagnosticService.psm1<br/>NetTools Diagnostics, Lockouts &amp; Circular Groups"]
        ExportService["ExportService.psm1<br/>CSV, JSON, LDIF, DSML v2, SCIM 2.0 &amp; Reports"]
        GpoService["GpoService.psm1<br/>GPO Hierarchy, Registry.pol &amp; Multi-DC Consistency"]
        KerberosService["KerberosService.psm1<br/>Ticket Cache, PAC Token Size &amp; RID Pool"]
        LoggingService["LoggingService.psm1<br/>Application Error Logging, Session Files &amp; Exception Traps"]
        NetworkService["NetworkService.psm1<br/>Sites, Subnets, DC Locator &amp; Cert Diagnostics"]
        ReplicationService["ReplicationService.psm1<br/>Replication Metadata, USNs &amp; Canary Latency"]
        ValidationService["ValidationService.psm1<br/>UAC Bitmasks, LDAP Filters, LargeInt &amp; SCIM"]
    end

    subgraph Infrastructure ["Enterprise Infrastructure Layer"]
        RSAT["ActiveDirectory Module (RSAT / ADWS)"]
        ADSI["System.DirectoryServices (ADSI / COM)"]
        SDSP["System.DirectoryServices.Protocols (S.DS.P / Pure LDAP v3)"]
        ADDS["Domain Controllers / Active Directory DS (LDAP:389 / LDAPS:636 / Kerberos:88)"]
    end

    Presentation <--> MainScript
    MainScript --> Business
    ADService --> RSAT
    ADService --> ADSI
    ADService --> SDSP
    AclService --> ADSI
    ReplicationService --> SDSP
    RSAT --> ADDS
    ADSI --> ADDS
    SDSP --> ADDS
```

---

## 📦 The 11 Core Service Modules

The application logic is partitioned into 11 modular PowerShell script modules (`.psm1`) located in `Modules/`:

### 1. `ADService.psm1` (Core Directory Operations & Provider Bridge)
* **Directory Lifecycle**: Comprehensive management of Users, Groups, Computers, and Organizational Units.
* **Dual-Engine Directory Bridge**: Seamless abstraction layer that invokes official Microsoft RSAT cmdlets (`Get-ADUser`, `New-ADUser`, etc.) when present, or automatically delegates to native .NET `System.DirectoryServices` (ADSI) and `System.DirectoryServices.Protocols` (S.DS.P) when RSAT is unavailable.
* **LDAP Query Engine (`Invoke-LdapQuery`)**: Paged, multi-attribute directory searches supporting RFC 4515 LDAP filters, root/subtree/one-level scopes, and connection pooling.
* **Compare & Reconciliation Engine (`Compare-ADObjects`)**: Multi-attribute difference analyzer with drill-down diff generation.
* **Security Audits Provider (`Get-ADSecurityAuditReport`)**: Core assessment engine executing 21+ directory hygiene and security risk evaluations.

### 2. `AclService.psm1` (Access Control & Security Descriptors)
* **Security Descriptor Parser (`ConvertFrom-ADSecurityDescriptorString`, `Get-ADObjectAcl`)**: Parses binary security descriptors and raw SDDL strings into structured DACL and SACL Access Control Entries (ACEs).
* **Effective Permissions Engine (`Get-ADEffectivePermissions`)**: Resolves trustee group expansions, token groups, and canonical ACE inheritance flags (`CI`, `OI`, `NP`, `IO`) to compute real-time effective rights.
* **AdminSDHolder & SDProp Auditor**: Detects lingering protected accounts (`Find-AdminSDHolderOrphans`), restores DACL inheritance (`Reset-AdminSDHolderOrphan`, `Reset-AllAdminSDHolderOrphans`), and triggers instantaneous PDC propagation tasks (`Invoke-ADSDPropTask`).
* **Domain-Wide Rights Finder (`Find-ADTrusteeAssignments`)**: Scans containers and directory trees to isolate everywhere a specific security principal holds delegated rights.

### 3. `ConfigService.psm1` (Configuration Persistence & Environment Context)
* **Configuration State Management**: Reads, validates, and serializes preferences to `config.json`.
* **Multi-Environment Profiles**: Manages custom connection endpoints, port mappings, SSL flags, and search bases.
* **Directory Favorites & Bookmarks (`Get-ADBookmarks`, `Add-ADBookmark`, `Remove-ADBookmark`)**: Stores and manages persistent object bookmarks across sessions.
* **Directory Discovery (`Get-ADEnvironmentContext`)**: Resolves forest roots, domain naming contexts, PDC Emulators, and NetBIOS domains via RootDSE.

### 4. `DiagnosticService.psm1` (NetTools Diagnostic Suite & Forensics)
* **Account Lockout Forensics (`Find-ADAccountLockoutSource`)**: Correlates bad password counts across all reachable domain controllers and inspects Security Event Log **Event ID 4740** to identify the caller workstation hostname and IP address.
* **Expedited Multi-DC Unlocker (`Unlock-ADUserAcrossDCs`)**: Unlocks accounts simultaneously across all domain controllers to defeat replication latency.
* **Circular Group Detector (`Find-CircularGroupReferences`)**: Uses Depth-First Search (DFS) graph cycle detection to find nested group recursion loops.
* **Side-by-Side Group Diff (`Compare-ADUserGroupMemberships`)**: Compares direct and transitive group memberships of two accounts side-by-side.
* **Multi-Platform Codec (`Resolve-ADErrorCode`)**: Translates Win32 errors, HRESULT hexadecimal values, and LDAP status codes into plain-English explanations.

### 5. `ExportService.psm1` (Data Interoperability & Reporting)
* **RFC 2849 LDIF Engine (`Export-ADDataToLdif`, `New-LdifChangeScript`)**: Generates standards-compliant LDIF import scripts and diff scripts.
* **Data Exporters**: Serializes directory datasets into UTF-8 CSV with Byte Order Mark (`Export-ADDataToCsv`), structured JSON (`Export-ADDataToJson`), and DSML v2 XML (`Export-ADDataToDsml`).
* **Cloud Identity SCIM 2.0 (`Export-ADDataToScim`, `New-ScimBulkRequest`)**: Generates RFC 7643 SCIM user/group records and RFC 7644 Section 3.7 BulkRequest JSON payloads.
* **HTML Executive Reports (`Export-ADSecurityAuditToHtml`, `Get-ADObjectHtmlContent`)**: Produces high-contrast, self-contained executive dossiers with CSS styling.

### 6. `GpoService.psm1` (Group Policy & Consistency)
* **GPO Hierarchy & Links (`Get-ADGpoHierarchy`)**: Maps domain roots, OUs, and site link hierarchies to uncover policy inheritance and enforcement blocks.
* **Registry.pol Binary Parser (`Read-GpoRegistryPol`)**: Parses raw `Registry.pol` PReg files from SYSVOL to inspect administrative template registry writes.
* **SYSVOL / AD Multi-DC Consistency (`Test-GpoReplicationMultiDC`)**: Compares AD directory `versionNumber` against SYSVOL `GPT.ini` versions across all domain controllers.
* **WMI Filter Inspector (`Get-ADWmiFilters`)**: Catalogs domain WMI filters and associated queries.

### 7. `KerberosService.psm1` (Authentication & Token Bloat)
* **LSA Ticket Cache (`Get-KerberosTicketCache`, `Clear-KerberosTicketCache`)**: Inspects and purges cached Kerberos TGT and service tickets (`klist.exe` bridge).
* **SPN Ticket Validator (`Test-KerberosSpnTicket`)**: Verifies ticket acquisition paths and measures response latency for arbitrary service principal names.
* **PAC Token Size Forensics (`Measure-ADUserTokenSize`)**: Implements Microsoft's PAC token size equation ($\text{TokenSize} = 1200 + 40d + 8s$) to predict HTTP 400 Bad Request errors and Kerberos token bloat.
* **Forest RID Pool Monitor (`Get-ADRidPoolStatus`)**: Tracks global RID allocation across the RID Master pool and per-DC allocations.

### 8. `LoggingService.psm1` (Structured Application Logging & Exception Traps)
* **Timestamped Session Logs**: Writes structured diagnostic entries into `logs/YYYY-MM-DD_HH-mm.log` and dedicated `logs/errors_YYYY-MM-DD_HH-mm.log`.
* **Thread-Safe Writing**: Uses monitor synchronization locks (`[System.Threading.Monitor]`) to prevent file contention between worker runspaces and the UI dispatcher.
* **Global AppDomain Exception Trap (`Register-GlobalAppDomainExceptionHandler`)**: Catches unhandled CLR exceptions across background threads.
* **WPF Dispatcher Exception Trap (`Register-WpfExceptionHandler`)**: Intercepts unhandled UI thread errors, records stack traces, and prevents application termination.

### 9. `NetworkService.psm1` (Sites, Subnets & DC Locator)
* **DC Locator API (`Invoke-DsGetDcName`)**: Interfaces with Windows Netlogon DC locator mechanisms to determine site affinity and reachable controllers.
* **Sites & Services Topology (`Test-ADSubnetOverlap`)**: Converts IPv4 subnets to 32-bit integer ranges to identify overlapping CIDR blocks causing locator flapping.
* **Transport Diagnostics (`Test-ADDcResolution`, `Test-ADUncPath`)**: Measures socket latency on LDAP, LDAPS, Kerberos, and SMB endpoints.
* **Certificate Diagnostic Suite (`Test-WebsiteCertificate`)**: Tests SSL/TLS bindings, certificate validity, expiration, and trust chains on port 636.

### 10. `ReplicationService.psm1` (Directory Replication & Synchronization)
* **Replication Metadata (`Get-ADReplicationAttributeMetadata`)**: Queries `msDS-ReplAttributeMetaData` to identify the originating DC, USN, version count, and modification timestamp for any directory attribute.
* **Real-Time Non-Replicated Last Logon (`Get-ADMultiDCRealTimeLastLogon`)**: Scans all reachable DCs in parallel to discover actual last logon activity without waiting for the 14-day `lastLogonTimestamp` replication cycle.
* **Active Canary Replication Test (`Invoke-ADCanaryReplicationTest`)**: Performs live latency benchmarking and highest committed USN tracking relative to the PDC Emulator.
* **DirSync Engine (`Get-ADDirSyncChanges`)**: Explores incremental changes using the LDAP DirSync control (OID `1.2.840.113556.1.4.841`).

### 11. `ValidationService.psm1` (Data Typing, RFC Parsers & Sanitization)
* **UAC Bitmask Decoder (`ConvertFrom-UACFlags`, `ConvertTo-UACFlags`)**: Encodes and decodes the 18 flags of the `userAccountControl` bitmask.
* **Active Directory Type Converters**: Decodes `LargeInteger` FileTime stamps (`ConvertFrom-ADLargeInteger`), binary GUIDs (`ConvertFrom-ADGuid`), and Security Identifiers (`ConvertFrom-ADSid`).
* **RFC 4515 LDAP Filter Engine (`Test-LdapFilter`, `Convert-LdapFilterToHumanText`)**: Validates filter syntax and generates plain-English explanations.
* **SCIM Filter Translator (`Convert-ScimFilterToLdap`, `Convert-LdapFilterToScim`)**: Translates bidirectional query syntax between RFC 7644 SCIM and RFC 4515 LDAP.
* **Identity Sanitizers**: Provides diacritic stripping (`Remove-Diacritics`), cryptographically secure password generation (`New-SecurePassword`), and enterprise username generation (`Get-SuggestedUsername`).

---

## 🖼️ Catalog of the 18 XAML Views & Dialogs

All graphical presentation files reside in the `Views/` folder:

| View File | Type | Architectural Purpose & Scope |
| :--- | :--- | :--- |
| `MainWindow.xaml` | Primary Window | Central multi-tab shell hosting 19 operational panels, sidebar navigation, global search omnibar, theme toggles, breadcrumb bar, and status monitor. |
| `AclBrowserDialog.xaml` | Modal Dialog | Advanced Access Control List browser featuring DACL ACEs, SACL Auditing, Effective Rights Matrix, and Raw SDDL viewers. |
| `Asn1ViewerDialog.xaml` | Modal Dialog | Low-level ASN.1 / BER binary decoder for inspecting raw directory octet strings, X.509 certs, and security blobs. |
| `AttributeEditDialog.xaml` | Modal Dialog | Multi-mode raw attribute editor supporting String/Scalar, Multi-valued arrays, UAC bitmask tree, and binary/photo/certificate views. |
| `ColumnChooserDialog.xaml` | Modal Dialog | Interactive DataGrid column picker allowing operators to customize visible attributes across all data tables. |
| `CompareValuesDialog.xaml` | Modal Dialog | Detailed side-by-side scalar and multi-line difference viewer used by the Object Compare engine. |
| `ConnectionDialog.xaml` | Modal Dialog | Multi-environment connection profile manager with custom ports, LDAPS SSL toggles, credential configuration, and DNS SRV discovery. |
| `DetachedGridDialog.xaml` | Modeless Window | Floating dataset window providing multi-monitor viewing, real-time omnibar search, and CSV/HTML export for any directory grid. |
| `DetachedPanelWindow.xaml` | Modeless Window | In-process detached workspace shell that hosts complete functional panels independently with dock-back support. |
| `GpoExplorerDialog.xaml` | Modal Dialog | Group Policy Object explorer displaying link hierarchy, WMI filters, and parsed `Registry.pol` settings. |
| `GroupDialog.xaml` | Modal Dialog | Security and distribution group creation modal supporting Scope, Category, and container selection. |
| `MemberDialog.xaml` | Modal Dialog | Group membership manager featuring Direct vs. Transitive (`LDAP_MATCHING_RULE_IN_CHAIN`) resolution and add/remove actions. |
| `MoveDialog.xaml` | Modal Dialog | Container relocation dialog providing an interactive OU tree picker and accidental deletion validation. |
| `OUDialog.xaml` | Modal Dialog | Organizational Unit creation modal with automated accidental deletion protection flags. |
| `PasswordDialog.xaml` | Modal Dialog | Administrative password reset dialog featuring cryptographically secure password generation, unlock toggles, and forced password change. |
| `ResolverDialog.xaml` | Modeless Window | The Incident Scratchpad (`Ctrl+R`): Multi-entity freeform parser for SIDs, GUIDs, UPNs, IPs, and DNs with 1-click diagnostic pivoting. |
| `UserDetailDialog.xaml` | Modal Dialog | Full identity dossier view with multi-tab properties (General, Organization, Telephony, Account Flags, Member Of, Raw Attributes). |
| `UserDialog.xaml` | Modal Dialog | User provisioning dialog with automated naming convention suggestions, password generation, and OU placement. |

---

## 🪟 In-Process Multi-Instance Window Detachment Architecture

Active Directory Management Studio provides a **zero-latency in-process window detachment engine** (`Detach-PanelToWindow`). Unlike multi-process applications that spawn separate OS processes (incurring heavy startup latency, authentication renegotiation, and memory duplication), detached windows operate entirely within the primary process.

```mermaid
sequenceDiagram
    participant Main as MainWindow (Primary UI)
    participant DetachEngine as Detach-PanelToWindow
    participant DetachedWin as DetachedPanelWindow (Child Window)
    participant Dispatcher as Shared WPF Dispatcher

    Main->>DetachEngine: Trigger Detach (Ctrl+Shift+D or Context Menu)
    DetachEngine->>Main: Save-TabSessionState (Cache scroll, filters, selection)
    DetachEngine->>DetachEngine: Remove Panel from MainWindow.ViewportContainer
    DetachEngine->>DetachedWin: Load-XamlWindow (Views/DetachedPanelWindow.xaml)
    DetachEngine->>DetachedWin: Propagate Window Resources & Dynamic Brushes
    DetachEngine->>Dispatcher: Register-WpfExceptionHandler (Attach crash guard)
    DetachEngine->>DetachedWin: Mount Panel into DetachedContentHost
    DetachedWin-->>Main: Window.Show() (Modeless execution)
    Note over Main,DetachedWin: Concurrent Multi-Monitor Operation on Shared Dispatcher
    DetachedWin->>DetachEngine: User clicks 'Dock Back' or closes window
    DetachEngine->>DetachedWin: Unmount Panel from DetachedContentHost
    DetachEngine->>Main: Re-mount Panel into ViewportContainer
    DetachEngine->>Main: Restore-TabSessionState (Restore selection & state)
```

### Architectural Guarantees:
1. **Shared Dispatcher Thread Model**: Detached windows run on the primary Single-Threaded Apartment (STA) dispatcher. There is zero inter-process communication (IPC) overhead, zero cross-process serialization penalty, and instantaneous UI response.
2. **Visual Tree Reparenting**: When a panel is detached, the framework safely unbinds the UI element from `MainWindow.ViewportContainer` and mounts it as the visual root of `DetachedContentHost`. 
3. **Crash-Free Dock-Back**: Closing a detached window or clicking **Dock Back** triggers a clean teardown handler (`$HandleCloseOrDock`), restoring the panel to the main window container without state loss or memory leaks.
4. **Independent Secondary Panels**: If an administrator opens duplicate instances of the same workspace (e.g. comparing two different user sets side-by-side), `New-PanelInstance` dynamically instantiates a fresh visual tree with dedicated control hashtables.

---

## 🎨 Dynamic Theme Engine (Light & Dark Modes)

The interface utilizes a **hardware-accelerated dynamic resource theme engine** supporting Dark Mode, Light Mode, and customizable accent tones (Blue, Emerald, Purple, Amber).

```
[Theme Selection: Light / Dark]
              |
              v
     Set-ApplicationTheme
              |
              +---> Updates Application.Current.Resources
              +---> Updates Window.Resources (Main & All Detached)
              |
  +-----------+-----------+---------------------+
  |                       |                     |
  v                       v                     v
{DynamicResource       {DynamicResource      {DynamicResource
 BgSurface}            TextPrimary}          AccentColor}
 (#14161C / #F8FAFC)   (#E2E8F0 / #0F172A)   (#0078D4 / #107C41)
```

### Key Theming Mechanisms:
1. **Dynamic Resource Resolution**: UI controls bind to color definitions using `{DynamicResource Key}` instead of static hex values. When the theme shifts, WPF recalculates visual brushes in-place without reloading XAML trees.
2. **Lossless Dark Mode Cache**: On initial startup, `Set-ApplicationTheme` caches all original dark mode brushes into `$script:OriginalBrushes`. When switching from Light back to Dark mode, colors are restored with 100% fidelity.
3. **Transparent Brush Protection**: Transparent backgrounds (`#00FFFFFF`, alpha channel = 0) are identified by `Convert-BrushToHex` and preserved as `"TRANSPARENT"` rather than being erroneously mapped to solid text colors.
4. **Win32 Popup Isolation Handling**: WPF `Popup` and `ComboBox` dropdown controls render in distinct Win32 HWND surfaces outside the window's visual tree. The theme engine explicitly registers `DropDownBg`, `DropDownBorderBrush`, and `DropDownItemHoverBg` at the root application resource dictionary level to ensure complete styling inside dropdown menus.
5. **Action Button Contrast Protection**: `Apply-ThemeNode` inspects background luminance on primary action buttons (Save, Create, Delete, Reset). Regardless of whether Light or Dark theme is active, crisp high-contrast white text (`#FFFFFF`) is enforced on colored action buttons.

---

## 📝 Logging Service Architecture (`LoggingService.psm1`)

Application stability, background thread errors, and diagnostic events are handled by the centralized **Logging Service**:

```
+-------------------------------------------------------------------------------+
|                       Active Directory Management Studio                      |
+---------------------------------------+---------------------------------------+
                                        |
                 +----------------------+----------------------+
                 |                                             |
                 v                                             v
     [AppDomain Global Trap]                       [WPF Dispatcher Trap]
   Register-GlobalAppDomainExceptionHandler       Register-WpfExceptionHandler
                 |                                             |
                 +----------------------+----------------------+
                                        |
                                        v
                               Write-AppLog / Write-AppError
                                        |
                                        v
                        [System.Threading.Monitor] Lock
                                        |
                        +---------------+---------------+
                        |                               |
                        v                               v
             logs/YYYY-MM-DD_HH-mm.log       logs/errors_YYYY-MM-DD_HH-mm.log
             (Full operational trace)        (Critical errors & exceptions)
```

### Logging Capabilities:
* **Session File Isolation**: Each launch generates a dedicated log session timestamped `YYYY-MM-DD_HH-mm` inside the `logs/` directory.
* **Dual-Stream Storage**: Routine informational events, LDAP transaction timings, and UI transitions write to the session log. Warnings, errors, and fatal exceptions write simultaneously to both the session log and a dedicated `errors_YYYY-MM-DD_HH-mm.log` for immediate troubleshooting.
* **Deep Exception Unwrapping**: Captures CLR Exception Types, HRESULT hexadecimal error codes, script invocation line/column positions, full stack traces, and traverses up to 5 levels of `InnerException` chains.
* **Thread-Safe File Appending**: File access is synchronized via a .NET monitor object (`[System.Threading.Monitor]::Enter($script:LogLock)`), ensuring zero file locking collisions between concurrent background threads and the UI dispatcher.
* **Immediate Operational Access**: Administrators can press `Ctrl+Shift+L` or click the status bar icon to open the active error log directly in Notepad, or open the `logs/` directory in Windows Explorer.

---

## 🔄 Dual-Engine RSAT / ADSI / S.DS.P Fallback Architecture

To allow seamless deployment on endpoints where Windows RSAT cannot be installed (such as restricted jumpboxes, locked-down non-admin workstations, or specialized thin clients), Active Directory Management Studio incorporates a **Dual-Engine Directory Bridge**:

```mermaid
flowchart TD
    Operation["Directory Operation Requested<br/>(e.g. Query Users, Reset Password, Audit)"]
    CheckRSAT{"Is ActiveDirectory<br/>PowerShell Module<br/>Available?"}
    
    Operation --> CheckRSAT
    
    CheckRSAT -->|Yes| RSATEngine["RSAT Engine Path<br/>Microsoft.ActiveDirectory.Management<br/>(ActiveDirectory Module Cmdlets)"]
    CheckRSAT -->|No| ADSIEngine["Native ADSI / S.DS.P Fallback Path<br/>System.DirectoryServices &amp; Protocols<br/>(Pure .NET COM &amp; LDAP v3 Calls)"]
    
    RSATEngine --> ADWS["Active Directory Web Services<br/>TCP Port 9389 / LDAP 389"]
    ADSIEngine --> DirectLDAP["Direct LDAP / LDAPS Engine<br/>TCP Port 389 / 636"]
    
    ADWS --> DomainController["Active Directory Domain Controller"]
    DirectLDAP --> DomainController
```

### Operational Differences:
* **RSAT Mode**: Utilizes high-level cmdlets (`Get-ADUser`, `Set-ADAccountPassword`, `Search-ADAccount`). Provides native object mapping and automatic server discovery.
* **ADSI / S.DS.P Mode**: Utilizes low-level `[System.DirectoryServices.DirectorySearcher]` and `[System.DirectoryServices.Protocols.LdapConnection]`. Performs RFC 4511 LDAP v3 operations directly over TCP sockets 389/636. Converts directory schema attributes manually without relying on external DLLs or Windows features.

---

## 🧵 The STA Threading Model

WPF requires the execution thread to run in **Single-Threaded Apartment (STA)** mode. Because PowerShell defaults to MTA (Multi-Threaded Apartment) mode in some environments, `main.ps1` includes an automatic self-healing launcher at entry:

```powershell
if ([System.Threading.Thread]::CurrentThread.GetApartmentState() -ne [System.Threading.ApartmentState]::STA) {
    Write-Host "Restarting Active Directory Studio in STA mode..." -ForegroundColor Cyan
    $powershellExe = (Get-Process -Id $PID).Path
    Start-Process -FilePath $powershellExe -ArgumentList "-STA -NoProfile -ExecutionPolicy Bypass -File `"$PSCommandPath`""
    exit
}
```

This ensures 100% crash-free WPF window rendering regardless of how the script was invoked (command line, task scheduler, or IDE).

---

## 🔗 Related Documentation
* [Security Audits & Executive Reports Guide](Security-Audits-and-Reports)
* [Configuration & Customization Guide](Configuration-and-Customization)
* [Installation and Prerequisites](Installation-and-Prerequisites)
* [Troubleshooting & FAQ](Troubleshooting-and-FAQ)
