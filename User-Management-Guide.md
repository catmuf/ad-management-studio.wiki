# User Management Guide

The **Users** module in Active Directory Management Studio delivers an enterprise-grade administration suite for managing the complete lifecycle of Active Directory user accounts. Combining intuitive day-to-day administrative tools with low-level directory diagnostics, the studio bridges standard account maintenance with advanced directory forensics.

---

## 🧭 Complete User Lifecycle Architecture

The user management workflow covers identity creation, attribute template expansion, security maintenance, directory relocation, and safe deprovisioning:

```mermaid
flowchart TD
    Start(["Directory Operator"]) --> Action{"Select Lifecycle Action"}

    Action -->|"Account Provisioning"| NewUser["User Dialog (UserDialog.xaml)<br/>Profile, Org, Password, Target OU"]
    NewUser --> PatternEngine["Attribute Pattern Placeholder Engine<br/>e.g. %lower:givenName:1%%lower:sn%"]
    PatternEngine --> ValidateUser{"Validate Inputs &amp;<br/>Collision Detection"}
    ValidateUser -->|"Collision/Error"| NewUser
    ValidateUser -->|"Valid"| CommitCreate["Commit: New-ADUser<br/>CSPRNG Password, UPN, OU Binding"]

    Action -->|"Live Discovery"| Search["Live Instant Search &amp;<br/>Global Quick Search Omnibar (Ctrl+K)"]
    Search --> Grid["Users DataGrid with Dynamic Columns<br/>(ColumnChooserDialog.xaml)"]

    Action -->|"Account Maintenance"| Maintenance{"Maintenance Workflow"}
    Maintenance -->|"Password Reset"| PWDlg["Password Reset Modal (PasswordDialog.xaml)<br/>Cryptographic Generator &amp; Entropy Metrics"]
    Maintenance -->|"Unlock Account"| Unlock["Unlock-ADAccount &amp; Multi-DC Sync"]
    Maintenance -->|"Enable / Disable"| Toggle["Enable-ADAccount / Disable-ADAccount"]
    Maintenance -->|"Relocate OU"| MoveDlg["Move Dialog (MoveDialog.xaml)<br/>Target OU Tree Selector"]
    Maintenance -->|"Safe Deletion"| DelConfirm{"Accidental Deletion Protection<br/>&amp; Safety Confirmation"}
    DelConfirm -->|"Confirmed"| Delete["Remove-ADUser Execution"]

    Grid --> DoubleClick["Double-Click Row<br/>UserDetailDialog.xaml"]
    Grid --> Dossier["In-App HTML Dossier View<br/>(PanelHtmlView)"]
    Grid --> Pivot["'Use With...' Context Menu Pivoting<br/>(ACL, Attributes, Kerberos, Compare, Detached)"]
```

---

## 🔍 Live Instant Search & Global Quick Search Omnibar (`Ctrl+K`)

Active Directory Management Studio provides two real-time search mechanisms for finding accounts across small domains or enterprise multi-OU directories.

### 1. Live Instant Search (As-You-Type Filtering)
The top toolbar of the **Users** tab provides rapid live filtering:
* **Real-Time Text Box (`TxtSearchUsers`)**: Evaluates keystrokes in real time without requiring a full manual refresh. Searches across `DisplayName`, `GivenName`, `Surname`, `sAMAccountName`, `userPrincipalName`, `mail`, `employeeID`, `title`, and `description`.
* **Account Status Filter**:
  * **All Statuses**: Shows all accounts regardless of state.
  * **Active Only**: Filters for accounts where `Enabled -eq $true` and `lockoutTime -eq 0`.
  * **Disabled Only**: Restricts view to deactivated accounts (`userAccountControl` bit `0x0002`).
  * **Locked Only**: Isolates locked-out accounts (`lockoutTime >= 1` and `0x0010`).
* **OU Scope Filter**: Restricts directory queries to a specific Organizational Unit or queries the entire directory tree recursively.
* **Result Paging Controls**: Seamlessly navigate collections with configurable page sizes (50, 100, 250, All) via `CmbUsersPageSize`.

### 2. Global Quick Search Omnibar (`Ctrl+K`)
Located prominently in the application header bar (`TxtGlobalSearch`):
* **Keyboard Shortcut**: Press <kbd>Ctrl</kbd> + <kbd>K</kbd> from any workspace to immediately focus the Omnibar.
* **Multi-Attribute Lookups**: Rapidly evaluates `sAMAccountName`, `displayName`, `mail`, `name`, and `ou` across Users, Groups, Computers, and OUs simultaneously via `Find-ADObjectsQuickSearch`.
* **Interactive Popup Roster (`PopupGlobalSearch`)**: Displays candidate matches on two or more keystrokes, showing entity type icons, display name, logon identifier, and parent container.
* **Instant Workspace Pivoting**: Selecting any search result instantly activates the corresponding navigation tab (Users, Groups, Computers, or Organizational Units), selects the target row, and scrolls it into view.

---

## ➕ Complete User Provisioning & Dynamic Pattern Engine

Click the primary **➕ New User** button on the toolbar or press <kbd>Ctrl</kbd> + <kbd>N</kbd> to launch `UserDialog.xaml`.

### Provisioning Tabs

| Tab | Key Attributes | Capabilities & Validations |
| :--- | :--- | :--- |
| **Profile** | `givenName`, `sn`, `displayName`, `sAMAccountName`, `userPrincipalName`, `mail`, `employeeID` | First and last names, real-time collision detection against Active Directory via `Test-ADUsernameExists`, Spanish DNI/NIE validation, email formatting. |
| **Organization** | `title`, `department`, `company`, `physicalDeliveryOfficeName`, `scriptPath`, `manager` | Role assignments, corporate hierarchy, departmental tagging, login script paths, manager selection. |
| **Password & Security** | `userPassword`, `userAccountControl`, `pwdLastSet` | CSPRNG password generation, password expiration policies, forced password change at next logon, initial account status. |
| **Target OU** | `distinguishedName` | Visual tree picker for target Organizational Unit with canonical path preview. |

### Dynamic Attribute Pattern Placeholder Engine
The studio includes a Softerra-compatible pattern expansion engine (`Expand-ADAttributePattern` in `ValidationService.psm1`). When generating usernames, UPNs, home directories, or email aliases, administrators can define reusable pattern strings:

#### Pattern Syntax
$$\%[\text{transform}:]\text{attribute}[:\text{length}[:\text{padChar}]]\% \quad \text{or} \quad \{\text{attribute}\}$$

* **Transform Modifiers**:
  * `lower:`: Converts attribute value to lowercase (e.g. `%lower:sn%` $\rightarrow$ `smith`).
  * `upper:`: Converts attribute value to uppercase (e.g. `%upper:department%` $\rightarrow$ `FINANCE`).
  * `cap:`: Capitalizes the first letter and lowercases the remainder (e.g. `%cap:givenName%` $\rightarrow$ `Alice`).
* **Length Constraints & Padding**:
  * `:length`: Truncates the value to a maximum number of characters (e.g. `%lower:givenName:1%` $\rightarrow$ first initial `a`).
  * `:padChar`: Pads shorter strings up to the specified length (e.g. `%sn:8:_ %`).

#### Enterprise Pattern Examples
* Standard corporate logon: `%lower:givenName:1%%lower:sn%` $\rightarrow$ `asmith`
* Period-delimited email: `{givenName}.{sn}@{domain}` $\rightarrow$ `alice.smith@corp.example.com`
* Fixed employee badge tag: `%upper:company:3%-%employeeID%` $\rightarrow$ `COR-10948`

---

## 🔑 Password Reset Modal with Cryptographic Generator (`PasswordDialog.xaml`)

Selecting a user and clicking **🔑 Reset Password** (or pressing <kbd>Ctrl</kbd> + <kbd>P</kbd>) opens the secure password reset modal:

```
+--------------------------------------------------------------------------+
| Reset Password - John Doe (jdoe)                                         |
+--------------------------------------------------------------------------+
| New Password *                                                           |
| [ k8#Qm9$Lp2!vX7@z                     ] [ 🎲 Generate Strong Password ] |
|                                                                          |
| Entropy Metrics & Complexity Analysis:                                   |
| [======================================] 94.2 bits (Very Strong)         |
| • Length: 16 characters (Policy requires min 12)                         |
| • Character Sets: Uppercase, Lowercase, Digits, Symbols                  |
|                                                                          |
| Security Options:                                                        |
| [X] User must change password at next logon (pwdLastSet = 0)             |
| [X] Unlock user account if currently locked out (lockoutTime = 0)        |
+--------------------------------------------------------------------------+
| [ Cancel ]                                            [ Reset Password ] |
+--------------------------------------------------------------------------+
```

### Cryptographic Security Features
1. **CSPRNG Generation (`New-SecurePassword`)**: Generates cryptographically random passwords utilizing `System.Security.Cryptography.RandomNumberGenerator`. Guarantees non-deterministic entropy and eliminates predictable dictionary sequences.
2. **Real-Time Entropy Metrics (`Test-PasswordComplexity`)**: Calculates Shannon entropy:
   $$H = \sum_{i=1}^{n} -p_i \log_2(p_i)$$
   Displays real-time strength indicators (Weak, Fair, Good, Very Strong) and verifies compliance with Active Directory domain password filters.
3. **Forced Logon Change**: Sets `pwdLastSet = 0`, forcing the user to establish a private credential upon next interactive workstation or web logon.
4. **Simultaneous Account Unlock**: Clears the lockout counter (`lockoutTime = 0`) in the same atomic operation, saving Helpdesk operators from executing multiple steps.

---

## 👁️ User Inspection & Detail Modal (`UserDetailDialog.xaml`)

Double-clicking any user in `GridUsers` or selecting a user and clicking **👁️ Details** launches the full inspection modal:

### Inspection Tabs
* **Identity & Contact**: Full name, first/last name, SamAccountName, UPN, email address, office telephone, mobile phone, street address, postal code.
* **Organization & Management**: Job title, department, company, division, office location, direct manager Distinguished Name.
* **Security & Lifecycle**:
  * Status badge (Active 🟢, Disabled 🔴, Locked 🟡).
  * Security Identifier (`objectSid`) and Object GUID (`objectGUID`).
  * Account creation timestamp (`whenCreated`) and last update (`whenChanged`).
  * Password last set date (`pwdLastSet`) and bad password counter (`badPwdCount`).
  * Multi-DC consensus last logon timestamp (`lastLogonTimestamp` / `lastLogon`).
* **Group Memberships Roster**:
  * Displays every security and distribution group the user belongs to.
  * Direct vs. Transitive membership toggle (expands nested group inheritance).
  * Member count badge and group scope indicator (Global, Universal, Domain Local).

### Collapsible Quick Inspector / Live Dossier Pane
In addition to the modal dialog, `PanelUsers` contains an integrated right-hand dossier pane (`BorderUserInspector`):
* Toggle via the header icon or draggable splitter (`SplitterUserInspector`).
* Selecting any user row dynamically renders the user's avatar badge, real-time status pill, contact card, telemetry counters, and one-click quick actions (**🔑 Reset**, **🔓 Unlock**, **⚡ Toggle Status**, **🛒 Add to Basket**, **🧬 Raw Attributes**).

---

## 📄 In-App HTML Dossier View

The **In-App HTML Dossier View** (`NavHtmlView` / `PanelHtmlView`) provides an embedded, executive-grade identity dossier powered by an internal browser control (`<WebBrowser Name="BrowserHtmlView"/>`) configured with `X-UA-Compatible: IE=edge`:

```
+---------------------------------------------------------------------------------------------------------+
| [ DN Address: CN=Alice Smith,OU=Engineering,DC=corp,DC=example,DC=com  ] [ Go ]  [ Template: Executive v ] |
| [ 🔄 Refresh ]  [ 🖨️ Print Dossier ]  [ 📋 Copy HTML ]  [ 🌐 Open in Default Browser ]                   |
+---------------------------------------------------------------------------------------------------------+
| +-----------------------------------------------------------------------------------------------------+ |
| |  [AS]  Alice Smith                                                   STATUS: ACTIVE [NORMAL_ACCOUNT]| |
| |        Principal Systems Architect • Engineering                                                    | |
| +-----------------------------------------------------------------------------------------------------+ |
| | CONTACT & DIRECTORY INFO                      | TELEMETRY & SECURITY LIFECYCLE                      | |
| | • Email: asmith@corp.example.com              | • Created: 2024-03-12 09:14:00 UTC                  | |
| | • Phone: +1 (555) 019-2834                    | • Last Password Set: 2026-09-18 14:22:01 UTC        | |
| | • Office: Building 4, Suite 300               | • Last Logon: 2026-10-14 07:45:12 UTC               | |
| | • Manager: Bob Vance (Director)               | • Bad Password Attempts: 0                          | |
| +-----------------------------------------------------------------------------------------------------+ |
| | GROUP AFFILIATIONS (8 Groups)                                                                       | |
| | • Domain Users (Global Security)              • VPN-Remote-Access (Global Security)                 | |
| | • Engineering-Leads (Universal Security)      • Cloud-Infrastructure-Admins (Domain Local Security) | |
| +-----------------------------------------------------------------------------------------------------+ |
```

### Dossier Templates
1. **Executive**: High-level executive card with corporate branding, job title, department, office location, interactive `mailto:` and `tel:` links, and manager hierarchy.
2. **Technical**: Detailed directory engineer report featuring Distinguished Names, Object GUIDs, SID tokens, UserAccountControl bit flags, and operational timestamps.
3. **Groups**: Comprehensive group membership analysis, distinguishing direct role groups from resource groups.
4. **Raw**: Complete schema attribute dictionary displaying all populated string, integer, date, and multi-valued attributes.

### Export & Printing
* **🖨️ Print**: Directly dispatches the rendered dossier to the system print spooler with specialized print CSS styling (page breaks, high-contrast black/white headers).
* **📋 Copy HTML**: Copies self-contained HTML markup with embedded CSS into the clipboard.
* **🌐 Open in Browser**: Launches the active dossier in the user's default web browser (Edge, Chrome, Firefox).

---

## 🎛️ Dynamic Column Chooser (`ColumnChooserDialog.xaml`)

The Users DataGrid features a dynamic column layout manager that allows administrators to personalize their workspace.

### Customizing Visible Columns
1. Right-click any column header or click the **🎛️ Columns** button on the toolbar.
2. The **Column Chooser** dialog displays all available Active Directory user attributes:
   * Standard identity: `sAMAccountName`, `displayName`, `userPrincipalName`, `mail`, `title`, `department`, `company`, `office`.
   * Security & status: `StatusBadge`, `Enabled`, `Locked`, `userAccountControl`, `badPwdCount`.
   * Telemetry & lifecycle: `whenCreated`, `whenChanged`, `pwdLastSet`, `lastLogonTimestamp`, `PasswordNeverExpires`.
   * Directory identifiers: `DistinguishedName`, `SID`, `ObjectGUID`, `OUPath`.
3. Check or uncheck attributes to toggle visibility.
4. Use **⬆️ Move Up** and **⬇️ Move Down** buttons to customize column ordering.
5. Click **💾 Apply & Save**: Preferences are saved to `config.json` under `GridColumns.Users` and restored automatically across application restarts.

---

## 🔄 Universal "Use With..." Context Menu Pivoting

Right-clicking any user in `GridUsers` reveals the universal **"Use With..."** diagnostic submenu, enabling instant pivoting without manual copying of usernames or DNs:

| Target Tool | Action Executed |
| :--- | :--- |
| **🛡️ ACL Browser** | Launches `AclBrowserDialog.xaml`, loading the user's DACL/SACL and evaluating effective permissions. |
| **🏷️ Raw Attribute Editor** | Opens `AttributeEditDialog.xaml` with all raw and operational attributes populated. |
| **🎟️ Kerberos Inspector** | Evaluates the user's PAC Token Size ($1200 + 40d + 8s$) and audits token bloat risks. |
| **⚖️ Object Compare** | Sets the selected user as Object A or Object B in the difference reconciliation engine. |
| **📂 Move to Another OU** | Launches `MoveDialog.xaml` to transfer the user to a different container. |
| **📍 Locate in Directory Tree** | Automatically navigates to the Organizational Units tab, expands the parent OU, and highlights the object. |
| **🪟 Copy to Detached Grid** | Clones the user dataset into an independent floating window (`DetachedGridDialog.xaml`) for multi-monitor inspection. |
| **🛒 Add to Directory Basket** | Stages the user into the cross-OU cart for mass batch operations. |

---

## 📂 Moving, Disabling, and Deleting Users

### Moving Users Between OUs
1. Select the user and click **📂 Move OU** (or right-click > **Use With...** > **Move to Another OU**).
2. The hierarchical OU selector displays all available containers.
3. Select the destination container and click **Move Object**. The studio updates the parent container via `Move-ADObject` or ADSI equivalent.

### Enabling and Disabling Accounts
* Select a user and click **⚡ Enable / Disable** on the toolbar or quick inspector.
* Toggling executes an atomic modification to bit 2 of `userAccountControl` (`ACCOUNTDISABLE = 0x0002`). The user grid immediately updates the status badge (Active 🟢 vs. Disabled 🔴).

### Safe User Deletion Safeguards
> [!WARNING]
> Deleting an Active Directory user removes the object SID and breaks ACL references across domain resources.

1. Select the target user and click **🗑️ Delete User**.
2. A safety confirmation modal appears displaying:
   * Target Display Name and SamAccountName.
   * Full Distinguished Name.
   * Account SID and deletion warning.
3. Confirming executes `Remove-ADUser`. The user grid, quick inspector, and dashboard counters update in real time.

---

## 📤 Exporting User Inventories

Click **📤 Export** on the Users toolbar to export directory rosters:
* **Formats Supported**: CSV, TSV, JSON, RFC 2849 LDIF, DSML v2 XML, and RFC 7643 SCIM 2.0.
* **Scope**: Export all directory users or export the current filtered view.
* **Encoding & Delimiters**: UTF-8 with BOM; configurable delimiters (comma `,` or semicolon `;` for European Excel) via [Configuration & Customization](Configuration-and-Customization).
