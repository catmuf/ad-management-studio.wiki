# Architecture & Technical Design

This document details the internal design, threading model, and software architecture of **Active Directory Management Studio**.

---

## 🏛️ High-Level System Architecture

Active Directory Management Studio adopts a **three-tier decoupled architecture**:

```mermaid
graph TD
    subgraph Presentation ["Presentation Layer (WPF / XAML)"]
        UI_Main["MainWindow.xaml"]
        UI_User["UserDialog.xaml / UserDetailDialog.xaml"]
        UI_Pass["PasswordDialog.xaml"]
        UI_Grp["GroupDialog.xaml / MemberDialog.xaml"]
        UI_OU["OUDialog.xaml / MoveDialog.xaml"]
    end

    subgraph Controller ["Controller / Event Orchestration Layer"]
        MainScript["main.ps1<br/>STA Thread Launcher &amp; Event Handlers"]
    end

    subgraph Business ["Service / Business Logic Layer (PowerShell Modules)"]
        ADService["ADService.psm1<br/>Active Directory Operations"]
        ValService["ValidationService.psm1<br/>Sanitization, Password Rules, Collisions"]
        CfgService["ConfigService.psm1<br/>JSON Configuration &amp; Discovery"]
        ExpService["ExportService.psm1<br/>UTF-8 CSV &amp; Excel Exporter"]
    end

    subgraph Infrastructure ["Enterprise Infrastructure Layer"]
        RSAT["ActiveDirectory Module (RSAT)"]
        ADDS["Domain Controllers / Active Directory DS (LDAP / ADWS)"]
    end

    Presentation <--> MainScript
    MainScript --> Business
    ADService --> RSAT
    RSAT --> ADDS
```

---

## 🧵 The STA Threading Model

WPF requires the execution thread to run in **Single-Threaded Apartment (STA)** mode. 

Because PowerShell can occasionally be spawned in MTA (Multi-Threaded Apartment) mode depending on host configuration, `main.ps1` includes an automatic self-healing launcher at entry:

```powershell
if ([System.Threading.Thread]::CurrentThread.GetApartmentState() -ne [System.Threading.ApartmentState]::STA) {
    Write-Host "Restarting Active Directory Studio in STA mode..." -ForegroundColor Cyan
    $powershellExe = (Get-Process -Id $PID).Path
    Start-Process -FilePath $powershellExe -ArgumentList "-STA -NoProfile -ExecutionPolicy Bypass -File `"$PSCommandPath`""
    exit
}
```

This guarantees 100% crash-free WPF window rendering regardless of how the script was invoked (command line, task scheduler, or IDE).

---

## 🎨 XAML Parsing & Control Binding

Unlike legacy PowerShell GUIs that create controls line-by-line in imperative code (`$btn = New-Object System.Windows.Forms.Button...`), AD Management Studio separates layout and behavior:

1. **Declarative Layout**: Defined cleanly in standard WPF `.xaml` files in `Views/`.
2. **Parser**: Loaded dynamically via `[System.Windows.Markup.XamlReader]::Load()`.
3. **Element Resolution**: Controls are indexed by their `Name` attribute via `XmlReader` into a fast hashtable (`$controls`).
4. **Event Binding**: Event handlers (`Add_Click`, `Add_SelectionChanged`, `Add_KeyDown`) are wired directly to the resolved controls.

```mermaid
sequenceDiagram
    participant S as main.ps1
    participant XR as XamlReader
    participant W as WPF Window Object
    participant C as Controls Hashtable

    S->>XR: Parse Views/MainWindow.xaml
    XR-->>W: Return instantiated Window
    S->>W: Scan XML Names
    W-->>C: Store control references in $controls['BtnUserNew']
    S->>W: Wire Add_Click({ ... })
    S->>W: ShowDialog()
```

---

## 📦 Service Modules Breakdown

### 1. `ADService.psm1`
The core data engine for Active Directory operations:
* Encapsulates all interactions with the `ActiveDirectory` cmdlets (`Get-ADUser`, `New-ADUser`, `Set-ADUser`, `Get-ADGroup`, etc.).
* Standardizes object mapping: transforms raw Active Directory directory entries into UI-ready custom objects containing computed fields (`StatusBadge`, `StatusColor`, `OUPath`, formatted date strings).
* Provides recursive tree builder (`Get-ADOUTree`) for hierarchy visualization.

### 2. `ValidationService.psm1`
Handles security validation and input sanitization:
* **Diacritic Sanitizer (`Remove-Diacritics`)**: Converts accented and localized characters (e.g. `é -> e`, `ñ -> n`, `ç -> c`) to prevent Active Directory `SamAccountName` validation failures.
* **Password Generator (`New-SecurePassword`)**: Uses `.NET` cryptographic random number generation (`System.Security.Cryptography.RandomNumberGenerator`) to create compliant passwords with guaranteed distribution of uppercase, lowercase, numbers, and symbols.
* **Complexity Checker (`Test-PasswordComplexity`)**: Validates candidate passwords against active directory complexity rules.
* **Username Generator (`Get-SuggestedUsername`)**: Formats names according to enterprise conventions (`first.last`, `flast`, `firstl`, `lastf`).

### 3. `ConfigService.psm1`
Handles application persistence and directory discovery:
* Reads and writes `config.json`.
* Executes domain discovery (`Get-ADEnvironmentContext`), extracting default naming contexts, forest root, NetBIOS name, and replica domain controllers.

### 4. `ExportService.psm1`
* Exports collections of directory objects to CSV or TSV.
* Guarantees UTF-8 encoding with BOM so international characters render seamlessly when opened in Microsoft Excel.
