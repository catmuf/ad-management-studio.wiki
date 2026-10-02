# User Management Guide

The **Users** module in Active Directory Management Studio gives you a full suite of administrative actions for managing the complete lifecycle of Active Directory user accounts.

---

## 🧭 User Lifecycle Flow

```mermaid
flowchart TD
    Start(["Start Action"]) --> Action{Choose Action}

    Action -->|"Create User"| NewUser["Open User Dialog<br/>(Profile, Org, Credentials, Target OU)"]
    NewUser --> ValidateUser{"Validate Inputs &amp;<br/>Username Collision"}
    ValidateUser -->|"Valid"| CommitCreate["Commit: New-ADUser<br/>Set initial password &amp; policies"]
    ValidateUser -->|"Collision/Error"| NewUser

    Action -->|"Search &amp; Filter"| Search["Live Search across Name, Email, Title<br/>Status Filter: Active / Disabled / Locked"]
    Search --> Grid["Display Results in DataGrid<br/>with Color Badges"]

    Action -->|"Account Maintenance"| Maintenance{Select Action}
    Maintenance -->|"Reset Password"| PWDlg["Password Dialog<br/>Generate random strong password<br/>Require change at logon / Unlock"]
    Maintenance -->|"Unlock Account"| Unlock["Unlock-ADAccount"]
    Maintenance -->|"Enable / Disable"| Toggle["Enable-ADAccount / Disable-ADAccount"]
    Maintenance -->|"Move OU"| MoveDlg["Move Dialog<br/>Select destination OU"]
    Maintenance -->|"Delete"| DelConfirm{"Safety Confirmation Modal"}
    DelConfirm -->|"Confirmed"| Delete["Remove-ADUser"]
```

---

## 🔍 Searching and Filtering Users

The top toolbar of the Users tab allows you to rapidly pinpoint any account in your directory:

1. **Search Box**:
   * Searches across Display Name, First Name, Last Name, `SamAccountName`, `UserPrincipalName`, `EmailAddress`, `EmployeeID`, `Title`, and `Description`.
   * Press <kbd>Enter</kbd> or click **Search** to execute.
2. **Status Filter**:
   * **All Statuses**: Shows all users in the directory.
   * **Active Only**: Filters for accounts that are enabled and not locked out.
   * **Disabled Only**: Displays accounts where `Enabled -eq $false`.
   * **Locked Only**: Displays accounts currently locked due to invalid password attempts.
3. **OU Scope Filter**:
   * Allows you to restrict the user query to a specific Organizational Unit or search the entire domain tree.

---

## ➕ Creating a User

Click the primary blue **➕ New User** button on the toolbar or dashboard to open the creation dialog.

### 1. Profile Tab
* **First & Last Name**: Required.
* **Display Name**: Automatically generated as `FirstName LastName` or customizable.
* **Username (`SamAccountName`)**:
  * Click **Auto Suggest** to generate a collision-free username based on your configured pattern (e.g. `first.last`, `flast`, `firstl`).
  * The system immediately checks Active Directory to ensure the username is not already taken.
* **UPN**: User Principal Name (e.g. `john.doe@yourdomain.com`).
* **Email Address**: Corporate email address.
* **Employee ID / DNI / NIE**: Optional employee number or identification document.
* **Description**: Account notes or description.

### 2. Organization Tab
* **Job Title**: Official role/cargo (e.g. *Senior Systems Administrator*).
* **Department**: Organizational department (e.g. *Information Technology*).
* **Company**: Organization / Subsidiary name.
* **Office Location**: Facility or site name.
* **Logon Script Path**: Optional batch or PowerShell logon script.

### 3. Password & Security Tab
* **Account Password**: Enter a password or click **🎲 Generate Strong Password**.
* **Password Generation**: Produces a cryptographically secure 16-character password meeting domain complexity rules.
* **Policies**:
  * ☑ *User must change password at next logon* (Checked by default for security).
  * ☐ *Password never expires*.
  * ☑ *Account is enabled*.

### 4. Target OU Tab
* Select the destination Organizational Unit from the dropdown list.
* The full Distinguished Name of the selected OU is previewed below the dropdown.

---

## 👁️ Inspecting User Details

Double-click any row in the Users DataGrid or select a user and click **👁️ Details** to view:
* **Profile & Org**: Full contact details, office, title, company, employee ID.
* **Security & Activity**:
  * Account Status badge (Active, Disabled, Locked)
  * Account SID and Object GUID
  * Full Distinguished Name
  * Last Logon timestamp
  * Password Last Set timestamp
  * Account creation and modification timestamps
* **Group Memberships**: A complete, sorted list of every security and distribution group the user belongs to.

---

## 🔑 Password Reset & Account Unlock

### Resetting a Password
1. Select a user and click **🔑 Reset Password** (or right-click > **Reset Password**).
2. Enter a new password or click **🎲 Generate** to generate a random compliant password.
3. Check **Unlock user account if currently locked out** to clear lockouts simultaneously.
4. Check **User must change password at next logon**.
5. Click **Reset Password**.

### Unlocking an Account
* If an account is locked due to bad password attempts, click the orange **Locked Out Accounts** card on the dashboard or select the user and click **🔓 Unlock**.

---

## 📂 Moving Users Between OUs

1. Select the user and click **📂 Move OU** (or right-click > **Move to Another OU**).
2. Select the destination Organizational Unit from the dropdown list.
3. Click **Move Object**. The user will immediately be transferred in Active Directory.

---

## 🗑️ Deleting a User

> [!WARNING]
> Deleting an Active Directory user is a permanent operation.

1. Select the user and click the red **🗑️ Delete** button (or right-click > **Delete User**).
2. A safety confirmation modal appears displaying the user's Display Name, SamAccountName, and full Distinguished Name.
3. Confirming with **Yes** executes `Remove-ADUser`.

---

## 📤 Exporting Users to CSV

Click **📤 Export CSV** on the toolbar to export all users or the currently filtered search results.
* Supported formats: CSV / TSV with UTF-8 encoding.
* Delimiter: Configurable via Settings (`;` recommended for European Excel, `,` for standard CSV).
