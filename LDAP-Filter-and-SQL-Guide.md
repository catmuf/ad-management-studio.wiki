# LDAP Filter & SQL Guide

Active Directory Management Studio provides two complementary mechanisms to query the directory database: the **Visual LDAP Filter Builder** (Directory Search) and the **LDAP-SQL Console**.

---

## 1. Visual LDAP Filter Builder

The **Directory Search** workspace allows you to visually configure complex queries while observing the resulting RFC 4515 LDAP filter string.

```mermaid
flowchart TD
    A["Select Base DN (e.g. DC=corp,DC=example,DC=com)"] --> B["Select Scope (Subtree / OneLevel / Base)"]
    B --> C{"Use Preset or Custom?"}
    C -- Preset --> D["Select Preset (e.g. Locked Out Accounts)"]
    C -- Custom --> E["Choose Attribute, Operator &amp; Value"]
    E --> F["Click 'Insert Condition'"]
    D --> G["Filter Generated in TxtRawLdapFilter"]
    F --> G
    G --> H["Click 'Run Search' (Invoke-LdapQuery)"]
    H --> I["Results Grid + Export to CSV/JSON/LDIF"]
```

### Search Scopes
1. **Subtree**: Searches the target Base DN and all nested child containers and OUs recursively. (Recommended for global searches).
2. **OneLevel**: Searches only immediate direct children of the target Base DN. (Useful for checking direct OU contents).
3. **Base**: Evaluates only the exact object specified by the Base DN. (Used for reading RootDSE or object-level attributes).

### Condition Builder Operators
| Operator | Generates | Description | Example |
| :--- | :--- | :--- | :--- |
| `=` | `(attr=val)` | Exact equality | `(department=Finance)` |
| `starts with` | `(attr=val*)` | Prefix wildcard | `(displayName=John*)` |
| `ends with` | `(attr=*val)` | Suffix wildcard | `(mail=*@example.com)` |
| `contains` | `(attr=*val*)` | Substring match | `(description=*Contractor*)` |
| `* is present` | `(attr=*)` | Attribute exists and is not null | `(mail=*)` |
| `!=` | `(!(attr=val))` | Logical NOT / Negation | `(!(department=Sales))` |

---

## 2. Advanced LDAP Filter Syntax Reference

Active Directory supports specialized matching rule Object Identifiers (OIDs) for bitwise logic and recursive hierarchy resolution:

### Bitwise Rules
- **LDAP_MATCHING_RULE_BIT_AND**: `1.2.840.113556.1.4.803`
  - Evaluates true if any of the specified bits are set.
  - *Example*: Disabled accounts $\rightarrow$ `(userAccountControl:1.2.840.113556.1.4.803:=2)`
  - *Example*: Passwords never expire $\rightarrow$ `(userAccountControl:1.2.840.113556.1.4.803:=65536)`
- **LDAP_MATCHING_RULE_BIT_OR**: `1.2.840.113556.1.4.804`

### In-Chain / Recursive Group Matching
- **LDAP_MATCHING_RULE_IN_CHAIN**: `1.2.840.113556.1.4.1941`
  - Resolves nested group memberships recursively without multiple queries.
  - *Example*: Find all users who are direct OR indirect members of `IT-Admins`:
    ```ldap
    (memberOf:1.2.840.113556.1.4.1941:=CN=IT-Admins,OU=Groups,DC=corp,DC=example,DC=com)
    ```

---

## 3. LDAP-SQL Console

The **LDAP-SQL Console** enables administrators to query directory objects using standard SQL grammar:

### Syntax
```sql
SELECT <attribute1>, <attribute2>, ... 
FROM [SUBTREE | ONELEVEL | BASE] 
WHERE <condition1> [AND <condition2> ...]
[LIMIT <n>]
```

### Supported Keywords & Operators
- `SELECT`: Comma-separated list of Active Directory attribute names (e.g. `sAMAccountName`, `displayName`, `mail`, `department`).
- `FROM`: Directory search scope (`SUBTREE`, `ONELEVEL`, `BASE`). Defaults to `SUBTREE`.
- `WHERE`: Logical conditions using `=`, `!=`, `LIKE`, `IS NULL`, and `IS NOT NULL`.
- `LIMIT`: Cap result set count (e.g. `LIMIT 100`).

### Practical SQL Queries
```sql
-- 1. Find all active users with an email address
SELECT sAMAccountName, displayName, mail, department 
FROM SUBTREE 
WHERE objectClass = 'user' AND mail IS NOT NULL

-- 2. List all Windows Server computers
SELECT name, dNSHostName, operatingSystem 
FROM SUBTREE 
WHERE objectClass = 'computer' AND operatingSystem LIKE 'Windows Server%'

-- 3. Find disabled accounts
SELECT sAMAccountName, displayName, userAccountControl 
FROM SUBTREE 
WHERE userAccountControl = '514'
```

### Exporting Search Results
Both Directory Search and LDAP-SQL results can be immediately exported with one click:
- **📤 Export CSV**: Formats data with UTF-8 encoding and your preferred delimiter.
- **📋 Export JSON**: Produces structured JSON objects for CI/CD or REST APIs.
- **📜 Export LDIF**: Produces RFC 2849 LDIF records for migration scripts.
