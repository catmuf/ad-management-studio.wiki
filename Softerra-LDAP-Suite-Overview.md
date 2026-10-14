# Softerra LDAP Administrator 2026 Feature Suite Overview

**Active Directory Management Studio** integrates complete functional parity with **Softerra LDAP Administrator 2026** (Chapters 01–22) and **Apache Directory Studio**, delivering an enterprise-ready environment for deep directory forensics, low-level attribute management, syntax-safe bulk transformations, and security auditing.

```mermaid
flowchart TD
    Studio["⚡ Active Directory Management Studio<br/>Enterprise SysAdmin &amp; LDAP Edition"]

    subgraph Phase1 ["Core Softerra LDAP Toolset"]
        Studio --> FilterBuilder["🔍 Visual LDAP Filter Builder<br/>RFC 4515 Constructor &amp; Plain-English Translator"]
        Studio --> SqlConsole["💻 LDAP-SQL Console<br/>ANSI SQL with EXPLAIN Plan &amp; Functions"]
        Studio --> AttrEditor["🏷️ Raw Attribute Editor<br/>8 Specialized Modes &amp; UAC Decoder"]
        Studio --> ObjCompare["⚖️ Object Compare &amp; Diff<br/>Side-by-side Attribute &amp; Value Reconciliation"]
        Studio --> LdifStudio["📜 RFC 2849 LDIF Studio<br/>Record Outline Navigator &amp; Dry-Run Safety"]
    end

    subgraph Phase2 ["Advanced Parity &amp; Ergonomics"]
        Studio --> Omnibar["⚡ Global Quick Search Omnibar (Ctrl+K)<br/>Multi-attribute Lookup &amp; Workspace Jump"]
        Studio --> Basket["🧺 Directory Basket (Cross-OU Cart)<br/>Session Persistence &amp; SCIM 2.0 Bulk Export"]
        Studio --> Dossier["📄 In-App HTML Dossier View<br/>High-Contrast Printable Executive Cards"]
        Studio --> Schema["📚 AD Schema Browser<br/>Inheritance Trees, Must/May &amp; Problems Linter"]
        Studio --> Reports["📊 Security Audits &amp; Custom Saved Reports<br/>Interactive Rule Builder &amp; HTML Generator"]
        Studio --> WireLog["📡 Live Protocol Wire Log<br/>Real-Time LDAP Transaction Forensics"]
    end
```

---

## 🌟 Feature Breakdown: Softerra Parity Suites

### 1. Visual LDAP Filter Builder & Plain-English Translation Banner
* **Visual Expression Constructor**: Build complex LDAP queries without parentheses syntax errors by combining attribute selectors, operators, and values.
* **Plain-English Translation Banner (`Convert-LdapFilterToHumanText`)**: Translates raw RFC 4515 syntax (e.g. `(&(objectCategory=person)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))`) into readable sentences: *"Active Directory user accounts AND NOT Account is Disabled"*.
* **Syntax Validator (`Test-LdapFilter`)**: Verifies balanced parentheses, boolean operators, and attribute assertions before dispatching queries.
* **Administrative Presets**: Instant access to queries for Locked Accounts, Passwords Never Expiring, Kerberoastable SPN Accounts, Domain Controllers, and Recursive Group Memberships.

### 2. Extended LDAP-SQL Console & Execution Plan Analyzer
* Query directory databases using standard ANSI-SQL grammar:
  ```sql
  SELECT UPPER(displayName) || ' (' || sAMAccountName || ')' AS UserTag, mail 
  FROM SUBTREE 
  WHERE objectClass = 'user' AND department = 'IT' 
  LIMIT 100
  ```
* **String Functions & Concatenation**: Full support for `||`, `CONCAT()`, `UPPER()`, `LOWER()`, `SUBSTRING()`, and `LENGTH()`.
* **EXPLAIN Plan Viewer (`BtnSqlExplain`)**: Analyzes the underlying RFC 4515 filter translation, projected attributes, search base, server-side paging strategy (RFC 2696), and index selectivity estimates.

### 3. 8-Mode Raw Attribute Editor & UAC Bitmask Decoder
Provides low-level access to all directory attributes, including operational and constructed attributes (`lastLogonTimestamp`, `pwdLastSet`, `msDS-ReplAttributeMetaData`):
1. **Single-Valued Scalar Editor**: For standard strings, numbers, and dates.
2. **Multi-Valued Array Manager**: Discrete list item additions and deletions (`proxyAddresses`, `memberOf`).
3. **UAC Bitmask Decoder**: All 18 Microsoft UserAccountControl flags with live decimal/hexadecimal computation.
4. **Photo / Avatar Editor**: Direct preview, import, and export for `thumbnailPhoto` and `jpegPhoto`.
5. **X.509 Digital Certificate Viewer**: DER/ASN.1 parsing with native Windows CryptoUI dialog integration.
6. **Hex / Binary & ASN.1 / BER Decoder**: Byte-level hexadecimal dump and synchronized ASN.1 structural tree.
7. **RFC 4517 Postal Address Editor**: Multi-line editor expanding dollar sign (`$`) delimiters into structured fields.
8. **Password Hash / Bind Verifier**: Live salting and hash generation for `{SSHA}`, `{SHA}`, `{MD5}` plus out-of-band LDAP simple bind testing.

### 4. Object Compare & Side-by-Side Value Diff Viewer
* **Attribute Reconciliation**: Side-by-side reconciliation between any two objects (Users, Computers, Groups, OUs) with color-coded badges: 🟢 Identical, 🟡 Different, 🔴 Only in A, 🔵 Only in B.
* **Side-by-Side Value Diff Modal (`CompareValuesDialog.xaml`)**: In-depth text, JSON, and SDDL diff inspector.
* **Change Manifest Export**: Export differences directly to CSV for compliance audits.

### 5. RFC 2849 LDIF Studio with Record Outline Pane
* **Two-Stage Safety Model**: Syntax validation and **Dry-Run simulation** before live directory commitment.
* **Document Record Outline Navigator (`ListLdifRecords`)**: Real-time outline sidebar indexing every `dn:` and `changetype:` directive in the script. Clicking any record focuses the editor directly on that line.
* **LDIF Diff Generator (`New-LdifChangeScript`)**: Compares original and modified directory objects to generate compliant `changetype: modify` scripts with `replace:`, `delete:`, and `add:` blocks.

### 6. Directory Basket (Cross-OU Object Staging Cart)
* **Cross-Container Staging**: Collect disparate users, groups, and computers across different OUs into a unified working cart.
* **Session Persistence**: Staged items persist automatically across studio sessions in `config.json`.
* **Batch Operations**: Bulk apply attribute modifications, toggle account states, or relocate all staged items in a single atomic operation.
* **SCIM 2.0 Bulk Request Engine (`New-ScimBulkRequest`)**: Compiles basket items into RFC 7644 `urn:ietf:params:scim:api:messages:2.0:BulkRequest` JSON payloads for cloud directory provisioning.

### 7. In-App HTML Dossier View
* Embedded browser control (`<WebBrowser Name="BrowserHtmlView"/>`) with `X-UA-Compatible: IE=edge`.
* 4 distinct report card templates: **Executive**, **Technical**, **Groups**, and **Raw Attributes**.
* Integrated printing with specialized print CSS, HTML clipboard export, and external browser launching.

### 8. Global Quick Search Omnibar (`Ctrl+K`)
* Omnipresent search bar in the application header (`TxtGlobalSearch`).
* Performs instant multi-attribute lookups across Users, Groups, Computers, and OUs on two or more keystrokes.
* Interactive popup list with 1-click workspace jumping and object selection.

### 9. Active Directory Schema Browser & Problems Linter
* **Schema Class Inspector**: Detailed inspection of class OIDs, category (Structural, Abstract, Auxiliary), inheritance hierarchy, and mandatory (`mustContain`) / optional (`mayContain`) attributes.
* **Reverse Attribute Usage Indexer**: Discovers all classes that require or optionally permit a given attribute.
* **Schema Problems Linter ("Problems View")**: Detects broken inheritance chains, circular inheritance loops, missing attribute definitions, and duplicate OID collisions.
* **Standard Schema Export**: Generates OpenLDAP (`.schema`) and RFC 2849 LDIF definitions.

### 10. Live Protocol Wire Request Log (`NavRequestLog`)
* Real-time wire transaction logger capturing timestamps, operation names (`Search`, `Modify`, `LdifImport`), Base DNs, scopes, LDAP filters, target server endpoints, and latency (ms).
* Details inspection pane, full-text filtering, and clipboard export.

---

## 🚀 Navigation & Documentation Guide

| Documentation Guide | Primary Topics & Workspaces Covered |
| :--- | :--- |
| **[👤 User Management Guide](User-Management-Guide)** | User lifecycle, Dynamic Column Chooser, In-app HTML Dossier, Password Reset modal, Pattern Engine. |
| **[👥 Group Management Guide](Group-Management-Guide)** | AGDLP model, Transitive resolution (OID `1.2.840.113556.1.4.1941`), Member Manager, Circular Group detector. |
| **[📁 Organizational Units Guide](Organizational-Units-Guide)** | Split-pane tree explorer, tree filter, breadcrumbs, Locate in Directory Tree, RDN rename, safe deletion. |
| **[💻 Computers & Connections Guide](Computers-and-Connections-Guide)** | Computer fleet inventory, DNS SRV auto-discovery, Server Monitor, Network Diagnostics, connection profiles. |
| **[🔍 LDAP Filter & SQL Guide](LDAP-Filter-and-SQL-Guide)** | Visual Filter Builder, Plain-English translation banner, Extended LDAP-SQL grammar, EXPLAIN plan, SCIM translator. |
| **[🏷️ Raw Attribute & UAC Guide](Raw-Attribute-and-UAC-Guide)** | 8 attribute editing modes, UAC bitmask decoder, photo/certificate viewers, ASN.1 hex, postal address editor. |
| **[📜 LDIF Studio & Object Compare](LDIF-Studio-and-Compare)** | Side-by-side reconciliation, Compare Values modal, LDIF record outline pane, dry-run safety, CLI execution. |
| **[📚 Schema Browser & Bulk Operations](Schema-Browser-and-Bulk-Operations)** | Schema inspector, inheritance trees, Problems linter, Directory Basket persistence, bulk operation engine. |
| **[🛡️ Security Audits & Reports](Security-Audits-and-Reports)** | Automated vulnerability scans, AdminSDHolder orphans, custom saved reports builder, executive HTML reports. |
| **[⚙️ Configuration & Customization](Configuration-and-Customization)** | Dark/Light theme engine, custom accent tones, password policies, export delimiters, persistence settings. |
