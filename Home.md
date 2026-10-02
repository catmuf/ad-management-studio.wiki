# Welcome to the Active Directory Management Studio Wiki
### Enterprise Windows Server Administration & Softerra LDAP Suite

**Active Directory Management Studio** is an open-source, high-performance administration suite built with **PowerShell** and **WPF (Windows Presentation Foundation) / XAML**. It provides Systems Administrators, Security Engineers, and Directory Operators with an intuitive, modern graphical interface uniting standard Active Directory operations with the full diagnostic feature set of **Softerra LDAP Administrator 2026**.

---

## 🌟 Architecture & Capabilities Overview

```mermaid
graph TD
    User["SysAdmin / Security Operator"] --> Studio["⚡ Active Directory Management Studio<br/>(WPF / XAML Modern Interface)"]
    
    subgraph Operations ["Directory Operations Tier"]
        Studio --> Dash["📊 Dashboard &amp; Health Telemetry"]
        Studio --> Users["👥 Users Lifecycle &amp; Passwords"]
        Studio --> Groups["🛡️ Groups &amp; Membership Manager"]
        Studio --> OUs["📁 Hierarchical OU Explorer"]
        Studio --> Comps["💻 Computers &amp; Server Fleet"]
    end

    subgraph Softerra ["🔬 Softerra LDAP Tool Suite"]
        Studio --> Search["🔍 Visual LDAP Filter Builder"]
        Studio --> SQL["💻 LDAP-SQL Console Engine"]
        Studio --> Attr["🏷️ Raw Attribute &amp; UAC Decoder"]
        Studio --> Diff["⚖️ Object Compare &amp; Diff"]
        Studio --> LDIF["📜 RFC 2849 LDIF Studio"]
    end

    subgraph Analytics ["🛡️ Security &amp; Infrastructure"]
        Studio --> Audits["📊 Security Audits &amp; HTML Reports"]
        Studio --> Schema["📚 AD Schema Partition Browser"]
        Studio --> Bulk["⚡ Bulk Operations Engine"]
        Studio --> Conn["🌐 Connection Profiles &amp; Diag"]
    end

    subgraph Core ["Dual-Engine Service Layer"]
        Operations --> Engine["Modules/ADService.psm1<br/>RSAT ActiveDirectory + ADSI / S.DS.P"]
        Softerra --> Engine
        Analytics --> Engine
        Studio --> Val["Modules/ValidationService.psm1"]
        Studio --> Exp["Modules/ExportService.psm1"]
        Studio --> Cfg["Modules/ConfigService.psm1"]
    end

    subgraph Infrastructure ["Windows Server Environment"]
        Engine --> DC["Domain Controller (PDC Emulator)"]
        DC --> LDAP["Active Directory Directory Services (AD DS)<br/>Ports 389, 636, 3268"]
    end
```

---

## 🚀 Workspaces & Features

### 🛠️ Directory Operations
- **[👥 User Management Guide](User-Management-Guide)**: Provisioning, editing, password resets with cryptographic generator, account unlock, and OU mover.
- **[🛡️ Group Management Guide](Group-Management-Guide)**: Global, Universal, and Domain Local security/distribution groups with real-time membership manager.
- **[📁 Organizational Units (OUs) Guide](Organizational-Units-Guide)**: Interactive tree hierarchy, child object explorer, and accidental deletion safeguards.
- **[💻 Computers Inventory Guide](Computers-and-Connections-Guide#computers-inventory)**: Domain workstation and server fleet inspection with OS version tracking.

### 🔬 Softerra LDAP Feature Suite
- **[🌟 Softerra Suite Overview](Softerra-LDAP-Suite-Overview)**: Architecture and capabilities comparison.
- **[🔍 LDAP Filter & SQL Guide](LDAP-Filter-and-SQL-Guide)**: Visual RFC 4515 filter builder, administrative presets, and ANSI-SQL querying over directory data.
- **[🏷️ Raw Attributes & UAC Decoder](Raw-Attribute-and-UAC-Guide)**: Inspection of operational attributes, multi-valued arrays, and interactive UAC bitmask flag decoding.
- **[⚖️ Object Compare & LDIF Studio](LDIF-Studio-and-Compare)**: Attribute-by-attribute reconciliation and RFC 2849 batch script execution with dry-run safety.
- **[📜 Schema Browser & Bulk Ops](Schema-Browser-and-Bulk-Operations)**: Directory schema catalog and batch attribute updates.

### 🛡️ Auditing & Security
- **[📊 Security Audits & Reports](Security-Audits-and-Reports)**: 8 automated vulnerability scans (Inactive Accounts, Passwords Never Expire, AdminSDHolder Privileged Accounts, SPNs, Empty Groups) and executive HTML reports.
- **[🌐 Connections & Diagnostics](Computers-and-Connections-Guide#connection-profiles--live-diagnostics)**: Multi-domain profiles, custom ports (389, 636 LDAPS, 3268 GC), and socket latency diagnostics.

---

## 📖 SysAdmin Handbook

For a comprehensive operator manual covering advanced LDAP filter recipes, SQL syntax, LDIF examples, and troubleshooting, consult the [**SysAdmin Handbook (HANDBOOK.md)**](https://github.com/catmuf/ad-management-studio/blob/main/HANDBOOK.md) in the main repository.

---

## ⚙️ Quick Start

```powershell
# Clone the repository
git clone git@github.com:catmuf/ad-management-studio.git
cd ad-management-studio

# Launch Active Directory Management Studio in STA mode
.\main.ps1
```
