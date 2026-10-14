# LDAP Filter & SQL Guide

Active Directory Management Studio provides two complementary mechanisms to query the directory database: the **Visual LDAP Filter Builder** (Directory Search) and the **Extended LDAP-SQL Console**. Both engines support deep directory querying, execution plan analysis, bidirectional cloud identity translation, and multi-format data export.

---

## 🔍 1. Visual LDAP Filter Builder (Directory Search)

The **Directory Search** workspace allows administrators to construct complex RFC 4515 LDAP search filters visually without manual syntax errors:

```mermaid
flowchart TD
    Base["1. Select Search Base DN<br/>(e.g. DC=corp,DC=example,DC=com)"] --> Scope["2. Choose Scope<br/>(Subtree / OneLevel / Base)"]
    Scope --> Mode{"Preset or Custom Condition?"}

    Mode -->|"Admin Preset"| Preset["Choose Preset<br/>(Locked, Expired, SPNs, Admins, DCs)"]
    Mode -->|"Condition Builder"| Custom["Select Attribute, Operator &amp; Value<br/>Click 'Insert Condition'"]

    Preset --> FilterBox["Filter Box (TxtRawLdapFilter)<br/>(&(objectCategory=person)(lockoutTime>=1))"]
    Custom --> FilterBox

    FilterBox --> Verify["Click '✓ Verify Syntax'<br/>(Test-LdapFilter)"]
    Verify --> Banner["Plain-English Translation Banner<br/>(Convert-LdapFilterToHumanText)"]
    Banner --> Run["Click 'Run Search'<br/>(Invoke-LdapQuery)"]
    Run --> Results["Results DataGrid + Export Engine<br/>(CSV, JSON, LDIF, DSML, SCIM)"]
```

### Search Scopes
1. **Subtree (Default)**: Evaluates the target Base DN and all nested child containers and OUs recursively. Recommended for domain-wide searches.
2. **OneLevel**: Evaluates only the immediate direct children of the target Base DN without traversing sub-OUs.
3. **Base**: Evaluates only the exact object specified by the Base DN. Essential for reading RootDSE operational attributes or verifying a specific DN.

### Condition Builder Operators
| Operator | RFC 4515 Equivalent | Logic Description | Example Generated Filter |
| :--- | :--- | :--- | :--- |
| `=` | `(attr=val)` | Exact string or numeric equality | `(department=Finance)` |
| `starts with` | `(attr=val*)` | Prefix wildcard match | `(displayName=John*)` |
| `ends with` | `(attr=*val)` | Suffix wildcard match | `(mail=*@corp.example.com)` |
| `contains` | `(attr=*val*)` | Substring match | `(description=*Contractor*)` |
| `* is present` | `(attr=*)` | Attribute exists and is populated | `(servicePrincipalName=*)` |
| `!=` | `(!(attr=val))` | Logical negation (NOT) | `(!(department=Sales))` |

### Administrative Search Presets
The `CmbSearchPresets` dropdown provides pre-configured enterprise filters:
* **All Active Users**: `(&(objectCategory=person)(objectClass=user)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))`
* **Locked Out Accounts**: `(&(objectCategory=person)(objectClass=user)(lockoutTime>=1))`
* **Passwords Never Expire**: `(&(objectCategory=person)(objectClass=user)(userAccountControl:1.2.840.113556.1.4.803:=65536))`
* **Privileged Accounts (AdminSDHolder)**: `(&(objectCategory=person)(objectClass=user)(adminCount=1))`
* **Service Accounts (SPNs)**: `(&(servicePrincipalName=*)(!(objectClass=computer)))`
* **Empty Security Groups**: `(&(objectCategory=group)(!member=*))`
* **Domain Controllers**: `(&(objectCategory=computer)(userAccountControl:1.2.840.113556.1.4.803:=8192))`
* **Fine-Grained Password Settings (PSO)**: `(objectClass=msDS-PasswordSettings)`
* **Smart Card Required**: `(&(objectCategory=person)(objectClass=user)(userAccountControl:1.2.840.113556.1.4.803:=262144))`
* **Unconstrained Kerberos Delegation**: `(&(objectCategory=computer)(userAccountControl:1.2.840.113556.1.4.803:=524288))`

---

## 🗣️ Plain-English Translation Banner (`Convert-LdapFilterToHumanText`)

To assist administrators in verifying complex queries, the studio includes an RFC 4515 translation engine:
* **Syntax Validation (`Test-LdapFilter`)**: Parses filter tokens, verifies balanced parentheses, validates boolean branch structures (`&`, `|`, `!`), and highlights syntax errors with exact character positions.
* **Human-Readable Translation (`BorderFilterExplanation` / `TxtFilterHumanExplanation`)**:
  When a filter is entered or verified, the explanation banner appears above the search results:
  * Raw: `(&(objectCategory=person)(objectClass=user)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))`
  * Translation: *"Find objects where: All of these conditions are true: [Category is Person] AND [Object Class is User] AND NOT [Account is Disabled]"*
  * Raw: `(&(objectClass=group)(member:1.2.840.113556.1.4.1941:=CN=IT-Admins,OU=Groups,DC=corp,DC=local))`
  * Translation: *"Find groups where: Object Class is Group AND member matches recursively in chain to 'CN=IT-Admins,OU=Groups,DC=corp,DC=local'"*

---

## 💻 2. Extended LDAP-SQL Console & Execution Plan Analysis

The **LDAP-SQL Console** enables systems engineers to query the directory partition using standard SQL grammar instead of raw LDAP filters.

### Extended Grammar Specification
```sql
SELECT <expression1>, <expression2>, ...
FROM [SUBTREE | ONELEVEL | BASE]
WHERE <condition1> [AND <condition2> ...]
[LIMIT <n>]
```

### Supported Scalar Functions & Operators
* **String Concatenation (`||` or `CONCAT()`)**:
  `SELECT UPPER(displayName) || ' (' || sAMAccountName || ')' AS FullIdentity FROM SUBTREE`
* **Case Transforms**:
  `UPPER(attribute)`, `LOWER(attribute)`
* **Substring Extraction**:
  `SUBSTRING(attribute, startIndex, length)`
* **Length Check**:
  `LENGTH(attribute)`
* **Relational Operators**:
  `=`, `!=`, `LIKE` (`'val%'`, `'%val'`, `'%val%'`), `IS NULL` (`(!(attr=*))`), `IS NOT NULL` (`(attr=*)`).

### Example LDAP-SQL Queries
```sql
-- 1. Find all active marketing personnel with corporate emails
SELECT sAMAccountName, displayName, mail, department 
FROM SUBTREE 
WHERE objectClass = 'user' AND department = 'Marketing' AND mail IS NOT NULL

-- 2. Concatenate user display name and format uppercase department
SELECT sAMAccountName, UPPER(displayName) || ' [' || UPPER(department) || ']' AS Profile 
FROM SUBTREE 
WHERE objectClass = 'user' AND title LIKE '%Engineer%'
LIMIT 200

-- 3. Discover computers running outdated Windows builds
SELECT name, dNSHostName, operatingSystem, operatingSystemVersion 
FROM SUBTREE 
WHERE objectClass = 'computer' AND operatingSystem LIKE 'Windows Server%'
```

### EXPLAIN Query Plan Analysis (`BtnSqlExplain`)
Clicking **⚡ EXPLAIN Query** parses the SQL statement and generates an operational execution plan before running:

```
+-----------------------------------------------------------------------------------+
| LDAP-SQL QUERY EXECUTION PLAN                                                     |
+-----------------------------------------------------------------------------------+
| • Query Statement: SELECT sAMAccountName, mail FROM SUBTREE WHERE department='IT' |
| • Target Base DN: DC=corp,DC=example,DC=com (Default Naming Context)              |
| • Search Scope: LDAP_SCOPE_SUBTREE (Recursive traversal)                          |
| • Generated RFC 4515 Filter: (&(objectClass=user)(department=IT))                 |
| • Projected Attributes: sAMAccountName, mail, distinguishedName                   |
| • Server-Side Paging: RFC 2696 Simple Paged Results Control (PageSize: 100)       |
| • Attribute Index Status: department (Indexed in AD Schema: Yes)                  |
| • Estimated Index Selectivity: HIGH (Candidate reduction ~92%)                    |
| • Sort Strategy: In-memory client sort by sAMAccountName                         |
+-----------------------------------------------------------------------------------+
```

---

## ☁️ 3. Bidirectional SCIM 2.0 (RFC 7644) $\leftrightarrow$ LDAP (RFC 4515) Translation

Cloud identity providers (Okta, Microsoft Entra ID, Google Workspace, PingFederate) communicate via the **SCIM 2.0** protocol (RFC 7643/7644). The studio includes an automated bidirectional filter translator (`Convert-ScimFilterToLdap` and `Convert-LdapFilterToScim`):

```mermaid
flowchart LR
    SCIM["RFC 7644 SCIM Filter<br/>userName sw 'admin' and active eq true"]
    LDAP["RFC 4515 LDAP Filter<br/>(&amp;(sAMAccountName=admin*)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))"]

    SCIM ==>|"Convert-ScimFilterToLdap"| LDAP
    LDAP ==>|"Convert-LdapFilterToScim"| SCIM
```

### Operator Mapping Reference
| SCIM 2.0 Operator | LDAP RFC 4515 Equivalent | Semantics |
| :--- | :--- | :--- |
| `eq` | `(attr=val)` | Equality |
| `ne` | `(!(attr=val))` | Inequality |
| `co` | `(attr=*val*)` | Contains substring |
| `sw` | `(attr=val*)` | Starts with prefix |
| `ew` | `(attr=*val)` | Ends with suffix |
| `pr` | `(attr=*)` | Presence / Not Null |
| `gt` / `ge` | `(attr>=val)` | Greater than or equal |
| `lt` / `le` | `(attr<=val)` | Less than or equal |
| `and` | `(&(filter1)(filter2))` | Conjunction |
| `or` | `(\|(filter1)(filter2))` | Disjunction |
| `not` | `(!(filter))` | Inversion |

### Modal Converter Assistant (`BtnConvertScim`)
In Directory Search, click **☁️ SCIM ↔ LDAP**:
* Paste a SCIM query from cloud logs (e.g. `emails[type eq "work"].value ew "@corp.com" and active eq true`).
* Click **Translate to LDAP**: Generates the exact RFC 4515 filter ready to execute against Active Directory.
* Conversely, paste an existing LDAP filter to generate the RFC 7644 SCIM expression for cloud provisioning rules.

---

## 📤 4. Multi-Format Data Export Suite

Both Directory Search and LDAP-SQL results can be exported in five enterprise data formats:

1. **CSV / TSV (`Export-ADDataToCsv`)**:
   * Formatted with UTF-8 encoding and configured delimiter (`,` or `;`). Includes all projected columns.
2. **JSON (`Export-ADDataToJson`)**:
   * Produces structured arrays of JSON objects with formatted arrays for multi-valued attributes (`proxyAddresses`, `memberOf`).
3. **RFC 2849 LDIF (`Export-ADDataToLdif`)**:
   * Formats directory objects into standard LDIF records complete with base64 encoding for binary or UTF-8 characters.
4. **DSML v2 XML (`Export-ADDataToDsml`)**:
   * Generates OASIS Directory Services Markup Language (DSML v2) XML envelopes (`xmlns="urn:oasis:names:tc:DSML:2:0:core"`):
     ```xml
     <?xml version="1.0" encoding="UTF-8"?>
     <batchResponse xmlns="urn:oasis:names:tc:DSML:2:0:core">
       <searchResponse>
         <searchResultEntry dn="CN=John Doe,OU=Users,DC=corp,DC=example,DC=com">
           <attr name="sAMAccountName"><value>jdoe</value></attr>
           <attr name="mail"><value>jdoe@corp.example.com</value></attr>
         </searchResultEntry>
       </searchResponse>
     </batchResponse>
     ```
5. **RFC 7643 SCIM 2.0 JSON (`Export-ADDataToScim`)**:
   * Transforms directory records into standard SCIM `User` (`urn:ietf:params:scim:schemas:core:2.0:User`) and `Group` resources ready for API consumption.
