# Schema Browser & Bulk Operations Guide

Active Directory Management Studio provides dedicated tools to inspect schema definitions and execute mass modifications across multiple directory objects.

---

## 1. Active Directory Schema Browser

The **Schema Browser** queries the directory Schema partition (`CN=Schema,CN=Configuration,DC=...`) to provide quick reference to all object classes and attributes.

```mermaid
graph LR
    Toggle{"Toggle Selector"} -- Object Classes --> Classes["Query 'classSchema'<br/>Name, OID, Superior Classes, Class Type"]
    Toggle -- Attribute Types --> Attrs["Query 'attributeSchema'<br/>Name, OID, Syntax, Multi-Valued, SystemFlags"]
    Classes --> Filter["Filter / Search by Name or OID"]
    Attrs --> Filter
    Filter --> Grid["Tabular Results View"]
```

### Schema Classes
- **Class Name**: Active Directory LDAP class name (e.g. `user`, `group`, `organizationalUnit`, `computer`).
- **OID**: Unique ASN.1 Object Identifier assigned to the class.
- **Superior Classes**: Parent inheritance chain (e.g. `user` inherits from `organizationalPerson` $\rightarrow$ `person` $\rightarrow$ `top`).
- **Class Type**:
  - *Structural*: Concrete classes that can be instantiated as directory objects.
  - *Abstract*: Base templates that can only be inherited from.
  - *Auxiliary*: Trait extensions that can be attached to other classes.

### Attribute Types
- **Attribute Name**: LDAP display name (e.g. `sAMAccountName`, `userPassword`, `mail`).
- **OID**: Unique attribute identifier.
- **Syntax**: Underlying storage representation (e.g. Unicode String, Integer, LargeInteger / FileTime, Octet String).
- **Multi-Valued**: Indicates whether the attribute can store an array of distinct values.

---

## 2. Bulk Operations Engine

The **Bulk Operations** workspace automates repetitive administrative updates on multiple directory accounts at once.

```mermaid
flowchart TD
    Target["Load Targets from User Grid or Search Results"] --> Op["Select Bulk Operation"]
    Op --> Params["Enter Attribute Name &amp; New Value"]
    Params --> Exec["Click 'Execute Bulk Operation'"]
    Exec --> Confirm{"Prompt Confirmation Dialog"}
    Confirm -- Yes --> Loop["Iterate Objects &amp; Apply Updates"]
    Loop --> Log["Transaction Log in TxtBulkLog"]
```

### Available Operations
1. **Set Attribute**: Updates a specific attribute across all target objects (e.g. updating `department` to `Information Security` or `company` to `Contoso Ltd`).
2. **Enable**: Activates disabled user accounts in bulk.
3. **Disable**: Deactivates user accounts in bulk (e.g. seasonal contractor offboarding).
4. **Unlock**: Clears account lockout flags across all selected accounts.
5. **RequirePasswordChange**: Sets `pwdLastSet = 0` requiring all selected users to change passwords at their next logon.
6. **MoveOU**: Migrates all target accounts into a specified destination Organizational Unit.
