# Active Directory Replication & Topology Guide
### Multi-Master Replication Mechanics, Metadata Forensics, Site Topology, Canary Probing & GPO Parity

Active Directory relies on a distributed multi-master replication topology to synchronize directory objects, schema definitions, and security policies across dozens or hundreds of Domain Controllers (DCs). Active Directory Management Studio incorporates a comprehensive replication and topology diagnostic suite matching and extending tools like **NetTools**, **Repadmin**, and **Softerra LDAP Administrator**.

This guide covers directory partition architecture, attribute-level replication metadata, canary latency benchmarking, overlapping subnet conflict detection, multi-DC real-time logon aggregation, and GPO SYSVOL consistency verification.

---

## 1. Multi-Master Directory Replication & Partition Architecture

Active Directory divides its directory database (`NTDS.dit`) into logical partitions called **Naming Contexts (NCs)**. Each partition replicates according to a distinct scope and topology.

```mermaid
graph TD
    subgraph Forest ["Forest-Wide Partitions (Replicated to All DCs in Forest)"]
        Schema["📚 Schema Naming Context<br/>CN=Schema,CN=Configuration,DC=corp,DC=local<br/>Object classes &amp; attribute definitions"]
        Config["⚙️ Configuration Naming Context<br/>CN=Configuration,DC=corp,DC=local<br/>Sites, Subnets, Links, Services &amp; Partitions"]
        ForestDNS["🌐 ForestDNS Application Partition<br/>DC=ForestDnsZones,DC=corp,DC=local<br/>Forest-wide Active Directory Integrated DNS"]
    end

    subgraph Domain ["Domain-Specific Partitions (Replicated to All DCs in Domain)"]
        DomainNC["👥 Domain Naming Context (defaultNamingContext)<br/>DC=corp,DC=local<br/>Users, Groups, Computers, OUs &amp; Security Descriptors"]
        DomainDNS["🌐 DomainDNS Application Partition<br/>DC=DomainDnsZones,DC=corp,DC=local<br/>Domain-specific DNS forward/reverse zones"]
    end

    subgraph Replication ["Replication Engines"]
        KCC["Knowledge Consistency Checker (KCC)<br/>Auto-computes spanning tree topology"]
        KCC --> Intra["Intra-Site Replication<br/>- RPC over IP (Port 135/49152+)<br/>- Change Notification (15s delay)<br/>- Uncompressed traffic"]
        KCC --> Inter["Inter-Site Replication<br/>- RPC or IP/SMTP<br/>- Scheduled intervals (15-180 min)<br/>- Compressed network traffic"]
    end

    Schema --> Replication
    Config --> Replication
    DomainNC --> Replication
```

### The Core Directory Partitions

1. **Domain Naming Context (`defaultNamingContext`)**:
   - Contains all identity objects: Users, Computers, Groups, Contacts, and Organizational Units.
   - Replicated to every domain controller within the specific domain (not replicated to other domains, except for partial attribute sets replicated to Global Catalog servers).

2. **Configuration Naming Context (`configurationNamingContext`)**:
   - Contains forest-wide physical infrastructure: Sites, Subnets, Inter-Site Transports, Services, and Directory Partition cross-references.
   - Replicated to **all domain controllers across all domains** in the forest.

3. **Schema Naming Context (`schemaNamingContext`)**:
   - Contains the blueprint of the forest: formal definitions for all object classes (`classSchema`) and attributes (`attributeSchema`).
   - Replicated to **all domain controllers in the entire forest**. Can only be modified on the Schema Master FSMO role holder.

4. **Application Directory Partitions (Non-Domain Naming Contexts - NDNC)**:
   - Dedicated partitions created for specific workloads, primarily Active Directory-integrated DNS (`ForestDnsZones` and `DomainDnsZones`).
   - Replicated only to domain controllers running the Microsoft DNS Server service within the designated scope.

---

## 2. Replication Attribute Metadata Inspector (`Get-ADReplicationAttributeMetadata`)

When an attribute is modified in Active Directory, the DC does not replicate the entire object; it replicates only the modified attribute. Active Directory maintains detailed forensic tracking in the hidden operational attribute `msDS-ReplAttributeMetaData`.

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Administrator / Service
    participant DC1 as Originating DC (DC01)
    participant DC2 as Destination DC (DC02)

    Admin->>DC1: Modifies attribute (e.g., userAccountControl or unicodePwd)
    Note over DC1: 1. Increments Attribute Version (v = v + 1)<br/>2. Assigns Originating Change USN<br/>3. Records UTC Timestamp &amp; Originating Server GUID
    DC1->>DC2: Dispatches Replication Vector (msDS-ReplAttributeMetaData)
    Note over DC2: Conflict Resolution Engine:<br/>- Higher Version Number Wins<br/>- If Version Tied: Latest Timestamp Wins<br/>- If Timestamp Tied: Lowest Server GUID Wins
    DC2->>DC2: Commits attribute update with Local USN
```

### Conflict Resolution Rules
When simultaneous changes occur on different DCs before replication converges:
1. **Attribute Version Number**: The update with the higher version number always wins.
2. **Originating Timestamp**: If versions are equal, the update with the later timestamp wins.
3. **Originating Invocation ID**: If both version and timestamp are identical, the DC with the lower binary DSA Invocation ID wins.

### Inspecting Attribute Metadata with `Get-ADReplicationAttributeMetadata`

The `Get-ADReplicationAttributeMetadata` cmdlet exposes version counters, timestamps, originating DCs, and USN update sequences:

```powershell
Import-Module .\Modules\ReplicationService.psm1

# Query replication metadata for a user or computer object
$metadata = Get-ADReplicationAttributeMetadata -Identity "jsmith"
$metadata | Select-Object AttributeName, Version, OriginatingDC, OriginatingUSN, LocalUSN, LastChangeTime | Format-Table -AutoSize
```

### Forensic Analysis Capabilities
* **Password Change Audit**: Inspecting `unicodePwd` and `pwdLastSet` reveals exactly which DC handled the user's password change and the precise timestamp it was committed.
* **Account Status Audit**: Inspecting `userAccountControl` identifies whether an account was disabled locally or via replication from another regional datacenter.
* **Group Membership Modification**: Inspecting `member` reveals the originating DC and version counter for linked multi-valued attribute changes.

---

## 3. DC Update Counters & High Watermarks (`Get-ADDCUpdateCounters`)

To prevent circular replication loops and minimize bandwidth, Active Directory relies on:
1. **Update Sequence Numbers (USN)**: 64-bit monotonically increasing integers assigned locally by each domain controller to every database transaction.
2. **High Watermark (HWM)**: A table maintained on each DC tracking the highest USN received from each specific replication partner.
3. **Up-To-Dateness Vector (UTDV)**: A forest-wide vector recording the highest originating USN received from every domain controller in the replica set.

```powershell
Import-Module .\Modules\ReplicationService.psm1

# Query update counters across all domain controllers
$counters = Get-ADDCUpdateCounters
$counters | Format-Table DCName, Site, IPv4Address, HighestCommittedUSN, IsPdcEmulator, Status -AutoSize
```

```
+---------------------------------------------------------------------------------------------------+
| 📊 Domain Controller Replication USN Counters                                                     |
+---------------------------------------------------------------------------------------------------+
| Domain Controller | Site             | IP Address   | Highest Committed USN | Replication Status  |
|-------------------|------------------|--------------|-----------------------|---------------------|
| DC01.corp.local   | HQ-Primary       | 10.0.1.10    | 1,485,290             | Online (PDC)        |
| DC02.corp.local   | HQ-Primary       | 10.0.1.11    | 1,485,288             | Online & Synced     |
| DC-DR01.corp.local| Secondary-DR     | 10.0.2.10    | 1,485,275             | Online & Synced     |
| DC-BR01.corp.local| Branch-East      | 10.0.3.10    | 1,484,100             | Delayed (Scheduled) |
+---------------------------------------------------------------------------------------------------+
```

> [!NOTE]
> A small discrepancy in `highestCommittedUSN` between domain controllers is normal due to non-replicated operational events (such as `badPwdCount` or Kerberos ticket issuance). However, a frozen or severely lagging USN indicates an unhandled replication block or broken RPC transport.

---

## 4. Active Canary Replication Latency Tester (`Invoke-ADCanaryReplicationTest`)

Traditional replication monitoring tools (like `repadmin /showrepl`) only inspect past synchronization history recorded in directory metadata. They cannot tell an operator whether an urgent change made right now will replicate across all global datacenters.

The **Active Canary Replication Latency Tester** executes active, synthetic latency probing across all discoverable DCs concurrently.

```mermaid
graph TD
    Canary["Invoke-ADCanaryReplicationTest"] --> Token["Generate Unique Probe Token<br/>CANARY-8F3E91A2"]
    Token --> PDC["Benchmark Baseline Response<br/>PDC Emulator (DC01)"]
    
    PDC --> ProbeAll["Concurrent Probe Dispatch<br/>to All Domain Controllers"]
    
    ProbeAll --> DC1["DC01: Latency 12ms<br/>Converged (&lt;500ms)"]
    ProbeAll --> DC2["DC02: Latency 48ms<br/>Converged (&lt;500ms)"]
    ProbeAll --> DC3["DC-DR01: Latency 210ms<br/>Converged (&lt;500ms)"]
    ProbeAll --> DC4["DC-BR01: Latency 1850ms<br/>Moderate Delay (Site Link Interval)"]
    
    DC1 --> Matrix["Compile Latency &amp; Convergence Matrix"]
    DC2 --> Matrix
    DC3 --> Matrix
    DC4 --> Matrix
```

### Convergence Classification Tiers

| Status Badge | Latency Threshold | Diagnostic Meaning |
| :--- | :--- | :--- |
| 🟢 **Converged (<500ms)** | $< 500\text{ ms}$ | Optimal intra-site replication response time. Directory updates propagated immediately. |
| 🟡 **Moderate Delay** | $500\text{ ms} - 2,500\text{ ms}$ | Replication responsive, but inter-site link or WAN transport transit delay detected. |
| 🔴 **High Latency** | $> 2,500\text{ ms}$ | Significant network latency, WAN saturation, or congested DC thread pool. |
| ⛔ **Unreachable / Timed Out** | Timeout / Error | Communication failure; ports blocked (389, 636, 3268, 88) or DC offline. |

### Running the Canary Test

```powershell
Import-Module .\Modules\ReplicationService.psm1

# Run active canary latency test
$canaryResults = Invoke-ADCanaryReplicationTest
$canaryResults | Format-Table DomainController, Site, LatencyMs, StatusBadge, ConvergenceState -AutoSize
```

---

## 5. Active Directory Sites, Subnets & Topology Diagnostics

Active Directory uses **Sites and Services** to map physical network IP subnets to logical directory locations, ensuring clients authenticate against the closest domain controller.

```mermaid
graph LR
    subgraph HQ ["Site: HQ-Primary"]
        DC1["DC01.corp.local"]
        DC2["DC02.corp.local"]
        Sub1["Subnet: 10.0.0.0/16"]
    end

    subgraph Branch ["Site: Branch-East"]
        DC3["DC-BR01.corp.local"]
        Sub2["Subnet: 10.10.20.0/24"]
    end

    subgraph Link ["Inter-Site Transport (IP)"]
        SiteLink["SiteLink: DEFAULTIPSITELINK<br/>Cost: 100 | ReplInterval: 180 min"]
    end

    HQ <--> SiteLink
    SiteLink <--> Branch
```

### Overlapping Subnet Conflict Detector (`Test-ADSubnetOverlap`)

One of the most elusive network configuration errors in enterprise Active Directory environments is **Overlapping Subnet Definitions**.

#### The Problem:
When network engineers define broad supernets in Active Directory Sites and Services (e.g. `10.10.0.0/16` in `HQ-Primary`) and another administrator defines a smaller subnet within that same range (e.g. `10.10.20.0/24` in `Branch-East`), client workstations within `10.10.20.0/24` experience **non-deterministic DC locator affinity**.

#### The Symptoms:
* Branch workstations intermittently authenticate against overseas headquarters DCs.
* Group Policy application delays and slow logon times (20–40 minutes).
* Branch office bandwidth saturation during software deployments.

### Mathematical CIDR Range Conversion

`Test-ADSubnetOverlap` converts IPv4 CIDR strings into continuous 32-bit unsigned integer ranges to test for mathematical intersections:

$$\text{Mask} = \text{0xFFFFFFFF} \ll (32 - \text{Prefix})$$
$$\text{StartIP} = \text{IPInt} \land \text{Mask}$$
$$\text{EndIP} = \text{StartIP} + 2^{32 - \text{Prefix}} - 1$$

Two subnets $A$ and $B$ intersect if and only if:
$$\text{StartIP}_A \le \text{EndIP}_B \quad \text{and} \quad \text{EndIP}_A \ge \text{StartIP}_B$$

```powershell
Import-Module .\Modules\ReplicationService.psm1

# Scan the directory for overlapping subnets and site affinity conflicts
$conflicts = Test-ADSubnetOverlap
$conflicts | Format-Table SubnetA, SiteA, SubnetB, SiteB, Severity, StatusBadge -AutoSize
```

### Complete 3-Branch Site Browser (`Get-ADSiteBrowserData`)

The `Get-ADSiteBrowserData` cmdlet queries all 3 branches of the physical directory topology:
1. **Sites**: Site names, servers, Inter-Site Topology Generator (ISTG) role holders, and location metadata.
2. **Site Links**: Inter-site transit links, cost matrices, replication frequency intervals, and connected sites.
3. **Subnets**: Subnet CIDR definitions, site associations, and descriptions.

```powershell
$topology = Get-ADSiteBrowserData
Write-Host "Discovered $($topology.Sites.Count) Sites, $($topology.SiteLinks.Count) Links, and $($topology.Subnets.Count) Subnets."

# Display site links with cost and intervals
$topology.SiteLinks | Format-Table LinkName, Cost, ReplIntervalMin, ConnectedSites -AutoSize
```

---

## 6. Multi-DC Real-Time Last Logon Aggregator (`Get-ADMultiDCRealTimeLastLogon`)

### Why `lastLogon` is Not Replicated
Active Directory user objects contain two distinct logon timestamp attributes:

| Attribute Name | Replicated? | Update Frequency | Purpose |
| :--- | :---: | :--- | :--- |
| `lastLogonTimestamp` | **Yes** | Replicated every **9 to 14 days** (randomized jitter). | Designed for identifying stale accounts without overwhelming replication bandwidth. |
| `lastLogon` | **NO** | Updated **instantly** only on the specific DC that processed the logon. | Stores exact logon time down to the 100-nanosecond interval. |

> [!WARNING]
> Because `lastLogon` is **never replicated**, querying a single domain controller will often return a completely inaccurate or blank timestamp if the user authenticated against a different DC!

### The Multi-DC Consensus Solution

To find the true latest logon time, Active Directory Management Studio queries **all domain controllers concurrently**, extracts the non-replicated `lastLogon` attribute, converts Windows FileTime integers to localized timestamps, and identifies the originating DC.

```mermaid
graph TD
    User["Query User: jsmith"] --> FanOut["Get-ADMultiDCRealTimeLastLogon<br/>Concurrent Multi-DC Fan-Out"]
    
    FanOut --> DC1["DC01 (HQ): lastLogon = 2026-10-14 07:45:10"]
    FanOut --> DC2["DC02 (HQ): lastLogon = 2026-10-12 18:20:00"]
    FanOut --> DC3["DC-DR01: lastLogon = Never"]
    FanOut --> DC4["DC-BR01: lastLogon = 2026-10-14 08:02:15"]
    
    DC1 --> Aggregate["Consensus Aggregator"]
    DC2 --> Aggregate
    DC3 --> Aggregate
    DC4 --> Aggregate
    
    Aggregate --> Result["True Last Logon: 2026-10-14 08:02:15<br/>Originating DC: DC-BR01 (Branch-East)<br/>Bad Password Count: 0"]
```

```powershell
Import-Module .\Modules\ReplicationService.psm1

# Discover true real-time last logon across all domain controllers
$logonSummary = Get-ADMultiDCRealTimeLastLogon -SamAccountName "jsmith"

Write-Host "Consensus Last Logon: $($logonSummary.ConsensusLastLogon)"
Write-Host "Originating DC: $($logonSummary.OriginatingDC)"

# Detailed per-DC breakdown
$logonSummary.DCResults | Format-Table DCName, Site, LastLogonFormatted, BadPwdCount, IsLatest -AutoSize
```

---

## 7. Multi-DC GPO Replication Consistency (`Test-GpoReplicationConsistency`)

Group Policy Objects (GPOs) do not store all their settings inside Active Directory. Every GPO consists of two synchronized halves:

1. **Group Policy Container (GPC)**: The directory object stored under `CN=Policies,CN=System,DC=corp,DC=local`.
2. **Group Policy Template (GPT)**: The folder hierarchy stored on the **SYSVOL** share (`\\corp.local\SYSVOL\corp.local\Policies\{GUID}\GPT.ini`).

```mermaid
graph LR
    subgraph GPC ["Active Directory GPC"]
        GPC_Obj["CN={GUID},CN=Policies...<br/>Attribute: versionNumber"]
    end

    subgraph GPT ["SYSVOL GPT Share"]
        GPT_File["\\domain\SYSVOL\...\Policies\{GUID}\GPT.ini<br/>Property: Version"]
    end

    GPC_Obj <--> Sync["Replication Consistency Audit<br/>AD Version == SYSVOL Version"]
    GPT_File <--> Sync
```

### Combined GPO Version Formula

The 32-bit GPO version number combines user and computer policy versions:

$$\text{Combined Version} = (\text{Computer Version} \times 65536) + \text{User Version}$$

If an administrator edits a GPO on the PDC Emulator, the AD change replicates via directory replication, while the SYSVOL files replicate via **Distributed File System Replication (DFSR)**.

If DFSR is delayed or stalled:
* Workstations read updated AD policy extensions but download stale scripts or registry policies from SYSVOL.
* Windows Event Viewer logs **Event ID 1058** (Source: `GroupPolicy`).
* Policies fail to apply consistently.

```powershell
Import-Module .\Modules\ReplicationService.psm1

# Audit all domain GPOs for SYSVOL replication discrepancies
$gpoChecks = Test-GpoReplicationConsistency
$gpoChecks | Format-Table DisplayName, ADVersionFormatted, SysvolVersionFormatted, ConsistencyState, StatusBadge -AutoSize
```

---

## 8. Active Directory Schema Version Matrix (`Get-ADSchemaVersionsMatrix`)

The `Get-ADSchemaVersionsMatrix` cmdlet queries the schema partition (`CN=Schema,CN=Configuration`) to evaluate the forest functional level, domain functional level, and underlying Active Directory schema version (`objectVersion`).

```powershell
Import-Module .\Modules\ReplicationService.psm1

# Evaluate forest schema version and DC convergence
$schemaMatrix = Get-ADSchemaVersionsMatrix
Write-Host "Forest Functional Level: $($schemaMatrix.ForestFunctionalLevel)"
Write-Host "Domain Functional Level: $($schemaMatrix.DomainFunctionalLevel)"
Write-Host "AD Schema Version: $($schemaMatrix.ADSchemaVersion) ($($schemaMatrix.ADSchemaOS))"
Write-Host "Exchange Schema: $($schemaMatrix.ExchangeSchemaVersion)"

# Check convergence across domain controllers
$schemaMatrix.DCSchemaConvergence | Format-Table DomainController, SchemaVersion, ClassCount, AttributeCount, Status -AutoSize
```

### Windows Server Schema Version Reference

| Schema Version (`objectVersion`) | Operating System Release |
| :---: | :--- |
| **13** | Windows 2000 Server |
| **30** | Windows Server 2003 |
| **31** | Windows Server 2003 R2 |
| **44** | Windows Server 2008 |
| **47** | Windows Server 2008 R2 |
| **56** | Windows Server 2012 |
| **69** | Windows Server 2012 R2 |
| **87** | Windows Server 2016 |
| **88** | Windows Server 2019 |
| **89** | Windows Server 2022 |
| **91** | Windows Server 2025 |

---

## 9. PowerShell Function Quick Reference

| Function Name | Primary Parameters | Description |
| :--- | :--- | :--- |
| `Get-ADReplicationAttributeMetadata` | `-Identity <string>` | Queries `msDS-ReplAttributeMetaData` to inspect attribute USNs, versions, and origins. |
| `Get-ADDCUpdateCounters` | *(None)* | Compares `highestCommittedUSN` counters and sync status across all DCs. |
| `Invoke-ADCanaryReplicationTest` | `[-Server <string>]` | Dispatches active canary probes to benchmark multi-DC latency and convergence. |
| `Test-ADReplicationLatencyProbe` | *(None)* | Alias executing the synthetic canary latency test harness. |
| `Test-ADSubnetOverlap` | *(None)* | Converts subnet CIDRs to integer ranges to detect overlapping subnets and site conflicts. |
| `Get-ADSitesTopology` | *(None)* | Retrieves summary counts and rosters of Sites, Subnets, and Site Links. |
| `Get-ADSiteBrowserData` | *(None)* | Queries full 3-branch topology: Sites, Site Links (costs/intervals), and Subnets. |
| `Get-ADMultiDCRealTimeLastLogon` | `-SamAccountName <string>` | Concurrently queries all DCs for exact non-replicated `lastLogon` timestamps. |
| `Test-GpoReplicationConsistency` | *(None)* | Compares GPC directory versions against SYSVOL `GPT.ini` across domain controllers. |
| `Test-GpoReplicationMultiDC` | *(None)* | Detailed multi-DC GPO replication parity checker. |
| `Get-ADSchemaVersionsMatrix` | *(None)* | Inspects schema `objectVersion`, OS build levels, and DC schema convergence. |
| `Get-ADDirSyncChanges` | `[-MaxResults <int>]` | Queries incremental directory updates ordered by `uSNChanged`. |

---

## 10. Best Practices & Troubleshooting Playbook

> [!TIP]
> **Resolve Subnet Overlaps Before Deploying Branch DCs**: Always run `Test-ADSubnetOverlap` after acquiring new corporate network IP blocks. A single overlapping subnet will cause unpredictable authentication routing and intermittent GPO failures.

> [!WARNING]
> **Do Not Rely on `lastLogonTimestamp` for Incident Response**: In security forensic scenarios (e.g. investigating credential compromise), `lastLogonTimestamp` can be stale by up to 14 days. Always use `Get-ADMultiDCRealTimeLastLogon` to aggregate true live timestamps across all domain controllers.

> [!CAUTION]
> **Never Force Replication on a Corrupted DC**: If `Get-ADDCUpdateCounters` or `Invoke-ADCanaryReplicationTest` reveals a DC lagging by millions of USNs or returning replication error `8606` (`Insufficient attributes`), do not force inbound replication. The DC may be lingering in a tombstone-expired state; re-syncing can introduce lingering objects forest-wide.

> [!NOTE]
> **Real-Time Pivoting**: In Active Directory Management Studio, you can check multi-DC last logon for any user directly from the **Users Grid** by right-clicking the account $\rightarrow$ **"🌐 Use With..."** $\rightarrow$ **"Real-Time Multi-DC Logon"**.
