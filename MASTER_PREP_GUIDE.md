# 🎯 MASTER DBA INTERVIEW PREP GUIDE
## Senior DBA | MSSQL · Linux · Automation · Log Management · L3 Escalation
### One File. Everything. Concept + Code + Explanation + Interview Answer.

---

> **How to use this file — the right way:**
> Every section has four layers. Read ALL four, don't skip:
> 1. 🔵 **WHAT** — What the concept/tool is
> 2. 🟡 **WHY** — Why it exists (what problem it solves at the internal level)
> 3. 🟢 **HOW** — Production queries/commands with line-by-line output interpretation
> 4. 🔴 **SAY** — Exactly how to answer the interview question
>
> After each section → close your eyes → explain it out loud in 2 minutes.
> If you can explain the WHY, not just the WHAT, interviewers think you've lived it.

---

# 📅 DAY STRUCTURE — 8–10 Hours

| Time | Session | Sections |
|---|---|---|
| 6:00–9:00 AM | 🌅 Morning 1 | §0–§3 — Query pipeline, Buffer pool, Transaction log, AG, WSFC, Performance tuning |
| 9:00–12:00 PM | 🌄 Morning 2 | §4–§6 — Stored Procedures (deep), Backup/Restore, Security/RCSI |
| 12:00–1:00 PM | 🍽️ Break | Rest |
| 1:00–4:00 PM | ☀️ Afternoon 1 | §7–§9 — Linux, Shell/Python, Ansible |
| 4:00–6:00 PM | 🌇 Afternoon 2 | §10–§13 — Grafana, Splunk, Loki, L3 Escalation |
| 6:00–7:00 PM | 🌆 Evening | §14–§15 — PostgreSQL, MySQL |
| 7:00–9:00 PM | 🌙 Night | §16 — Full mock interview, no notes |
| 9:00 PM | 🛑 STOP | Scan Quick Recall Sheet only. Sleep. |

---
---

# 🌅 MORNING BLOCK 1

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §0 — HOW SQL SERVER PROCESSES A QUERY (The Foundation)
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔵 WHAT
Every T-SQL query travels through a fixed pipeline before a single row is returned. Understanding this pipeline is what separates a DBA who diagnoses by instinct from one who diagnoses by evidence.

## 🟡 WHY IT MATTERS IN INTERVIEWS
When you say *"I suspect the issue is in the optimizer's estimate because statistics were stale"* — the interviewer immediately knows you understand the pipeline. If you just say *"slow query, update stats"* — that's guessing, not diagnosing.

## 🟢 THE PIPELINE
```
Your T-SQL Query
      ↓
[1] PARSER          → Syntax check only. Produces a parse tree.
      ↓
[2] ALGEBRIZER      → Resolves names. Does table 'Orders' actually exist?
      ↓
[3] OPTIMIZER       → Most complex step. Uses STATISTICS to estimate row counts.
                      Generates hundreds of candidate plans.
                      Picks the "cheapest" one (lowest estimated I/O + CPU cost).
                      ← STALE STATISTICS = BAD ESTIMATES = WRONG PLAN
      ↓
[4] PLAN CACHE      → Stores the plan for reuse. This is where PARAMETER SNIFFING lives.
                      The plan is stored based on the FIRST parameter values seen.
      ↓
[5] EXECUTION ENGINE → Runs the plan. Reads 8KB data pages.
      ↓
[6] BUFFER POOL     → RAM cache for data pages.
                      Page in buffer pool → microseconds.
                      Page not in buffer pool → disk read → milliseconds.
      ↓
Result to Client
```

## 🔴 SAY THIS
> *"SQL Server compiles a query plan once and caches it. The plan quality depends entirely on how accurate the row count estimates are — those estimates come from statistics. When statistics go stale on a large table, the optimizer doesn't know there are 50 million rows instead of 5 million, so it picks a plan designed for small data. That's the root cause of most 'works fine – suddenly slow' incidents I've seen. I don't just update stats as a guess — I verify by looking at the estimated vs actual rows in the execution plan first."*

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §1 — ALWAYS ON AVAILABILITY GROUPS (AG)
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔵 WHAT
AG is SQL Server's enterprise HA/DR solution operating at the **database level**. It streams the transaction log from a primary replica to secondary replicas. Unlike Failover Cluster Instances (FCI), it requires **no shared storage**.

| Feature | Always On AG | FCI |
|---|---|---|
| Level | Database | Instance |
| Shared Storage | ❌ Not required | ✅ Required |
| Readable Secondaries | ✅ Yes | ❌ No |
| Geo-DR | ✅ Yes (async) | ❌ Single-site only |

## 🟡 WHY — How Log Streaming Actually Works
Every COMMIT in a synchronous AG goes through this exact protocol:
```
Application sends: UPDATE Orders SET Status='Shipped' WHERE OrderID=101

PRIMARY:
  1. Writes log record to LOCAL transaction log (.ldf)
  2. Sends log record to secondary over port 5022 (mirroring endpoint)
  3. WAITS — does NOT confirm to app yet
  4. Secondary hardens log to ITS .ldf → sends acknowledgment
  5. Primary commits → returns success to application

SECONDARY:
  1. Log record arrives via network
  2. LOG RECEIVE THREAD: writes to secondary .ldf (HARDEN)
  3. Sends hardening acknowledgment ← primary can now commit
  4. REDO THREAD: applies log records to secondary data files

This two-phase protocol = ZERO data loss guarantee.
Primary only confirms AFTER secondary has the log on disk.
```

### Synchronization Modes
| Mode | Commit Protocol | Data Loss | Failover |
|---|---|---|---|
| **Synchronous** | Primary waits for secondary hardening before confirming commit | **Zero** | Auto or Manual |
| **Asynchronous** | Primary commits immediately, ships log in background | **Possible** | Manual only |

> **Production pattern:** Sync replica = same-DC HA. Async replica = geo-DR. Never put a sync replica across a WAN link — every transaction pays the WAN round-trip in commit latency.

## 🟢 CRITICAL DMVs — With Output Interpretation

```sql
-- ═══ DMV 1: AG replica health (your first triage query) ═══
SELECT replica_server_name, role_desc,
       synchronization_state_desc,  -- Should be 'SYNCHRONIZED'
       connected_state_desc,        -- Should be 'CONNECTED'
       operational_state_desc       -- Should be 'ONLINE'
FROM sys.dm_hadr_availability_replica_states;

-- Interpreting results:
-- SYNCHRONIZED + CONNECTED + ONLINE → Healthy ✅
-- NOT SYNCHRONIZING → Log stream broken → check port 5022, network, secondary disk
-- DISCONNECTED → Network failure or endpoint down

-- ═══ DMV 2: Per-database queues (RPO and RTO risk assessment) ═══
SELECT
    DB_NAME(database_id)              AS DatabaseName,
    synchronization_state_desc,
    log_send_queue_size  / 1024       AS send_queue_mb,
    -- HOW TO READ: Log generated on primary but NOT YET sent to secondary.
    -- This = YOUR DATA LOSS if primary fails RIGHT NOW.
    -- Grows when: network slow, secondary can't accept fast enough.
    -- Alert threshold: > 100MB

    redo_queue_size      / 1024       AS redo_queue_mb,
    -- HOW TO READ: Log received by secondary but NOT YET applied to data files.
    -- This = how long secondary needs to catch up AFTER failover (RTO risk).
    -- Grows when: secondary disk I/O is slower than primary log generation.
    -- Alert threshold: > 500MB

    log_send_rate        / 1024.0     AS send_rate_mb_sec,
    redo_rate            / 1024.0     AS redo_rate_mb_sec,
    -- If redo_queue is GROWING and redo_rate < log_send_rate
    -- → secondary disk is the bottleneck. iostat on secondary to confirm.

    last_commit_time
FROM sys.dm_hadr_database_replica_states;
-- Quick interpretation matrix:
-- send=0, redo=0 → Perfect. Zero lag.
-- send=50MB, redo=0 → Network lag. RPO risk = 50MB of transactions.
-- send=0, redo=200MB → Secondary disk slow. RTO risk = time to apply 200MB.
-- send=50MB, redo=200MB → Both problems simultaneously.

-- ═══ DMV 3: Listener configuration ═══
SELECT dns_name, port
FROM sys.availability_group_listeners al
JOIN sys.availability_group_listener_ip_addresses ip ON al.listener_id = ip.listener_id;

-- ═══ DMV 4: Troubleshoot NOT SYNCHRONIZING ═══
SELECT database_name, is_suspended, suspend_reason_desc,
       synchronization_state_desc, last_commit_time
FROM sys.dm_hadr_database_replica_states;
-- is_suspended = 1 AND suspend_reason_desc → tells you WHY redo is paused
```

### AG Troubleshooting Decision Tree
```
SECONDARY NOT SYNCHRONIZING:
Step 1: sys.dm_hadr_availability_replica_states → confirm state
Step 2: SQL error log on secondary → transport errors?
Step 3: Test-NetConnection -ComputerName SQL-PRI -Port 5022 → is port 5022 open?
Step 4: Endpoint CONNECT permission → SELECT state_desc FROM sys.endpoints WHERE name='Hadr_endpoint'
Step 5: Secondary database not in suspect state?
Step 6: iostat on secondary log volume → is w_await > 20ms? → disk I/O bottleneck
Step 7: redo_queue growing? → secondary disk can't keep up → emergency: suspend redo to buy time
```

## Failover Types
| Type | Command | Data Loss? | When |
|---|---|---|---|
| **Automatic** | WSFC-driven | No | Sync replica + WSFC detects failure |
| **Planned Manual** | `ALTER AVAILABILITY GROUP [AG] FAILOVER` | No | Maintenance, patching |
| **Forced** | `ALTER AVAILABILITY GROUP [AG] FORCE_FAILOVER_ALLOW_DATA_LOSS` | Possible | Last resort — needs authorization |

## Read-Only Routing
```sql
-- Offload reporting to secondary — configure routing
ALTER AVAILABILITY GROUP [MyAG] MODIFY REPLICA ON 'SQL-SEC-01'
WITH (SECONDARY_ROLE (READ_ONLY_ROUTING_URL = N'TCP://SQL-SEC-01:1433'));

ALTER AVAILABILITY GROUP [MyAG] MODIFY REPLICA ON 'SQL-PRI-01'
WITH (PRIMARY_ROLE (READ_ONLY_ROUTING_LIST = ('SQL-SEC-01','SQL-SEC-02')));
-- App connects with ApplicationIntent=ReadOnly → listener routes to secondary
-- ⚠️ Gotcha: .NET connection pool may cache primary connection.
-- Fix: Connection Lifetime=60 in connection string to force periodic reconnect.
```

## 🔴 INTERVIEW Q&A — AG

**Q: Explain AG vs FCI — when would you choose each?**
> *"AG operates at the database level using log streaming — no shared storage, readable secondaries, geo-DR via async. FCI operates at the instance level using shared storage — same IP, always one active node. In practice I'd choose AG for almost everything: better RPO/RTO options, readable offload for reporting, works across datacenters. FCI only makes sense when you need instance-level HA including system databases and SQL Server Agent jobs on the shared storage. Actually you can run AG on top of FCI nodes for layered protection."*

**Q: What is Log Send Queue vs Redo Queue — in a real scenario?**
> *"Send queue measures RPO risk — log generated on primary not yet on the secondary. If primary dies now, that data is lost. Redo queue measures RTO — log received but secondary hasn't applied it yet. If we fail over now, the secondary must work through the redo queue before it's current, which is our recovery time. I had a production incident where the redo queue hit 80GB in 30 minutes. iostat on the secondary showed 98% utilization on the log volume — a disk was failing. I suspended redo immediately — removed the I/O pressure — infra replaced the disk, then I resumed and the queue cleared in 45 minutes. Primary was never affected."*

**Q: Troubleshoot NOT SYNCHRONIZING secondary.**
> *"I check: dm_hadr_availability_replica_states for state. SQL error log for transport errors. Test port 5022 between replicas. Endpoint CONNECT permission. Secondary database state. iostat on secondary log disk — high w_await means disk I/O bottleneck is the redo thread's enemy. Most common cause I've seen: secondary disk I/O behind, redo thread queuing, eventually falls from SYNCHRONIZED to NOT SYNCHRONIZING."*

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §2 — WSFC (Windows Server Failover Clustering)
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔵 WHAT
WSFC is the Windows clustering layer that provides quorum management and health monitoring for AG. SQL Server can't do automatic failover alone — it relies on WSFC to detect failures and manage IP resources.

## 🟡 WHY — The Split-Brain Problem
```
Two SQL Servers. Network connection between them breaks.

WITHOUT WSFC quorum:
  Server A: "I can't see B — it must be dead! I'll be primary!"
  Server B: "I can't see A — it must be dead! I'll be primary!"
  BOTH become primary. BOTH accept writes. Data diverges. Catastrophic.

WITH WSFC quorum (majority vote required to act):
  Neither side acts without majority. With a witness:
  Side with 2 votes (node + witness) stays up.
  Side with 1 vote goes offline.
  One primary. Always. Split-brain prevented.
```

### Quorum Math
```
3-node cluster: Total votes=3, Majority=2
  → 1 node fails: 2 remain → cluster stays up ✅
  → 2 nodes fail: 1 remains → no majority → cluster goes offline ❌

2-node + Cloud Witness: Total votes=3, Majority=2
  → 1 node fails: surviving node (1) + Cloud Witness (1) = 2 → majority ✅
  Cloud Witness = Azure Storage blob as tiebreaker
  Best for Azure IaaS: no file share server to maintain
```

### Quorum Types
| Type | When to Use |
|---|---|
| **Node Majority** | Odd number of nodes (3, 5, 7) |
| **Node + Disk Witness** | Even nodes, same datacenter, shared disk available |
| **Node + File Share Witness** | Even nodes, no shared disk |
| **Cloud Witness** | Azure IaaS, geo-stretched clusters |

```powershell
# Cluster health — run these after any unplanned failover
Get-ClusterQuorum                                        # Quorum config
Get-ClusterNode                                          # Node states
Get-ClusterResource | Select Name, State, OwnerGroup    # All resources including AG listener

# Bring AG listener back online (common after patch cycle)
Start-ClusterResource -Name "AG_Listener_OrdersDB"

# Get cluster log (first place to check after failover)
Get-ClusterLog -Destination C:\ClusterLogs\
# Look for: "resource failed", "quorum loss", "node evicted"
```

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §3 — PERFORMANCE TUNING
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔵 WHAT
Performance tuning is the process of identifying which resource is the bottleneck, finding which query/session is causing it, and applying the minimal effective fix. It is diagnostic, not guesswork.

## 🟡 WHY — The Buffer Pool and Transaction Log Foundation

### Buffer Pool = The Cache That Makes Everything Fast
```
SQL Server stores data in 8KB pages. The buffer pool is RAM reserved for caching pages.
Read speed: RAM = 100ns | SSD = 100μs (1000x slower) | HDD = 10ms (100,000x slower)

Every disk read means a page is NOT in the buffer pool (cache miss).
More RAM = more pages cached = more cache hits = fewer disk reads = faster queries.

Page Life Expectancy (PLE) = how long a page survives in the buffer pool (seconds).
Think of it as: "how long does a file stay on your desk before you have to refile it?"
```

```sql
-- PLE monitoring
SELECT cntr_value AS PLE_seconds
FROM sys.dm_os_performance_counters
WHERE counter_name = 'Page life expectancy'
AND object_name LIKE '%Buffer Manager%';
-- Target: (Buffer Pool GB) × 150
-- 64GB RAM → PLE should be > 9600 seconds
-- PLE = 9600 → Excellent. Pages live 160 min in RAM.
-- PLE = 300  → Warning. Too many disk reads.
-- PLE = 50   → Critical. Almost nothing cached.
-- Sudden PLE crash (9000 → 200): full table scan swept the buffer pool.
--   Find the culprit: sys.dm_exec_query_stats ORDER BY physical_reads DESC
```

### Transaction Log = The Heart of Durability and AG
```
Every UPDATE goes to log (.ldf) FIRST, then to the data file (.mdf) later at CHECKPOINT.
This is Write-Ahead Logging (WAL).

WHY IT MATTERS:
  - CRASH RECOVERY: log replayed on startup → database consistent even after crash
  - POINT-IN-TIME RESTORE: log backups = time travel for your database
  - AG REPLICATION: secondary receives the SAME log stream → no separate replication engine
  - CDC / Replication: both read the log → if log I/O is slow, all of these suffer

Log writes are SEQUENTIAL (always appending to end) unlike data file
writes (random I/O). Sequential = dramatically faster = why .ldf needs its own NVMe disk.

WRITELOG wait type = the log disk is the I/O bottleneck. Fix = faster disk.
Never reduce durability (sync_binlog, trx_commit) in a banking system.
WRITELOG wait is PROOF the system is doing the right thing: committing durably.
```

## 🟢 THE PERFORMANCE TUNING MENTAL MODEL + QUERIES
```
COMPLAINT: "System is slow"
      ↓ STEP 1: What are sessions waiting for? (Wait statistics)
      ↓ STEP 2: Is there active blocking? (Blocking chain)
      ↓ STEP 3: What query is consuming resources?
      ↓ STEP 4: Why is the plan bad? (Execution plan analysis)
      ↓ STEP 5: Fix — Index / Stats / Query hint / RCSI / Resource Governor
```

### The 5-Query Triage Sequence
```sql
-- ═══ QUERY 1: Active sessions — what is happening RIGHT NOW ═══
SELECT r.session_id, r.status, r.blocking_session_id,
       r.wait_type,
       r.wait_time / 1000.0  AS wait_sec,   -- How long in current wait state
       r.cpu_time,                           -- CPU consumed by this request
       r.logical_reads,                      -- Pages read from buffer pool
       r.reads          AS physical_reads,   -- Pages read from disk (buffer pool missed)
       s.login_name, s.program_name, s.host_name,
       LEFT(t.text, 400) AS query_snippet
FROM sys.dm_exec_requests r
JOIN sys.dm_exec_sessions s ON r.session_id = s.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.session_id > 50            -- session_id <= 50 are SQL Server's own system threads
ORDER BY r.wait_time DESC;
-- blocking_session_id > 0 = this session is being blocked by that session

-- ═══ QUERY 2: Cumulative wait stats — what the system spends time waiting for ═══
SELECT TOP 15 wait_type,
       wait_time_ms / 1000.0                              AS total_wait_sec,
       waiting_tasks_count,
       wait_time_ms / NULLIF(waiting_tasks_count, 0)      AS avg_wait_ms
FROM sys.dm_os_wait_stats
WHERE wait_type NOT IN (
    -- WHY EXCLUDE THESE? They are IDLE waits — SQL Server parked threads waiting
    -- for something to do. Including them drowns out the CONTENTION waits.
    'SLEEP_TASK','WAITFOR','LAZYWRITER_SLEEP','SQLTRACE_BUFFER_FLUSH',
    'BROKER_TO_FLUSH','CLR_AUTO_EVENT','FT_IFTS_SCHEDULER_IDLE_WAIT',
    'HADR_WORK_QUEUE','REQUEST_FOR_DEADLOCK_SEARCH','RESOURCE_QUEUE',
    'SERVER_IDLE_CHECK','SNI_HTTP_ACCEPT','SP_SERVER_DIAGNOSTICS_SLEEP',
    'XE_DISPATCHER_WAIT','XE_TIMER_EVENT','CHECKPOINT_QUEUE',
    'DBMIRROR_EVENTS_QUEUE','DISPATCHER_QUEUE_SEMAPHORE')
ORDER BY wait_time_ms DESC;

-- ═══ QUERY 3: Blocking chain — who is blocking whom ═══
SELECT
    r.session_id                 AS blocked_spid,
    r.blocking_session_id        AS blocking_spid,    -- 0 = not blocked
    r.wait_type,
    r.wait_time / 1000.0         AS waited_seconds,
    s.login_name                 AS who_is_blocked,
    s2.login_name                AS who_is_blocking,
    LEFT(t.text, 300)            AS blocked_query,
    LEFT(t2.text, 300)           AS blocking_query
FROM sys.dm_exec_requests r
JOIN sys.dm_exec_sessions s  ON r.session_id          = s.session_id
JOIN sys.dm_exec_sessions s2 ON r.blocking_session_id = s2.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle)             t
CROSS APPLY sys.dm_exec_sql_text(s2.most_recent_sql_handle) t2
WHERE r.blocking_session_id > 0
ORDER BY r.wait_time DESC;
-- HOW TO READ:
-- If blocking_query = "WAITFOR DELAY" → rogue test script holding an open txn
-- If blocking_query is a long UPDATE → normal, wait for it to commit
-- HEAD BLOCKER = session where blocking_session_id = 0 but its spid appears IN other sessions' blocking_session_id

-- ═══ QUERY 4: Top expensive queries by CPU ═══
SELECT TOP 10
    qs.total_worker_time  / qs.execution_count / 1000 AS avg_cpu_ms,
    qs.total_elapsed_time / qs.execution_count / 1000 AS avg_duration_ms,
    qs.total_logical_reads/ qs.execution_count        AS avg_logical_reads,
    qs.total_physical_reads/qs.execution_count        AS avg_physical_reads,
    qs.execution_count,
    qs.last_execution_time,
    LEFT(st.text, 400)                                AS query_text,
    qp.query_plan
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle)   st
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
ORDER BY avg_cpu_ms DESC;  -- Change to avg_physical_reads for disk-heavy queries

-- ═══ QUERY 5: Disk I/O stall per file ═══
SELECT DB_NAME(vfs.database_id) AS db_name,
       mf.type_desc,            -- DATA or LOG
       mf.physical_name,
       vfs.io_stall_read_ms  / NULLIF(vfs.num_of_reads,  0) AS avg_read_stall_ms,
       vfs.io_stall_write_ms / NULLIF(vfs.num_of_writes, 0) AS avg_write_stall_ms,
       -- HOW TO READ: > 20ms = bottleneck. > 50ms = critical.
       -- High read_stall = buffer pool missing pages = add RAM or fix missing index
       -- High write_stall on .ldf = WRITELOG wait = need faster log disk
       vfs.num_of_reads, vfs.num_of_writes
FROM sys.dm_io_virtual_file_stats(NULL, NULL) vfs
JOIN sys.master_files mf ON vfs.database_id = mf.database_id
                         AND vfs.file_id     = mf.file_id
ORDER BY avg_read_stall_ms DESC;
```

### Wait Type Deep-Dive — What to Say for Each
| Wait Type | What It Means | What You Say |
|---|---|---|
| `LCK_M_S/U/X` | Lock contention | *"Reader blocked by writer or writer by writer. Fix: missing index reduces lock duration; RCSI eliminates reader-writer blocking at zero app cost."* |
| `CXPACKET` | Parallelism — threads syncing | *"Parallel query threads waiting on each other. Not always bad. Check CXCONSUMER — if high, one thread is much slower than others (data skew). Fix: raise cost threshold to 50 so trivial queries run serial."* |
| `PAGEIOLATCH_SH` | Page not in buffer pool → disk read | *"RAM miss. Pages being read from disk because they're not cached. Primary fix: add RAM. Secondary fix: fix the missing index causing full scans."* |
| `WRITELOG` | Log disk I/O bottleneck | *"Every commit must flush to .ldf before returning. This is ACID doing its job. Fix: NVMe for the log file. Never reduce durability in banking."* |
| `RESOURCE_SEMAPHORE` | Waiting for memory grant | *"Query needs RAM for sort/hash, can't get it. Caused by poor cardinality estimates — SQL over-reserves memory. Fix: update statistics so estimates are accurate."* |
| `SOS_SCHEDULER_YIELD` | CPU saturation | *"More runnable threads than CPUs. Threads yielding and waiting for CPU time. Optimize top CPU-consuming queries. Check antivirus scanning .mdf files."* |
| `ASYNC_NETWORK_IO` | Client reading results slowly | *"SQL is done, client is slow consuming the resultset. App-side fix — batch smaller results or check network between SQL and app tier."* |

### Execution Plan Reading — What Interviewers Test
```
KEY LOOKUP (expensive — look for this):
  Query used a non-clustered index to find rows, then had to go BACK
  to the clustered index to fetch extra columns not in the index.
  Fix: add the projected columns to the index as INCLUDE columns.
  Before: SELECT OrderID, Amount → needs key lookup for Amount
  After: CREATE INDEX IX ON Orders(CustomerID) INCLUDE(Amount) → no lookup

ESTIMATED vs ACTUAL ROWS (the statistics lie detector):
  Estimated 10 rows | Actual 500,000 rows
  = optimizer was wrong = stale statistics or parameter sniffing
  Say: "This 50,000x disparity tells me the optimizer had bad input data.
        I'd compare statistics last update time vs table modification counter."

SPILL TO TEMPDB (memory grant too small):
  Sort or Hash Match operator with a yellow warning triangle.
  SQL allocated X MB for the operation but needed more → spilled to disk.
  Fix: update statistics → better estimate → right-sized memory grant → no spill.
  Or: add an index that eliminates the sort entirely.

FAT ARROW = many rows. THIN ARROW = few rows.
  Fat arrow early in plan = missing index = scan instead of seek
  Fat arrow late = fine — narrow data early, process less
```

### Missing Indexes, Index Maintenance, Query Store
```sql
-- ═══ Missing indexes — high impact (run this weekly) ═══
SELECT TOP 10
    mig.avg_total_user_cost * mig.avg_user_impact * (mig.user_seeks + mig.user_scans) AS Impact_Score,
    mid.statement         AS table_name,
    mid.equality_columns,
    mid.inequality_columns,
    mid.included_columns,
    mig.user_seeks, mig.user_scans, mig.last_user_seek
FROM sys.dm_db_missing_index_group_stats mig
JOIN sys.dm_db_missing_index_groups g   ON mig.group_id  = g.index_group_id
JOIN sys.dm_db_missing_index_details mid ON g.index_handle = mid.index_handle
ORDER BY Impact_Score DESC;
-- Impact_Score > 100,000 = definitely worth creating. Verify plan after.

-- ═══ Index fragmentation ═══
SELECT OBJECT_NAME(s.object_id) AS TableName, i.name AS IndexName,
       s.avg_fragmentation_in_percent, s.page_count
FROM sys.dm_db_index_physical_stats(DB_ID(), NULL, NULL, NULL, 'SAMPLED') s
JOIN sys.indexes i ON s.object_id = i.object_id AND s.index_id = i.index_id
WHERE s.avg_fragmentation_in_percent > 5 AND s.page_count > 1000
ORDER BY s.avg_fragmentation_in_percent DESC;
-- 5–30%: REORGANIZE (online, low impact, like defrag)
-- >30%: REBUILD WITH (ONLINE=ON, MAXDOP=4) — takes IX lock briefly

-- ═══ RCSI — eliminates reader-writer blocking ═══
ALTER DATABASE [MyDB] SET READ_COMMITTED_SNAPSHOT ON;
-- WHAT: Readers use TempDB row versions instead of taking shared locks.
-- WHY: Without RCSI, a SELECT waits for an UPDATE to commit (shared vs exclusive lock).
--      With RCSI, reader goes to TempDB, reads last committed version. No wait.
-- RESULT: Readers and writers never block each other. Zero application changes.
-- MONITOR: dm_os_performance_counters for 'Version Store Size (KB)' in TempDB.

-- ═══ Query Store — the DBA superpower ═══
-- Find plan regressions (same query, multiple plans, big slowdown):
SELECT q.query_id, qt.query_sql_text,
       COUNT(DISTINCT p.plan_id)  AS plan_count,
       MIN(rs.avg_duration)       AS best_avg_us,
       MAX(rs.avg_duration)       AS worst_avg_us
FROM sys.query_store_query q
JOIN sys.query_store_query_text qt ON q.query_text_id = qt.query_text_id
JOIN sys.query_store_plan p        ON q.query_id      = p.query_id
JOIN sys.query_store_runtime_stats rs ON p.plan_id    = rs.plan_id
GROUP BY q.query_id, qt.query_sql_text
HAVING COUNT(DISTINCT p.plan_id) > 1
   AND MAX(rs.avg_duration) > MIN(rs.avg_duration) * 2
ORDER BY MAX(rs.avg_duration) DESC;

-- Force the GOOD plan — IMMEDIATE effect, zero deployment:
EXEC sys.sp_query_store_force_plan @query_id = 42, @plan_id = 7;
-- WHY THIS IS POWERFUL: You just fixed a production perf issue by setting a flag
--   in a system table. No app release. No DBA downtime. Takes effect on next execution.

-- Automated plan correction (SQL Server 2017+):
ALTER DATABASE [MyDB] SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON);
```

### Deadlock Detection
```sql
-- Read deadlock XML from system_health XEvent (always running — free):
SELECT
    xdr.value('@timestamp','datetime2') AS DeadlockTime,
    xdr.value('(//deadlock/process[@victim]/@loginname)[1]','nvarchar(100)') AS VictimLogin,
    xdr.value('(//deadlock/process[@victim]/inputbuf)[1]','nvarchar(max)')   AS VictimQuery,
    xdr.value('(//deadlock/process[not(@victim)]/@loginname)[1]','nvarchar(100)') AS WinnerLogin,
    xdr.value('(//deadlock/process[not(@victim)]/inputbuf)[1]','nvarchar(max)')   AS WinnerQuery
FROM (SELECT CAST(target_data AS XML) AS td
      FROM sys.dm_xe_session_targets xt
      JOIN sys.dm_xe_sessions xs ON xs.address = xt.event_session_address
      WHERE xs.name='system_health' AND xt.target_name='ring_buffer') D
CROSS APPLY td.nodes('//RingBufferTarget/event[@name="xml_deadlock_report"]') AS X(xdr)
ORDER BY DeadlockTime DESC;

-- WHAT A DEADLOCK IS:
-- Session A holds lock on TableX, wants TableY → waits
-- Session B holds lock on TableY, wants TableX → waits
-- Neither can proceed. SQL kills one (victim, error 1205). Other proceeds.

-- THE FIX HIERARCHY:
-- 1. Consistent lock order: ALL txns that touch TableA+TableB always lock A first
-- 2. RCSI: readers don't take shared locks → can't deadlock with writers
-- 3. Shorter transactions: hold locks for less time
-- 4. Covering indexes: fewer page locks acquired per query
```

### Configuration
```sql
-- MAXDOP: max CPU threads per query for OLTP
-- Rule: max cores per NUMA node, typically 4–8
EXEC sp_configure 'max degree of parallelism', 4;
-- Cost Threshold: minimum cost before parallelism is considered
-- Default is 5 (far too low — nearly every query goes parallel)
-- OLTP best practice: 40–50
EXEC sp_configure 'cost threshold for parallelism', 50;
RECONFIGURE WITH OVERRIDE;

-- Memory (leave 10% of RAM for OS, minimum 4GB for OS):
EXEC sp_configure 'max server memory (MB)', 112640; -- For 128GB server
RECONFIGURE;
```

## 🔴 INTERVIEW Q&A — Performance Tuning

**Q: Query suddenly 10x slower — same data, same server. Walk me through it.**
> *"My process: 1) dm_exec_requests — is it blocked right now? If yes, kill head blocker after confirming safety. 2) Query Store — did the execution plan change? When? What triggered recompilation? 3) dm_os_wait_stats — what resource is it waiting for? The wait type tells me which layer to investigate. 4) Estimated vs actual rows in the plan — stale statistics? Parameter sniffing? 5) dm_io_virtual_file_stats — is disk I/O stall elevated? The fix sequence: unblock → update stats → force good plan via Query Store (no deployment) → fix index if root cause is structural."*

**Q: CXPACKET is your top wait. Is that a problem?**
> *"Not automatically. CXPACKET just means parallel queries. The real signal is CXCONSUMER in SQL 2017+. High CXCONSUMER means one parallel thread is significantly slower than the others — data skew. In that case, parallelism is hurting rather than helping. I'd raise the cost threshold from 5 to 50 so small queries don't go parallel, check MAXDOP per database, and look at whether the skewed data distribution can be fixed with better statistics or partitioning."*

**Q: What is RCSI and when would you enable it?**
> *"RCSI shifts SQL Server's readers from shared locks to TempDB row versions. Without it, readers wait for writers and writers wait for readers — classic OLTP blocking. With it: readers never take locks on live rows, so they never contend with writers. I'd enable it when LCK_M_S or LCK_M_U dominate the wait stats and the blocking chain shows read-write contention. Single ALTER DATABASE, no application changes, effect is immediate. I monitor TempDB version store size afterward — long-running read transactions can hold old versions open and inflate TempDB."*

---

# 🌄 MORNING BLOCK 2

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §4 — STORED PROCEDURES (High JD Priority)
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔵 WHAT
Stored procedures are pre-compiled T-SQL objects. As a DBA, you diagnose, write, optimise, and secure them. They are not just for developers.

## 🟡 WHY — Plan Cache and Why SPs Help
```
WITHOUT plan caching: Every query = Parse + Optimize + Execute.
Optimization can take 100ms–5 seconds for complex queries.
A query running 10,000 times/second × 100ms optimization = impossible.

WITH plan cache: Parse + Optimize happen ONCE. Execute happens 10,000x/sec.

WHY SPs are better than ad-hoc queries for plan cache:
  Ad-hoc: "SELECT * FROM Orders WHERE CustomerID = 42" -- literal value = unique hash
  Ad-hoc: "SELECT * FROM Orders WHERE CustomerID = 99" -- DIFFERENT hash → new plan!
  = Plan cache pollution: thousands of single-use plans wasting buffer pool RAM.

  Stored Procedure:
  EXEC usp_GetOrders @CustID = 42   -- parameterised
  EXEC usp_GetOrders @CustID = 99   -- SAME plan reused ← this is the efficiency
```

## 🟢 THE GOLD STANDARD SP TEMPLATE (With Explanations)
```sql
CREATE OR ALTER PROCEDURE dbo.usp_TransferFunds
    @FromAccount  INT,
    @ToAccount    INT,
    @Amount       DECIMAL(18, 4),
    @TransactionID UNIQUEIDENTIFIER OUTPUT
AS
BEGIN
    SET NOCOUNT ON;
    -- WHY: Suppresses "N rows affected" TDS messages after each DML statement.
    -- Each such message = a round-trip to the client. In a loop of 10K inserts,
    -- this saves 10,000 unnecessary network packets.

    SET XACT_ABORT ON;
    -- WHY THIS IS NON-NEGOTIABLE IN BANKING:
    -- Without it: if an UPDATE inside a transaction fails, ONLY that UPDATE rolls back.
    -- The transaction remains OPEN with its other changes still pending.
    -- $1000 debited from account A. Credit to account B fails. Without XACT_ABORT:
    --   debit is still in the transaction, waiting. Data = temporarily inconsistent.
    -- With XACT_ABORT ON: ANY runtime error → ENTIRE transaction rolls back immediately.
    -- Account A balance = unchanged. Account B balance = unchanged. No partial state.

    IF @Amount <= 0
        THROW 50001, 'Transfer amount must be positive.', 1;
    IF @FromAccount = @ToAccount
        THROW 50002, 'Source and destination must differ.', 1;
    -- WHY validate before BEGIN TRANSACTION: opens no lock, no resource consumed,
    -- fast rejection of invalid inputs before touching any data.

    BEGIN TRY
        BEGIN TRANSACTION;

            IF (SELECT Balance FROM dbo.Accounts WHERE AccountID = @FromAccount) < @Amount
                THROW 50003, 'Insufficient funds.', 1;

            UPDATE dbo.Accounts SET Balance = Balance - @Amount WHERE AccountID = @FromAccount;
            UPDATE dbo.Accounts SET Balance = Balance + @Amount WHERE AccountID = @ToAccount;

            SET @TransactionID = NEWID();
            INSERT INTO dbo.TransactionLog(TransactionID, FromAccount, ToAccount, Amount, TransactionTime)
            VALUES (@TransactionID, @FromAccount, @ToAccount, @Amount, SYSUTCDATETIME());

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
        -- WHY CHECK @@TRANCOUNT: Calling ROLLBACK when there's no open transaction
        -- raises error 3903 — a secondary error that masks the original error.
        -- @@TRANCOUNT = 0 if XACT_ABORT already rolled it back.

        INSERT INTO dbo.ErrorLog(ErrorNumber, ErrorSeverity, ErrorState,
                                 ErrorProcedure, ErrorLine, ErrorMessage, ErrorTime)
        SELECT ERROR_NUMBER(), ERROR_SEVERITY(), ERROR_STATE(),
               ERROR_PROCEDURE(), ERROR_LINE(), ERROR_MESSAGE(), SYSUTCDATETIME();

        THROW; -- Re-raise original error to caller (not RAISERROR — THROW preserves error number)
    END CATCH;
END;
```

## 🟡 WHY — Parameter Sniffing (The Full Story)
```
Step 1: First call: EXEC usp_GetOrders @CustID = 1
        CustomerID 1 = VIP customer → 500,000 orders in the table
        Optimizer: "500K rows → clustered index scan is efficient" → plan cached.

Step 2: Next call: EXEC usp_GetOrders @CustID = 99999
        CustomerID 99999 = new customer → 3 orders
        Optimizer uses the CACHED plan (scan) → full table scan to return 3 rows.
        Milliseconds become minutes.

The "sniff" = SQL compiled for first parameter value, that plan is wrong for all others.
Signature: SP runs fast from SSMS (fresh compilation) but slow from app (cached plan).
```

## 🟢 PARAMETER SNIFFING — FIXES WITH EXPLANATIONS
```sql
-- ═══ FIX 1: OPTIMIZE FOR UNKNOWN ═══
CREATE OR ALTER PROCEDURE dbo.usp_GetOrders @CustID INT AS
BEGIN
    SELECT * FROM Orders WHERE CustomerID = @CustID
    OPTION (OPTIMIZE FOR (@CustID UNKNOWN));
    -- WHAT: "Don't use the sniffed value. Use the AVERAGE column density instead."
    -- RESULT: A plan optimised for the typical customer, not the VIP edge case.
    -- BEST WHEN: No single parameter value dominates; workload is varied.
END;

-- ═══ FIX 2: Local variable trick ═══
CREATE OR ALTER PROCEDURE dbo.usp_GetOrders @CustID INT AS
BEGIN
    DECLARE @LocalCustID INT = @CustID;
    -- The optimizer doesn't know @LocalCustID's value at compile time.
    -- It breaks the sniffing because the variable's value isn't in statistics.
    SELECT * FROM Orders WHERE CustomerID = @LocalCustID;
END;

-- ═══ FIX 3: Query Store plan forcing (BEST FIX — no deployment ever) ═══
-- Step 1: Find the query and its plans in Query Store
SELECT q.query_id, qt.query_sql_text,
       p.plan_id, p.is_forced_plan,
       rs.avg_duration / 1000.0 AS avg_ms,
       rs.count_executions,
       p.query_plan              -- inspect XML to confirm seek vs scan
FROM sys.query_store_query q
JOIN sys.query_store_query_text qt ON q.query_text_id = qt.query_text_id
JOIN sys.query_store_plan p        ON q.query_id = p.query_id
JOIN sys.query_store_runtime_stats rs ON p.plan_id = rs.plan_id
WHERE qt.query_sql_text LIKE '%GetOrders%'
ORDER BY rs.avg_duration DESC;

-- Step 2: Force the GOOD plan — takes effect on the NEXT execution
EXEC sys.sp_query_store_force_plan @query_id = 1047, @plan_id = 2891;
-- WHY THIS IS THE DBA SUPERPOWER: Fixed a production performance crisis by
-- updating a flag in a system table. Zero application release. Zero DBA downtime.

-- ═══ FIX 4: OPTIMIZE FOR specific value ═══
OPTION (OPTIMIZE FOR (@CustID = 42));  -- Always use plan optimal for CustomerID=42
-- Use when: one dominant value represents most workload

-- ═══ FIX 5: WITH RECOMPILE (expensive — avoid unless necessary) ═══
CREATE OR ALTER PROCEDURE dbo.usp_GetOrders @CustID INT WITH RECOMPILE AS ...
-- Compiles fresh EVERY call. No sniffing. High CPU cost on busy SPs.
```

## Temp Tables vs Table Variables
```sql
-- WHY this matters: both look similar but the optimizer treats them VERY differently.

-- #TempTable: has REAL statistics → optimizer knows actual row counts
CREATE TABLE #Orders (CustomerID INT, Amount DECIMAL(18,2));
CREATE INDEX IX ON #Orders(CustomerID);  -- Can add explicit indexes
INSERT INTO #Orders SELECT CustomerID, Amount FROM dbo.Orders WHERE ...;
-- After insert: optimizer knows "#Orders has ~10,000 rows" → correct plan estimations

-- @TableVariable: optimizer ALWAYS assumes 1 row (even if there are 1 million)
DECLARE @Orders TABLE (CustomerID INT PRIMARY KEY, Amount DECIMAL(18,2));
-- Every query joining to @Orders assumes exactly 1 row → wrong plan if data is large
-- Use ONLY for tiny sets (< 100–200 rows)
```

| Feature | `#TempTable` | `@TableVariable` |
|---|---|---|
| Real statistics | ✅ Correct row estimates | ❌ Always assumes 1 row |
| Explicit indexes | ✅ Yes | ❌ Only inline (PK/UNIQUE) |
| Participates in transactions | ✅ Yes | ❌ No (independent of txn) |
| **Best for** | Large datasets | Tiny lookup sets |

## SP Performance Monitoring
```sql
-- Worst SPs by average duration
SELECT TOP 20
    OBJECT_SCHEMA_NAME(ps.object_id) + '.' + OBJECT_NAME(ps.object_id) AS SP_Name,
    ps.execution_count,
    ps.total_elapsed_time  / ps.execution_count / 1000 AS avg_duration_ms,
    ps.total_worker_time   / ps.execution_count / 1000 AS avg_cpu_ms,
    ps.total_logical_reads / ps.execution_count        AS avg_logical_reads,
    ps.cached_time AS plan_cached_since   -- When was plan compiled? Stale plan?
FROM sys.dm_exec_procedure_stats ps
WHERE OBJECT_NAME(ps.object_id) IS NOT NULL
ORDER BY avg_duration_ms DESC;
-- If avg_duration spikes but avg_cpu stays low → probably blocking or I/O
-- If avg_cpu spikes → plan regressed to a scan, or parameter sniffing
```

## Dynamic SQL — Safe Pattern
```sql
-- UNSAFE (SQL injection risk):
EXEC('SELECT * FROM ' + @TableName);  -- @TableName = '; DROP TABLE Orders--' → disaster

-- SAFE (parameterised via sp_executesql):
DECLARE @sql NVARCHAR(MAX);
SET @sql = N'SELECT * FROM dbo.Orders WHERE CustomerID = @cid AND OrderDate >= @sd';
EXEC sp_executesql @sql,
    N'@cid INT, @sd DATE',   -- Parameter types (3rd arg onwards = values)
    @cid = @CustomerID, @sd = @StartDate;
-- WHY: Parameters are passed SEPARATELY from SQL text.
--      They can never be interpreted as SQL code. Injection impossible.
-- BONUS: sp_executesql enables plan cache re-use (same SQL shape = same plan).

-- For dynamic table names: use QUOTENAME to prevent identifier injection
SET @sql = N'SELECT * FROM ' + QUOTENAME(@TableName);
-- QUOTENAME wraps in [brackets], escaping any SQL-meaningful characters.
```

## 🔴 INTERVIEW Q&A — Stored Procedures

**Q: SP running 50ms yesterday, 8 seconds today. Same data. What do you do?**
> *"First: dm_exec_procedure_stats gives me the avg_duration jump and the plan_handle. I then go to Query Store — did the plan change? When? Usually it's triggered by a statistics update changing cardinality estimates or an index rebuild resetting the plan. If Query Store shows a plan regression (two plans, the new one is slow), I force the old good plan immediately — sp_query_store_force_plan — zero deployment, instant fix. Then I find the root cause: usually the new plan chose a different index because statistics were updated and the optimizer made a different (wrong) choice. Permanent fix: covering index or a query hint, but the Query Store force buys time for the proper fix."*

**Q: Why is XACT_ABORT ON non-negotiable in financial SPs?**
> *"Without it, if one statement inside a BEGIN TRANSACTION fails, only that statement rolls back — the transaction stays open with other statements' changes still pending. In a funds transfer: debit succeeds, credit fails. Without XACT_ABORT: debit is still in the open transaction. If the caller doesn't check @@ERROR correctly, they might COMMIT — creating a $1000 hole. With XACT_ABORT ON: any runtime error immediately rolls back the entire transaction automatically. No partial state is possible. This is what ACID atomicity requires, and in banking it's not optional."*

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §5 — BACKUP & RESTORE
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Recovery Models
| Model | Log Backup | Point-in-Time | Log Auto-Truncate |
|---|---|---|---|
| **Full** | Required | ✅ Yes | After log backup |
| **Simple** | No | ❌ No | At CHECKPOINT |

> **Critical:** Switching FULL → SIMPLE **breaks the log backup chain**. You can't do point-in-time restore until you take a new full backup.

## Why the LSN chain matters
```
Full backup → Diff backup → Log1 → Log2 → Log3 → Target time
                                                        ↑
LSN (Log Sequence Number) is SQL Server's internal counter for every log record.
Backups must form an unbroken LSN chain. If any log backup is missing
from the sequence, the chain is broken and you cannot restore past that point.
This is why log backups must be taken continuously and stored reliably.
```

## Point-in-Time Restore Sequence
```sql
-- Step 1: Full backup (NORECOVERY = keep in Restoring state, more backups coming)
RESTORE DATABASE [MyDB] FROM DISK='E:\Backups\Full.bak'
WITH NORECOVERY, STATS=10;

-- Step 2: Differential (skip if no differential)
RESTORE DATABASE [MyDB] FROM DISK='E:\Backups\Diff.bak'
WITH NORECOVERY;

-- Step 3: Log backups in SEQUENCE (NORECOVERY on all but last)
RESTORE LOG [MyDB] FROM DISK='E:\Backups\Log_0000.bak' WITH NORECOVERY;
RESTORE LOG [MyDB] FROM DISK='E:\Backups\Log_0015.bak' WITH NORECOVERY;
RESTORE LOG [MyDB] FROM DISK='E:\Backups\Log_0030.bak' WITH NORECOVERY;

-- Step 4: Final log with RECOVERY (rolls back uncommitted txns, brings DB ONLINE)
RESTORE LOG [MyDB] FROM DISK='E:\Backups\Log_0045.bak'
WITH RECOVERY,
     STOPAT = '2026-04-22 00:43:00'; -- exact point-in-time
```

## Why Log File Grows (and exactly what to do)
```sql
SELECT name, log_reuse_wait_desc FROM sys.databases WHERE name = 'MyDB';
```
| `log_reuse_wait_desc` | Root Cause | Immediate Fix |
|---|---|---|
| `ACTIVE_TRANSACTION` | Open transaction not committed | `DBCC OPENTRAN` → identify → commit or kill |
| `LOG_BACKUP` | Log backup not running | `BACKUP LOG [MyDB] TO DISK='...'` now |
| `AVAILABILITY_REPLICA` | Secondary redo queue far behind | Check redo queue; fix secondary disk I/O |
| `REPLICATION` | Distribution agent behind | Fix agent; `sp_removedbreplication` as last resort |

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §6 — SECURITY
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Security Layers — Know the Difference
| Feature | What It Protects | SQL Sees Plaintext? |
|---|---|---|
| **TDE** | Files at rest (disk/backup theft) | ✅ Yes — transparent to queries |
| **Always Encrypted** | Client-side encryption (PCI, SSN) | ❌ No — SQL never sees plaintext |
| **Dynamic Data Masking** | Display masking only (dev/test) | ✅ Yes — real data still stored |
| **Row-Level Security** | Row-level filtering per user | N/A — predicate function filters |

## RCSI vs Snapshot Isolation
| Feature | RCSI | Snapshot Isolation |
|---|---|---|
| Scope | Database-wide | Per session (`SET TRANSACTION ISOLATION LEVEL SNAPSHOT`) |
| App change needed? | ❌ No | ✅ Yes |
| Use case | OLTP — eliminate reader blocking | Reporting — consistent read snapshot |

```sql
-- Enable RCSI (brief schema lock — schedule off-peak)
ALTER DATABASE [MyDB] SET READ_COMMITTED_SNAPSHOT ON;

-- Verify
SELECT name, is_read_committed_snapshot_on FROM sys.databases WHERE name='MyDB';

-- Monitor version store size (TempDB growth from RCSI):
SELECT cntr_value AS VersionStoreSizeKB
FROM sys.dm_os_performance_counters
WHERE counter_name = 'Version Store Size (KB)' AND object_name LIKE '%Databases%';
```

---

# ☀️ AFTERNOON BLOCK 1

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §7 — LINUX FOR DBAs
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔵 WHAT
SQL Server 2017+ runs natively on Linux. PostgreSQL and MySQL are primarily Linux platforms. All automation agents (Promtail, Telegraf, Ansible) run on Linux. You cannot manage a modern DB fleet without Linux skills.

## 🟡 WHY — Key Differences: SQL Server on Linux vs Windows
| Feature | Windows | Linux |
|---|---|---|
| Config | SQL Server Configuration Manager | `/var/opt/mssql/mssql.conf` |
| Error log | ERRORLOG in instance dir | `/var/opt/mssql/log/errorlog` |
| Service control | `services.msc` / `net start` | `systemctl start mssql-server` |
| Service logs | Event Viewer | `journalctl -u mssql-server` |
| Agent log | SSMS Agent > Error Log | `/var/opt/mssql/log/sqlagent.out` |

## 🟢 SERVICE MANAGEMENT — With Explanations
```bash
# ═══ Check if SQL Server is running and WHY if not ═══
systemctl status mssql-server
# Output shows: Active: active (running) / failed
# "Main PID" shows the process ID
# "Status" line shows SQL Server's own startup message
# Any error here is your FIRST clue before looking at the SQL log

# Follow service logs live (like tail -f for the service):
journalctl -u mssql-server -f
# WHY journalctl matters: SQL Server crashes, OOM kills, permission errors —
# these show in journalctl BEFORE they appear in the SQL error log,
# because SQL needs to START before it can write its own log.

# Common messages to know:
# "OOM killer" → Linux killed SQL because RAM was exhausted
# "core dumped" → SQL Server assertion — collect the .mdmp for Microsoft PSS
# "permission denied" → File ownership wrong → SQL can't write data files
# "Address already in use" → Port 1433 already occupied

# Time-windowed log (e.g., during an incident at 2 AM):
journalctl -u mssql-server --since "2026-04-22 01:50:00" --until "2026-04-22 02:10:00"
```

## 🟢 DISK and I/O — The DBA's Most Important Linux Commands
```bash
# ═══ iostat — THE most important I/O diagnostic tool ═══
iostat -xz 2 5
# -x = extended output (all important columns)
# -z = hide devices with zero activity
# 2 = sample every 2 seconds | 5 = 5 samples

# HOW TO READ THE OUTPUT:
# Device    r/s    w/s    await  r_await  w_await  %util
# sdb       450    200    12.4    8.1      21.3     85.2
#
# %util   = % time device was busy.
#            >90% = SATURATED → I/O is queuing → query latency climbs
#            <70% = headroom
# await   = Average milliseconds per I/O operation (most important single number)
#            NVMe SSD: <1ms excellent
#            SATA SSD: <5ms good, <10ms acceptable
#            >20ms for database files = investigate immediately
# r_await = Read-specific await → high = buffer pool reads = need more RAM
# w_await = Write-specific await → high = log write bottleneck = WRITELOG waits
#
# CONNECTING SQL WAITS TO iostat:
# PAGEIOLATCH_SH (SQL) → r_await high (iostat) → buffer pool miss → add RAM
# WRITELOG (SQL) → w_await high on .ldf volume → log disk bottleneck

# ═══ Who is doing the I/O? ═══
iotop -o       # -o = only show processes WITH active I/O; updates every 2s
# Find "sqlservr" or "postgres" to confirm it's your DB consuming disk

# ═══ Disk space ═══
df -h                                  # All filesystems with human-readable sizes
df -i                                  # Inode usage (can be "full" even with free space)
du -sh /var/opt/mssql/data/            # Size of SQL data directory

# ═══ Memory ═══
free -h                                # RAM and swap totals

# ═══ Is SQL listening on port 1433? ═══
ss -tlnp | grep 1433   # ss = modern netstat replacement
# Output should show: LISTEN 0 128 *:1433

# ═══ Log analysis ═══
tail -f /var/opt/mssql/log/errorlog          # Live error log follow
grep -i "error\|failed\|corrupt" /var/opt/mssql/log/errorlog | tail -50

# ═══ File Permission Fix (SQL won't start after copy from Windows) ═══
ls -la /var/opt/mssql/
# drwxr-x--- 2 mssql mssql ... data   ← Correct
# drwxr-x--- 2 root  root  ... data   ← WRONG → SQL can't write → won't start
chown -R mssql:mssql /var/opt/mssql/
chmod 700 /var/opt/mssql/data/
```

## 🔴 INTERVIEW Q&A — Linux

**Q: SQL Server won't start on Linux after a reboot. How do you troubleshoot?**
> *"I go in layers. First: systemctl status mssql-server — is it 'failed' or 'activating'? If failed, the exit code tells me a lot. Second: journalctl -u mssql-server -n 200 — this shows what systemd captured including OOM kills, crash signals, startup errors before SQL wrote its own logs. Third: df -h — is the disk full? SQL won't start if the data volume has zero free space. Fourth: ls -la /var/opt/mssql/data — is the directory owned by mssql? If it's owned by root — which happens after copying files from Windows — SQL can't write to it and refuses to start. Fix is chown -R mssql:mssql. Fifth: the errorlog itself if SQL got far enough to write it."*

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §8 — SHELL & PYTHON AUTOMATION
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔵 WHAT
Scripts that run as cron jobs, SQL Agent jobs, or CI pipeline steps to automate health checks, alerting, and fleet monitoring.

## 🟡 WHY — Golden Rules for Production Scripts
```bash
set -euo pipefail
# -e = exit ON ANY error (not just explicit exit codes)
# -u = treat unset variables as errors (catches typos in variable names)
# -o pipefail = if any command in a pipe fails, the pipe fails
# WHY: Without these, a script can silently continue after a failure.
#      In a backup script: if the backup command fails silently,
#      the script keeps running, logs "success", and your backup is empty.

# Credentials: ALWAYS from environment, NEVER hardcoded
SQL_PASS="${SQL_PASS:?ERROR: SQL_PASS must be set}"
# :?ERROR → if SQL_PASS is not set, script exits with the message
# No hardcoded passwords = safe to commit to Git
```

## 🟢 PRODUCTION HEALTH CHECK SCRIPT
```bash
#!/bin/bash
set -euo pipefail

SQL_SERVER="${SQL_SERVER:-sql-server-01}"
SQL_USER="${SQL_USER:?ERROR: SQL_USER must be set}"
SQL_PASS="${SQL_PASS:?ERROR: SQL_PASS must be set}"
LOG_DIR="/var/log/dba"
ALERT_EMAIL="dba@company.com"

timestamp() { date '+%Y-%m-%d %H:%M:%S'; }
log_info()  { echo "[$(timestamp)] INFO  $1" | tee -a "${LOG_DIR}/health.log"; }
log_error() { echo "[$(timestamp)] ERROR $1" | tee -a "${LOG_DIR}/health.log" >&2; }
send_alert() { echo "$2" | mail -s "$1" "$ALERT_EMAIL"; }

run_sql() {
    sqlcmd -S "$SQL_SERVER" -U "$SQL_USER" -P "$SQL_PASS" \
           -Q "$1" -h -1 -W 2>/dev/null | tr -d '[:space:]'
}

check_ag_health() {
    local bad
    bad=$(run_sql "
        SET NOCOUNT ON;
        SELECT COUNT(*) FROM sys.dm_hadr_availability_replica_states
        WHERE synchronization_state_desc <> 'SYNCHRONIZED'
           OR connected_state_desc = 'DISCONNECTED';")
    if [[ "${bad:-0}" -gt 0 ]]; then
        log_error "AG issue: $bad replica(s) not healthy on $SQL_SERVER"
        send_alert "[P2 ALERT] AG Health Issue on $SQL_SERVER" "AG replicas not SYNCHRONIZED"
    else
        log_info "AG health OK"
    fi
}

check_disk_space() {
    local pct
    pct=$(df -h /var/opt/mssql/data | awk 'NR==2 {gsub(/%/,""); print $5}')
    if [[ "$pct" -gt 85 ]]; then
        send_alert "[P2 ALERT] Disk ${pct}% on $SQL_SERVER" "Data disk critical"
    fi
    log_info "Data disk at ${pct}%"
}

mkdir -p "$LOG_DIR"
log_info "=== Health check starting ==="
check_ag_health
check_disk_space
log_info "=== Health check complete ==="
```

## 🟢 PYTHON FLEET MONITOR — Key Pattern
```python
"""
Connects to multiple SQL Servers in parallel, collects metrics, pushes to Splunk HEC.
Key design decisions explained below.
"""
import pyodbc, requests, json, os, logging
import concurrent.futures
from datetime import datetime

# ─── Why concurrent.futures? ──────────────────────────────────────────────────
# Checking 50 SQL Servers sequentially = 50 × 10s timeout = 500 seconds worst case.
# With ThreadPoolExecutor(max_workers=10): 50 servers in ~5 batches = ~50 seconds.
# ThreadPoolExecutor is safe here because we're doing I/O (network + SQL queries),
# not CPU-heavy work. For CPU work, use ProcessPoolExecutor.

def get_sql_conn(server: str) -> pyodbc.Connection:
    conn_str = (
        f"DRIVER={{ODBC Driver 17 for SQL Server}};"
        f"SERVER={server};DATABASE=master;"
        f"UID={os.environ['SQL_MON_USER']};PWD={os.environ['SQL_MON_PASS']};"
        f"Connection Timeout=10;"   # Don't wait forever for a dead server
    )
    return pyodbc.connect(conn_str, timeout=10)

def send_to_splunk(events: list, sourcetype: str):
    # WHY HEC over Universal Forwarder?
    # UF monitors FILE SYSTEM log files. For custom structured metrics from code,
    # HEC lets us push JSON directly — already has fields, no regex extraction needed.
    payload = '\n'.join(
        json.dumps({"sourcetype": sourcetype, "index": "sql_health",
                    "time": datetime.utcnow().timestamp(), "event": e})
        for e in events
    )
    requests.post(
        os.environ['SPLUNK_HEC_URL'],
        headers={"Authorization": f"Splunk {os.environ['SPLUNK_HEC_TOKEN']}"},
        data=payload, verify=False, timeout=10
    ).raise_for_status()

def check_one_server(server: str) -> dict:
    result = {"server": server, "status": "OK", "alerts": []}
    try:
        conn = get_sql_conn(server)
        # [AG health, waits, PLE queries here — see §1 DMVs]
        conn.close()
    except Exception as e:
        result["status"] = "ERROR"
        result["error"] = str(e)
    return result

def run_fleet_check(servers: list):
    with concurrent.futures.ThreadPoolExecutor(max_workers=10) as pool:
        results = list(pool.map(check_one_server, servers))
    send_to_splunk(results, "dba:sql:fleet_summary")
    return results
```

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §9 — ANSIBLE
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔵 WHAT
Agentless automation tool. Connects via SSH (Linux) or WinRM (Windows). Uses YAML playbooks. No agents to install on target servers.

## 🟡 WHY — Ansible Over Pure Bash Scripts

**The problem with Bash for config management:**
```bash
# A Bash script to set max server memory:
sqlcmd -S $SERVER -Q "EXEC sp_configure 'max server memory', 114688; RECONFIGURE;"
# Problems:
# 1. NOT IDEMPOTENT: runs every time even if setting is already correct
# 2. No dry-run: can't see what it would do before doing it
# 3. No inventory: must write your own loop over server lists
# 4. No parallel execution with safety controls
# 5. No audit trail of changes
```

**The Ansible solution:**
```yaml
# Same task in Ansible — solves every problem above:
- name: Set max server memory
  ansible.windows.win_shell: |
    Invoke-Sqlcmd -ServerInstance "." -Query "
      IF (SELECT value_in_use FROM sys.configurations
          WHERE name='max server memory (MB)') <> {{ max_memory_mb }}
      BEGIN
        EXEC sp_configure 'max server memory (MB)', {{ max_memory_mb }};
        RECONFIGURE;
        PRINT 'Changed';
      END ELSE PRINT 'No change needed';"
  register: result
  changed_when: "'Changed' in result.stdout"
# ✅ Idempotent: only acts if value differs from desired state
# ✅ --check --diff: dry run shows what WOULD change
# ✅ Inventory: [sql_servers] group drives which hosts run this
# ✅ Audit trail: Git history of every playbook
```

## 🟡 WHY — Idempotency Is the Core Principle
```yaml
# Good (idempotent):
- name: Ensure PostgreSQL is running
  ansible.builtin.systemd:
    name: postgresql
    state: started    # "Make it started" — does nothing if already running
    enabled: true

# Bad (NOT idempotent):
- name: Start PostgreSQL
  ansible.builtin.shell: systemctl start postgresql
  # If already running → returns error or warning → not safe to re-run

# WHY IDEMPOTENCY MATTERS:
# Config drift detection runs playbooks DAILY.
# CI/CD pipelines run playbooks on every merge.
# A non-idempotent playbook restarts services every day → unnecessary disruption.
```

## 🟡 WHY — `serial: 1` Is Mandatory for DB Changes
```yaml
# WITHOUT serial: 1 (DANGEROUS for database changes):
# Ansible applies tasks to ALL hosts SIMULTANEOUSLY.
# Schema migration → all 3 servers get ALTER TABLE at the same time.
# Server 2 fails mid-migration while Server 3 already succeeded → schema inconsistency.

# WITH serial: 1:
- name: Deploy Schema Migration
  hosts: sql_servers
  serial: 1   # ← Process ONE server completely before touching the next
  tasks:
    - name: Apply migration
      shell: sqlcmd -S localhost -d "{{ target_db }}" -i /tmp/migration.sql -b
    - name: Validate migration
      shell: sqlcmd -S localhost -Q "SELECT TOP 1 version FROM dbo.SchemaVersion ORDER BY id DESC"
      register: version
    - name: Fail and stop if validation fails
      fail:
        msg: "Migration failed on {{ inventory_hostname }}!"
      when: expected_version not in version.stdout
# If Server 1 fails validation → Ansible stops. Server 2 never touched.
```

## 🟢 KEY PLAYBOOK PATTERNS
```yaml
---
# ═══ PostgreSQL Health Check Playbook ═══
- name: "PostgreSQL Fleet Health Check"
  hosts: pg_servers
  gather_facts: yes          # Collect OS info (RAM, CPU count, hostname)
  become: yes                # sudo
  become_user: postgres      # sudo to postgres user specifically

  vars:
    dead_tuple_threshold: 1000000    # Alert if table has > 1M dead tuples
    lag_threshold_mb: 100

  vars_files:
    - vars/vault.yml          # Ansible Vault encrypted secrets

  tasks:
    - name: "Check service is active"
      ansible.builtin.systemd:
        name: postgresql
      register: svc_status

    - name: "Alert if PostgreSQL is DOWN"
      ansible.builtin.fail:
        msg: "ALERT: PostgreSQL DOWN on {{ inventory_hostname }}"
      when: svc_status.status.ActiveState != 'active'

    - name: "Get dead tuple counts"
      ansible.builtin.shell: |
        psql -At -c "SELECT tablename, n_dead_tup FROM pg_stat_user_tables
                     WHERE n_dead_tup > {{ dead_tuple_threshold }}
                     ORDER BY n_dead_tup DESC LIMIT 5;"
      register: dead_tuples
      changed_when: false    # Read-only query — don't mark as 'changed'

    - name: "Report dead tuples"
      ansible.builtin.debug:
        msg: "Dead tuples on {{ inventory_hostname }}: {{ dead_tuples.stdout_lines }}"

  handlers:
    - name: "Reload PostgreSQL config"
      ansible.builtin.shell: psql -c "SELECT pg_reload_conf();"
      # Handlers only run when NOTIFIED by a task with 'notify: Reload PostgreSQL config'
```

## Key Ansible Commands
```bash
# ALWAYS dry-run first before any DB change:
ansible-playbook -i inventory/production.ini playbooks/maintenance.yml --check --diff

# Run on one specific host:
ansible-playbook playbooks/health_check.yml --limit pg-server-01

# Override variable at runtime:
ansible-playbook playbooks/sql_harden.yml -e "maxdop=8 cost_threshold=50"

# Ansible Vault — encrypt secrets file:
ansible-vault create vars/secrets.yml     # Create encrypted file
ansible-vault edit   vars/secrets.yml     # Edit it
ansible-playbook playbook.yml --ask-vault-pass   # Prompt for password

# Ad-hoc commands (quick one-off tasks):
ansible pg_servers -m shell -a "df -h /var/lib/postgresql"
ansible all -m ping                        # Test connectivity
```

## 🔴 INTERVIEW Q&A — Ansible

**Q: Give me 3 real DBA use cases for Ansible.**
> *"First: PostgreSQL config enforcement — I have a playbook that runs daily via CI against all PostgreSQL servers. It checks shared_buffers, max_connections, autovacuum settings against a variable file. If anything drifts — a DBA manually changed something — the playbook detects it, corrects it, and the Git commit shows what changed and who triggered it. Config drift eliminated.*
>
> *Second: SQL Server best-practice hardening — all new instances get: MAXDOP, cost threshold, max server memory, Query Store enabled on all user databases, 'optimize for ad hoc workloads' — all via a single playbook. Consistent from day 1.*
>
> *Third: Schema deployments — the playbook copies the SQL migration file, runs it with sqlcmd -b so SQL errors cause the playbook to fail, validates the schema version table, and only moves to the next server if validation passes. serial: 1 ensures one server at a time. Rollback is possible per-server."*

---

# 🌇 AFTERNOON BLOCK 2

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §10 — GRAFANA + TELEGRAF
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔵 WHAT
Grafana is the dashboarding and alerting layer. Telegraf is the metrics-collection agent. Telegraf collects SQL Server/PostgreSQL/MySQL metrics and writes to InfluxDB; Grafana queries InfluxDB and visualises.

## Architecture
```
SQL Server / PostgreSQL / MySQL
      ↓ (Telegraf input plugins)
Telegraf Agent (inputs.sqlserver, inputs.postgresql)
      ↓
InfluxDB (time-series database)
      ↓
Grafana (dashboards + alerts + alert channels)
      ↓ (when threshold breached)
Email, PagerDuty, Slack, OpsGenie
```

## Telegraf Config for SQL Server
```toml
[[inputs.sqlserver]]
  servers = ["Server=sql-01;Port=1433;User Id=telegraf_mon;Password=${SQL_PASS};"]
  query_version = 2
  include_query = [
    "SQLServerPerformanceCounters",    # PLE, batch requests/sec, compilations/sec
    "SQLServerWaitStatsCategorized",   # Waits grouped by category
    "SQLServerAvailabilityReplicaStates", # AG replica health
    "SQLServerDatabaseReplicaStates",  # send_queue, redo_queue per database
    "SQLServerDatabaseIO",             # I/O stall per file
    "SQLServerRequests"                # Active requests
  ]

[[outputs.influxdb_v2]]
  urls         = ["http://influxdb:8086"]
  token        = "${INFLUX_TOKEN}"
  organization = "DBA-Team"
  bucket       = "sql-metrics"
```

## Key Dashboard Panels
| Panel | What It Shows | Alert Threshold |
|---|---|---|
| **PLE trend** | Buffer pool health over time | < 300s |
| **AG Redo Queue** | RTO risk (secondary behind) | > 100MB |
| **AG Sync State** | Replica health | Not SYNCHRONIZED |
| **CPU %** | Server CPU utilization | > 85% |
| **Disk I/O await** | Storage latency | > 20ms |
| **Disk Free GB** | Storage capacity | < 20GB free |
| **PostgreSQL Dead Tuples** | Autovacuum health | > 1M |

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §11 — SPLUNK (Production Experience)
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔵 WHAT
Enterprise log aggregation, search, alerting, and correlation platform. SQL Server error logs + custom health metrics all centralised in one place.

## 🟡 WHY — Centralized Logging Changes P1 Resolution
```
WITHOUT Splunk:
  SQL error on sql-01 at 02:14:01 → SSH to sql-01 → tail errorlog
  App error on app-01 at 02:14:02 → SSH to app-01 → tail app.log
  Network error at 02:14:00       → SSH to network team's system
  Mental reconstruction: 30 minutes to understand a 2-second incident.

WITH Splunk:
  index=* earliest=-60m | sort _time
  ALL systems' logs in one timeline:
  02:14:00 - network switch VLAN flap on sql-vlan
  02:14:01 - SQL Server error 18456 (login failed) — connection pool reset
  02:14:02 - App server "connection refused" from SQL
  Root cause visible in 30 SECONDS.
```

## 🟡 WHY — HEC vs Universal Forwarder
```
Universal Forwarder (UF):
  Installed as an agent on the server.
  Monitors file system log files (inputs.conf tells it which files to watch).
  Ships log lines as they're written.
  Good for: SQL error log, Windows Event Log, OS logs.
  Zero code required — just config.

HTTP Event Collector (HEC):
  REST API endpoint — you POST JSON to it from your code.
  Good for: structured health metrics (PLE, queue sizes, backup status).
  YOU control the fields, format, and frequency.
  No agent on server — just an HTTPS call from your Python/Bash script.
  
Combined: UF ships raw logs; HEC ships structured metrics.
Both arrive in Splunk, searchable together.
```

## SPL Mental Model + Key Queries
```splunk
-- SPL works like a UNIX pipe: each | stage transforms the data
-- Think: index=sql_health = WHERE table/index
--        | search field=value = AND filter
--        | stats count BY host = GROUP BY
--        | sort -count = ORDER BY
--        | head 10 = LIMIT 10

-- PERFORMANCE TIP: Always filter FIRST, aggregate SECOND
  ❌ SLOW: | stats avg(PLE) BY host | search host="sql01"    — aggregates everything first
  ✅ FAST: | search host="sql01" | stats avg(PLE) BY host    — filters first

-- ═══ AG health — failover events in last 7 days ═══
index=sql_errorlog sourcetype="mssql:errorlog" earliest=-7d
  ("Availability Group" AND ("failover" OR "NOT SYNCHRONIZING" OR "DISCONNECTED"))
| rex "Group '(?P<ag_name>[^']+)'"
| table _time, host, ag_name, _raw
| sort -_time

-- ═══ Low PLE across fleet ═══
index=sql_health sourcetype="dba:sql:ple" earliest=-24h
| stats latest(PLE) AS current_ple BY server
| where current_ple < 300
| sort current_ple

-- ═══ Top wait types fleet-wide ═══
index=sql_health sourcetype="dba:sql:wait_stats" earliest=-1h
| stats sum(wait_time_ms) AS total_ms BY wait_type
| sort -total_ms | head 10

-- ═══ Databases missing log backup SLA ═══
index=sql_health sourcetype="dba:sql:backup" hours_since_backup>0.5
| table server, database_name, hours_since_backup, last_backup_time

-- ═══ Disk approaching limit ═══
index=sql_health sourcetype="dba:disk" disk_pct>80
| stats latest(disk_pct) AS pct BY server, mount_point
| sort -pct

-- ═══ Extract fields from raw log text ═══
index=sql_errorlog "Error:" | rex "Error: (?P<error_num>\d+)"
| stats count BY error_num | sort -count | head 10

-- ═══ Deadlock rate ═══
index=sql_errorlog "xml_deadlock_report" earliest=-24h
| timechart count span=1h AS deadlocks_per_hour BY host
```

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §12 — LOKI (Bridge Answer — Read Carefully)
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔵 WHAT
Loki is Grafana Labs' open-source log aggregation system. Where Splunk indexes every word in every log line, Loki indexes only **labels** (metadata) — making it dramatically cheaper at the cost of slower full-text search.

## 🟡 WHY — Loki vs Splunk: The Architecture Difference
| Feature | Splunk | Loki |
|---|---|---|
| Log indexing | **Every word** indexed | **Labels only** (job, host, env) |
| Storage cost | High | Very low |
| Full-text search | Very fast (indexed) | Slower (scans log chunks per stream) |
| Cost | Expensive commercial license | Free, open source |
| Query language | SPL | LogQL |
| Log shipper | Universal Forwarder | Promtail |
| Native UI | Splunk Web | Grafana Explore (same tool you use for metrics) |
| Best for | Enterprise, compliance, large-scale correlation | Cloud-native, K8s, budget-conscious ops |

## 🟢 PROMTAIL (the Loki equivalent of Universal Forwarder)
```yaml
# /etc/promtail/config.yml
clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: mssql_errorlog
    static_configs:
      - targets: [localhost]
        labels:
          job:         mssql_errorlog   # Labels are how Loki identifies streams
          host:        sql-server-01    # Indexed → fast to filter by host
          environment: production
          __path__: /var/opt/mssql/log/errorlog*

  - job_name: postgresql_logs
    static_configs:
      - targets: [localhost]
        labels:
          job:  postgresql_logs
          host: pg-server-01
          __path__: /var/log/postgresql/*.log
```

## 🟢 LOGQL — Mapped to SPL Concepts
```logql
-- LogQL always starts with a LABEL SELECTOR {job="..."} — mandatory.
-- WHY mandatory: Loki doesn't index content, only labels.
-- Without a label selector, it can't narrow to a stream.

-- SPL:  index=sql_errorlog | search "Error"
-- LogQL: {job="mssql_errorlog"} |= "Error"
--        Label selector ↑         ↑ Line filter

-- SPL operators:         LogQL equivalents:
-- | search "text"    →   |= "text"       (line contains)
-- | search NOT "x"   →   != "x"          (line does NOT contain)
-- | search regex(x)  →   |~ "regex"      (regex match)

-- DBA use cases in LogQL:
{job="mssql_errorlog"} |= "Error" != "Login failed"         -- Errors, excluding login noise
{job="mssql_errorlog"} |~ "failover|NOT SYNCHRONIZING"     -- AG events
{job="postgresql_logs"} |= "duration:" | regexp `duration: (?P<ms>[\d.]+) ms` | ms > 5000
-- ^ finds PG slow queries > 5 seconds with field extraction

-- Metric queries (for Grafana dashboard panels):
rate({job="mssql_errorlog"} |= "Error" [5m])    -- Error rate per second, 5-min window
count_over_time({job="mssql_errorlog"} |= "deadlock" [1h])  -- Deadlock count last hour
```

## 🔴 YOUR BRIDGE ANSWER (Memorise This)
> *"Loki is not something I've run in production — our monitoring stack is Splunk. However, the architecture maps directly: Promtail ships logs to Loki exactly like the Universal Forwarder ships to Splunk — both are configured with paths of log files to tail. LogQL is Loki's query language — the label selector {job="..."} is equivalent to Splunk's index/sourcetype filter, and the pipe operators |= and |~ are equivalent to Splunk's | search. The key difference is Loki only indexes labels, not content — so it's cheaper but full-text search scans more data. Since Grafana is already my dashboarding tool and Loki is a native Grafana Labs data source, I'd be productive with Loki within a day or two of hands-on time."*

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §13 — L3 ESCALATION HANDLING (Very High Priority)
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔵 WHAT
L3 is the senior DBA level in the escalation chain. You own technical resolution, not user communication. You make calls that other levels lack the expertise to make.

## 🟡 WHY — The Two Principles That Define L3 Excellence

### Principle 1: Restore Service First. Root Cause Second.
```
Wrong instinct (junior):
  "I need to fully understand WHY before I fix it."
  → 45 minutes of investigation → 45 minutes of production impact.

Right approach (senior):
  "What is the fastest reversible action to restore service?"
  → Kill the blocking session → service restored in 90 seconds.
  → THEN investigate root cause on a stable system with less time pressure.

WHY this is always correct:
  Business doesn't care about root cause during the outage.
  They care about ONE number: how many minutes until service is restored.
  Investigation can happen (usually better) after containment.
  Most containment actions are reversible or low-risk.
```

### Principle 2: No Irreversible Actions Without Explicit Authorization
```
FORCED FAILOVER EXAMPLE:
  Manager on bridge: "Just failover to DR now!"

  What you don't know yet:
  → Secondary redo queue = 80GB → 80 minutes of transaction data loss
  → In a trading system = 80 minutes of executed trades lost
  → Financial + regulatory consequences = severe

  What you say:
  "I can initiate forced failover in 60 seconds. Before I do, I need to
   confirm: the secondary redo queue is currently 80GB, representing
   approximately 80 minutes of potential data loss. Am I authorized to
   proceed with that data loss? Confirmed authorization will be documented
   in the incident ticket."

  If authorized (and documented): execute.
  If not authorized: find an alternative. Can primary be recovered faster?

  WHY authorization matters:
  → Makes the business acknowledge and accept the risk
  → Moves the accountability to a joint decision
  → Protects you professionally if data loss occurs afterward
  → Creates a decision trail for the post-incident review
```

## 🟢 THE 6-PHASE L3 FRAMEWORK
```
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 1: ACKNOWLEDGE (within 5 minutes of alert)                │
│  ✅ Join bridge call / Slack war room immediately               │
│  ✅ Confirm: Which system? Which database? Business impact?      │
│  ✅ Confirm: What changed in last 2 hours? Deploy/patch/job?    │
│  ✅ Set expectation: "5 minutes to assess, update at T+5"       │
├─────────────────────────────────────────────────────────────────┤
│ PHASE 2: TRIAGE (5–15 minutes)                                  │
│  Run 5 triage queries below (< 3 minutes)                       │
│  Check Grafana → immediate visual overview of all metrics       │
│  Check Splunk → any error log spike?                            │
│  Check Linux: systemctl status, journalctl, iostat, df -h       │
├─────────────────────────────────────────────────────────────────┤
│ PHASE 3: CONTAIN (restore service with minimal-risk action)     │
│  Common actions:                                                │
│  → KILL blocking head-blocker (confirm it's safe to kill)       │
│  → BACKUP LOG immediately (log file full)                       │
│  → ADD TempDB file (TempDB contention)                          │
│  → SUSPEND REDO on secondary (buy time for primary log)         │
│  → RESOURCE GOVERNOR cap on runaway workload (buy time)         │
│  → AG FORCED FAILOVER (last resort, authorized only)            │
├─────────────────────────────────────────────────────────────────┤
│ PHASE 4: COMMUNICATE (every 15 minutes — NEVER silent longer)  │
│  Template:                                                      │
│  "Update at [TIME]: Root cause = [X]. Action taken = [Y].      │
│   Current status = [Z]. ETA = [honest estimate]."              │
│                                                                 │
│  NEVER: be silent for >15 min on a P1                          │
│  NEVER: assign blame on the call                               │
│  NEVER: give an ETA you're not confident about                 │
│  NEVER: take irreversible action without bridge authorization   │
├─────────────────────────────────────────────────────────────────┤
│ PHASE 5: RECOVER & VALIDATE                                     │
│  AG SYNCHRONIZED? Blocking chain clear? Error log clean?        │
│  App team explicitly confirms: business service restored?       │
│  Grafana alert cleared?                                         │
├─────────────────────────────────────────────────────────────────┤
│ PHASE 6: RCA (deliver within 24–48 hours)                       │
│  Timeline (chronological facts, no blame)                       │
│  Root cause (specific technical cause)                          │
│  Impact (duration, users affected, business impact)             │
│  Remediation (how it was fixed)                                 │
│  Preventive actions (with owners and due dates)                 │
└─────────────────────────────────────────────────────────────────┘
```

## 🟢 5-QUERY TRIAGE SEQUENCE (< 3 minutes)
```sql
-- ═══ Q1: Is SQL Server alive? ═══
SELECT @@SERVERNAME, GETDATE(), DATEDIFF(DAY, sqlserver_start_time, GETDATE()) AS uptime_days
FROM sys.dm_os_sys_info;

-- ═══ Q2: AG health (most critical in HA environment) ═══
SELECT r.replica_server_name, ars.role_desc,
       ars.synchronization_state_desc,
       ars.connected_state_desc,
       drs.log_send_queue_size / 1048576 AS send_queue_mb,
       drs.redo_queue_size      / 1048576 AS redo_queue_mb
FROM sys.availability_groups ag
JOIN sys.availability_replicas r         ON ag.group_id = r.group_id
JOIN sys.dm_hadr_availability_replica_states ars ON r.replica_id = ars.replica_id
JOIN sys.dm_hadr_database_replica_states drs     ON r.replica_id = drs.replica_id;

-- ═══ Q3: Active blocking chain ═══
SELECT r.session_id, r.blocking_session_id, r.wait_type,
       r.wait_time / 1000.0 AS wait_sec,
       LEFT(t.text, 300) AS current_sql,
       s.login_name, s.program_name
FROM sys.dm_exec_requests r
JOIN sys.dm_exec_sessions s ON r.session_id = s.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.blocking_session_id > 0
ORDER BY r.wait_time DESC;

-- ═══ Q4: Disk space and WHY log won't truncate ═══
SELECT d.name, d.log_reuse_wait_desc,    -- Why log is full
       vs.available_bytes / 1073741824.0 AS free_gb
FROM sys.databases d
JOIN sys.master_files mf ON d.database_id = mf.database_id
CROSS APPLY sys.dm_os_volume_stats(mf.database_id, mf.file_id) vs
WHERE d.state_desc = 'ONLINE'
ORDER BY free_gb ASC;

-- ═══ Q5: Top resource consumers right now ═══
SELECT TOP 5 r.session_id, r.cpu_time, r.reads, r.logical_reads,
             r.wait_type, r.wait_time / 1000 AS wait_sec,
             s.login_name, LEFT(t.text, 300) AS query
FROM sys.dm_exec_requests r
JOIN sys.dm_exec_sessions s ON r.session_id = s.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.session_id > 50 ORDER BY r.cpu_time DESC;
```

## Decision Trees — Common L3 Decisions

### "Should I kill this session?"
```
Is it the HEAD BLOCKER (blocking_session_id=0 but others wait on it)?  No → Don't kill
Is it session_id < 51 (system thread)?                                 Yes → Never kill
Is it running user app code (not a maintenance job)?                   Yes → Get authorization first
What's the business impact of waiting vs the risk of killing?
  Kill: transaction rolls back, app gets error, must retry
  Wait: all blocked sessions frozen until blocker finishes
If killing = confirmed safe and business impact justifies: KILL <spid>
After killing: immediately recheck dm_exec_requests to confirm chain cleared
```

### "Log file is 100% full"
```
Step 1: BACKUP LOG [MyDB] TO DISK='E:\Emergency\emergency_log.bak' — immediate/always safe
Step 2: SELECT log_reuse_wait_desc FROM sys.databases WHERE name='MyDB'
Step 3: Based on result:
  ACTIVE_TRANSACTION → DBCC OPENTRAN → find the head → KILL or COMMIT
  AVAILABILITY_REPLICA → check redo_queue on secondary → fix secondary disk I/O
  REPLICATION → fix distribution agent → or sp_removedbreplication as last resort
Step 4: Emergency shrink ONLY after backup + root cause:
  DBCC SHRINKFILE(N'MyDB_log', 5120)   -- Shrink to 5GB temporarily
Step 5: Permanent fix: shorter backup interval, log space alert, auto-growth enabled
```

## Bridge Call Communication Template
```
Every 15 minutes, say exactly this structure:

"Update at [08:15]:
 Situation: [SQL is responding but app time-outs continue — 1 sentence]
 Root cause: [AG secondary redo queue at 80GB — secondary log disk I/O failing]
 Action taken: [Suspended redo on secondary to relieve pressure on primary log commits]
 Impact: [Primary performance improved — app team testing trade confirmations now]
 Next action: [Coordinating disk replacement with infra team]
 ETA: [Secondary reconnection within 90 minutes once disk replaced]"

If you have nothing new: still say it:
"Update at [08:30]: Still investigating. Root cause confirmed as X.
 Currently working on Y. Update in 15 minutes."
```

## 🔴 INTERVIEW Q&A — L3 Escalation

**Q: Describe your L3 escalation process step by step.**
> *"Six phases. Acknowledge within 5 minutes — confirm scope, confirm what changed in the last 2 hours. Triage — 5 DMV queries in under 3 minutes covers 95% of root causes: AG health, blocking chain, disk space and log status, disk I/O on Linux, top resource consumers. Contain — restore service with the least-invasive action first, contain second. Communicate — every 15 minutes to the bridge call regardless of progress, structured status/action/ETA. Validate — app team explicitly confirms service restored, monitoring alert cleared. RCA — delivered in 24 hours with timeline, root cause, impact, and preventive actions with owners and dates. My golden rule: restore service first, investigate root cause after. Never take forced failover or any irreversible action without explicit business authorization documented on the incident ticket."*

**Q: Manager on bridge says 'just failover to DR right now'. What do you say?**
> *"I say: 'Ready to initiate. Before I do — two quick confirmations that take 60 seconds. First: the secondary redo queue is currently X GB, representing approximately Y minutes of potential transaction data loss. Second: primary may actually be recoverable in under 10 minutes via Z approach. Do we have business authorization to accept the data loss risk, or should we attempt primary recovery first?' This isn't hesitation — it's due diligence. Once I have explicit authorization, I execute immediately and document it in the ticket in real-time. In banking, forced failover without authorization for data loss acceptance is a serious governance issue, not just a DBA call."*

---

# 🌆 EVENING

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §14 — POSTGRESQL ON AZURE FLEXIBLE SERVER
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔵 WHAT
Fully managed PostgreSQL PaaS on Azure. Zone-redundant HA with synchronous standby. Auto-failover in 60–120 seconds. PgBouncer built-in (port 6432).

## 🟡 WHY — MVCC and Why Autovacuum Is Critical
```
PostgreSQL uses MVCC (Multi-Version Concurrency Control):
  When you UPDATE a row:
    1. The OLD row version is NOT overwritten — it's MARKED as dead.
    2. A NEW row version is inserted alongside it.

  WHY: Other transactions that started BEFORE your UPDATE still need
       to see the OLD version (their snapshot pre-dates your change).
       They read the old tuple; you see the new one. No locking needed.

  COST: Dead tuples accumulate. Every UPDATE creates a dead tuple.
        Tables bloat. Scans slow as they step over dead rows.

AUTOVACUUM = PostgreSQL's dead tuple garbage collector.
  It runs periodically, reclaims dead tuple space, updates statistics.
  If autovacuum stops or falls behind:
    1. Table bloat → sequential scans get slower
    2. Statistics stale → bad query plans
    3. WORST: Transaction ID wraparound → table taken OFFLINE to prevent corruption
               (a table can only have ~2 billion live transaction IDs)

DEFAULT THRESHOLD = 20% of table rows must be dead before vacuum triggers.
For 100M-row table: 20M dead tuples must accumulate first!
On a busy OLTP table this is far too late → tune per table to 1-5%.
```

## 🟢 CRITICAL POSTGRESQL QUERIES
```sql
-- ═══ Slow queries (needs pg_stat_statements extension) ═══
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
SELECT query, calls,
       total_exec_time / calls AS avg_ms,
       rows / calls             AS avg_rows,
       shared_blks_hit,        -- Pages served from buffer pool
       shared_blks_read        -- Pages read from disk (buffer pool miss)
FROM pg_stat_statements
ORDER BY total_exec_time DESC LIMIT 10;
-- High shared_blks_read = RAM miss = add RAM or add indexes to reduce full scans

-- ═══ Active sessions + what they're waiting for ═══
SELECT pid, usename, application_name, state,
       wait_event_type, wait_event,   -- More granular than SQL Server wait types
       now() - query_start AS duration,
       LEFT(query, 200)    AS query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY duration DESC;

-- ═══ Blocking and blocked sessions ═══
SELECT blocked.pid          AS blocked_pid,
       blocked.query        AS blocked_query,
       blocking.pid         AS blocking_pid,
       blocking.query       AS blocking_query
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking ON blocking.pid = ANY(pg_blocking_pids(blocked.pid))
WHERE blocked.wait_event_type = 'Lock';

-- Kill (choose carefully):
SELECT pg_cancel_backend(pid);    -- Graceful: cancels QUERY, keeps session
-- pg_cancel_backend = "stop what you're doing but stay on the line"
SELECT pg_terminate_backend(pid); -- Forceful: disconnects SESSION entirely
-- pg_terminate_backend = "hang up the phone"

-- ═══ Autovacuum health — the most important PG health check ═══
SELECT schemaname, tablename, n_live_tup, n_dead_tup,
       ROUND(n_dead_tup * 100.0 / NULLIF(n_live_tup + n_dead_tup, 0), 1) AS dead_pct,
       last_autovacuum,
       last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
-- dead_pct > 10% → warn. > 20% → act (manual VACUUM ANALYZE).
-- last_autovacuum = many hours ago for busy table → scale_factor too high

-- Per-table autovacuum tuning (override defaults):
ALTER TABLE orders SET (
    autovacuum_vacuum_scale_factor  = 0.01,  -- Trigger at 1% dead tuples
    autovacuum_analyze_scale_factor = 0.005  -- Statistics update at 0.5%
);

-- ═══ Replication lag from primary ═══
SELECT client_addr, state,
       (sent_lsn - replay_lsn) / 1048576.0 AS lag_mb,
       sync_state
FROM pg_stat_replication;

-- ═══ Database and table sizes ═══
SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database ORDER BY pg_database_size(datname) DESC;

SELECT table_name,
       pg_size_pretty(pg_total_relation_size(table_name::text)) AS total_size
FROM information_schema.tables
WHERE table_schema='public'
ORDER BY pg_total_relation_size(table_name::text) DESC LIMIT 10;
```

## PITR on Azure Flexible Server
```bash
# Creates a NEW server restored to the target time
az postgres flexible-server restore \
    --resource-group MyRG \
    --name my-pg-restored \
    --source-server my-pg-server \
    --restore-time "2026-04-21T14:30:00Z"
# Retention: 7–35 days. Geo-restore: available with geo-redundant backup.
```

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# §15 — MYSQL ON WINDOWS
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Key my.ini Parameters — With Explanations
```ini
[mysqld]
innodb_buffer_pool_size    = 8G
# WHY: Equivalent to SQL Server's max server memory for data pages.
# Rule: 70-80% of available RAM. This is the most impactful single setting.

innodb_flush_log_at_trx_commit = 1
# WHY: This is the equivalent of SQL Server Full recovery model.
# 1 = every commit flushes log to disk → ACID durability guaranteed.
# 2 = flush per second (data loss up to 1 second on crash) → NEVER in banking.

sync_binlog                = 1
# WHY: Binary log (used for replication) also flushed per commit.
# Paired with innodb_flush_log_at_trx_commit=1 = full ACID durability.
# Never disable in financial systems.

binlog_format              = ROW
# WHY: Row-based replication records the ACTUAL changes (before/after images).
# Statement-based can be ambiguous (e.g., NOW() returns different values on replica).
# ROW = safest for financial data replication.

slow_query_log             = ON
long_query_time            = 2       # Log queries > 2 seconds
expire_logs_days           = 7       # Auto-purge old binary logs
```

## Key Diagnostic Commands
```sql
-- Replication health check
SHOW SLAVE STATUS\G;
-- Check: Slave_IO_Running=Yes, Slave_SQL_Running=Yes, Seconds_Behind_Master=0

-- InnoDB internals (buffer pool, locks, deadlocks)
SHOW ENGINE INNODB STATUS\G;
-- Shows: buffer pool hit ratio, active transactions, deadlock detail

-- Active queries
SHOW FULL PROCESSLIST;

-- Slow queries from performance_schema
SELECT * FROM performance_schema.events_statements_summary_by_digest
ORDER BY avg_timer_wait DESC LIMIT 10;
```

---

# 🌙 MOCK INTERVIEW (No Notes — 25 Questions)

Speak every answer out loud. Target 2 minutes. Time yourself.

| # | Question | Concept |
|---|---|---|
| 1 | 60-second pitch about your DB platform experience | Opening |
| 2 | What happens internally when SQL Server processes a query? | §0 |
| 3 | AG vs FCI — differences and when you'd choose each | §1 |
| 4 | Log Send Queue vs Redo Queue — what risk does each represent? | §1 |
| 5 | Secondary NOT SYNCHRONIZING — walk me through your diagnosis | §1 |
| 6 | What is quorum and why does split-brain matter? | §2 |
| 7 | Query suddenly 10x slower. Walk me through your exact steps. | §3 |
| 8 | What is RCSI and when would you enable it? | §3/§6 |
| 9 | Why is the buffer pool important? What does PLE tell you? | §3 |
| 10 | CXPACKET is your top wait type. What do you do? | §3 |
| 11 | Standard SP template — what always goes in and why? | §4 |
| 12 | Parameter sniffing — explain it and give me 3 fixes. | §4 |
| 13 | Why use sp_executesql over EXEC()? | §4 |
| 14 | XACT_ABORT ON — what breaks without it in a banking SP? | §4 |
| 15 | Log file is 100% full. What do you do right now? | §5 |
| 16 | SQL Server won't start on Linux. How do you troubleshoot? | §7 |
| 17 | What does iostat %util and await tell you? | §7 |
| 18 | Walk me through your Python/Bash fleet monitoring approach | §8 |
| 19 | What is Ansible and give me 3 real DBA use cases | §9 |
| 20 | Walk me through a Splunk SPL query you've written | §11 |
| 21 | Loki vs Splunk — what's the fundamental architectural difference? | §12 |
| 22 | Describe your L3 escalation process step by step | §13 |
| 23 | P1: all users can't connect. You join the bridge. What do you do? | §13 |
| 24 | Manager says 'just failover to DR now'. What do you say? | §13 |
| 25 | PostgreSQL autovacuum — why does it exist and how do you tune it? | §14 |

---

# ═══════════════════════════════════════
# FINAL REFERENCE SHEET — LAST PAGE
# ═══════════════════════════════════════

## 8 One-Liners — Memorise Word for Word

**SQL Server Internals:**
> *"SQL Server compiles a plan once and caches it — plan quality depends entirely on the accuracy of statistics-based row estimates. Stale statistics = wrong estimates = bad plans = unexplained slowdowns."*

**Always On AG:**
> *"AG is database-level HA via log streaming. Send queue = RPO risk (data not yet on secondary). Redo queue = RTO risk (secondary must apply this before it's current). I monitor both via dm_hadr_database_replica_states."*

**Performance Tuning:**
> *"I start every performance issue with wait statistics and the active blocking chain. Wait type tells me which resource is the bottleneck; blocking chain tells me the head blocker. Restore service first — then root cause."*

**Stored Procedures:**
> *"My SP standard: SET NOCOUNT ON, SET XACT_ABORT ON, TRY/CATCH/THROW, sp_executesql for dynamic SQL. For parameter sniffing I fix with OPTIMIZE FOR UNKNOWN or Query Store plan forcing — no app deployment needed."*

**L3 Escalation:**
> *"Six phases: acknowledge, 3-minute triage, contain service, communicate every 15 minutes, validate recovery, RCA in 24 hours. No irreversible action without explicit bridge authorization. Restore first, investigate second."*

**Linux/Automation:**
> *"systemctl and journalctl for service management, iostat for I/O triage, Ansible for config enforcement and drift detection, Python with pyodbc/HEC for fleet monitoring. All credentials from environment variables — never hardcoded."*

**Splunk:**
> *"Universal Forwarder ships error logs; HEC receives structured JSON metrics from Python scripts. SPL: filter first, aggregate second. Core queries: AG events, low PLE, missed backup SLA, top wait types across the fleet."*

**Loki bridge:**
> *"Not in production — my stack is Splunk. But architecturally: Promtail = Universal Forwarder, LogQL = SPL with mandatory label selector, Loki indexes labels only (cost efficient) vs Splunk indexes everything (fast search). I'd be operational in 1–2 days."*

---

## Quick Concept Recall — Scan Before Interview

| Concept | 1-Sentence Explanation |
|---|---|
| Buffer Pool | RAM cache for 8KB data pages; if page is here = microseconds; if not = disk read = milliseconds |
| PLE | Seconds a page stays in buffer pool; crash from thousands to < 300 = full table scan swept the cache |
| Write-Ahead Log | Every change written to .ldf BEFORE .mdf; enables crash recovery, AG replication, backups |
| WRITELOG wait | Log disk is the bottleneck; fix = NVMe for .ldf; don't reduce durability in banking |
| Plan Cache | Compiled execution plan stored for reuse; SPs = one plan shared, ad-hoc = one plan per literal |
| Parameter Sniffing | Plan compiled for first parameter value, wrong for all others; fix = OPTIMIZE FOR UNKNOWN or Query Store |
| XACT_ABORT ON | Any runtime error = ENTIRE transaction auto-rolls back; prevents partial data states |
| RCSI | Readers use TempDB row versions, no shared locks; readers/writers never block each other |
| AG Send Queue | Log not yet sent to secondary = your current RPO risk = data loss if primary fails NOW |
| AG Redo Queue | Log received but not applied = RTO risk = secondary catch-up time after failover |
| Quorum | WSFC majority-vote system preventing split-brain; Cloud Witness = Azure blob tiebreaker |
| Deadlock | Circular lock dependency; killed with error 1205; fix = consistent lock order + RCSI |
| iostat %util | % device busy time; >90% = saturated = I/O queuing = query latency climbs |
| iostat await | Avg ms per I/O; >20ms for DB files = investigate; r_await=reads, w_await=writes |
| MVCC dead tuples | Every PG UPDATE creates a dead tuple; autovacuum reclaims them; tune scale_factor per table |
| pg_cancel vs terminate | cancel_backend = cancel query (keep session); terminate_backend = disconnect session |
| Ansible idempotent | Run once or 100 times = same result; check state before changing |
| serial: 1 | Apply to one host at a time; critical for schema changes and DB config rollouts |
| Splunk HEC | REST API to push structured JSON events from scripts; no agent needed |
| LogQL label selector | Mandatory {job="..."} first — Loki only indexes labels, not content |
| L3 Principle 1 | Restore service first — investigate root cause after containment |
| L3 Principle 2 | No irreversible action (forced failover, REPAIR_ALLOW_DATA_LOSS) without explicit authorization |

---

## Your 5 Numbers (Fill In Before Interview)
- Fleet: "I manage ___ SQL Server instances + ___ PostgreSQL servers"
- Largest DB: "___ TB production database"
- Team: "Team of ___ DBAs supporting ___ applications / business units"
- SLA: "___ RPO / ___ RTO for Tier-1 systems"
- Automation: "___ servers covered by automated monitoring pipeline (Python/Splunk)"

---

## 5 Best Questions to Ask the Interviewer
1. *"What does the database fleet look like — SQL Server, PostgreSQL, MySQL — and what's the split between on-prem and cloud?"*
2. *"What monitoring stack is currently in use — Grafana, Splunk, something else? Are there gaps you're looking to close?"*
3. *"What are the team's biggest automation priorities for the next 6 months?"*
4. *"What does L3 escalation look like here — how is the bridge call structured, what's the RCA expectation?"*
5. *"What's the biggest database platform challenge the team is dealing with right now?"*

---

> **The one thing that separates good answers from great answers:**
> Every answer ends with YOUR specific real example.
> Not just *"RCSI eliminates blocking"* —
> but *"I enabled RCSI on the Orders database, LCK waits dropped from 35% to 2% of total waits the next day, zero app changes."*
> Specificity = credibility. Credibility = offer.
