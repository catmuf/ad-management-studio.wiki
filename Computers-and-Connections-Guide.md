# Computers Inventory & Connections Guide

Active Directory Management Studio provides centralized inventory tracking for domain-joined computer assets alongside network infrastructure diagnostics, DNS auto-discovery, live server telemetry, and multi-profile connection management.

---

## 💻 Computer Fleet Inventory

The **Computers** workspace provides a comprehensive inventory of all workstation and member server accounts joined to the Active Directory domain.

```mermaid
flowchart TD
    Search["Search Fleet (Name, Hostname, OS, Version)"] --> Grid["Computers DataGrid (GridComputers)"]
    Grid --> Select{"Select Computer Object"}

    Select --> Context["'Use With...' Context Menu"]
    Context --> ACL["🛡️ ACL Browser (AclBrowserDialog.xaml)"]
    Context --> SpnTest["🎟️ Test SPN Ticket (Test-KerberosSpnTicket)"]
    Context --> MultiDC["⚡ Multi-DC Real-Time Last Logon"]
    Context --> Compare["⚖️ Object Compare"]
    Context --> Detached["🪟 Detached Floating Grid"]

    Select --> Export["📤 Export Fleet Inventory<br/>(CSV, JSON, LDIF, SCIM)"]
```

### Displayed Computer Metadata
* **Computer Name**: NetBIOS hostname identifier (`sAMAccountName` stripped of trailing `$`).
* **DNS Hostname**: Fully qualified domain name (e.g. `ws-marketing01.corp.example.com`).
* **Operating System**: OS edition and flavor (e.g. `Windows 11 Enterprise`, `Windows Server 2022 Datacenter`, `Ubuntu 22.04 LTS`).
* **OS Build & Version**: Detailed build release (e.g. `10.0 (22631)`).
* **Account Status**: Visual badge (Active 🟢 vs. Disabled 🔴) derived from bit 2 of `userAccountControl`.
* **Last Logon**: Timestamp of the most recent domain authentication, with real-time multi-DC consensus queries available on demand.
* **OU Location**: Canonical container path indicating the hosting Organizational Unit.

---

## 🔍 DNS SRV Domain Controller Auto-Discovery & Health Benchmarking

In enterprise environments with distributed branch offices and multi-site forests, finding healthy domain controllers and benchmarking their latency is critical. The studio implements automated discovery via RFC 2782 DNS SRV records (`Find-ADDomainControllersViaDns`):

```mermaid
flowchart LR
    Domain["Target Domain Name<br/>(e.g. corp.example.com)"] --> QueryDNS["RFC 2782 DNS SRV Discovery"]

    QueryDNS --> SRV1["_ldap._tcp.dc._msdcs.<Domain><br/>(Standard DCs, Port 389)"]
    QueryDNS --> SRV2["_ldap._tcp.pdc._msdcs.<Domain><br/>(PDC Emulator, Port 389)"]
    QueryDNS --> SRV3["_kerberos._tcp.dc._msdcs.<Domain><br/>(Kerberos KDC, Port 88)"]
    QueryDNS --> SRV4["_gc._tcp.<Domain><br/>(Global Catalog, Port 3268)"]

    SRV1 & SRV2 & SRV3 & SRV4 --> Probe["Async Socket Health Probe &amp;<br/>Latency Measurement (ms)"]
    Probe --> Results["Health Benchmarking Grid<br/>(GridDnsDiscoveredDCs)"]
    Results --> Connect["⚡ Use as Active Profile"]
```

### Auto-Discovery Workflow
1. Navigate to **Connections** > **DNS Discovery**.
2. Enter the domain name and click **🔍 Discover Domain Controllers** (`BtnRunDnsDiscovery`).
3. The engine resolves all domain controller locator records and performs asynchronous TCP socket probes:
   * **Service & Role**: Identifies standard DCs, Primary Domain Controller (PDC) Emulators, Kerberos KDCs, and Global Catalogs.
   * **Host Name & IP Address**: Resolves FQDN and IPv4/IPv6 addresses.
   * **Latency (ms)**: Measures precise round-trip response time in milliseconds.
   * **Port Status**: Confirms whether ports 389, 88, 3268, or 636 are open or filtered.
4. Click **⚡ Use as Active Profile** to immediately switch the studio's active session to the fastest, healthiest Domain Controller.

---

## 🖥️ Server Monitor Telemetry Workspace (`PanelServerMonitor`)

The **Server Monitor** workspace (`NavServerMonitor` / `PanelServerMonitor`) provides real-time directory controller capabilities, supported LDAP RFC controls, functional levels, naming contexts, and operational telemetry:

```
+---------------------------------------------------------------------------------------------------------+
| 🖥️ LDAP Server Monitor & RootDSE Telemetry                    [ 🔄 Refresh Telemetry ] [ 📤 Export Specs ]|
+---------------------------------------------------------------------------------------------------------+
| +-----------------------------------------------+ +---------------------------------------------------+ |
| | DOMAIN CONTROLLER & FUNCTIONAL LEVEL          | | PDC EMULATOR & OPERATIONAL TELEMETRY              | |
| | • Host Name (DNS): dc01.corp.example.com      | | • PDC Emulator: dc01.corp.example.com             | |
| | • LDAP Service Name: ldap/dc01.corp.example   | | • PDC Round-Trip Latency: 1.4 ms (Optimal 🟢)     | |
| | • Domain Functional Level: Windows 2016 (7)   | | • Time Skew vs DC: +0.02 seconds (Synchronized 🟢) | |
| | • Forest Functional Level: Windows 2016 (7)   | | • Server Role: Primary Domain Controller          | |
| | • Global Catalog Server: Yes (Port 3268)      | | • Highest Committed USN: 148,291,048              | |
| +-----------------------------------------------+ +---------------------------------------------------+ |
| +-----------------------------------------------+ +---------------------------------------------------+ |
| | ROOTDSE NAMING CONTEXTS                       | | SUPPORTED LDAP CAPABILITIES & RFC CONTROLS        | |
| | • Default: DC=corp,DC=example,DC=com          | | • Active Directory V61R2004                       | |
| | • Configuration: CN=Configuration,DC=corp...  | | • LDAP Paged Results (RFC 2696 - 1.2.840.113556)  | |
| | • Schema: CN=Schema,CN=Configuration,DC=corp  | | • Server-Side Sort (RFC 2891)                     | |
| | • DomainDnsZones: DC=DomainDnsZones,DC=corp   | | • Matching Rule In Chain (1.2.840.113556.1.4.1941)| |
| +-----------------------------------------------+ +---------------------------------------------------+ |
```

### Telemetry Metrics Monitored
* **Primary Domain Controller (PDC) Latency**: Live millisecond latency to the domain's authoritative time and security role holder.
* **Kerberos Time Skew**: Measures clock discrepancy between local workstation and target DC. Clocks drifting beyond 300 seconds (5 minutes) trigger Kerberos authentication failures (`KRB_AP_ERR_SKEW`).
* **RootDSE Capabilities**: Audits supported LDAP v3 controls and extensions (Paged Results, Server-Side Sort, DirSync, In-Chain rule).
* **Highest Committed USN**: Tracks local directory change velocity.

---

## 📡 Network & Diagnostics Workspace (`PanelNetworkDiagnostics`)

The **Network Diagnostics** workspace (`NavDiagnostics` / `PanelNetworkDiagnostics`) consolidates low-level network path, SMB share, certificate validation, and port troubleshooting into three dedicated diagnostic suites:

### 1. 7-Step UNC Share Accessibility Checker
Troubleshoots client access to SYSVOL, Netlogon, DFS namespaces, or departmental file shares. Evaluates all seven phases sequentially:
1. **DNS Host Resolution**: Resolves target server FQDN to IP address.
2. **ICMP Ping**: Measures raw network reachability and packet latency.
3. **RPC Endpoint Mapper (Port 135)**: Tests RPC socket accessibility.
4. **SMB Protocol Transport (Port 445)**: Validates SMB socket connection.
5. **NetShareGetInfo Probe**: Queries share availability via LanmanServer.
6. **Security & NTFS Permissions**: Checks access rights for the current Windows security token.
7. **Directory File Enumeration**: Verifies directory traversal and read capability.

### 2. Website Certificate & Revocation Auditor
Audits SSL/TLS certificates across LDAPS endpoints, ADFS servers, web applications, and internal PKI infrastructure:
* **Certificate Expiry Tracking**: Displays Subject, Issuer, Serial Number, and remaining days until expiration.
* **CRL & OCSP Revocation Checking**: Directly queries Certificate Revocation Lists (CRL) and Online Certificate Status Protocol (OCSP) responders. Flags Win32 error `0x80092013` (*The revocation function was unable to check revocation for the certificate*).
* **SAN Validation**: Validates Subject Alternative Names for domain controller certificates.

### 3. DC Resolution & Port Scanner Profiles
Performs targeted port scans against Domain Controllers using pre-defined administrative profiles:

| Profile | Target Ports Tested | Service Scope |
| :--- | :--- | :--- |
| **StandardAD** | `389` (LDAP), `88` (Kerberos), `53` (DNS), `445` (SMB), `135` (RPC) | Core domain authentication & policy processing. |
| **FullAD** | StandardAD + `636` (LDAPS), `3268` (GC), `3269` (GC SSL), `464` (KPASSWD) | Complete enterprise directory services. |
| **GlobalCatalog** | `3268` (TCP GC), `3269` (TCP GC SSL) | Cross-domain forest searches & UPN lookups. |
| **Authentication** | `88` (Kerberos TCP/UDP), `464` (KPASSWD), `389` (LDAP) | User logon and credential changes. |

* **DsGetDcName Simulator**: Emulates the Windows Netlogon DC locator discovery algorithm, verifying site names, client IP subnet mappings, and closest DC affinity.

---

## 🔌 Multi-Profile Connection Manager (`ConnectionDialog.xaml`)

The **Connections** panel manages directory profiles across multi-forest environments, lab domains, and DMZ partitions:

### Profile Configuration
* **Profile Name**: Descriptive label (e.g. `Production Forest`, `Staging Lab`, `Azure AD DS`).
* **Target Server / Host**: Specific Domain Controller FQDN or IP address. Leave blank to trigger automatic DNS SRV discovery.
* **Directory Ports**:
  * `389`: Standard LDAP v3 (StartTLS supported).
  * `636`: LDAPS (LDAP over SSL/TLS).
  * `3268`: Active Directory Global Catalog.
  * `3269`: Global Catalog over SSL.
* **Root Search Base Override**: Restricts global queries to a specific branch (e.g. `OU=Europe,DC=corp,DC=example,DC=com`).
* **Authentication Mode**:
  * Current Windows Credentials (Single Sign-On via Kerberos/NTLM).
  * Explicit Alternate Credentials (Username, Domain, SecureString Password).
* **Live Socket Diagnostics**: The **Test Connection** button immediately benchmarks TCP handshake latency and reads `defaultNamingContext`.
