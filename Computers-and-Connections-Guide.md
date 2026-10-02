# Computers Inventory & Connections Guide

This guide covers managing domain computers and configuring multiple directory connection profiles with diagnostic telemetry.

---

## 1. Computers Inventory

The **Computers** workspace provides a comprehensive inventory of all computer accounts joined to the Active Directory domain.

```mermaid
graph TD
    Search["Search by Computer Name, Hostname, or OS"] --> Grid["Computers DataGrid"]
    Grid --> Select{"Select Computer"}
    Select --> Attr["Click 'Raw Attributes' -> Inspect Computer Object"]
    Select --> Compare["Click 'Compare' -> Compare Computer Metadata"]
    Select --> Export["Click 'Export CSV' -> Export Fleet Inventory"]
```

### Displayed Metadata
- **Computer Name**: NetBIOS host identifier (`sAMAccountName` stripped of trailing `$`).
- **DNS Hostname**: Fully qualified domain name (e.g. `ws-marketing01.corp.example.com`).
- **Operating System**: Operating system product string (e.g. `Windows 11 Enterprise`, `Windows Server 2022 Standard`).
- **Version**: OS build and release version (e.g. `10.0 (22631)`).
- **Status**: Enabled or Disabled account status badge.
- **Last Logon**: Timestamp of the most recent domain authentication.
- **OU Location**: Canonical path of the hosting Organizational Unit.

---

## 2. Connection Profiles & Live Diagnostics

The **Connections** workspace manages multi-environment profiles (Production, Staging, Lab, DMZ) and performs socket connectivity tests.

```mermaid
flowchart TD
    ProfileList["Select or Create Connection Profile"] --> Config["Configure Server Host, Port, SSL &amp; Auth"]
    Config --> Test["Click 'Test Connection Diagnostics'"]
    Test --> TCP["Test-NetConnection (TCP Port 389 / 636)"]
    TCP --> Ping["Round-Trip Latency Measurement"]
    Ping --> RootDSE["Query LDAP RootDSE Naming Contexts"]
    RootDSE --> Report["Diagnostics Telemetry Card Updated"]
```

### Profile Configuration Options
- **Profile Name**: Friendly profile label.
- **Server / Host**: Fully Qualified Domain Name (FQDN) or IP address of the target Domain Controller. Leave empty for auto-discovery.
- **LDAP Port**:
  - `389`: Standard LDAP
  - `636`: LDAPS (LDAP over SSL/TLS)
  - `3268`: Active Directory Global Catalog
  - `3269`: Global Catalog over SSL
- **Use SSL / LDAPS**: Enables TLS encryption.
- **Search Base DN**: Optional override for root searches (e.g. `OU=BranchOffices,DC=corp,DC=example,DC=com`).

### Live Diagnostics Report
- **Target Server**: Resolved FQDN.
- **IP Address**: Resolved IPv4 / IPv6 address.
- **Port Status**: Socket status (`OPEN` or `CLOSED / FILTERED`).
- **Round-Trip Latency**: Ping and LDAP bind response time in milliseconds.
- **RootDSE Default NC**: Verified default naming context (e.g. `DC=corp,DC=example,DC=com`).
