# Welcome to Active Directory Management Studio Wiki
### Enterprise Windows Server Administration, Softerra LDAP Suite & NetTools Parity

**Active Directory Management Studio v2.5 Enterprise Edition** is a modern, high-performance administration and diagnostic suite engineered with **PowerShell** and **WPF (Windows Presentation Foundation) / XAML**. It unites everyday Active Directory identity management with the deep low-level diagnostic power of **Softerra LDAP Administrator 2026**, **NetTools**, and **Apache Directory Studio** in a unified, multi-window enterprise interface.

---

## 🌟 Modern 11-Module & Dual-Engine Architecture

```mermaid
graph TD
    User["👨‍💻 SysAdmin / Security Operator / SecOps"] --> UI["⚡ Active Directory Management Studio<br/>(WPF / XAML Modern STA Presentation Shell)"]

    subgraph PresentationTier ["WPF Shell & Multi-Window Presentation Tier"]
        UI --> Tabs["📑 Multi-Tab Workspace<br/>(Drag-and-Drop Reordering, Multi-Instance)"]
        UI --> Detached["🪟 In-Process Detached Windows<br/>(DetachedPanelWindow &amp; DetachedGridDialog)"]
        UI --> Styling["🌓 Dark / Light Themes &amp; Accent Tones<br/>(WCAG 2.1 AA Contrast Harmonization)"]
        UI --> Omnibar["🔍 Global Quick Search Omnibar<br/>(Ctrl+K / Ctrl+E Cross-Directory Resolver)"]
        UI --> Dossier["📄 In-App HTML Dossier View<br/>(Print-Ready WebBrowser Reports)"]
    end

    subgraph OperationsTier ["1. Directory Operations"]
        Tabs --> Dash["📊 Dashboard"]
        Tabs --> Users["👥 Users &amp; Passwords"]
        Tabs --> Groups["🛡️ Groups &amp; Membership"]
        Tabs --> OUs["📁 Org. Units Hierarchy"]
        Tabs --> Comps["💻 Computers Inventory"]
        Tabs --> Recycle["♻️ AD Recycle Bin Reanimator"]
    end

    subgraph SofterraTier ["2. Softerra LDAP Suite"]
        Tabs --> Search["🔍 Directory Search &amp; Visual Filter"]
        Tabs --> SQL["⚡ LDAP-SQL Console"]
        Tabs --> Attr["📋 Raw Attribute &amp; UAC Editor"]
        Tabs --> Compare["⚖️ Object Compare &amp; Diff"]
        Tabs --> LDIF["📝 LDIF Studio &amp; Exporter"]
        Tabs --> Schema["🧬 Schema Browser &amp; OIDs"]
        Tabs --> Bulk["✏️ Bulk Modify Studio"]
        Tabs --> Basket["🧺 Selection Basket Cart"]
        Tabs --> ReqLog["📜 Real-Time LDAP Protocol Wire Log"]
    end

    subgraph NetToolsTier ["3. NetTools &amp; Advanced Diagnostics"]
        Tabs --> ACL["🔒 Security &amp; ACL Suite (DACL/SACL)"]
        Tabs --> Kerberos["🎟️ Kerberos Suite &amp; PAC Token Bloat"]
        Tabs --> Rep["🔄 Multi-DC Replication &amp; Sites"]
        Tabs --> Diag["🧰 Diagnostics Hub &amp; Lockout Tracer"]
        Tabs --> Net["📡 Network Diagnostics &amp; GPO Explorer"]
    end

    subgraph CliTier ["4. Headless Automation CLI"]
        CLI1["⚡ tools/ad-studio-cli.ps1<br/>(Export, Audit, SQL, LDIF)"]
        CLI2["📤 Export-ADToolCli.ps1<br/>(High-Throughput laimex Parity)"]
    end

    subgraph ServiceModules ["Dual-Engine Service Layer (11 Core Modules)"]
        ADService["ADService.psm1<br/>(Dual-Engine: RSAT + Native ADSI / S.DS.P)"]
        AclService["AclService.psm1"]
        KerberosService["KerberosService.psm1"]
        ReplicationService["ReplicationService.psm1"]
        DiagnosticService["DiagnosticService.psm1"]
        GpoService["GpoService.psm1"]
        NetworkService["NetworkService.psm1"]
        ValidationService["ValidationService.psm1"]
        ExportService["ExportService.psm1"]
        ConfigService["ConfigService.psm1"]
        LoggingService["LoggingService.psm1"]
    end

    OperationsTier --> ServiceModules
    SofterraTier --> ServiceModules
    NetToolsTier --> ServiceModules
    CliTier --> ServiceModules

    subgraph TargetInfra ["Active Directory Domain Services (AD DS)"]
        ServiceModules --> DC["Domain Controller (PDC Emulator / Global Catalog)"]
        DC --> LDAP["LDAP (Port 389) / LDAPS SSL (Port 636) / GC (Port 3268) / Kerberos (Port 88)"]
    end
```

---

## 🚀 24+ Operational Workspaces & Competitor Feature Parity

Active Directory Management Studio unites the complete feature footprint of Microsoft RSAT, Softerra LDAP Administrator 2026, NetTools, and Apache Directory Studio across 25 dedicated panels:

| Operational Workspace | Core Capabilities & Competitor Parity Benchmark |
| :--- | :--- |
| **📊 Dashboard** | Domain health telemetry, PDC locator, active directory partition metrics, and quick-pivot KPI cards. |
| **👥 Users Management** | Lifecycle provisioning, cryptographic password generation, account unlock, UAC flags, and OU migration. |
| **🛡️ Groups Management** | Security and distribution group manager with direct vs. recursive transitive group membership resolution (OID `1.2.840.113556.1.4.1941`). |
| **📁 Org. Units (OUs)** | Interactive hierarchical tree with instant filtering (`TxtFilterOUs`), clickable breadcrumbs, and accidental deletion safeguards. |
| **💻 Computers Fleet** | Domain workstation and server fleet inventory, OS build tracking, DNS host names, and network status probing. |
| **♻️ AD Recycle Bin** | Tombstone reanimation engine, deleted object discovery, and single-click identity restoration. |
| **🔍 Directory Search** | Visual LDAP filter builder (AND/OR/NOT blocks), plain-English filter translation, SCIM ↔ LDAP conversion, and RFC 4515 validation. |
| **⚡ LDAP-SQL Console** | ANSI-SQL query interface (`SELECT ... FROM ... WHERE ...`), string functions (`UPPER`, `LOWER`, `||`), and visual EXPLAIN execution plan viewer. |
| **📋 Raw Attribute Editor** | Operational attributes toggle (`createTimeStamp`, `canonicalName`), multi-valued array editor, photo/avatar editor, and X.509 certificate viewer. |
| **📄 HTML Dossier View** | In-app rich HTML report card renderer with technical/executive profiles, print-ready CSS formatting, and default browser preview. |
| **⚖️ Object Compare** | Attribute-by-attribute side-by-side object difference engine, reconciliation indicators, and delta script export. |
| **📝 LDIF Studio** | RFC 2849 LDIF script editor, syntax linter, dry-run safety simulation (`-DryRun`), and live directory commit. |
| **📑 Audit & Reports** | 8 automated security posture audits (Inactive Accounts, Passwords Never Expire, AdminCount=1, SPNs, Empty Groups) and executive HTML reports. |
| **🧬 Schema Browser** | Interactive catalog of Active Directory object classes and attributes, inheritance tree traversal, and reverse attribute usage indexer. |
| **✏️ Bulk Modify Studio** | Mass batch updates, dynamic attribute pattern placeholder engine (`%[transform:]attr[:length]%`), and OU relocation. |
| **🧺 Selection Basket** | Cross-OU object staging cart with persistent session storage (`config.json`), batch status toggling, and SCIM BulkRequest export. |
| **📜 LDAP Request Log** | Real-time protocol wire transaction logger capturing timestamps, operations, base DNs, LDAP filters, server endpoints, and latencies. |
| **🔒 Security & ACL Suite** | DACL/SACL inspection, effective permissions matrix, SDProp instantaneous PDC trigger, and domain-wide trustee rights scanner. |
| **🎟️ Kerberos & Auth** | LSA ticket cache inspector (`klist`), SPN ticket request tester, and PAC MaxTokenSize calculation ($1200 + 40d + 8s$). |
| **🔄 AD Replication** | Concurrent multi-DC non-replicated `lastLogon` reconciliation, active canary replication latency test, and attribute metadata inspection (`msDS-ReplAttributeMetaData`). |
| **🧰 Diagnostics Hub** | Circular nested group loop detector, bad password lockout source investigator (Event ID 4740), timestamp converter, and error code decoder. |
| **📡 Network & Shares** | Domain Controller DNS SRV auto-discovery, port latency benchmarks, UNC share validator, and GPO SYSVOL consistency checker. |
| **🖥️ Server Monitor** | RootDSE metadata, active directory partitions, domain functional levels, and operational DC telemetry. |
| **🌐 Connections** | Multi-profile connection manager, read-only mode protection, custom ports (389, 636 LDAPS, 3268 GC), and live socket diagnostics. |
| **⚙️ Settings** | Centralized application preferences, password policies, naming conventions, export delimiters, and logging shortcuts. |

---

## 🛠️ Complete Documentation Index

### 🚀 Getting Started
- **[🏠 Home](Home)**: Project executive overview, modern 11-module architecture, and feature index.
- **[📋 Installation & Prerequisites](Installation-and-Prerequisites)**: System requirements, PowerShell runspaces, network port prerequisites, and STA launch configurations.
- **[⚙️ Configuration Guide](Configuration-and-Customization)**: Customizing `config.json`, multi-domain connection profiles, password policies, and external tool definitions.
- **[🖥️ Workspace & Navigation Guide](Workspace-and-Navigation-Guide)**: Multi-tabs, detached floating windows (`DetachedPanelWindow.xaml`, `DetachedGridDialog.xaml`), themes (`Ctrl+T`), column chooser, HTML dossier, and shortcuts.

### 👥 Directory Operations
- **[👤 User Management](User-Management-Guide)**: Provisioning, password resets, account unlock, UAC flag decoding, and OU migration.
- **[🛡️ Group Management](Group-Management-Guide)**: Security and distribution groups, scope rules, and recursive transitive membership resolution (OID `1.2.840.113556.1.4.1941`).
- **[📁 Organizational Units (OUs)](Organizational-Units-Guide)**: Directory hierarchy navigation, real-time tree filtering, breadcrumbs, and accidental deletion safeguards.
- **[💻 Computers & Connections](Computers-and-Connections-Guide)**: Domain workstation and server inventory, multi-DC profiles, and socket latency diagnostics.

### 🔬 Softerra LDAP Suite
- **[🔬 Softerra Suite Overview](Softerra-LDAP-Suite-Overview)**: Architecture and competitor benchmark analysis against Softerra LDAP Administrator 2026.
- **[🔍 LDAP Filter & SQL Guide](LDAP-Filter-and-SQL-Guide)**: Visual RFC 4515 filter builder, plain-English translator, administrative presets, and ANSI-SQL engine.
- **[🏷️ Raw Attributes & UAC Decoder](Raw-Attribute-and-UAC-Guide)**: Low-level attribute inspection, operational constructed attributes, and interactive UAC bitmask flag decoding.
- **[⚖️ Object Compare & LDIF Studio](LDIF-Studio-and-Compare)**: Attribute-by-attribute reconciliation and RFC 2849 batch script execution with dry-run safety.
- **[📚 Schema Browser & Bulk Ops](Schema-Browser-and-Bulk-Operations)**: Directory schema catalog, class inheritance trees, reverse attribute usage, and batch update patterns.

### 🛡️ NetTools & Advanced Diagnostics
- **[🩺 Diagnostics & NetTools Guide](Diagnostics-and-NetTools-Guide)**: Circular group detection, account lockout investigator (Event ID 4740), timestamp converters, and Incident Scratchpad (`Ctrl+R`).
- **[🔑 Access Control & ACL Suite](Access-Control-and-ACL-Guide)**: DACL/SACL inspection, effective permissions matrix, SDProp instant PDC trigger, and AdminSDHolder orphan remediation.
- **[🎟️ Kerberos & Token Bloat](Kerberos-and-Token-Bloat-Guide)**: LSA ticket cache inspector, SPN request tester, and PAC MaxTokenSize calculation ($1200 + 40d + 8s$).
- **[🌐 Multi-DC Replication & Topology](Replication-and-Topology-Guide)**: Concurrent multi-DC non-replicated last logon, active canary latency testing, GPO SYSVOL checks, and replication metadata.

### 📊 Auditing & Security
- **[📊 Security Audits & Reports](Security-Audits-and-Reports)**: 8 automated domain security posture audits with high-contrast, executive HTML reports.

### 🛠️ Architecture & Automation
- **[⚡ Headless CLI Automation](Headless-CLI-Automation)**: Unattended directory exports, scheduled hygiene audits, headless LDAP-SQL, and Task Scheduler automation via `tools/ad-studio-cli.ps1` and `Export-ADToolCli.ps1`.
- **[🏛️ Architecture & Technical Design](Architecture-and-Design)**: Single Thread Apartment (STA) WPF presentation, dual-engine fallback, and .NET memory architecture.
- **[❓ Troubleshooting & FAQ](Troubleshooting-and-FAQ)**: Resolution matrix for Win32/LDAP error codes, RPC unavailability, and network troubleshooting.

---

## ⚡ Quick-Start Guide

### Launching the Graphical Workspace (GUI)
```powershell
# Clone the repository
git clone git@github.com:catmuf/ad-management-studio.git
cd ad-management-studio

# Set execution policy for the current process
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

# Launch Active Directory Management Studio in STA mode
.\main.ps1
```

### Running Headless CLI Commands
```powershell
# 1. Run a comprehensive security audit and export an executive HTML report
.\tools\ad-studio-cli.ps1 -Audit -Category All -OutReport "C:\Reports\Security_Audit.html"

# 2. Export active user accounts to CSV with specific attributes
.\tools\ad-studio-cli.ps1 -Export `
    -Filter "(&(objectCategory=person)(objectClass=user)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))" `
    -Properties sAMAccountName,displayName,mail,department `
    -Format CSV `
    -OutFile "C:\Exports\active_users.csv"

# 3. Execute an LDAP-SQL query from the command line
.\tools\ad-studio-cli.ps1 -QuerySQL `
    -Query "SELECT sAMAccountName, mail FROM 'DC=corp,DC=example,DC=com' WHERE objectClass = 'user' AND mail IS NOT NULL"

# 4. Perform a safe dry-run validation of an LDIF change script
.\tools\ad-studio-cli.ps1 -ImportLDIF -InFile "C:\Scripts\changes.ldif" -DryRun
```

---

## 📄 License & Attribution

- **Project**: Active Directory Management Studio
- **Release**: v2.5 Enterprise Edition (October 2026)
- **Author**: Catmuf (`catmuf@gmail.com`)
- **Repository**: [github.com/catmuf/ad-management-studio](https://github.com/catmuf/ad-management-studio)
- **Documentation**: [github.com/catmuf/ad-management-studio/wiki](https://github.com/catmuf/ad-management-studio/wiki)
- **License**: [MIT License](https://opensource.org/licenses/MIT) - Free and open source for enterprise, commercial, and personal administration.
