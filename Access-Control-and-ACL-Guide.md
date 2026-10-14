# Active Directory Access Control & ACL Guide
### Deep Security Descriptor Analysis, Effective Permissions, AdminSDHolder & Delegation Auditing

Active Directory Management Studio provides a comprehensive Access Control and Security Descriptor (ACL) diagnostic suite. Built to achieve complete feature parity with specialized tools such as **NetTools** and **Softerra LDAP Administrator**, the platform delivers deep visibility into Active Directory security descriptors (`nTSecurityDescriptor`), canonical Access Control Entry (ACE) ordering, resultant effective permissions, AdminSDHolder orphan lifecycle remediation, and domain-wide trustee rights discovery.

---

## 1. Active Directory Access Control Architecture

The Windows Active Directory security model relies on security descriptors attached to every directory object in the `nTSecurityDescriptor` attribute.

```mermaid
graph TD
    User["Security Principal / Trustee<br/>(User, Group, Computer, SID)"] --> Auth["Kerberos / NTLM Authentication"]
    Auth --> Token["Access Token<br/>- Primary SID<br/>- Group SIDs (Direct &amp; Nested)<br/>- Privileges &amp; Restricted SIDs"]
    
    subgraph SecDesc ["Active Directory Security Descriptor (nTSecurityDescriptor)"]
        Owner["Owner SID (O:)"]
        Group["Primary Group SID (G:)"]
        DACL["Discretionary ACL (D:)<br/>Controls Access Permissions"]
        SACL["System Access ACL (S:)<br/>Controls Auditing &amp; Alarms"]
    end
    
    Token --> Eval["Security Reference Monitor (SRM)<br/>&amp; Get-ADEffectivePermissions Engine"]
    DACL --> Eval
    Eval --> Decision{"Access Check<br/>Canonical Evaluation"}
    Decision -- "Explicit Deny Found" --> Denied["⛔ ACCESS DENIED"]
    Decision -- "Matching Allow Found" --> Granted["✅ ACCESS GRANTED"]
    Decision -- "No Matching ACE" --> Implicit["⛔ IMPLICIT DENY"]
```

### Security Descriptor Anatomy & SDDL Syntax

Active Directory stores security descriptors in binary format, which translates into **Security Descriptor Definition Language (SDDL)** strings per RFC 4523 and Microsoft specifications:

$$\text{SDDL} = \text{O:Owner\_SID} \; \text{G:Group\_SID} \; \text{D:Dacl\_Flags}(\text{ACE}_1)(\text{ACE}_2)\dots \; \text{S:Sacl\_Flags}(\text{ACE}_1)\dots$$

#### SDDL Header Components

* **`O:` (Owner)**: Trustee SID holding ownership rights. In Active Directory, owners implicitly have `READ_CONTROL` and `WRITE_DAC` permissions.
* **`G:` (Primary Group)**: Primary group SID (historical POSIX compatibility).
* **`D:` (Discretionary Access Control List - DACL)**: Determines which trustees are granted or denied permissions.
  * `P` (`SE_DACL_PROTECTED`): Inheritance is **blocked**; descendant objects do not inherit permissions from parent containers.
  * `AI` (`SE_DACL_AUTO_INHERITED`): Permissions are automatically inherited from parent containers.
  * `AR` (`SE_DACL_AUTO_INHERIT_REQ`): Child objects require inheritance auto-propagation.
* **`S:` (System Access Control List - SACL)**: Specifies security audit events generated when operations succeed or fail.

#### Individual ACE Anatomy

Each ACE enclosed in parentheses adheres to the standard 6-field format:

```text
(AceType;AceFlags;Rights;ObjectType;InheritedObjectType;TrusteeSid)
```

| Field Index | Field Name | Description & Key Values |
| :--- | :--- | :--- |
| **0** | **AceType** | `A` (Access Allowed), `D` (Access Denied), `OA` (Object Allowed), `OD` (Object Denied), `AU` (System Audit), `AL` (System Alarm). |
| **1** | **AceFlags** | `CI` (Container Inherit), `OI` (Object Inherit), `NP` (No Propagate), `IO` (Inherit Only), `ID` (Inherited from Parent), `SA` (Successful Access Audit), `FA` (Failed Access Audit). |
| **2** | **Rights Mask** | Permission bitmask expressed as SDDL abbreviations (e.g. `GA`, `RPWP`, `CCDC`, `CR`, `WD`, `WO`). |
| **3** | **ObjectType** | GUID of specific attribute, property set, or extended right (e.g., `00299570-246d-11d0-a768-00aa006e0529` for Reset Password). |
| **4** | **InheritedObjectType** | Schema GUID of the descendant child object class that can inherit this ACE (e.g., User, Computer, Group). |
| **5** | **Trustee** | String SID (e.g. `S-1-5-21-...`) or well-known token abbreviation (`DA`, `EA`, `BA`, `AU`, `WD`, `SY`, `PS`). |

### Active Directory Rights & Permissions Bitmask

Active Directory extends standard Win32 file system access masks with directory-specific rights:

| SDDL Code | Access Mask Hex | Friendly Right Name | Operational Description |
| :--- | :--- | :--- | :--- |
| `GA` / `FA` | `0x10000000` | **Full Control (Generic All)** | Grants all standard, generic, and directory-specific rights. |
| `GR` | `0x80000000` | **Generic Read** | Read all object attributes, permissions, and list contents. |
| `GW` | `0x40000000` | **Generic Write** | Write all validated properties and add/remove child objects. |
| `CC` | `0x00000001` | **Create Child** | Create child objects within the container (scoped by ObjectType). |
| `DC` | `0x00000002` | **Delete Child** | Delete child objects within the container. |
| `LC` | `0x00000004` | **List Contents** | Enumerate children within the organizational unit or container. |
| `SW` | `0x00000008` | **Self-Write / Validated Write**| Perform validated writes (e.g., adding self to group membership). |
| `RP` | `0x00000010` | **Read Property** | Read specified attribute or all attributes if ObjectType is blank. |
| `WP` | `0x00000020` | **Write Property** | Write specified attribute or all attributes if ObjectType is blank. |
| `DT` | `0x00000040` | **Delete Subtree** | Delete the object and all of its subordinate child objects. |
| `LO` | `0x00000080` | **List Object** | Detect existence of object when List Contents is restricted. |
| `CR` | `0x00000100` | **Control Access (Extended Right)**| Execute special operations (Reset Password, DCSync, Send-As). |
| `RC` | `0x00020000` | **Read Permissions (Read DAC)**| Read the security descriptor DACL and owner. |
| `WD` | `0x00040000` | **Modify Permissions (Write DAC)**| Modify the security descriptor DACL (High Privilege). |
| `WO` | `0x00080000` | **Take Ownership (Write Owner)**| Take ownership of the Active Directory object. |

---

## 2. Interactive ACL Browser Dialog (`AclBrowserDialog.xaml`)

The **ACL Browser Dialog** is a specialized diagnostic modal window designed for rapid access control auditing.

```
+---------------------------------------------------------------------------------------------------+
| 🛡️ Active Directory Access Control & Permissions Browser                                   - [X]  |
+---------------------------------------------------------------------------------------------------+
| Target Object: CN=Finance-OU-Admins,OU=Groups,DC=corp,DC=local                                    |
| Class: group | AdminCount: 0 | Status: [ Inherited from OU=Groups (DACL Enabled) ]                |
+---------------------------------------------------------------------------------------------------+
| Inspect Trustee: [ Domain Admins                                     ] [ ⚡ Calculate Effective ]  |
+---------------------------------------------------------------------------------------------------+
|  [ DACL (Permissions) ]   [ Effective Rights ]   [ SACL (Auditing) ]   [ SDDL String ]            |
| +-----------------------------------------------------------------------------------------------+ |
| | Type            Trustee             Permissions Granted                Inherited              | |
| |-----------------------------------------------------------------------------------------------| |
| | Access Allowed  Domain Admins       Full Control                       Explicitly Assigned    | |
| | Access Allowed  Enterprise Admins   Full Control                       Explicitly Assigned    | |
| | Access Allowed  Account Operators   Read Property, Write Property      Inherited from Parent  | |
| | Access Denied   Contractors-Group   Write Property (member)            Explicitly Assigned    | |
| | Access Allowed  Authenticated Users Read Permissions, List Contents    Inherited from Parent  | |
| +-----------------------------------------------------------------------------------------------+ |
| Color Legend: [ 🟥 Full Control / Deny ]  [ 🟪 Modify / Write ]  [ 🟩 Read Access ]               |
+---------------------------------------------------------------------------------------------------+
```

### Launching the ACL Browser
Administrators can launch the ACL Browser from any major workspace:
1. **User Management Grid (`GridUsers`)**: Right-click user $\rightarrow$ **"🛡️ Use With..."** $\rightarrow$ **"Check ACL / Effective Rights"**.
2. **Group Management Grid (`GridGroups`)**: Right-click group $\rightarrow$ **"🛡️ Use With..."** $\rightarrow$ **"Check Security Descriptor"**.
3. **Computer Management Grid (`GridComputers`)**: Right-click computer $\rightarrow$ **"🛡️ Use With..."** $\rightarrow$ **"Check Object ACL"**.
4. **Directory Search Results (`GridSearchResults`)**: Context menu $\rightarrow$ **"🛡️ Inspect Security Descriptor"**.
5. **Incident Scratchpad (`Ctrl+R` / `ResolverDialog.xaml`)**: Click **"🛡️ Check ACL"** on any resolved directory object.

### The Four Diagnostic Tabs

#### Tab 1: DACL (Permissions)
* Displays all parsed Discretionary Access Control Entries.
* **Color-Coded Privilege Badges**:
  * 🟥 **Red (`#D13438`)**: Full Control, Write DACL (Modify Permissions), Take Ownership, or any Access Denied ACE.
  * 🟪 **Purple (`#8E5AA5`)**: Write Property, Generic Write, Create Child, or Self-Write.
  * 🟩 **Green (`#107C41`)**: Read Property, List Contents, Generic Read, or Read Permissions.
* Identifies explicit vs. inherited ACEs with full propagation scope (`Container Inherit`, `Object Inherit`, `Inherit Only`, `No Propagate`).

#### Tab 2: Effective Rights Matrix
* Evaluates resultant permissions for any chosen trustee.
* Displays a summary banner indicating whether the trustee has Full Control, specific delegations, or read-only access.
* Detailed rights list breaking down permissions into functional categories: Basic Permissions, Attributes, Extended Rights, Child Objects, Validated Rights, and Property Sets.
* **Bidirectional Traceability**: Clicking an effective permission highlights the exact granting ACE in the DACL grid.

#### Tab 3: SACL (Auditing)
* Inspects System Access Control Entries tracking security auditing policies.
* Displays audit types (`System Audit`, `System Alarm`), monitored trustees, audited access operations (e.g. `Write Property`, `Delete`), and failure/success auditing flags.

#### Tab 4: Raw SDDL String
* Displays the complete normalized SDDL string for the object.
* Includes a **"📋 Copy SDDL to Clipboard"** button for exporting to documentation, change tickets, or security analysis scripts.

---

## 3. Effective Permissions Calculation Engine (`Get-ADEffectivePermissions`)

Calculating real effective permissions in Active Directory requires evaluating:
1. Direct trustee assignments.
2. Transitive and nested security group memberships.
3. Well-known universal security identifiers (e.g., `Authenticated Users` `S-1-5-11`, `Everyone` `S-1-1-0`).
4. Canonical ACE evaluation order.
5. Explicit Deny vs. Inherited Allow rules.

```mermaid
flowchart TD
    Start["Start Effective Rights Evaluation"] --> ResolveACL["Fetch Target Object ACL<br/>(ConvertFrom-ADSecurityDescriptorString)"]
    ResolveACL --> BuildToken["Resolve Trustee Token SIDs<br/>- User SID<br/>- Recursive Token Groups<br/>- Well-Known SIDs (AU, WD)"]
    
    subgraph Canonical ["Canonical ACE Order Evaluation"]
        BuildToken --> ExpDeny["1. Evaluate Explicit Deny ACEs<br/>(Highest Precedence)"]
        ExpDeny --> ExpAllow["2. Evaluate Explicit Allow ACEs"]
        ExpAllow --> InhDeny["3. Evaluate Inherited Deny ACEs"]
        InhDeny --> InhAllow["4. Evaluate Inherited Allow ACEs<br/>(Lowest Precedence)"]
    end
    
    Canonical --> Resultant["Calculate Resultant Rights Matrix<br/>- Full Control<br/>- Reset Password<br/>- Write DACL / Take Ownership<br/>- DCSync Rights"]
    Resultant --> Output["Return PSCustomObject with<br/>GrantedRights &amp; ContributingGroups"]
```

### Canonical ACE Ordering Principle
Windows enforces strict canonical evaluation order:
1. **Explicit Access Denied ACEs**
2. **Explicit Access Allowed ACEs**
3. **Inherited Access Denied ACEs**
4. **Inherited Access Allowed ACEs**

> [!IMPORTANT]
> If a trustee matches an **Explicit Deny** ACE for a specific permission, that permission is immediately and unconditionally denied, regardless of how many other groups grant Full Control.

### PowerShell Usage

```powershell
Import-Module .\Modules\AclService.psm1

# Calculate effective permissions for jsmith against the Finance OU
$eff = Get-ADEffectivePermissions -TargetObject "OU=Finance,DC=corp,DC=local" -Trustee "jsmith"

# Inspect summary and counts
Write-Host "Target: $($eff.TargetObject)"
Write-Host "Full Control: $($eff.FullControl)"
Write-Host "Reset Password: $($eff.ResetPassword)"
Write-Host "Modify Permissions (Write DACL): $($eff.ModifyPermissions)"
Write-Host "Granted Rights Count: $($eff.GrantedCount)"
Write-Host "Contributing Groups: $($eff.ContributingGroups -join ', ')"

# Enumerate detailed rights breakdown
$eff.Permissions | Select-Object RightName, StatusBadge, Category, SourceTrustee | Format-Table -AutoSize
```

---

## 4. AdminSDHolder & SDProp Architecture

The **AdminSDHolder** mechanism is one of Active Directory's most critical core security features. It safeguards privileged accounts and groups from delegation hijacking, rogue permissions, and accidental permission inheritance from parent containers.

```mermaid
sequenceDiagram
    autonumber
    participant DC as PDC Emulator
    participant SDProp as SDProp Background Task<br/>(Every 60 Minutes)
    participant Holder as CN=AdminSDHolder,CN=System
    participant Priv as Protected Objects<br/>(Domain Admins, Account Operators, etc.)
    
    SDProp->>DC: Wake up on PDC Emulator
    SDProp->>Holder: Read master template nTSecurityDescriptor
    SDProp->>Priv: Scan for protected group members
    loop For each protected object
        SDProp->>Priv: Overwrite DACL with AdminSDHolder template
        SDProp->>Priv: Set adminCount = 1
        SDProp->>Priv: Set SE_DACL_PROTECTED (Block Inheritance)
    end
    Note over Priv: Permissions inherited from parent OUs<br/>are completely stripped!
```

### Protected Accounts & Groups Catalog
The following built-in Active Directory objects are protected by AdminSDHolder:
* `Domain Admins`
* `Enterprise Admins`
* `Schema Admins`
* `Administrators` (Builtin)
* `Account Operators`
* `Server Operators`
* `Backup Operators`
* `Print Operators`
* `Cert Publishers`
* `Domain Controllers` & `Read-only Domain Controllers`
* `Krbtgt` account
* Any user account that is a member (directly or nested) of the groups above.

### The "AdminSDHolder Orphan" Security Dilemma

When an administrative user is removed from a protected group (e.g., an IT administrator changes departments and is removed from `Domain Admins`):

> [!WARNING]
> Active Directory **NEVER** automatically resets `adminCount` back to 0, nor does it re-enable DACL inheritance on the object! The account becomes an **AdminSDHolder Orphan**.

#### Consequences of Orphaned Accounts:
1. **Broken Helpdesk Delegation**: Helpdesk operators with delegated permissions on the user's OU cannot reset the user's password or unlock the account because inheritance remains blocked (`SE_DACL_PROTECTED`).
2. **False Privilege Hygiene**: Automated security audits inspecting `adminCount=1` continue to flag the account as high-privilege.
3. **Stale Privileged Access**: The object retains the static snapshot of the AdminSDHolder DACL from the moment it was protected, potentially leaving obsolete trustees with administrative rights over a standard user.

### Detecting & Remediating Orphans

Active Directory Management Studio provides dedicated functions to find, inspect, and remediate AdminSDHolder orphans:

```powershell
Import-Module .\Modules\AclService.psm1

# 1. Scan the domain for orphaned accounts
$orphans = Find-AdminSDHolderOrphans
$orphans | Format-Table Name, SamAccountName, ObjectClass, InheritanceBlocked, IssueDescription -AutoSize

# 2. Remediate a single orphan
Reset-AdminSDHolderOrphan -Identity "CN=svc-legacy-backup,OU=Service Accounts,DC=corp,DC=local"

# 3. Bulk remediate all orphans across the domain
$remediationResult = Reset-AllAdminSDHolderOrphans
Write-Host "Total Remediated: $($remediationResult.RemediatedCount) / $($remediationResult.TotalOrphans)"
```

### Instant SDProp Trigger (`Invoke-ADSDPropTask`)

By default, SDProp runs automatically once every **60 minutes** on the Primary Domain Controller (PDC) Emulator. Waiting up to an hour for permissions to propagate after modifying `CN=AdminSDHolder` or adding a new member to `Domain Admins` disrupts administrative workflows.

Active Directory Management Studio allows operators to trigger the SDProp background task immediately via RootDSE:

```mermaid
graph LR
    Trigger["Invoke-ADSDPropTask"] --> RootDSE["RootDSE on PDC Emulator<br/>LDAP://pdc.corp.local/RootDSE"]
    RootDSE --> OpAttr["Operational Attribute Write<br/>runProtectAdminGroupTask = 1"]
    OpAttr --> Run["PDC Immediately Dispatches<br/>Security Descriptor Propagator"]
```

```powershell
# Manually trigger SDProp on the domain's PDC Emulator
$res = Invoke-ADSDPropTask
Write-Host "Status: $($res.Status) on $($res.Server) in $($res.ElapsedMs) ms"
```

---

## 5. Domain-Wide Trustee Rights Finder (`Find-ADTrusteeAssignments`)

When auditing a user, group, or service account (e.g. before offboarding an employee or decommissioning a contractor), security teams must answer: **"Where across the entire directory does this trustee hold explicit or inherited permissions?"**

`Find-ADTrusteeAssignments` recursively queries directory objects, evaluates their security descriptors, and returns all containers, OUs, and objects where the trustee holds rights.

```powershell
Import-Module .\Modules\AclService.psm1

# Search for all directory objects where 'HelpDesk-Tier2' has permissions
$assignments = Find-ADTrusteeAssignments -Trustee "HelpDesk-Tier2" -SearchBase "DC=corp,DC=local" -MaxObjects 200

# Inspect target objects and permissions
$assignments | Select-Object TargetName, ObjectClass, Permissions, Inheritance, AppliesTo | Format-Table -AutoSize
```

### Filtering ACEs with `Test-ADAclQueryMatch`

The module includes an internal expression matcher supporting custom Boolean queries:

```powershell
# Filter ACEs matching Write Property or Full Control for specific trustee
$matchingAces = $acl.DaclAces | Where-Object { 
    Test-ADAclQueryMatch -Ace $_ -Query "type == 'Access Allowed' && mask & 0x40000000" 
}
```

---

## 6. Delegation Reports Catalog (`Get-ADDelegationReport`)

Active Directory Management Studio incorporates a pre-configured catalog of **32 enterprise delegation audit reports** covering critical privilege escalation paths and misconfigurations.

```powershell
Import-Module .\Modules\AclService.psm1

# View the complete catalog of 32 delegation reports
Get-ADDelegationReportsCatalog | Format-Table Id, Category, RiskLevel, Name -AutoSize

# Run the 'All Sensitive Delegations' omnibus audit
$sensitiveFindings = Get-ADDelegationReport -ReportType "All Sensitive Delegations"
$sensitiveFindings | Format-Table Target, Trustee, Permissions, RiskLevel -AutoSize
```

### Delegation Audit Catalog Reference

| Category | Report Identifier | Threat / Attack Vector Addressed | Risk Level |
| :--- | :--- | :--- | :--- |
| **Account Delegation** | `ResetAdminPassword` | Non-admins holding password reset rights on AdminSDHolder or privileged users. | 🔴 Critical |
| | `ResetUserPassword` | Excessive `User-Force-Change-Password` rights across employee OUs. | 🟠 Medium |
| | `UnlockUserAccounts` | Delegation of write access to `lockoutTime` on user accounts. | 🟢 Low |
| | `ModifyUserGroups` | Non-standard trustees possessing `Write Property (member)` on sensitive groups. | 🔴 High |
| | `WriteUserSPN` | Write permissions to `servicePrincipalName` (Kerberoasting injection risk). | 🔴 High |
| | `WriteAccountPreauth` | Rights to disable `DONT_REQ_PREAUTH` in UAC (AS-REP Roasting vector). | 🔴 High |
| | `WriteAllowedToDelegate` | Write access to `msDS-AllowedToDelegateTo` (Constrained Delegation takeover). | 🔴 Critical |
| | `WriteKeyCredentialLink` | Rights to inject `msDS-KeyCredentialLink` (Shadow Credentials / PKINIT attack). | 🔴 Critical |
| **Replication & Forest** | `DCSyncRights` | Trustees holding `DS-Replication-Get-Changes` and `DS-Replication-Get-Changes-All`. | 🔴 Critical |
| | `DCSyncFiltered` | Trustees holding `DS-Replication-Get-Changes-In-Filtered-Set`. | 🔴 High |
| | `DomainControllersOU` | Unexpected write or child-creation ACEs on `OU=Domain Controllers`. | 🔴 Critical |
| | `SchemaAdminsDelegation` | Non-Schema Admins holding write access to `CN=Schema,CN=Configuration`. | 🔴 Critical |
| | `ConfigurationNamingContext`| Non-Enterprise Admins holding write permissions on the Configuration container. | 🔴 Critical |
| | `ReanimateTombstones` | Trustees holding the `Reanimate Tombstones` extended right. | 🟠 Medium |
| **Credential Security** | `LAPSReadRights` | Trustees permitted to read legacy Microsoft LAPS password (`ms-Mcs-AdmPwd`). | 🔴 High |
| | `WindowsLAPSReadRights` | Trustees permitted to read modern Windows LAPS password (`msLAPS-Password`). | 🔴 High |
| | `GMSAWrite` | Principals allowed to retrieve gMSA passwords (`msDS-GroupMSAMembership`). | 🔴 High |
| | `PKICertificateTemplates` | Write/Enroll permissions on vulnerable AD CS templates (ESC1, ESC2, ESC4). | 🔴 Critical |
| **Group Policy** | `GpoLinkRights` | Rights to link rogue GPOs to OUs via write access to `gPLink`/`gPOptions`. | 🔴 High |
| | `GpoEditRights` | Write DACL or Full Control permissions over existing domain GPOs. | 🔴 High |
| **Infrastructure** | `DnsNodeDelegation` | Rights to create/modify records in AD-Integrated MicrosoftDNS partitions. | 🟠 Medium |
| | `SiteSubnetDelegation` | Rights to modify site links and subnets in `CN=Sites,CN=Configuration`. | 🟠 Medium |
| **Privilege Hygiene** | `AdminSDHolderPermissions`| Unauthorized custom ACEs added directly to `CN=AdminSDHolder`. | 🔴 Critical |
| | `WeakAdminSDHolder` | Orphaned accounts retaining `adminCount=1` with blocked inheritance. | 🔴 High |
| | `ShadowAdmins` | Trustees that are not Domain Admins but can take ownership or write DACL on Admins. | 🔴 Critical |
| | `UnconstrainedDelegation` | Computers and service accounts configured with `TRUSTED_FOR_DELEGATION`. | 🔴 Critical |
| | `ResourceBasedConstrainedDelegation` | Accounts with `msDS-AllowedToActOnBehalfOfOtherIdentity` configured (RBCD). | 🔴 High |
| **Containers & OUs** | `OuCreateDelete` | Delegated child OU creation/deletion rights across the directory tree. | 🟠 Medium |
| | `ComputerJoinRights` | Delegated computer account creation rights within workstation/server OUs. | 🟢 Low |
| | `ServiceAccountManagement`| Write permissions on `CN=Managed Service Accounts`. | 🟠 Medium |
| | `ForeignSecurityPrincipals`| Permissions to inject external forest SIDs into `CN=ForeignSecurityPrincipals`. | 🔴 High |
| | `EveryoneAuthenticatedUsersSensitive` | Dangerous broad write rights granted to `Everyone` or `Authenticated Users`. | 🔴 Critical |

---

## 7. PowerShell Function Quick Reference

| Function Name | Primary Parameters | Description |
| :--- | :--- | :--- |
| `ConvertFrom-ADSecurityDescriptorString` | `-Sddl <string>` | Parses raw SDDL string into structured components (Owner, Group, DACL, SACL). |
| `Get-ADObjectAcl` | `-Identity <string>` | Retrieves and decodes the complete security descriptor for any AD object. |
| `Get-ADEffectivePermissions` | `-TargetObject <string>`, `-Trustee <string>` | Evaluates token groups and canonical ACE order to return resultant rights. |
| `Find-AdminSDHolderOrphans` | `[-SearchBase <string>]` | Scans directory for accounts with `adminCount=1` that are no longer protected. |
| `Reset-AdminSDHolderOrphan` | `-Identity <string>` | Clears `adminCount` and re-enables DACL inheritance on an orphaned object. |
| `Reset-AllAdminSDHolderOrphans` | *(None)* | Batch remediates all detected AdminSDHolder orphans across the domain. |
| `Invoke-ADSDPropTask` | `[-Server <string>]` | Immediately forces the PDC Emulator to execute the SDProp background task. |
| `Get-ADDelegationReportsCatalog` | *(None)* | Returns metadata catalog of all 32 pre-canned delegation reports. |
| `Get-ADDelegationReport` | `[-ReportType <string>]` | Runs a specific delegation report or the omnibus "All Sensitive Delegations" audit. |
| `Find-ADTrusteeAssignments` | `-Trustee <string>`, `[-SearchBase <string>]`, `[-MaxObjects <int>]` | Searches the domain for all objects where a given trustee holds rights. |
| `Compare-ADPermissions` | `-IdentityA <string>`, `-IdentityB <string>`, `[-DifferencesOnly]` | Compares security descriptors of two objects side-by-side. |

---

## 8. Best Practices for SysAdmins & Security Engineers

> [!TIP]
> **Audit AdminSDHolder Monthly**: Run `Find-AdminSDHolderOrphans` as part of monthly directory hygiene reviews. Automatically remediating orphans restores delegated helpdesk capabilities and prevents privilege confusion.

> [!WARNING]
> **Never Grant Permissions on CN=AdminSDHolder Lightly**: Any ACE added to `CN=AdminSDHolder` is propagated to every domain admin and sensitive group in the forest within 60 minutes. Keep the AdminSDHolder DACL strictly limited to default system groups.

> [!CAUTION]
> **DCSync Rights Mean Forest Compromise**: Any trustee possessing `DS-Replication-Get-Changes` and `DS-Replication-Get-Changes-All` can remotely request password hashes (including `krbtgt`) from a domain controller. Ensure `Get-ADDelegationReport -ReportType DCSyncRights` contains **only** genuine Domain Controllers.

> [!NOTE]
> **Use the Incident Scratchpad for Bulk SID Reviews**: When analyzing raw security audit logs containing unresolved SIDs or SDDL tokens, press `Ctrl+R` to open the Scratchpad, paste the tokens, and click **"🛡️ Check ACL"** for instantaneous mapping.
