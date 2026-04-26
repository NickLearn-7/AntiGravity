# 🚨 INTERVIEW MASTER BRIEF — READ THIS. NOTHING ELSE.
## 1-Hour Emergency Prep | All Topics | DBA + Automation + L3 + Linux + Log Management

> **How to use:** Read each section, say the one-liner OUT LOUD once. Move on. Do not re-read. Trust your existing knowledge.

---

# ═══════════════════════════════════════════
# PART 1 — YOUR OPENING PITCH (Say this first)
# ═══════════════════════════════════════════

> *"I'm a Senior DBA with X years of hands-on production experience across MSSQL, PostgreSQL on Azure, and MySQL. I've managed Always On AG clusters for 24/7 mission-critical systems, handled L3 escalations including P1 outages at market open, and built Python and PowerShell automation pipelines that push DB health metrics to Splunk via HEC for fleet monitoring. More recently I've been working with Ansible for DB platform automation across multi-server estates. I'm equally comfortable at the query level — performance tuning, stored procedureoptimisation via Query Store — and at the infrastructure level — Linux service management, I/O triage, log management with Grafana and Splunk."*

---

# ═══════════════════════════════════════════
# PART 2 — MSSQL CORE DBA (Your Strength — Quick Refresh)
# ═══════════════════════════════════════════

## Always On AG — Say This Cold

**One-liner:**
> *"AG is database-level HA/DR using log streaming. Sync replicas = zero data loss + auto failover. Async = DR only. I monitor log_send_queue (RPO) and redo_queue (RTO) via dm_hadr_database_replica_states."*

**AG triage queries you MUST know:**
```sql
-- Replica states
SELECT replica_server_name, role_desc, synchronization_state_desc,
       log_send_queue_size/1024 AS send_mb, redo_queue_size/1024 AS redo_mb
FROM sys.dm_hadr_availability_replica_states r
JOIN sys.dm_hadr_database_replica_states d ON r.replica_id = d.replica_id;
```

**Failover types:** Automatic (sync + WSFC), Planned (DBA-initiated, zero loss), Forced (data loss possible — needs authorization).

**WSFC Quorum:** Cloud Witness = Azure Blob Storage. Always use for Azure IaaS. Two-node cluster MUST have a witness.

---

## Performance Tuning — Your First Response

**5 queries you run the moment there's a slowdown:**
```sql
-- 1. Blocking chain
SELECT r.session_id, r.blocking_session_id, r.wait_type, r.wait_time/1000 AS wait_sec,
       s.login_name, t.text
FROM sys.dm_exec_requests r
JOIN sys.dm_exec_sessions s ON r.session_id=s.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.blocking_session_id > 0;

-- 2. Top wait types
SELECT TOP 5 wait_type, wait_time_ms FROM sys.dm_os_wait_stats
WHERE wait_type NOT IN ('SLEEP_TASK','WAITFOR','LAZYWRITER_SLEEP')
ORDER BY wait_time_ms DESC;

-- 3. Top CPU consumers
SELECT TOP 5 session_id, cpu_time, reads, text
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) ORDER BY cpu_time DESC;

-- 4. Missing indexes
SELECT TOP 5 mig.avg_total_user_cost * mig.avg_user_impact * (mig.user_seeks + mig.user_scans) AS Score,
       mid.statement, mid.equality_columns, mid.included_columns
FROM sys.dm_db_missing_index_group_stats mig
JOIN sys.dm_db_missing_index_groups g ON mig.group_id = g.index_group_id
JOIN sys.dm_db_missing_index_details mid ON g.index_handle = mid.index_handle
ORDER BY Score DESC;

-- 5. Disk I/O stall
SELECT DB_NAME(vfs.database_id), mf.physical_name,
       vfs.io_stall_read_ms/NULLIF(vfs.num_of_reads,0)  AS avg_read_ms,
       vfs.io_stall_write_ms/NULLIF(vfs.num_of_writes,0) AS avg_write_ms
FROM sys.dm_io_virtual_file_stats(NULL,NULL) vfs
JOIN sys.master_files mf ON vfs.database_id=mf.database_id AND vfs.file_id=mf.file_id
ORDER BY avg_read_ms DESC;
```

**Wait type decision tree:**
| Wait | Means | Fix |
|---|---|---|
| `LCK_M_*` | Locking | Missing index, RCSI, shorten txn |
| `CXPACKET` | Parallelism | Lower MAXDOP, raise cost threshold |
| `PAGEIOLATCH_SH` | Disk read slow | Add RAM or faster disk |
| `WRITELOG` | Log I/O slow | NVMe for .ldf |
| `RESOURCE_SEMAPHORE` | Memory grants | Tune sort/hash query |
| `SOS_SCHEDULER_YIELD` | CPU pressure | Optimize queries |

**RCSI one-liner:**
> *"ALTER DATABASE [MyDB] SET READ_COMMITTED_SNAPSHOT ON — readers use row versions from TempDB, don't block writers. RCSI is ON by default in Azure SQL DB."*

**Query Store plan forcing:**
```sql
EXEC sys.sp_query_store_force_plan @query_id = 42, @plan_id = 7; -- Fix plan without app redeployment
ALTER DATABASE [MyDB] SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON); -- SQL 2017+ auto-fix
```

---

## Backup — Restore Sequence (Memorise This)
```sql
RESTORE DATABASE [MyDB] FROM DISK='full.bak' WITH NORECOVERY;   -- Step 1
RESTORE DATABASE [MyDB] FROM DISK='diff.bak' WITH NORECOVERY;   -- Step 2
RESTORE LOG [MyDB] FROM DISK='log.bak' WITH RECOVERY,           -- Step 3 (last step)
    STOPAT = '2026-04-22 05:00:00';
```
- **NORECOVERY** = more backups coming. **RECOVERY** = bring online. **STANDBY** = read-only + more logs possible.

---

## TempDB Full — Emergency
```sql
SELECT s.session_id, s.login_name,
       (t.user_objects_alloc_page_count + t.internal_objects_alloc_page_count)*8/1024 AS MB
FROM sys.dm_db_task_space_usage t JOIN sys.dm_exec_sessions s ON t.session_id=s.session_id
ORDER BY MB DESC;
-- Emergency add file:
ALTER DATABASE tempdb ADD FILE (NAME='tempdev2', FILENAME='D:\TempDB\tempdev2.ndf', SIZE=10GB);
```

## Log File Full — Check This First
```sql
SELECT name, log_reuse_wait_desc FROM sys.databases WHERE name='MyDB';
-- ACTIVE_TRANSACTION → DBCC OPENTRAN → commit/rollback
-- LOG_BACKUP        → BACKUP LOG immediately
-- AVAILABILITY_REPLICA → check redo queue on secondary
```

## Rolling AG Patch — 5 Steps (Zero Downtime)
```
1. Patch Secondary 1 → verify SYNCHRONIZED
2. Patch Secondary 2 → verify SYNCHRONIZED
3. Planned failover: ALTER AVAILABILITY GROUP [AG] FAILOVER;
4. Patch original primary (now secondary)
5. Validate: SELECT @@VERSION + AG health DMV
```

---

# ═══════════════════════════════════════════
# PART 3 — STORED PROCEDURES (NEW — HIGH PRIORITY)
# ═══════════════════════════════════════════

## The One-Liner
> *"My SP standard is: SET NOCOUNT ON + SET XACT_ABORT ON + TRY/CATCH/THROW + sp_executesql for any dynamic SQL. For parameter sniffing I diagnose via Query Store and fix with OPTIMIZE FOR UNKNOWN or plan forcing — no app redeployment needed."*

## Standard SP Template — Know This Pattern
```sql
CREATE OR ALTER PROCEDURE dbo.usp_MyProc
    @Param1 INT, @Param2 DATE = NULL
AS
BEGIN
    SET NOCOUNT ON;        -- suppress rowcount noise
    SET XACT_ABORT ON;     -- auto-rollback entire txn on error

    BEGIN TRY
        BEGIN TRANSACTION;
            UPDATE Accounts SET Balance -= @Param1 WHERE AccountID = @Param2;
        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0 ROLLBACK;
        INSERT dbo.ErrorLog SELECT ERROR_NUMBER(), ERROR_MESSAGE(), GETDATE();
        THROW;   -- re-raise to caller
    END CATCH;
END;
```

## Parameter Sniffing — 3 Fixes
```sql
-- Fix 1: OPTIMIZE FOR UNKNOWN (use average stats, not first param)
SELECT * FROM Orders WHERE CustID = @CustID OPTION (OPTIMIZE FOR (@CustID UNKNOWN));

-- Fix 2: Force good plan via Query Store (no app change)
EXEC sys.sp_query_store_force_plan @query_id = 1047, @plan_id = 2891;

-- Fix 3: Local variable trick (breaks plan sniffing)
DECLARE @localID INT = @CustID;
SELECT * FROM Orders WHERE CustID = @localID;
```

## Safe Dynamic SQL
```sql
-- SAFE ✅
EXEC sp_executesql N'SELECT * FROM Orders WHERE ID=@id', N'@id INT', @id = 42;
-- UNSAFE ❌ never do this
EXEC('SELECT * FROM ' + @TableName);  -- SQL injection risk!
```

## Temp Table vs Table Variable
| | #TempTable | @TableVariable |
|---|---|---|
| Statistics | ✅ Yes — good plans | ❌ Always 1 row estimate |
| Use for | Large datasets | Small lookups < 100 rows |
| Expert rule | **When in doubt, use #temp** | — |

## Find Worst SPs
```sql
SELECT TOP 10 OBJECT_NAME(object_id),
       total_elapsed_time/execution_count/1000 AS avg_ms,
       total_logical_reads/execution_count AS avg_reads
FROM sys.dm_exec_procedure_stats ORDER BY avg_ms DESC;
```

---

# ═══════════════════════════════════════════
# PART 4 — L3 ESCALATION (NEW — VERY HIGH PRIORITY)
# ═══════════════════════════════════════════

## The One-Liner
> *"In L3 escalation I follow 6 phases: Acknowledge → 5-query triage → Contain → Communicate every 15 min → Recover → RCA within 24 hours. I never take irreversible actions — forced failover, REPAIR_ALLOW_DATA_LOSS — without explicit business authorization on the bridge call. Restore service first, root cause second."*

## The 6-Phase Framework — MEMORISE THIS
```
PHASE 1 — ACKNOWLEDGE (0–5 min)
  ✅ Join bridge call
  ✅ Confirm: Which system? What impacted? Any recent change?
  ✅ "I need 5 minutes to assess — will update at T+5"

PHASE 2 — TRIAGE (5–15 min)
  Run 5 queries (see below)

PHASE 3 — CONTAIN
  Restore service first. Common actions:
  ✅ Kill blocking session (confirm safe)
  ✅ Emergency BACKUP LOG (if log full)
  ✅ Add TempDB file (if TempDB full)
  ✅ Suspend redo on struggling secondary
  ❌ Forced failover = LAST RESORT + authorization only

PHASE 4 — COMMUNICATE (every 15 min)
  "Current status: root cause = X. Action taken = Y. ETA = Z."
  NEVER go silent > 15 minutes.

PHASE 5 — RECOVER & VALIDATE
  AG SYNCHRONIZED? No blocking? Error log clean? App team confirms?

PHASE 6 — RCA (within 24 hours)
  Timeline → Root cause → Contributing factors → Action items with owners
```

## L3 Triage — 5 Queries (Run In This Order)
```sql
-- 1. Is SQL alive?
SELECT @@SERVERNAME, GETDATE();

-- 2. AG health
SELECT replica_server_name, role_desc, synchronization_state_desc,
       log_send_queue_size/1024 AS send_mb, redo_queue_size/1024 AS redo_mb
FROM sys.dm_hadr_availability_replica_states r
JOIN sys.dm_hadr_database_replica_states d ON r.replica_id = d.replica_id;

-- 3. Blocking chain
SELECT r.session_id, r.blocking_session_id, r.wait_type, r.wait_time/1000,
       s.login_name, t.text
FROM sys.dm_exec_requests r
JOIN sys.dm_exec_sessions s ON r.session_id=s.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.blocking_session_id > 0;

-- 4. Disk / log space
SELECT name, log_reuse_wait_desc FROM sys.databases;
SELECT df.volume_mount_point, vs.available_bytes/1073741824.0 AS FreeGB
FROM sys.master_files df
CROSS APPLY sys.dm_os_volume_stats(df.database_id, df.file_id) vs
GROUP BY df.volume_mount_point, vs.available_bytes;

-- 5. Top CPU consumers
SELECT TOP 5 session_id, cpu_time, reads, text
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) ORDER BY cpu_time DESC;
```

## STAR Story — P1 at Market Open (Tell This)
> **S:** 7:55 AM — 5 min before UK equity market open. Trading app showing timeouts. P1 declared.
> **T:** Restore trading before 8:00 AM market open.
> **A:** Joined bridge call. Grafana dashboard showed AG listener OFFLINE (not SQL Server — listener). Used PowerShell: `Get-ClusterResource` showed listener in Failed state. `Start-ClusterResource -Name "AG_Listener_OrdersDB"` — listener online in 30 seconds.
> **R:** Service restored 7:59:50 AM. Zero trading impact. 10 seconds to spare. RCA delivered by 10 AM. Added WSFC cluster resource health monitoring to Grafana.

## Before Forcing Failover — Checklist
```
✅ Primary truly unrecoverable (not just network blip)?
✅ Secondary redo queue acceptable (data loss implications)?
✅ WSFC quorum healthy?
✅ Business authorization received on bridge call?
THEN: ALTER AVAILABILITY GROUP [MyAG] FORCE_FAILOVER_ALLOW_DATA_LOSS;
```

---

# ═══════════════════════════════════════════
# PART 5 — LINUX FOR DBAs (NEW)
# ═══════════════════════════════════════════

## The One-Liner
> *"I'm comfortable on Linux for DBA work — I use systemctl for service management, journalctl for logs, iostat and iotop for I/O triage, and grep/tail for log analysis. I know the SQL Server, PostgreSQL, and MySQL paths on Linux and write Bash cron jobs for automated monitoring."*

## Critical Commands — Say These Without Hesitation
```bash
# Service management
systemctl status mssql-server         # Is SQL running?
systemctl restart mssql-server        # Restart SQL on Linux
journalctl -u mssql-server -f        # Live service log stream

# Key file paths
/var/opt/mssql/data/                  # SQL Server data files
/var/opt/mssql/log/errorlog           # SQL Server error log
/var/opt/mssql/mssql.conf             # SQL Server config
/var/lib/postgresql/14/main/          # PostgreSQL data
/etc/postgresql/14/main/postgresql.conf  # PG config
/var/lib/mysql/                       # MySQL data

# Disk & I/O triage
df -h                                 # Disk free — all mounts
iostat -xz 2 5                       # I/O stats per disk (await >20ms = problem)
iotop -o                              # Which process hogging I/O RIGHT NOW
du -sh /var/opt/mssql/data            # Data dir size

# Log analysis
tail -f /var/opt/mssql/log/errorlog   # Live error log
grep -i "error\|corrupt\|oom" /var/opt/mssql/log/errorlog | tail -50

# Process
top -u mssql                          # SQL Server CPU/memory
ps aux | grep postgres                # PostgreSQL processes

# Network
ss -tlnp | grep 1433                  # SQL Server port open?
ss -tlnp | grep 5432                  # PostgreSQL port open?
```

## I/O Triage Decision
```
iostat -xz 2 5 shows:
  %util > 90%  → Disk saturated → need faster storage
  await > 20ms → I/O latency → check dm_io_virtual_file_stats inside SQL
  read heavy   → Buffer pool miss → add RAM
  write heavy  → Log file I/O or large transactions
```

---

# ═══════════════════════════════════════════
# PART 6 — SHELL & PYTHON SCRIPTING (NEW)
# ═══════════════════════════════════════════

## The One-Liner
> *"I write Python automation using pyodbc for SQL Server and psycopg2 for PostgreSQL — collecting wait stats, AG health, backup status — and push metrics to Splunk via HEC as JSON events. Bash scripts handle cron-based health checks on Linux. All credentials from environment variables — never hardcoded."*

## Bash Health Check Pattern (What You Built)
```bash
#!/bin/bash
SERVER="sql-server-01"
SQL_PASS="${DBA_PASS}"                     # env var — never hardcode!
LOG="/var/log/dba/health.log"

log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG"; }

# Get PLE
PLE=$(sqlcmd -S "$SERVER" -U mon_user -P "$SQL_PASS" \
     -Q "SELECT cntr_value FROM sys.dm_os_performance_counters
         WHERE counter_name='Page life expectancy'" -h -1 -W)

[[ "$PLE" -lt 300 ]] && log "ALERT: PLE=$PLE on $SERVER" && \
    echo "PLE low: $PLE" | mail -s "[ALERT] SQL $SERVER" dba@company.com

# Loop over fleet
for server in sql01 sql02 sql03; do
    sqlcmd -S "$server" -E -Q "SELECT @@SERVERNAME, @@VERSION" -W
done
```

## Python Connection Pattern (What You Know)
```python
import pyodbc, os, requests, json
from datetime import datetime

# SQL Server connection
def get_conn(server):
    return pyodbc.connect(
        f"DRIVER={{ODBC Driver 17 for SQL Server}};"
        f"SERVER={server};DATABASE=master;"
        f"UID={os.environ['SQL_USER']};PWD={os.environ['SQL_PASS']};",
        timeout=10
    )

# PostgreSQL
import psycopg2
conn = psycopg2.connect(host="pg-server", dbname="mydb",
    user=os.environ['PG_USER'], password=os.environ['PG_PASS'])

# Push to Splunk HEC
def splunk_hec(event: dict, sourcetype: str):
    requests.post(
        "https://splunk:8088/services/collector",
        headers={"Authorization": f"Splunk {os.environ['SPLUNK_TOKEN']}"},
        json={"sourcetype": sourcetype, "index": "sql_health", "event": event},
        verify=False, timeout=5
    )
```

## Secrets Rule — Always Say This
> *"All credentials are in environment variables or a secrets manager like Azure Key Vault — never hardcoded, never committed to Git. In Ansible I use Ansible Vault."*

---

# ═══════════════════════════════════════════
# PART 7 — ANSIBLE (NEW — VERY HIGH PRIORITY)
# ═══════════════════════════════════════════

## The One-Liner
> *"I use Ansible for DB platform automation — enforcing configuration standards across fleets, verifying backup freshness, deploying schema changes with serial rollout. Agentless — uses SSH. All playbooks in Git, credentials in Ansible Vault, always --check --diff before applying to production."*

## Core Concepts — Know These Terms Cold
| Term | One-Line Definition |
|---|---|
| **Inventory** | List of target servers and groups |
| **Playbook** | YAML file — your automation script |
| **Task** | One action (run command, restart service, copy file) |
| **Module** | Ansible's built-in functions (`shell`, `copy`, `systemd`, `apt`) |
| **Handler** | Task that runs ONLY when notified (e.g., restart after config change) |
| **Vault** | Ansible's encrypted secrets store |
| **`--check`** | Dry-run — shows what WOULD change without doing it |
| **`serial: 1`** | Apply one server at a time — critical for DB changes |
| **Idempotent** | Running twice = same result — safe to re-run |

## Minimal Playbook — Know This Structure
```yaml
---
- name: PostgreSQL Health Check
  hosts: pg_servers             # matches inventory group
  become: yes
  become_user: postgres

  tasks:
    - name: Check replication lag
      ansible.builtin.shell: |
        psql -c "SELECT client_addr, (sent_lsn-replay_lsn) AS lag_bytes
                 FROM pg_stat_replication;"
      register: repl_result
      changed_when: false       # read-only task — don't report as changed

    - name: Alert if replica is lagging
      ansible.builtin.fail:
        msg: "Replication lag detected on {{ inventory_hostname }}"
      when: "'lag' in repl_result.stdout"
```

## Commands to Know
```bash
# Run a playbook
ansible-playbook -i inventory/hosts.ini playbooks/pg_health.yml

# DRY RUN FIRST — ALWAYS FOR DB CHANGES
ansible-playbook playbooks/sql_config.yml --check --diff

# Limit to one server
ansible-playbook playbooks/pg_health.yml --limit pg-server-01

# Ad-hoc command — check disk on all PG servers
ansible pg_servers -m shell -a "df -h /var/lib/postgresql"

# Use encrypted vault secrets
ansible-playbook playbook.yml --ask-vault-pass
```

## 3 Real Use Cases to Mention
1. **PostgreSQL health check** — replication lag, dead tuples across 30 servers simultaneously
2. **SQL Server config enforcement** — MAXDOP, max memory, Query Store ON across entire fleet
3. **Schema migration deployment** — `serial: 1`, validation step after each server, rollback if validation fails

---

# ═══════════════════════════════════════════
# PART 8 — GRAFANA / SPLUNK / LOKI (NEW)
# ═══════════════════════════════════════════

## The One-Liner
> *"I use Telegraf to collect SQL Server metrics → InfluxDB → Grafana for dashboards and alerting. For logs I push via Splunk HEC from Python scripts and ship error logs via Universal Forwarder. Loki is the lightweight alternative — Promtail ships logs, LogQL filters them, and Grafana is the UI. I'm strong on Splunk and Grafana; Loki I understand architecturally and would be operational in a day."*

## Tool Selection — Say This Crisp
| Need | Tool |
|---|---|
| Time-series dashboards + alerting | **Grafana** + Telegraf + InfluxDB |
| Log search, correlation, compliance | **Splunk** |
| Lightweight cloud-native log aggregation | **Loki** + Promtail + Grafana |
| Push events from scripts | **Splunk HEC** (HTTPS POST) |
| Ship log files from servers | **Promtail** (Loki) or **Universal Forwarder** (Splunk) |

## Grafana Key Points
```
Architecture:
  SQL Server → Telegraf [inputs.sqlserver] → InfluxDB → Grafana

Key DBA panels to build:
  • Page Life Expectancy → alert threshold at 300
  • AG Redo Queue → alert at >100MB
  • Batch Requests/sec → trend baseline
  • Top Wait Types → bar chart from wait stats
  • Disk space per volume → gauge panels

Alerts:
  Alert Rules → Evaluation group → Contact points (email / PagerDuty / Slack)
```

## Splunk Key Points
```
Architecture:
  Scripts → HEC (HTTPS POST JSON) → Splunk Indexer → Search Head → Dashboards
  Log files → Universal Forwarder → Splunk Indexer

What I've built in Splunk:
  • SPL dashboards: AG health, top waits, backup SLA, error log trends
  • Saved searches: PLE < 300 → email alert; Severity 17+ → PagerDuty
  • HEC pipeline from Python ship AG health + wait stats every 5 min
```

## Splunk SPL — Key Queries to Cite
```splunk
-- AG failover events
index=sql_errorlog "Availability Group" ("failover" OR "role change")
| table _time, host, _raw | sort -_time

-- PLE monitoring
index=sql_health counter_name="Page life expectancy"
| stats latest(cntr_value) AS PLE BY host | where PLE < 300

-- AG replicas not synchronized
index=sql_health sourcetype="dba:sql:ag_health" sync_state!="SYNCHRONIZED"
| table server, replica, sync_state, redo_queue_mb
```

## Loki Key Points
```
Architecture:
  Log files → Promtail (agent) → Loki (storage) → Grafana (LogQL queries)

Loki vs Splunk:
  • FREE vs expensive license
  • Indexes LABELS only (not full text) → cheap but slower full-text search
  • LogQL is like a simpler SPL
  • Native Grafana data source — same UI for metrics + logs

Key LogQL:
  {job="mssql_errorlog"} |= "Error" != "Login failed"   -- filter logs
  {job="mssql_errorlog"} | regexp `severity: (?P<sev>\d+)` | sev > 16
  count_over_time({job="mssql_errorlog"} |= "Error" [5m])
```

## Bridge Answer for Loki Gap
> *"I haven't used Loki in production specifically, but the architecture is identical to what I know — Promtail is the equivalent of a Splunk Universal Forwarder, LogQL is Loki's SPL, and Grafana is already my dashboarding tool. I'd have a working Loki setup in a day given my background."*

---

# ═══════════════════════════════════════════
# PART 9 — POSTGRESQL & MYSQL (Quick Bridging)
# ═══════════════════════════════════════════

## PostgreSQL Key Points
```sql
-- Slow queries
SELECT query, total_exec_time/calls AS avg_ms FROM pg_stat_statements
ORDER BY total_exec_time DESC LIMIT 10;

-- Blocking
SELECT blocked.pid, blocked.query, blocking.pid AS blocking_pid
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking ON blocking.pid = ANY(pg_blocking_pids(blocked.pid))
WHERE blocked.wait_event_type = 'Lock';

-- Kill: SELECT pg_cancel_backend(pid);  pg_terminate_backend(pid);
-- Replication lag: SELECT (sent_lsn - replay_lsn) AS lag_bytes FROM pg_stat_replication;
```

**Autovacuum:** PostgreSQL MVCC creates dead tuples. Default scale_factor=0.20 too conservative for large tables. Tune to 0.01–0.05 per table. VACUUM (VERBOSE, ANALYZE) tablename to run manually.

**PgBouncer:** Connection pooler, port 6432. Transaction mode = OLTP best. Built into Azure Flexible Server.

## MySQL Key Points
```sql
SHOW SLAVE STATUS\G   -- Check: Slave_IO_Running=Yes, Slave_SQL_Running=Yes, Seconds_Behind_Master=0
SHOW ENGINE INNODB STATUS\G  -- Buffer pool, lock waits, deadlocks
SHOW FULL PROCESSLIST;       -- Running queries
```
**innodb_flush_log_at_trx_commit=1** (banking/production ALWAYS — ACID). Never use 2 in financial systems.

---

# ═══════════════════════════════════════════
# PART 10 — RAPID-FIRE Q&A (Speak Out Loud)
# ═══════════════════════════════════════════

**Q: AG vs FCI?**
> AG = database-level HA, no shared storage, readable secondaries. FCI = instance-level HA, shared storage, no readable secondaries.

**Q: Log Send Queue vs Redo Queue?**
> Send Queue = log not yet sent to secondary → affects RPO. Redo Queue = log received but not applied → affects RTO.

**Q: Query suddenly 10x slower?**
> 1. Query Store → plan changed? 2. Statistics stale? 3. Blocking? 4. Parameter sniffing? 5. Data volume change?

**Q: Parameter sniffing — what and fix?**
> SQL compiles plan for first param value; bad for others. Fix: OPTIMIZE FOR UNKNOWN, force good plan via Query Store, or WITH RECOMPILE.

**Q: Stored procedure suddenly slow — steps?**
> Check `sys.dm_exec_procedure_stats` → get plan → compare with Query Store → force good plan. Check statistics update as trigger. Temp fix: sp_query_store_force_plan. Root fix: covering index or query rewrite.

**Q: XACT_ABORT ON — why?**
> Auto-rolls back entire transaction on any runtime error. Without it — only the failing statement rolls back, transaction stays open → partial data + held locks.

**Q: sp_executesql vs EXEC()?**
> sp_executesql is parameterised → SQL injection safe + plan reuse. EXEC() is string concatenation → injection risk, no reuse. Always use sp_executesql.

**Q: #temp vs @tablevar?**
> Temp table has real statistics → good plans for large data. Table variable always estimated 1 row → terrible plans for anything > 100 rows. Use #temp when in doubt.

**Q: How do you automate DB health checks?**
> Python + pyodbc loop over server list → query DMVs (AG health, wait stats, backup freshness, disk) → push to Splunk HEC as JSON events → Grafana dashboards for visualization → alerts trigger email/PagerDuty.

**Q: What is Ansible?**
> Agentless automation tool — YAML playbooks over SSH. I use it for: PostgreSQL config enforcement across fleets, backup verification, schema deployments with serial rollout. Always --check --diff before production.

**Q: Linux commands for DB?**
> systemctl status/restart for services, journalctl -u for live service logs, tail -f errorlog, iostat -xz for I/O, iotop for I/O by process, df -h for disk space.

**Q: Grafana vs Splunk vs Loki?**
> Grafana = visualisation layer (needs data source). Splunk = enterprise log aggregation + SIEM, expensive. Loki = lightweight free log backend, native Grafana integration, indexes labels not full text.

**Q: L3 escalation process?**
> Acknowledge → triage (5 queries: AG, blocking, disk, CPU, log space) → contain (least invasive first) → communicate every 15 min → recover → RCA in 24h. No irreversible action without authorization.

**Q: Should we force failover?**
> Before I say yes: Is primary truly unrecoverable? What's the redo queue (= potential data loss)? Do I have business authorization? Only then execute FORCE_FAILOVER_ALLOW_DATA_LOSS.

**Q: RCSI?**
> Database-level setting — readers use TempDB row versions, don't block writers. Best choice for OLTP. Zero app code changes. Enable: ALTER DATABASE [DB] SET READ_COMMITTED_SNAPSHOT ON.

**Q: Index maintenance thresholds?**
> < 5% = nothing. 5–30% = REORGANIZE. > 30% = REBUILD (WITH ONLINE=ON in Enterprise).

**Q: PLE — target?**
> Page Life Expectancy. Modern target = Buffer Pool GB × 150. Sudden drop = large scan flushed buffer pool. Monitor via sys.dm_os_performance_counters.

**Q: TempDB best practices?**
> 1 file per logical CPU (max 8), all equal size and auto-growth, dedicated drive, separate from user DB files.

**Q: MAXDOP and Cost Threshold?**
> MAXDOP = cores per NUMA node (typically 4–8 for OLTP). Cost Threshold default=5 is too low — raise to 40–50. `EXEC sp_configure 'max degree of parallelism', 4; EXEC sp_configure 'cost threshold for parallelism', 50; RECONFIGURE;`

**Q: CDC vs Change Tracking vs Replication?**
> CDC = full before/after row values, log-based, 3-day retention, no push. Change Tracking = key + flag only, very lightweight. Replication = pushes to subscriber, full rows, network overhead.

**Q: PostgreSQL autovacuum?**
> Reclaims dead tuples from MVCC. Default 20% threshold too conservative for large tables. Tune per-table to 1–5%. VACUUM (VERBOSE, ANALYZE) to force manually.

**Q: MySQL innodb_flush_log_at_trx_commit?**
> 1 = ACID (flush per commit). 2 = performance risk (OS buffer, flush 1x/sec = 1s data loss on crash). Banking ALWAYS = 1.

---

# ═══════════════════════════════════════════
# PART 11 — 6 KEY STAR STORIES (Pick Based on Question)
# ═══════════════════════════════════════════

## Story A: P1 — Listener Down at Market Open (Best L3 Story)
**When asked:** "Tell me about a major incident" / "L3 experience"
> **S:** 7:55 AM — P1, trading app timeouts, 5 min to market open.
> **A:** Joined bridge. Grafana → AG listener OFFLINE (not SQL). `Get-ClusterResource` showed listener Failed. `Start-ClusterResource` → online in 30 seconds.
> **R:** Restored 7:59:50. Zero trading impact. Added WSFC monitoring to Grafana. RCA at 10 AM.

## Story B: SP Performance Regression (Best Performance Story)
**When asked:** "SP performance problem" / "parameter sniffing"
> **S:** Critical trading SP, 200K daily calls, went from 50ms to 8 seconds overnight.
> **A:** `dm_exec_procedure_stats` → plan changed at 2 AM after stats update. Query Store → found new plan had key lookup on 50M-row table. `sp_query_store_force_plan` → restored 48ms immediately (no deployment). Root fix: added INCLUDE columns to index that evening.
> **R:** 4-minute trading impact. Fixed without app deployment. Added QS regression alert to Grafana.

## Story C: Grafana Alert Caught Silent AG Problem (Best Monitoring Story)
**When asked:** "Proactive monitoring example"
> **S:** Grafana alertfired: AG redo queue > 10GB. No user complaints yet.
> **A:** `iostat` on secondary → disk await 800ms. `dm_io_virtual_file_stats` → log file 780ms write stall. Failing SAN volume. Suspended redo, infra replaced disk, resumed.
> **R:** Caught at 14GB. If missed, primary failure = 80GB+ data loss. Zero user impact. Added disk write stall alert at 50ms threshold.

## Story D: Performance Degradation — ETL Blocking (Quick Win Story)
**When asked:** "Performance troubleshooting at 2 PM"
> **A:** Blocking chain → ETL doing full table scan → LCK_M_U on Orders table → lock escalation. Killed ETL, added index, rescheduled ETL to off-hours, enabled RCSI.
> **R:** Response normalized in 10 minutes.

## Story E: Ansible for Config Enforcement (Best Automation Story)
**When asked:** "How did you improve consistency/automation?"
> **S:** Inherited 30 PostgreSQL servers, 12 different config variants. Silent perf issues from inconsistent autovacuum.
> **A:** Ansible playbook audit found all variants. Agreed on standards with team. `--check --diff` first. `serial: 3` rollout with monitoring after each batch. Weekly drift-detection cron run.
> **R:** 30 servers aligned in 1 day. Dead-tuple count reduced 60% fleet-wide in 2 weeks.

## Story F: Python HEC Pipeline (Best Scripting Story)
**When asked:** "Automation experience" / "monitoring fleet"
> **S:** 60 SQL servers, 2 hours/day manual checks, no central visibility.
> **A:** Python + pyodbc polling all 60 instances in parallel → AG health, backup freshness, disk, waits → Splunk HEC every 5 min → Grafana dashboards → PagerDuty alerts.
> **R:** 2 hr/day → zero. MTTR reduced from 45 min (user reports) to 8 min (automated alert before impact).

---

# ═══════════════════════════════════════════
# PART 12 — BRIDGE ANSWERS (Gap Handling)
# ═══════════════════════════════════════════

**"Any experience with Loki?"**
> *"Not in production yet — our stack uses Splunk. But I understand Loki's architecture completely — Promtail ships logs like a Universal Forwarder, LogQL filters logs like SPL, and Grafana is already my dashboarding tool. I'd configure a working Loki pipeline in a day."*

**"How much Ansible experience do you have?"**
> *"I've written Ansible playbooks for PostgreSQL health checks, SQL Server configuration enforcement, and MySQL backup verification. I use inventory files for server groups, Ansible Vault for credentials, handlers for service restarts, and always run --check --diff before production DB changes."*

**"Linux experience depth?"**
> *"I manage Linux-hosted PostgreSQL and MySQL regularly — systemctl for service management, iostat/iotop for I/O triage, journalctl for log analysis, cron for automation. SQL Server on Linux I'm comfortable with — I know the key paths and service management. I'm a DBA-level Linux user, not a sysadmin, but everything a DBA needs on Linux I handle confidently."*

**"Have you scripted with Python for DBA work?"**
> *"Yes — I've built Python monitoring pipelines using pyodbc for SQL Server and psycopg2 for PostgreSQL, collecting AG health, wait stats, and backup status, then pushing to Splunk via HEC as JSON. I also generate HTML health reports via Pandas and email them to the team daily."*

**"Your experience vs the years required?"**
> *"My X years have been 100% hands-on production DBA — 24/7 on-call, real P1 incidents, production AG clusters, Azure SQL MI, automation. I haven't spent time in dev/test or project management roles. Focused production years deliver more relevant depth than mixed-role years."*

---

# ═══════════════════════════════════════════
# PART 13 — CLOSING QUESTIONS TO ASK THEM
# ═══════════════════════════════════════════

> 1. *"What does the DB fleet look like — how many servers, which engines, on-prem vs Azure?"*
> 2. *"What monitoring stack is currently in use — Grafana, Splunk, or something else?"*
> 3. *"What are the team's biggest automation gaps that this role is expected to close?"*
> 4. *"What does L3 escalation typically look like — bridge call process, RCA expectations?"*
> 5. *"What's the AG topology in production — 2-node, 3-node, geo-distributed?"*

---

# ═══════════════════════════════════════════
# 🚨 LAST 5 MINUTES BEFORE YOU WALK IN
# ═══════════════════════════════════════════

## Say These Out Loud One Final Time:

1. **Opening pitch** → 30 seconds, confident, covers all 5 JD points
2. **L3 framework** → "Acknowledge, triage, contain, communicate every 15 min, recover, RCA"
3. **Ansible one-liner** → "Agentless, YAML, --check --diff, serial 1 for DB changes, Vault for secrets"
4. **Splunk/Loki one-liner** → "I've built HEC pipelines and Splunk dashboards. Loki = lightweight alternative, Promtail + LogQL + Grafana"
5. **SP one-liner** → "NOCOUNT ON, XACT_ABORT ON, TRY/CATCH/THROW, sp_executesql"

## Your 5 Numbers (Personalise Before Walking In)
- **Fleet size:** "X SQL Servers / Y PostgreSQL servers"
- **Largest DB:** "X TB"
- **Team size:** "X DBAs / supporting X applications"
- **Incident count:** "Handled X P1s / L3 escalations"
- **Automation coverage:** "X% of fleet monitored via automated pipeline"

---

# 💪 YOU ARE READY. GO GET IT.
```
Every answer: Concept first → example from experience → one-liner close.
Every scenario: STAR format — Situation, Action, Result (skip Task, it's implied).
Every gap: Bridge confidently — "Not in prod, but architecturally I know this exactly."
Every silence from interviewer: Don't fill it. Let your answer stand.
```
