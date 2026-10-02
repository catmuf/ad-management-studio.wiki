# Object Compare & LDIF Studio Guide

Active Directory Management Studio provides two powerful tools for inspecting differences and executing scripted batch modifications: **Object Compare & Diff** and **RFC 2849 LDIF Studio**.

---

## 1. Object Compare & Diff Engine

The **Object Compare** tool reconciles differences between any two Active Directory objects (Users, Computers, Groups, or OUs).

```mermaid
graph LR
    ObjA["Object A (e.g. Template User)"] --> Engine["⚖️ Diff Engine (Compare-ADObjects)"]
    ObjB["Object B (e.g. New User)"] --> Engine
    Engine --> DiffGrid["Reconciliation DataGrid<br/>Status Badges &amp; Values"]
    DiffGrid --> Filter["Toggle 'Show Differences Only'"]
    DiffGrid --> Export["Export Diff to CSV"]
```

### Reconciliation Badges
- 🟢 **Identical**: Attribute is present on both objects with identical values.
- 🟡 **Different**: Attribute is present on both objects, but the values differ.
- 🔴 **Only in Object A**: Attribute is populated on Object A, but absent or null on Object B.
- 🔵 **Only in Object B**: Attribute is populated on Object B, but absent or null on Object A.

### Use Cases
1. **Verifying Provisioning Templates**: Ensure that a newly created user has the exact same security group memberships and departmental attributes as the designated department template.
2. **Domain Controller Replication Drift**: Compare identical computer objects across different sites to isolate metadata discrepancies.
3. **Change Auditing**: Compare an account against an archived snapshot to review unauthorized modifications.

---

## 2. RFC 2849 LDIF Studio

The **LDIF Studio** allows you to author, validate, and execute standard LDAP Data Interchange Format scripts.

```mermaid
flowchart TD
    Edit["Write or Load LDIF Script in TxtLdifEditor"] --> DryRun["Click 'Validate / Dry-Run'"]
    DryRun --> Log1["Inspect Syntax &amp; Dry-Run Log in TxtLdifLog"]
    Log1 --> Decision{"Is Validation Successful?"}
    Decision -- No --> Fix["Fix Syntax Errors"]
    Fix --> Edit
    Decision -- Yes --> Confirm["Click 'Execute LDIF Live' &amp; Confirm"]
    Confirm --> LiveLog["Live Directory Modifications Applied"]
```

### Two-Stage Safety Model
1. **Stage 1 (Dry-Run / Syntax Validation)**:
   - Validates RFC 2849 formatting rules.
   - Detects missing `dn:`, missing blank line separators, or invalid `changetype` values.
   - Previews the operation without modifying directory objects.
2. **Stage 2 (Live Execution)**:
   - Prompts for explicit confirmation.
   - Applies updates to the live domain controller and logs results with transaction timestamps.

### LDIF Directives Reference

#### 1. Modify Existing Attributes
```ldif
dn: CN=Jane Doe,OU=Users,DC=corp,DC=example,DC=com
changetype: modify
replace: department
department: Information Technology
-
replace: title
title: Senior Systems Administrator
-
```

#### 2. Provision New User
```ldif
dn: CN=Alice Smith,OU=Engineering,DC=corp,DC=example,DC=com
changetype: add
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: user
cn: Alice Smith
givenName: Alice
sn: Smith
displayName: Alice Smith
sAMAccountName: asmith
userPrincipalName: asmith@corp.example.com
userAccountControl: 512
```

#### 3. Delete an Object
```ldif
dn: CN=Obsolete User,OU=Staging,DC=corp,DC=example,DC=com
changetype: delete
```
