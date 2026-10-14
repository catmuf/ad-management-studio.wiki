# Schema Browser & Bulk Operations Guide

Active Directory Management Studio provides advanced directory schema forensics alongside high-velocity bulk modification capabilities. The **Schema Browser** delivers deep visibility into directory metamodels, inheritance chains, and integrity linters, while the **Bulk Operations Engine** and **Directory Basket** enable safe batch transformations across multi-OU enterprise environments.

---

## 📚 1. Active Directory Schema Browser

The **Schema Browser** queries the Schema Partition (`CN=Schema,CN=Configuration,DC=...`) to provide an interactive catalog of all directory classes, attribute syntaxes, and structural relationships:

```mermaid
flowchart TD
    Toggle{"Select Schema Element"}

    Toggle -->|"Object Classes"| Classes["Query 'classSchema'<br/>Name, OID, Category, Inheritance"]
    Toggle -->|"Attribute Types"| Attrs["Query 'attributeSchema'<br/>Name, OID, Syntax, Multi-Valued"]
    Toggle -->|"Integrity Audit"| Problems["Schema Integrity Linter<br/>('Problems View')"]

    Classes --> ClassInspector["Schema Class Inspector<br/>• Inheritance Hierarchy Graph<br/>• Mandatory (Must) Attributes<br/>• Optional (May) Attributes"]
    Attrs --> ReverseUsage["Attribute Usage Reverse Indexer<br/>• Discover all classes requiring or permitting attribute"]
    Problems --> LintCheck["Audit Broken Superclasses, Loops,<br/>Missing Definitions &amp; OID Collisions"]
```

---

## 🧬 Class Inheritance Hierarchy & Must/May Attributes

Selecting any class in the Schema Browser loads the dedicated **Schema Class Inspector** card:

```
+-----------------------------------------------------------------------------------------+
| SCHEMA CLASS INSPECTOR: user                                      [ Structural (Str) ]   |
+-----------------------------------------------------------------------------------------+
| • Class Name: user                               • ISO/ITU-T OID: 1.2.840.113556.1.5.9  |
| • Class Category: Structural (Instantiable)      • SubClassOf: organizationalPerson     |
|                                                                                         |
| SUPERCLASS INHERITANCE HIERARCHY TREE:                                                  |
|   top                                                                                   |
|    └── person                                                                           |
|         └── organizationalPerson                                                        |
|              └── user                                                                   |
|                                                                                         |
| MANDATORY ATTRIBUTES (mustContain + systemMustContain) [4 Attributes]:                  |
| • cn (Common Name)                                • instanceType                        |
| • nTGroupMembers (if security principal)          • objectCategory                      |
|                                                                                         |
| OPTIONAL ATTRIBUTES (mayContain + systemMayContain) [218 Attributes]:                   |
| • sAMAccountName                                  • userPrincipalName                   |
| • userAccountControl                              • pwdLastSet                          |
| • mail                                            • memberOf                            |
| • department                                      • thumbnailPhoto                      |
+-----------------------------------------------------------------------------------------+
```

### Class Categories
* **Structural (`[Str]`)**: Concrete classes that can be directly instantiated as directory objects (e.g. `user`, `group`, `computer`, `organizationalUnit`).
* **Abstract (`[Abs]`)**: Base template classes that cannot be directly instantiated and exist solely to be subclassed (e.g. `top`, `person`).
* **Auxiliary (`[Aux]`)**: Modular attribute bundles that can be dynamically linked to structural classes to extend their properties.
* **1988 Structural (`[88]` exhibit)**: Classes defined prior to the 1993 X.500 schema standard.

---

## 🔄 Schema Attribute Usage Reverse Indexer (`Get-ADSchemaAttributeUsage`)

When designing schema extensions, customizing directory forms, or preparing bulk imports, administrators frequently need to answer: *"Which directory object classes permit or require this attribute?"*

Selecting any attribute in the Attribute Types list automatically triggers the **Reverse Usage Indexer**:
* Evaluates all structural and auxiliary classes in the schema partition.
* Distinguishes between classes where the attribute is **Mandatory** (`mustContain` / `systemMustContain`) versus **Optional** (`mayContain` / `systemMayContain`).
* For example, querying `mail` reveals:
  * *Optional In*: `user`, `organizationalPerson`, `contact`, `group`, `msExchSystemMailbox`.
* Allows directory engineers to verify attribute availability across classes before authoring scripts.

---

## ⚠️ Schema Dependency & Integrity Linter ("Problems View")

Over years of enterprise operations, directory migrations, and third-party software installations (Exchange, Lync/Skype, custom ERPs), schema partitions can accumulate broken references and metadata corruptions.

Clicking **⚠️ Run Schema Audit** (`BtnRunSchemaAudit`) executes `Test-ADSchemaIntegrity`, auditing four critical failure modes:
1. **Broken Superclass Inheritance**: Detects classes whose `subClassOf` attribute points to non-existent or deleted class definitions.
2. **Circular Inheritance Loops**: Identifies cyclic class hierarchies (e.g. `Class A ➔ Class B ➔ Class A`) that crash directory replication engines.
3. **Missing Attribute Definitions**: Audits `mustContain` and `mayContain` lists for references to attribute names that do not exist in the schema partition.
4. **Duplicate OID Collisions**: Flags duplicate ISO/ITU-T OID registrations (`governsID` or `attributeID` collisions) that violate directory standard RFC 4512.

Findings are reported with Severity ratings (Critical, Warning) and direct remediation guidance.

---

## 🧺 Directory Basket (Cross-OU Object Staging Cart)

The **Directory Basket** (`NavBasket` / `PanelBasket`) solves a major limitation of standard directory tools: the inability to perform coordinated batch updates across objects residing in disparate Organizational Units.

```
+-----------------------------------------------------------------------------------------+
| 🧺 Directory Basket (Cross-OU Staging Cart)               [ 💾 Keep Contents Across Sessions ] |
| Total Staged Objects: 28 Principals Across 6 Containers                                  |
+-----------------------------------------------------------------------------------------+
| [⚡ Batch Attribute Update] [⚡ Toggle Status] [📂 Bulk Relocate OU] [📦 Export SCIM Bulk] |
+-----------------------------------------------------------------------------------------+
| Staged Objects:                                                                         |
| • Alice Smith (asmith) • OU=Engineering,DC=corp,DC=local [user]                         |
| • Bob Jones (bjones) • OU=Finance,DC=corp,DC=local [user]                               |
| • G_Marketing_Leads • OU=Groups,OU=Corporate,DC=corp,DC=local [group]                   |
| • WS-DEV04 • OU=Workstations,DC=corp,DC=local [computer]                                |
+-----------------------------------------------------------------------------------------+
```

### Key Capabilities
1. **Cross-OU Staging**: Click **🧺 Add to Basket** from Users, Groups, Computers, Directory Search, or the Incident Scratchpad.
2. **Session Persistence**: Toggle **💾 Keep Contents Across Sessions**: The basket contents are automatically serialized to `config.json` and restored on application startup.
3. **Batch Attribute Override**: Update attributes across all staged objects simultaneously, with full support for the **Dynamic Attribute Pattern Engine** (`%lower:givenName:1%%lower:sn%`).
4. **Batch Status Toggling**: Instantly activate or deactivate all staged user accounts in an atomic operation.
5. **Batch OU Relocation**: Move all staged objects to a destination OU regardless of their current location.
6. **Cloud Identity SCIM 2.0 Bulk Request (`New-ScimBulkRequest`)**: Compiles all staged items into RFC 7644 Section 3.7 `urn:ietf:params:scim:api:messages:2.0:BulkRequest` JSON payloads for cloud provisioning.

---

## ✏️ RDN Object Rename & "Locate in Directory Tree"

### Relative Distinguished Name (RDN) Rename
To rename any directory object without altering its parent container:
1. Select the object in the Users, Groups, Computers, or OU child objects table.
2. Press <kbd>F2</kbd> or right-click > **✏️ Rename (RDN)**.
3. The rename modal prompts for the new Relative Distinguished Name (e.g. `CN=Alice Vance`).
4. Executing `Rename-ADDirectoryObject` updates the RDN, recomputes the object's canonical path, and adjusts child object pointers while preserving the object's SID and GUID.

### "Locate in Directory Tree" Jump-To
Right-click any object in the Directory Basket, Search Results, or Attribute Editor and choose **"📍 Locate in Directory Tree"**:
* Automatically switches to the **Org. Units (OUs)** workspace.
* Recursively expands `TreeOUs` down to the exact container hosting the object.
* Selects the parent container and highlights the object in `GridOUObjects`.

---

## ⚡ 2. Bulk Operations Engine (`PanelBulkEditor`)

The **Bulk Operations** workspace automates repetitive administrative updates across multiple accounts in a single batch transaction:

```mermaid
flowchart TD
    Source["Load Targets<br/>(From Users Grid, Search Results, or Directory Basket)"] --> OpSelector["Select Bulk Operation"]

    OpSelector --> Op1["1. Set Attribute<br/>(e.g. department = 'Information Security')"]
    OpSelector --> Op2["2. Enable Accounts<br/>(Clear ACCOUNTDISABLE bit)"]
    OpSelector --> Op3["3. Disable Accounts<br/>(Set ACCOUNTDISABLE bit)"]
    OpSelector --> Op4["4. Unlock Accounts<br/>(Clear lockoutTime)"]
    OpSelector --> Op5["5. Require Password Change<br/>(Set pwdLastSet = 0)"]
    OpSelector --> Op6["6. Relocate OUs<br/>(Move objects to Target OU)"]

    Op1 & Op2 & Op3 & Op4 & Op5 & Op6 --> Safety["Safety Confirmation Dialog<br/>Target count &amp; operation summary"]
    Safety -->|"Confirmed"| Loop["Iterative Execution Loop<br/>(Atomic Directory Modifications)"]
    Loop --> Log["Transaction Log (TxtBulkLog)<br/>Timestamps &amp; Return Codes"]
```

### Available Bulk Operations
1. **Set Attribute**: Updates a designated attribute across all target objects. Supports dynamic pattern placeholders (e.g. setting `mail` to `{givenName}.{sn}@corp.example.com` or updating `company`).
2. **Enable**: Activates disabled accounts in bulk.
3. **Disable**: Deactivates accounts in bulk (e.g. seasonal contractor offboarding).
4. **Unlock**: Clears account lockout counters across all selected accounts.
5. **Require Password Change**: Sets `pwdLastSet = 0`, forcing users to change credentials upon next logon.
6. **Move OU**: Migrates all target accounts into a specified destination Organizational Unit.
