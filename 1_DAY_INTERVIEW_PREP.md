# 📚 1-DAY COMPREHENSIVE INTERVIEW PREPARATION
## Senior DBA | MSSQL · Linux · Automation · Log Management · L3 Escalation
### Study Duration: 8–10 Hours | Read → Understand → Speak Out Loud → Repeat

---

> **How to use this file:**
> - Work through each section in order
> - After reading each concept → close your eyes and explain it in 1 minute out loud
> - Mark sections with ✅ as you complete them
> - Don't skip the Q&A — speaking answers trains your interview recall
> - Evening = mock interview, no notes

---

# 📅 DAY STRUCTURE

| Time Block | Session | Topics |
|---|---|---|
| 6:00 – 9:00 AM | 🌅 Morning Block 1 | Always On AG, WSFC, Performance Tuning |
| 9:00 – 12:00 PM | 🌄 Morning Block 2 | Stored Procedures, Backup/Restore, Security |
| 12:00 – 1:00 PM | 🍽️ Break | Rest, light revision only |
| 1:00 – 4:00 PM | ☀️ Afternoon Block 1 | Linux, Shell/Python, Ansible |
| 4:00 – 6:00 PM | 🌇 Afternoon Block 2 | Grafana, Splunk, Loki, L3 Escalation |
| 6:00 – 7:00 PM | 🌆 Evening | PostgreSQL, MySQL, Edge topics |
| 7:00 – 9:00 PM | 🌙 Night | Full mock interview (no notes) |
| 9:00 PM | 🛑 STOP | Light bridge-answer review only. Then sleep. |

---
---

# 🌅 MORNING BLOCK 1 — ALWAYS ON AG + WSFC + PERFORMANCE TUNING

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 1 — Always On Availability Groups (AG)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### What Is Always On AG?

Always On Availability Groups is SQL Server's **enterprise HA/DR solution** that works at the **database level** (not instance level). It streams the transaction log from a primary replica to one or more secondary replicas in near-real-time. Unlike Failover Cluster Instances (FCI), AG does **not** require shared storage.

Key differentiators from FCI:
- AG = database level. FCI = instance level.
- AG = no shared storage. FCI = shared storage required.
- AG = readable secondaries (offload reporting). FCI = no readable secondary.
- AG = geo-DR possible (async). FCI = single-site.

### Component Reference
| Component | Role |
|---|---|
| **Primary Replica** | Handles all read-write workloads |
| **Secondary Replica** | Receives log stream; readable if configured |
| **AG Listener** | Virtual IP/name — clients connect here, not to server directly |
| **WSFC** | Windows Server Failover Cluster — provides quorum + health monitoring |
| **Mirroring Endpoint** | Port 5022 — how replicas communicate log records |
| **Log Send Queue** | Log generated on primary, NOT YET sent to secondary → **affects RPO** |
| **Redo Queue** | Log received by secondary but NOT YET applied → **affects RTO** |

### Synchronization Modes — Understand Deeply
| Mode | How It Works | Data Loss | Failover |
|---|---|---|---|
| **Synchronous** | Primary WAITS for secondary to harden log before confirming commit | **Zero** | Automatic or Manual |
| **Asynchronous** | Primary commits without waiting for secondary | **Possible** | Manual only |

> **Key insight:** In a typical enterprise setup: sync replicas in same datacenter (HA), async replica in DR datacenter (DR). Sync replica = commit latency increases slightly = only viable on low-latency LAN.

### Failover Types
1. **Automatic Failover** — Requires: synchronous commit + SYNCHRONIZED state + WSFC detects failure. Happens without DBA intervention.
2. **Planned Manual Failover** — DBA-initiated, zero data loss, used for maintenance. `ALTER AVAILABILITY GROUP [MyAG] FAILOVER;`
3. **Forced Failover** — Last resort when primary is truly down. Possible data loss. Requires explicit decision. `ALTER AVAILABILITY GROUP [MyAG] FORCE_FAILOVER_ALLOW_DATA_LOSS;`

### Read-Only Routing (Readable Secondaries)
```sql
-- Configure read-only routing URL on each replica
ALTER AVAILABILITY GROUP [MyAG] MODIFY REPLICA ON 'SQL-SECONDARY-01'
WITH (SECONDARY_ROLE (READ_ONLY_ROUTING_URL = N'TCP://SQL-SECONDARY-01:1433'));

-- Configure routing list on primary role
ALTER AVAILABILITY GROUP [MyAG] MODIFY REPLICA ON 'SQL-PRIMARY-01'
WITH (PRIMARY_ROLE (READ_ONLY_ROUTING_LIST = ('SQL-SECONDARY-01', 'SQL-SECONDARY-02')));
```
App connects with: `ApplicationIntent=ReadOnly` in connection string → listener routes to secondary.

> ⚠️ **Connection pool caching gotcha:** .NET connection pools may cache the direct primary connection and bypass routing. Fix: `Connection Lifetime = 60` in connection string or restart app pool.

### Critical DMVs — Know These Cold
```sql
-- 1. Replica states — health, sync, role
SELECT replica_server_name, role_desc, synchronization_state_desc,
       connected_state_desc, operational_state_desc
FROM sys.dm_hadr_availability_replica_states;

-- 2. Per-database log queues — RPO and RTO risk
SELECT db_name(database_id) AS db_name, synchronization_state_desc,
       log_send_queue_size / 1024  AS send_queue_mb,   -- affects RPO
       redo_queue_size / 1024      AS redo_queue_mb,   -- affects RTO
       log_send_rate, redo_rate
FROM sys.dm_hadr_database_replica_states;

-- 3. AG overall health
SELECT name, primary_replica, synchronization_health_desc, primary_recovery_health_desc
FROM sys.dm_hadr_availability_group_states
JOIN sys.availability_groups USING (group_id);

-- 4. Listener configuration
SELECT dns_name, port, ip_configuration_string_from_cluster
FROM sys.availability_group_listeners al
JOIN sys.availability_group_listener_ip_addresses ip ON al.listener_id = ip.listener_id;

-- 5. Troubleshoot AG not synchronizing
SELECT database_name, is_suspended, suspend_reason_desc,
       synchronization_state_desc, last_commit_time
FROM sys.dm_hadr_database_replica_states;
```

### AG Health Monitoring — What to Watch
| Metric | Alert Threshold | Action |
|---|---|---|
| `synchronization_state_desc` | NOT SYNCHRONIZED | Check port 5022, network, disk I/O on secondary |
| `log_send_queue_size` | > 100MB | Secondary can't consume fast enough; RPO risk |
| `redo_queue_size` | > 500MB | Secondary disk I/O slow; RTO risk |
| `connected_state_desc` | DISCONNECTED | Network issue, endpoint failure |
| `operational_state_desc` | FAILED_OVER, PENDING_FAILOVER | AG failover in progress |

### AG Troubleshooting — Secondary NOT SYNCHRONIZING
```
Step 1: sys.dm_hadr_availability_replica_states → confirm state
Step 2: Check SQL Error Log on secondary → transport errors?
Step 3: Verify port 5022 open between replicas (telnet or Test-NetConnection)
Step 4: Check AG endpoint service account has CONNECT permission on endpoint
Step 5: Check secondary database not in suspect/recovery state
Step 6: Check disk I/O on secondary → io_stall on log file?
Step 7: Check redo queue → if huge = secondary I/O bottleneck
```

### Interview Q&A — Always On AG

**Q: Explain AG vs FCI.**
> AG = database-level HA, no shared storage, readable secondaries, geo-DR capable. FCI = instance-level HA, shared storage, single-site, no readable secondary. For production: AG in same DC for HA (sync), AG to DR DC (async). Both can coexist.

**Q: What is Log Send Queue vs Redo Queue?**
> Send Queue = log generated on primary not yet sent to secondary → indicates RPO risk. Redo Queue = log received on secondary but not yet applied → indicates RTO risk — if we failover right now, recovery will take proportionally longer. Monitor both via `sys.dm_hadr_database_replica_states`.

**Q: Troubleshoot NOT SYNCHRONIZING secondary.**
> Check error log, verify port 5022, confirm endpoint CONNECT permission, check secondary disk I/O stall, verify database not in suspect state. Most common cause: disk I/O bottleneck on secondary causing redo thread to fall behind.

**Q: Can you add a database to an existing AG?**
> Full backup → restore WITH NORECOVERY on secondaries → `ALTER AVAILABILITY GROUP [MyAG] ADD DATABASE [MyDB]` → on each secondary: `ALTER DATABASE [MyDB] SET HADR AVAILABILITY GROUP = [MyAG]`. Monitor until SYNCHRONIZED.

**Q: What happens to the AG Listener during failover?**
> WSFC moves the IP resource to the new primary node. DNS TTL can cause brief latency — mitigate with `RegisterAllProvidersIP=1` and reduced HostRecordTTL. Clients reconnect via same listener name — transparent after reconnect.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 2 — WSFC (Windows Server Failover Clustering)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Quorum Types — Memorise This Table
| Type | Configuration | When to Use |
|---|---|---|
| **Node Majority** | Odd number of nodes, each = 1 vote | 3, 5, 7 node clusters |
| **Node + Disk Witness** | Even nodes + shared disk witness | Even nodes, same datacenter |
| **Node + File Share Witness** | Even nodes + UNC path witness | Even nodes, no shared disk |
| **Cloud Witness** | Azure Blob Storage as witness | Azure IaaS, geo-stretched clusters |

> **Cloud Witness:** Best for Azure VM AG clusters. Uses an Azure Storage Account — eliminates need for a third datacenter to hold quorum. Configure via Failover Cluster Manager or PowerShell.

### Key WSFC Concepts
- **Split-brain prevention:** Quorum ensures only one side proceeds. If a node loses quorum, it goes offline — preventing two "primaries" from existing simultaneously.
- **IsAlive check:** Every 5 seconds — basic heartbeat.
- **LooksAlive check:** Every 60 seconds — deeper health check.
- **Cluster log:** `%windir%\Cluster\cluster.log` — always check here first after an unplanned failover.

```powershell
# Check cluster quorum
Get-ClusterQuorum

# Check cluster node status
Get-ClusterNode

# Check all cluster resources (including AG listener)
Get-ClusterResource | Select Name, State, OwnerGroup

# Force cluster resource online (e.g., after listener failure)
Start-ClusterResource -Name "AG_Listener_OrdersDB"

# View cluster log
Get-ClusterLog -Destination C:\ClusterLogs\
```

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 3 — PERFORMANCE TUNING (Your Core Strength)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### The Performance Tuning Mental Model
```
COMPLAINT: "System is slow"
      ↓
STEP 1: What are sessions waiting for? (Wait statistics)
      ↓
STEP 2: Is there active blocking? (Blocking chain)
      ↓
STEP 3: What is consuming resources? (CPU, I/O, Memory)
      ↓
STEP 4: What query is causing it? (Execution plan)
      ↓
STEP 5: Why is the plan bad? (Statistics, missing index, parameter sniffing)
      ↓
STEP 6: Fix — Index, Statistics, Query hint, Resource Governor, Isolation level
```

### Complete First-Response Diagnostic
```sql
-- ═══ STEP 1: What is happening right now? ═══
SELECT r.session_id, r.status, r.blocking_session_id,
       r.wait_type, r.wait_time / 1000.0 AS wait_sec,
       r.cpu_time, r.logical_reads, r.reads,
       s.login_name, s.program_name, s.host_name,
       LEFT(t.text, 500) AS query_snippet
FROM sys.dm_exec_requests r
JOIN sys.dm_exec_sessions s ON r.session_id = s.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.session_id > 50  -- exclude system sessions
ORDER BY r.cpu_time DESC;

-- ═══ STEP 2: Cumulative wait stats (exclude noise) ═══
SELECT TOP 15 wait_type,
       wait_time_ms / 1000.0        AS total_wait_sec,
       waiting_tasks_count,
       wait_time_ms / NULLIF(waiting_tasks_count, 0) AS avg_wait_ms
FROM sys.dm_os_wait_stats
WHERE wait_type NOT IN (
    'SLEEP_TASK','WAITFOR','LAZYWRITER_SLEEP','SQLTRACE_BUFFER_FLUSH',
    'BROKER_TO_FLUSH','CLR_AUTO_EVENT','DISPATCHER_QUEUE_SEMAPHORE',
    'FT_IFTS_SCHEDULER_IDLE_WAIT','HADR_WORK_QUEUE','HADR_FILESTREAM_IOMGR_IOCOMPLETION',
    'REQUEST_FOR_DEADLOCK_SEARCH','RESOURCE_QUEUE','SERVER_IDLE_CHECK',
    'SNI_HTTP_ACCEPT','SP_SERVER_DIAGNOSTICS_SLEEP','XE_DISPATCHER_WAIT',
    'XE_TIMER_EVENT','CHECKPOINT_QUEUE','DBMIRROR_EVENTS_QUEUE')
ORDER BY wait_time_ms DESC;

-- ═══ STEP 3: Missing indexes (high impact) ═══
SELECT TOP 10
    mig.avg_total_user_cost * mig.avg_user_impact * (mig.user_seeks + mig.user_scans) AS Impact_Score,
    mid.statement AS table_name,
    mid.equality_columns, mid.inequality_columns, mid.included_columns,
    mig.user_seeks, mig.user_scans, mig.last_user_seek
FROM sys.dm_db_missing_index_group_stats mig
JOIN sys.dm_db_missing_index_groups g ON mig.group_id = g.index_group_id
JOIN sys.dm_db_missing_index_details mid ON g.index_handle = mid.index_handle
ORDER BY Impact_Score DESC;

-- ═══ STEP 4: Top expensive queries by CPU ═══
SELECT TOP 10
    qs.total_worker_time / qs.execution_count / 1000 AS avg_cpu_ms,
    qs.total_elapsed_time / qs.execution_count / 1000 AS avg_duration_ms,
    qs.total_logical_reads / qs.execution_count       AS avg_logical_reads,
    qs.execution_count,
    qs.last_execution_time,
    LEFT(st.text, 500)                                AS query_text,
    qp.query_plan
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
ORDER BY avg_cpu_ms DESC;

-- ═══ STEP 5: Disk I/O stall per file ═══
SELECT DB_NAME(vfs.database_id) AS db_name,
       mf.type_desc, mf.physical_name,
       vfs.io_stall_read_ms  / NULLIF(vfs.num_of_reads,  0) AS avg_read_stall_ms,
       vfs.io_stall_write_ms / NULLIF(vfs.num_of_writes, 0) AS avg_write_stall_ms,
       vfs.num_of_reads, vfs.num_of_writes
FROM sys.dm_io_virtual_file_stats(NULL, NULL) vfs
JOIN sys.master_files mf ON vfs.database_id = mf.database_id
                         AND vfs.file_id     = mf.file_id
ORDER BY avg_read_stall_ms DESC;
```

### Wait Type Masterclass
| Wait Type | Root Cause | Investigation | Fix |
|---|---|---|---|
| `CXPACKET` | Parallelism; thread sync | Check CXCONSUMER ratio (2017+) | Tune MAXDOP, raise cost threshold |
| `CXCONSUMER` | Parallel skew (2017+) | One thread much slower = skew | Index fix on skewed partition |
| `LCK_M_S/U/X` | Lock contention | `sys.dm_tran_locks`, blocking chain | Missing index, RCSI, shorten transactions |
| `PAGEIOLATCH_SH` | Data page not in buffer pool → disk read | `dm_io_virtual_file_stats` stall | Add RAM; faster disk; optimize query |
| `PAGEIOLATCH_EX` | Page being written | Log file writes | NVMe for data files |
| `PAGELATCH_EX` | Hot page in buffer pool | TempDB PFS/GAM pages; last-page insert | More TempDB files; NEWSEQUENTIALID |
| `WRITELOG` | Transaction log I/O latency | Avg write stall on .ldf | Move log to NVMe |
| `RESOURCE_SEMAPHORE` | Query waiting for memory grant | `sys.dm_exec_query_memory_grants` | Tune sort/hash; fix poorly estimated queries |
| `SOS_SCHEDULER_YIELD` | CPU saturation; queries yielding | CPU % in OS metrics | Optimize queries; reduce compilations |
| `ASYNC_NETWORK_IO` | Client consuming slow | Network bandwidth? Client-side slow? | App-side fix; batch smaller results |

### Index Maintenance
```sql
-- Check fragmentation
SELECT OBJECT_NAME(s.object_id) AS TableName, i.name AS IndexName,
       s.avg_fragmentation_in_percent, s.page_count, s.index_type_desc
FROM sys.dm_db_index_physical_stats(DB_ID(), NULL, NULL, NULL, 'SAMPLED') s
JOIN sys.indexes i ON s.object_id = i.object_id AND s.index_id = i.index_id
WHERE s.avg_fragmentation_in_percent > 5 AND s.page_count > 1000
ORDER BY s.avg_fragmentation_in_percent DESC;

-- REORGANIZE: 5–30% fragmentation (online, low-impact)
ALTER INDEX [IX_Orders_CustID] ON dbo.Orders REORGANIZE;

-- REBUILD: >30% fragmentation
ALTER INDEX [IX_Orders_CustID] ON dbo.Orders REBUILD WITH (ONLINE = ON, MAXDOP = 4);

-- Covering index (eliminates key lookup)
CREATE INDEX [IX_Orders_CustID_Inc] ON dbo.Orders (CustomerID)
INCLUDE (OrderDate, Amount, Status);  -- Include projected columns
```

### Query Store — Advanced DBA Usage
```sql
-- Find queries with plan regression
SELECT q.query_id, qt.query_sql_text,
       MIN(rs.avg_duration) AS best_avg_us,
       MAX(rs.avg_duration) AS worst_avg_us,
       COUNT(DISTINCT p.plan_id) AS plan_count
FROM sys.query_store_query q
JOIN sys.query_store_query_text qt ON q.query_text_id = qt.query_text_id
JOIN sys.query_store_plan p        ON q.query_id      = p.query_id
JOIN sys.query_store_runtime_stats rs ON p.plan_id   = rs.plan_id
GROUP BY q.query_id, qt.query_sql_text
HAVING COUNT(DISTINCT p.plan_id) > 1   -- multiple plans = regression candidate
   AND MAX(rs.avg_duration) > MIN(rs.avg_duration) * 2  -- 2x slowdown
ORDER BY MAX(rs.avg_duration) DESC;

-- Force a specific (good) plan
EXEC sys.sp_query_store_force_plan @query_id = 42, @plan_id = 7;

-- Unforce
EXEC sys.sp_query_store_unforce_plan @query_id = 42, @plan_id = 7;

-- Automatic plan correction (SQL 2017+)
ALTER DATABASE [MyDB] SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON);

-- Check tuning recommendations
SELECT reason, score, state,
       JSON_VALUE(details,'$.implementationDetails.script') AS fix_script
FROM sys.dm_db_tuning_recommendations
WHERE state = 'Active'
ORDER BY score DESC;
```

### Deadlock Detection & Resolution
```sql
-- Read deadlock graphs from System Health session
SELECT
    xdr.value('@timestamp','datetime2') AS DeadlockTime,
    xdr.value('(//deadlock/process/@loginname)[1]','nvarchar(100)') AS Victim_Login,
    xdr.value('(//deadlock/process/inputbuf)[1]','nvarchar(max)') AS Victim_Query,
    xdr.query('.') AS FullDeadlockGraph
FROM (
    SELECT CAST(target_data AS XML) AS target_data
    FROM sys.dm_xe_session_targets xst
    JOIN sys.dm_xe_sessions xs ON xs.address = xst.event_session_address
    WHERE xs.name = 'system_health' AND xst.target_name = 'ring_buffer'
) AS Data
CROSS APPLY target_data.nodes('//RingBufferTarget/event[@name="xml_deadlock_report"]') AS XEventData(xdr)
ORDER BY DeadlockTime DESC;
```

**Deadlock resolution strategies:**
1. Consistent lock order across all transactions (most important)
2. Enable RCSI — readers don't block writers
3. Short transactions — commit quickly, hold locks briefly
4. Covering indexes — reduce number of locks acquired
5. SNAPSHOT isolation for readers

### MAXDOP and Cost Threshold Configuration
```sql
-- Best practice for OLTP:
-- MAXDOP = max cores per NUMA node; typically 4–8
-- Cost Threshold = 40–50 (default 5 is far too low)
EXEC sp_configure 'max degree of parallelism', 4;
EXEC sp_configure 'cost threshold for parallelism', 50;
RECONFIGURE WITH OVERRIDE;

-- SQL 2019+: Database-scoped override
ALTER DATABASE SCOPED CONFIGURATION SET MAXDOP = 4;
```

### Memory — Page Life Expectancy
```sql
-- PLE monitoring
SELECT cntr_value AS PLE_seconds
FROM sys.dm_os_performance_counters
WHERE counter_name = 'Page life expectancy'
AND object_name LIKE '%Buffer Manager%';
-- Target: Buffer Pool GB × 150 (e.g., 64GB buffer pool → PLE > 9600)

-- Buffer pool by database
SELECT DB_NAME(database_id) AS DB, COUNT(*) * 8 / 1024 AS BufferMB
FROM sys.dm_os_buffer_descriptors
GROUP BY database_id ORDER BY BufferMB DESC;

-- Memory grants in-flight
SELECT session_id, requested_memory_kb, granted_memory_kb,
       used_memory_kb, ideal_memory_kb, query_cost
FROM sys.dm_exec_query_memory_grants;

-- Set max server memory (leave 10% of RAM for OS, min 4GB)
EXEC sp_configure 'max server memory (MB)', 112640; -- For 128GB server → 110GB SQL
RECONFIGURE;
```

### Interview Q&A — Performance Tuning

**Q: Query suddenly 10x slower. How do you troubleshoot?**
> First check: 1) Query Store → has plan changed? 2) `sys.dm_exec_requests` → is it blocked? 3) `sys.dm_os_wait_stats` → what wait type? 4) Statistics last updated? 5) Data volume change? 6) Parameter sniffing — same SP, different param profile? Fix sequence: unblock → update stats → force good plan → fix index if needed.

**Q: What is parameter sniffing and how do you fix it?**
> SQL Server compiles a stored procedure plan based on the first set of parameter values. If that plan is suboptimal for other parameter values (e.g., plan for 1 row is different than plan for 1M rows), performance degrades for other callers.
> Fix options: `OPTION(OPTIMIZE FOR UNKNOWN)` — use average density instead of sniffed value. `OPTION(RECOMPILE)` — compile fresh every call (CPU cost). `WITH RECOMPILE` on SP. Force specific plan via Query Store (no deployment needed). Local variable trick — assigns parameter to local var, breaks sniffing.

**Q: CXPACKET is high — is that always bad?**
> No — CXPACKET alone just means parallel queries. Check CXCONSUMER (SQL 2017+): high CXCONSUMER = one parallel thread is much slower = skew problem = bad parallelism. Fix: lower MAXDOP, fix the skewed index/data distribution, raise cost threshold to reduce unnecessary parallelism.

**Q: What is a covering index and when do you use it?**
> A non-clustered index that includes all columns a query needs — the key columns (for seek) plus INCLUDE columns (for projection). Eliminates the key lookup back to the clustered index for each row. Use when: high-frequency queries doing key lookups visible in execution plans. `CREATE INDEX IX ON Orders(CustomerID) INCLUDE(OrderDate, Amount, Status);`

---

# 🌄 MORNING BLOCK 2 — STORED PROCEDURES + BACKUP/RESTORE + SECURITY

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 4 — STORED PROCEDURES (HIGH PRIORITY — NEW JD REQUIREMENT)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Why DBAs Must Know Stored Procedures Deeply
Stored procedures are not just for developers. As a senior DBA you need to:
- **Diagnose** poorly performing SPs (plan caching, statistics, cardinality)
- **Write** DBA automation SPs (health checks, monitoring, maintenance)
- **Optimise** production SPs without application redeployment (Query Store)
- **Secure** access through SP execution permissions (principle of least privilege)
- **Troubleshoot** parameter sniffing, recompilation, and plan stability

### The Gold Standard SP Template
```sql
CREATE OR ALTER PROCEDURE dbo.usp_TransferFunds
    @FromAccount  INT,
    @ToAccount    INT,
    @Amount       DECIMAL(18, 4),
    @TransactionID UNIQUEIDENTIFIER OUTPUT     -- Output parameter
AS
BEGIN
    -- ═══ ALWAYS INCLUDE THESE TWO ═══
    SET NOCOUNT ON;       -- Suppress "N rows affected" — reduces TDS protocol noise
    SET XACT_ABORT ON;    -- Auto-rollback ENTIRE transaction on ANY runtime error
                          -- Without this: only the failing statement rolls back

    -- Input validation before touching data
    IF @Amount <= 0
        THROW 50001, 'Transfer amount must be positive.', 1;

    IF @FromAccount = @ToAccount
        THROW 50002, 'Source and destination accounts must differ.', 1;

    BEGIN TRY
        BEGIN TRANSACTION;

            -- Check sufficient funds
            IF (SELECT Balance FROM dbo.Accounts WHERE AccountID = @FromAccount) < @Amount
                THROW 50003, 'Insufficient funds in source account.', 1;

            -- Debit source
            UPDATE dbo.Accounts
            SET Balance = Balance - @Amount
            WHERE AccountID = @FromAccount;

            -- Credit destination
            UPDATE dbo.Accounts
            SET Balance = Balance + @Amount
            WHERE AccountID = @ToAccount;

            -- Log the transaction
            SET @TransactionID = NEWID();
            INSERT INTO dbo.TransactionLog (TransactionID, FromAccount, ToAccount, Amount, TransactionTime)
            VALUES (@TransactionID, @FromAccount, @ToAccount, @Amount, SYSUTCDATETIME());

        COMMIT TRANSACTION;

    END TRY
    BEGIN CATCH
        -- Rollback if we're in a transaction
        IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;

        -- Log the error to an error table
        INSERT INTO dbo.ErrorLog (ErrorNumber, ErrorSeverity, ErrorState, ErrorProcedure, ErrorLine, ErrorMessage, ErrorTime)
        SELECT ERROR_NUMBER(), ERROR_SEVERITY(), ERROR_STATE(),
               ERROR_PROCEDURE(), ERROR_LINE(), ERROR_MESSAGE(), SYSUTCDATETIME();

        -- Re-raise the error to the caller
        THROW;

    END CATCH;
END;
GO
```

### Error Handling Functions — Use These in CATCH
| Function | Returns |
|---|---|
| `ERROR_NUMBER()` | Error number (e.g., 547 = FK violation) |
| `ERROR_SEVERITY()` | 1–25 severity level |
| `ERROR_STATE()` | State of the error |
| `ERROR_PROCEDURE()` | SP name where error occurred |
| `ERROR_LINE()` | Line number |
| `ERROR_MESSAGE()` | Full error message text |

### Dynamic SQL — Safe vs Unsafe Pattern
```sql
-- ── UNSAFE — SQL INJECTION RISK ──────────────────────────
-- Never do this if @TableName comes from user input
CREATE PROCEDURE dbo.usp_GetData_UNSAFE @TableName NVARCHAR(128) AS
BEGIN
    EXEC('SELECT * FROM ' + @TableName);  -- Injection: @TableName = '; DROP TABLE Orders--'
END;

-- ── SAFE — Using sp_executesql with parameters ────────────
CREATE PROCEDURE dbo.usp_GetOrders_SAFE
    @CustomerID INT, @StartDate DATE
AS
BEGIN
    SET NOCOUNT ON;
    DECLARE @sql NVARCHAR(MAX);

    SET @sql = N'SELECT OrderID, OrderDate, Amount
                 FROM dbo.Orders
                 WHERE CustomerID = @cid AND OrderDate >= @sd';

    EXEC sp_executesql @sql,
        N'@cid INT, @sd DATE',  -- Parameter definition string
        @cid = @CustomerID, @sd = @StartDate;
END;

-- ── SAFE — Dynamic table name (use QUOTENAME) ─────────────
-- QUOTENAME safely wraps identifiers: prevents injection via table name
DECLARE @sql NVARCHAR(MAX);
DECLARE @TableName NVARCHAR(128) = N'dbo.Orders';
SET @sql = N'SELECT COUNT(*) FROM ' + QUOTENAME(@TableName);
EXEC sp_executesql @sql;
```

### Parameter Sniffing — Deep Dive
```sql
-- ── Symptom diagnosis ─────────────────────────────────────
-- Is the SP using a sniffed plan?
SELECT qs.plan_handle, qs.creation_time, qs.execution_count,
       qs.total_elapsed_time / qs.execution_count AS avg_elapsed_us,
       qp.query_plan
FROM sys.dm_exec_procedure_stats qs
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
WHERE OBJECT_NAME(qs.object_id) = 'usp_GetOrders';

-- ── Fix Option 1: OPTIMIZE FOR UNKNOWN ────────────────────
-- Uses average column statistics — not the sniffed value
CREATE OR ALTER PROCEDURE dbo.usp_GetOrders @CustID INT AS
BEGIN
    SELECT * FROM Orders WHERE CustomerID = @CustID
    OPTION (OPTIMIZE FOR (@CustID UNKNOWN));
END;

-- ── Fix Option 2: OPTIMIZE FOR specific value ─────────────
-- Good when you know which value produces the universal plan
    OPTION (OPTIMIZE FOR (@CustID = 1));

-- ── Fix Option 3: Local variable trick ───────────────────
-- Assigns parameter to local variable — breaks sniffing
CREATE OR ALTER PROCEDURE dbo.usp_GetOrders @CustID INT AS
BEGIN
    DECLARE @LocalCustID INT = @CustID;
    SELECT * FROM Orders WHERE CustomerID = @LocalCustID;
END;

-- ── Fix Option 4: WITH RECOMPILE (every call) ─────────────
CREATE OR ALTER PROCEDURE dbo.usp_GetOrders @CustID INT WITH RECOMPILE AS
BEGIN
    SELECT * FROM Orders WHERE CustomerID = @CustID;
END;
-- Cost: Higher CPU (recompile per call). Worth it only for highly variable queries.

-- ── Fix Option 5: Query Store plan forcing ────────────────
-- Best fix — no app change, no SP change
EXEC sys.sp_query_store_force_plan @query_id = 1047, @plan_id = 2891;
```

### Temp Tables vs Table Variables — Full Comparison
```sql
-- ── Temp Table (#) ────────────────────────────────────────
CREATE TABLE #OrderSummary (
    CustomerID INT,
    TotalAmount DECIMAL(18,2),
    OrderCount  INT
);

-- Can add indexes explicitly
CREATE INDEX IX_Temp_CustID ON #OrderSummary(CustomerID);

-- Has real statistics → optimizer knows actual row counts
INSERT INTO #OrderSummary
SELECT CustomerID, SUM(Amount), COUNT(*)
FROM Orders WHERE OrderDate >= '2026-01-01'
GROUP BY CustomerID;

-- ── Table Variable (@) ────────────────────────────────────
DECLARE @OrderSummary TABLE (
    CustomerID INT PRIMARY KEY,  -- Only inline constraint indexing
    TotalAmount DECIMAL(18,2),
    OrderCount  INT
);
-- WARNING: Optimizer ALWAYS estimates 1 row regardless of actual count
-- Use ONLY for small sets < 100-200 rows
```

| Feature | `#TempTable` | `@TableVariable` |
|---|---|---|
| Real statistics | ✅ Yes (good plans for large data) | ❌ Always estimates 1 row |
| Explicit indexes | ✅ Yes | ❌ Only inline (PK/UNIQUE) |
| Participates in transaction | ✅ Yes | ❌ No (independent) |
| Visibility | Current session + child sessions | Current batch only |
| Recompile trigger | ✅ Yes (when rows change significantly) | ❌ No |
| **Best for** | Large datasets (>100 rows) | Small lookup sets |

### SP Performance Monitoring
```sql
-- Worst SPs by average duration
SELECT TOP 20
    OBJECT_SCHEMA_NAME(ps.object_id) + '.' + OBJECT_NAME(ps.object_id) AS SP_Name,
    ps.execution_count,
    ps.total_elapsed_time / ps.execution_count / 1000    AS avg_duration_ms,
    ps.total_worker_time  / ps.execution_count / 1000    AS avg_cpu_ms,
    ps.total_logical_reads/ ps.execution_count           AS avg_logical_reads,
    ps.total_physical_reads/ps.execution_count           AS avg_physical_reads,
    ps.last_execution_time,
    ps.cached_time AS plan_cached_since
FROM sys.dm_exec_procedure_stats ps
WHERE OBJECT_NAME(ps.object_id) IS NOT NULL
ORDER BY avg_duration_ms DESC;

-- Get current execution plan for an SP
SELECT qp.query_plan
FROM sys.dm_exec_procedure_stats ps
CROSS APPLY sys.dm_exec_query_plan(ps.plan_handle) qp
WHERE OBJECT_NAME(ps.object_id) = 'usp_GetOrders';
```

### DBA Automation SPs — Production Patterns
```sql
-- SP: AG Health Check (used in monitoring job)
CREATE OR ALTER PROCEDURE dbo.usp_CheckAGHealth
AS
BEGIN
    SET NOCOUNT ON;

    -- Return unhealthy replicas
    SELECT
        ag.name                      AS AG_Name,
        r.replica_server_name,
        ars.role_desc,
        ars.synchronization_state_desc,
        ars.operational_state_desc,
        ars.connected_state_desc,
        drs.log_send_queue_size / 1024  AS SendQueueMB,
        drs.redo_queue_size / 1024      AS RedoQueueMB,
        drs.last_commit_time
    FROM sys.availability_groups ag
    JOIN sys.availability_replicas r      ON ag.group_id  = r.group_id
    JOIN sys.dm_hadr_availability_replica_states ars ON r.replica_id = ars.replica_id
    JOIN sys.dm_hadr_database_replica_states drs     ON r.replica_id = drs.replica_id
    WHERE ars.synchronization_state_desc <> 'SYNCHRONIZED'
       OR drs.log_send_queue_size > 104857600   -- 100MB send queue
       OR drs.redo_queue_size    > 524288000    -- 500MB redo queue
       OR ars.connected_state_desc = 'DISCONNECTED';
END;

-- SP: Capture wait stats snapshot (for trending)
CREATE OR ALTER PROCEDURE dbo.usp_SnapshotWaitStats
AS
BEGIN
    SET NOCOUNT ON;

    IF NOT EXISTS (SELECT 1 FROM sys.tables WHERE name = 'WaitStatsHistory')
    BEGIN
        CREATE TABLE dbo.WaitStatsHistory (
            SnapshotID      INT IDENTITY(1,1) PRIMARY KEY,
            SnapshotTime    DATETIME2 DEFAULT SYSUTCDATETIME(),
            WaitType        NVARCHAR(60),
            WaitTimeMs      BIGINT,
            WaitTaskCount   BIGINT
        );
    END;

    INSERT INTO dbo.WaitStatsHistory (WaitType, WaitTimeMs, WaitTaskCount)
    SELECT wait_type, wait_time_ms, waiting_tasks_count
    FROM sys.dm_os_wait_stats
    WHERE wait_type NOT IN ('SLEEP_TASK','WAITFOR','LAZYWRITER_SLEEP');
END;
```

### Interview Q&A — Stored Procedures

**Q: Why are stored procedures important from a DBA perspective?**
> Five reasons: 1) Plan reuse — parameterised SPs compile once, reuse plan, saving CPU. 2) Security — grant EXECUTE only, not SELECT/INSERT access to underlying tables. 3) DBA automation — every monitoring job, maintenance task is an SP. 4) Performance control — DBA can add query hints without application redeployment. 5) Auditing — centralise data access, know exactly which SP touched which data.

**Q: SP running 50ms yesterday, now 8 seconds. Same data, same parameters. What do you do?**
> 1. `dm_exec_procedure_stats` → confirm timing jump, get plan_handle. 2. Query Store → did plan change? When? What triggered it (stats update, index change, memory pressure). 3. If plan changed → `sp_query_store_force_plan` for immediate relief without any deployment. 4. Log root cause (usually: stats update changed cardinality estimate → optimizer chose different index → key lookup). 5. Permanent fix: covering index or rewrite. 6. Monitor.

**Q: What is XACT_ABORT ON and why should you always use it?**
> Without XACT_ABORT ON: if a runtime error occurs inside a transaction, only the failing statement rolls back. The transaction remains open and locks are held — a partially committed transaction waits for explicit COMMIT or ROLLBACK. With XACT_ABORT ON: any runtime error immediately rolls back the entire transaction AND terminates the batch. In banking/financial SPs this is non-negotiable — you must never have a partial state.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 5 — BACKUP & RESTORE STRATEGY
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Recovery Models
| Model | Log Backup | Point-in-Time | Log Auto-Truncate |
|---|---|---|---|
| **Full** | Required | ✅ Yes | Only after log backup |
| **Bulk-Logged** | Required | Limited (not during bulk ops) | Only after log backup |
| **Simple** | No | ❌ No | At every checkpoint |

> **Important:** Switching from FULL to SIMPLE recovery model **breaks the log backup chain** — you lose point-in-time restore capability until you take a new full backup.

### Backup Types
| Type | Contains | Breaks LSN Chain? | Use Case |
|---|---|---|---|
| **Full** | Entire database | No | Weekly base |
| **Differential** | Changes since last Full | No | Nightly |
| **Transaction Log** | Log since last log backup | No | Every 15–30 min |
| **Copy-Only Full** | Like Full but doesn't set differential base | **No** | Ad-hoc; before migration |
| **File/Filegroup** | Specific files | No | VLDB partial restore |

### Point-in-Time Restore — The Sequence
```sql
-- Step 1: Restore Full (leave in restoring state)
RESTORE DATABASE [MyDB]
FROM DISK = 'E:\Backups\MyDB_Full_20260422.bak'
WITH NORECOVERY,            -- Keep restoring = more backups can be applied
     STATS = 10;            -- Progress every 10%

-- Step 2: Restore Differential (if available, skip if not)
RESTORE DATABASE [MyDB]
FROM DISK = 'E:\Backups\MyDB_Diff_20260422.bak'
WITH NORECOVERY;

-- Step 3: Restore Log backups in sequence
RESTORE LOG [MyDB] FROM DISK = 'E:\Backups\MyDB_Log_20260422_0000.bak'
WITH NORECOVERY;
RESTORE LOG [MyDB] FROM DISK = 'E:\Backups\MyDB_Log_20260422_0015.bak'
WITH NORECOVERY;
-- ... continue until the log containing your target time...

-- Step 4: FINAL log restore — use RECOVERY to bring database online
RESTORE LOG [MyDB]
FROM DISK = 'E:\Backups\MyDB_Log_20260422_0200.bak'
WITH RECOVERY,              -- Rolls back uncommitted transactions, brings DB online
     STOPAT = '2026-04-22 01:45:00';  -- Stop exactly here (point-in-time)
```

### Restore Options Explained
| Option | Meaning |
|---|---|
| `WITH NORECOVERY` | DB stays in restoring; more backups can be applied |
| `WITH RECOVERY` | Final step — rolls back uncommitted txns, brings DB online |
| `WITH STANDBY = 'C:\Undo.bak'` | Read-only access + more logs can still be applied |
| `WITH REPLACE` | Overwrite existing DB with same name |
| `WITH MOVE '...' TO '...'` | Restore files to different location |
| `RESTORE VERIFYONLY` | Validates backup header and pages — doesn't restore |

### Why Log File Grows (and how to fix each)
```sql
SELECT name, log_reuse_wait_desc FROM sys.databases WHERE name = 'MyDB';
```
| `log_reuse_wait_desc` | Cause | Fix |
|---|---|---|
| `ACTIVE_TRANSACTION` | Long-running open transaction | `DBCC OPENTRAN` → commit/rollback |
| `LOG_BACKUP` | Log backup hasn't run | `BACKUP LOG [MyDB] TO DISK='...'` immediately |
| `AVAILABILITY_REPLICA` | Secondary redo queue too far behind | Check redo queue; fix secondary disk |
| `REPLICATION` | Distribution agent behind | Fix distribution agent; check `MSrepl_errors` |
| `DATABASE_MIRRORING` | Mirror catching up | Check mirror status |
| `CHECKPOINT` | Simple recovery model checkpoint not run | `CHECKPOINT` command or wait |

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 6 — SECURITY (TDE, Always Encrypted, DDM, RCSI)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Security Layers Comparison
| Feature | Layer | SQL Sees Plaintext? | Compliance |
|---|---|---|---|
| **TDE** | At rest (files) | ✅ Yes | Disk/backup theft |
| **Always Encrypted** | Client-side | ❌ No | PCI/PII (credit cards, SSN) |
| **Dynamic Data Masking** | Display (output) | ✅ Yes | Dev/test data obfuscation |
| **Row-Level Security** | Query filter | N/A | Multi-tenant row filtering |

### RCSI vs Snapshot Isolation
| Feature | RCSI | Snapshot Isolation |
|---|---|---|
| Scope | Database-level | Session-level |
| App change needed? | ❌ No (READ COMMITTED still works) | ✅ Yes (`SET TRANSACTION ISOLATION LEVEL SNAPSHOT`) |
| TempDB versioning | ✅ Yes | ✅ Yes |
| Readers block writers? | ❌ No | ❌ No |
| Best for | OLTP — zero app changes | Reporting — explicit read consistency |

```sql
-- Enable RCSI (brief schema lock required — do in maintenance window)
ALTER DATABASE [MyDB] SET READ_COMMITTED_SNAPSHOT ON;

-- Enable Snapshot Isolation (additional option)
ALTER DATABASE [MyDB] SET ALLOW_SNAPSHOT_ISOLATION ON;
```

---

# ☀️ AFTERNOON BLOCK 1 — LINUX + SHELL/PYTHON + ANSIBLE

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 7 — LINUX FOR DBAs (NEW JD REQUIREMENT)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Why Linux Matters for This Role
- SQL Server 2017+ runs natively on Linux (Ubuntu, RHEL, SUSE)
- PostgreSQL, MySQL, Oracle — all primary Linux platforms
- Ansible, Python monitoring agents, Promtail, Telegraf — all Linux-deployed
- Log files, cron jobs, systemd services — Linux-native
- Cloud infrastructure (Azure VMs, AKS) is predominantly Linux

### SQL Server on Linux — Key Differences from Windows
| Feature | Windows SQL Server | Linux SQL Server |
|---|---|---|
| Config file | `SQL Server Configuration Manager` / Registry | `/var/opt/mssql/mssql.conf` |
| Error log path | `ERRORLOG` in Instance data dir | `/var/opt/mssql/log/errorlog` |
| Service control | `services.msc` or `net start/stop` | `systemctl start/stop mssql-server` |
| Service logs | Windows Event Viewer | `journalctl -u mssql-server` |
| Agent log | SSMS → SQL Agent → Error Log | `/var/opt/mssql/log/sqlagent.out` |
| Startup parameters | SQL Server Configuration Manager | `/var/opt/mssql/mssql.conf` or startup flags |
| Instant File Init | Windows security policy | Enabled by default on Linux if `mssql.conf` allows |

### File Paths Reference Card
```
SQL Server on Linux:
  Data/Log files:     /var/opt/mssql/data/
  Error log:          /var/opt/mssql/log/errorlog
  SQL Agent log:      /var/opt/mssql/log/sqlagent.out
  Audit files:        /var/opt/mssql/log/
  Config:             /var/opt/mssql/mssql.conf
  Dump files:         /var/opt/mssql/log/*.mdmp

PostgreSQL:
  Data directory:     /var/lib/postgresql/14/main/   (version-dependent)
  Config:             /etc/postgresql/14/main/postgresql.conf
  HBA config:         /etc/postgresql/14/main/pg_hba.conf
  Logs:               /var/log/postgresql/
  WAL files:          /var/lib/postgresql/14/main/pg_wal/

MySQL:
  Data directory:     /var/lib/mysql/
  Config:             /etc/mysql/mysql.conf.d/mysqld.cnf  (Ubuntu)
               Or:    /etc/my.cnf  (RHEL/CentOS)
  Error log:          /var/log/mysql/error.log
  Slow query log:     /var/log/mysql/slow.log
  Binary logs:        /var/lib/mysql/mysql-bin.*
```

### Service Management
```bash
# SQL Server
systemctl status  mssql-server     # Check current status
systemctl start   mssql-server     # Start
systemctl stop    mssql-server     # Stop
systemctl restart mssql-server     # Restart (brief downtime)
systemctl reload  mssql-server     # Reload config without restart (if supported)
systemctl enable  mssql-server     # Auto-start on boot
systemctl disable mssql-server     # Disable auto-start

# Check live service logs (last 100 lines)
journalctl -u mssql-server -n 100

# Follow live logs (like tail -f for systemd)
journalctl -u mssql-server -f

# Logs from last 30 minutes
journalctl -u mssql-server --since "30 min ago"

# PostgreSQL
systemctl status postgresql
systemctl restart postgresql@14-main  # For specific cluster version

# MySQL
systemctl status mysql
systemctl restart mysql
```

### Log Analysis Commands
```bash
# Follow SQL Server error log in real-time
tail -f /var/opt/mssql/log/errorlog

# Search for errors in SQL error log
grep -i "error\|failed\|corrupt\|assertion\|OOM" /var/opt/mssql/log/errorlog

# Find recent errors (last 100 lines)
tail -100 /var/opt/mssql/log/errorlog | grep -i "error"

# Search compressed archived logs
zcat /var/opt/mssql/log/errorlog.1.gz | grep -i "deadlock"

# Count occurrences of each error type
grep -i "error" /var/opt/mssql/log/errorlog | \
    sed 's/^.*Error: /Error: /' | sort | uniq -c | sort -rn | head -20

# Find all files larger than 10GB (to identify bloat)
find /var/opt/mssql -name "*.ldf" -o -name "*.mdf" | xargs ls -lh | sort -k5 -rh

# PostgreSQL — find slow queries in log
grep "duration:" /var/log/postgresql/postgresql.log | \
    awk '{print $NF, $0}' | sort -rn | head -20
```

### Disk & I/O Monitoring — Critical for DBA
```bash
# === DISK SPACE ===
df -h                              # All filesystems with human-readable sizes
df -i                              # Inode usage (can be "full" even with free space!)
du -sh /var/opt/mssql/data/       # Size of SQL data directory
du -sh /*  2>/dev/null | sort -rh | head -10  # Top disk consumers

# === I/O STATISTICS (Most Important for DBA) ===
iostat -xz 2 5
# Key fields:
#   %util     → 100% = disk saturated
#   await     → ms per I/O request (r_await=reads, w_await=writes)
#               Normal: <5ms NVMe, <10ms SSD, <20ms HDD
#   r/s, w/s  → Read/write operations per second
#   rkB/s, wkB/s → Read/write throughput in KB/s

# === WHO IS DOING THE I/O ===
iotop -o 2               # -o = only show processes with I/O, update every 2s
iotop -P                 # Show by process instead of thread

# === MEMORY ===
free -h                  # RAM and swap usage
vmstat -s | grep -E "total memory|free memory|used swap"
cat /proc/meminfo | grep -E "MemTotal|MemFree|Cached|SwapUsed|Dirty"

# === CPU ===
top -u mssql             # SQL Server process CPU
mpstat -P ALL 1 3        # CPU per core (3 samples, 1 second apart)
sar -u 1 5               # CPU utilization (5 samples)

# === NETWORK ===
ss -tlnp | grep 1433     # Is SQL Server port open?
ss -tlnp | grep 5432     # Is PostgreSQL port open?
netstat -an | grep ESTABLISHED | wc -l  # Connection count
```

### Cron Jobs for DBA Automation
```bash
# Edit your crontab
crontab -e

# Cron syntax: minute hour day-of-month month day-of-week command
# Examples:
*/15 * * * * /opt/dba/check_log_backup.sh >> /var/log/dba/backup.log 2>&1
0 2 * * * /opt/dba/disk_report.sh | mail -s "Disk Report" dba@company.com
0 1 * * 0 /opt/dba/index_maintenance.sh >> /var/log/dba/index_maint.log 2>&1

# List all cron jobs
crontab -l

# Check if cron daemon is running
systemctl status cron      # Debian/Ubuntu
systemctl status crond     # RHEL/CentOS

# View recent cron executions
grep CRON /var/log/syslog | grep "dba" | tail -20
```

### File Permissions — Common DBA Issues
```bash
# Fix SQL Server file ownership (after copying files from Windows)
chown -R mssql:mssql /var/opt/mssql/data/

# Set correct permissions on data directory
chmod 700 /var/opt/mssql/data/

# Check what user SQL Server runs as
ps aux | grep sqlservr | awk '{print $1}'

# Check PostgreSQL data directory permissions (must be 700, owned by postgres)
ls -la /var/lib/postgresql/
stat /var/lib/postgresql/14/main/

# Fix PostgreSQL permissions
chown -R postgres:postgres /var/lib/postgresql/14/main/
chmod 700 /var/lib/postgresql/14/main/
```

### Interview Q&A — Linux

**Q: SQL Server is running on Linux and won't start after a reboot. How do you troubleshoot?**
> 1. `systemctl status mssql-server` → check if failed and why. 2. `journalctl -u mssql-server -n 200` → detailed service logs. 3. `tail -100 /var/opt/mssql/log/errorlog` → SQL error log if it got that far. 4. Check free disk space (`df -h`) — SQL won't start if drive full. 5. Check file permissions (`ls -la /var/opt/mssql/data/`) — must be owned by mssql. 6. Check mssql.conf for invalid config after update. 7. Check system memory (`free -h`) — OOM killer may have killed mssql.

**Q: High disk I/O on PostgreSQL server. How do you diagnose?**
> `iostat -xz 2 5` → identify which device is saturated (high %util, high await). `iotop -o` → which process is consuming I/O. Inside PostgreSQL: `pg_stat_activity` for long-running queries, `pg_stat_user_tables` for autovacuum activity (dead tuples causing aggressive vacuum). Cross-reference with `pg_stat_bgwriter` for background writer activity. Common causes: autovacuum anti-wraparound, CHECKPOINT flush, large sequential scan.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 8 — SHELL & PYTHON SCRIPTING (NEW JD REQUIREMENT)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Bash Scripting Best Practices for DB Automation
```bash
#!/bin/bash
# ═══ Best Practice Header for Every Production Script ═══

set -euo pipefail
# -e  = Exit immediately on any error
# -u  = Treat unset variables as errors
# -o pipefail = Fail if any command in a pipe fails

# ═══ Configuration (from environment — never hardcode!) ═══
SQL_SERVER="${SQL_SERVER:-sql-server-01}"  # Default if not set
SQL_USER="${SQL_USER:?ERROR: SQL_USER must be set}"  # Fail if not set
SQL_PASS="${SQL_PASS:?ERROR: SQL_PASS must be set}"
LOG_DIR="/var/log/dba"
ALERT_EMAIL="dba@company.com"

# ═══ Utility functions ═══
timestamp() { date '+%Y-%m-%d %H:%M:%S'; }
log_info()  { echo "[$(timestamp)] INFO  $1" | tee -a "${LOG_DIR}/health.log"; }
log_warn()  { echo "[$(timestamp)] WARN  $1" | tee -a "${LOG_DIR}/health.log" >&2; }
log_error() { echo "[$(timestamp)] ERROR $1" | tee -a "${LOG_DIR}/health.log" >&2; }

send_alert() {
    local subject="$1" message="$2"
    echo "$message" | mail -s "$subject" "$ALERT_EMAIL"
    log_warn "Alert sent: $subject"
}

run_sql() {
    # Runs SQL and returns trimmed output
    local query="$1"
    sqlcmd -S "$SQL_SERVER" -U "$SQL_USER" -P "$SQL_PASS" \
           -Q "$query" -h -1 -W 2>/dev/null | tr -d '[:space:]'
}
```

### Complete Health Check Script
```bash
#!/bin/bash
set -euo pipefail

# ═══ AG Health Check ═══
check_ag_health() {
    log_info "Checking AG health on $SQL_SERVER..."

    local result
    result=$(run_sql "
        SET NOCOUNT ON;
        SELECT COUNT(*)
        FROM sys.dm_hadr_availability_replica_states
        WHERE synchronization_state_desc <> 'SYNCHRONIZED'
           OR connected_state_desc = 'DISCONNECTED';")

    if [[ "${result:-0}" -gt 0 ]]; then
        local detail
        detail=$(sqlcmd -S "$SQL_SERVER" -U "$SQL_USER" -P "$SQL_PASS" \
                 -Q "SELECT replica_server_name, synchronization_state_desc, connected_state_desc
                     FROM sys.dm_hadr_availability_replica_states;" -W)
        log_error "AG issue on $SQL_SERVER: $result replica(s) not healthy"
        send_alert "[P2 ALERT] AG Health Issue on $SQL_SERVER" "$detail"
    else
        log_info "AG health OK on $SQL_SERVER"
    fi
}

# ═══ Backup Freshness Check ═══
check_backup_freshness() {
    log_info "Checking backup freshness..."

    local missed_count
    missed_count=$(run_sql "
        SET NOCOUNT ON;
        SELECT COUNT(*)
        FROM sys.databases d
        WHERE d.recovery_model_desc = 'FULL'
          AND d.state_desc = 'ONLINE'
          AND d.name NOT IN ('model','tempdb','msdb')
          AND NOT EXISTS (
              SELECT 1 FROM msdb.dbo.backupset b
              WHERE b.database_name = d.name
                AND b.type = 'L'
                AND b.backup_finish_date > DATEADD(MINUTE, -30, GETDATE())
          );")

    if [[ "${missed_count:-0}" -gt 0 ]]; then
        log_error "$missed_count databases missed log backup in last 30 minutes!"
        send_alert "[P2 ALERT] Missed Log Backups on $SQL_SERVER" \
                   "$missed_count DBs missed log backup SLA (30 min) on $SQL_SERVER"
    else
        log_info "All databases within backup SLA"
    fi
}

# ═══ Disk Space Check ═══
check_disk_space() {
    log_info "Checking disk space..."

    # SQL Server data disk
    local data_pct
    data_pct=$(df -h /var/opt/mssql/data | awk 'NR==2 {gsub(/%/,""); print $5}')

    if [[ "$data_pct" -gt 85 ]]; then
        log_error "Data disk at ${data_pct}% on $SQL_SERVER"
        send_alert "[P2 ALERT] Disk Space Critical" \
                   "Data disk at ${data_pct}% on $SQL_SERVER — action required"
    elif [[ "$data_pct" -gt 75 ]]; then
        log_warn "Data disk at ${data_pct}% on $SQL_SERVER — approaching threshold"
    else
        log_info "Data disk at ${data_pct}% — OK"
    fi
}

# ═══ Page Life Expectancy Check ═══
check_ple() {
    local ple
    ple=$(run_sql "
        SET NOCOUNT ON;
        SELECT cntr_value FROM sys.dm_os_performance_counters
        WHERE counter_name = 'Page life expectancy'
          AND object_name LIKE '%Buffer Manager%';")

    log_info "PLE on $SQL_SERVER: ${ple} seconds"
    if [[ "${ple:-9999}" -lt 300 ]]; then
        send_alert "[WARN] Low PLE on $SQL_SERVER" "PLE = ${ple}s (threshold: 300s)"
    fi
}

# ═══ Main execution ═══
mkdir -p "$LOG_DIR"
log_info "=== Health check starting for $SQL_SERVER ==="
check_ag_health
check_backup_freshness
check_disk_space
check_ple
log_info "=== Health check complete ==="
```

### Python Fleet Monitoring — Full Implementation
```python
"""
db_fleet_monitor.py
Multi-threaded SQL Server fleet health monitor
Pushes metrics to Splunk HEC
"""
import pyodbc
import psycopg2
import psycopg2.extras
import requests
import pandas as pd
import json
import os
import logging
import concurrent.futures
from datetime import datetime
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
import smtplib

# ─── Logging setup ───────────────────────────────────────────────────
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s [%(levelname)s] %(message)s',
    handlers=[
        logging.FileHandler('/var/log/dba/fleet_monitor.log'),
        logging.StreamHandler()
    ]
)
log = logging.getLogger(__name__)

# ─── Configuration (from environment — never hardcode) ────────────────
SQL_SERVERS = os.environ.get('SQL_SERVERS', 'sql01,sql02,sql03').split(',')
PG_SERVERS  = os.environ.get('PG_SERVERS', 'pg01,pg02').split(',')
SQL_USER    = os.environ['SQL_MON_USER']
SQL_PASS    = os.environ['SQL_MON_PASS']
PG_USER     = os.environ['PG_MON_USER']
PG_PASS     = os.environ['PG_MON_PASS']
SPLUNK_URL  = os.environ['SPLUNK_HEC_URL']   # https://splunk:8088/services/collector
SPLUNK_TOKEN= os.environ['SPLUNK_HEC_TOKEN']
SMTP_HOST   = os.environ.get('SMTP_HOST', 'smtp.company.com')
ALERT_EMAIL = os.environ.get('ALERT_EMAIL', 'dba@company.com')

# ─── Connection helpers ───────────────────────────────────────────────
def get_sql_conn(server: str) -> pyodbc.Connection:
    """Create SQL Server connection with timeout."""
    conn_str = (
        f"DRIVER={{ODBC Driver 17 for SQL Server}};"
        f"SERVER={server};"
        f"DATABASE=master;"
        f"UID={SQL_USER};PWD={SQL_PASS};"
        f"Connection Timeout=10;"
    )
    return pyodbc.connect(conn_str, timeout=10)

def get_pg_conn(host: str) -> psycopg2.extensions.connection:
    """Create PostgreSQL connection."""
    return psycopg2.connect(
        host=host, dbname='postgres',
        user=PG_USER, password=PG_PASS,
        connect_timeout=10
    )

# ─── Splunk HEC sender ────────────────────────────────────────────────
def send_to_splunk(events: list, sourcetype: str):
    """Send list of events to Splunk HEC."""
    if not events:
        return
    payload = '\n'.join(
        json.dumps({"sourcetype": sourcetype, "index": "sql_health",
                    "time": datetime.utcnow().timestamp(), "event": e})
        for e in events
    )
    try:
        resp = requests.post(
            SPLUNK_URL,
            headers={"Authorization": f"Splunk {SPLUNK_TOKEN}",
                     "Content-Type": "application/json"},
            data=payload, verify=False, timeout=10
        )
        resp.raise_for_status()
        log.info(f"Sent {len(events)} events to Splunk ({sourcetype})")
    except Exception as e:
        log.error(f"Splunk HEC error: {e}")

# ─── SQL Server health checks ─────────────────────────────────────────
def check_sql_server(server: str) -> dict:
    """Run all health checks on one SQL Server. Returns summary dict."""
    result = {"server": server, "timestamp": datetime.utcnow().isoformat(),
              "status": "OK", "alerts": []}
    try:
        conn = get_sql_conn(server)

        # AG Health
        ag_df = pd.read_sql("""
            SELECT replica_server_name, role_desc,
                   synchronization_state_desc, connected_state_desc,
                   log_send_queue_size/1024 AS send_queue_mb,
                   redo_queue_size/1024     AS redo_queue_mb
            FROM sys.dm_hadr_availability_replica_states r
            JOIN sys.dm_hadr_database_replica_states d ON r.replica_id = d.replica_id
        """, conn)

        for _, row in ag_df.iterrows():
            event = {**result, **row.to_dict(), "check": "ag_health"}
            send_to_splunk([event], "dba:sql:ag_health")
            if row['synchronization_state_desc'] != 'SYNCHRONIZED':
                result['alerts'].append(f"AG not synchronized: {row['replica_server_name']}")
            if row['redo_queue_mb'] and row['redo_queue_mb'] > 100:
                result['alerts'].append(f"High redo queue: {row['redo_queue_mb']:.0f}MB")

        # Top Wait Stats
        waits_df = pd.read_sql("""
            SELECT TOP 10 wait_type, wait_time_ms, waiting_tasks_count
            FROM sys.dm_os_wait_stats
            WHERE wait_type NOT IN ('SLEEP_TASK','WAITFOR','LAZYWRITER_SLEEP')
            ORDER BY wait_time_ms DESC
        """, conn)
        send_to_splunk(
            [{"server": server, **r.to_dict()} for _, r in waits_df.iterrows()],
            "dba:sql:wait_stats"
        )

        # PLE
        ple_df = pd.read_sql("""
            SELECT cntr_value AS PLE
            FROM sys.dm_os_performance_counters
            WHERE counter_name = 'Page life expectancy'
              AND object_name LIKE '%Buffer Manager%'
        """, conn)
        if not ple_df.empty:
            ple = ple_df['PLE'].iloc[0]
            send_to_splunk([{"server": server, "PLE": ple}], "dba:sql:ple")
            if ple < 300:
                result['alerts'].append(f"Low PLE: {ple}s")

        conn.close()
        if result['alerts']:
            result['status'] = 'ALERT'

    except Exception as e:
        result['status'] = 'ERROR'
        result['error'] = str(e)
        log.error(f"Error checking {server}: {e}")

    return result

# ─── Main: parallel fleet check ──────────────────────────────────────
def run_fleet_check():
    log.info(f"Starting fleet health check for {len(SQL_SERVERS)} servers")
    start = datetime.utcnow()

    # Run checks in parallel (10 threads max)
    with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
        futures = {executor.submit(check_sql_server, s): s for s in SQL_SERVERS}
        results = []
        for future in concurrent.futures.as_completed(futures):
            results.append(future.result())

    # Summary
    alerts = [r for r in results if r['status'] != 'OK']
    elapsed = (datetime.utcnow() - start).seconds
    log.info(f"Fleet check complete: {len(SQL_SERVERS)} servers, "
             f"{len(alerts)} alerts, {elapsed}s elapsed")

    # Send summary to Splunk
    send_to_splunk([{
        "type": "fleet_summary",
        "server_count": len(SQL_SERVERS),
        "alert_count": len(alerts),
        "elapsed_seconds": elapsed
    }], "dba:sql:fleet_summary")

    return results

if __name__ == "__main__":
    results = run_fleet_check()
```

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 9 — ANSIBLE FOR DB PLATFORM AUTOMATION (NEW JD REQUIREMENT)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Core Concepts — Understand the Architecture
```
Control Node (your laptop/CI server)
    ├── Inventory file (hosts + groups)
    ├── Playbooks (YAML — what to do)
    ├── Roles (reusable task bundles)
    └── Vault (encrypted secrets)
          ↓ SSH (Linux) or WinRM (Windows) — NO AGENTS
    Target Nodes (DB servers)
```

### Inventory — How Ansible Knows Its Targets
```ini
# inventory/production.ini

[sql_servers]
sql-server-01.company.com
sql-server-02.company.com
sql-server-03.company.com

[pg_servers]
pg-server-01.company.com  ansible_user=postgres
pg-server-02.company.com  ansible_user=postgres

[mysql_servers]
mysql-01.company.com

[db_fleet:children]   # Group of groups
sql_servers
pg_servers
mysql_servers

[all:vars]
ansible_ssh_private_key_file=/home/dba/.ssh/id_rsa
ansible_python_interpreter=/usr/bin/python3
```

### Playbook Anatomy — Know Every Section
```yaml
---
# playbooks/pg_health_check.yml
- name: "PostgreSQL Fleet Health Check"          # Play name (descriptive)
  hosts: pg_servers                              # Inventory group(s)
  gather_facts: yes                              # Auto-collect OS info (IP, OS, memory)
  become: yes                                    # Use sudo
  become_user: postgres                          # Sudo to postgres user

  vars:                                          # Play-level variables
    dead_tuple_threshold: 1000000
    replication_lag_threshold_mb: 100

  vars_files:                                    # Load encrypted secrets
    - vars/vault_secrets.yml                     # ansible-vault encrypted

  tasks:
    # ─── Task 1: Check service is running ─────────────────
    - name: "Verify PostgreSQL service is active"
      ansible.builtin.systemd:
        name: postgresql
      register: pg_service_status              # Store result in variable

    - name: "Fail if PostgreSQL is not active"
      ansible.builtin.fail:
        msg: "ALERT: PostgreSQL is DOWN on {{ inventory_hostname }}!"
      when: pg_service_status.status.ActiveState != 'active'

    # ─── Task 2: Check replication lag ────────────────────
    - name: "Get replication lag bytes"
      ansible.builtin.shell: |
        psql -At -c "
          SELECT COALESCE(MAX(sent_lsn - replay_lsn), 0)::bigint / 1048576
          FROM pg_stat_replication;"
      register: replication_lag_mb
      changed_when: false                      # Read-only — don't mark as "changed"

    - name: "Alert on high replication lag"
      ansible.builtin.debug:
        msg: "WARNING: Replication lag {{ replication_lag_mb.stdout }}MB on {{ inventory_hostname }}"
      when: replication_lag_mb.stdout | int > replication_lag_threshold_mb

    # ─── Task 3: Check dead tuples (autovacuum health) ────
    - name: "Find tables with high dead tuples"
      ansible.builtin.shell: |
        psql -At -c "
          SELECT tablename || ': ' || n_dead_tup || ' dead tuples'
          FROM pg_stat_user_tables
          WHERE n_dead_tup > {{ dead_tuple_threshold }}
          ORDER BY n_dead_tup DESC LIMIT 5;"
      register: dead_tuples
      changed_when: false

    - name: "Report dead tuple findings"
      ansible.builtin.debug:
        msg: "Dead tuple report on {{ inventory_hostname }}: {{ dead_tuples.stdout_lines }}"

  handlers:                                    # Run only when notified
    - name: "Reload PostgreSQL config"
      ansible.builtin.shell: psql -c "SELECT pg_reload_conf();"
```

### Config Enforcement Playbook
```yaml
---
# playbooks/sql_server_harden.yml
- name: "Enforce SQL Server Best Practices"
  hosts: sql_servers
  gather_facts: yes
  serial: 1                                    # ONE SERVER AT A TIME for DB changes!

  vars:
    max_memory_mb: 114688          # 112 GB — adjust per server
    maxdop: 4
    cost_threshold: 50
    query_store_days: 30

  tasks:
    - name: "Configure max server memory"
      ansible.windows.win_shell: |
        Invoke-Sqlcmd -ServerInstance "." -Query "
          EXEC sp_configure 'max server memory (MB)', {{ max_memory_mb }};
          RECONFIGURE;"
      changed_when: false

    - name: "Configure MAXDOP"
      ansible.windows.win_shell: |
        Invoke-Sqlcmd -ServerInstance "." -Query "
          EXEC sp_configure 'max degree of parallelism', {{ maxdop }};
          RECONFIGURE;"

    - name: "Configure cost threshold for parallelism"
      ansible.windows.win_shell: |
        Invoke-Sqlcmd -ServerInstance "." -Query "
          EXEC sp_configure 'cost threshold for parallelism', {{ cost_threshold }};
          RECONFIGURE;"

    - name: "Enable Query Store on all user databases"
      ansible.windows.win_shell: |
        Invoke-Sqlcmd -ServerInstance "." -Query "
          EXEC sp_MSforeachdb '
            IF DB_ID(''?'') > 4 AND DATABASEPROPERTYEX(''?'',''IsQueryStoreOn'') = 0
            BEGIN
              ALTER DATABASE [?] SET QUERY_STORE = ON;
              ALTER DATABASE [?] SET QUERY_STORE (
                OPERATION_MODE = READ_WRITE,
                MAX_STORAGE_SIZE_MB = 1024,
                CLEANUP_POLICY = (STALE_QUERY_THRESHOLD_DAYS = {{ query_store_days }})
              );
            END'"

    - name: "Validate configuration was applied"
      ansible.windows.win_shell: |
        Invoke-Sqlcmd -ServerInstance "." -Query "
          SELECT name, value_in_use FROM sys.configurations
          WHERE name IN ('max server memory (MB)',
                         'max degree of parallelism',
                         'cost threshold for parallelism')" -OutputSqlErrors $true
      register: config_validation
      changed_when: false

    - name: "Display validation results"
      ansible.builtin.debug:
        msg: "Config on {{ inventory_hostname }}: {{ config_validation.stdout }}"
```

### Schema Deployment Playbook (CI/CD Pattern)
```yaml
---
# playbooks/deploy_migration.yml
- name: "Deploy Schema Migration"
  hosts: sql_servers
  serial: 1                          # Always serial for schema changes!
  gather_facts: no

  vars:
    migration_file: "migrations/v2.3.0.sql"
    target_db: "OrdersDB"
    expected_version: "2.3.0"

  tasks:
    - name: "Copy migration script to {{ inventory_hostname }}"
      ansible.builtin.copy:
        src: "{{ migration_file }}"
        dest: "/tmp/migration.sql"
        mode: '0600'

    - name: "Execute migration"
      ansible.builtin.shell: |
        sqlcmd -S localhost -d "{{ target_db }}" \
               -U "{{ lookup('env','MSSQL_USER') }}" \
               -P "{{ lookup('env','MSSQL_PASS') }}" \
               -i /tmp/migration.sql \
               -b                     # -b = exit with error code on SQL error
      register: migration_result

    - name: "Validate schema version"
      ansible.builtin.shell: |
        sqlcmd -S localhost -d "{{ target_db }}" \
               -Q "SET NOCOUNT ON; SELECT TOP 1 version FROM dbo.SchemaVersion ORDER BY id DESC" \
               -h -1 -W
      register: actual_version
      changed_when: false

    - name: "Fail if version mismatch"
      ansible.builtin.fail:
        msg: "Migration failed! Expected {{ expected_version }}, got {{ actual_version.stdout.strip() }}"
      when: actual_version.stdout.strip() != expected_version

    - name: "Clean up migration script"
      ansible.builtin.file:
        path: /tmp/migration.sql
        state: absent

    - name: "Report success"
      ansible.builtin.debug:
        msg: "Migration to {{ expected_version }} successful on {{ inventory_hostname }}"
```

### Key Ansible Commands
```bash
# ── Running playbooks ──────────────────────────────────────
# Dry run (ALWAYS do this before DB changes)
ansible-playbook -i inventory/production.ini playbooks/sql_server_harden.yml \
    --check --diff

# Run against all hosts
ansible-playbook -i inventory/production.ini playbooks/pg_health_check.yml

# Run against specific host
ansible-playbook -i inventory/production.ini playbooks/pg_health_check.yml \
    --limit pg-server-01

# Run against multiple specific hosts
ansible-playbook playbooks/health_check.yml --limit "sql01,sql02"

# Override a variable at runtime
ansible-playbook playbooks/sql_server_harden.yml -e "maxdop=8"

# Only run tasks with specific tags
ansible-playbook playbooks/maintenance.yml --tags "index_rebuild"

# ── Secrets management ─────────────────────────────────────
# Create encrypted file
ansible-vault create vars/secrets.yml

# Edit encrypted file
ansible-vault edit vars/secrets.yml

# Run with vault password (prompts)
ansible-playbook playbook.yml --ask-vault-pass

# Run with vault password file (for CI/CD)
ansible-playbook playbook.yml --vault-password-file ~/.vault_pass

# ── Ad-hoc commands ────────────────────────────────────────
# Check disk on all PG servers
ansible pg_servers -i inventory/production.ini \
    -m shell -a "df -h /var/lib/postgresql"

# Ping all servers
ansible all -m ping

# Check PostgreSQL is running
ansible pg_servers -m systemd -a "name=postgresql state=started"

# Get OS facts for a server
ansible pg-server-01 -m setup -a "filter=ansible_memory_mb"
```

### Ansible Best Practices for DBAs
| Practice | Implementation | Why |
|---|---|---|
| Always `--check --diff` first | Part of runbook for every playbook | No surprises in production |
| `serial: 1` for DB changes | `serial: 1` in play definition | Roll out one at a time |
| Ansible Vault for secrets | `ansible-vault` for all passwords | No plaintext in Git |
| All playbooks in Git | `git commit` every change | Audit trail, rollback, versioning |
| Tag your tasks | `tags: [maintenance, index]` | Run only relevant tasks |
| Idempotent tasks | `changed_when: false` for reads | Safe to re-run without side effects |
| Test on staging first | Mirror environments | Same discipline as manual changes |
| Validate after changes | Validation task after every change | Don't deploy and assume |

---

# 🌇 AFTERNOON BLOCK 2 — GRAFANA + SPLUNK + LOKI + L3 ESCALATION

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 10 — GRAFANA (NEW JD REQUIREMENT)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Grafana Architecture for SQL Monitoring
```
SQL Server / PostgreSQL / MySQL
          ↓
    Telegraf Agent
    (inputs.sqlserver, inputs.postgresql, inputs.mysql)
          ↓
    InfluxDB / Prometheus
    (time-series database)
          ↓
    Grafana
    (dashboards, alerts, visualisation)
          ↓
    Alert Channels: Email, PagerDuty, Slack, OpsGenie
```

### Telegraf Configuration for SQL Server Monitoring
```toml
# /etc/telegraf/telegraf.conf

[global_tags]
  environment = "production"
  datacenter  = "uk-west"

[agent]
  interval         = "30s"
  flush_interval   = "30s"
  metric_batch_size = 1000

# ─── SQL Server Input ─────────────────────────────────────────────
[[inputs.sqlserver]]
  servers = [
    "Server=sql-server-01;Port=1433;User Id=telegraf_mon;Password=${SQL_PASS};app name=telegraf;"
  ]
  query_version = 2
  azuredb = false
  include_query = [
    "SQLServerPerformanceCounters",   # PLE, Batch Requests, Compilations
    "SQLServerWaitStatsCategorized",  # Wait stats grouped by category
    "SQLServerRequests",              # Active requests
    "SQLServerAvailabilityReplicaStates",  # AG replica health
    "SQLServerDatabaseReplicaStates", # AG database-level queues
    "SQLServerDatabaseIO",            # I/O per file
    "SQLServerProperties"             # Server properties (version, edition)
  ]

# ─── Output to InfluxDB ──────────────────────────────────────────────
[[outputs.influxdb_v2]]
  urls         = ["http://influxdb:8086"]
  token        = "${INFLUX_TOKEN}"
  organization = "DBA-Team"
  bucket       = "sql-metrics"

# ─── PostgreSQL Input ────────────────────────────────────────────────
[[inputs.postgresql]]
  address = "postgres://telegraf:${PG_PASS}@pg-server-01:5432/postgres"
  ignored_databases = ["postgres", "template0", "template1"]

# ─── MySQL Input ─────────────────────────────────────────────────────
[[inputs.mysql]]
  servers = ["telegraf:${MYSQL_PASS}@tcp(mysql-01:3306)/"]
```

### Key Grafana Dashboard Panels for DBAs
| Panel | Metric Source | Alert Threshold | Panel Type |
|---|---|---|---|
| **Page Life Expectancy** | `sqlserver_performance` counter | < 300s | Time series |
| **Batch Requests/sec** | `sqlserver_performance` counter | > baseline +30% | Time series |
| **AG Redo Queue (MB)** | `sqlserver_hadr_dbreplica_states` | > 100MB | Time series |
| **AG Replica Status** | `sqlserver_hadr_replica_states` | Out of SYNCHRONIZED | Stat/Table |
| **CPU %** | `node_cpu_seconds_total` (Prometheus) | > 85% | Gauge |
| **Disk I/O Wait %** | `node_disk_io_time_seconds_total` | > 20% | Time series |
| **Disk Free (GB)** | `node_filesystem_avail_bytes` | < 20GB | Gauge |
| **Active Connections** | `sqlserver_server_properties` | > 80% max_connections | Stat |
| **PostgreSQL Dead Tuples** | `postgresql_n_dead_tup` | > 1M | Bar chart |
| **PgBouncer Pool Usage** | `pgbouncer_pools` | > 80% max_pool | Gauge |

### Grafana Alerting Setup
```yaml
# Grafana alert rule (Grafana 8+ Unified Alerting)

# Alert: AG Redo Queue High
name: "AG Redo Queue > 100MB"
condition: last() > 100  # 100 MB
for: 5m                  # Must be above threshold for 5 min (avoid flapping)
datasource: InfluxDB
query: |
  from(bucket: "sql-metrics")
    |> range(start: -10m)
    |> filter(fn: (r) => r["_measurement"] == "sqlserver_hadr_dbreplica_states")
    |> filter(fn: (r) => r["_field"] == "redo_queue_size")
    |> map(fn: (r) => ({r with _value: r._value / 1048576.0}))
    |> last()

labels:
  severity: warning
  team: dba

contact_points:
  - email:      [dba@company.com]
  - pagerduty:  ${PD_INTEGRATION_KEY}
  - slack:      ${SLACK_WEBHOOK_URL}

annotations:
  summary: "AG redo queue spike on {{ $labels.replica }}"
  description: "Redo queue = {{ $value }}MB. RTO risk increasing. Investigate secondary I/O."
```

### Grafana Template Variables (Dropdown Selection)
```
Variables make dashboards dynamic (select server from dropdown):

Variable: server
  Type: Query
  Query: SELECT DISTINCT host FROM sql_health WHERE time > -1h
  Multi-value: Yes
  Include All: Yes

Usage in panel: WHERE host =~ /^$server$/
```

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 11 — SPLUNK (Production Experience)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Splunk Architecture for DB Monitoring
```
Sources:
  SQL Server error logs    ──→ Universal Forwarder
  PostgreSQL logs          ──→ Universal Forwarder
  Python/Bash scripts      ──→ HTTP Event Collector (HEC)
  Windows Event Log        ──→ Universal Forwarder
        ↓
  Splunk Indexer (stores + indexes the data)
        ↓
  Splunk Search Head (where you write SPL queries)
        ↓
  Dashboards / Saved Searches / Alerts
```

### Key Splunk Concepts
| Concept | Explanation |
|---|---|
| **Index** | Partitioned storage (like a database schema). Use `sql_health`, `sql_errorlog` |
| **Sourcetype** | Data format parser. `mssql:errorlog`, `dba:sql:ag_health` |
| **HEC** | HTTP Event Collector — push JSON events from scripts via REST |
| **Universal Forwarder** | Lightweight agent on servers that ships log files to indexer |
| **SPL** | Search Processing Language — Splunk's query language |
| **Saved Search** | Scheduled SPL query that can trigger alerts |
| **Dashboard** | Collection of SPL-powered panels |
| **Field extraction** | `rex` command — extract fields from unstructured log text |

### Universal Forwarder Configuration
```ini
# inputs.conf — on the SQL Server with UF installed

# ─── Ship SQL Server error log ─────────────────────────────
[monitor:///var/opt/mssql/log/errorlog*]
disabled = false
sourcetype = mssql:errorlog
index = sql_errorlog
followTail = 0
# followTail=0 = read from beginning; 1 = only new data

# ─── Ship SQL Agent log ────────────────────────────────────
[monitor:///var/opt/mssql/log/sqlagent.out]
disabled = false
sourcetype = mssql:agent
index = sql_errorlog

# ─── Ship PostgreSQL logs ──────────────────────────────────
[monitor:///var/log/postgresql/*.log]
disabled = false
sourcetype = postgresql:log
index = sql_errorlog

# ─── Ship MySQL slow query log ────────────────────────────
[monitor:///var/log/mysql/slow.log]
disabled = false
sourcetype = mysql:slowquery
index = sql_errorlog
```

### SPL Queries — Essential DBA Reference
```splunk
─── SEARCH BASICS ────────────────────────────────────────────────────
index=sql_errorlog earliest=-24h                    # Last 24 hours
| head 100                                          # First 100 events
| table _time, host, _raw                           # Show specific fields
| sort -_time                                       # Newest first

─── AG HEALTH SPL ────────────────────────────────────────────────────
* Failover events from error log
index=sql_errorlog sourcetype="mssql:errorlog" earliest=-7d
  ("Availability Group" AND
  ("failover" OR "role change" OR "NOT SYNCHRONIZING" OR "DISCONNECTED"))
| rex "Group '(?P<ag_name>[^']+)'"
| table _time, host, ag_name, _raw
| sort -_time

* AG replicas with issues (from HEC metrics)
index=sql_health sourcetype="dba:sql:ag_health" earliest=-1h
  sync_state!="SYNCHRONIZED"
| table _time, server, replica, sync_state, redo_queue_mb, send_queue_mb
| sort -redo_queue_mb

─── PERFORMANCE SPL ──────────────────────────────────────────────────
* Low PLE alert
index=sql_health sourcetype="dba:sql:ple" earliest=-24h
| stats latest(PLE) AS current_ple BY server
| where current_ple < 300
| sort current_ple

* Top wait types across fleet
index=sql_health sourcetype="dba:sql:wait_stats" earliest=-1h
| stats sum(wait_time_ms) AS total_wait_ms BY wait_type
| sort -total_wait_ms | head 10

* Wait type trend over time
index=sql_health sourcetype="dba:sql:wait_stats"
  wait_type="PAGEIOLATCH_SH" earliest=-24h
| timechart avg(wait_time_ms) BY server span=15m

─── BACKUP MONITORING SPL ────────────────────────────────────────────
* Databases that missed backup SLA
index=sql_health sourcetype="dba:sql:backup_freshness" earliest=-1h
  hours_since_backup>25
| table server, database_name, hours_since_backup, last_full_backup

* Backup failure events from error log
index=sql_errorlog sourcetype="mssql:errorlog"
  ("BACKUP failed" OR "Backup operation failed")
| rex "database '(?P<db>[^']+)'"
| stats count BY host, db | where count > 0

─── DISK MONITORING SPL ──────────────────────────────────────────────
* Disk space trending
index=sql_health sourcetype="dba:disk:space" earliest=-7d
| timechart avg(disk_used_pct) BY mount_point span=1h
| where mount_point="/var/opt/mssql/data"

* Servers approaching disk limit
index=sql_health sourcetype="dba:disk:space" disk_used_pct>80
| stats latest(disk_used_pct) AS pct BY server, mount_point
| sort -pct

─── DEADLOCK ANALYSIS SPL ────────────────────────────────────────────
index=sql_errorlog sourcetype="mssql:errorlog" "xml_deadlock_report"
| rex "loginname=\"(?P<victim_login>[^\"]+)\""
| rex "<inputbuf>(?P<victim_query>[^<]+)<"
| table _time, host, victim_login, victim_query
| sort -_time
```

### Sending to Splunk HEC — Python Pattern
```python
import requests, json, os
from datetime import datetime
from typing import Union

class SplunkHEC:
    """Thread-safe Splunk HEC client."""

    def __init__(self):
        self.url   = os.environ['SPLUNK_HEC_URL']    # https://splunk:8088/services/collector
        self.token = os.environ['SPLUNK_HEC_TOKEN']
        self.session = requests.Session()
        self.session.verify = False
        self.session.headers.update({
            "Authorization": f"Splunk {self.token}",
            "Content-Type": "application/json"
        })

    def send(self, event: Union[dict, list], sourcetype: str,
             index: str = "sql_health", host: str = None):
        """Send one or many events to Splunk."""
        events = event if isinstance(event, list) else [event]
        payload = '\n'.join(
            json.dumps({
                "sourcetype": sourcetype,
                "index": index,
                "host": host or "dba-monitor",
                "time": datetime.utcnow().timestamp(),
                "event": e
            })
            for e in events
        )
        resp = self.session.post(self.url, data=payload, timeout=10)
        if resp.status_code != 200:
            raise Exception(f"HEC error {resp.status_code}: {resp.text}")

# Usage
hec = SplunkHEC()
hec.send({
    "server": "sql-server-01",
    "replica": "sql-server-02",
    "sync_state": "NOT SYNCHRONIZED",
    "redo_queue_mb": 150,
    "alert": True
}, sourcetype="dba:sql:ag_health", host="sql-server-01")
```

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 12 — LOKI (NEW — Bridge Answer Critical)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Loki vs Splunk — The Key Differences
| Feature | Loki | Splunk |
|---|---|---|
| **Cost** | Free, open source | Commercial, expensive per-GB |
| **Log indexing** | Labels only (job, host, env) | Full-text every field |
| **Search speed** | Slower full-text (stream-based) | Very fast (indexed) |
| **Storage cost** | Very low (only labels indexed) | High (full indexing) |
| **Query language** | LogQL | SPL |
| **Log shipping agent** | Promtail | Universal Forwarder |
| **Native integration** | Grafana (same company — Grafana Labs) | Separate Splunk UI |
| **Best for** | Cloud-native, K8s, lightweight ops | Enterprise SIEM, compliance, correlation |
| **Scale** | Horizontally scalable (cloud-native) | Enterprise cluster (expensive) |

### Loki Architecture
```
DB Servers / Applications
      ↓
  Promtail (log shipping agent — similar to UF)
  - Tails log files
  - Adds labels (job, host, env)
  - Ships to Loki
      ↓
  Loki (log storage backend)
  - Stores compressed log chunks
  - Indexes only labels (not content)
  - Schema-free
      ↓
  Grafana (LogQL queries + Explore + Dashboard panels)
```

### Promtail Configuration
```yaml
# /etc/promtail/config.yml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml      # Tracks which log bytes have been sent

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:

  # ─── SQL Server error log ───────────────────────────────
  - job_name: mssql_errorlog
    static_configs:
      - targets: [localhost]
        labels:
          job:         mssql_errorlog
          host:        sql-server-01          # Override per server
          environment: production
          __path__:    /var/opt/mssql/log/errorlog*

  # ─── PostgreSQL log ─────────────────────────────────────
  - job_name: postgresql_logs
    static_configs:
      - targets: [localhost]
        labels:
          job:  postgresql_logs
          host: pg-server-01
          __path__: /var/log/postgresql/*.log
    # Pipeline stages: parse fields from the log line
    pipeline_stages:
      - regex:
          expression: 'duration: (?P<duration_ms>[\d.]+) ms'
      - labels:
          duration_ms:                  # Promote extracted field to label

  # ─── MySQL slow query log ───────────────────────────────
  - job_name: mysql_slow
    static_configs:
      - targets: [localhost]
        labels:
          job:  mysql_slow
          host: mysql-01
          __path__: /var/log/mysql/slow.log
```

### LogQL Query Language — Essential Patterns
```logql
─── BASICS ────────────────────────────────────────────────────────────
Label selectors (always required first):
  {job="mssql_errorlog"}                 # All SQL error logs
  {job="mssql_errorlog", host="sql-01"}  # Specific host
  {job=~"mssql.*"}                       # Regex label match

Filter operators (pipe after label selector):
  |= "Error"                 # Line contains "Error"
  != "Login failed"          # Line does NOT contain "Login failed"
  |~ "Msg (823|824|825)"     # Regex match
  !~ "\\d{4}-\\d{2}-\\d{2}" # Does NOT match date pattern

─── DBA USE CASES ─────────────────────────────────────────────────────
* All errors in last 1 hour, excluding login failures (noise)
{job="mssql_errorlog"} |= "Error" != "Login failed for user"

* AG failover events
{job="mssql_errorlog"} |= "Availability Group" |~ "failover|role change|OFFLINE"

* PostgreSQL slow queries > 5 seconds
{job="postgresql_logs"} |= "duration:" | regexp `duration: (?P<ms>[\d.]+) ms` | ms > 5000

* MySQL deadlock entries
{job="mysql_slow"} |= "DEADLOCK"

* Disk error in SQL Server log
{job="mssql_errorlog"} |~ "error 823|error 824|error 825|I/O error"

─── METRIC QUERIES ────────────────────────────────────────────────────
* Count error events per minute
count_over_time({job="mssql_errorlog"} |= "Error" [1m])

* Error rate per second (for alert)
rate({job="mssql_errorlog"} |= "Error" [5m])

* Count AG failovers in last 24 hours
count_over_time(
  {job="mssql_errorlog"} |= "Availability Group" |= "failover" [24h]
)
```

### Interview Bridge Answer for Loki Gap
> *"I haven't used Loki in production — our monitoring stack is Splunk. However, I understand Loki's architecture completely: Promtail ships logs exactly like the Universal Forwarder, just with YAML config instead of inputs.conf. LogQL is Loki's query language — label selectors filter the stream, then pipe operators filter within lines, similar to SPL's pipe-based search. Grafana is already my dashboarding tool, and Loki is a native Grafana Labs data source, so the integration is seamless. Given my background in Splunk and Grafana, I could configure a production Loki stack in a day or two."*

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 13 — L3 ESCALATION HANDLING (NEW — VERY HIGH PRIORITY)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### What L3 Means in a Financial Services DBA Role
- **L1 Help Desk:** Logs ticket, user-facing communication, basic checks (is service up?)
- **L2 Application/Infra:** App-level triage, server health, basic DB connectivity checks
- **L3 Senior DBA:** Root cause at DB level, complex fixes, irreversible decisions (failover), RCA ownership
- **L4 Vendor (Microsoft PSS):** For confirmed SQL Server product bugs, corruption beyond repair

> As L3, you own the **technical resolution**. You do NOT own user communication during the incident — that's L1's job. Your updates go to the bridge call, not directly to end users.

### The 6-Phase Framework — Know This By Heart
```
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 1: ACKNOWLEDGE (0–5 minutes)                              │
│  ✅ Join bridge call / Slack war room within 5 minutes          │
│  ✅ Confirm: Which system? Which databases? Production/UAT?      │
│  ✅ Confirm: What changed in last 2 hours? Deployment? Patch?   │
│  ✅ Assign comms: Who tells users? Who drives the fix?          │
│  ✅ Set expectation: "5 minutes to assess, will update at T+5"  │
├─────────────────────────────────────────────────────────────────┤
│ PHASE 2: TRIAGE (5–15 minutes)                                  │
│  Run the 5-query sequence (see below)                           │
│  Check Grafana/Splunk dashboard → instant visual overview       │
│  Check Linux: systemctl status, journalctl, iostat              │
├─────────────────────────────────────────────────────────────────┤
│ PHASE 3: CONTAIN (Immediate — restore service)                  │
│  Restore service FIRST. Root cause SECOND.                      │
│  Common actions:                                                │
│    - Kill blocking head-blocker (confirm safe first)            │
│    - Emergency BACKUP LOG (log file full)                       │
│    - Add TempDB file (TempDB full)                              │
│    - Suspend redo on struggling secondary (buy time on primary) │
│    - Resource Governor cap on runaway workload                  │
│    - AG forced failover (LAST RESORT — needs authorization)     │
├─────────────────────────────────────────────────────────────────┤
│ PHASE 4: COMMUNICATE (Every 15 minutes)                         │
│  Template: "Current status: root cause = X. Action = Y. ETA = Z│
│  NEVER silent for >15 minutes on a P1                           │
│  NEVER assign blame on the call                                 │
│  NEVER give an ETA you're not confident about                   │
│  NEVER take an irreversible action without bridge authorization │
├─────────────────────────────────────────────────────────────────┤
│ PHASE 5: RECOVER & VALIDATE                                     │
│  AG SYNCHRONIZED? No blocking? Error log clean?                 │
│  App team confirms business service restored?                   │
│  Monitoring alert cleared in Grafana/Splunk?                    │
├─────────────────────────────────────────────────────────────────┤
│ PHASE 6: RCA (within 24–48 hours)                               │
│  Timeline (chronological facts only)                            │
│  Root cause (specific technical cause)                          │
│  Contributing factors                                           │
│  Impact (duration, users affected, business impact)             │
│  Remediation (how it was fixed)                                 │
│  Preventive actions (with owners and due dates)                 │
└─────────────────────────────────────────────────────────────────┘
```

### The 5-Query Triage Sequence
Run these in order. Each takes ~30 seconds. Full triage in under 3 minutes.

```sql
-- ═══ QUERY 1: Is SQL Server alive and responsive? ═══
SELECT @@SERVERNAME AS Server, @@VERSION AS Version,
       GETDATE() AS CurrentTime, DATEDIFF(DAY, sqlserver_start_time, GETDATE()) AS UptimeDays
FROM sys.dm_os_sys_info;

-- ═══ QUERY 2: AG health — most critical for HA environments ═══
SELECT ag.name AS AG_Name,
       r.replica_server_name,
       ars.role_desc,
       ars.synchronization_state_desc,
       ars.connected_state_desc,
       drs.log_send_queue_size  / 1048576 AS send_queue_mb,
       drs.redo_queue_size      / 1048576 AS redo_queue_mb,
       drs.last_commit_time
FROM sys.availability_groups ag
JOIN sys.availability_replicas r         ON ag.group_id = r.group_id
JOIN sys.dm_hadr_availability_replica_states ars ON r.replica_id = ars.replica_id
JOIN sys.dm_hadr_database_replica_states drs     ON r.replica_id = drs.replica_id;

-- ═══ QUERY 3: Active blocking chain ═══
SELECT r.session_id,
       r.blocking_session_id,
       r.wait_type,
       r.wait_time / 1000.0          AS wait_seconds,
       LEFT(t.text, 500)             AS current_sql,
       s.login_name,
       s.program_name,
       s.host_name,
       r.cpu_time, r.reads
FROM sys.dm_exec_requests r
JOIN sys.dm_exec_sessions s ON r.session_id = s.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.blocking_session_id > 0
ORDER BY r.wait_time DESC;

-- ═══ QUERY 4: Disk space and log reuse ═══
SELECT d.name, d.state_desc, d.log_reuse_wait_desc,
       mf.type_desc, mf.physical_name,
       vs.available_bytes / 1073741824.0 AS free_gb,
       vs.total_bytes     / 1073741824.0 AS total_gb
FROM sys.databases d
JOIN sys.master_files mf ON d.database_id = mf.database_id
CROSS APPLY sys.dm_os_volume_stats(mf.database_id, mf.file_id) vs
WHERE d.state_desc = 'ONLINE'
ORDER BY free_gb ASC;

-- ═══ QUERY 5: Top resource consumers (CPU and I/O) ═══
SELECT TOP 10
       r.session_id,
       r.status,
       r.cpu_time         AS cpu_ms,
       r.reads            AS physical_reads,
       r.logical_reads,
       r.wait_type,
       r.wait_time / 1000 AS wait_sec,
       s.login_name,
       s.program_name,
       LEFT(t.text, 500)  AS query_snippet
FROM sys.dm_exec_requests r
JOIN sys.dm_exec_sessions s ON r.session_id = s.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.session_id > 50
ORDER BY r.cpu_time DESC;
```

### Decision Trees for Common L3 Scenarios

#### "Should I kill this session?"
```
Is it definitely the head blocker (blocking_session_id = 0 but others wait on it)?   No → Don't kill
Is it a system session (session_id < 51)?                                              Yes → Don't kill
Have I confirmed what query it's running and who owns it?                             No → Confirm first
Is the business impact of waiting worse than killing?                                  Yes → Kill with KILL <spid>
After killing: is the blocking chain cleared?                                         Check immediately
```

#### "Should I initiate AG forced failover?"
```
Is the primary truly unrecoverable (not just a network blip)?        → Verify: try to connect directly by hostname
What is the secondary's redo queue?                                  → High = data loss after failover
Is it async or sync replica?                                         → Async = data loss possible
Can I restore primary faster than failover + app reconnect time?     → If yes, fix primary instead
Do I have explicit business owner authorization on the bridge?        → REQUIRED before proceeding

If authorized: ALTER AVAILABILITY GROUP [MyAG] FORCE_FAILOVER_ALLOW_DATA_LOSS;
Immediately after: prevent old primary from becoming primary if it returns
```

#### "Log file is 100% full"
```
1. BACKUP LOG [MyDB] TO DISK='E:\Emergency\log_emergency.bak' -- immediate
2. SELECT log_reuse_wait_desc FROM sys.databases WHERE name='MyDB' -- why won't it truncate?
3. Based on result:
   ACTIVE_TRANSACTION → DBCC OPENTRAN → identify → commit or KILL session
   AVAILABILITY_REPLICA → check redo queue on secondary → suspend/fix secondary
   REPLICATION → check distribution agent → fix or sp_removedbreplication
4. Emergency shrink ONLY after backup + root cause addressed:
   DBCC SHRINKFILE(MyDB_log, 10240) -- shrink to 10GB temporarily
5. Permanent fix: increase backup frequency, add log space alerts
```

### Communication Template — Bridge Call Updates
```
Every 15 minutes, say this:

"Update at [TIME]:
 Situation: [Brief status — 1 sentence]
 Root cause: [What we believe caused this]
 Action taken: [What has been done in last 15 min]
 Impact: [Current state — is service partially restored?]
 Next action: [What we're doing next]
 ETA: [Honest estimate, or 'still investigating']"

Example:
"Update at 08:15:
 Situation: SQL Server is responding but trading application is timing out.
 Root cause: AG secondary redo queue at 80GB — secondary log disk I/O failing.
 Action taken: Suspended redo on secondary to relieve pressure on primary log commit.
 Impact: Primary performance improved — transaction commit times back to normal.
         App teams confirming: testing trade confirmations now.
 Next action: Coordinating disk replacement with infra team.
 ETA: Secondary reconnection within 90 minutes once disk replaced."
```

### RCA Template — What You Deliver in 24 Hours
```markdown
# Root Cause Analysis: [Incident ID] — [Date]

## Executive Summary
One paragraph: what happened, for how long, how it was resolved.

## Timeline (UTC)
| Time | Event |
|---|---|
| 07:55 | Trading application timeouts reported by operations desk |
| 07:57 | L3 DBA joined bridge call |
| 07:58 | Identified: AG listener resource offline in WSFC |
| 07:59 | Start-ClusterResource executed on AG listener |
| 07:59:50 | Service restored. App team confirmed. |

## Root Cause
AG Listener cluster resource entered "Failed" state following a WSFC node restart
at 06:15 (scheduled Windows Update). Resource failed to auto-come-online because
the cluster service restart sequence placed the SQL resource online before the
network IP resource was fully bound.

## Contributing Factors
- Windows patching runbook did not include post-restart cluster resource validation
- Grafana did not have alerting configured for WSFC cluster resource state
- No automated watchdog to verify listener connectivity post-patch

## Impact
- Duration: 4 minutes production impact (07:55 – 07:59)
- Users affected: ~2000 trading desk users
- Business impact: Low — no trades were lost; queued and replayed after reconnect

## Remediation
Start-ClusterResource -Name "AG_Listener_OrdersDB" executed on WSFC primary node.

## Preventive Actions
| Action | Owner | Due Date |
|---|---|---|
| Add WSFC cluster resource health to Grafana monitoring | [DBA Name] | 2026-04-29 |
| Add post-patch validation step to Windows patching runbook | [Infra Team] | 2026-04-30 |
| Implement automated listener connectivity test in cron | [DBA Name] | 2026-05-05 |
```

### Interview Q&A — L3 Escalation

**Q: Describe your L3 escalation process.**
> "I follow six phases: acknowledge within 5 minutes with scope confirmation, structured triage using 5 DMV queries in under 3 minutes, contain the impact using the least-invasive action first, communicate to the bridge call every 15 minutes with status/action/ETA, validate full recovery with the application team, and deliver a written RCA within 24 hours. My golden rule: restore service first, root cause second. I never take irreversible actions — forced failover, REPAIR_ALLOW_DATA_LOSS — without explicit business authorization on the bridge call."

**Q: A junior escalates: 'Production DB is slow for all users.' How do you start?**
> "First 60 seconds: run `sys.dm_exec_requests` — is there a blocking head-blocker holding everything? If yes, identify it, confirm it's safe to kill, and KILL it — that often restores service immediately. If no blocking: check `sys.dm_os_wait_stats` top waits — WAITs tell me which resource is contended (I/O, CPU, memory, locks). Check `sys.databases log_reuse_wait_desc` — is the log full? Check Grafana — did any metric spike at the time of the complaint? Usually one of those three tells the whole story within 3 minutes."

**Q: You're on a P1 bridge call. The manager says 'Just failover to DR now.' What do you do?**
> "I say: 'I'm ready to initiate failover. Before I do, 60 seconds to confirm two things: first, the secondary redo queue is currently [X]MB, which represents approximately [Y] minutes of potential data loss — do we have business authorization to accept that? Second, is the primary truly irrecoverable, or is this resolvable in under 10 minutes? Once I have authorization and we agree failover is the right call, I'll execute immediately.' This ensures the business understands the risk and has explicitly authorized it. I document the authorization on the incident ticket in real-time."

---

# 🌆 EVENING — POSTGRESQL + MYSQL + EDGE TOPICS

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 14 — POSTGRESQL ON AZURE FLEXIBLE SERVER
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Architecture
- Fully managed PaaS — no OS access
- Zone-redundant HA: synchronous standby in different AZ — auto failover in 60–120 seconds
- PgBouncer built-in — enable via portal, connect on port 6432 (not 5432)
- Extensions: pre-approved list only via `azure.extensions` server parameter

### Critical DBA Queries — PostgreSQL
```sql
-- Slow queries (requires pg_stat_statements extension)
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
SELECT query, calls,
       total_exec_time / calls AS avg_ms,
       rows / calls             AS avg_rows,
       shared_blks_hit,
       shared_blks_read
FROM pg_stat_statements
ORDER BY total_exec_time DESC LIMIT 10;

-- Active sessions and what they're waiting for
SELECT pid, usename, application_name, state,
       wait_event_type, wait_event,
       now() - query_start AS duration,
       LEFT(query, 200)   AS query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY duration DESC;

-- Blocking and blocked queries
SELECT blocked.pid          AS blocked_pid,
       blocked.query        AS blocked_query,
       blocking.pid         AS blocking_pid,
       blocking.query       AS blocking_query
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking
  ON blocking.pid = ANY(pg_blocking_pids(blocked.pid))
WHERE blocked.wait_event_type = 'Lock';

-- Kill queries
SELECT pg_cancel_backend(pid);    -- Graceful (cancel query, keep connection)
SELECT pg_terminate_backend(pid); -- Forceful (disconnect session)

-- Autovacuum health — dead tuples per table
SELECT schemaname, tablename, n_live_tup, n_dead_tup,
       ROUND(n_dead_tup * 100.0 / NULLIF(n_live_tup + n_dead_tup, 0), 1) AS dead_pct,
       last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;

-- Force vacuum on bloated table
VACUUM (VERBOSE, ANALYZE) orders;

-- Replication lag from primary
SELECT client_addr, state, sent_lsn, replay_lsn,
       (sent_lsn - replay_lsn) AS lag_bytes,
       (sent_lsn - replay_lsn) / 1048576.0 AS lag_mb
FROM pg_stat_replication;

-- Database sizes
SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database ORDER BY pg_database_size(datname) DESC;

-- Table sizes
SELECT table_name,
       pg_size_pretty(pg_total_relation_size(table_name::text)) AS total_size,
       pg_size_pretty(pg_relation_size(table_name::text))       AS table_size,
       pg_size_pretty(pg_indexes_size(table_name::text))        AS index_size
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY pg_total_relation_size(table_name::text) DESC;
```

### Autovacuum Tuning — Critical Concept
```sql
-- Default: autovacuum triggers after 20% of rows change — too slow for large tables
-- For a 100M-row table: 20M rows must change before vacuum runs!
-- Fix: per-table setting to 1–5%

ALTER TABLE orders SET (
    autovacuum_vacuum_scale_factor  = 0.01,   -- Trigger at 1% dead tuples
    autovacuum_analyze_scale_factor = 0.005,  -- Analyze at 0.5%
    autovacuum_vacuum_cost_delay    = 2        -- ms delay between vacuum rounds (lower = faster)
);

-- Key parameters (in postgresql.conf / Azure server params)
-- autovacuum_max_workers     = 5   (default 3 — increase for busy servers)
-- autovacuum_naptime         = 30s (default 60s — check tables more frequently)
-- autovacuum_vacuum_cost_delay = 2 (default 2ms — already low; don't increase)
```

### PITR on Azure Flexible Server
```bash
# Creates a NEW server as the restore target
az postgres flexible-server restore \
    --resource-group MyRG \
    --name my-pg-restored \
    --source-server my-pg-server \
    --restore-time "2026-04-21T14:30:00Z"
# Retention: 7–35 days configurable
# Geo-restore: available if geo-redundant backup enabled
```

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SECTION 15 — MYSQL ON WINDOWS (BRIDGING)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Key my.ini Parameters
```ini
[mysqld]
innodb_buffer_pool_size    = 8G      # 70–80% of RAM
innodb_log_file_size       = 1G      # Larger = fewer checkpoint flushes
innodb_flush_log_at_trx_commit = 1   # ACID — ALWAYS 1 in banking
sync_binlog                = 1       # Durability — sync binlog per commit
binlog_format              = ROW     # Row-level replication = safest
expire_logs_days           = 7       # Auto-purge old binary logs
max_connections            = 500
slow_query_log             = ON
long_query_time            = 2       # Log queries > 2 seconds
```

### Key Diagnostic Commands
```sql
SHOW SLAVE STATUS\G;
-- Check: Slave_IO_Running=Yes, Slave_SQL_Running=Yes, Seconds_Behind_Master=0

SHOW ENGINE INNODB STATUS\G;
-- Shows: buffer pool hit rate, active transactions, lock waits, deadlock detail

SHOW FULL PROCESSLIST;
-- Like sys.dm_exec_requests

SELECT * FROM performance_schema.events_statements_summary_by_digest
ORDER BY avg_timer_wait DESC LIMIT 10;
-- Like sys.dm_exec_query_stats for top queries
```

---

# 🌙 NIGHT — FULL MOCK INTERVIEW (NO NOTES)

---

Run through all 25 questions below. Speak out loud. Target 2 minutes per answer. Time yourself.

| # | Question | Category |
|---|---|---|
| 1 | Tell me about your DB platform experience — 60 second pitch | Opening |
| 2 | Always On AG vs FCI — key differences | MSSQL Core |
| 3 | Log Send Queue vs Redo Queue — what do they mean and how do you monitor? | AG |
| 4 | Troubleshoot a secondary replica that is NOT SYNCHRONIZING | AG |
| 5 | A query was fast yesterday, slow today — same data, same indexes — walk me through | Performance |
| 6 | What is parameter sniffing and your 3 preferred fixes? | Stored Procs |
| 7 | Standard stored procedure pattern — what do you always include and why? | Stored Procs |
| 8 | sp_executesql vs EXEC() — when and why? | Stored Procs |
| 9 | Backup strategy plus how do you validate your backups? | Backup |
| 10 | Production log file is 100% full — immediate steps? | Troubleshooting |
| 11 | Rolling AG patch with zero downtime — steps | Operations |
| 12 | What Linux commands do you use when a PostgreSQL server has high I/O? | Linux |
| 13 | Walk me through your Python/Bash automation for fleet monitoring | Scripting |
| 14 | What is Ansible and give me 3 real DBA use cases | Ansible |
| 15 | How do you handle secrets and credentials in automation scripts? | Security |
| 16 | How have you used Splunk for DBA monitoring — specific SPL examples | Splunk |
| 17 | Grafana — how would you set it up to monitor 50 SQL Servers? | Grafana |
| 18 | What is Loki and how is it different from Splunk? | Loki |
| 19 | Describe your L3 escalation process step by step | L3 |
| 20 | P1 — all users can't connect. You join the bridge call. Walk me through exactly what you do | L3 |
| 21 | Manager on bridge says 'just failover to DR now' — what do you say? | L3 |
| 22 | PostgreSQL autovacuum — what is it and how do you tune it? | PostgreSQL |
| 23 | Resource Governor — give me a real example of when you used it | Advanced |
| 24 | Bridge: "We need someone with Loki experience on day 1" | Bridge Answer |
| 25 | What questions do you have for us? | Closing |

---

# ═══════════════════════════════════════════
# FINAL PAGE — EVERYTHING ON ONE SHEET
# ═══════════════════════════════════════════

## Your 8 One-Liners — Memorise These Word for Word

**Always On AG:**
> *"AG is database-level HA with log streaming — sync replicas for zero-loss HA, async for geo-DR. I monitor log_send_queue for RPO and redo_queue for RTO via dm_hadr_database_replica_states."*

**Performance Tuning:**
> *"I start every performance incident with wait statistics and the live blocking chain, then drill into execution plans. RCSI eliminates reader-writer blocking for OLTP at zero application cost."*

**Stored Procedures:**
> *"My SP standard: SET NOCOUNT ON, SET XACT_ABORT ON, TRY/CATCH/THROW, sp_executesql for dynamic SQL. For parameter sniffing I fix with OPTIMIZE FOR UNKNOWN or Query Store plan forcing — no deployment needed."*

**L3 Escalation:**
> *"Six phases: acknowledge, 5-query triage, contain, communicate every 15 minutes, recover, RCA in 24 hours. I never take irreversible actions without explicit business authorization. Restore service first, root cause second."*

**Linux:**
> *"I use systemctl for services, journalctl for live logs, iostat and iotop for I/O triage. SQL Server on Linux: data at /var/opt/mssql/data, error log at /var/opt/mssql/log/errorlog."*

**Python/Bash Scripting:**
> *"I write Python using pyodbc and psycopg2 to monitor SQL and PostgreSQL fleets, push metrics to Splunk via HEC. Bash scripts handle cron health checks. All credentials from environment variables — never hardcoded."*

**Ansible:**
> *"Agentless YAML playbooks over SSH. I use it for PostgreSQL config enforcement, backup verification, and schema deployments with serial: 1 rollout. Always --check --diff before production DB changes."*

**Grafana / Splunk / Loki:**
> *"Telegraf → InfluxDB → Grafana for SQL metrics and alerting. Splunk for log aggregation, SPL dashboards, HEC pipelines from scripts. Loki is the lightweight free alternative — Promtail ships logs, LogQL queries them, same Grafana UI."*

---

## Your 5 Numbers (Fill In Your Actuals Before Interview)
- Fleet: "I manage ___ SQL Server instances + ___ PostgreSQL servers"
- Largest DB: "___ TB production database"
- Team: "Team of ___ DBAs supporting ___ applications"
- SLA: "___ RPO / ___ RTO for tier-1 systems"
- Automation coverage: "___ servers monitored via automated Python/Splunk pipeline"

---

## 5 Best Closing Questions to Ask Them
1. *"What does the DB fleet look like — how many servers, which engines, split between on-prem and Azure?"*
2. *"What monitoring stack is currently in place — Grafana, Splunk, or something else?"*
3. *"What are the team's biggest automation gaps this hire is expected to close?"*
4. *"What does L3 escalation look like here — how is the bridge call run, what's the RCA expectation?"*
5. *"What is the biggest DB platform challenge the team is dealing with right now?"*

---
> **Remember: Every answer = Concept → Example from your experience → One-liner close.**
> **Every gap = "Not in production, but architecturally I understand it exactly and would be operational in [X days]."**
> **Sleep the night before. Tired brain = stumbling answers. You already know this material.**
