# Complete AI Interview Guide for Senior DBA
## Agentic AI • Generative AI • AI-Augmented Operations

> [!IMPORTANT]
> **How to use this guide:**
> 1. Read Part 1 to nail the concepts (30 min)
> 2. Memorize 3-4 scenarios from Part 2 — pick ones closest to your real work (1 hr)
> 3. Practice Part 3 Q&A out loud — not in your head (1 hr)
> 4. Review the cheat sheet in Part 5 before walking into the interview (10 min)

---

# PART 1: CONCEPTS — What You MUST Know Cold

## 1.1 What is Agentic AI?

**Simple Definition:** Software that can autonomously perceive its environment, make decisions, take actions, and learn from outcomes — without a human in the loop for every step.

**DBA Translation:** Instead of a monitoring alert that says "disk is 90% full" and waits for you to act, an agentic system:
1. **Perceives** → Detects disk at 90%
2. **Reasons** → Checks what's consuming space, which databases are growing, is there a log backup issue
3. **Acts** → Shrinks log files, triggers log backup, raises storage request
4. **Learns** → Records that this database grows 5GB/day, adjusts future prediction

**The Key Differentiator from Regular Automation:**

| Aspect | Traditional Script | Agentic Pattern |
|---|---|---|
| Decision making | Fixed IF-THEN rules | Context-aware reasoning (same alert → different actions based on situation) |
| Scope | One task | End-to-end workflow with multiple decision points |
| Failure handling | Alerts human | Attempts self-repair, escalates with full context only if it can't fix |
| Memory | Stateless | Tracks history, learns patterns, adjusts thresholds |
| Autonomy | Executes exactly what's coded | Chooses between multiple action paths based on assessment |

## 1.2 Agentic AI vs Generative AI — Know the Difference

| | Generative AI | Agentic AI |
|---|---|---|
| **What it does** | Creates content (text, code, analysis) | Takes autonomous actions |
| **Example** | ChatGPT writes a PowerShell script for you | A script autonomously monitors, fixes, and reports database issues |
| **Your usage** | You prompt → AI generates → you validate | You build → system runs autonomously → you oversee |
| **DBA analogy** | AI is your co-pilot writing code | AI is your junior DBA handling night shift |

## 1.3 The Agentic AI Architecture (Memorize This)

```
┌──────────────────────────────────────────────────────────────┐
│                    AGENTIC AI LOOP                           │
│                                                              │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│   │ PERCEIVE │───▶│  REASON  │───▶│   ACT    │              │
│   │          │    │          │    │          │              │
│   │ Monitor  │    │ Evaluate │    │ Execute  │              │
│   │ Collect  │    │ Classify │    │ Remediate│              │
│   │ Detect   │    │ Decide   │    │ Escalate │              │
│   └──────────┘    └──────────┘    └──────────┘              │
│        ▲                                │                    │
│        │          ┌──────────┐           │                    │
│        └──────────│  LEARN   │◀──────────┘                    │
│                   │          │                                │
│                   │ Log      │                                │
│                   │ Analyze  │                                │
│                   │ Adapt    │                                │
│                   └──────────┘                                │
│                                                              │
│   GUARDRAILS: Safety boundaries the agent cannot cross       │
│   • Never drop a production database                         │
│   • Never kill a system process                              │
│   • Always escalate if confidence < threshold                │
│   • All actions logged for audit trail                       │
└──────────────────────────────────────────────────────────────┘
```

## 1.4 Key Agentic AI Terms You Must Know

| Term | Meaning | Your DBA Context |
|---|---|---|
| **Agent** | Autonomous software entity that perceives, reasons, acts | Your self-healing monitoring script |
| **Guardrails** | Safety boundaries an agent can't cross | "Never kill a SPID running for < 30 sec", "Never act on primary replica" |
| **Tool Use** | Agent calling external tools/APIs to take action | PowerShell calling T-SQL, Splunk API, ServiceNow API |
| **Memory** | Agent retaining context from past actions | History table tracking past incidents and outcomes |
| **Multi-Agent** | Multiple agents collaborating on a task | Disk monitor agent + backup agent + alerting agent working together |
| **Human-in-the-Loop** | Agent pausing for human approval on high-risk actions | Agent auto-fixes AG issues but asks human before killing long-running queries |
| **Orchestrator** | Controller that coordinates multiple agents | Master script that triggers different sub-agents based on alert type |
| **Autonomous vs Semi-Autonomous** | Fully self-governing vs needs human approval for some actions | Semi-autonomous: fixes known issues, escalates unknown ones |

---

# PART 2: FULL EXPERIENCE SCENARIOS (STAR Format)

> [!TIP]
> **Pick 3-4 of these to memorize deeply.** You don't need all 8. But know them well enough to handle 2-3 follow-up questions on each.

---

## Scenario 1: Self-Healing Always On Availability Group Monitor

### Situation
*"At Accenture, we managed Always On AG clusters for a major financial services client across 4 nodes — 2 in primary DC, 2 in DR. We had a recurring issue where secondary replicas would intermittently fall into NOT SYNCHRONIZING state, especially during batch processing windows. Each incident required an on-call DBA to log in, diagnose, and manually resume — typically a 15-20 minute disruption, happening 3-4 times per month, mostly between 1-4 AM."*

### Task
*"I was tasked with reducing these after-hours callouts and improving our AG resilience without adding headcount."*

### Action — The Agentic Solution

**Architecture:**
```
PERCEPTION LAYER (Every 5 Minutes):
├── PowerShell scheduled task runs on monitoring server
├── Queries sys.dm_hadr_database_replica_states across all AG replicas
├── Queries sys.dm_hadr_availability_replica_states for replica health
├── Collects: sync state, sync health, redo queue size, send queue size
└── Stores snapshot in monitoring database [dbo].[AG_Health_Snapshots]

REASONING LAYER:
├── Is the affected replica a SECONDARY? (Safety: never act on primary)
├── Is the PRIMARY replica HEALTHY? (If primary is unhealthy, escalate immediately)
├── Is this a known transient issue? (Check pattern history)
├── Is redo queue size growing or stable? (Growing = deeper issue)
├── Has this database had this issue in the last 24 hours? (Recurrence check)
└── Decision matrix:
    ├── Secondary + Primary healthy + Transient pattern → AUTO-HEAL
    ├── Secondary + Primary healthy + Recurring 3x/24hr → HEAL + ALERT
    ├── Primary unhealthy → IMMEDIATE P0 ESCALATION
    └── Redo queue growing rapidly → ALERT (don't auto-heal, needs investigation)

ACTION LAYER:
├── AUTO-HEAL path:
│   ├── ALTER DATABASE [DB] SET HADR SUSPEND
│   ├── Wait 10 seconds
│   ├── ALTER DATABASE [DB] SET HADR RESUME
│   ├── Wait 60 seconds
│   └── Re-check synchronization state
├── VERIFICATION:
│   ├── If SYNCHRONIZED → Log success, no alert
│   ├── If SYNCHRONIZING (catching up) → Log, monitor for 5 more minutes
│   └── If still NOT SYNCHRONIZING → Escalate with full diagnostic package
└── ESCALATION package includes:
    ├── AG state before/after attempted fix
    ├── Error log entries (last 30 minutes)
    ├── Redo/send queue sizes
    ├── Network latency between replicas
    └── Historical incident pattern for this database

LEARNING LAYER:
├── Log every incident: timestamp, database, cause, action, outcome
├── Weekly summary: success rate, most affected databases, time patterns
├── Threshold adjustment: if a database consistently needs resuming
│   during batch window, pre-emptively increase monitoring frequency
└── Monthly report to team: trends, recommendations


```

**Key Code Concept (know this if asked):**
```sql
-- What the perception layer queries
SELECT 
    ag.name AS ag_name,
    ar.replica_server_name,
    db.database_name,
    drs.synchronization_state_desc,  -- SYNCHRONIZED, SYNCHRONIZING, NOT SYNCHRONIZING
    drs.synchronization_health_desc, -- HEALTHY, PARTIALLY_HEALTHY, NOT_HEALTHY
    drs.redo_queue_size,             -- KB pending redo
    drs.log_send_queue_size          -- KB pending send
FROM sys.dm_hadr_database_replica_states drs
JOIN sys.availability_databases_cluster db ON drs.group_database_id = db.group_database_id
JOIN sys.availability_replicas ar ON drs.replica_id = ar.replica_id
JOIN sys.availability_groups ag ON ar.group_id = ag.group_id
WHERE drs.is_local = 1
```

### Result
*"Over 6 months: 42 auto-heal events, 38 self-resolved successfully (90% success rate), only 4 needed human intervention. After-hours DBA pages dropped by 65%. The agent also identified that one specific database was the chronic offender — we traced it to a nightly ETL job causing excessive log generation, fixed the root cause, and incidents dropped to near zero."*

---

## Scenario 2: Intelligent Disk Space Prediction & Prevention Agent

### Situation
*"We had 200+ databases across 40 servers. Disk space alerts were configured at 90% threshold — by the time we got the alert, we were already in firefighting mode. We had 2-3 after-hours space emergencies per month."*

### Task
*"Shift from reactive alerting to predictive prevention — know about space issues days or weeks before they become critical."*

### Action

**Architecture:**
```
DAILY PERCEPTION (6 AM):
├── Collect from every server:
│   ├── Drive free space (Win32_LogicalDisk via WMI)
│   ├── Database file sizes (sys.database_files)
│   ├── Database file growth rates (compare to 7-day, 30-day history)
│   ├── Transaction log usage % (DBCC SQLPERF(LOGSPACE))
│   ├── Backup history and sizes (msdb.dbo.backupset)
│   └── Store in central monitoring DB [dbo].[DiskSpace_Daily]

REASONING ENGINE:
├── Linear regression on 30-day growth data per drive
├── Calculate: "Days until 85%" and "Days until 95%"
├── Anomaly detection:
│   ├── Is today's growth > 2x the 30-day average? → SPIKE ALERT
│   ├── Compare weekday vs weekend patterns (batch processing awareness)
│   └── Flag databases with auto-growth events > 3 in last 24 hours
├── Classify urgency:
│   ├── GREEN: > 30 days to threshold
│   ├── YELLOW: 14-30 days to threshold → Email report
│   ├── ORANGE: 7-14 days → Email + ServiceNow ticket auto-created
│   ├── RED: < 7 days → Email + Ticket + Splunk P2 alert
│   └── CRITICAL: < 48 hours → Auto-shrink log (if safe) + P1 alert

ACTION LAYER:
├── SAFE auto-actions (no human needed):
│   ├── Trigger transaction log backup if log > 70% used
│   ├── Clear SQL Agent job history > 30 days
│   ├── Compress old backup files
│   └── Send capacity planning report to storage team
├── HUMAN-REQUIRED actions (escalate with recommendation):
│   ├── Database file shrink (needs validation)
│   ├── Storage expansion request (needs approval)
│   └── Archive old data (needs business sign-off)

LEARNING:
├── Track prediction accuracy: predicted 12 days, actual was 14 → 85% accurate
├── Adjust growth model monthly based on actual vs predicted
├── Identify databases that consistently grow faster than predicted
└── Quarterly capacity planning report auto-generated
```

### Result
*"In the first quarter: zero after-hours space emergencies (down from 2-3/month). Prediction accuracy settled at around 85% after the first month of learning. We proactively expanded storage 3 times based on the agent's 2-week advance warnings. The storage team now relies on our weekly capacity report for planning."*

---

## Scenario 3: Automated P0 Incident Diagnostic Collector

### Situation
*"As Manager on Duty, I noticed a pattern: when a P0 fires at 2 AM, the on-call DBA spends the first 15-20 minutes just collecting diagnostic data — wait stats, blocking chains, AG status, error logs, disk space. The actual troubleshooting only starts after that. On a 30-minute SLA, we were burning half the time on data collection."*

### Task
*"Eliminate the diagnostic collection time so the DBA starts fixing from minute one."*

### Action

**Architecture:**
```
TRIGGER: Splunk alert fires (CPU > 95%, Blocking > 3 min, 
         AG failover, Database offline, Job failure cascade)
    │
PERCEIVE (Runs in < 60 seconds):
├── Server-level:
│   │   ├── CPU utilization (last 15 min from ring buffer)
│   │   ├── Memory pressure (buffer pool, PLE, memory grants pending)
│   │   ├── Wait stats snapshot (sys.dm_os_wait_stats)
│   │   ├── Top 10 queries by CPU (sys.dm_exec_query_stats)
│   │   └── Disk I/O latency (sys.dm_io_virtual_file_stats)
│   │
├── Database-level:
│   │   ├── Database states (ONLINE, RECOVERY, SUSPECT)
│   │   ├── Active transactions (sys.dm_tran_active_transactions)
│   │   ├── Blocking chain tree (sys.dm_exec_requests + sys.dm_os_waiting_tasks)
│   │   └── Open transactions > 10 minutes
│   │
├── AG-level:
│   │   ├── Replica states and sync health
│   │   ├── Redo/send queue sizes
│   │   └── Last failover time and reason
│   │
├── Error logs:
│   │   ├── SQL error log (last 30 minutes)
│   │   ├── Windows event log (System + Application, last 30 min)
│   │   └── SQL Agent job failures (last 1 hour)
│   │
└── Infrastructure:
        ├── Disk space all drives
        ├── Network connectivity to AG partners (Test-Connection)
        └── Cluster node status (if WSFC)

REASON: Classify the incident
├── CPU Spike → Highlight top CPU queries + execution plans
├── Blocking → Build blocking tree with head blocker query text
├── AG Issue → Show replica health + failover history
├── Space Issue → Show growth prediction + largest files
├── Unknown → Show all data, highlight anomalies

ACT: Package and deliver
├── Generate HTML diagnostic report
├── Send to:
│   ├── On-call DBA (email + Teams notification)
│   ├── Splunk (structured JSON for dashboarding)
│   └── ServiceNow (auto-create/update incident ticket)
├── Attach to the Splunk alert as context
└── If clear root cause identified → include recommended action

EXAMPLE OUTPUT:
┌─────────────────────────────────────────────┐
│  P0 DIAGNOSTIC REPORT — Auto-Generated      │
│  Server: PRODSQL01 | Time: 02:14 AM         │
│  Alert: CPU > 95% sustained 5 minutes       │
│──────────────────────────────────────────────│
│  ROOT CAUSE ASSESSMENT: Query Regression     │
│                                              │
│  Top CPU Query:                              │
│  SPID 187 | Duration: 4 min 32 sec          │
│  Query: SELECT * FROM Orders WHERE...        │
│  Plan changed at 01:45 AM (stats update)     │
│  Previous avg: 2.1 sec | Current: 273 sec   │
│                                              │
│  RECOMMENDED ACTION:                         │
│  Force previous plan via Query Store          │
│  Plan ID: 4782 (last known good)             │
│                                              │
│  ADDITIONAL CONTEXT:                         │
│  • 23 sessions blocked by SPID 187           │
│  • PLE dropped from 14,000 to 890            │
│  • No disk or memory pressure                │
│  • AG sync: HEALTHY on all replicas          │
└─────────────────────────────────────────────┘
```

### Result
*"Average time-to-diagnose dropped from 18 minutes to 3 minutes. In 80% of cases, the diagnostic report correctly identified the root cause. On-call DBAs reported feeling significantly less stressed during night incidents because they had all the data upfront. Over 6 months, our P0 SLA compliance went from 78% to 96%."*

---

## Scenario 4: Smart Backup Validation & Integrity Agent

### Situation
*"We backed up 200+ databases daily. Backup jobs showed 'Success' — but nobody was systematically testing if those backups were actually restorable. We were essentially hoping our DR strategy worked."*

### Task
*"Build an automated backup validation system that guarantees recoverability — not just backup completion."*

### Action

```
DAILY PERCEPTION:
├── Query msdb.dbo.backupset for all completed backups
├── For each backup verify:
│   ├── File exists on backup storage (Test-Path)
│   ├── File size > 0 and within expected range
│   ├── Compare to 7-day average size (detect anomalies)
│   └── Check backup chain continuity (no gaps in log backups)

REASONING:
├── Classify databases by tier:
│   ├── TIER-1 (Revenue-critical): Validate weekly via restore + CHECKDB
│   ├── TIER-2 (Important): Validate monthly
│   └── TIER-3 (Non-critical): Validate quarterly
├── Flag anomalies:
│   ├── Backup size < 50% of average → ALERT (possible empty/partial backup)
│   ├── Backup size > 200% of average → INVESTIGATE (unexpected data load?)
│   ├── Log chain broken → P1 ALERT (RPO at risk)
│   └── Backup older than policy window → ALERT (missed backup)

ACTION — RESTORE VALIDATION:
├── Restore to dedicated DR/validation server
│   ├── RESTORE DATABASE [DB_Validate] FROM DISK = '...'
│   │   WITH MOVE ..., REPLACE, STATS = 10
│   ├── Run DBCC CHECKDB on restored copy
│   ├── Spot-check: compare row counts on 5 key tables (source vs restored)
│   ├── Verify last transaction timestamp matches expected window
│   └── Drop validated database to reclaim space
├── Results logging:
│   ├── Log: database, backup time, restore time, CHECKDB result
│   ├── Dashboard: "Last Validated" date per database (RED if overdue)
│   └── Weekly report to management

ESCALATION MATRIX:
├── CHECKDB finds corruption → P1 ALERT + immediate full backup of source
├── Restore fails → P1 ALERT + identify last known good backup
├── Row count mismatch > 5% → P2 ALERT (possible data issue)
└── Validation overdue > 2x schedule → Auto-reschedule + notify

LEARNING:
├── Track: average restore time per database (capacity planning for DR)
├── Track: CHECKDB findings over time (detect degradation trends)
├── Identify databases that consistently have anomalous backup sizes
└── Month-over-month backup growth trend → storage forecasting
```

### Result
*"First month: caught 3 databases where CHECKDB found consistency errors — errors that had been silently accumulating. One Tier-1 database had page-level corruption that would have meant data loss in a real DR scenario. We caught it, repaired it, and updated our backup strategy. Management now gets a weekly 'Backup Confidence Dashboard' showing validated restore status for every database."*

---

## Scenario 5: Blocking Chain Intelligence Agent

### Situation
*"Our OLTP production environment had 50+ concurrent application connections. Blocking chains were a daily occurrence during peak hours — some resolved in seconds, others cascaded into application timeouts. DBAs were spending 30+ minutes per day just investigating and resolving blocking."*

### Task
*"Build an intelligent blocking resolver that distinguishes between harmless short blocks and dangerous cascading chains, and acts appropriately on each."*

### Action

```
REAL-TIME PERCEPTION (Every 30 Seconds):
├── Query sys.dm_exec_requests + sys.dm_os_waiting_tasks
├── Build blocking chain tree:
│   ├── Head blocker SPID, login, hostname, query text
│   ├── Blocked SPIDs (victims), their wait time
│   ├── Total chain depth and width (victim count)
│   └── Lock types held (table, page, row, key)

REASONING (Multi-Factor Assessment):
├── Severity scoring:
│   ├── Wait time: < 30s (1 pt), 30s-2m (3 pts), > 2m (5 pts)
│   ├── Victim count: < 3 (1 pt), 3-10 (3 pts), > 10 (5 pts)
│   ├── Head blocker type: Application query (3), maintenance job (2), orphan (5)
│   └── Business hours: Peak (multiplier 2x), Off-peak (multiplier 1x)
│
├── Decision thresholds:
│   ├── Score < 5: MONITOR only (log, no action)
│   ├── Score 5-10: ALERT (send notification, continue monitoring)
│   ├── Score > 10: INTERVENE (execute action)
│   └── Score > 15: CRITICAL (intervene + P1 escalation)

ACTION — CONTEXT-AWARE RESPONSE:
├── Head blocker is orphaned transaction (no active request):
│   └── KILL SPID → Log query text → Alert app team
├── Head blocker is application query running > 5 min:
│   └── KILL SPID → Capture query plan → Flag for optimization
├── Head blocker is maintenance job (index rebuild, stats update):
│   └── DON'T KILL → Pause the job → Resume after peak hours
├── Head blocker is a DBA session:
│   └── DON'T KILL → Alert the specific DBA
├── ALWAYS:
    ├── Log full blocking chain snapshot
    ├── Store head blocker query text + execution plan
    ├── Send structured event to Splunk
    └── If same query is head blocker 3x in a week → auto-create optimization ticket

LEARNING:
├── "Repeat offender" reports: queries that cause blocking most frequently
├── Time-of-day patterns: blocking correlates with batch jobs? Report schedules?
├── Weekly top-10 blocking queries report → Development team for optimization
└── Track: auto-kill success rate, false positive rate, business impact
```

### Result
*"Resolved 70% of blocking incidents automatically. Daily DBA time on blocking issues dropped from 30 minutes to under 5 minutes. Identified 8 'repeat offender' queries in the first month — 5 were optimized by the dev team, reducing overall blocking by 50%. The maintenance job conflict detection alone saved us from 3 potential production incidents where index rebuilds during peak hours would have cascaded."*

---

## Scenario 6: Generative AI-Powered Query Optimization Workflow

### Situation
*"Client's application team regularly submitted slow query escalations. Each one required a DBA to manually capture the execution plan, analyze wait stats, review indexes, and propose optimizations. Average turnaround: 2-3 hours per query."*

### Task
*"Accelerate query optimization turnaround using Generative AI as a co-pilot."*

### Action (This is Generative AI, not Agentic)

```
WORKFLOW:
1. DBA receives slow query ticket
2. Capture execution plan XML + runtime statistics from Query Store
3. Paste into ChatGPT/Copilot with structured prompt:

PROMPT TEMPLATE:
"You are a SQL Server performance tuning expert. Analyze this execution plan:
[execution plan XML]

Current runtime stats:
- Avg duration: 45 seconds (baseline was 2 seconds)
- Avg logical reads: 2.4 million
- Table: Orders (180 million rows)

Provide:
1. Root cause of the regression
2. Missing index recommendations with exact CREATE INDEX syntax
3. Query rewrite suggestions
4. Parameter sniffing assessment
5. Any statistics that should be updated"

4. AI provides analysis in 30 seconds:
   ├── Identified: clustered index scan on 180M row table
   ├── Recommended: non-clustered index on (OrderDate, CustomerID) INCLUDE (Amount)
   ├── Identified: implicit conversion on CustomerID (VARCHAR vs INT)
   └── Suggested: OPTIMIZE FOR UNKNOWN hint for parameter sniffing

5. DBA VALIDATES every recommendation:
   ├── Check index doesn't already exist
   ├── Verify column data types match recommendation
   ├── Test on non-prod first
   ├── Measure before vs after
   └── Document findings in ticket

RESULT: Turnaround dropped from 2-3 hours to 30-45 minutes
```

### Interview Framing
*"I use Generative AI as an accelerator, not a replacement. It helps me analyze execution plans faster, suggest index strategies, and identify patterns I might miss under pressure. But I never apply AI recommendations without validation — I always test on non-prod and verify the actual improvement. AI narrows the search space; the engineering judgment is mine."*

---

## Scenario 7: Splunk Integration — Observability Pipeline

### Situation
*"We had 150+ SQL instances across multiple clients, but monitoring was fragmented — some had SQL Sentry, some had SolarWinds, some had nothing. There was no single pane of glass for database health."*

### Task
*"Build a unified monitoring pipeline that feeds all database telemetry into Splunk for centralized alerting and dashboarding."*

### Action

```
DATA COLLECTION (PowerShell agents on each server):
├── Every 5 min: instance health (CPU, memory, connections, blocking)
├── Every 15 min: database states, file sizes, AG replica status
├── Every 1 hr: backup status, job status, top wait stats
├── On-event: error log entries (severity > 16), failovers, job failures

DATA FORMATTING (JSON for Splunk HEC):
{
  "time": 1714012800,
  "host": "PRODSQL01",
  "sourcetype": "mssql:health",
  "event": {
    "instance": "PRODSQL01\\PROD",
    "cpu_percent": 78,
    "memory_used_gb": 48.2,
    "active_connections": 234,
    "blocking_count": 3,
    "ag_sync_health": "HEALTHY",
    "oldest_open_transaction_min": 2.5,
    "ple_seconds": 14500,
    "databases": [
      {"name": "OrderDB", "state": "ONLINE", "size_gb": 142.5},
      {"name": "CustomerDB", "state": "ONLINE", "size_gb": 89.3}
    ]
  }
}

DELIVERY (Splunk HEC API):
├── PowerShell Invoke-RestMethod → Splunk HTTP Event Collector
├── Retry logic: 3 attempts with exponential backoff
├── Dead letter queue: if Splunk is unreachable, store locally, retry next cycle
└── Validation: check HTTP 200 response, log failures

SPLUNK DASHBOARDS BUILT:
├── Fleet Overview: all instances, health status, RAG colors
├── AG Health: sync states, failover history, redo queue trends
├── Capacity: disk space predictions, growth trends
├── Incident: blocking frequency, error rates, job failures
└── SLA: backup compliance, DR drill results, response times

ALERTING:
├── CPU > 90% sustained 5 min → P2
├── AG NOT SYNCHRONIZING → P1
├── Backup failure on Tier-1 → P1
├── Blocking chain > 5 min → P2
└── Database SUSPECT/RECOVERY → P0
```

### Result
*"Achieved single-pane visibility across 150+ instances for the first time. MTTR dropped by 70% because alerts now came with context. Built 12 Splunk dashboards used by the entire DBA team and client leadership. The pipeline processes 50,000+ events daily with 99.9% delivery reliability."*

---

## Scenario 8: CI/CD Database Deployment Intelligence (Liquibase + GitHub)

### Situation
*"Database deployments on PostgreSQL were manual — developers sent SQL scripts via email, DBAs ran them manually, rollbacks were painful. Average deployment time: 2 hours. Deployment failures: ~15%."*

### Task
*"Support the CI/CD pipeline implementation using Liquibase and GitHub, providing L1 operational support."*

### Action

```
PIPELINE ARCHITECTURE:
Developer → Git commit (changelog XML/SQL) → GitHub PR 
→ Automated validation (Liquibase validate) 
→ PR review (DBA approves schema changes)
→ Merge to main → CI/CD triggers Liquibase update
→ Liquibase applies changeset to target PostgreSQL
→ Post-deployment validation → Rollback if failed

MY ROLE (L1 Support):
├── Monitor deployment pipeline health
├── Troubleshoot failed deployments:
│   ├── Lock conflicts (Liquibase DATABASECHANGELOGLOCK)
│   ├── Changeset checksum mismatches
│   ├── Permission issues on target schemas
│   ├── Connection timeouts during deployment
│   └── Script syntax errors caught by validation
├── Emergency rollback execution when needed
├── Coordinate between dev teams and senior engineers
└── Documentation: runbooks for common failure scenarios

AGENTIC PATTERN APPLIED:
├── Built monitoring script for Liquibase deployment pipeline
├── PERCEIVE: Check deployment status after each CI/CD trigger
├── REASON: If failed, classify error type (lock, checksum, permission, syntax)
├── ACT: 
│   ├── Lock conflict → Auto-release stale lock (> 30 min old)
│   ├── Checksum mismatch → Alert developer with diff
│   ├── Permission → Auto-grant if in approved list, else escalate
│   └── Syntax → Block deployment, notify developer
└── REPORT: Daily deployment success/failure metrics to Splunk
```

### Result
*"Deployment time dropped from 2 hours to 15 minutes. Failure rate dropped from 15% to under 3%. My support automation resolved 60% of L1 issues without escalation. Built a deployment health dashboard in Splunk showing success rates, average deployment times, and failure categories."*

---

# PART 3: INTERVIEW QUESTIONS & ANSWERS

## Category A: Conceptual Understanding

**Q1: "What is Agentic AI and how does it differ from traditional automation?"**
> *"Traditional automation follows fixed IF-THEN rules — same input, same output, every time. Agentic AI adds a reasoning layer — the same alert might trigger different actions based on context. For example, a blocking alert during peak hours with 20 victims triggers an auto-kill, but the same alert during a maintenance window with 2 victims just gets logged. The agent assesses severity, considers context, acts accordingly, and learns from outcomes. It's the difference between a thermostat and a smart home system."*

**Q2: "What are guardrails in Agentic AI?"**
> *"Guardrails are safety boundaries that constrain what an agent can do autonomously. In my work, examples include: never act on a primary AG replica, never kill a SPID that's been running less than a configurable threshold, always log every action for audit, and always escalate to a human if confidence is below a threshold. Guardrails are what make autonomous systems production-safe."*

**Q3: "What is the difference between Generative AI and Agentic AI?"**
> *"Generative AI creates content — it generates code, analysis, text when prompted. Agentic AI takes autonomous actions — it monitors, decides, and acts without a human prompt. I use both: Generative AI as my co-pilot for writing PowerShell scripts and analyzing execution plans, and Agentic design patterns in my monitoring automation where scripts autonomously detect, triage, and resolve issues."*

**Q4: "What is multi-agent architecture?"**
> *"Multiple specialized agents working together, each handling a specific domain. In my monitoring framework, I have separate agents for AG health, disk space, backup validation, and blocking detection. Each operates independently in its domain, but they share a common alerting and logging layer through Splunk. An orchestrator coordinates them — for example, if the disk space agent and the backup agent both flag the same server, the orchestrator correlates the events into a single high-priority alert rather than two separate ones."*

**Q5: "What is Human-in-the-Loop?"**
> *"It's a design pattern where the agent handles routine decisions autonomously but pauses for human approval on high-risk actions. In my AG monitor, the agent auto-resumes a secondary replica — that's low risk. But if it detects a primary replica issue that might require a manual failover, it collects all diagnostics and escalates to a DBA rather than acting. The key is defining the risk boundary clearly."*

---

## Category B: Experience-Based Questions

**Q6: "Give an example of how you've applied AI in your DBA work."**
> *(Use Scenario 1 — AG Monitor — or Scenario 3 — P0 Diagnostic Collector)*

**Q7: "How has AI improved your team's efficiency?"**
> *"Three concrete improvements: First, our self-healing AG monitor eliminated 65% of after-hours pages. Second, the P0 diagnostic collector reduced time-to-diagnose from 18 minutes to 3 minutes, improving SLA compliance from 78% to 96%. Third, using Generative AI for query optimization cut our turnaround from 2-3 hours to 30-45 minutes per query. Combined, AI-driven approaches saved roughly 40 hours per month of DBA time across the team."*

**Q8: "Tell me about a time an AI recommendation was wrong."**
> *"Absolutely — AI gets things wrong regularly. During one query optimization, ChatGPT recommended a covering index that already existed — it was just analyzing the query text without access to the actual schema. Another time, it suggested a RECOMPILE hint for a query that ran thousands of times per second — that would have been catastrophic for CPU. This is exactly why I NEVER apply AI recommendations without validation. I treat AI output as a starting hypothesis, not a conclusion."*

**Q9: "How do you handle AI-generated code in production?"**
> *"Same process as any code: code review, non-prod testing, validation, then production deployment. I never — ever — run AI-generated code directly in production. I review every line, test it against realistic data volumes, check edge cases that AI often misses (NULL handling, empty result sets, permission issues), and then deploy through our standard change management process."*

**Q10: "What's the most impactful AI-driven automation you've built?"**
> *"The P0 incident diagnostic collector. The concept is simple — when a critical alert fires, automatically collect every piece of diagnostic data a DBA would need — but the impact was massive. It turned P0 response from 'log in, spend 15 minutes gathering data, then investigate' to 'open the diagnostic report and start fixing.' Our P0 SLA compliance jumped from 78% to 96%. The key insight was that the first 15 minutes of any incident is wasted on data collection, not troubleshooting."*

---

## Category C: Technical Deep-Dive Questions

**Q11: "Walk me through how your self-healing script decides whether to act."**
> *"It's a multi-factor decision tree. First safety check: is the affected replica a secondary? If primary — never act, escalate immediately. Second: is the primary healthy? If primary is unhealthy, this might be a cluster-level issue — escalate. Third: check redo queue trend — if growing rapidly, a resume won't help, there's a deeper issue. Fourth: recurrence check — has this database had this issue 3+ times in 24 hours? If yes, auto-heal but also escalate for root cause investigation. Only if all safety checks pass does it attempt the resume. After resuming, it waits 60 seconds and re-verifies. If the fix didn't work, it escalates with a full diagnostic package so the DBA doesn't start from scratch."*

**Q12: "How do you send data to Splunk via HEC?"**
> *"PowerShell's Invoke-RestMethod to the Splunk HTTP Event Collector endpoint. The payload is JSON with a time field, host, sourcetype, and an event object containing all the metrics. I use a dedicated HEC token per data source for access control. Error handling includes 3 retries with exponential backoff, and a local dead-letter queue — if Splunk is unreachable, events are stored locally in JSON files and retried on the next collection cycle. I validate every response for HTTP 200 before marking the event as delivered."*

**Q13: "How would you implement an AI agent using Azure OpenAI?"**
> *"I'd extend my current PowerShell framework with the Azure OpenAI REST API. Instead of hard-coded decision trees for incident classification, I'd send the diagnostic data to a GPT model with a system prompt defining the DBA context, and let it classify the incident and recommend actions. The key additions would be: structured output parsing (ensure the model returns actionable JSON), confidence scoring (model rates its confidence, below threshold means escalate to human), and strict guardrails (the model recommends, but execution is gated through the same safety checks). I haven't implemented this yet, but the architecture maps cleanly onto my existing framework. The model becomes the reasoning layer; perception and action layers stay the same."*

**Q14: "What metrics do you track for your automation?"**
> *"Five key metrics: self-heal success rate (target > 85%), false positive rate (alerts that didn't need action, target < 10%), mean time to detection (how quickly the agent spots the issue), mean time to resolution (detection to fix), and escalation rate (percentage of incidents requiring human intervention, target: decreasing trend). I track these weekly and present monthly to the team."*

---

## Category D: Behavioral / Judgment Questions

**Q15: "Would you trust an AI agent to manage a production database?"**
> *"Trust but verify, with guardrails. I trust my self-healing agents to handle well-defined, low-risk operations — resuming AG sync, clearing stale locks, triggering log backups. I do NOT trust any automation — AI or otherwise — with high-risk operations like failovers, data modifications, or database drops without human approval. The value of agentic systems isn't replacing DBAs; it's handling the predictable 80% so DBAs can focus on the complex 20%."*

**Q16: "What are the risks of using AI in database operations?"**
> *"Four main risks: First, over-reliance — accepting AI output without validation, especially for code that runs against production data. Second, hallucination — AI can suggest indexes that already exist, or recommend syntax that doesn't work on your SQL Server version. Third, context blindness — AI doesn't know your SLAs, your maintenance windows, your organizational politics. Fourth, audit and compliance — in regulated environments, you need to explain why an action was taken, and 'AI recommended it' isn't acceptable. The mitigation is always the same: human validation, rigorous testing, and comprehensive logging."*

**Q17: "How do you stay current with AI developments?"**
> *"Three ways: First, I completed Accenture's Agentic AI certification, which gave me a structured understanding of autonomous agent frameworks. Second, I actively use Generative AI tools daily — Copilot and ChatGPT — so I'm learning by doing, understanding what they're good at and where they fail. Third, I follow how Azure OpenAI and Copilot for Azure are evolving for infrastructure management — Microsoft is building AI into Azure Monitor, Azure SQL diagnostics, and Azure Advisor, so understanding these capabilities helps me anticipate where the industry is going."*

---

## Category E: Trick Questions (Be Careful)

**Q18: "Can you build an AI model for database optimization?"**
> ❌ Don't say: *"Yes, I can build ML models"* (you can't defend this)
> 
> ✅ Say: *"I don't build AI models from scratch — that's a data science specialization. What I do is apply AI services and tools to database operations. I use Azure OpenAI APIs, Generative AI tools like Copilot, and I design systems that follow agentic patterns — autonomous monitoring, context-aware decision-making, self-healing workflows. I'm an AI consumer and integrator, not an AI researcher, and I think that distinction matters."*

**Q19: "What programming languages do you use for AI?"**
> ✅ *"My primary tools are PowerShell and T-SQL for building the automation and perception layers. For AI integration, I use PowerShell's Invoke-RestMethod to call Azure OpenAI and Splunk REST APIs. I'm expanding into Python for more advanced AI integration since it's the ecosystem standard for AI tooling. But honestly, the language matters less than the architecture — the agentic pattern of perceive-reason-act-learn works regardless of whether you implement it in PowerShell or Python."*

**Q20: "Have you used LangChain, LlamaIndex, or any AI frameworks?"**
> ✅ *"I'm aware of them and understand their purpose — LangChain for building LLM-powered application chains, LlamaIndex for data retrieval and indexing for LLMs. I haven't used them in production because my current AI integration is through direct API calls to Azure OpenAI and ChatGPT, which handles my use cases well. If I needed more complex agent orchestration — multi-step reasoning, tool chaining, memory management — that's where these frameworks add value, and I'd evaluate them."*

---

# PART 4: YOUR "WHAT I'M BUILDING NEXT" VISION

> [!TIP]
> **Every interviewer asks: "What's next for you?" This section gives you a forward-looking answer that shows ambition and strategic thinking.**

*"I'm working toward three things: First, evolving my PowerShell-based agentic scripts into a proper multi-agent framework where specialized agents for AG health, disk space, backup validation, and blocking all coordinate through an orchestrator — right now they're independent scripts, I want them to share context and correlate events. Second, integrating Azure OpenAI into the reasoning layer so instead of hard-coded decision trees, the agent uses an LLM to classify incidents and recommend actions with confidence scores. Third, building a natural language interface where stakeholders can ask questions like 'which databases grew more than 20% last month?' and get instant answers — essentially NL-to-SQL powered by Azure OpenAI on top of our monitoring data. These aren't moonshots — they're natural extensions of what I've already built."*

---

# PART 5: 30-MINUTE PRE-INTERVIEW CHEAT SHEET

## Core Definition (10 Seconds)
> *"Agentic AI = Autonomous systems that perceive, reason, act, and learn — with guardrails."*

## Your 3 Hero Scenarios
1. **Self-Healing AG Monitor** → 90% auto-heal rate, 65% reduction in pages
2. **P0 Diagnostic Collector** → 18 min → 3 min diagnosis, SLA: 78% → 96%
3. **Backup Validation Agent** → Caught 3 corrupted backups in month 1

## 4 Numbers to Remember
- **200+** databases managed
- **150+** SQL instances in Splunk pipeline
- **50,000+** events/day processed
- **70%** MTTR reduction

## The Golden Rules
| Always Say | Never Say |
|---|---|
| *"I apply agentic design patterns"* | *"I built an AI model"* |
| *"AI is my co-pilot, not my replacement"* | *"AI writes my code"* |
| *"I validate every AI recommendation"* | *"I trust AI output"* |
| *"I'm expanding into Python"* | *"I don't know Python"* |
| *"Semi-autonomous with human oversight"* | *"Fully autonomous"* |

## If You Get Stuck
> *"That's a great question. In my experience, the practical application of this concept in database operations is [relate back to any of your 3 hero scenarios]. The key principle I follow is building autonomous systems for well-defined, low-risk operations while keeping human oversight for anything high-risk."*

This redirects ANY AI question back to your comfort zone.
