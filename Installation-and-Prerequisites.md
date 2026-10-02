# Installation and Prerequisites

This guide walks you through setting up your environment, verifying prerequisites, and launching **Active Directory Management Studio**.

---

## 📋 System Requirements

* **Operating System**:
  * Windows Server 2016 / 2019 / 2022 / 2025, or
  * Windows 10 / Windows 11 (Pro, Enterprise, or Education joined to a domain or with RSAT installed)
* **PowerShell**:
  * Windows PowerShell 5.1 *(built into Windows)*, or
  * PowerShell 7.x (`pwsh`)
* **.NET Framework**:
  * .NET Framework 4.7.2 or higher (included natively in modern Windows)
* **Active Directory Module**:
  * Microsoft `ActiveDirectory` PowerShell module (part of RSAT)

---

## 🛠️ Step 1: Install the ActiveDirectory PowerShell Module

The application uses the official Microsoft `ActiveDirectory` module to communicate with domain controllers.

### On Windows 10 / 11
Run the following command in an **Elevated PowerShell** (Run as Administrator):

```powershell
Add-WindowsCapability -Online -Name "Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0"
```

### On Windows Server
Run the following command in an **Elevated PowerShell**:

```powershell
Install-WindowsFeature RSAT-AD-PowerShell
```

### Verify Installation
Check that the module is installed and available:

```powershell
Get-Module -ListAvailable ActiveDirectory
```

---

## 🔑 Step 2: Configure PowerShell Execution Policy

If your system restricts running local PowerShell scripts, set the execution policy to `RemoteSigned` or `Bypass`:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

## 🌐 Step 3: Administrative Privileges & Domain Connectivity

```mermaid
sequenceDiagram
    participant Admin as Workstation / Server
    participant App as AD Management Studio
    participant DC as Domain Controller (PDC)

    Admin->>App: Launch .\main.ps1
    App->>App: Auto-discover Domain & DC
    App->>DC: LDAP / ADWS (TCP 389 / 9389)
    DC-->>App: Return Domain Hierarchy & Stats
    App-->>Admin: Render Modern WPF Interface
```

* **Domain Connection**: Your computer must be connected to the domain network (or connected via a corporate VPN) to reach your Domain Controllers.
* **Permissions**:
  * **Read Access**: Standard domain users can view users, groups, and OUs.
  * **Write / Modification**: To create, edit, reset passwords, or delete objects, your user account must have appropriate delegated permissions (such as *Account Operators*, *Domain Admins*, or custom OU Delegation).

---

## 🚀 Step 4: Clone & Launch

1. **Clone the repository**:
   ```powershell
   git clone git@github.com:catmuf/ad-management-studio.git
   cd ad-management-studio
   ```

2. **Launch the Application**:
   ```powershell
   .\main.ps1
   ```

> [!TIP]
> **Creating a Desktop Shortcut**:
> You can create a desktop shortcut with the target:
> ```
> powershell.exe -STA -NoProfile -ExecutionPolicy Bypass -File "C:\Path\To\ad-management-studio\main.ps1"
> ```
> This allows Helpdesk technicians to launch the application directly from their desktop with a double-click!
