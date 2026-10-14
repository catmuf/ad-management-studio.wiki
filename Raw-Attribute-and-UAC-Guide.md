# Raw Attribute Editor & UAC Bitmask Guide

The **Raw Attribute Editor** provides low-level visibility and granular modification capabilities for any object in the Active Directory database. Beyond standard graphical properties dialogs, it provides direct access to every schema-defined attribute, operational attribute, and constructed metadata value.

---

## 🏷️ Attribute Editor Architecture

```mermaid
flowchart TD
    Target["Enter Target Object DN or sAMAccountName<br/>(or Right-Click -> 'Use With...' -> Attribute Editor)"] --> Load["Click 'Load Attributes'<br/>(Get-ADObjectRawAttributes)"]
    Load --> Grid["Attribute DataGrid (GridRawAttributes)<br/>Name, Value, Syntax Type, Count, Operational Tag"]
    Grid --> Select{"Select Attribute to Edit"}

    Select -->|"String, Int, Date"| Mode1["Mode 1: Single-Valued Scalar Editor"]
    Select -->|"Multi-Valued Arrays"| Mode2["Mode 2: Multi-Valued Array Manager"]
    Select -->|"userAccountControl"| Mode3["Mode 3: UAC Bitmask Decoder"]
    Select -->|"thumbnailPhoto, jpegPhoto"| Mode4["Mode 4: Photo / Avatar JPEG/PNG Editor"]
    Select -->|"userCertificate, cACert"| Mode5["Mode 5: X.509 Certificate Viewer (CryptoUI)"]
    Select -->|"OctetString, objectGUID"| Mode6["Mode 6: Hex / Binary &amp; ASN.1 BER Decoder"]
    Select -->|"postalAddress"| Mode7["Mode 7: RFC 4517 Postal Address Editor"]
    Select -->|"userPassword"| Mode8["Mode 8: Password Hash &amp; Bind Verifier"]
```

---

## 🎛️ The 8 Specialized Attribute Editing Modes

Double-clicking any attribute row in `GridRawAttributes` launches the intelligent **Attribute Edit Dialog** (`AttributeEditDialog.xaml`), which dynamically routes the attribute to one of eight specialized editors based on its LDAP syntax and attribute definition:

### Mode 1: Single-Valued Scalar Editor
* **Target Syntaxes**: Unicode String, Integer, LargeInteger, Boolean, DN strings.
* **Controls**: Multi-line expandable text area (`TxtStringValue`) with word wrap and Consolas typography.
* **Actions**:
  * **🗑️ Clear Value (`BtnClearValue`)**: Completely clears the attribute from the directory object upon saving.
  * **Set to 'Never' (0) (`BtnSetNever`)**: Sets integer timestamps (e.g. `accountExpires`) to 0 (`Never`).

### Mode 2: Multi-Valued Array Manager
* **Target Attributes**: `proxyAddresses`, `memberOf`, `otherHomePhone`, `servicePrincipalName`, `url`, `description`.
* **Controls**: Distinct item listbox (`ListMultiValues`) displaying current entries without concatenation artifacts.
* **Actions**:
  * **➕ Add (`BtnAddMultiValue`)**: Appends a new discrete value to the array.
  * **➖ Remove Selected (`BtnRemoveMultiValue`)**: Deletes the selected entry while leaving all other values intact.
  * Preserves array ordering and eliminates accidental overwrites of existing values.

### Mode 3: UserAccountControl (UAC) Bitmask Decoder
* **Target Attribute**: `userAccountControl`.
* **Controls**: Interactive checkbox list (`ItemsUacFlags`) representing all 18 standard Microsoft UAC bit flags.
* **Live Dynamic Computation**: Real-time recalculation of decimal, hexadecimal, and friendly bitwise sums (`TxtUacComputed`).
* **One-Click Presets**:
  * **Normal User (512 / `0x0200`)**: Resets flags to a standard active domain user.
  * **Disabled User (514 / `0x0202`)**: Sets `NORMAL_ACCOUNT` and `ACCOUNTDISABLE`.
  * **Toggle DONT_EXPIRE_PASSWORD**: Adds or removes `65536` (`0x10000`) safely.

### Mode 4: Photo / Avatar JPEG/PNG Import/Export
* **Target Attributes**: `thumbnailPhoto`, `jpegPhoto`.
* **Controls**:
  * Raw byte stream parser rendering an embedded image preview (`ImgPhotoPreview`).
  * Telemetry pane (`TxtPhotoDimensions`, `TxtPhotoSize`, `TxtPhotoFormat`) displaying pixel width/height and file size.
  * Warning guideline reminding operators of the Active Directory recommended $96 \times 96$ px (max 100 KB) threshold.
* **Actions**:
  * **📁 Load Image File (`BtnLoadPhoto`)**: Ingests local JPEG or PNG files, converting them into raw binary byte arrays.
  * **💾 Export Image (`BtnExportPhoto`)**: Exports the stored directory photo to disk.
  * **🗑️ Remove Photo (`BtnRemovePhoto`)**: Clears the avatar byte stream from the directory.

### Mode 5: X.509 Digital Certificate Viewer (CryptoUI Integration)
* **Target Attributes**: `userCertificate`, `cACertificate`.
* **Controls**:
  * Decodes DER-encoded ASN.1 byte streams into `[System.Security.Cryptography.X509Certificates.X509Certificate2]` objects.
  * Displays parsed certificate metadata: Subject, Issuer CA, Validity Period, Serial Number, SHA-1 Thumbprint, and Public Key Algorithm (`TxtCertAlgorithm`).
* **Actions**:
  * **📜 View in Windows Certificate Sheet (`BtnViewWindowsCert`)**: Invokes native Windows CryptoUI dialogs (`X509Certificate2UI.DisplayCertificate`) for complete certificate chain traversal and trust verification.
  * **💾 Export .CER File (`BtnExportCert`)**: Saves binary DER X.509 certificates to disk.
  * **📁 Import .CER File (`BtnImportCert`)**: Ingests new public certificates from disk.
  * **🗑️ Remove Certificate (`BtnClearCert`)**: Clears the certificate attribute.

### Mode 6: Hex / Binary Editor & ASN.1 / BER Decoder
* **Target Syntaxes**: Octet String, SID (`objectSid`), GUID (`objectGUID`), Security Descriptors (`nTSecurityDescriptor`).
* **Controls**:
  * Traditional byte-level hexadecimal editor (`TxtHexView`) formatted in 16-byte rows with offset counters and ASCII character interpretation.
  * Byte count metric (`TxtHexByteCount`).
* **Actions**:
  * **📋 Copy Hex String (`BtnCopyHex`)**: Copies formatted hex string to the clipboard.
  * **💾 Export / 📁 Import Binary File (`BtnExportBinary`, `BtnImportBinary`)**: Dumps or imports raw uncorrupted byte streams.
  * **ASN.1 Data Structure Viewer (`Asn1ViewerDialog.xaml`)**: Launches the standalone ASN.1/BER inspector providing a collapsible tree view of tags, lengths, and values (TLV) synchronized with a dual-pane hex dump.

### Mode 7: RFC 4517 Postal Address Editor
* **Target Attributes**: `postalAddress`, `registeredAddress`, `homePostalAddress`.
* **RFC Syntax Specification**: In RFC 4517, postal addresses represent physical multi-line addresses encoded as a single string separated by dollar signs (`$`), e.g.:
  `123 Main Street$Suite 400$Austin$TX 78701$USA`
* **Controls**:
  * **Freeform Multi-Line Text Area (`TxtPostalAddressLines`)**: Automatically expands dollar sign delimiters into natural newlines for editing and re-encodes back to RFC 4517 upon saving.
  * **Structured Helper Builder**: Dedicated input boxes for Street Address, City/Locality, State/Province, Postal/ZIP Code, and Country.
  * **Populate Address Lines (`BtnApplyPostalStructured`)**: Automatically formats structured fields into the standard address string with real-time directory preview (`TxtPostalRfcPreview`).

### Mode 8: Password Hash / Bind Verifier
* **Target Attributes**: `userPassword` (RFC 2307 OpenLDAP / Active Directory LDS password hashes).
* **Supported Schemes**: `{SSHA}` (Salted SHA-1), `{SHA256}`, `{SHA512}`, `{SHA}`, `{MD5}`, `{CLEARTEXT}`.
* **Controls & Actions**:
  * **⚡ Generate Hash (`BtnCalculateHash`)**: Takes a plain-text password, generates cryptographic salt, and produces standard `{SCHEME}base64` hashes.
  * **🔑 Verify Match (`BtnVerifyPlaintextHash`)**: Tests whether a supplied candidate password matches the existing directory hash by extracting the embedded salt and performing constant-time verification.
  * **⚡ Test LDAP Bind (`BtnTestLdapBindPassword`)**: Performs a live, out-of-band LDAP simple bind (`System.DirectoryServices.Protocols.LdapConnection`) against the object's Distinguished Name to verify credentials without modifying the directory.

---

## 🛡️ Microsoft UserAccountControl (UAC) Flag Matrix

The `userAccountControl` attribute stores account configuration as an integer bitmask. Below is the complete reference table for all 18 standard flags:

| Hex Value | Decimal | Flag Identifier | Security Description & Threat Implications |
| :--- | :--- | :--- | :--- |
| `0x0001` | 1 | `SCRIPT` | Logon script executed upon interactive authentication. |
| `0x0002` | 2 | `ACCOUNTDISABLE` | The user account is disabled. Prevents interactive and Kerberos logon. |
| `0x0008` | 8 | `HOMEDIR_REQUIRED` | Home folder is mandatory for successful session establishment. |
| `0x0010` | 16 | `LOCKOUT` | Account is locked out due to invalid password attempts exceeding domain policy. |
| `0x0020` | 32 | `PASSWD_NOTREQD` | **High Risk!** Account does not require a password. Flags potential compliance violation. |
| `0x0040` | 64 | `PASSWD_CANT_CHANGE` | User is prohibited from changing their own password. |
| `0x0080` | 128 | `ENCRYPTED_TEXT_PWD_ALLOWED` | **Critical Risk!** Stores reversible passwords in the directory. |
| `0x0100` | 256 | `TEMP_DUPLICATE_ACCOUNT` | Account for users whose primary account resides in another domain. |
| `0x0200` | 512 | `NORMAL_ACCOUNT` | Standard typical user account in Active Directory. |
| `0x0800` | 2048 | `INTERDOMAIN_TRUST_ACCOUNT` | Domain trust partner account for inter-forest replication. |
| `0x1000` | 4096 | `WORKSTATION_TRUST_ACCOUNT` | Computer join account for member workstations and servers. |
| `0x2000` | 8192 | `SERVER_TRUST_ACCOUNT` | Domain Controller computer account. |
| `0x10000` | 65536 | `DONT_EXPIRE_PASSWORD` | Password never ages or expires. Stale credential risk. |
| `0x20000` | 131072 | `MNS_LOGON_ACCOUNT` | Majority Node Set logon account. |
| `0x40000` | 262144 | `SMARTCARD_REQUIRED` | Requires smartcard / hardware PKI authentication for interactive logon. |
| `0x80000` | 524288 | `TRUSTED_FOR_DELEGATION` | **Severe Threat!** Account is trusted for unconstrained Kerberos delegation. TGTs forwarded to this host can be harvested. |
| `0x100000` | 1048576 | `NOT_DELEGATED` | Account is sensitive and cannot be delegated. Prevents impersonation attacks. |
| `0x200000` | 2097152 | `USE_DES_KEY_ONLY` | Restricts account to deprecated, cryptographically weak DES encryption. |
| `0x400000` | 4194304 | `DONT_REQ_PREAUTH` | **AS-REP Roasting Target!** Kerberos pre-authentication disabled. Attackers can request TGTs offline and crack hashes. |

---

## 🔄 Universal "Use With..." Context Menu Pivoting

Every row in the Raw Attribute Editor supports the universal **"Use With..."** diagnostic pivoting submenu:

* **🛡️ Open in ACL Browser**: Opens `AclBrowserDialog.xaml` to inspect the object's security descriptor and effective permissions.
* **⚖️ Compare with Another Object**: Dispatches the object to the difference reconciliation engine.
* **🎟️ Inspect Kerberos PAC Token**: Evaluates estimated token size ($1200 + 40d + 8s$).
* **📍 Locate in Directory Tree**: Navigates to the OU tree and highlights the object.
* **🪟 Copy to Detached Grid**: Clones the active attribute view into a floating modeless window.
* **📋 Copy Formatted Value**: Copies decoded attribute data to the clipboard.
