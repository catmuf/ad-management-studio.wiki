# Group Management Guide

Active Directory groups allow administrators to assign access permissions, manage security boundaries, and distribute email communications across an enterprise.

---

## 🛡️ Understanding Group Types & Scopes

Active Directory supports two **Group Categories** and three **Group Scopes**:

```mermaid
graph TD
    subgraph Categories ["Group Types / Categories"]
        Sec["🔒 Security Groups<br/>Assign permissions to resources + email distribution"]
        Dist["✉️ Distribution Groups<br/>Email distribution lists only (Exchange / Outlook)"]
    end

    subgraph Scopes ["Group Scopes (AGDLP Model)"]
        GG["🌐 Global (Global Group)<br/>Contains users from the same domain.<br/>Used to represent job roles (e.g. 'Finance Staff')"]
        UG["🌍 Universal (Universal Group)<br/>Can contain accounts &amp; groups from any domain in the forest.<br/>Replicated in Global Catalog."]
        DLG["🏢 Domain Local (Resource Group)<br/>Contains Global Groups.<br/>Assigned direct ACL permissions to folders, printers, shares."]
    end

    GG --> DLG
    DLG --> Permissions["File Shares, NTFS Permissions, Printers"]
```

### The AGDLP Best Practice
* **A**ccounts go into...
* **G**lobal Groups (representing business roles), which go into...
* **D**omain **L**ocal Groups (representing resource access permissions: Read, Modify, Full Control), which receive...
* **P**ermissions on the resource ACL.

---

## 🔍 Browsing and Searching Groups

The Groups tab provides dedicated controls to organize and inspect groups:

1. **Search Box**:
   * Searches by Group Name, Pre-Windows 2000 Name (`SamAccountName`), and Description.
2. **Category Filter**:
   * **All Categories**
   * **Security Only**
   * **Distribution Only**
3. **Scope Filter**:
   * **All Scopes**
   * **Global**
   * **Universal**
   * **Domain Local**

---

## ➕ Creating a Group

1. Click **➕ New Group** on the Groups toolbar.
2. Fill in the group properties:
   * **Group Name**: Name displayed in directory trees (e.g., `G_Finance_Users`).
   * **SamAccountName**: Pre-Windows 2000 identifier (auto-mirrored from Name).
   * **Description**: Purpose or resource represented by the group.
   * **Scope**: Radio buttons for *Global*, *Universal*, or *Domain Local*.
   * **Type**: Radio buttons for *Security* or *Distribution*.
   * **Target OU**: Destination container for the group object.
3. Click **Save Group**.

---

## 👥 Managing Group Members

Click **👥 Manage Members** on any selected group to open the interactive two-pane membership manager:

```mermaid
graph LR
    subgraph Dlg ["👥 Group Membership Manager: G_IT_Admins"]
        subgraph LeftPane ["🔍 Directory Search &amp; Add"]
            SearchInput["Search: 'carlos'"] --> ResultList["Carlos Perez (cperez)<br/>Daniel Vance (dvance)<br/>Elena Rodriguez (erodriguez)"]
            ResultList --> AddBtn["➕ Add to Group"]
        end

        AddBtn ==>|"Add-ADGroupMember"| RightPane

        subgraph RightPane ["📋 Current Group Members (4)"]
            Members["• Administrator (Builtin)<br/>• Carlos Perez (cperez)<br/>• Mark Stewart (mstewart)<br/>• Sarah Jenkins (sjenkins)"]
            Members --> RemoveBtn["🗑️ Remove Member"]
        end
    end
```

### Adding a Member
1. Type a name, username, or keyword in the left-hand search box and click **Search** (or press <kbd>Enter</kbd>).
2. Select the desired user from the search results.
3. Click **➕ Add to Group**. The user is immediately committed to the group via `Add-ADGroupMember`.

### Removing a Member
1. Select the member from the right-hand **Current Members** list.
2. Click **🗑️ Remove Member**.
3. A confirmation prompt prevents accidental removal. Confirm to execute `Remove-ADGroupMember`.

---

## 🗑️ Deleting a Group

1. Select the group and click **🗑️ Delete Group**.
2. A safety dialog prompts for confirmation showing the group name and Distinguished Name.
3. Confirming removes the group object from Active Directory.

> [!NOTE]
> Deleting a group does not delete the user accounts that were members of that group.

---

## 📤 Exporting Groups to CSV

Click **📤 Export CSV** on the Groups toolbar to export all groups or filtered results:
* Output columns: `Name`, `SamAccountName`, `GroupCategory`, `GroupScope`, `MemberCount`, `Description`, `OUPath`, `DistinguishedName`.
