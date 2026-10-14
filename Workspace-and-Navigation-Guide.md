# Workspace & Navigation Guide
### Enterprise Multi-Window Shell, Tabbed Workspace & Ergonomics

**Active Directory Management Studio v2.5** delivers a high-performance administration shell engineered for multi-monitor workstations, high-density directory environments, and complex multi-domain administration. By fusing modern **WPF/XAML** presentation technologies with low-latency Windows presentation runspaces, the studio eliminates the modal bottlenecks of traditional directory administration tools.

---

## 🌟 Workspace Architecture Overview

```mermaid
graph TD
    MainWin["🖥️ MainWindow.xaml<br/>(Central WPF Shell)"]

    subgraph NavControls ["Navigation & Control Ribbon"]
        Omnibar["🔍 Global Quick Search Omnibar<br/>(Ctrl+K / Ctrl+E)"]
        Bookmarks["⭐ Bookmarks / Favorites<br/>(Ctrl+D)"]
        Theme["🌓 Theme & Accent Tone<br/>(Ctrl+T)"]
        ModeToggle["🪟 Single vs. Multi-Tab Toggle<br/>(Ctrl+Shift+M)"]
        ExtTools["🚀 External Tools Manager<br/>(config.json tokens)"]
        LogShortcut["📜 Logs & Diagnostics<br/>(Ctrl+Shift+L / Ctrl+Shift+O)"]
    end

    subgraph TabEngine ["Workspace Tab Management Engine"]
        TabStrip["📑 Tab Strip (Drag-and-Drop Reordering)"]
        TabInstances["🗂️ Multi-Instance Clones (e.g. Search #1 vs. #2)"]
        TabSession["💾 Persistent Tabs (config.json OpenTabs)"]
    end

    subgraph DetachedEngine ["In-Process Multi-Window Engine"]
        DetachedWin["🪟 DetachedPanelWindow.xaml<br/>(Full Operational Panel)"]
        DetachedGrid["📊 DetachedGridDialog.xaml<br/>(Floating Filterable Grid)"]
        DockBack["🔄 Crash-Free Dock-Back Bridge"]
    end

    subgraph DataGridTier ["DataGrids & Presentation Tier"]
        ColChooser["📐 Column Chooser Dialog<br/>(ColumnChooserDialog.xaml)"]
        UseWith["🎯 Universal 'Use With...' Context Menu"]
        HtmlDossier["📄 In-App HTML Dossier View<br/>(Print-Ready WebBrowser)"]
    end

    MainWin --> NavControls
    MainWin --> TabEngine
    TabEngine --> DetachedEngine
    MainWin --> DataGridTier
    DetachedEngine --> DockBack
    DockBack --> MainWin
```

---

## 1. Multi-Tabbed Workspace & Layout Modes

Active Directory Management Studio provides two primary layout modes tailored to administrator preferences and screen configurations:

```
+-------------------------------------------------------------------------------------------------------+
| ⚡ Active Directory Management Studio   [🔍 Quick search... Ctrl+K]  [⭐ Bookmarks v]  [🌓] [🪟 Layout]    |
+-------------------------------------------------------------------------------------------------------+
|  📊 Dashboard  |  👥 Users  |  👥 Users [Instance 2]  |  🔍 Directory Search  |  🔒 Security & ACL  | + |
+-------------------------------------------------------------------------------------------------------+
|                                                                                                       |
|   ACTIVE OPERATIONAL PANEL VIEWPORT                                                                   |
|   (e.g., Side-by-side search comparisons, detached grids, or live directory rosters)                  |
|                                                                                                       |
+-------------------------------------------------------------------------------------------------------+
| Status: Connected to DC01.corp.example.com (389 LDAP) | Latency: 1ms | Mode: Multi-Tab Workspace       |
+-------------------------------------------------------------------------------------------------------+
```

### 1.1. Single-Window vs. Multi-Tabbed Layout Toggle (`Ctrl+Shift+M`)
Administrators can switch instantly between layout paradigms using the keyboard shortcut `Ctrl+Shift+M` or the **Workspace Layout** button in the top navigation ribbon:
- **Multi-Tabbed Workspace Mode (`Tabs`)**: Opens each operational panel (Users, Groups, Security & ACL, Replication Suite, etc.) in a dedicated, addressable tab. Supports simultaneous workflows across unrelated containers.
- **Single Viewport Mode (`Single`)**: Emulates traditional classic MMC snap-in behavior where clicking any sidebar item replaces the central viewport content in place, keeping memory overhead minimal.

### 1.2. In-Window Multi-Tabs with Drag-and-Drop Reordering
The tab header strip supports smooth mouse-driven drag-and-drop reordering:
1. **Reorder Tabs**: Click and hold any tab header, drag it horizontally across the tab bar, and release to reorder.
2. **Close Tabs**: Click the **✖** icon on any tab header or press `Ctrl+W` to close the active tab.
3. **Tab Cycling**: Press `Ctrl+Tab` to cycle forward through open tabs, or `Ctrl+Shift+Tab` to cycle backward.
4. **Session Persistence**: When `RestoreTabsOnStartup` is enabled in `config.json`, the studio automatically restores all open tabs, their instances, and active tab positions upon subsequent launches.

### 1.3. Multi-Instance Tabs Under the Same Section
Certain directory tasks require simultaneous comparison of identical tools—such as comparing the results of two complex LDAP queries, cross-referencing user properties in different OUs, or monitoring two domain controllers side by side.
- Press `Ctrl+Shift+N` while focused on an active tab, or right-click the tab header and select **Open New Instance**.
- The studio creates an isolated secondary panel instance (`New-PanelInstance` / `Wire-SecondaryPanelInstance`), preserving distinct search inputs, filtering criteria, and grid datasets independently from the primary panel.

---

## 2. Detached Multi-Window Layout & In-Process Architecture

For multi-monitor workstations and security operation centers, the studio features an enterprise multi-window detachment system that decouples panels and data grids into floating windows without inter-process communication overhead.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as SysAdmin / Operator
    participant Main as MainWindow Viewport
    participant Detach as DetachedPanelWindow
    participant State as Application State ($state)

    Admin->>Main: Click "Detach Panel" or Press Ctrl+Shift+D
    Main->>State: Evaluate Panel Status & IsSecondary Flag
    alt Primary Panel Instance
        Main->>Main: Unmount Panel from ViewportContainer
        Main->>Detach: Mount Panel into DetachedContentHost
    else Secondary Panel Instance
        Main->>Detach: Construct Isolated Secondary Panel Instance
    end
    Detach->>Detach: Inherit Active Themes, Brushes & Dispatcher
    Detach-->>Admin: Render Floating Window on Secondary Monitor
    
    Note over Admin,Detach: Administrator performs queries & directory updates
    
    Admin->>Detach: Click "Dock back to Main Window" or Close Window
    Detach->>State: Save Panel Session State
    Detach->>Detach: Unmount from DetachedContentHost
    Detach->>Main: Re-mount into ViewportContainer
    Main->>Main: Restore Visibility & Select Tab
    Detach-->>Admin: Window Closes Cleanly with Zero Memory Leaks
```

### 2.1. In-Process Zero-Latency Detached Windows (`DetachedPanelWindow.xaml`)
Traditional multi-process architectures introduce cross-process serialization latency, authentication token sync issues, and elevated memory footprints. Active Directory Management Studio utilizes **in-process visual tree mounting**:
- The target operational panel is seamlessly unmounted from the central `ViewportContainer` and grafted into the `DetachedContentHost` of `DetachedPanelWindow.xaml`.
- Both windows share the identical Single Thread Apartment (STA) dispatcher, Active Directory directory connection cache, authentication context, and logging engine.
- Floating windows can be dragged across physical monitors, maximized, resized, and snapped using Windows Aero Snap (`Win + Arrow Keys`).

### 2.2. Crash-Free Docking & State Preservation
Closing a detached window or clicking **Dock back to Main Window** triggers the fail-safe docking handler:
1. The secondary window safely unhooks its visual tree without disposing of underlying controls.
2. The operational state (e.g. form fields, search filter strings, selection indices) is serialized into `$state`.
3. The panel re-attaches to `MainWindow.xaml` and immediately resumes its place in the docked tab strip.
4. Comprehensive global exception handlers (`Register-WpfExceptionHandler`) intercept potential cross-dispatcher race conditions, guaranteeing 100% crash-free docking.

### 2.3. Detached Analysis Grids (`DetachedGridDialog.xaml`)
In addition to full panel detachment, administrators can pop out any data grid into an independent floating analysis window:
- Right-click any row in the **Users**, **Groups**, **Computers**, or **Directory Search** tables and choose **Copy Grid to Detached Window**.
- `DetachedGridDialog.xaml` displays a dedicated cloned dataset featuring:
  - **Live Search Filtering**: Instant client-side text filtering box (`TxtDetachedFilter`) with real-time row counting.
  - **Export to CSV**: Export the filtered detached grid to formatted CSV.
  - **Export to HTML**: Generate a self-contained, high-contrast HTML report.

---

## 3. Themes, Visual Styling & Contrast Harmonization

The studio provides an enterprise styling engine compliant with **WCAG 2.1 AA** contrast standards, preventing visual fatigue during extended operations.

```
+-------------------------------------------------------------------------------+
| THEME & ACCENT TONE CONFIGURATION                                             |
|                                                                               |
| [🌓 Toggle Dark/Light Mode (Ctrl+T)]                                         |
|                                                                               |
| Accent Palette:                                                               |
|  [● Blue (#2563EB)]    [● Emerald (#059669)]    [● Purple (#7C3AED)]          |
|  [● Amber (#D97706)]   [● Crimson (#DC2626)]    [● Slate (#475569)]           |
|                                                                               |
| Harmonization:                                                                |
|  [X] Synchronize HTML Dossier View Theme with Application Theme                |
|  [X] Apply High-Contrast Outlines to Active Form Controls                     |
+-------------------------------------------------------------------------------+
```

### 3.1. Dark Mode & Light Mode (`Ctrl+T`)
- Press `Ctrl+T` or click the **Theme Toggle** button in the top app bar to alternate between **Enterprise Dark Mode** and **High-Contrast Light Mode**.
- Dynamic ResourceDictionary mutations update background brushes (`BgDark`, `BgCard`, `BgInput`), foreground typography (`TextPrimary`, `TextSecondary`), border colors (`BorderBrushColor`), and data grid alternating row backgrounds seamlessly without requiring an application restart.

### 3.2. Accent Tone Options & Contrast Harmonization
Administrators can customize the primary visual accent tone in **Settings** or `config.json`:
- **Blue (Default)**: `#2563EB` (Professional Windows Server aesthetic).
- **Emerald**: `#059669` (High visibility for auditing and compliance tasks).
- **Purple**: `#7C3AED` (Distinguished contrast for multi-forest security analysts).
- **Amber**: `#D97706` (Alert-focused contrast for incident responders).
- **Crimson**: `#DC2626` (Red-team and privileged access operations).
- **Slate**: `#475569` (Subdued monochrome for minimal distraction).

All accent choices automatically recalculate hover states, selection fills, and focus rings, maintaining a minimum 4.5:1 text-to-background contrast ratio across all panels.

---

## 4. Dynamic Table Column Chooser (`ColumnChooserDialog.xaml`)

Every data grid in the studio (Users, Groups, Computers, Search Results, Basket) features a persistent column configuration engine:

```
+-------------------------------------------------------------------------------+
| 📊 Customize Table Columns - Users Directory                                  |
+-------------------------------------------------------------------------------+
| 🔍 Quick filter attributes (e.g. mail, phone, SID)...                         |
| [ Select All ]  [ Clear All ]                                8 columns active |
+-------------------------------------------------------------------------------+
| [X] Display Name (displayName)                             [Identity]         |
| [X] Username (sAMAccountName)                              [Security]         |
| [X] Email Address (mail)                                   [Contact]          |
| [X] Department (department)                                [Organization]     |
| [ ] User Principal Name (userPrincipalName)                [Identity]         |
| [ ] Telephone Number (telephoneNumber)                     [Contact]          |
| [ ] Bad Password Count (badPwdCount)                       [Security]         |
| [ ] Account Expires (accountExpires)                       [Account]          |
+-------------------------------------------------------------------------------+
| ➕ Add Custom Schema Attribute                                                 |
| [ extensionAttribute1                                ]  [ Add Column ]        |
+-------------------------------------------------------------------------------+
| [ 🔄 Reset to Defaults ]                     [ Cancel ]  [ 💾 Apply Columns ] |
+-------------------------------------------------------------------------------+
```

### 4.1. Customizing Display Columns
1. Right-click any column header or click the **Column Chooser** button above the grid to launch `ColumnChooserDialog.xaml`.
2. Check or uncheck attributes to show or hide columns.
3. Use the filter box (`TxtFilterColumns`) to locate attributes quickly across standard and operational attribute sets.

### 4.2. Adding Arbitrary Schema Attributes
Active Directory environments frequently leverage custom attributes (e.g. `employeeType`, `costCenter`, `extensionAttribute1` through `extensionAttribute15`).
- Type any valid LDAP attribute name into the **Add Custom Schema Attribute** box and click **Add Column**.
- The studio validates the attribute name against directory schema definitions and adds a dynamic binding column to the target DataGrid.

### 4.3. Persistence & Default Restoration
- Click **Apply Columns** to save the column configuration directly to `config.json`. The customized column layout is preserved across application restarts.
- Click **Reset to Defaults** at any time to restore standard Microsoft Active Directory Administrative Center default projections.

---

## 5. In-App HTML Dossier View & Print Engine

Under the **HTML Dossier View** workspace (`PanelHtmlView`), administrators can inspect rich, formatted identity report dossiers directly inside the application:

```
+-------------------------------------------------------------------------------+
| 📄 HTML Dossier View                                                          |
+-------------------------------------------------------------------------------+
| Address: [ CN=John Doe,OU=Engineering,DC=corp,DC=example,DC=com       ] [ Go ]|
| Template: [ Technical Profile v ]  [ 🖨️ Print ]  [ 📋 Copy HTML ]  [ 🌐 Browser ]|
+-------------------------------------------------------------------------------+
|                                                                               |
|   +-----------------------------------------------------------------------+   |
|   | 👤 John Doe  (Senior DevOps Engineer)                [ ACTIVE ACCOUNT]|   |
|   | sAMAccountName: jdoe | UPN: jdoe@corp.example.com                     |   |
|   +-----------------------------------------------------------------------+   |
|   | 🏢 Organizational Unit: OU=Engineering,OU=Users,DC=corp...           |   |
|   | 📞 Contact Details:      jdoe@corp.example.com | +1 555-0199          |   |
|   | 🛡️ Security Flags:       NORMAL_ACCOUNT, DONT_EXPIRE_PASSWORD         |   |
|   | 🔑 Kerberos Token Size:  1,440 bytes (Healthy)                        |   |
|   | 👥 Group Memberships:    Domain Users, DevOps-Admins, AWS-Engineers   |   |
|   +-----------------------------------------------------------------------+   |
|                                                                               |
+-------------------------------------------------------------------------------+
```

### 5.1. Dossier Template Profiles
- **Technical Profile (Default)**: Full attribute roster including operational constructed attributes, UAC flag breakdowns, GUIDs, and raw timestamps.
- **Executive Summary**: Clean, high-level summary cards ideal for non-technical management, HR inquiries, or security compliance reviews.
- **Group Hierarchy**: Detailed nested group membership visualization detailing both direct and transitive security group memberships.
- **Raw LDIF Representation**: Exact RFC 2849 text format suitable for audit archiving.

### 5.2. Print-Ready Styling & External Export
- **Print Engine (`BtnHtmlViewPrint`)**: Dispatches the dossier directly to the Windows Print Spooler with embedded `@media print` CSS, stripping navigation elements and optimizing typography for physical printers and PDF printers.
- **Copy HTML (`BtnHtmlViewCopyHtml`)**: Copies clean HTML markup to the Windows clipboard for insertion into ticket systems (Jira, ServiceNow) or audit documentation.
- **Open in External Browser (`BtnHtmlViewOpenBrowser`)**: Writes a temporary, self-contained HTML file to disk and launches it in the system's default browser (Edge, Chrome, Firefox).

---

## 6. Global Quick Search Omnibar (`Ctrl+K` / `Ctrl+E`)

Located prominently in the central app bar, the **Global Quick Search Omnibar** provides instant cross-directory object resolution across the entire domain:

```
+---------------------------------------------------------------+
| [ 🔍 Quick search (users, groups, computers, OUs)... Ctrl+K ] |
+---------------------------------------------------------------+
|  Found 3 object(s):                                           |
|  👤 John Doe (jdoe)                - OU=Users,DC=corp...      |
|  🛡️ DevOps-Admins (Security Group) - OU=Groups,DC=corp...     |
|  💻 DEV-WS-042 (Workstation)       - OU=Computers,DC=corp...  |
+---------------------------------------------------------------+
```

### 6.1. Omnibar Navigation & Filtering
- Press `Ctrl+K` or `Ctrl+E` from anywhere in the application to focus the Omnibar immediately.
- Type any substring: searches concurrently across `sAMAccountName`, `displayName`, `cn`, `mail`, and `dNSHostName`.
- Use the **Down Arrow** key to navigate into the results popup, then press **Enter** to jump directly to the object.
- The studio automatically switches to the appropriate workspace (Users, Groups, Computers, or OUs), populates search fields, and highlights the target object.

---

## 7. Universal "Use With..." Pivoting & Context Menu

The studio features deep context menu pivoting across all data grids, allowing administrators to transition from any directory object into specialized NetTools diagnostic engines with a single click:

| Target Diagnostic Engine | Action in Context Menu | Diagnostic Scope |
| :--- | :--- | :--- |
| **ACL & Security Browser** | `🔒 Inspect ACL & Effective Rights` | Evaluates DACL/SACL entries, calculates effective permissions for specific trustees, and inspects SDDL. |
| **Kerberos Token Inspector** | `🎟️ Calculate MaxTokenSize / PAC` | Computes token size ($1200 + 40d + 8s$), counts intra/inter-domain groups, and evaluates bloat risk. |
| **Account Lockout Investigator** | `🔍 Trace Account Lockout Across DCs` | Queries bad password counts across all DCs and parses Event ID 4740 for caller workstation names. |
| **Multi-DC Last Logon** | `🔄 Check Multi-DC Last Logon / USN` | Queries all Domain Controllers concurrently for non-replicated `lastLogon` timestamps and highest committed USNs. |
| **Circular Group Detector** | `🔄 Scan for Circular Loop References` | Traverses group hierarchies using depth-first search to detect cyclical nesting loops. |
| **Raw Attribute Editor** | `📋 Raw Attributes & UAC Decoder` | Inspects multi-valued arrays, operational attributes, binary photos, and ASN.1 X.509 certificates. |
| **Incident Scratchpad** | `🧰 Send to Resolver Scratchpad` | Sends the object's DN or SID to the `Ctrl+R` multi-entity scratchpad for mass translation. |
| **Detached Analysis Grid** | `🪟 Copy Grid to Detached Window` | Clones the current grid dataset into an independent floating window for multi-monitor inspection. |

---

## 8. Directory Bookmarks & Favorites (`Ctrl+D`)

Administrators managing enterprise directory forests frequently interact with specific high-traffic containers, privileged groups, or service accounts. The **Directory Bookmarks** engine provides instant 1-click access:

```
+---------------------------------------------------------------+
| ⭐ Bookmarks  [+]                                              |
+---------------------------------------------------------------+
| 📁 OU=Tier0-Admins,DC=corp,DC=example,DC=com                   |
| 🛡️ CN=Domain Admins,CN=Users,DC=corp,DC=example,DC=com        |
| 🛡️ CN=Enterprise Admins,CN=Users,DC=corp,DC=example,DC=com    |
| 👤 CN=krbtgt,CN=Users,DC=corp,DC=example,DC=com               |
| ------------------------------------------------------------- |
| ⭐ Add Current Selection to Bookmarks (Ctrl+D)                 |
| 🗑️ Clear All Bookmarks                                        |
+---------------------------------------------------------------+
```

- **Add Bookmark**: Select any object in any grid and press `Ctrl+D` or click the **Bookmark (+)** button in the app bar.
- **Quick Jump**: Selecting any bookmark from the dropdown automatically locates the object, selects its container in the OU tree, and loads its attributes.
- **Storage**: Bookmarks are serialized into `config.json` under the `Bookmarks` array, ensuring persistence across sessions.

---

## 9. Application Logging Service & Diagnostics Folder

Active Directory Management Studio includes an enterprise logging infrastructure (`Modules/LoggingService.psm1`) that captures all transactions, execution times, and exceptions without impacting UI responsiveness.

```
+-------------------------------------------------------------------------------+
| APPLICATION LOGGING ARCHITECTURE                                              |
|                                                                               |
| logs/                                                                         |
|  ├── .gitkeep                                                                 |
|  ├── 2026-10-14_08-30.log          <-- Complete session transaction log       |
|  └── errors_2026-10-14_08-30.log   <-- Isolated warnings, errors & exceptions |
+-------------------------------------------------------------------------------+
```

### 9.1. Logging Structure & File Formats
- Logs are written to the `logs/` directory in the application root.
- Every session generates a timestamped primary log (`YYYY-MM-DD_HH-mm.log`) recording:
  - Session startup telemetry (PowerShell version, CLR version, OS, Process ID, 64-bit status).
  - Directory connection events and DNS SRV discovery results.
  - LDAP transactions, search filters, base DNs, result counts, and millisecond latencies.
- Any warning or error condition is additionally mirrored into a dedicated `errors_YYYY-MM-DD_HH-mm.log` file, enabling instant troubleshooting.

### 9.2. Crash Prevention & Exception Trapping
- **AppDomain Unhandled Exception Trap**: Catches fatal .NET runtime exceptions and flushes the call stack to disk before process exit.
- **WPF Dispatcher Exception Trap**: Traps UI thread rendering and event binding errors, displays a graceful warning banner in the status bar, and prevents the window from crashing.

### 9.3. Logging Shortcuts
- **Open Logs Folder (`Ctrl+Shift+O`)**: Opens the `logs/` directory directly in Windows File Explorer.
- **Open Latest Error Log (`Ctrl+Shift+E`)**: Immediately launches the active session's error log in Notepad.
- **Workspace & Layout Menu (`Ctrl+Shift+L`)**: Opens the layout, docking, and session management menu.

---

## 10. External Tools Manager & Token Expansion

Under `config.json`, administrators can integrate external administrative binaries, diagnostic utilities, and custom scripts into the studio's context menus.

```json
"ExternalTools": [
    {
        "Name": "Ping Hostname",
        "Command": "ping.exe",
        "Arguments": "%dNSHostName% -t"
    },
    {
        "Name": "Remote Desktop (RDP)",
        "Command": "mstsc.exe",
        "Arguments": "/v:%dNSHostName%"
    },
    {
        "Name": "PowerShell AD Inspector",
        "Command": "powershell.exe",
        "Arguments": "-NoExit -Command \"Get-ADObject -Identity '%distinguishedName%' -Properties * | Format-List\""
    },
    {
        "Name": "Test LDAP Port 389",
        "Command": "powershell.exe",
        "Arguments": "-NoExit -Command \"Test-NetConnection '%dNSHostName%' -Port 389\""
    },
    {
        "Name": "DNS Lookup (nslookup)",
        "Command": "cmd.exe",
        "Arguments": "/k nslookup %dNSHostName%"
    },
    {
        "Name": "Computer Management",
        "Command": "mmc.exe",
        "Arguments": "compmgmt.msc /computer=%dNSHostName%"
    },
    {
        "Name": "Event Viewer",
        "Command": "mmc.exe",
        "Arguments": "eventvwr.msc %dNSHostName%"
    }
]
```

### 10.1. Dynamic Macro / Token Expansion
When launching an external tool, the studio dynamically substitutes attribute values from the selected directory object:
- `%dNSHostName%`: Fully qualified DNS host name of the computer or domain controller.
- `%distinguishedName%`: Full LDAP Distinguished Name (e.g. `CN=WS01,OU=Computers,DC=corp,DC=com`).
- `%sAMAccountName%`: Windows pre-2000 logon name (e.g. `jdoe` or `WS01$`).
- `%mail%`: Email address of the selected user principal.

### 10.2. Context Menu Access
Right-click any computer, user, group, or search result row and select **External Tools** to launch the configured utility in an independent background process. All external tool invocations are audited in the application log.

---

## 11. Complete Keyboard Shortcuts Reference

Master directory operations with this complete reference guide to application hotkeys:

| Key Combination | Scope | Action & Description |
| :--- | :--- | :--- |
| **`Ctrl + K`** or **`Ctrl + E`** | Global | Focuses the **Global Quick Search Omnibar** for cross-directory queries. |
| **`Ctrl + T`** | Global | Toggles application appearance between **Dark Mode** and **Light Mode**. |
| **`Ctrl + R`** | Global | Opens the **Incident Scratchpad & Resolver Dialog** for bulk identity translation. |
| **`Ctrl + D`** | Global | Adds the currently selected object to **Directory Bookmarks / Favorites**. |
| **`Ctrl + Shift + M`** | Global | Toggles between **Single Viewport Mode** and **Multi-Tabbed Workspace Mode**. |
| **`Ctrl + Shift + D`** | Global | Detaches the currently active tab into an independent **Floating Multi-Monitor Window**. |
| **`Ctrl + Shift + N`** | Global | Opens a **New Cloned Instance** of the active tab for side-by-side comparison. |
| **`Ctrl + N`** | Global | Launches a completely new, concurrent instance of Active Directory Management Studio. |
| **`Ctrl + W`** | Global | Closes the currently active workspace tab. |
| **`Ctrl + Tab`** | Global | Cycles forward to the next tab in the workspace tab strip. |
| **`Ctrl + Shift + Tab`** | Global | Cycles backward to the previous tab in the workspace tab strip. |
| **`Ctrl + Shift + L`** | Global | Opens the **Workspace & Window Layout Menu** (Dock, Detach, Tabs). |
| **`Ctrl + Shift + O`** | Global | Opens the application **`logs/` Folder** in Windows File Explorer. |
| **`Ctrl + Shift + E`** | Global | Opens the latest session **Error Log** (`errors_*.log`) in Notepad. |
| **`F5`** | Contextual | Refreshes the active data grid, OU tree, or executes the query in the LDAP-SQL Console. |
| **`Escape`** | Dialogs / Popups| Closes open modal dialogs, search popups, or clears active filter text. |
| **`Enter`** | Omnibar / Search | Executes search filter or navigates directly to the highlighted object. |

---

## 12. Related Documentation Links

- [🏠 Wiki Home Page](Home)
- [⚙️ Configuration & Customization Guide](Configuration-and-Customization)
- [👤 User Management Guide](User-Management-Guide)
- [🔬 Softerra LDAP Suite Overview](Softerra-LDAP-Suite-Overview)
- [🔑 Access Control & ACL Guide](Access-Control-and-ACL-Guide)
- [⚡ Headless CLI Automation Guide](Headless-CLI-Automation)
- [🏛️ Architecture & Technical Design](Architecture-and-Design)
