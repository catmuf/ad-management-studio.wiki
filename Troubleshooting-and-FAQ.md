# Troubleshooting & FAQ

This guide addresses common questions, connection troubleshooting, and solutions to frequent environmental issues.

---

## ❓ Frequently Asked Questions (FAQ)

### Does AD Management Studio modify the Active Directory Schema?
**No.** AD Management Studio uses only standard Microsoft Active Directory cmdlets and default schema attributes (`givenName`, `sn`, `mail`, `title`, `department`, `employeeID`, etc.). No schema changes are required.

### Do I need to be a Domain Admin to use the tool?
**No.** Any domain user can launch the tool to read directory objects. To create, edit, reset passwords, or delete objects, your account only needs standard delegated permissions on the target Organizational Units.

### Does the tool work over a VPN?
**Yes.** As long as your VPN connection routes DNS and standard Active Directory ports (TCP 389 for LDAP, TCP 636 for LDAPS, TCP 88 for Kerberos, TCP 9389 for ADWS), AD Management Studio functions normally.

### Can Helpdesk technicians use this tool safely?
**Yes.** Destructive operations (such as account deletion or OU removal) are guarded by confirmation modals displaying object identifiers to prevent accidental deletions.

---

## 🛠️ Common Errors & Solutions

### 1. `ActiveDirectory module is not installed or available`

#### Cause
The RSAT Active Directory PowerShell module is not installed on the workstation.

#### Solution
Open an **Elevated PowerShell** (Administrator) and run:

* On Windows 10 / 11:
  ```powershell
  Add-WindowsCapability -Online -Name "Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0"
  ```
* On Windows Server:
  ```powershell
  Install-WindowsFeature RSAT-AD-PowerShell
  ```

---

### 2. `The server is not operational` or `Unable to contact the server`

```mermaid
flowchart LR
    Admin["Client Workstation"] --"❌ Failed Connection"--> PortCheck{"Check TCP Ports"}
    PortCheck -->|Port 389 / 9389 blocked| FW["Check Firewall / VPN Routing"]
    PortCheck -->|DNS Unresolvable| DNS["Verify DC DNS IP in NIC settings"]
```

#### Cause
The client computer cannot resolve the domain name or cannot reach the Domain Controller over the network.

#### Solutions
1. **Verify DNS**: Ensure your network adapter's primary DNS points to a Domain Controller:
   ```powershell
   Resolve-DnsName corp.example.com
   ```
2. **Test LDAP Connectivity**:
   ```powershell
   Test-NetConnection -ComputerName "dc01.corp.example.com" -Port 389
   ```
3. **Specify Preferred DC**: If multiple DCs exist and one is offline, open `config.json` and specify a responsive Domain Controller in `"DomainController"`:
   ```json
   "Domain": {
     "DomainController": "dc01.corp.example.com"
   }
   ```

---

### 3. `Access is denied` (UnauthorizedAccessException)

#### Cause
Your current Windows user account does not have permission to perform the requested operation on the target Active Directory object or OU.

#### Solutions
* Verify that your account has delegated rights in Active Directory Users & Computers (**Delegate Control...** wizard on the target OU).
* Launch PowerShell with administrative credentials:
  ```powershell
  Start-Process powershell.exe -Credential (Get-Credential) -ArgumentList "-File .\main.ps1"
  ```

---

### 4. `Execution of scripts is disabled on this system`

#### Cause
Windows PowerShell script execution policy restricts running `.ps1` files.

#### Solution
Enable script execution for the current user:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Or launch with the `-ExecutionPolicy Bypass` argument:
```powershell
powershell.exe -ExecutionPolicy Bypass -File .\main.ps1
```

---

### 5. `The specified identity already exists`

#### Cause
Attempting to create a user with a `SamAccountName`, `UserPrincipalName`, or Display Name that already exists in the domain.

#### Solution
Click **Auto Suggest** in the user creation dialog or choose a distinct username. Active Directory requires `SamAccountName` and `UserPrincipalName` to be unique across the domain.
