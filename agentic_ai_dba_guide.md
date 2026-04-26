# Agentic AI for DBAs — Real-Time Scenarios & Interview Guide

> [!IMPORTANT]
> **The honest framing:** You haven't built a full Agentic AI system — and that's fine. What you HAVE built are **PowerShell scripts that follow agentic patterns** (observe → decide → act → learn). In an interview, you position it as: *"I apply agentic design patterns in my automation work."* That's 100% truthful and impressive.

---

## What is Agentic AI in 30 Seconds?

```
Traditional Automation:  IF error → THEN alert human → human fixes
Agentic Pattern:         IF error → ASSESS severity → ATTEMPT fix → VERIFY fix → 
                         IF fixed → LOG & close → IF not fixed → ESCALATE with full context
```

**The 4 pillars of Agentic AI:**

| Pillar | Meaning | DBA Example |
|---|---|---|
| **Perception** | Detect what's happening | Monitor AG sync state, disk space, blocking chains |
| **Reasoning** | Decide what to do | Is this a known issue? Can it self-heal? What's the risk? |
| **Action** | Execute the fix | Resume AG database, kill blocking SPID, expand TempDB |
| **Learning** | Improve over time | Log outcomes, track which auto-fixes work, refine thresholds |

---

## Scenario 1: Self-Healing Always On AG Monitor

**The Problem:** AG databases occasionally go into `NOT SYNCHRONIZING` state at night. On-call DBA gets paged, logs in, runs the same 5 commands, and fixes it in 10 minutes. This happens 3-4 times a month.

**The Agentic Solution:**

```
┌─────────────────────────────────────────────────────┐
│  PERCEIVE: PowerShell job runs every 5 minutes      │
│  → Queries sys.dm_hadr_database_replica_states      │
│  → Detects "NOT SYNCHRONIZING" state                │
├─────────────────────────────────────────────────────┤
│  REASON: Script evaluates                           │
│  → Is it a secondary replica? (safe to act)         │
│  → Is the primary healthy? (yes → proceed)          │
│  → Has this DB had this issue before? (check log)   │
│  → Is this a known transient issue? (yes)           │
├─────────────────────────────────────────────────────┤
│  ACT: Script executes                               │
│  → ALTER DATABASE [DB] SET HADR RESUME              │
│  → Waits 60 seconds                                 │
│  → Re-checks sync state                             │
├─────────────────────────────────────────────────────┤
│  VERIFY & LEARN:                                    │
│  → If SYNCHRONIZED → Log success, close silently    │
│  → If STILL broken → Collect error log, AG state,   │
│    blocking info → Send Splunk alert with full       │
│    diagnostic package → Page on-call DBA             │
│  → Log outcome to history table for trend analysis   │
└─────────────────────────────────────────────────────┘
```

**Interview Script:**
> *"I built a PowerShell-based monitoring agent that checks AG synchronization state every 5 minutes. When it detects a NOT SYNCHRONIZING state, it doesn't just alert — it first evaluates if it's safe to act by checking primary health and replica role. If safe, it attempts a HADR RESUME, waits, verifies the fix, and only escalates to a human if self-healing fails. It also logs every outcome to a history table so we can identify recurring patterns. This reduced our after-hours pages by about 60%."*

---

## Scenario 2: Intelligent Blocking Chain Resolver

**The Problem:** Long-running blocking chains cause application timeouts. DBA gets alerted, investigates the head blocker, decides whether to kill it, and does it manually.

**The Agentic Solution:**

```
PERCEIVE → Detect blocking chain > 60 seconds via sys.dm_exec_requests
    │
REASON  → Evaluate:
    │     • Is head blocker an application query or maintenance job?
    │     • How many sessions are blocked? (impact assessment)
    │     • How long has head blocker been running?
    │     • Is it holding locks on a critical table?
    │
ACT     → Decision tree:
    │     • Blocking < 2 min, < 5 victims → Monitor, don't act
    │     • Blocking > 5 min, > 10 victims → KILL head blocker SPID
    │     • Blocking involves maintenance job → Pause job, don't kill
    │
VERIFY  → After action:
          • Confirm blocking cleared
          • Log killed query text, duration, victim count
          • Send summary to Splunk with full context
          • If same query blocks 3+ times/week → Flag for optimization
```

**Interview Script:**
> *"Instead of a simple 'blocking detected' alert, I built an intelligent resolver that assesses the blocking chain — how many sessions are affected, how long it's been running, what type of query is causing it. Based on severity thresholds, it either monitors, kills the blocker, or pauses a maintenance job. It also tracks repeat offenders — if the same query causes blocking three times in a week, it flags it for query optimization review."*

---

## Scenario 3: Predictive Disk Space Management

**The Problem:** Database files grow unexpectedly, disk fills up at 2 AM, database goes READ_ONLY or crashes.

**The Agentic Solution:**

```
PERCEIVE → Collect daily: database file sizes, growth rates, 
           free disk space, backup sizes, transaction log usage
    │
REASON  → Calculate:
    │     • Current growth rate (MB/day for last 30 days)
    │     • Days until disk reaches 90% threshold
    │     • Unusual growth spike? (> 2x normal rate)
    │
ACT     → Based on prediction:
    │     • > 30 days remaining → Log, no action
    │     • 7-30 days remaining → Alert team, suggest expansion
    │     • < 7 days remaining → Auto-shrink log files (if safe),
    │       trigger storage expansion request, alert P2
    │     • Growth spike detected → Investigate largest tables,
    │       check for missing index causing table scans,
    │       report anomaly immediately
    │
LEARN   → Track prediction accuracy over time
          • Was the 7-day prediction correct?
          • Adjust growth model based on actual vs predicted
```

**Interview Script:**
> *"I built a predictive disk monitoring agent that doesn't just alert at 90% full — it calculates growth trajectory based on 30-day trends and predicts when we'll hit the threshold. If it's more than 30 days out, it just logs. If it's under 7 days, it takes immediate action — shrinking log files if safe, raising a storage request, and alerting the team. It also detects anomalous growth spikes that might indicate a missing index causing unexpected table scans."*

---

## Scenario 4: Smart Backup Validation Agent

**The Problem:** Backups complete "successfully" but nobody validates if they're actually restorable until a disaster happens.

**The Agentic Solution:**

```
PERCEIVE → After each backup completes:
    │     • Check backup completion status from msdb
    │     • Verify backup file exists and size is reasonable
    │     • Compare backup size to previous (flag if < 50% of normal)
    │
REASON  → Evaluate risk:
    │     • Is this a Tier-1 (critical) database?
    │     • When was last successful restore test?
    │     • Is backup size anomalous?
    │
ACT     → Based on tier and risk:
    │     • Tier-1: Auto-restore to DR server weekly, run DBCC CHECKDB
    │     • Tier-2: Auto-restore monthly
    │     • Anomalous backup: Alert immediately, don't wait
    │     • Restore fails: P1 alert with error details + last known good backup info
    │
VERIFY  → After restore:
          • Run CHECKDB on restored copy
          • Compare row counts on key tables (source vs restored)
          • Log validation result with timestamp
          • Dashboard shows "last validated" date per database
```

**Interview Script:**
> *"We had 200+ databases and backup jobs always showed 'success' — but nobody was validating restorability. I built an agent that automatically restores critical databases to a DR server on a schedule, runs DBCC CHECKDB, and even compares key table row counts. If anything fails or looks anomalous — like a backup that's suspiciously small — it escalates immediately with full context. We caught 3 corrupted backups in the first month that would have been disasters."*

---

## Scenario 5: Automated Query Performance Degradation Response

**The Problem:** A query that normally runs in 2 seconds suddenly takes 45 seconds after a statistics update or plan change.

**The Agentic Solution:**

```
PERCEIVE → Monitor Query Store for plan regressions
    │     • Compare current execution time vs baseline
    │     • Detect when query exceeds 3x baseline duration
    │
REASON  → Analyze:
    │     • Did the execution plan change? (plan regression)
    │     • Were statistics recently updated?
    │     • Is there a known-good plan in Query Store?
    │     • Is this a parameter sniffing issue?
    │
ACT     → Decision:
    │     • Plan regression + known-good plan exists → 
    │       Force the last known good plan (sp_query_store_force_plan)
    │     • Parameter sniffing suspected → 
    │       Add OPTIMIZE FOR UNKNOWN hint suggestion to report
    │     • No clear cause → 
    │       Capture full diagnostics and alert DBA with analysis
    │
LEARN   → Track:
          • How often does forcing plans succeed?
          • Which queries are chronic offenders?
          • Weekly report of all plan regressions and actions taken
```

**Interview Script:**
> *"I use Query Store data as the perception layer for an automated regression detection system. When a query's execution time exceeds 3x its baseline, the agent checks if the plan changed, whether a known-good plan exists, and if statistics were recently updated. If it finds a clear plan regression, it forces the last known good plan automatically. If it's ambiguous, it collects all diagnostics and escalates with a pre-built analysis so the DBA can resolve it faster."*

---

## Scenario 6: Intelligent Incident Response Orchestrator

**The Problem:** P0 incident fires at 2 AM. On-call DBA spends the first 15 minutes just collecting diagnostic data before even starting to troubleshoot.

**The Agentic Solution:**

```
PERCEIVE → Alert triggers (from Splunk/monitoring):
    │     • CPU > 95% for 5 minutes
    │     • Blocking chain > 3 minutes
    │     • AG failover detected
    │     • Database offline/recovery
    │
REASON  → Classify incident type:
    │     → CPU spike: Is it a runaway query or system load?
    │     → Blocking: How many victims? How long?
    │     → AG failover: Was it automatic or manual? Data loss?
    │     → DB offline: Corruption or space issue?
    │
ACT     → Auto-collect diagnostic package:
    │     • Current wait stats snapshot
    │     • Top 10 CPU-consuming queries
    │     • Blocking chain tree
    │     • AG dashboard state
    │     • Recent error log entries (last 30 min)
    │     • Disk space status
    │     • Recent job failures
    │     → Bundle into a single diagnostic report
    │     → Send to Splunk + Email to on-call DBA
    │
RESULT  → DBA receives alert WITH full diagnostic context
          → 15 minutes of manual data collection eliminated
          → DBA starts fixing immediately, not investigating
```

**Interview Script:**
> *"The biggest waste of time in a P0 is the first 15 minutes spent collecting data. I built an incident response agent that auto-triggers on critical alerts and immediately collects everything — wait stats, top queries, blocking chains, AG state, error logs, disk space — packages it into a diagnostic bundle, and sends it to the on-call DBA with the alert. So when you wake up at 2 AM, you're looking at the answer, not starting the investigation."*

---

## Traditional vs Agentic — Quick Comparison

| Situation | Traditional DBA Approach | Agentic Approach |
|---|---|---|
| AG not syncing | Alert → DBA logs in → checks → fixes | Agent detects → evaluates → fixes → logs → escalates only if needed |
| Disk 90% full | Alert at 90% → DBA scrambles | Predicted 2 weeks ago → storage already requested |
| Blocking chain | Alert → DBA investigates → decides → kills | Agent assesses impact → kills if threshold met → logs for pattern analysis |
| Backup failure | Morning report shows failure → DBA reacts | Agent detects immediately → retries → alerts with root cause if retry fails |
| Query regression | Users complain → DBA investigates | Query Store agent detects → forces known-good plan → logs |
| P0 at 2 AM | DBA spends 15 min collecting data | Agent collects diagnostics instantly → DBA starts fixing immediately |

---

## Interview Master Cheat Sheet

| They Ask | You Say |
|---|---|
| *"What is Agentic AI?"* | *"Autonomous systems that follow a Perceive → Reason → Act → Learn loop. They don't just alert — they assess, decide, and act within defined guardrails, escalating to humans only when they can't self-resolve."* |
| *"How is this different from regular automation?"* | *"Traditional automation is IF-THEN — fixed rules. Agentic adds context-aware reasoning — the same alert might trigger different actions based on severity, time of day, history, and impact assessment."* |
| *"Have you built agentic systems?"* | *"I've built PowerShell-based automation that follows agentic design patterns — self-healing AG monitors, predictive disk management, intelligent blocking resolvers. They're not full AI agents with LLMs, but they implement the core observe-reason-act-learn loop."* |
| *"What's next for you in this space?"* | *"I'm exploring how Azure OpenAI and LLM-based agents can make these systems smarter — moving from rule-based reasoning to AI-powered reasoning, like using an LLM to analyze execution plans and suggest optimizations in natural language."* |

> [!TIP]
> **The golden rule:** Never claim you built an LLM-powered agent. Always say you **apply agentic design patterns** in your automation. This is honest, impressive, and un-trippable.
