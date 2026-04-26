# SSIS Expert Guide — Complete DBA Mastery

> [!NOTE]
> This guide is structured for a **Senior DBA** who needs to understand SSIS end-to-end — from architecture internals to production operations. Every section includes real-world context, T-SQL scripts, and interview-ready explanations.

---

## Table of Contents

1. [SSIS Architecture Overview](#1-ssis-architecture-overview)
2. [Drivers Deep Dive — ODBC, OLE DB, ADO.NET](#2-drivers-deep-dive)
3. [OLE DB In Depth](#3-ole-db-in-depth)
4. [Connection Managers & Connectivity](#4-connection-managers--connectivity)
5. [Logins, Security & Credential Management](#5-logins-security--credential-management)
6. [Data Sources — Where Data Comes From](#6-data-sources)
7. [Data Destinations (Targets)](#7-data-destinations-targets)
8. [Control Flow — The Workflow Engine](#8-control-flow--the-workflow-engine)
9. [Data Flow — The ETL Engine](#9-data-flow--the-etl-engine)
10. [Package Execution — How Packages Run](#10-package-execution--how-packages-run)
11. [SSIS Catalog (SSISDB) & Deployment Models](#11-ssis-catalog-ssisdb--deployment-models)
12. [Performance Tuning, Error Handling & Production Operations](#12-performance-tuning-error-handling--production-operations)

---

## 1. SSIS Architecture Overview

### What is SSIS?

**SQL Server Integration Services (SSIS)** is Microsoft's enterprise ETL (Extract, Transform, Load) and workflow orchestration platform. It ships with SQL Server and is the primary tool for:

- Moving data between heterogeneous systems (SQL Server, Oracle, flat files, Excel, APIs, cloud)
- Data transformation, cleansing, and enrichment
- Workflow automation (file operations, email alerts, script execution)
- Data warehouse loading and maintenance

### Architecture Layers

```
┌─────────────────────────────────────────────────────────┐
│                    SSIS Package (.dtsx)                  │
│  ┌───────────────────────────────────────────────────┐  │
│  │              CONTROL FLOW                         │  │
│  │  ┌──────────┐  ┌──────────────┐  ┌────────────┐  │  │
│  │  │ Execute  │→ │  Data Flow   │→ │  Execute   │  │  │
│  │  │ SQL Task │  │    Task      │  │  SQL Task  │  │  │
│  │  └──────────┘  └──────┬───────┘  └────────────┘  │  │
│  │                       │                           │  │
│  │              ┌────────▼────────┐                  │  │
│  │              │   DATA FLOW     │                  │  │
│  │              │ ┌────┐ ┌─────┐  │                  │  │
│  │              │ │Src │→│Xform│  │                  │  │
│  │              │ └────┘ └──┬──┘  │                  │  │
│  │              │      ┌────▼──┐  │                  │  │
│  │              │      │ Dest  │  │                  │  │
│  │              │      └───────┘  │                  │  │
│  │              └─────────────────┘                  │  │
│  └───────────────────────────────────────────────────┘  │
│                                                         │
│  ┌─────────────────────┐  ┌──────────────────────────┐  │
│  │ Connection Managers │  │   Event Handlers         │  │
│  │ (OLE DB, ODBC, etc.)│  │   (OnError, OnWarning)   │  │
│  └─────────────────────┘  └──────────────────────────┘  │
│                                                         │
│  ┌─────────────────────┐  ┌──────────────────────────┐  │
│  │    Parameters       │  │   Variables              │  │
│  └─────────────────────┘  └──────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Key Components

| Component | Purpose | DBA Relevance |
|-----------|---------|---------------|
| **Control Flow** | Defines the workflow — what tasks run and in what order | You choreograph the entire ETL pipeline here |
| **Data Flow** | Moves and transforms data row-by-row through a pipeline | The actual ETL engine — this is where performance matters most |
| **Connection Managers** | Define connections to data sources/targets | You configure drivers, credentials, connection strings |
| **Variables** | Store values at runtime (strings, integers, objects) | Used for dynamic SQL, loop counters, file paths |
| **Parameters** | Externally configurable values (project/package level) | How you pass environment-specific values (server names, paths) |
| **Event Handlers** | React to runtime events (OnError, OnPreExecute, etc.) | Used for alerting, logging, cleanup on failure |
| **Precedence Constraints** | Connect tasks with success/failure/completion logic | Control branching and error-handling paths |

### SSIS Runtime Engine

Under the hood, SSIS operates with two distinct engines:

1. **Control Flow Engine** — Manages task execution order, containers, precedence constraints. Runs tasks sequentially or in parallel based on constraints.

2. **Data Flow Engine (Pipeline Engine)** — The high-performance, in-memory engine that:
   - Reads data from sources into memory buffers
   - Applies transformations
   - Writes data to destinations
   - Uses **buffer-based processing** — data moves in chunks (buffers), not row-by-row
   - Supports **execution trees** for parallel processing within the data flow

> [!IMPORTANT]
> As a DBA, understand that the Data Flow Engine operates **in-memory**. This means SSIS package memory consumption is directly proportional to buffer sizes × number of concurrent data flows. A poorly designed package can consume gigabytes of RAM.

---

## 2. Drivers Deep Dive

### The Three Driver Families

SSIS uses three main driver technologies to connect to data sources. Understanding the differences is critical for performance, compatibility, and troubleshooting.

### 2.1 OLE DB (Object Linking and Embedding, Database)

```
Application → OLE DB Consumer → OLE DB Provider → Database
```

| Aspect | Detail |
|--------|--------|
| **Technology** | COM-based, Microsoft-native |
| **Performance** | ⭐⭐⭐⭐⭐ Fastest for SQL Server |
| **SQL Server Provider** | `MSOLEDBSQL` (latest), `SQLNCLI11` (legacy), `SQLOLEDB` (deprecated) |
| **Best For** | SQL Server, Oracle (via Oracle OLE DB Provider) |
| **Architecture** | 32-bit and 64-bit providers available |
| **Status** | **Primary choice for SSIS** — always use OLE DB for SQL Server connections |

**Key OLE DB Providers:**

| Provider | Target | Notes |
|----------|--------|-------|
| `MSOLEDBSQL` | SQL Server | **Recommended**. Supports TLS 1.2, Always Encrypted, Azure AD auth |
| `SQLNCLI11` | SQL Server | Legacy. Still widely used but no longer updated |
| `SQLOLEDB` | SQL Server | **Deprecated**. Do not use for new development |
| `Microsoft.ACE.OLEDB.16.0` | Excel, Access | Required for Excel/Access sources. Watch for 32/64-bit issues |
| `OraOLEDB.Oracle` | Oracle | Oracle's native OLE DB provider |
| `IBMDADB2` | DB2 | IBM's OLE DB provider for DB2 |

### 2.2 ODBC (Open Database Connectivity)

```
Application → ODBC Driver Manager → ODBC Driver → Database
```

| Aspect | Detail |
|--------|--------|
| **Technology** | C-based API, cross-platform standard |
| **Performance** | ⭐⭐⭐⭐ Very good, slightly behind OLE DB for SQL Server |
| **SQL Server Driver** | `ODBC Driver 17/18 for SQL Server` |
| **Best For** | Non-Microsoft databases (PostgreSQL, MySQL, Teradata, SAP HANA) |
| **Configuration** | Via ODBC Data Source Administrator (`odbcad32.exe`) or DSN-less connection strings |
| **Architecture** | Separate 32-bit and 64-bit ODBC administrators |

**Critical DBA Knowledge — ODBC Administrator Locations:**

```
64-bit ODBC Admin: C:\Windows\System32\odbcad32.exe
32-bit ODBC Admin: C:\Windows\SysWOW64\odbcad32.exe
```

> [!WARNING]
> This is counterintuitive! `System32` contains 64-bit binaries and `SysWOW64` contains 32-bit binaries on 64-bit Windows. Mismatching the ODBC DSN bitness with your SSIS package runtime causes "Data source name not found" errors.

**DSN Types:**

| DSN Type | Stored In | Scope |
|----------|-----------|-------|
| **User DSN** | HKCU Registry | Current user only |
| **System DSN** | HKLM Registry | All users on the machine |
| **File DSN** | `.dsn` file | Portable, can be shared |
| **DSN-less** | Connection string | Embedded in package — **preferred for SSIS** |

**Common ODBC Drivers for SSIS:**

| Driver | Target Database |
|--------|----------------|
| `ODBC Driver 18 for SQL Server` | SQL Server, Azure SQL |
| `PostgreSQL Unicode` | PostgreSQL |
| `MySQL ODBC 8.0 Unicode Driver` | MySQL |
| `Oracle in instantclient_19_8` | Oracle (via Instant Client) |
| `Simba Spark ODBC Driver` | Databricks / Spark |

### 2.3 ADO.NET

```
Application → ADO.NET Provider (managed .NET) → Database
```

| Aspect | Detail |
|--------|--------|
| **Technology** | .NET managed code |
| **Performance** | ⭐⭐⭐ Slower than OLE DB for bulk operations |
| **Best For** | .NET-specific sources, SharePoint, custom providers |
| **When to Use** | When OLE DB and ODBC providers are unavailable |
| **Providers** | `System.Data.SqlClient`, `Npgsql` (PostgreSQL), `MySql.Data` |

### Driver Selection Decision Matrix

```
Is the target SQL Server?
  ├─ YES → Use OLE DB (MSOLEDBSQL)
  └─ NO
      ├─ Is there a native OLE DB provider? (Oracle, DB2)
      │   ├─ YES → Use OLE DB
      │   └─ NO → Use ODBC
      └─ Is it a .NET-only source?
          └─ YES → Use ADO.NET
```

### 32-bit vs. 64-bit — The #1 DBA Troubleshooting Issue

```
┌────────────────────────────────────────────────────────────────┐
│                   BITNESS RULES FOR SSIS                       │
├────────────────────────────────────────────────────────────────┤
│ Visual Studio / SSDT Design Time    → Always 32-bit           │
│ dtexec.exe (64-bit)                 → C:\Program Files\...    │
│ dtexec.exe (32-bit)                 → C:\Program Files (x86)\│
│ SQL Agent Job Step                  → Has "Use 32-bit runtime"│
│                                       checkbox                │
│ SSIS Catalog Execution              → Has Use32BitRuntime     │
│                                       parameter               │
├────────────────────────────────────────────────────────────────┤
│ RULE: If your package uses Excel or Access, you almost always │
│       need 32-bit runtime because ACE provider is 32-bit only │
│       (unless you install 64-bit ACE, which conflicts with    │
│       32-bit Office)                                          │
└────────────────────────────────────────────────────────────────┘
```

> [!CAUTION]
> **Excel Source + 64-bit Office** = Common production issue. The Microsoft ACE OLE DB Provider cannot coexist in both 32-bit and 64-bit on the same machine if Office is installed. This forces you into 32-bit package execution or removing Office from the SSIS server.

---

## 3. OLE DB In Depth

### Why OLE DB is King in SSIS

OLE DB is the **native and preferred** data access technology in SSIS because:

1. **Fastest bulk data transfer** — OLE DB Destination supports "Fast Load" mode using `IRowsetFastLoad` interface (maps to `BULK INSERT` semantics)
2. **Native SQL Server integration** — Direct access to SQL Server features (table locks, minimal logging, CHECK constraints bypass)
3. **Buffer-optimized** — The SSIS Data Flow Engine is natively optimized for OLE DB providers
4. **Widest SSIS component support** — Most SSIS sources, destinations, and lookups work best with OLE DB

### OLE DB Connection String Anatomy

```
Provider=MSOLEDBSQL;
Server=SQLPROD01\INSTANCE1;
Database=DataWarehouse;
Integrated Security=SSPI;
Application Name=SSIS-ETL-Package;
Connect Timeout=30;
```

**Key Connection String Properties:**

| Property | Purpose | DBA Best Practice |
|----------|---------|-------------------|
| `Provider` | Which OLE DB provider to use | Use `MSOLEDBSQL` for new work |
| `Server` | SQL Server instance | Use FQDN in production: `SQLPROD01.corp.com\INST1` |
| `Database` | Initial catalog | Always specify explicitly |
| `Integrated Security=SSPI` | Windows Authentication | Preferred in domain environments |
| `User ID` / `Password` | SQL Authentication | Use only when Windows Auth is not possible |
| `Application Name` | Identifies the app in `sys.dm_exec_sessions` | **Always set this** — critical for DBA monitoring |
| `Connect Timeout` | Connection timeout in seconds | Default is 15; increase for remote/cloud |
| `Encrypt=yes` | Force encryption | **Required** for MSOLEDBSQL 19+ |
| `TrustServerCertificate` | Trust self-signed certs | Set to `yes` only in dev/test |

### OLE DB Access Modes in SSIS

When you configure an OLE DB Source, you choose how to access data:

| Access Mode | Description | When to Use |
|-------------|-------------|-------------|
| **Table or View** | Reads entire table (`SELECT * FROM table`) | Simple full loads |
| **Table name or view name variable** | Table name comes from a variable | Dynamic source tables |
| **SQL Command** | Custom SQL query | Filtered/joined data, performance optimization |
| **SQL Command from variable** | SQL comes from a variable | Dynamic SQL, parameterized queries |

> [!TIP]
> **Always prefer "SQL Command"** over "Table or View" in production. It gives you explicit control over columns selected, filtering, and query hints. `SELECT *` from "Table or View" mode pulls all columns, wasting memory and I/O.

### OLE DB Destination — Fast Load

The OLE DB Destination has a special **"Table or View – fast load"** mode that is dramatically faster:

```
┌─────────────────────────────────────────────────────────┐
│           OLE DB Destination - Fast Load                │
├─────────────────────────────────────────────────────────┤
│ Uses: IRowsetFastLoad (BULK INSERT internally)          │
│                                                         │
│ Options:                                                │
│  ☑ Keep identity     → Preserves IDENTITY values        │
│  ☑ Keep nulls        → Inserts NULLs instead of defaults│
│  ☑ Table lock        → Takes TABLOCK for better perf    │
│  ☐ Check constraints → Skip constraint checking         │
│                                                         │
│ Rows per batch:  0 (auto)  → Controls commit frequency  │
│ Max insert commit size: 2147483647 → Rows before commit │
│                                                         │
│ Performance Tip:                                        │
│  • Table lock = YES enables minimal logging in          │
│    Simple/Bulk-Logged recovery models                   │
│  • Set "Max insert commit size" to 100000-500000        │
│    to avoid massive transaction log growth              │
└─────────────────────────────────────────────────────────┘
```

**DBA-Critical: Minimal Logging Requirements:**

For OLE DB Fast Load to get minimal logging:

1. Database recovery model = `SIMPLE` or `BULK_LOGGED`
2. Table has no triggers
3. `TABLOCK` hint is used (Table lock = ☑)
4. If the table has a clustered index, it must be empty
5. Or, if loading into a heap, any state is fine with `TABLOCK`
6. Trace flag 610 is ON (for loading into non-empty clustered indexes in SQL 2016+, this is default behavior)

```sql
-- Check if minimal logging is available
SELECT 
    name, 
    recovery_model_desc
FROM sys.databases 
WHERE name = 'DataWarehouse';

-- Enable trace flag 610 (instance level) for better bulk insert logging
DBCC TRACEON(610, -1);
```

### OLE DB Provider Installation & Verification

```sql
-- Check installed OLE DB providers on SQL Server
EXEC xp_enum_oledb_providers;

-- Check linked server providers (if relevant)
SELECT * FROM sys.servers WHERE is_linked = 1;

-- Verify MSOLEDBSQL version via PowerShell
-- Run in PowerShell:
-- Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\MSOLEDBSQL' | Select Version
```

---

## 4. Connection Managers & Connectivity

### What Are Connection Managers?

Connection Managers are the **centralized connection definitions** in an SSIS package. They encapsulate:
- Connection string
- Provider/driver selection
- Authentication credentials
- Retry settings

### Connection Manager Types

| Type | Icon | Use Case | Driver Technology |
|------|------|----------|-------------------|
| **OLE DB** | 🔵 | SQL Server, Oracle, DB2 | OLE DB |
| **ODBC** | 🟢 | PostgreSQL, MySQL, Teradata, any ODBC source | ODBC |
| **ADO.NET** | 🟡 | .NET providers, SharePoint | ADO.NET |
| **Flat File** | 📄 | CSV, TXT, fixed-width files | N/A (native) |
| **Excel** | 📊 | Excel files (.xls, .xlsx) | ACE OLE DB |
| **FTP** | 🌐 | FTP/SFTP file transfers | FTP protocol |
| **HTTP** | 🌍 | Web service calls | HTTP |
| **SMTP** | ✉️ | Send email notifications | SMTP |
| **MSMQ** | 📨 | Message Queue reading | MSMQ |
| **SMB/File** | 📁 | UNC file system paths | Windows SMB |
| **Analysis Services** | 📐 | SSAS processing | XMLA |
| **WMI** | 🖥️ | Windows Management queries | WMI |

### Project-Level vs. Package-Level Connection Managers

```
┌─────────────────────────────────────────────┐
│           SSIS Project                      │
│  ┌───────────────────────────────────────┐  │
│  │ Project Connection Managers (.conmgr) │  │  ← Shared across ALL packages
│  │  • ProdSQL_OLEDB                      │  │
│  │  • StagingDB_OLEDB                    │  │
│  │  • FlatFileArchive                    │  │
│  └───────────────────────────────────────┘  │
│                                             │
│  ┌─────────────┐  ┌─────────────┐           │
│  │ Package A   │  │ Package B   │           │
│  │ ┌─────────┐ │  │ ┌─────────┐ │           │
│  │ │Pkg Conn │ │  │ │Pkg Conn │ │  ← Package-specific only
│  │ │Manager  │ │  │ │Manager  │ │
│  │ └─────────┘ │  │ └─────────┘ │           │
│  └─────────────┘  └─────────────┘           │
└─────────────────────────────────────────────┘
```

> [!TIP]
> **Best Practice:** Use **Project-level** connection managers for shared connections (production databases, staging areas). Use **Package-level** only for connections unique to a single package (a specific flat file source).

### Connection String Examples for Common Scenarios

**SQL Server (OLE DB — Windows Auth):**
```
Provider=MSOLEDBSQL;Server=SQLPROD01;Database=SalesDB;Integrated Security=SSPI;
```

**SQL Server (OLE DB — SQL Auth):**
```
Provider=MSOLEDBSQL;Server=SQLPROD01;Database=SalesDB;User ID=ssis_user;Password=***;
```

**Azure SQL Database (OLE DB):**
```
Provider=MSOLEDBSQL;Server=myserver.database.windows.net;Database=SalesDB;
User ID=ssis_user@myserver;Password=***;Encrypt=yes;TrustServerCertificate=no;
```

**Oracle (OLE DB):**
```
Provider=OraOLEDB.Oracle;Data Source=ORCPROD;User ID=etl_user;Password=***;
```

**PostgreSQL (ODBC):**
```
Driver={PostgreSQL Unicode};Server=pgprod01;Port=5432;Database=analytics;Uid=etl_user;Pwd=***;
```

**MySQL (ODBC):**
```
Driver={MySQL ODBC 8.0 Unicode Driver};Server=mysqlprod;Port=3306;Database=inventory;User=etl_user;Password=***;
```

**Flat File (CSV):**
```
File path: \\FileServer\ETL\Imports\daily_sales.csv
Format: Delimited
Column delimiter: Comma {,}
Header row: ☑
Text qualifier: "
Code page: 65001 (UTF-8)
```

### Connection Retry & Resilience

SSIS Connection Managers support retry logic (especially important for cloud/Azure):

```xml
<!-- In package XML, connection manager properties -->
<DTS:ConnectionManager>
  <DTS:Property DTS:Name="RetryCount">3</DTS:Property>
  <DTS:Property DTS:Name="RetryInterval">10</DTS:Property>
  <DTS:Property DTS:Name="ConnectTimeout">30</DTS:Property>
</DTS:ConnectionManager>
```

### Expressions on Connection Managers (Dynamic Connectivity)

One of SSIS's most powerful features — you can use **expressions** to dynamically set connection properties at runtime:

```
// Dynamic server name from a variable
@[User::ServerName]

// Dynamic file path with date
"\\\\FileServer\\ETL\\Import\\Sales_" + 
(DT_WSTR, 4)YEAR(GETDATE()) + 
RIGHT("0" + (DT_WSTR, 2)MONTH(GETDATE()), 2) + 
RIGHT("0" + (DT_WSTR, 2)DAY(GETDATE()), 2) + ".csv"

// Dynamic connection string
"Provider=MSOLEDBSQL;Server=" + @[User::TargetServer] + 
";Database=" + @[User::TargetDB] + ";Integrated Security=SSPI;"
```

> [!IMPORTANT]
> **Expressions evaluate at runtime before the task executes.** This means you can use the same package to connect to different servers (Dev → QA → Prod) by changing a parameter — enabling true environment-independent deployments.

---

## 5. Logins, Security & Credential Management

### Authentication Methods in SSIS

#### Method 1: Windows Authentication (Integrated Security)

```
┌──────────────────────────────────────────────────────────────┐
│                  Windows Authentication Flow                  │
│                                                              │
│  SSIS Package runs as → Service Account (e.g., svc_ssis)     │
│        │                                                     │
│        ▼                                                     │
│  SQL Server checks → Windows Login → Maps to DB User         │
│        │                                                     │
│        ▼                                                     │
│  Access granted based on database role membership            │
│                                                              │
│  Connection String:                                          │
│  ...Integrated Security=SSPI;                                │
└──────────────────────────────────────────────────────────────┘
```

**Setup Steps (as DBA):**

```sql
-- 1. Create Windows login for the SSIS service account
CREATE LOGIN [DOMAIN\svc_ssis] FROM WINDOWS;

-- 2. Create user in each database the package accesses
USE StagingDB;
CREATE USER [svc_ssis] FOR LOGIN [DOMAIN\svc_ssis];

-- 3. Grant appropriate permissions
-- For source (reading):
ALTER ROLE db_datareader ADD MEMBER [svc_ssis];

-- For destination (writing):
ALTER ROLE db_datawriter ADD MEMBER [svc_ssis];

-- For executing stored procedures:
GRANT EXECUTE ON SCHEMA::dbo TO [svc_ssis];

-- For truncating staging tables:
GRANT ALTER ON SCHEMA::staging TO [svc_ssis];

-- For bulk operations (OLE DB Fast Load):
GRANT ADMINISTER BULK OPERATIONS TO [DOMAIN\svc_ssis];  -- Server level
-- Or at database level:
ALTER ROLE db_bulkadmin ADD MEMBER [svc_ssis];
```

> [!TIP]
> **Always prefer Windows Authentication.** It provides integrated security, centralized credential management via Active Directory, Kerberos delegation support, and audit trail through Windows Security logs.

#### Method 2: SQL Server Authentication

```sql
-- Create a SQL login specifically for SSIS
CREATE LOGIN ssis_etl_user WITH PASSWORD = 'ComplexP@ssw0rd!', 
    CHECK_POLICY = ON,
    CHECK_EXPIRATION = OFF;  -- Important: ETL accounts shouldn't expire

USE DataWarehouse;
CREATE USER ssis_etl_user FOR LOGIN ssis_etl_user;
ALTER ROLE db_datareader ADD MEMBER ssis_etl_user;
ALTER ROLE db_datawriter ADD MEMBER ssis_etl_user;
```

> [!WARNING]
> SQL Authentication credentials stored in SSIS packages are encrypted, but the encryption is only as strong as the protection level you choose (see below). **Never use package protection level `DontSaveSensitive` in production** — it strips all passwords from the package.

#### Method 3: Azure Active Directory Authentication (for Azure SQL)

```
Provider=MSOLEDBSQL;Server=myserver.database.windows.net;Database=mydb;
Authentication=ActiveDirectoryServicePrincipal;
User ID=<app-id>;Password=<client-secret>;Encrypt=yes;
```

### Package Protection Levels

SSIS packages can contain sensitive data (passwords, connection strings). **Protection Levels** control how this data is secured:

| Protection Level | How It Works | When to Use |
|-----------------|--------------|-------------|
| `DontSaveSensitive` | Strips all sensitive data from the package | ❌ Never in production (loses passwords) |
| `EncryptSensitiveWithUserKey` | Encrypts sensitive data with the Windows user's key (DPAPI) | Development only — package only works for the creator |
| `EncryptSensitiveWithPassword` | Encrypts sensitive data with a user-specified password | Good for sharing packages between developers |
| `EncryptAllWithUserKey` | Encrypts the entire package with user's key | Development only |
| `EncryptAllWithPassword` | Encrypts the entire package with a password | When sharing complete packages |
| `ServerStorage` | Relies on SSIS Catalog/MSDB for encryption | **Recommended for production** (Project Deployment Model) |

> [!IMPORTANT]
> **Production Best Practice:** Use `ServerStorage` (Project Deployment Model to SSISDB) or `DontSaveSensitive` + SSIS Catalog Environment Variables to inject credentials at runtime. This way, passwords are NEVER stored in the package file.

### SSIS Catalog Security Roles

```sql
-- SSISDB has three database roles:
-- 1. ssis_admin     → Full control over SSISDB
-- 2. ssis_operator  → Can view and stop running packages; view reports
-- 3. ssis_reader    → Read-only access to package metadata, views, reports

-- Grant ETL team operational access
USE SSISDB;
ALTER ROLE ssis_operator ADD MEMBER [DOMAIN\ETL_Operators];

-- Grant developers read access
ALTER ROLE ssis_reader ADD MEMBER [DOMAIN\ETL_Developers];
```

### Proxy Accounts (for SQL Agent Execution)

When SQL Agent runs SSIS packages, it uses a **Proxy Account** to provide the correct security context:

```sql
-- 1. Create a credential
USE master;
CREATE CREDENTIAL SSISProxy_Credential 
    WITH IDENTITY = 'DOMAIN\svc_ssis', 
    SECRET = 'P@ssw0rd';

-- 2. Create a proxy associated with the credential
EXEC msdb.dbo.sp_add_proxy 
    @proxy_name = N'SSIS_Execution_Proxy',
    @credential_name = N'SSISProxy_Credential',
    @enabled = 1;

-- 3. Grant the proxy access to the SSIS subsystem
EXEC msdb.dbo.sp_grant_proxy_to_subsystem 
    @proxy_name = N'SSIS_Execution_Proxy', 
    @subsystem_id = 11;  -- 11 = SSIS package execution

-- 4. Grant specific logins permission to use the proxy
EXEC msdb.dbo.sp_grant_login_to_proxy 
    @login_name = N'DOMAIN\ETL_Operators',
    @proxy_name = N'SSIS_Execution_Proxy';
```

### Environment Variables (Runtime Credential Injection)

```sql
-- Create an environment in SSISDB
EXEC SSISDB.catalog.create_environment 
    @folder_name = N'ETL_Production',
    @environment_name = N'PROD';

-- Add variables (sensitive = passwords)
EXEC SSISDB.catalog.create_environment_variable 
    @folder_name = N'ETL_Production',
    @environment_name = N'PROD',
    @variable_name = N'OraclePassword',
    @data_type = N'String',
    @sensitive = 1,
    @value = N'Oracle_Pr0d_P@ss!';

EXEC SSISDB.catalog.create_environment_variable 
    @folder_name = N'ETL_Production',
    @environment_name = N'PROD',
    @variable_name = N'TargetServer',
    @data_type = N'String',
    @sensitive = 0,
    @value = N'SQLPROD01.corp.com';

-- Reference the environment from a project
EXEC SSISDB.catalog.create_environment_reference 
    @folder_name = N'ETL_Production',
    @project_name = N'SalesETL',
    @environment_name = N'PROD',
    @reference_type = R;  -- R = relative (same folder)
```

---

## 6. Data Sources

### Where Can SSIS Pull Data From?

SSIS can extract data from virtually any source. Here's the complete landscape:

### Relational Databases

| Source | Connection Type | Provider/Driver | Notes |
|--------|----------------|-----------------|-------|
| **SQL Server** | OLE DB | `MSOLEDBSQL` | Native, fastest |
| **Azure SQL** | OLE DB | `MSOLEDBSQL` | Add `Encrypt=yes` |
| **Oracle** | OLE DB / ODBC | `OraOLEDB.Oracle` / `Oracle ODBC` | Need Oracle Client installed |
| **PostgreSQL** | ODBC / ADO.NET | `PostgreSQL Unicode` / `Npgsql` | ODBC is faster |
| **MySQL** | ODBC / ADO.NET | `MySQL ODBC 8.0` / `MySql.Data` | ODBC recommended |
| **DB2** | OLE DB | `IBMDADB2` | IBM Data Server Client needed |
| **Teradata** | ODBC | Teradata ODBC Driver | Teradata Tools & Utilities |
| **SAP HANA** | ODBC / ADO.NET | SAP HANA ODBC Driver | SAP HANA Client needed |
| **SQLite** | ODBC | SQLite3 ODBC Driver | Lightweight option |

### File-Based Sources

| Source | Connection Type | Configuration |
|--------|----------------|---------------|
| **CSV/TXT** | Flat File Connection Manager | Delimiter, text qualifier, header rows |
| **Fixed-Width** | Flat File Connection Manager | Column widths defined manually |
| **Excel (.xlsx)** | Excel Connection Manager | ACE OLE DB provider; 32-bit issues |
| **XML** | XML Source | XSD schema required for strong typing |
| **JSON** | Script Component | Native JSON source not available; use Script Task |
| **Parquet/Avro** | Script Component or 3rd party | No native support |

### Cloud & API Sources

| Source | Method | Details |
|--------|--------|---------|
| **Azure Blob Storage** | Azure Feature Pack | Blob Source / Download Task |
| **Azure Data Lake** | Azure Feature Pack | ADLS Source component |
| **REST APIs** | Script Task + `HttpClient` | Parse JSON/XML responses |
| **SharePoint** | ADO.NET (SharePoint provider) | Limited; Script Task often better |
| **Salesforce** | 3rd party (KingswaySoft, COZYROC) | Commercial connectors |
| **Dynamics 365** | 3rd party or OData | OData Source component |
| **Amazon S3** | Script Task | Use AWS SDK in Script Task |

### OLE DB Source Configuration Deep Dive

```
┌─────────────────────────────────────────────────────────────┐
│               OLE DB Source Editor                          │
│                                                             │
│ Connection Manager: [ProdSQL_OLEDB         ▼]              │
│ Data access mode:   [SQL Command           ▼]              │
│                                                             │
│ SQL command text:                                           │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ SELECT                                                  │ │
│ │     CustomerID,                                         │ │
│ │     CustomerName,                                       │ │
│ │     OrderDate,                                          │ │
│ │     TotalAmount                                         │ │
│ │ FROM Sales.Orders WITH (NOLOCK)                         │ │
│ │ WHERE OrderDate >= ?                                    │ │
│ │   AND OrderDate < ?                                     │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ Parameters:                                                 │
│   Parameter 0 → @[User::StartDate]                         │
│   Parameter 1 → @[User::EndDate]                           │
│                                                             │
│ Columns tab: Map source columns to output columns          │
│ Error Output tab: Configure error row handling              │
└─────────────────────────────────────────────────────────────┘
```

> [!TIP]
> **DBA Performance Tip:** Use `WITH (NOLOCK)` or `SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED` for source queries on OLTP systems to avoid blocking production workloads. For critical accuracy, use snapshot isolation instead.

### Handling Multiple Source Files (Dynamic Sources)

Use a **Foreach Loop Container** to iterate over files:

```
Foreach Loop Container
  │
  ├── Enumerator: Foreach File Enumerator
  │   Directory: \\FileServer\Inbox\
  │   Files: *.csv
  │   Retrieve: Fully qualified
  │
  ├── Variable Mapping: User::CurrentFilePath → Index 0
  │
  └── Data Flow Task
      ├── Flat File Source → Connection uses expression:
      │   ConnectionString = @[User::CurrentFilePath]
      └── OLE DB Destination → Staging table
```

---

## 7. Data Destinations (Targets)

### Destination Components in SSIS

| Destination | Connection Type | Performance | Best For |
|-------------|----------------|-------------|----------|
| **OLE DB Destination** | OLE DB | ⭐⭐⭐⭐⭐ | SQL Server, Oracle — use Fast Load mode |
| **SQL Server Destination** | Direct memory | ⭐⭐⭐⭐⭐+ | SQL Server **on same machine only** |
| **ADO.NET Destination** | ADO.NET | ⭐⭐⭐ | .NET providers, batch insert |
| **ODBC Destination** | ODBC | ⭐⭐⭐ | PostgreSQL, MySQL, any ODBC target |
| **Flat File Destination** | Flat File CM | ⭐⭐⭐⭐ | CSV/TXT file output |
| **Excel Destination** | Excel CM | ⭐⭐ | Excel file output (small data) |
| **Raw File Destination** | N/A (binary) | ⭐⭐⭐⭐⭐ | SSIS-to-SSIS staging (binary format) |
| **Recordset Destination** | Object variable | ⭐⭐⭐⭐ | Store results in memory for iteration |
| **Azure Blob Destination** | Azure FM | ⭐⭐⭐ | Cloud file storage |

### OLE DB Destination — Detailed Configuration

```
┌─────────────────────────────────────────────────────────────┐
│            OLE DB Destination Editor                        │
│                                                             │
│ Connection Manager: [StagingDB_OLEDB       ▼]              │
│ Data access mode:   [Table or view – fast load ▼]          │
│ Table name:         [staging].[Sales_Daily]                 │
│                                                             │
│ ☑ Keep identity                                            │
│ ☑ Keep nulls                                               │
│ ☑ Table lock          ← CRITICAL for minimal logging!      │
│ ☐ Check constraints   ← Disable for speed                  │
│                                                             │
│ Rows per batch:       100000                                │
│ Maximum insert commit size: 500000                          │
│                                                             │
│ Mappings tab:                                               │
│   Source: CustomerID    → Dest: CustomerID                  │
│   Source: CustomerName  → Dest: CustomerName                │
│   Source: OrderDate     → Dest: OrderDate                   │
│   Source: TotalAmount   → Dest: TotalAmount                 │
│                                                             │
│ Error Output tab:                                           │
│   On Error: Redirect Row  ← Send bad rows to error output  │
│   On Truncation: Redirect Row                               │
└─────────────────────────────────────────────────────────────┘
```

### SQL Server Destination (Special Case)

The **SQL Server Destination** is a special high-performance destination that uses **shared memory** to write data. It's faster than OLE DB but has strict requirements:

| Feature | SQL Server Destination | OLE DB Destination |
|---------|----------------------|-------------------|
| **Performance** | Fastest possible | Very fast (Fast Load) |
| **Requirement** | Package must run ON the SQL Server machine | Can run anywhere |
| **Use Case** | Local ETL server = SQL Server | Typical production setup |
| **Recommendation** | Rarely used in practice | **Use this in production** |

### Staging Pattern (DBA Best Practice)

```
┌────────────────────────────────────────────────────────────────┐
│              ETL Staging Pattern                                │
│                                                                │
│  Step 1: TRUNCATE staging table                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Execute SQL Task:                                         │  │
│  │ TRUNCATE TABLE staging.Sales_Daily;                       │  │
│  └────────────────────────┬─────────────────────────────────┘  │
│                           │ (Success)                          │
│  Step 2: Load into staging (Fast Load, Table Lock, no checks)  │
│  ┌────────────────────────▼─────────────────────────────────┐  │
│  │ Data Flow Task:                                           │  │
│  │ Source → Transformations → OLE DB Dest (staging table)    │  │
│  └────────────────────────┬─────────────────────────────────┘  │
│                           │ (Success)                          │
│  Step 3: Merge from staging to production (MERGE or INSERT)    │
│  ┌────────────────────────▼─────────────────────────────────┐  │
│  │ Execute SQL Task:                                         │  │
│  │ MERGE prod.Sales AS tgt                                   │  │
│  │ USING staging.Sales_Daily AS src                          │  │
│  │ ON tgt.SaleID = src.SaleID                                │  │
│  │ WHEN MATCHED THEN UPDATE ...                              │  │
│  │ WHEN NOT MATCHED THEN INSERT ...;                         │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

---

## 8. Control Flow — The Workflow Engine

### What is Control Flow?

The Control Flow is the **orchestration layer** of an SSIS package. It defines:
- **What tasks** to execute
- **In what order** (precedence constraints)
- **Under what conditions** (success, failure, expressions)
- **Grouping and looping** (containers)

### Control Flow Tasks (Complete List)

#### Data Movement Tasks
| Task | Purpose |
|------|---------|
| **Data Flow Task** | Execute a Data Flow pipeline (see Section 9) |
| **Bulk Insert Task** | Direct T-SQL BULK INSERT (simpler but less flexible than Data Flow) |
| **XML Task** | Read, write, merge, diff XML documents |

#### Database Tasks
| Task | Purpose |
|------|---------|
| **Execute SQL Task** | Run T-SQL statements (DDL, DML, queries) |
| **Transfer Database Task** | Copy an entire database between servers |
| **Transfer SQL Server Objects Task** | Copy tables, views, procs between servers |
| **Transfer Logins Task** | Copy logins between servers |
| **Transfer Jobs Task** | Copy SQL Agent jobs between servers |
| **Transfer Error Messages Task** | Copy custom error messages |
| **Transfer Master Stored Procedures** | Copy system stored procedures |

#### Scripting & Process Tasks
| Task | Purpose |
|------|---------|
| **Script Task** | Run custom C# or VB.NET code |
| **Execute Process Task** | Run external .exe, .bat, .ps1 files |
| **Execute Package Task** | Run another SSIS package (parent-child) |

#### File System Tasks
| Task | Purpose |
|------|---------|
| **File System Task** | Copy, move, delete, rename files/directories |
| **FTP Task** | Upload/download files via FTP |

#### Communication Tasks
| Task | Purpose |
|------|---------|
| **Send Mail Task** | Send email via SMTP |
| **Message Queue Task** | Send/receive MSMQ messages |
| **Web Service Task** | Call SOAP web services |

#### Analysis Services Tasks
| Task | Purpose |
|------|---------|
| **Analysis Services Processing** | Process SSAS cubes/dimensions |
| **Analysis Services DDL** | Execute XMLA commands |
| **Data Mining Query** | Run DMX queries |

#### Workflow Tasks
| Task | Purpose |
|------|---------|
| **Expression Task** | Evaluate an expression (set variable values) |
| **WMI Data Reader** | Query Windows Management Instrumentation |
| **WMI Event Watcher** | Wait for a WMI event |

### Containers

Containers group tasks and provide scope for variables and transactions:

| Container | Purpose | Example |
|-----------|---------|---------|
| **Sequence Container** | Groups tasks logically; provides a transaction scope | Group "Load Dimension" tasks together |
| **For Loop Container** | Repeats tasks a set number of times | Retry a task 3 times on failure |
| **Foreach Loop Container** | Iterates over a collection | Process each file in a directory |
| **Task Host Container** | (Implicit) Every individual task is a task host | N/A |

### Foreach Loop Container — Common Enumerators

| Enumerator | Iterates Over | Use Case |
|------------|---------------|----------|
| **Foreach File** | Files in a directory | Process all CSV files in `\\Server\Inbox\` |
| **Foreach Item** | Static list of items | Loop through a list of server names |
| **Foreach ADO** | ADO.NET recordset | Loop through query results (audit tables) |
| **Foreach ADO.NET Schema Rowset** | Database schema info | Loop through tables to export |
| **Foreach From Variable** | Object variable containing dataset | Dynamic iteration over in-memory data |
| **Foreach NodeList** | XML node list | Process XML elements |
| **Foreach SMO** | SQL Server Management Objects | Loop through databases, tables |

### Precedence Constraints

Precedence constraints connect tasks and define execution flow:

```
┌──────────────┐
│   Task A     │
└──────┬───────┘
       │
       │  ← Precedence Constraint (Green = Success)
       │     (Red = Failure, Blue = Completion)
       ▼
┌──────────────┐
│   Task B     │
└──────────────┘
```

**Constraint Types:**

| Value | Color | Meaning |
|-------|-------|---------|
| **Success** | Green | Execute next task only if previous succeeded |
| **Failure** | Red | Execute next task only if previous failed |
| **Completion** | Blue | Execute next task regardless of previous outcome |

**Expression-Based Constraints:**

You can add expressions to precedence constraints for conditional execution:

```
// Only run Task B if variable ProcessType == "FULL"
@[User::ProcessType] == "FULL"

// Only run Task B if it's a weekday
DATEPART("dw", GETDATE()) >= 2 && DATEPART("dw", GETDATE()) <= 6

// Combine constraint value AND expression
Evaluation operation: "Expression AND Constraint"
```

### Transactions in Control Flow

SSIS supports distributed transactions via MSDTC:

| Property | Options | Effect |
|----------|---------|--------|
| `TransactionOption` | `Required` | Starts or joins a transaction |
| | `Supported` | Joins existing transaction if one exists |
| | `NotSupported` | Runs outside any transaction |

```
Sequence Container (TransactionOption = Required)
  │
  ├── Execute SQL Task: INSERT into Table A  ← Same transaction
  ├── Execute SQL Task: UPDATE Table B       ← Same transaction
  └── Execute SQL Task: DELETE from Table C  ← Same transaction
                                               All commit or all rollback
```

> [!WARNING]
> **MSDTC must be configured** on all servers participating in distributed transactions. Firewall ports 135 + dynamic range must be open. Test with `dtctester.exe` before relying on SSIS transactions across servers.

### Checkpoints (Package Restart)

SSIS supports **checkpoints** — saving progress so a failed package can restart from the point of failure:

```
Package Properties:
  CheckpointFileName: \\Server\Checkpoints\DailyETL.chk
  CheckpointUsage: IfExists
  SaveCheckpoints: True

Task Properties (each task):
  FailPackageOnFailure: True  ← Required for checkpoint to save at this task
```

**How it works:**
1. Package starts, checkpoint file is created
2. After each successful task, checkpoint is updated
3. If package fails at Task 5, checkpoint records Tasks 1-4 as complete
4. On re-execution, Tasks 1-4 are skipped, execution resumes at Task 5
5. On successful completion, checkpoint file is deleted

---

## 9. Data Flow — The ETL Engine

### Architecture of the Data Flow

The Data Flow Task contains the actual ETL pipeline. It operates on an **in-memory, buffer-based architecture**:

```
┌─────────────────────────────────────────────────────────────────┐
│                    DATA FLOW TASK                                │
│                                                                 │
│  ┌──────────────┐    ┌──────────────────────┐    ┌───────────┐ │
│  │    SOURCE     │───→│   TRANSFORMATIONS    │───→│   DEST    │ │
│  │              │    │                      │    │           │ │
│  │ OLE DB Src   │    │ ┌──────────────────┐ │    │ OLE DB    │ │
│  │ Flat File    │    │ │   Derived Column │ │    │ Flat File │ │
│  │ Excel Src    │    │ │   Data Convert   │ │    │ Excel     │ │
│  │ ODBC Src     │    │ │   Lookup         │ │    │ ODBC      │ │
│  │ ADO.NET Src  │    │ │   Conditional    │ │    │ ADO.NET   │ │
│  │ XML Src      │    │ │   Split          │ │    │ Raw File  │ │
│  │ Raw File Src │    │ │   Aggregate      │ │    │ Recordset │ │
│  │ Script Src   │    │ │   Sort           │ │    │ Script    │ │
│  │              │    │ │   Merge Join     │ │    │           │ │
│  │              │    │ │   Union All      │ │    │           │ │
│  │              │    │ │   Multicast      │ │    │           │ │
│  │              │    │ │   Script         │ │    │           │ │
│  │              │    │ │   Slowly Changing│ │    │           │ │
│  │              │    │ │    Dimension     │ │    │           │ │
│  │              │    │ └──────────────────┘ │    │           │ │
│  └──────────────┘    └──────────────────────┘    └───────────┘ │
│                                                                 │
│  Buffers: [████████] [████████] [████████] [████████]          │
│           Data flows through memory buffers (default ~10MB)     │
└─────────────────────────────────────────────────────────────────┘
```

### Transformation Types

Transformations fall into three performance categories:

#### Synchronous (Row-Based) — Fastest ⭐⭐⭐⭐⭐
Each output row corresponds to ONE input row. **No extra memory needed** — transforms rows in-place within existing buffers.

| Transformation | Purpose |
|---------------|---------|
| **Derived Column** | Create new columns using expressions |
| **Data Conversion** | Convert data types |
| **Character Map** | Case changes, Unicode mapping |
| **Copy Column** | Duplicate a column |
| **Conditional Split** | Route rows to different outputs based on conditions |
| **Multicast** | Send rows to multiple outputs simultaneously |
| **Row Count** | Count rows passing through |
| **Script Component** | Custom C#/VB.NET row-by-row logic |
| **OLE DB Command** | Execute a parameterized SQL command per row |
| **Audit** | Add system information (package name, execution time) |

#### Asynchronous (Partially Blocking) — Moderate ⭐⭐⭐
Output depends on multiple input rows but doesn't need ALL input rows. **Allocates new buffers.**

| Transformation | Purpose |
|---------------|---------|
| **Merge** | Combine two sorted inputs (requires pre-sorted data) |
| **Merge Join** | JOIN two sorted inputs (INNER, LEFT, FULL) |
| **Union All** | Combine multiple inputs (no sorting required) |

#### Asynchronous (Fully Blocking) — Slowest ⭐⭐
Must consume ALL input rows before producing ANY output. **Highest memory usage.**

| Transformation | Purpose |
|---------------|---------|
| **Sort** | Sort data by one or more columns |
| **Aggregate** | GROUP BY, SUM, COUNT, AVG, etc. |
| **Fuzzy Lookup** | Approximate matching against reference table |
| **Fuzzy Grouping** | Group similar rows together |
| **Term Extraction** | Extract terms from text |

> [!IMPORTANT]
> **DBA Performance Rule:** Avoid **Sort** and **Aggregate** transformations whenever possible. Do sorting and aggregation in the **source SQL query** instead — SQL Server's query optimizer is far more efficient than SSIS's in-memory sort. A Sort transformation on 10 million rows can consume gigabytes of RAM.

### Lookup Transformation — The Most-Used Transform

The Lookup is critical for dimensional modeling (surrogate key lookups):

```
┌─────────────────────────────────────────────────────────────┐
│                 Lookup Transformation                        │
│                                                              │
│  Cache Mode:                                                 │
│   ○ Full Cache   ← Loads ENTIRE reference table into memory  │
│   ○ Partial Cache ← Loads rows as needed, caches for reuse  │
│   ○ No Cache     ← Queries database for EVERY row           │
│                                                              │
│  Connection: Reference table connection manager              │
│                                                              │
│  Lookup query:                                               │
│  SELECT CustomerKey, CustomerNaturalKey                      │
│  FROM dim.Customer                                           │
│  WHERE IsActive = 1                                          │
│                                                              │
│  Match columns:                                              │
│   Input: CustomerID  →  Lookup: CustomerNaturalKey           │
│                                                              │
│  Output columns:                                             │
│   CustomerKey (the surrogate key to add to fact table)       │
│                                                              │
│  No Match behavior:                                          │
│   ○ Fail component         ← Default (error if no match)    │
│   ○ Redirect to no match   ← Send to error path for new     │
│     output                    dimension members              │
│   ○ Redirect to error      ← Treat as error                 │
│     output                                                   │
└─────────────────────────────────────────────────────────────┘
```

**Cache Mode Selection:**

| Cache Mode | Memory Usage | Performance | When to Use |
|------------|-------------|-------------|-------------|
| **Full Cache** | High (entire table in RAM) | ⭐⭐⭐⭐⭐ | Reference table < 5-10M rows |
| **Partial Cache** | Medium (LRU cache) | ⭐⭐⭐ | Large reference tables, low hit rate |
| **No Cache** | None | ⭐ | Very small data flows or huge reference tables |

### Buffer Architecture (DBA Must-Know)

```
┌─────────────────────────────────────────────────────────────┐
│              SSIS Buffer Architecture                        │
│                                                              │
│  DefaultBufferSize = 10,485,760 bytes (10 MB)               │
│  DefaultBufferMaxRows = 10,000 rows                          │
│                                                              │
│  Actual buffer size = MIN(DefaultBufferSize,                 │
│                           DefaultBufferMaxRows × row_size)   │
│                                                              │
│  AutoAdjustBufferSize = True (SQL 2016+)                     │
│    → Automatically adjusts buffer size up to MaxBufferSize   │
│       MAX: 2,147,483,647 bytes (~2 GB)                       │
│                                                              │
│  Example:                                                    │
│  Row width = 500 bytes                                       │
│  DefaultBufferMaxRows = 10,000                               │
│  Buffer = 10,000 × 500 = 5,000,000 bytes (5 MB)             │
│  → SSIS uses ~5 MB per buffer                                │
│                                                              │
│  Narrow rows (50 bytes):                                     │
│  Buffer = 10,000 × 50 = 500,000 bytes → capped by MaxRows   │
│  → Increase DefaultBufferMaxRows for thin tables!            │
│                                                              │
│  Wide rows (5000 bytes):                                     │
│  Buffer = 10,000 × 5000 = 50,000,000 → capped by BufferSize │
│  → Buffer holds only ~2,000 rows at 10 MB buffer size        │
└─────────────────────────────────────────────────────────────┘
```

### Error Output (Error Handling in Data Flow)

Every source and transformation has an **Error Output** that can capture failed rows:

```
┌──────────────┐
│  OLE DB Src  │──── Normal Output ────→ [Transformations] → [Destination]
│              │
│              │──── Error Output ─────→ [Flat File Dest: errors.csv]
└──────────────┘                         Contains: ErrorCode, ErrorColumn,
                                         plus all original columns
```

**Error Disposition Options:**

| Option | Behavior |
|--------|----------|
| **Fail Component** | Entire Data Flow fails (default) |
| **Redirect Row** | Send failed row to Error Output path |
| **Ignore Failure** | Silently discard the failed row |

```sql
-- Decode SSIS error codes in the error output
-- ErrorCode values are SSIS HRESULTs
-- Use this script component to decode:
-- Row.ErrorDescription = ComponentMetaData.GetErrorDescription(Row.ErrorCode)
```

---

## 10. Package Execution — How Packages Run

### Execution Methods Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                 SSIS Package Execution Methods                   │
│                                                                  │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐  │
│  │  Visual Studio   │  │   SQL Server     │  │   dtexec.exe  │  │
│  │  (SSDT/BIDS)     │  │   Agent Job      │  │  (CLI)        │  │
│  │                  │  │                  │  │               │  │
│  │  F5 to debug     │  │  Scheduled or    │  │  Batch files  │  │
│  │  Breakpoints     │  │  on-demand       │  │  PowerShell   │  │
│  │  Watch windows   │  │                  │  │  Task Sched.  │  │
│  │  Data viewers    │  │  Most common     │  │               │  │
│  │                  │  │  production      │  │  Flexible     │  │
│  │  DEV ONLY        │  │  method          │  │  scripting    │  │
│  └──────────────────┘  └──────────────────┘  └───────────────┘  │
│                                                                  │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐  │
│  │  SSISDB Catalog  │  │   T-SQL          │  │  PowerShell   │  │
│  │  Stored Procs    │  │   (catalog       │  │  cmdlets      │  │
│  │                  │  │   stored procs)  │  │               │  │
│  │  catalog.        │  │  Embedded in     │  │  Invoke-      │  │
│  │  create_         │  │  applications    │  │  SqlCmd       │  │
│  │  execution()     │  │                  │  │               │  │
│  └──────────────────┘  └──────────────────┘  └───────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Method 1: DTEXEC (Command Line)

`dtexec.exe` is the command-line utility for running SSIS packages:

```powershell
# Run a package from the SSIS Catalog (SSISDB)
dtexec /ISServer "\SSISDB\ETL_Production\SalesETL\DailyLoad.dtsx" `
       /Server "SQLPROD01" `
       /Envreference 5        # Environment reference ID

# Run a package from file system
dtexec /F "C:\ETL\Packages\DailyLoad.dtsx" `
       /Set "\Package.Variables[User::ProcessDate].Value";"2024-01-15" `
       /Rep V                  # Verbose reporting

# Run with 32-bit runtime
"C:\Program Files (x86)\Microsoft SQL Server\160\DTS\Binn\dtexec.exe" `
       /F "C:\ETL\DailyLoad.dtsx"

# Run a package from MSDB (legacy package store)
dtexec /SQL "\ETL\DailyLoad" /Server "SQLPROD01"
```

**DTEXEC Return Codes:**

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Failure |
| 3 | Cancelled |
| 4 | Package not found |
| 5 | File not loaded |
| 6 | Internal error |

### Method 2: SQL Server Agent Jobs (Production Standard)

```sql
-- Creating a SQL Agent Job for SSIS (conceptual — typically done via SSMS GUI)

-- Step Type options for SSIS:
-- 1. "SQL Server Integration Services Package"
--    → Can execute from: SSIS Catalog, File System, SQL Server (MSDB)
--
-- Key settings in the job step:
--    Package source: SSIS Catalog
--    Server: SQLPROD01
--    Package path: \SSISDB\ETL_Production\SalesETL\DailyLoad.dtsx
--    
--    Configuration tab:
--      Environment: PROD
--      □ 32-bit runtime (check if needed for Excel)
--      Logging level: Performance
--    
--    Run as: SSIS_Execution_Proxy (proxy account)
```

**SQL Agent Job Step Properties for SSIS:**

| Property | Setting | Purpose |
|----------|---------|---------|
| **Package source** | SSIS Catalog | Where to find the package |
| **Environment** | PROD / QA / DEV | Which parameter values to use |
| **32-bit runtime** | ☐ / ☑ | Required for ACE (Excel) provider |
| **Logging level** | Basic / Performance / Verbose | How much to log in SSISDB |
| **Run as** | Proxy account | Security context for execution |

### Method 3: T-SQL (SSISDB Catalog Stored Procedures)

This is the most flexible programmatic execution method:

```sql
-- Step 1: Create an execution instance
DECLARE @execution_id BIGINT;

EXEC SSISDB.catalog.create_execution 
    @folder_name = N'ETL_Production',
    @project_name = N'SalesETL',
    @package_name = N'DailyLoad.dtsx',
    @use32bitruntime = 0,
    @reference_id = 5,          -- Environment reference ID
    @execution_id = @execution_id OUTPUT;

-- Step 2: Set parameters (override environment if needed)
EXEC SSISDB.catalog.set_execution_parameter_value 
    @execution_id = @execution_id,
    @object_type = 30,           -- 30 = Package parameter
    @parameter_name = N'ProcessDate',
    @parameter_value = N'2024-01-15';

-- Step 3: Set execution options
-- Logging level: 0=None, 1=Basic, 2=Performance, 3=Verbose, 4=RuntimeLineage
EXEC SSISDB.catalog.set_execution_parameter_value 
    @execution_id = @execution_id,
    @object_type = 50,           -- 50 = System parameter
    @parameter_name = N'LOGGING_LEVEL',
    @parameter_value = 2;        -- Performance logging

-- Step 4: Start the execution (asynchronous by default)
EXEC SSISDB.catalog.start_execution 
    @execution_id = @execution_id;

-- Step 5: Monitor the execution
SELECT 
    execution_id,
    status,          -- 1=Created, 2=Running, 3=Cancelled, 4=Failed, 
                     -- 5=Pending, 6=Ended Unexpectedly, 7=Succeeded, 9=Completing
    start_time,
    end_time,
    DATEDIFF(SECOND, start_time, end_time) AS duration_seconds
FROM SSISDB.catalog.executions 
WHERE execution_id = @execution_id;
```

### Method 4: PowerShell

```powershell
# Using the SSIS PowerShell provider
Import-Module SqlServer

# Execute via Invoke-SqlCmd (calling catalog SPs)
$params = @{
    ServerInstance = "SQLPROD01"
    Database = "SSISDB"
    Query = @"
DECLARE @execution_id BIGINT;
EXEC catalog.create_execution 
    @folder_name = N'ETL_Production',
    @project_name = N'SalesETL',
    @package_name = N'DailyLoad.dtsx',
    @execution_id = @execution_id OUTPUT;
EXEC catalog.start_execution @execution_id = @execution_id;
SELECT @execution_id AS ExecutionID;
"@
}
$result = Invoke-Sqlcmd @params
Write-Host "Execution ID: $($result.ExecutionID)"
```

### Execute Package Task (Parent-Child Pattern)

Complex ETL systems use a **master package** that calls child packages:

```
Master_DailyETL.dtsx
│
├── Execute Package Task: "Load Dimensions"
│   └── Load_Dimensions.dtsx
│       ├── DFT: Load dim.Customer
│       ├── DFT: Load dim.Product
│       └── DFT: Load dim.Date
│
├── Execute Package Task: "Load Facts" (runs after dimensions)
│   └── Load_Facts.dtsx
│       ├── DFT: Load fact.Sales
│       └── DFT: Load fact.Inventory
│
└── Execute Package Task: "Post Processing"
    └── Post_Processing.dtsx
        ├── SQL: Update aggregation tables
        └── SQL: Rebuild indexes
```

**Benefits of Parent-Child:**
- Modular development (teams work on separate packages)
- Independent testing of each package
- Parallel execution where dependencies allow
- Separate logging per child package

### Package Execution Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│               SSIS Package Execution Lifecycle                   │
│                                                                  │
│  1. VALIDATION PHASE                                             │
│     ├── Validate all connection managers (can they connect?)     │
│     ├── Validate all data flow metadata (columns match?)         │
│     ├── Validate expressions and variables                       │
│     └── DelayValidation = True skips this per-component          │
│                                                                  │
│  2. PRE-EXECUTE PHASE                                            │
│     ├── Open all connections                                     │
│     ├── Acquire locks/resources                                  │
│     ├── Fire OnPreExecute events                                 │
│     └── Allocate memory buffers (Data Flow)                      │
│                                                                  │
│  3. EXECUTE PHASE                                                │
│     ├── Control Flow executes tasks per precedence constraints   │
│     ├── Data Flow pipelines process buffers                      │
│     ├── Fire OnProgress, OnInformation events                    │
│     └── Handle errors (OnError events)                           │
│                                                                  │
│  4. POST-EXECUTE PHASE                                           │
│     ├── Close all connections                                    │
│     ├── Release resources                                        │
│     ├── Fire OnPostExecute events                                │
│     └── Commit/rollback transactions                             │
│                                                                  │
│  5. CLEANUP PHASE                                                │
│     ├── Final resource cleanup                                   │
│     └── Write execution results                                  │
└─────────────────────────────────────────────────────────────────┘
```

> [!TIP]
> **DelayValidation = True** is a critical property. Set it on tasks that connect to sources/destinations that may not exist at package startup (e.g., a table created by a previous task, or a file that's downloaded mid-execution). Without this, the package fails during validation before execution even begins.

---

## 11. SSIS Catalog (SSISDB) & Deployment Models

### Two Deployment Models

```
┌────────────────────────────────────────────────────────────────┐
│               SSIS DEPLOYMENT MODELS                            │
│                                                                │
│  ┌─────────────────────────┐  ┌────────────────────────────┐  │
│  │ PACKAGE DEPLOYMENT      │  │ PROJECT DEPLOYMENT          │  │
│  │ MODEL (Legacy)          │  │ MODEL (Modern)              │  │
│  │                         │  │                             │  │
│  │ • Deploy .dtsx files    │  │ • Deploy .ispac project     │  │
│  │   individually          │  │   bundle                    │  │
│  │ • Store in MSDB or      │  │ • Store in SSISDB           │  │
│  │   file system           │  │   (Integration Services     │  │
│  │ • Configurations via:   │  │    Catalog)                 │  │
│  │   - XML config files    │  │ • Parameters & Environments │  │
│  │   - SQL Server table    │  │ • Built-in logging          │  │
│  │   - Environment vars    │  │ • Execution reports         │  │
│  │   - Registry            │  │ • Version management        │  │
│  │   - Parent package vars │  │ • Server-side encryption    │  │
│  │                         │  │                             │  │
│  │ ❌ Legacy — avoid for   │  │ ✅ RECOMMENDED for all      │  │
│  │    new development      │  │    new SSIS development     │  │
│  └─────────────────────────┘  └────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

### Setting Up the SSIS Catalog (SSISDB)

```sql
-- 1. Enable CLR integration (required for SSISDB)
EXEC sp_configure 'clr enabled', 1;
RECONFIGURE;

-- 2. Create the catalog (via SSMS or T-SQL)
-- In SSMS: Right-click "Integration Services Catalogs" → "Create Catalog..."
-- Or via T-SQL:

-- Enable the catalog
EXEC sp_configure 'show advanced options', 1;
RECONFIGURE;

-- The catalog creation is done via SSMS GUI or:
-- Requires setting an encryption password for the master key
-- SSMS prompts: "Enable CLR Integration" and "Encryption Password"
```

### SSISDB Database Structure

```sql
-- Key SSISDB catalog views for monitoring

-- All deployed projects
SELECT folder_name, project_name, deployed_by_name, last_deployed_time
FROM SSISDB.catalog.projects p
JOIN SSISDB.catalog.folders f ON p.folder_id = f.folder_id;

-- All packages in a project
SELECT pkg.name AS package_name, pkg.package_format_version
FROM SSISDB.catalog.packages pkg
JOIN SSISDB.catalog.projects prj ON pkg.project_id = prj.project_id
WHERE prj.name = 'SalesETL';

-- All environments
SELECT f.name AS folder_name, e.name AS environment_name
FROM SSISDB.catalog.environments e
JOIN SSISDB.catalog.folders f ON e.folder_id = f.folder_id;

-- Environment variables (sensitive values are hidden)
SELECT ev.name, ev.type, ev.value, ev.sensitive
FROM SSISDB.catalog.environment_variables ev
JOIN SSISDB.catalog.environments e ON ev.environment_id = e.environment_id
WHERE e.name = 'PROD';
```

### Monitoring Executions

```sql
-- Recent execution history
SELECT TOP 20
    e.execution_id,
    e.folder_name,
    e.project_name,
    e.package_name,
    e.status,
    CASE e.status
        WHEN 1 THEN 'Created'
        WHEN 2 THEN 'Running'
        WHEN 3 THEN 'Cancelled'
        WHEN 4 THEN 'Failed'
        WHEN 5 THEN 'Pending'
        WHEN 6 THEN 'Ended Unexpectedly'
        WHEN 7 THEN 'Succeeded'
        WHEN 9 THEN 'Completing'
    END AS status_desc,
    e.start_time,
    e.end_time,
    DATEDIFF(SECOND, e.start_time, e.end_time) AS duration_seconds,
    e.caller_name,
    e.server_name
FROM SSISDB.catalog.executions e
ORDER BY e.execution_id DESC;

-- Execution messages (errors, warnings, information)
SELECT 
    em.message_time,
    em.message_type,
    CASE em.message_type
        WHEN -1 THEN 'Unknown'
        WHEN 120 THEN 'Error'
        WHEN 110 THEN 'Warning'
        WHEN 70 THEN 'Information'
        WHEN 10 THEN 'Pre-validate'
        WHEN 20 THEN 'Post-validate'
        WHEN 30 THEN 'Pre-execute'
        WHEN 40 THEN 'Post-execute'
        WHEN 60 THEN 'Progress'
        WHEN 50 THEN 'StatusChange'
        WHEN 100 THEN 'QueryCancel'
        WHEN 130 THEN 'TaskFailed'
        WHEN 90 THEN 'Diagnostic'
        WHEN 200 THEN 'Custom'
        WHEN 140 THEN 'DiagnosticEx'
    END AS message_type_desc,
    em.message_source_name,
    em.message
FROM SSISDB.catalog.event_messages em
WHERE em.operation_id = 12345  -- Replace with execution_id
    AND em.message_type IN (120, 110, 130)  -- Errors, warnings, task failures
ORDER BY em.message_time;

-- Performance statistics (when logging level >= Performance)
SELECT 
    es.execution_id,
    es.package_name,
    es.task_name,
    es.dataflow_path_name,
    es.rows_sent,
    es.execution_path,
    DATEDIFF(MILLISECOND, es.start_time, es.end_time) AS duration_ms
FROM SSISDB.catalog.execution_data_statistics es
WHERE es.execution_id = 12345
ORDER BY es.rows_sent DESC;

-- Execution component phases (detailed per-component timing)
SELECT 
    ecp.execution_id,
    ecp.package_name,
    ecp.task_name,
    ecp.subcomponent_name,
    ecp.phase,
    ecp.execution_path,
    DATEDIFF(MILLISECOND, ecp.start_time, ecp.end_time) AS duration_ms
FROM SSISDB.catalog.execution_component_phases ecp
WHERE ecp.execution_id = 12345
ORDER BY ecp.start_time;
```

### SSISDB Maintenance (Critical DBA Task)

```sql
-- SSISDB can grow very large if not maintained!

-- Check SSISDB size
SELECT 
    DB_NAME() AS DatabaseName,
    SUM(size * 8 / 1024) AS SizeMB
FROM sys.database_files
WHERE DB_NAME() = 'SSISDB';

-- Configure retention (default is 365 days — often too long)
EXEC SSISDB.catalog.configure_catalog 
    @property_name = N'RETENTION_WINDOW', 
    @property_value = 30;  -- Keep only 30 days

-- The cleanup job runs automatically via:
-- SQL Agent Job: "SSIS Server Maintenance Job"
-- Runs daily, deletes old operation data

-- Check the cleanup job status
SELECT 
    j.name, 
    ja.run_date, 
    ja.run_time, 
    ja.run_status,
    ja.run_duration
FROM msdb.dbo.sysjobs j
JOIN msdb.dbo.sysjobactivity ja ON j.job_id = ja.job_id
WHERE j.name = 'SSIS Server Maintenance Job';

-- Manual cleanup if needed
EXEC SSISDB.catalog.cleanup_server_retention_window;

-- For very large SSISDB, you may need to clean in batches
-- and then shrink the database
DBCC SHRINKDATABASE (SSISDB, 10);
```

> [!CAUTION]
> **SSISDB growth is the #1 operational issue DBAs face with SSIS.** If logging level is set to Verbose and retention is 365 days, SSISDB can grow to hundreds of GB. Set retention to 30-90 days and use Performance logging level (not Verbose) in production.

### Deploying Packages

#### Method 1: SSMS Deployment Wizard
```
Right-click SSISDB folder → Deploy Project → 
  Select .ispac file → Choose target folder → Deploy
```

#### Method 2: T-SQL Deployment
```sql
-- Deploy an .ispac file via T-SQL
DECLARE @project_binary VARBINARY(MAX);

-- Read the .ispac file
SELECT @project_binary = 
    CAST(BulkColumn AS VARBINARY(MAX))
FROM OPENROWSET(
    BULK 'C:\Deploy\SalesETL.ispac', 
    SINGLE_BLOB
) AS ProjectFile;

-- Deploy to catalog
EXEC SSISDB.catalog.deploy_project 
    @folder_name = N'ETL_Production',
    @project_name = N'SalesETL',
    @project_stream = @project_binary,
    @operation_id = NULL;
```

#### Method 3: ISDeploymentWizard.exe (CLI)
```powershell
ISDeploymentWizard.exe /Silent `
    /SourcePath:"C:\Deploy\SalesETL.ispac" `
    /DestinationServer:"SQLPROD01" `
    /DestinationPath:"/SSISDB/ETL_Production/SalesETL"
```

---

## 12. Performance Tuning, Error Handling & Production Operations

### Performance Tuning Checklist

#### Data Flow Optimizations

| Area | Recommendation | Impact |
|------|---------------|--------|
| **Source Query** | Use `SQL Command` mode, not `Table or View` | Reduces I/O, memory |
| **Column Selection** | Select only needed columns | Less buffer memory |
| **Sort** | Sort in source query, not in SSIS | Major perf improvement |
| **Aggregate** | GROUP BY in source query | Major perf improvement |
| **Lookup Cache** | Use Full Cache for reference tables < 10M rows | Eliminates per-row DB calls |
| **Buffer Size** | Increase `DefaultBufferSize` for wide rows | Better throughput |
| **Buffer Max Rows** | Increase `DefaultBufferMaxRows` for narrow rows | Better throughput |
| **Max Concurrent Executables** | Set at package level (default = -1 = #cores) | Controls parallelism |
| **Fast Load** | Always use Table/View – Fast Load mode | Bulk insert performance |
| **Table Lock** | Enable TABLOCK in destination | Enables minimal logging |
| **Commit Size** | Set to 100K-500K rows | Prevents massive log growth |
| **Network Packet Size** | Increase to 32767 in connection string | Reduces network roundtrips |

#### Connection String Performance Properties
```
Provider=MSOLEDBSQL;Server=SQLPROD01;Database=DW;Integrated Security=SSPI;
Packet Size=32767;Application Name=SSIS-DailyLoad;
```

### Error Handling Patterns

#### Pattern 1: Error Redirect + Logging

```
Data Flow:
  OLE DB Source
  │
  ├── (Success) → Transformations → OLE DB Destination
  │                                  │
  │                                  ├── (Success) → [End]
  │                                  │
  │                                  └── (Error Redirect) → Derived Column
  │                                       (Add ErrorCode description,
  │                                        timestamp, package name)
  │                                       → Flat File Destination
  │                                         (error_log_YYYYMMDD.csv)
  │
  └── (Error Redirect) → Flat File Destination
```

#### Pattern 2: Control Flow Error Handling

```
Control Flow:
  ┌──────────────┐
  │ Load Data    │
  └──────┬───────┘
     ┌───┴───┐
     │       │
  (Success) (Failure)
     │       │
     ▼       ▼
  ┌──────┐ ┌──────────────┐
  │ Next │ │ Send Mail    │
  │ Task │ │ Task (Alert) │
  └──────┘ └──────┬───────┘
                  │
                  ▼
           ┌──────────────┐
           │ Script Task: │
           │ Log error to │
           │ audit table  │
           └──────────────┘
```

#### Pattern 3: Event Handlers

```
Package-level Event Handlers:

OnError:
  → Execute SQL Task: INSERT INTO ETL.ErrorLog
    (PackageName, TaskName, ErrorCode, ErrorDescription, ExecutionID)
    VALUES (?, ?, ?, ?, ?)
  → Send Mail Task: Alert DBA team

OnPreExecute:
  → Execute SQL Task: INSERT INTO ETL.AuditLog
    (PackageName, TaskName, Status, StartTime)

OnPostExecute:
  → Execute SQL Task: UPDATE ETL.AuditLog SET EndTime = GETDATE()
    WHERE TaskName = ? AND ExecutionID = ?
```

### Logging Options

| Method | Pros | Cons |
|--------|------|------|
| **SSISDB Built-in Logging** | Automatic, no setup; catalog views | Requires Project Deployment Model |
| **Custom Audit Tables** | Full control, application-specific | Must build yourself |
| **Windows Event Log** | OS-level visibility | Limited detail |
| **SQL Server Profiler / XEvents** | Capture actual SQL queries | Performance overhead |
| **Text File Logging** | Simple, always works | Hard to query; no rotation |

### Custom Audit Framework (Production-Ready)

```sql
-- Create audit tables for ETL monitoring
CREATE TABLE ETL.PackageAudit (
    AuditID BIGINT IDENTITY(1,1) PRIMARY KEY,
    ExecutionID BIGINT,
    PackageName NVARCHAR(256),
    TaskName NVARCHAR(256),
    Status NVARCHAR(20),  -- 'Started', 'Succeeded', 'Failed'
    RowsProcessed BIGINT,
    ErrorMessage NVARCHAR(4000),
    StartTime DATETIME2 DEFAULT SYSDATETIME(),
    EndTime DATETIME2,
    Duration_Seconds AS DATEDIFF(SECOND, StartTime, EndTime),
    ServerName NVARCHAR(128) DEFAULT @@SERVERNAME,
    UserName NVARCHAR(128) DEFAULT SUSER_SNAME()
);

CREATE TABLE ETL.ErrorLog (
    ErrorID BIGINT IDENTITY(1,1) PRIMARY KEY,
    ExecutionID BIGINT,
    PackageName NVARCHAR(256),
    TaskName NVARCHAR(256),
    ErrorCode INT,
    ErrorDescription NVARCHAR(4000),
    ErrorColumn NVARCHAR(256),
    SourceRowData NVARCHAR(MAX),
    ErrorTime DATETIME2 DEFAULT SYSDATETIME()
);

-- Create indexes for performance
CREATE INDEX IX_PackageAudit_Package 
ON ETL.PackageAudit (PackageName, StartTime DESC);

CREATE INDEX IX_PackageAudit_Status 
ON ETL.PackageAudit (Status) 
INCLUDE (PackageName, StartTime, EndTime);
```

### Production Operations Runbook

#### Daily Monitoring Queries

```sql
-- 1. Failed packages in the last 24 hours
SELECT 
    package_name,
    start_time,
    end_time,
    DATEDIFF(MINUTE, start_time, end_time) AS duration_min,
    caller_name
FROM SSISDB.catalog.executions
WHERE status = 4  -- Failed
    AND start_time > DATEADD(HOUR, -24, GETDATE())
ORDER BY start_time DESC;

-- 2. Long-running packages (still executing)
SELECT 
    execution_id,
    package_name,
    start_time,
    DATEDIFF(MINUTE, start_time, GETDATE()) AS running_minutes,
    server_name,
    caller_name
FROM SSISDB.catalog.executions
WHERE status = 2  -- Running
ORDER BY start_time;

-- 3. Stop a running package
EXEC SSISDB.catalog.stop_operation @operation_id = 12345;

-- 4. Execution trend analysis
SELECT 
    package_name,
    CAST(start_time AS DATE) AS execution_date,
    COUNT(*) AS execution_count,
    SUM(CASE WHEN status = 7 THEN 1 ELSE 0 END) AS succeeded,
    SUM(CASE WHEN status = 4 THEN 1 ELSE 0 END) AS failed,
    AVG(DATEDIFF(SECOND, start_time, end_time)) AS avg_duration_sec,
    MAX(DATEDIFF(SECOND, start_time, end_time)) AS max_duration_sec
FROM SSISDB.catalog.executions
WHERE start_time > DATEADD(DAY, -30, GETDATE())
GROUP BY package_name, CAST(start_time AS DATE)
ORDER BY package_name, execution_date DESC;

-- 5. SSISDB database size monitoring
USE SSISDB;
SELECT 
    type_desc,
    name AS file_name,
    size * 8 / 1024 AS size_mb,
    FILEPROPERTY(name, 'SpaceUsed') * 8 / 1024 AS used_mb
FROM sys.database_files;

-- 6. Count of operations by type (to understand SSISDB growth)
SELECT 
    DATEPART(MONTH, start_time) AS [Month],
    DATEPART(YEAR, start_time) AS [Year],
    COUNT(*) AS operation_count
FROM SSISDB.catalog.operations
GROUP BY DATEPART(YEAR, start_time), DATEPART(MONTH, start_time)
ORDER BY [Year] DESC, [Month] DESC;
```

### SSIS on Azure (Modern Deployment)

For Azure, SSIS packages run on **Azure Data Factory's SSIS Integration Runtime (IR)**:

```
┌─────────────────────────────────────────────────────────────────┐
│           Azure-SSIS Integration Runtime                         │
│                                                                  │
│  ┌────────────────────┐  ┌──────────────────┐                   │
│  │  Azure Data        │  │  SSISDB hosted   │                   │
│  │  Factory           │──│  on Azure SQL    │                   │
│  │  Pipeline          │  │  Database or     │                   │
│  │  (Execute SSIS     │  │  Azure SQL MI    │                   │
│  │   Package activity)│  │                  │                   │
│  └────────────────────┘  └──────────────────┘                   │
│                                                                  │
│  ┌────────────────────────────────────────────┐                 │
│  │  Azure-SSIS IR (VM cluster)                │                 │
│  │  • Runs your existing .dtsx packages       │                 │
│  │  • Supports custom components              │                 │
│  │  • Can join your VNet for on-prem access   │                 │
│  │  • Node size: Standard_D8_v3 or larger     │                 │
│  │  • Auto-scaling available                  │                 │
│  └────────────────────────────────────────────┘                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Quick Reference Card

### SSIS Key File Extensions

| Extension | What It Is |
|-----------|-----------|
| `.dtsx` | SSIS package (XML) |
| `.ispac` | SSIS project deployment file (ZIP container with all packages + metadata) |
| `.dtsConfig` | XML configuration file (Package Deployment Model) |
| `.conmgr` | Project-level connection manager |
| `.params` | Project parameters file |
| `.dtproj` | Visual Studio project file |

### Essential T-SQL for SSIS DBA

```sql
-- Who's currently running SSIS packages?
SELECT * FROM SSISDB.catalog.executions WHERE status = 2;

-- Kill a stuck package
EXEC SSISDB.catalog.stop_operation @operation_id = ???;

-- Check SSISDB health
EXEC SSISDB.catalog.configure_catalog @property_name = N'RETENTION_WINDOW', @property_value = 30;

-- View package parameters
SELECT * FROM SSISDB.catalog.object_parameters 
WHERE project_name = 'MyProject';

-- View environment variables
SELECT * FROM SSISDB.catalog.environment_variables;

-- Backup SSISDB master key (disaster recovery!)
OPEN MASTER KEY DECRYPTION BY PASSWORD = 'YourCatalogPassword';
BACKUP MASTER KEY TO FILE = 'C:\Backup\SSISDB_MasterKey.bak'
    ENCRYPTION BY PASSWORD = 'BackupPassword!';
CLOSE MASTER KEY;
```

### Common Troubleshooting

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| "Data source name not found" | 32/64-bit ODBC DSN mismatch | Create DSN in correct bitness admin |
| "Cannot connect to OLE DB provider" | Provider not installed | Install MSOLEDBSQL / ACE on SSIS server |
| Package works in VS but fails on server | 32-bit vs 64-bit runtime | Check "Use 32-bit runtime" in Agent job |
| "The package is encrypted with a user key" | Protection level issue | Change to ServerStorage or EncryptSensitiveWithPassword |
| "Access denied" on file path | Service account permissions | Grant SSIS service account NTFS permissions |
| SSISDB very large | No retention configured | Set RETENTION_WINDOW; run cleanup job |
| Lookup fails with out of memory | Full cache too large | Use Partial Cache or filter lookup query |
| Slow data load | Not using Fast Load | Switch to "Table or view – fast load" |
| Long validation time | DelayValidation = False | Set DelayValidation = True on slow-to-validate tasks |
| Parameters not being used | Environment not referenced | Create environment reference for the project |

---

> [!IMPORTANT]
> **For the Nomura Interview:** Be ready to explain:
> 1. The difference between Control Flow and Data Flow
> 2. Why OLE DB is preferred over ODBC for SQL Server
> 3. How you'd set up package security with environments and proxy accounts
> 4. Your approach to monitoring failed packages (SSISDB catalog views)
> 5. The staging pattern (truncate → bulk load → merge)
> 6. How you handle SSISDB growth in production
> 7. 32-bit vs 64-bit runtime issues and when each is needed
