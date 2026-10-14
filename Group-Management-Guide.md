# Group Management Guide

Active Directory groups provide the structural foundation for access control boundaries, identity governance, resource delegation, and enterprise communication. Active Directory Management Studio delivers comprehensive lifecycle management for groups, featuring recursive nesting engines, forensic change tracking, circular reference scanners, and interactive member management.

---

## 🛡️ Enterprise Group Scopes & the AGDLP Model

Active Directory distinguishes between two **Group Categories** and three **Group Scopes**:

```mermaid
flowchart TD
    subgraph Categories ["Group Categories"]
        Sec["🔒 Security Groups<br/>Assign access rights on ACLs + Email distribution"]
        Dist["✉️ Distribution Groups<br/>Exchange &amp; Outlook mailing lists only (No SID on ACLs)"]
    end

    subgraph Scopes ["Group Scopes (AGDLP Model)"]
        A["👤 User Accounts (A)"] --> G["🌐 Global Groups (G)<br/>Represents business roles (e.g. 'Finance-Analysts')"]
        G --> DL["🏢 Domain Local Groups (DL)<br/>Represents resource permissions (e.g. 'Share-Finance-Modify')"]
        DL --> P["📂 Permissions (P)<br/>NTFS, Share, Printer, or Delegated ACL"]

        U["🌍 Universal Groups (U)<br/>Forest-wide roles replicated in Global Catalog (GC)"]
        G -.-> U
        U -.-> DL
    end
```

### Group Scopes Breakdown
1. **Global Groups (G)**:
   * **Membership**: Can only contain accounts and global groups from the *same* domain.
   * **Scope of Access**: Can be granted permissions in *any* domain in the forest or trusting domains.
   * **Best Practice**: Used to group user accounts with similar business functions or job duties (e.g. `G_Marketing_Specialists`).
2. **Domain Local Groups (DL)**:
   * **Membership**: Can contain accounts, global groups, and universal groups from *any* trusted domain, plus other domain local groups from the *same* domain.
   * **Scope of Access**: Can only be granted permissions to resources in the *local* domain hosting the group.
   * **Best Practice**: Used to define resource access rules (e.g. `DL_FileShare_Engineering_ReadWrite`).
3. **Universal Groups (U)**:
   * **Membership**: Can contain accounts and other universal/global groups from *any* domain in the forest.
   * **Replication**: Membership roster is replicated to all Global Catalog (GC) servers across the forest.
   * **Best Practice**: Used for cross-domain roles (e.g. `U_Global_Executive_Committee`).

---

## ⚡ Transitive / Nested Group Membership Resolution (OID `1.2.840.113556.1.4.1941`)

In complex enterprise hierarchies, permissions are frequently assigned via deeply nested group chains (e.g. `User ➔ Team Group ➔ Department Group ➔ Resource Group`). Standard LDAP queries return only direct group memberships (`memberOf`), leading to incomplete security assessments.

### Server-Side Recursive Chain Rule
The studio implements Active Directory's server-side recursive matching rule OID `1.2.840.113556.1.4.1941` (`LDAP_MATCHING_RULE_IN_CHAIN`):

```ldap
(&(objectCategory=person)(objectClass=user)(memberOf:1.2.840.113556.1.4.1941:=CN=IT-Admins,OU=Groups,DC=corp,DC=example,DC=com))
```

### Direct vs. Transitive UI Toggle
* On the **Groups** panel (`PanelGroups`) and within the **Manage Members** dialog (`MemberDialog.xaml`), toggle between:
  * **Direct**: Displays only immediate, first-level group members or parent groups.
  * **Transitive (Recursive)**: Leverages `Get-ADTransitiveGroupMembers` (with in-memory Breadth-First Search fallback) to expand the full recursive roster, enumerating every user who inherits membership through intermediary groups.

---

## 👥 Interactive Group Member Manager (`MemberDialog.xaml`)

Double-clicking any group in `GridGroups` or selecting a group and clicking **👥 Manage Members** launches the dual-pane membership editor:

```
+-----------------------------------------------------------------------------------------+
| Group Membership Manager - G_IT_Admins (CN=G_IT_Admins,OU=Groups,DC=corp,DC=local)     |
+-----------------------------------------------------------------------------------------+
| ADD NEW MEMBER (Search Directory)        | CURRENT MEMBERS (4 Members) [Direct (•) Transitive ( )] |
| [ 🔍 carlos                            ] | • Administrator (Builtin\Administrator) [user]      |
|                                          | • Carlos Perez (cperez) [user]                      |
| Search Results:                          | • Mark Stewart (mstewart) [user]                    |
| +--------------------------------------+ | • Sarah Jenkins (sjenkins) [user]                   |
| | Carlos Perez (cperez) • IT Dept [✓]  | |                                                     |
| | Daniel Vance (dvance) • IT Dept [✓]  | |                                                     |
| | Elena Rodriguez (erodriguez)    [✓]  | |                                                     |
| +--------------------------------------+ |                                                     |
| [ ➕ Add to Group                     ] | [ 🗑️ Remove Selected Member                         ] |
+-----------------------------------------------------------------------------------------+
| Status: Carlos Perez added to G_IT_Admins successfully.                       [ Done ]  |
+-----------------------------------------------------------------------------------------+
```

### Real-Time Membership Workflows
1. **Search & Add Principals**:
   * Type any portion of a display name, username, or email in `TxtMemberSearch`.
   * Live search queries the directory as you type or upon pressing <kbd>Enter</kbd>.
   * Selecting a candidate and clicking **➕ Add to Group** executes `Add-ADGroupMember` and updates the member count immediately.
2. **Remove Members Safely**:
   * Select one or more members from the right-hand list.
   * Click **🗑️ Remove Member**: A safety prompt confirms the action before executing `Remove-ADGroupMember`.
3. **Real-Time Transitive Inspection**:
   * Switch the toggle from **Direct** to **Transitive** to see all indirect members highlighted with an inheritance badge.

---

## 🎛️ Dynamic Column Chooser for Groups Grid (`ColumnChooserDialog.xaml`)

Customize the columns displayed in the primary groups table (`GridGroups`):
1. Click **🎛️ Columns** or right-click the table header.
2. Select desired attributes from the comprehensive group property catalog:
   * Identity: `Name`, `sAMAccountName`, `Description`, `OUPath`.
   * Type & Scope: `GroupCategory` (Security / Distribution), `GroupScope` (Global, Universal, Domain Local).
   * Telemetry: `MemberCount`, `whenCreated`, `whenChanged`, `SID`, `distinguishedName`, `managedBy`.
3. Reorder columns using **⬆️ Move Up** and **⬇️ Move Down**.
4. Settings are persisted to `config.json` under `GridColumns.Groups` and reloaded automatically.

---

## 🔄 Circular Group Nesting Detection & Group Lineage

Circular group nesting occurs when groups are nested in an infinite loop (e.g. `Group A ➔ Group B ➔ Group C ➔ Group A`). This corrupts access tokens, degrades domain controller performance, causes Kerberos PAC token bloat, and triggers LSASS CPU spikes.

### Circular Reference Scanner (`Find-CircularGroupReferences`)
Under **Diagnostics Toolbox** > **Circular Groups**:
* Executes a Depth-First Search (DFS) graph cycle detection algorithm across all domain groups using three-color node tracking (White = Unvisited, Gray = In Progress, Black = Done).
* Generates a forensic findings report detailing:
  * **Root & Culprit Group**: The originating and terminating group nodes.
  * **Cycle Path**: The complete traversal sequence (e.g. `Desktop-Tier1 ➔ IT-Leads ➔ Regional-Escalations ➔ Desktop-Tier1`).
  * **Loop Length & Recursion Depth**: Number of hops in the cyclic path.
  * **Actionable Remediation**: Exact member link to sever to break the loop.

### Group Lineage Visualizer (`Get-ADGroupLineage`)
When evaluating why a user holds access to a sensitive group, enter the username and target group name:
* Traces the multi-hop inheritance chain from the user through every intermediate parent group.
* Displays step-by-step breadcrumbs (e.g. `john.doe ➔ Tier1-Helpdesk ➔ Server-Operators ➔ Remote-Desktop-Users`).
* Identifies whether the membership is direct, single-hop nested, or multi-tier nested.

---

## ⚖️ Group Membership Comparison & Group Changes Tracker

### Side-by-Side User Group Diff (`Compare-ADUserGroupMemberships`)
Navigate to **Diagnostics Toolbox** > **Group Compare**:
* Enter two usernames (`UserA` and `UserB`) and click **Compare Memberships**.
* The reconciliation engine evaluates direct and recursive memberships side-by-side:
  * 🟢 **Matching (Both Users)**: Groups shared by both accounts.
  * 🔵 **Only in User A**: Groups assigned to User A but missing from User B.
  * 🔴 **Only in User B**: Groups assigned to User B but missing from User A.
* Summary KPI cards display Total Groups, Common Count, and Unique Counts.
* Export the diff matrix to CSV for audit and role-matching documentation.

```
+-----------------------------------------------------------------------------------+
| Group Name                | User A (jdoe) | User B (asmith) | Reconciliation Status |
+---------------------------+---------------+-----------------+---------------------+
| Domain Users              |      [✓]      |       [✓]       | 🟢 Matching (Both)   |
| VPN-Remote-Access         |      [✓]      |       [✓]       | 🟢 Matching (Both)   |
| Tier2-Server-Admins       |      [✓]      |       [ ]       | 🔵 Only in User A   |
| Workstation-Admins        |      [ ]      |       [✓]       | 🔴 Only in User B   |
+-----------------------------------------------------------------------------------+
```

### Forensic Group Changes Tracker (`Find-ADUserGroupChanges`)
When auditing security incidents, standard Windows Security Event Logs (Event ID 4728/4729) are frequently overwritten due to high event velocity.
* Analyzes Active Directory replication metadata (`msDS-ReplValueMetaData`) across domain groups.
* Recovers historical membership additions and removals without relying on Event Log retention:
  * **Operation**: Added or Removed.
  * **Timestamp**: Exact UTC time of the change.
  * **Originating DC**: Domain Controller where the change was authored.
  * **Originating USN**: Update Sequence Number for chronological ordering.
  * **Metadata Version**: Revision count indicating frequency of changes.

---

## ➕ Creating, Editing, and Deleting Groups

### Creating a New Group
1. Click **➕ New Group** on the toolbar.
2. Specify the parameters:
   * **Group Name**: Display name in directory trees (e.g. `G_Finance_Managers`).
   * **SamAccountName**: Pre-Windows 2000 logon name (auto-mirrored from Name).
   * **Description**: Detailed business purpose of the group.
   * **Scope**: Global, Universal, or Domain Local.
   * **Category**: Security or Distribution.
   * **Target OU**: Destination container in the directory tree.
3. Click **Save Group**: The studio creates the object via `New-ADGroup` or ADSI directory protocols.

### Deleting Groups Safely
1. Select the group and click **🗑️ Delete Group**.
2. A safety confirmation modal displays the Group Name, SamAccountName, Distinguished Name, and member count.
3. Confirming executes `Remove-ADGroup`.

> [!NOTE]
> Deleting an Active Directory group removes the group object and its SID from resource ACLs. It does not alter or delete the user accounts that were members of that group.

---

## 📤 Exporting Group Rosters

Click **📤 Export** on the Groups toolbar:
* **CSV Export**: Standard comma or semicolon-delimited file containing group metadata (`Name`, `SamAccountName`, `GroupCategory`, `GroupScope`, `MemberCount`, `OUPath`).
* **JSON Export**: Structured array of group objects with embedded member lists.
* **RFC 2849 LDIF Export**: Directory interchange format records ready for schema migration or staging.
* **Transitive Member Export**: Export complete expanded rosters for compliance auditing.
