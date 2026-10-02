# Raw Attribute Editor & UAC Bitmask Guide

The **Raw Attribute Editor** provides low-level visibility and modification capabilities for any object in the directory partition, giving you complete access beyond standard graphical property sheets.

```mermaid
graph TD
    DN["Enter Target Object DN or sAMAccountName"] --> Load["Click 'Load Attributes'"]
    Load --> Grid["DataGrid Displays All Attributes<br/>Name, Value, Type, Count, Operational"]
    Grid --> Select{"Select Attribute"}
    Select -- String / Date / Int --> Mode1["Mode 1: String Editor<br/>Text area &amp; Clear button"]
    Select -- Multi-Valued --> Mode2["Mode 2: Multi-Valued Editor<br/>List items, Add &amp; Remove"]
    Select -- userAccountControl --> Mode3["Mode 3: UAC Bitmask Decoder<br/>Checkboxes for all 18 flags<br/>Live Hex/Dec computation"]
```

---

## 1. Navigating the Attribute Grid

When an object is loaded, the grid displays:
- **Attribute Name**: Active Directory LDAP display name (e.g. `sAMAccountName`, `userAccountControl`, `pwdLastSet`).
- **Value (Decoded)**: High-level human-readable representation:
  - Dates and timestamps (`LargeInteger` / FileTime) are automatically converted to local and UTC time strings.
  - SIDs (`objectSid`) are converted to standard `S-1-5-...` strings.
  - GUIDs (`objectGUID`) are converted to registry-format UUIDs.
  - UAC values are decoded with their friendly name.
- **Type**: Declared syntax (e.g. `Unicode String`, `Integer`, `LargeInteger`, `MultiValued Array`).
- **Count**: Number of discrete values contained within the attribute.
- **Operational**: Indicates whether the attribute is computed on demand by the domain controller.

---

## 2. Multi-Mode Attribute Editing

Double-clicking any row opens the **Attribute Edit Dialog**:

### Mode 1: Single-Valued Editor
- Standard input box for scalar values.
- Press **Clear Value** to remove the attribute completely on save.

### Mode 2: Multi-Valued Array Editor
Used for attributes like `proxyAddresses`, `otherHomePhone`, `description`, and `memberOf`.
- **Add Value**: Type the new value in the text box and click **➕ Add**.
- **Remove Value**: Select an item in the list and click **➖ Remove Selected**.
- Existing entries remain completely intact.

### Mode 3: UserAccountControl (UAC) Bitmask Decoder
The `userAccountControl` attribute stores account configuration as an integer bitmask.

```
Computed Value: 512 (0x0200: NORMAL_ACCOUNT)
[ ] ACCOUNTDISABLE (0x0002)
[ ] LOCKOUT (0x0010)
[ ] PASSWD_NOTREQD (0x0020)
[X] NORMAL_ACCOUNT (0x0200)
[ ] DONT_EXPIRE_PASSWORD (0x10000)
```

#### Presets
- **Preset: Normal User (512)**: Clears all other flags and sets `NORMAL_ACCOUNT`.
- **Preset: Disabled User (514)**: Sets `NORMAL_ACCOUNT` and `ACCOUNTDISABLE`.
- **Toggle DONT_EXPIRE_PASSWORD**: Adds or removes `65536` from the bitmask.

#### Complete UAC Flags Reference Table
| Hex Value | Decimal | Flag Identifier | Security Description |
| :--- | :--- | :--- | :--- |
| `0x0001` | 1 | `SCRIPT` | The logon script is executed. |
| `0x0002` | 2 | `ACCOUNTDISABLE` | The user account is disabled. |
| `0x0008` | 8 | `HOMEDIR_REQUIRED` | The home folder is required. |
| `0x0010` | 16 | `LOCKOUT` | The account is currently locked out. |
| `0x0020` | 32 | `PASSWD_NOTREQD` | No password is required. |
| `0x0040` | 64 | `PASSWD_CANT_CHANGE` | The user cannot change the password. |
| `0x0080` | 128 | `ENCRYPTED_TEXT_PWD_ALLOWED` | Reversible encryption allowed for password. |
| `0x0100` | 256 | `TEMP_DUPLICATE_ACCOUNT` | Temporary duplicate account. |
| `0x0200` | 512 | `NORMAL_ACCOUNT` | Default account type for typical users. |
| `0x0800` | 2048 | `INTERDOMAIN_TRUST_ACCOUNT` | Account for a domain trust. |
| `0x1000` | 4096 | `WORKSTATION_TRUST_ACCOUNT` | Computer join account. |
| `0x2000` | 8192 | `SERVER_TRUST_ACCOUNT` | Domain controller computer account. |
| `0x10000` | 65536 | `DONT_EXPIRE_PASSWORD` | The password will never expire. |
| `0x20000` | 131072 | `MNS_LOGON_ACCOUNT` | MNS logon account. |
| `0x40000` | 262144 | `SMARTCARD_REQUIRED` | Requires smartcard authentication. |
| `0x80000` | 524288 | `TRUSTED_FOR_DELEGATION` | Account is trusted for Kerberos delegation. |
| `0x100000` | 1048576 | `NOT_DELEGATED` | Account cannot be delegated. |
| `0x200000` | 2097152 | `USE_DES_KEY_ONLY` | Restrict account to DES encryption. |
| `0x400000` | 4194304 | `DONT_REQ_PREAUTH` | Pre-authentication not required. |
