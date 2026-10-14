# Object Compare & LDIF Studio Guide

Active Directory Management Studio provides two powerful tools for inspecting directory discrepancies and executing scripted batch modifications: the **Object Compare & Diff Engine** and the **RFC 2849 LDIF Studio**.

---

## ⚖️ 1. Object Compare & Diff Engine

The **Object Compare** tool reconciles differences between any two directory objects (Users, Computers, Groups, or OUs). It is essential for verifying onboarding templates, auditing domain controller replication drift, and forensic change investigations.

```mermaid
flowchart LR
    ObjA["Object A<br/>(e.g. Master Template User)"] --> Engine["⚖️ Diff Reconciliation Engine<br/>(Compare-ADObjects)"]
    ObjB["Object B<br/>(e.g. Newly Provisioned User)"] --> Engine

    Engine --> DiffGrid["Reconciliation DataGrid<br/>Status Badges &amp; Aligned Values"]
    DiffGrid --> Filter["Toggle 'Show Differences Only'"]
    DiffGrid --> ValueDiff["Double-Click Row<br/>CompareValuesDialog.xaml"]
    DiffGrid --> Export["Export Drift Manifest to CSV"]
```

### Reconciliation Status Badges
* 🟢 **Identical**: Attribute is present on both objects with identical string or binary values.
* 🟡 **Different**: Attribute is present on both objects, but values diverge (e.g. differing department codes or group memberships).
* 🔴 **Only in Object A**: Attribute is populated on Object A, but null or absent on Object B.
* 🔵 **Only in Object B**: Attribute is populated on Object B, but null or absent on Object A.

### Isolating Configuration Drift
* **Show Differences Only**: Checking this box instantly hides all matching attributes, isolating configuration drift for quick review.
* **Export Diff to CSV**: Produces an audit-ready manifest containing Attribute Name, Object A Value, Object B Value, and Reconciliation Status.

---

## 🔍 Side-by-Side Value Diff Modal (`CompareValuesDialog.xaml`)

When comparing complex attributes (such as multi-valued arrays, raw SDDL security descriptors, JSON payloads, or multi-line address blocks), simple single-line tables are insufficient.

Double-clicking any attribute row in the Compare grid opens the **Compare Values Dialog**:

```
+-----------------------------------------------------------------------------------------+
| ⚖️ Side-by-Side Value & Attribute Diff Inspector               [ ⚖️ Compare ] [ Close ]   |
+-----------------------------------------------------------------------------------------+
| OBJECT A: CN=Template-User,OU=HQ...     | OBJECT B: CN=New-User,OU=HQ...                 |
| MemberOf:                               | MemberOf:                                      |
| • CN=Domain Users,CN=Users,DC=corp      | • CN=Domain Users,CN=Users,DC=corp             |
| • CN=VPN-Access,OU=Groups,DC=corp       | • CN=VPN-Access,OU=Groups,DC=corp              |
| • CN=Finance-Auditors,OU=Groups,DC=corp |                                                |
| • CN=HQ-Floor2,OU=Groups,DC=corp        | • CN=HQ-Floor3,OU=Groups,DC=corp               |
+-----------------------------------------------------------------------------------------+
| LINE-BY-LINE RECONCILIATION DIFFERENCES:                                                |
| [Line 3] Removed: CN=Finance-Auditors,OU=Groups,DC=corp (Present only in Object A)      |
| [Line 4] Modified: CN=HQ-Floor2 -> CN=HQ-Floor3                                         |
+-----------------------------------------------------------------------------------------+
```

### Modal Features
* **Dual Expanded Text Editors**: Side-by-side text boxes displaying the full raw or decoded values of Object A and Object B.
* **Synchronized Scrolling**: Scrolling through one payload automatically mirrors the scroll position of the other.
* **Line-by-Line Token Highlighting**: Identifies added lines, missing entries, and inline substring changes.
* **Clipboard & File Dumps**: Copy individual values or save both payloads to temporary files for external diff tools (e.g. WinMerge, VS Code).

---

## 📜 2. RFC 2849 LDIF Studio

The **LDIF Studio** (`NavLdifStudio` / `PanelLdifStudio`) allows directory engineers to author, validate, simulate, and execute standard LDAP Data Interchange Format scripts.

```mermaid
flowchart TD
    Editor["Author or Load Script in TxtLdifEditor<br/>(or Generate via BtnLdifDiffGen)"] --> Outline["Record Outline Tree Navigator<br/>(ListLdifRecords)"]
    Outline --> Jump["1-Click Record Jumping"]

    Editor --> DryRun["Stage 1: Click 'Validate / Dry-Run'<br/>(Test-LdifSyntax &amp; Schema Simulation)"]
    DryRun --> Errors{"Syntax or Schema Errors?"}
    Errors -->|"Errors Found"| Fix["Highlight Line &amp; Display Error in TxtLdifLog"]
    Fix --> Editor

    Errors -->|"Syntax Valid"| Review["Dry-Run Transaction Preview"]
    Review --> Live["Stage 2: Click 'Execute LDIF Live'"]
    Live --> Confirm{"SysAdmin Safety Confirmation"}
    Confirm -->|"Confirmed"| Commit["Commit Live LDAP Modifications<br/>Real-Time Timestamped Log"]
```

---

## 🧭 LDIF Document Record Outline Tree / Navigator

For large LDIF migration scripts containing hundreds of records, scrolling through thousands of lines of text is inefficient. The LDIF Studio features a dedicated **Document Record Outline Pane** (`ListLdifRecords`):

* **Real-Time Directive Parsing (`Update-LdifOutline`)**: As you type or load a file, the background parser scans for RFC 2849 `dn:` headers and directive markers (`changetype: add`, `modify`, `delete`, `modrdn`).
* **Interactive Navigation**: The outline tree displays each record with its target RDN and operation badge (`[ADD]`, `[MOD]`, `[DEL]`, `[RDN]`).
* **1-Click Line Jumping**: Clicking any entry in the outline immediately scrolls `TxtLdifEditor` to the exact line number of that record and places the cursor at the `dn:` header.
* **Outline Filter (`TxtFilterLdifRecords`)**: Quick-filter the outline list by DN keyword, user logon, or operation type.

---

## 🛡️ Two-Stage Safety Model: Dry-Run Simulation

Executing LDIF scripts directly against production directory controllers can result in mass data corruption or broken ACLs if a single directive is malformed. The studio enforces a two-stage safety model:

### Stage 1: Line-by-Line Syntax Validation & Dry-Run Simulation
Clicking **🔍 Validate / Dry-Run** (`BtnLdifDryRun`) executes `Test-LdifSyntax`:
* **RFC 2849 Header Verification**: Ensures every record starts with a valid `dn:` header and is separated by blank lines.
* **Directive Integrity**: Validates `changetype:` keywords (`add`, `modify`, `delete`, `modrdn`, `moddn`).
* **Attribute Operation Checking**: Verifies that `modify` records contain proper `replace:`, `add:`, or `delete:` directives terminated by single dash lines (`-`).
* **Line Number Error Reporting**: If a syntax error is discovered, the exact line number and rule violation are reported in `TxtLdifLog`.
* **Schema Simulation**: Checks candidate attributes against the directory schema to verify attribute existence without modifying live objects.

### Stage 2: Live Execution with Confirmation
Only after Stage 1 reports 0 errors can an operator click **⚡ Execute LDIF Live** (`BtnLdifExecute`):
1. A safety dialog displays the total record count, operation breakdown (Adds, Modifies, Deletes), and target directory endpoint.
2. Upon confirmation, atomic LDAP modifications are executed against the domain controller.
3. A real-time transaction log outputs each operation with microsecond timestamps and status codes.

---

## 📝 Line-by-Line Syntax Validator & LDIF Diff Generator

### LDIF Diff Generator (`New-LdifChangeScript`)
When planning directory migrations, administrators can generate compliant RFC 2849 change scripts automatically by comparing an original object with a modified state.

Clicking **📝 Generate LDIF Diff** (`BtnLdifDiffGen`):
1. Evaluates modified, added, and removed attributes between the baseline and updated object.
2. Generates standard RFC 2849 `changetype: modify` scripts formatted with proper directive blocks:

```ldif
dn: CN=John Doe,OU=Users,DC=corp,DC=example,DC=com
changetype: modify
replace: title
title: Principal Systems Architect
-
replace: department
department: Global Infrastructure & Security
-
delete: telephoneNumber
-
add: proxyAddresses
proxyAddresses: smtp:jdoe@corp.example.com
proxyAddresses: SMTP:john.doe@corp.example.com
-
```

---

## 💻 Headless LDIF Execution via CLI

For automated deployments, CI/CD pipelines, and scheduled directory transformations, the studio includes a headless command-line automation engine (`tools/ad-studio-cli.ps1` and `Export-ADToolCli.ps1`):

### Dry-Run Simulation via CLI
```powershell
# Simulate and validate LDIF script without applying changes
.\tools\ad-studio-cli.ps1 -ImportLDIF -InFile "C:\Scripts\bulk_departments.ldif" -DryRun
```

### Live Script Execution via CLI
```powershell
# Execute live directory modifications with transaction logging
.\tools\ad-studio-cli.ps1 -ImportLDIF -InFile "C:\Scripts\bulk_departments.ldif" -Verbose
```

### Headless Batch Export to LDIF
```powershell
# Export all active directory users in an OU to RFC 2849 LDIF format
.\Export-ADToolCli.ps1 -Format LDIF -SearchBase "OU=Users,DC=corp,DC=example,DC=com" -Filter "(objectClass=user)" -FilePath "C:\Exports\users.ldif"
```
