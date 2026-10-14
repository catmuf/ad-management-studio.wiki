# Organizational Units (OUs) Guide

An **Organizational Unit (OU)** is a specialized Active Directory container used to organize user accounts, security groups, computers, and child OUs into a logical hierarchy. OUs establish administrative boundaries, delegate management authority, and scope **Group Policy Objects (GPOs)** across enterprise environments.

---

## 🌲 Hierarchical Directory Architecture

Active Directory Management Studio provides a split-pane explorer designed for navigating large directory structures:

```mermaid
flowchart TD
    DomainRoot["🏢 Domain Root (corp.example.com)"] --> Admin["📁 Administration<br/>(Tier-0 Privileged Accounts &amp; Groups)"]
    DomainRoot --> Corp["📁 Corporate Resources"]
    DomainRoot --> DCs["📁 Domain Controllers (Built-in)"]

    Corp --> Depts["📁 Departments"]
    Corp --> Workstations["📁 Workstations &amp; Laptops"]
    Corp --> Servers["📁 Member Servers"]
    Corp --> Staging["📁 Staging &amp; Disabled Accounts"]

    Depts --> HR["📁 Human Resources"]
    Depts --> Finance["📁 Finance &amp; Accounting"]
    Depts --> IT["📁 Information Technology"]
    Depts --> Legal["📁 Legal &amp; Compliance"]
```

---

## 📂 Split-Pane Directory Explorer

The **Org. Units (OUs)** workspace features a split-pane layout combining hierarchical tree browsing with rich object inspection:

```
+---------------------------------------------------------------------------------------------------------+
| [ 🔍 Filter OUs... (e.g. IT)                     ] | 🏠 corp.example.com > Corporate > Departments > IT |
+----------------------------------------------------+----------------------------------------------------+
| 🏢 corp.example.com                                | OU: OU=IT,OU=Departments,OU=Corporate,DC=corp      |
|  ├─📁 Administration                               | Protection: 🟢 Protected from Accidental Deletion   |
|  └─📁 Corporate                                    | Description: Central IT Operations & Engineering   |
|     ├─📁 Departments                               +----------------------------------------------------+
|     │  ├─📁 Finance                                | OBJECTS IN THIS OU (12 Objects) [🎛️ Columns] [📤 Export]|
|     │  ├─📁 Human Resources                        | +------------------------------------------------+ |
|     │  └─📁 IT (Selected)                          | | Name            | Type   | sAMAccountName | Status   | |
|     ├─📁 Member Servers                            | | Carlos Perez    | user   | cperez         | Active 🟢| |
|     └─📁 Workstations                              | | Daniel Vance    | user   | dvance         | Active 🟢| |
|                                                    | | G_IT_Admins     | group  | G_IT_Admins    | Security | |
|                                                    | | SRV-DC01        | computer| SRV-DC01$     | Active 🟢| |
|                                                    | +------------------------------------------------+ |
+----------------------------------------------------+----------------------------------------------------+
```

### Explorer Capabilities
1. **Left Pane (Directory Tree)**:
   * Dynamically enumerates all Organizational Units starting from the Domain Root (`defaultNamingContext`).
   * Displays container hierarchy with intuitive branch expansion and collapse.
   * Selecting any node immediately loads child objects into the right-hand grid.
2. **Right Pane (Container Inspector & Object Grid)**:
   * **Header Summary**: Displays target Distinguished Name, Canonical Name, Description, and Accidental Deletion Protection status.
   * **Child Objects Grid (`GridOUObjects`)**: Lists all users, groups, computers, contacts, and nested sub-OUs contained directly within the selected container.

---

## 🔍 Interactive OU Tree Filter & Hierarchical Breadcrumbs (`PanelOUBreadcrumbs`)

### Real-Time Tree Filter (`TxtFilterOUs`)
Located above the treeview, the OU filter allows instant search across large directory trees:
* **As-You-Type Filtering**: Entering keywords (e.g. `Finance` or `Workstations`) executes `Filter-OUTreeNodes`.
* **Auto-Expansion**: Automatically expands all parent branches leading to matching OUs while dimming or collapsing non-matching branches.
* **Filter Reset**: Clear the search box to restore the default expanded tree view.

### Hierarchical Breadcrumb Bar (`PanelOUBreadcrumbs`)
Located directly above the child objects grid, the breadcrumb trail translates complex LDAP Distinguished Names into human-readable path buttons:
* **Canonical Path Parsing**: Deconstructs paths into clickable buttons (e.g. `corp.example.com` $\rightarrow$ `Corporate` $\rightarrow$ `Departments` $\rightarrow$ `IT`).
* **1-Click Navigation**: Clicking any segment in the breadcrumb trail immediately jumps to that parent OU, expands the tree, and displays its contents.

---

## 📍 "Locate in Directory Tree" Jump-To Navigation

Finding where an object resides within a deeply nested directory tree can be time-consuming. Active Directory Management Studio features universal tree locating:

1. Right-click any user, group, computer, or search result in:
   * **Users** DataGrid (`GridUsers`)
   * **Groups** DataGrid (`GridGroups`)
   * **Computers** DataGrid (`GridComputers`)
   * **Directory Search** Results (`GridSearchResults`)
   * **Directory Basket** (`GridBasket`)
   * **Raw Attribute Editor** (`GridRawAttributes`)
2. Select **"📍 Locate in Directory Tree"**.
3. The studio automatically:
   * Switches to the **Org. Units (OUs)** workspace.
   * Recursively expands every parent container node in `TreeOUs` down to the object's parent OU.
   * Selects and scrolls to the container node.
   * Queries child objects and highlights the specific target row in `GridOUObjects`.

---

## 🖱️ TreeOUs Context Menu Actions

Right-clicking any OU in `TreeOUs` provides comprehensive administrative actions:

| Context Menu Action | Hotkey | Operational Description |
| :--- | :--- | :--- |
| **"Use With..." Submenu** | -- | Pivots the OU object into the **ACL Browser**, **Raw Attribute Editor**, **Object Compare**, or **Detached Grid**. |
| **✏️ Rename OU (RDN)** | <kbd>F2</kbd> | Opens the RDN rename modal to rename the container's Relative Distinguished Name via `Rename-ADDirectoryObject`. |
| **📂 Move OU** | -- | Relocates the selected OU and all nested child objects under a different parent container. |
| **🛡️ Accidental Deletion Protection** | -- | Toggles the `ProtectedFromAccidentalDeletion` flag on or off. Updates the status badge immediately (Protected 🟢 vs. Unprotected 🟠). |
| **➕ New Sub-OU** | -- | Launches `OUDialog.xaml` pre-populated with the current OU as the parent container. |
| **📋 Copy Canonical Path** | -- | Copies the forward-slash path (e.g. `corp.example.com/Corporate/Departments/IT`) to the clipboard. |
| **📋 Copy Distinguished Name** | -- | Copies RFC 4514 DN to the clipboard. |
| **🗑️ Delete OU** | <kbd>Del</kbd> | Safely removes the OU container and child objects with two-stage verification. |

---

## 🎛️ Dynamic Column Chooser for OU Child Objects (`ColumnChooserDialog.xaml`)

The child objects table (`GridOUObjects`) supports full column customization:
1. Click **🎛️ Columns** on the OU toolbar.
2. Select desired attributes from the catalog:
   * `Name`, `ObjectClass`, `sAMAccountName`, `Description`, `StatusBadge`, `LastLogon`, `whenCreated`, `whenChanged`, `DistinguishedName`.
3. Use **⬆️ Move Up** and **⬇️ Move Down** to order columns logically.
4. Settings persist automatically in `config.json` under `GridColumns.OUObjects`.

---

## 🛡️ Safe OU Creation & Deletion Safeguards (`OUDialog.xaml`)

### Creating an Organizational Unit
1. Click **➕ New OU** on the OU toolbar or right-click any parent container.
2. Configure container parameters:
   * **Name**: Friendly name for the OU (e.g. `Contractors`).
   * **Parent Container**: Visual selector pre-selected to the active OU or domain root.
   * **Description**: Business purpose and administration notes.
   * **Protect from accidental deletion**: Checked by default. Applies a `Deny Everyone Delete` Access Control Entry to prevent administrative errors.
3. Click **Create OU**: The treeview refreshes and highlights the new container.

### Safe Deletion Safeguards
> [!CAUTION]
> Deleting an Organizational Unit removes the container and all nested child objects, permanently invalidating child object SIDs.

To prevent catastrophic directory outages:
1. **Domain Root Lock**: Deletion is permanently blocked if the selected node is the Domain Root or a system built-in container (`CN=Users`, `CN=Computers`, `CN=System`).
2. **Two-Stage Safety Modal**:
   * Evaluates whether the container contains child objects and displays the count.
   * Prompts the administrator with an explicit confirmation dialog displaying the OU Name, Distinguished Name, and warning banner.
3. **Automated Unprotection Step**:
   * If `ProtectedFromAccidentalDeletion` is active, the studio automatically executes an explicit unprotection step (`Set-ADOrganizationalUnit -ProtectedFromAccidentalDeletion $false`) before executing `Remove-ADOrganizationalUnit -Recursive`.
4. Directory trees, breadcrumbs, and dashboard statistics update in real time.

---

## 💡 Enterprise OU Design Best Practices

1. **Keep Hierarchies Shallow**: Limit nesting to 3–4 levels maximum. Deep structures complicate Group Policy inheritance, slow down client GPO processing, and increase troubleshooting overhead.
2. **Separate Workstations from Servers**: Place workstations and servers in separate OU branches to ensure that user desktop policies do not inadvertently apply to servers.
3. **Dedicated Staging & Inactive OUs**: Maintain dedicated containers for deprovisioned accounts (e.g. `OU=Disabled-Users`) where restrictive GPOs (e.g. disable network logons) apply automatically.
4. **Mandatory Production Protection**: Ensure that every production Organizational Unit has `ProtectedFromAccidentalDeletion` enabled.
