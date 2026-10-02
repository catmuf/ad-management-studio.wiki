# Welcome to the Active Directory Management Studio Wiki

**Active Directory Management Studio** is an open-source, high-performance administration suite built with **PowerShell** and **WPF (Windows Presentation Foundation) / XAML**. It provides system administrators and IT engineers with an intuitive, modern graphical interface to manage Microsoft Active Directory environments.

Whether you are managing users across multiple departments, configuring security groups, or structuring organizational units (OUs), AD Management Studio eliminates the friction of legacy RSAT snap-ins and command-line scripts.

---

## 🌟 At a Glance

```mermaid
graph TD
    User["IT Administrator / Helpdesk"] --> Studio["Active Directory Management Studio<br/>(WPF / XAML GUI)"]
    
    subgraph UI ["Modern Interface Layer"]
        Studio --> Dashboard["📊 Health Dashboard<br/>KPI Cards &amp; Quick Actions"]
        Studio --> UserMgmt["👥 User Management<br/>Search, CRUD, Passwords, OU Move"]
        Studio --> GroupMgmt["🛡️ Group Management<br/>Search, CRUD, Member Manager"]
        Studio --> OUMgmt["📁 OU Explorer<br/>Hierarchical Tree &amp; Object Browser"]
    end

    subgraph Core ["PowerShell Service Layer"]
        Dashboard --> ADService["Modules/ADService.psm1"]
        UserMgmt --> ADService
        GroupMgmt --> ADService
        OUMgmt --> ADService
        UserMgmt --> ValService["Modules/ValidationService.psm1"]
        Studio --> ExpService["Modules/ExportService.psm1"]
        Studio --> CfgService["Modules/ConfigService.psm1"]
    end

    subgraph AD ["Windows Server Infrastructure"]
        ADService --> DC["Domain Controller (PDC Emulator)<br/>corp.example.com"]
        DC --> LDAP["Active Directory Directory Services (AD DS)"]
    end
```

---

## 🚀 Key Modules & Capabilities

| Module | Purpose | Key Features |
| :--- | :--- | :--- |
| **[👥 User Management](User-Management-Guide)** | Complete user account lifecycle | Real-time search, status filters (Active/Disabled/Locked), password reset with generator, unlock, move OU, permanent delete, CSV export. |
| **[🛡️ Group Management](Group-Management-Guide)** | Security & Distribution groups | Filter by scope (Global, Universal, Domain Local), create/delete groups, interactive member manager (add/remove users). |
| **[📁 OU Explorer](Organizational-Units-Guide)** | Organizational Unit hierarchy | Interactive recursive `TreeView`, view all objects in selected OU, create child OUs, delete with accidental deletion safeguards. |
| **[📊 Health Dashboard](Home#dashboard--audit-metrics)** | Live directory metrics | Real-time counts of Total Users, Active, Disabled, Locked Out accounts, Groups, and OUs with 1-click drilldown filters. |
| **[⚙️ Configuration](Configuration-and-Customization)** | Customization & auto-discovery | Dynamic domain controller discovery, configurable username formats (`first.last`, `flast`), password length, and CSV delimiters. |

---

## 🖥️ Modern Application Layout

The interface is built following modern Windows 11 Fluent design principles:

```mermaid
graph TB
    subgraph AppWindow ["🖥️ Active Directory Management Studio"]
        direction TB

        subgraph HeaderBar ["Top Header &amp; Telemetry"]
            direction LR
            Logo["⚡ Active Directory Studio<br/><sub>Windows Server Suite</sub>"]
            Conn["🟢 Connected: corp.example.com | DC: dc01.corp.example.com"]
            Refresh["🔄 Refresh All"]
        end

        subgraph Body ["Application Workspace"]
            direction LR

            subgraph NavPane ["Navigation Sidebar"]
                direction TB
                Nav1["📊 Dashboard"]
                Nav2["👥 Users (Active)"]
                Nav3["🛡️ Groups"]
                Nav4["📁 Org. Units (OUs)"]
                Nav5["⚙️ Settings"]
            end

            subgraph MainPane ["Main Viewport (Users Tab)"]
                direction TB

                subgraph FilterSection ["Search &amp; Filter Toolbar"]
                    direction LR
                    SearchField["🔍 Search: Name, User, Email, Title..."]
                    StatusDropdown["Status: All / Active / Disabled / Locked"]
                    OUScopeDropdown["Scope: Entire Domain"]
                    RunSearchBtn["Search"]
                end

                subgraph ActionSection ["Action Ribbon"]
                    direction LR
                    ActNew["➕ New User"]
                    ActEdit["✏️ Edit"]
                    ActView["👁️ Details"]
                    ActPW["🔑 Reset PW"]
                    ActToggle["⚡ Toggle Status"]
                    ActMove["📂 Move OU"]
                    ActDel["🗑️ Delete"]
                    ActExp["📤 Export CSV"]
                end

                subgraph DataSection ["Directory Objects DataGrid"]
                    direction TB
                    Item1["🟢 Active &nbsp;|&nbsp; Carlos Perez &nbsp;|&nbsp; cperez &nbsp;|&nbsp; cperez@domain.com &nbsp;|&nbsp; IT Systems &nbsp;|&nbsp; OU=Admins"]
                    Item2["🟠 Locked &nbsp;|&nbsp; Ana Gomez &nbsp;|&nbsp; agomez &nbsp;|&nbsp; agomez@domain.com &nbsp;|&nbsp; HR Recruiting &nbsp;|&nbsp; OU=Staff"]
                    Item3["🔴 Disabled &nbsp;|&nbsp; John Smith &nbsp;|&nbsp; jsmith &nbsp;|&nbsp; jsmith@domain.com &nbsp;|&nbsp; Sales Dept &nbsp;|&nbsp; OU=Archived"]
                end
            end
        end

        subgraph FooterPane ["Status Bar"]
            direction LR
            StatMsg["Ready: Loaded 284 user accounts"]
            ScopeMsg["Selected: Entire Domain (corp.example.com)"]
        end
    end
```

### DataGrid Layout & Field Mapping

| Status | Display Name | Username (`SamAccountName`) | Email Address | Department | OU Location |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `🟢 Active` | **Carlos Perez** | `cperez` | `cperez@domain.com` | Information Technology | `Corporate / IT / Admins` |
| `🟠 Locked` | **Ana Gomez** | `agomez` | `agomez@domain.com` | Human Resources | `Corporate / HR / Staff` |
| `🔴 Disabled` | **John Smith** | `jsmith` | `jsmith@domain.com` | Sales & Marketing | `Archived / Inactive` |

---

## 📚 Documentation Quick Links

* **[Installation & Prerequisites](Installation-and-Prerequisites)**: Requirements, RSAT installation, execution policy setup, and running the application.
* **[User Management Guide](User-Management-Guide)**: Step-by-step walkthrough of creating, editing, and managing user accounts.
* **[Group Management Guide](Group-Management-Guide)**: Guide to creating security/distribution groups and managing membership.
* **[Organizational Units Guide](Organizational-Units-Guide)**: Guide to navigating, creating, and safely managing OUs.
* **[Architecture & Design](Architecture-and-Design)**: Deep dive into the technical implementation, STA threading model, and XAML parser.
* **[Configuration & Settings](Configuration-and-Customization)**: Reference for `config.json` options.
* **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)**: Solutions to common connection, permission, and execution errors.
