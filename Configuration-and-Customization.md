# Configuration & Customization Guide

Active Directory Management Studio provides a centralized, human-readable configuration file (`config.json`) along with an interactive **Settings** workspace inside the application for customizing runtime behavior, visual themes, connection profiles, and external administrative tools.

---

## ⚙️ The `config.json` Master Schema

Located at the application root, `config.json` persists domain discovery parameters, LDAP network timeouts, UI preferences, directory cart staging, and external utility integrations.

```json
{
  "Domain": {
    "AutoDetect": true,
    "DomainName": "corp.example.com",
    "DomainController": "dc01.corp.example.com",
    "SearchBase": "DC=corp,DC=example,DC=com",
    "DisableOU": "OU=Disabled Users,DC=corp,DC=example,DC=com"
  },
  "Ldap": {
    "Port": 389,
    "UseSSL": false,
    "TimeoutSeconds": 30,
    "PageSize": 1000
  },
  "Profiles": [
    {
      "Name": "Default (Auto-Detect)",
      "Server": "",
      "Port": 389,
      "UseSSL": false,
      "SearchBase": "",
      "UseCurrentCredentials": true,
      "Username": ""
    },
    {
      "Name": "Corporate Forest (LDAPS)",
      "Server": "dc01.corp.example.com",
      "Port": 636,
      "UseSSL": true,
      "SearchBase": "DC=corp,DC=example,DC=com",
      "UseCurrentCredentials": true,
      "Username": ""
    }
  ],
  "UI": {
    "Theme": "Dark",
    "AutoRefresh": false,
    "RefreshIntervalSeconds": 60,
    "PageSize": 500,
    "AccentTone": "Blue",
    "SyncHtmlViewTheme": true,
    "WorkspaceMode": "Tabs",
    "AllowMultiWindow": true,
    "RestoreTabsOnStartup": true,
    "OpenTabs": [
      "Dashboard",
      "Users",
      "SecurityAcl",
      "ReplicationSuite"
    ]
  },
  "Defaults": {
    "PasswordLength": 16,
    "PasswordRequireChange": true,
    "UsernameFormat": "first.last",
    "ExportDelimiter": ";",
    "ExportPath": "C:\\Exports"
  },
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
  ],
  "CustomReports": [
    {
      "Name": "Active Administrators",
      "Description": "All enabled administrative accounts in the domain",
      "Filter": "(&(objectCategory=person)(objectClass=user)(!(userAccountControl:1.2.840.113556.1.4.803:=2))(adminCount=1))",
      "ObjectClass": "User"
    }
  ],
  "Basket": {
    "KeepContents": true,
    "Items": []
  },
  "Bookmarks": []
}
```

---

## 🔧 Comprehensive Configuration Block Reference

### 1. `Domain` Block
Configures Active Directory domain resolution and container defaults.

| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `AutoDetect` | Boolean | `true` | When `true`, automatically queries the current Windows logon domain and primary domain controller via RootDSE. |
| `DomainName` | String | `""` | Target domain FQDN (e.g. `corp.example.com`). Auto-populated when `AutoDetect` runs. |
| `DomainController` | String | `""` | Specific Domain Controller hostname (e.g. `dc01.corp.example.com`). If blank, targets the primary PDC Emulator. |
| `SearchBase` | String | `""` | Root container Distinguished Name (e.g. `OU=Corp,DC=example,DC=com`) to scope queries. Blank targets the domain root. |
| `DisableOU` | String | `""` | Target destination OU for disabled accounts when using the 1-click **Move to Disabled OU** action. |

### 2. `Ldap` Block
Controls pure LDAP v3 connection parameters and socket behavior.

| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Port` | Integer | `389` | Standard LDAP TCP port (`389` for plain LDAP / StartTLS, `636` for LDAPS over SSL, `3268` for Global Catalog). |
| `UseSSL` | Boolean | `false` | When `true`, initiates encrypted SSL/TLS negotiation on connect (LDAPS). |
| `TimeoutSeconds` | Integer | `30` | Network socket connection and query timeout before raising a connection failure. |
| `PageSize` | Integer | `1000` | Server-side LDAP search page size (RFC 2696 Simple Paged Results) to handle large directories beyond 1,000 objects. |

### 3. `Profiles` Block
Enables multi-forest and multi-domain directory administration. Each entry defines an independent target environment:

```json
{
  "Name": "DMZ Forest (Secure LDAPS)",
  "Server": "dmz-dc01.dmz.corp",
  "Port": 636,
  "UseSSL": true,
  "SearchBase": "DC=dmz,DC=corp",
  "UseCurrentCredentials": false,
  "Username": "admin_ops@dmz.corp"
}
```
* **Instant Switching**: Operators can switch profiles with 1 click from the **Connections** tab or via CLI argument (`-Profile "ProfileName"`).
* **Single Sign-On or Explicit Auth**: Supports current Kerberos session tokens (`UseCurrentCredentials: true`) or alternate administrative credentials.

### 4. `UI` Block
Customizes presentation themes, window detachment behavior, and session persistence.

| Setting | Type | Values | Description |
| :--- | :--- | :--- | :--- |
| `Theme` | String | `"Dark"` \| `"Light"` | Visual appearance theme. Switchable anytime via `Ctrl+T`. |
| `AccentTone` | String | `"Blue"`, `"Emerald"`, `"Purple"`, `"Amber"` | Primary accent brand color applied to active tabs, highlights, and buttons. |
| `SyncHtmlViewTheme` | Boolean | `true` \| `false` | Automatically harmonizes the embedded HTML Dossier WebBrowser CSS with the active UI theme. |
| `WorkspaceMode` | String | `"Tabs"` \| `"Single"` | Controls whether panels open as reusable multi-tab workspaces or single active views. |
| `AllowMultiWindow` | Boolean | `true` \| `false` | Enables the in-process window detachment engine for multi-monitor workstations (`Ctrl+Shift+D`). |
| `RestoreTabsOnStartup` | Boolean | `true` \| `false` | Automatically restores previously open workspace tabs upon restarting the application. |
| `OpenTabs` | Array | `["Dashboard", ...]` | List of tab identifiers to restore when the application launches. |
| `AutoRefresh` | Boolean | `false` | Automatically refreshes active directory grids on an interval. |
| `RefreshIntervalSeconds`| Integer | `60` | Auto-refresh cadence in seconds. |
| `PageSize` | Integer | `500` | In-memory grid display page size (options: `50`, `100`, `250`, `500`, `All`). |

### 5. `Defaults` Block
Establishes baseline policies for user provisioning and data exports.

| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `PasswordLength` | Integer | `16` | Length of generated random passwords (enforces cryptographic complexity). |
| `PasswordRequireChange`| Boolean | `true` | Automatically checks **User must change password at next logon** for new accounts. |
| `UsernameFormat` | String | `"first.last"` | Default algorithm for username auto-suggestion (`"first.last"`, `"flast"`, `"firstl"`, `"lastf"`). |
| `ExportDelimiter` | String | `";"` | Delimiter character for CSV exports (`;` for European Excel, `,` for standard CSV). |
| `ExportPath` | String | `""` | Default directory path for file export dialogs. |

### 6. `ExternalTools` Block (Command Token Expansion)
Operators can define custom diagnostic tools that launch directly from the **Computers** or **Directory Search** context menus. Arguments support dynamic token substitution:
* `%dNSHostName%`: Replaced with the computer's Fully Qualified Domain Name (e.g. `srv-sql01.corp.example.com`).
* `%distinguishedName%`: Replaced with the target object's full Distinguished Name.
* `%sAMAccountName%`: Replaced with the object's SAM account name.

```mermaid
flowchart LR
    RightClick["Right-Click Computer Row in Grid"] --> Menu["Select 'External Tools' > 'Remote Desktop'"]
    Menu --> TokenExp["Token Engine Expands:<br/>Arguments: /v:%dNSHostName%<br/>==><br/>mstsc.exe /v:srv-sql01.corp.example.com"]
    TokenExp --> Launch["Process Spawned Asynchronously"]
```

### 7. `CustomReports` Block
Stores user-defined directory queries with RFC 4515 LDAP search filters and descriptions. Once saved, custom reports appear in the **Security Audits** dropdown and can be scheduled via CLI.

### 8. `Basket` Block (Cross-OU Object Staging Cart)
The **Directory Basket** enables operators to stage objects from multiple containers for bulk operations:
* `KeepContents: true`: Persists staged objects in `config.json` across application restarts.
* `Items`: Stores the staged manifest (DN, objectClass, SamAccountName, DisplayName).

### 9. `Bookmarks` Block (Directory Favorites)
Stores persistent object shortcuts accessible via the ribbon header **⭐ Bookmarks** menu (`BtnHeaderFavorites`), allowing 1-click navigation to frequently managed users, groups, or OUs.

---

## 🔤 Username Generation & Normalization

When provisioning a new user in `UserDialog.xaml`, clicking **Auto Suggest** executes `Get-SuggestedUsername` in `ValidationService.psm1`.

```mermaid
flowchart TD
    Input["Input: First Name &amp; Last Name<br/>(e.g. 'José María Peña-López')"] --> Diacritics["Remove-Diacritics Sanitization<br/>(Normalizes 'é' -> 'e', 'ñ' -> 'n', strips spaces)"]
    Diacritics --> Pattern["Apply Configured UsernameFormat Pattern"]
    Pattern --> CollisionCheck{"Check Active Directory<br/>for Collision?"}
    CollisionCheck -->|No Collision| Available["Assign Available SamAccountName<br/>(e.g. 'josemaria.penalopez')"]
    CollisionCheck -->|Collision Found| Increment["Append Numeric Increment<br/>(e.g. 'josemaria.penalopez1')"]
    Increment --> CollisionCheck
```

### Supported Format Patterns:
| Format Key | Name Example | Generated `sAMAccountName` |
| :--- | :--- | :--- |
| `first.last` | Maria Jose Garcia Perez | `mariajose.garciaperez` |
| `flast` | Maria Garcia | `mgarcia` |
| `firstl` | Maria Garcia | `mariag` |
| `lastf` | Maria Garcia | `garciam` |

### International Character Normalization (`Remove-Diacritics`):
Active Directory rejects `sAMAccountName` values containing accented, umlauted, or non-ASCII characters. The normalization engine decomposes Unicode strings (`NormalizationForm.FormD`) and strips non-spacing combining marks:
* `José María` $\rightarrow$ `Jose Maria` $\rightarrow$ `josemaria`
* `Günther Müller` $\rightarrow$ `Gunther Muller` $\rightarrow$ `gunther.muller`
* `François Peña` $\rightarrow$ `Francois Pena` $\rightarrow$ `francois.pena`

---

## 🖥️ In-App Settings Workspace Controls

All configuration blocks can be inspected and modified directly within the graphical interface:

```
+------------------------------------------------------------------------------------+
|  ⚙️ APPLICATION SETTINGS & PREFERENCES                                             |
+------------------------------------------------------------------------------------+
|  [Directory Connection]                                                            |
|  Target Domain:   [ corp.example.com             ] [ Auto-Detect (RootDSE) ]       |
|  Preferred DC:    [ dc01.corp.example.com        ] Search Base: [ Default Root  ]  |
|  Disabled OU:     [ OU=Disabled,DC=corp,DC=local ]                                 |
+------------------------------------------------------------------------------------+
|  [UI Appearance & Workspace]                                                       |
|  Theme:           (•) Dark Mode    ( ) Light Mode                                  |
|  Accent Tone:     [ Blue        ▼] Auto-Sync HTML View: [X]                        |
|  Workspace Mode:  (•) Tabbed Workspace   ( ) Single View                          |
|  Multi-Window:    [X] Allow Window Detachment (Ctrl+Shift+D)                       |
|  Session Restore: [X] Restore open tabs on startup                                 |
+------------------------------------------------------------------------------------+
|  [Provisioning Defaults]                                                           |
|  Password Length: [ 16 ] Characters   Username Pattern: [ first.last             ▼]|
|  Export Delim:    [ ;  ] (European)   Require Password Change on Next Logon: [X]   |
+------------------------------------------------------------------------------------+
|  [ 💾 Save Configuration Preferences ]                                             |
+------------------------------------------------------------------------------------+
```

1. **Navigation**: Click **⚙️ Settings** on the bottom of the left sidebar.
2. **Interactive Controls**:
   * **Domain Settings**: Configure target domains, specific Domain Controllers, and OU paths.
   * **Visual Appearance**: Toggle between Dark and Light mode, pick brand accent colors, and toggle multi-window detachment.
   * **External Tools Editor**: Add, modify, or remove custom external tools with live token expansion testing.
3. **Save**: Click **💾 Save Configuration**. Settings are immediately written to `config.json` and hot-reloaded across all active windows without requiring an application restart.

---

## 🔗 Related Documentation
* [Architecture & Technical Design](Architecture-and-Design)
* [Security Audits & Executive Reports Guide](Security-Audits-and-Reports)
* [Installation and Prerequisites](Installation-and-Prerequisites)
* [Troubleshooting & FAQ](Troubleshooting-and-FAQ)
