# Organizational Units (OUs) Guide

An **Organizational Unit (OU)** is a subdivision container within Active Directory used to organize accounts, groups, computers, and other OUs. OUs are essential for applying **Group Policy Objects (GPOs)** and delegating administrative authority.

---

## 🌲 Enterprise OU Structure Example

```mermaid
graph TD
    DomainRoot["🏢 Domain Root (corp.example.com)"] --> Corp["📁 Corporate"]
    DomainRoot --> DC["📁 Domain Controllers"]
    
    Corp --> Admin["📁 Administration<br/>(Admins &amp; Privileged Roles)"]
    Corp --> Dep["📁 Departments"]
    Corp --> Comp["📁 Workstations &amp; Laptops"]
    Corp --> Srv["📁 Member Servers"]
    Corp --> Disabled["📁 Disabled Accounts<br/>(Inactive Users)"]

    Dep --> HR["📁 Human Resources"]
    Dep --> Finance["📁 Finance &amp; Accounting"]
    Dep --> IT["📁 Information Technology"]
    Dep --> Operations["📁 Operations"]
```

---

## 📂 Exploring the Directory Tree

Under the **Org. Units (OUs)** sidebar tab, you will find a split-pane layout:

```mermaid
graph LR
    subgraph OUView ["📁 Organizational Units View (Split-Pane)"]
        subgraph TreePane ["Directory Tree Explorer"]
            direction TB
            Root["🏢 corp.example.com (Root)"]
            Root --> DC["📁 Domain Controllers"]
            Root --> Corp["📁 Corporate"]
            Corp --> Dept["📁 Departments"]
            Dept --> HR["📁 Human Resources"]
            Dept --> IT["📁 Information Technology (Selected)"]
            Dept --> Fin["📁 Finance"]
        end

        IT ==>|"Click to Inspect"| DetailPane

        subgraph DetailPane ["Selected OU Inspector"]
            direction TB
            OUInfo["<b>OU:</b> OU=Information Technology,OU=Departments<br/><b>Protection:</b> 🟢 Protected from accidental deletion<br/><b>Description:</b> Primary IT department staff and groups"]
            
            subgraph TableContents ["Users &amp; Groups in this OU"]
                O1["👤 User: Carlos Perez (cperez)"]
                O2["👤 User: Daniel Vance (dvance)"]
                O3["🛡️ Group: G_IT_Admins"]
            end
            
            OUInfo --> TableContents
        end
    end
```

### TreeView Features
* **Live Hierarchy**: Automatically queries all OUs from the domain root down to deeply nested child OUs using canonical paths.
* **Instant Object Inspection**: Clicking on any OU in the tree automatically loads all user accounts and groups contained directly inside that OU into the right-hand inspection table.
* **Accidental Deletion Indicator**: Shows whether the OU is protected against accidental deletion (*Protected* in green, *Unprotected* in orange).

---

## ➕ Creating an Organizational Unit

1. Click **➕ New OU** on the OU toolbar (or on the Dashboard).
2. Configure the OU attributes:
   * **Organizational Unit Name**: Name of the container (e.g., `Contractors`).
   * **Parent Container / OU**: Dropdown listing all available containers. Select the parent OU (or the *Domain Root* for a top-level container).
   * **Description**: Optional organizational notes.
   * **Protect from accidental deletion**: Checked by default. This sets the Active Directory security flag preventing accidental deletion via scripts or admin error.
3. Click **Create OU**. The directory tree automatically refreshes and displays the new OU in its proper hierarchy.

---

## 🗑️ Deleting an Organizational Unit

> [!CAUTION]
> Deleting an OU will delete the container and can affect all child objects within it.

Active Directory flags OUs with `ProtectedFromAccidentalDeletion` by default to prevent catastrophic data loss.

When you select an OU and click **🗑️ Delete OU**:
1. If the selected node is the Domain Root, the action is blocked.
2. A confirmation prompt displays the OU Name, Distinguished Name, and a warning that all child objects will be removed.
3. When confirmed, Active Directory Management Studio automatically unprotects the object and calls `Remove-ADOrganizationalUnit -Recursive` cleanly.
4. The directory tree and dashboard metrics update immediately.

---

## 💡 Best Practices for OU Design

1. **Keep Hierarchies Shallow**: Deep nesting (more than 3–4 levels) makes Group Policy troubleshooting complex.
2. **Dedicated Inactive / Disabled OU**: Move deprovisioned users to a `Disabled Accounts` OU with strict policy restrictions before final archiving.
3. **Always Protect Production OUs**: Keep *Protect container from accidental deletion* enabled for all business-critical OUs.
