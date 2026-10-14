# Installation & Prerequisites Guide

This guide details system requirements, dual-engine directory access options, execution policy configuration, logging initialization, desktop shortcut creation, and headless automation scheduling for **Active Directory Management Studio**.

---

## 📋 Comprehensive System Requirements

| Component | Minimum Specification | Recommended Specification |
| :--- | :--- | :--- |
| **Operating System** | Windows 10 (1809+) or Windows Server 2016 | Windows 11 (22H2+) or Windows Server 2022 / 2025 |
| **PowerShell Engine** | Windows PowerShell 5.1 (Built into Windows) | PowerShell 7.4+ (`pwsh`) Core |
| **.NET Runtime** | .NET Framework 4.7.2+ | .NET Framework 4.8.1 or .NET 8 / 9 WPF Runtime |
| **Directory Module** | **Optional**: Native ADSI / S.DS.P fallback included | Microsoft RSAT (`ActiveDirectory` module) |
| **Network & Firewall** | TCP 389 (LDAP), TCP 88 (Kerberos), TCP 53 (DNS) | TCP 636 (LDAPS), TCP 3268 (GC), TCP 9389 (ADWS) |

---

## ⚡ Dual-Engine Directory Architecture: RSAT vs. ADSI Fallback

Active Directory Management Studio provides a **Dual-Engine Directory Bridge** (`ADService.psm1`), eliminating hard dependencies on external administrative tools.

```mermaid
flowchart TD
    Start["Launch Active Directory Studio"] --> Detect{"Is RSAT ActiveDirectory<br/>Module Installed?"}
    
    Detect -->|Installed| RSATMode["Primary Engine: RSAT ActiveDirectory<br/>- Microsoft.ActiveDirectory.Management<br/>- Communicates over ADWS (TCP 9389) and LDAP (TCP 389)"]
    Detect -->|Not Installed| ADSIMode["Fallback Engine: Native ADSI &amp; S.DS.P<br/>- System.DirectoryServices (ADSI COM)<br/>- System.DirectoryServices.Protocols (S.DS.P)<br/>- Communicates directly over LDAP (389) / LDAPS (636)"]
    
    RSATMode --> Ready["Studio Ready: Full 19 Workspaces Operational"]
    ADSIMode --> Ready
```

### Engine 1: Microsoft RSAT (`ActiveDirectory` Module)
When installed, the studio utilizes Microsoft's official directory cmdlets for deep PowerShell pipeline compatibility.

#### Installing RSAT on Windows 10 / 11 (Pro, Enterprise, Education):
Run in an **Elevated PowerShell** window (Run as Administrator):
```powershell
Add-WindowsCapability -Online -Name "Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0"
```

#### Installing RSAT on Windows Server 2016 / 2019 / 2022 / 2025:
Run in an **Elevated PowerShell** window:
```powershell
Install-WindowsFeature RSAT-AD-PowerShell
```

### Engine 2: Native ADSI & Pure S.DS.P Fallback
If the application runs on a restricted endpoint, secure jumpbox, or client workstation where RSAT cannot be installed:
* **Zero Software Installs**: Requires no administrative package installations or extra MSI installers.
* **Pure .NET Execution**: Leverages `System.DirectoryServices.Protocols` (S.DS.P) to perform RFC 4511 LDAP v3 operations directly over standard TCP sockets.
* **Complete Capability Coverage**: Directory browsing, user lifecycle, password resets, raw attribute editing, ACL inspections, and security audits remain 100% operational.

---

## 📝 Application Logging Infrastructure Setup

Active Directory Management Studio initializes structured application and error logging automatically via `Modules/LoggingService.psm1`.

```
[Application Startup]
         |
         v
Initialize-AppLogging
         |
         +---> Ensures 'logs/' directory exists at application root
         +---> Preserves '.gitkeep' for version control
         +---> Generates session timestamp: YYYY-MM-DD_HH-mm
         +---> Attaches Register-GlobalAppDomainExceptionHandler
         +---> Attaches Register-WpfExceptionHandler
         |
         v
[Active Diagnostic Streams]
  --> logs/YYYY-MM-DD_HH-mm.log        (Full operational trace & telemetry)
  --> logs/errors_YYYY-MM-DD_HH-mm.log (Dedicated error & exception stream)
```

### Logging Features:
* **Automatic Creation**: The application verifies and creates the `logs/` directory on launch. No manual directory creation is required.
* **Rotation by Session**: Log files are partitioned by launch timestamp (`YYYY-MM-DD_HH-mm.log`), preventing unconstrained file growth.
* **Instant In-App Viewer**: Press `Ctrl+Shift+L` in any window to open the active session error log immediately in Notepad, or click **Open Logs Folder** from the status bar menu.

---

## 🔑 Step-by-Step Installation & Setup

### 1. Download or Clone the Repository
Clone the repository using Git or extract the distribution archive to your desired administrative directory (e.g. `C:\Tools\ad-management-studio`):

```powershell
git clone https://github.com/catmuf/ad-management-studio.git "C:\Tools\ad-management-studio"
cd "C:\Tools\ad-management-studio"
```

### 2. Configure PowerShell Execution Policy
PowerShell execution policies prevent unauthorized script execution. Set the policy to `RemoteSigned` or `Bypass` for the local user or process:

```powershell
# Set for current user account
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Or execute for the active process only
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
```

### 3. Launch Active Directory Management Studio
Launch the central launcher:

```powershell
.\main.ps1
```

The startup routine inspects the host thread. If the process was started in MTA mode, it automatically elevates into an STA runspace, initializes logging, reads `config.json`, discovers your Domain Controller, and opens the main window.

---

## 🖥️ Desktop Shortcut & Command-Line Arguments

To deploy Active Directory Management Studio across IT Helpdesk workstations, create a dedicated Windows desktop shortcut.

```mermaid
flowchart LR
    Shortcut["Desktop Shortcut Icon<br/>(Double-Click Launch)"] --> Exec["powershell.exe<br/>-STA -NoProfile -ExecutionPolicy Bypass"]
    Exec --> Script["main.ps1"]
    Script --> UI["Active Directory Management Studio UI"]
```

### Shortcut Configuration Target:
Right-click on the desktop, select **New > Shortcut**, and paste the following target:

```text
powershell.exe -STA -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File "C:\Tools\ad-management-studio\main.ps1"
```

### Recommended Shortcut Settings:
* **Start in**: `C:\Tools\ad-management-studio`
* **Run**: Normal window
* **Icon**: Point to `%SystemRoot%\System32\shell32.dll` (Select the Active Directory directory tree icon)

### Supported Command-Line Arguments for `main.ps1`:
* `-ConfigPath <String>`: Path to an alternative `config.json` configuration file.
* `-Profile <String>`: Auto-connects to a specific profile defined in `config.json`.
* `-DetachedPanel <String>`: Launches directly into a detached workspace panel (e.g. `Users`, `Groups`, `Computers`, `SecurityAcl`).

---

## ⚙️ Headless CLI Automation & Scheduled Tasks

For unattended directory exports, backup LDIF scripts, and scheduled security compliance audits, use `tools/ad-studio-cli.ps1`.

### Prerequisites for Headless CLI:
* **Service Account**: A domain account with read rights across the target domain (or delegated rights for modification scripts).
* **Network Connectivity**: Direct IP routing to Domain Controllers on TCP 389 (LDAP) or TCP 636 (LDAPS).

### Configuring an Automated Scheduled Task:

```powershell
# Define scheduled action executing weekly security audit
$cliScript = "C:\Tools\ad-management-studio\tools\ad-studio-cli.ps1"
$reportOut = "C:\AuditReports\Weekly_AD_Report.html"

$taskAction = New-ScheduledTaskAction -Execute "powershell.exe" `
    -Argument "-NoProfile -ExecutionPolicy Bypass -File `"$cliScript`" -Audit -Category All -OutReport `"$reportOut`""

# Run every Monday at 05:00 AM
$taskTrigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At 05:00AM

# Run with SYSTEM or designated gMSA credentials
$taskPrincipal = New-ScheduledTaskPrincipal -UserId "SYSTEM" -LogonType ServiceAccount -RunLevel Highest

Register-ScheduledTask -TaskName "ActiveDirectory-WeeklyAudit" `
    -Action $taskAction `
    -Trigger $taskTrigger `
    -Principal $taskPrincipal `
    -Description "Automated weekly Active Directory security posture and hygiene compliance scan."
```

---

## 🔗 Related Documentation
* [Architecture & Technical Design](Architecture-and-Design)
* [Security Audits & Executive Reports Guide](Security-Audits-and-Reports)
* [Configuration & Customization Guide](Configuration-and-Customization)
* [Troubleshooting & FAQ](Troubleshooting-and-FAQ)
