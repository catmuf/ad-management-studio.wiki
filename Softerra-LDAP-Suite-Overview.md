# Softerra LDAP Administrator 2026 Feature Suite Overview

**Active Directory Management Studio** integrates the complete toolset inspired by **Softerra LDAP Administrator 2026**, delivering an enterprise-ready environment for deep directory diagnostics, low-level attribute tampering, syntax-safe bulk transformations, and security auditing.

```mermaid
graph TD
    Studio["⚡ Active Directory Management Studio<br/>SysAdmin &amp; LDAP Edition"]
    
    subgraph CoreSuite ["🔬 Softerra LDAP Feature Suite"]
        Studio --> FilterBuilder["🔍 Visual LDAP Filter Builder<br/>RFC 4515 Constructor &amp; Presets"]
        Studio --> SqlConsole["💻 LDAP-SQL Console<br/>ANSI SQL to LDAP Translator"]
        Studio --> AttrEditor["🏷️ Raw Attribute Editor<br/>Multi-Valued &amp; UAC Bitmask Decoder"]
        Studio --> ObjCompare["⚖️ Object Compare &amp; Diff<br/>Side-by-side Attribute Reconciliation"]
        Studio --> LdifStudio["📜 RFC 2849 LDIF Studio<br/>Dry-Run Validation &amp; Live Execution"]
        Studio --> SecAudits["🛡️ Security Audits Engine<br/>8 Automated Scans &amp; HTML Reports"]
        Studio --> SchemaBrowser["📚 AD Schema Browser<br/>Classes &amp; Attribute Syntaxes"]
        Studio --> BulkOps["⚡ Bulk Operations Engine<br/>Batch Attribute &amp; Status Changes"]
    end
```

---

## 🌟 Feature Breakdown

### 1. Visual LDAP Filter Builder & Directory Search
- Eliminates manual parenthesis syntax errors with an intuitive visual constructor.
- Select attributes (`sAMAccountName`, `userAccountControl`, `memberOf`, `mail`), operators (`=`, `starts with`, `ends with`, `contains`, `* is present`, `!=`), and values.
- Built-in administrative presets: Locked Out Accounts, Disabled Users, Passwords Never Expire, Empty Groups, Kerberos SPN Service Accounts, Domain Controllers.
- Multi-scope execution: `Subtree`, `OneLevel`, and `Base`.
- Export results directly to **CSV**, **JSON**, and **RFC 2849 LDIF**.

### 2. LDAP-SQL Console
- Allows SysAdmins to execute ANSI-SQL queries against directory data:
  ```sql
  SELECT sAMAccountName, displayName, mail, department 
  FROM SUBTREE 
  WHERE objectClass = 'user' AND department = 'IT'
  ```
- Translates SQL conditions (`AND`, `OR`, `LIKE`, `IS NOT NULL`) into compliant RFC 4515 LDAP filters on the fly.
- Hotkey execution with **F5**.

### 3. Raw Attribute Editor & UAC Bitmask Decoder
- View operational and constructed attributes (`lastLogonTimestamp`, `pwdLastSet`, `badPasswordTime`, `objectSid`).
- **Mode 1**: Single-valued text and number editing.
- **Mode 2**: Multi-valued attribute manager (add/remove discrete values like `proxyAddresses` or `otherTelephone`).
- **Mode 3**: `userAccountControl` bitmask decoder showing all 18 standard flags with real-time decimal/hex computation.

### 4. Object Compare & Diff
- Side-by-side attribute reconciliation between any two Active Directory objects.
- Badges attributes as **Identical**, **Different**, **Only in Object A**, or **Only in Object B**.
- Filter to display only differences with one click and export difference manifests to CSV.

### 5. RFC 2849 LDIF Studio
- Native in-app editor for LDAP Data Interchange Format scripts.
- **Two-Stage Safety**: Validate syntax and simulate modifications in **Dry-Run mode** before committing live updates.
- Transaction logging with microsecond timestamps.

### 6. Security & Health Audits
- 8 pre-built security compliance checks (Inactive Accounts, Stale Passwords, AdminSDHolder Privileged Accounts, Empty Groups, Unprotected OUs).
- Generates styled **HTML Executive Reports** with severity ratings and remediation guidance.

### 7. Active Directory Schema Browser
- Interactive catalog of all directory `objectClasses` (Structural, Abstract, Auxiliary) and `attributeTypes` with OIDs and syntax definitions.

---

## 🚀 Navigation Quick Links
* **[🔍 LDAP Filter & SQL Guide](LDAP-Filter-and-SQL-Guide)**
* **[🏷️ Raw Attributes & UAC Decoder](Raw-Attribute-and-UAC-Guide)**
* **[⚖️ Object Compare & LDIF Studio](LDIF-Studio-and-Compare)**
* **[📊 Security Audits & Reports](Security-Audits-and-Reports)**
* **[📜 Schema Browser & Bulk Ops](Schema-Browser-and-Bulk-Operations)**
