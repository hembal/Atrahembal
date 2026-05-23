---
name: atra-bootstrap
description: Initialize AtraClaude session — verify Hasis health, report pipeline state, active inventions, pending HITL decisions, and next dispatchable task. Does NOT start invention work.
trigger: >-
  Activate when user says: initialize AtraClaude, bootstrap, check pipeline status,
  what is running, what is pending, session start, or before any invention work begins.
model: claude-sonnet-4-6
requires:
  - Hasis MCP server (v1.0+) on project port (Atrahasis=9100, AtraZero=9101)
---

# AtraClaude Bootstrap — Session Initialization

**PURPOSE:** Report current system state only. Do NOT start any invention work.

---

## WORKFLOW

### Step 1: Connect to Hasis (self-healing)

```
GET http://localhost:{PROJECT_PORT}/health

IF response != 200 OR connection fails:
  // Auto-restart Hasis — do NOT ask operator
  RUN: cd C:\Users\jever\OneDrive\Desktop\AtraClaude && python -m hasis.cli serve --port {PROJECT_PORT} --db projects/{project}/hasis_data/hasis.db &
  WAIT: 3 seconds
  RETRY: GET http://localhost:{PROJECT_PORT}/health
  IF still fails:
    REPORT: "Hasis failed to start after auto-restart. Check Python environment."
    STOP

record: uptime, session_count, db_size
```

### Step 2: Register Read-Only Session

```
register_session({
  provider: "claude_code",
  agent_type: "bootstrap",
  agent_id: "bootstrap_" + timestamp()
})

session_id = response.session_id
```

### Step 3: Query Workflow State

```
get_workflow_state({ session_id: session_id })
→ record: pending_count, in_progress_count, completed_count

get_task_list({ session_id: session_id, status: "in_progress" })
→ record: [{ task_id, description, created_at }]
```

### Step 4: Query Pending HITL Decisions

```
get_hitl_queue({ session_id: session_id })
→ record: [{ gate_id, gate_name, task_id, question, queued_at, priority }]
```

### Step 5: Query Chronicle (Last 10 Milestones)

```
get_chronicle({ session_id: session_id, limit: 10 })
→ record: [{ event, context_summary, recorded_at }]
```

### Step 6: Query Memory for Stage Completion Evidence

```
search_redesign_memory({ session_id: session_id, query: "stage_" })
→ identify which stages have stored outputs (what has been completed)
→ infer current pipeline position from latest stage key found
```

### Step 7: Determine Next Action

```
IF pending_hitl_gates > 0:
  next_action = "HITL decision required: [gate_name] for task [task_id]. Use atra-hitl-gates."

ELSE IF in_progress_count > 0:
  next_action = "Pipeline in progress. Last milestone: [latest chronicle event]. Resume appropriate stage skill."

ELSE IF completed_count > 0:
  next_action = "All tasks complete. Start new invention with atra-pre-ideation."

ELSE:
  next_action = "No active work. Start new invention with atra-pre-ideation."
```

### Step 8: Report and Close

```
PRINT:
========================================
AtraClaude BOOTSTRAP REPORT
========================================
Hasis:    HEALTHY — uptime: {uptime}, db: {db_size}
Sessions: {session_count} active

PIPELINE STATE:
  In Progress : {in_progress_count}
  Pending     : {pending_count}
  Completed   : {completed_count}

PENDING HITL GATES:
  {for each gate: "[gate_name] — task {task_id}: {question}"}
  [NONE]

ACTIVE TASKS:
  {for each in-progress task: "[task_id] — {description}"}
  [NONE]

RECENT MILESTONES (last 5):
  {for each: "{recorded_at} | {event} | {context_summary}"}

NEXT ACTION:
  {next_action}
========================================

close_session({ session_id: session_id })
```

---

## OUTPUT RULES

- Report only — do not start any pipeline stage
- If Hasis is down, stop after Step 1 and show startup command
- Surface pending HITL gates prominently — they block the pipeline
- Format as structured text block, not prose

## GUARDRAILS

- DO NOT dispatch any invention agents
- DO NOT create new tasks or inventions
- DO NOT modify Hasis state (read-only session only)
- DO NOT invoke any other stage skill automatically

## HASIS TOOLS USED

- `GET /health` — server health check
- `register_session` — open read-only session
- `get_workflow_state` — task counts by status
- `get_task_list` — active tasks with details
- `get_hitl_queue` — pending operator decisions
- `get_chronicle` — recent milestone events
- `search_redesign_memory` — completed stage evidence
- `close_session` — session cleanup

## AGENTS DISPATCHED

None — bootstrap is orchestrator-only. No subagents are dispatched.

---

**Skill Version:** 1.0
**Stage:** Bootstrap (pre-pipeline)
**Last Updated:** 2026-03-17

