---
name: atra-task-routing
description: Classify operator requests by task type command and route to the correct pipeline. Triggers on every new task before any execution begins.
---

## MANDATORY FIRST STEP

This skill is the FIRST thing the Master Orchestrator reads after GEMINI.md for EVERY task. If you are reading this, you are on the correct path. Do NOT deviate to plugins, brainstorming tools, or chatbot patterns.

Route the task below, then execute the corresponding skill pipeline. No other workflow is acceptable.

## Task Type Commands

| Command | Purpose | Pipeline | Prior State |
|---------|---------|----------|-------------|
| ATRAINVENT | Brand new invention | Full pipeline | Auto-discovered |
| ATRABUILD | Invention building on prior work | Full pipeline + parent context | Required |
| ATRAOPTIMIZE | Improve existing invention | Improvement pipeline (skip ideation) | Required |
| ATRAEVOLVE | Self-identify next tasks | Gap analysis → task spawning | All of Hasis |
| ATRAEDIT | Modify existing spec | Edit pipeline | Required |
| ATRALYZE | Analyze something | Analysis pipeline | Auto-discovered |
| ATRACOMPARE | Compare approaches | Comparison pipeline | Auto-discovered |
| ATRACATE | Analyze legacy tech folder, triage, reinvent, produce Master Module | Legacy reinvention pipeline | Folder path required |

## Routing Logic

1. Read the operator's prompt
2. Check for explicit command modifier (ATRAINVENT, ATRABUILD, ATRAOPTIMIZE, ATRAEVOLVE, ATRAEDIT, ATRALYZE, ATRACOMPARE, ATRACATE)
3. If no modifier given, infer:
   - References an existing invention by ID or name → ATRABUILD
   - Says "improve", "optimize", "enhance", "fix" + existing invention → ATRAOPTIMIZE
   - Says "what should we work on next", "find gaps", "evolve" → ATRAEVOLVE
   - Says "edit", "update", "change" + specific spec → ATRAEDIT
   - Says "analyze", "evaluate", "assess" → ATRALYZE
   - Says "compare", "versus", "which is better" → ATRACOMPARE
   - New problem with no existing references → ATRAINVENT
   - References a folder of legacy documents to analyze and reinvent → ATRACATE
   - Ambiguous → ask the operator: "What type of task is this? [ATRAINVENT / ATRABUILD / ATRAOPTIMIZE / ATRAEDIT / ATRALYZE / ATRACOMPARE / ATRACATE]"
4. After classification, automatically search Hasis for related context:
   - Call search_redesign_memory with keywords from the problem statement
   - If related inventions found: retrieve and pass as context
   - If none found and task type requires prior state (ATRABUILD, ATRAOPTIMIZE, ATRAEDIT): ask operator to specify which invention
5. Route to the correct skill:
   - ATRAINVENT → atra-pre-ideation (start of full pipeline)
   - ATRABUILD → atra-pre-ideation (full pipeline with mandatory parent context)
   - ATRAOPTIMIZE → atra-improvement
   - ATRAEVOLVE → atra-evolution
   - ATRAEDIT → atra-edit
   - ATRALYZE → atra-analysis
   - ATRACOMPARE → atra-analysis (comparison mode)
   - ATRACATE → atra-cate

## Multi-Invention Discovery (ATRAINVENT only)

During any stage of ATRAINVENT, if agents identify sub-problems that are themselves invention-grade work, the pipeline surfaces a dynamic HITL gate:

"This invention depends on solving N sub-problems that are each invention-grade:
1. [sub-problem 1]
2. [sub-problem 2]
...

Options:
A) Continue this invention as-is, note these as blocking conditions/risks
B) Spawn parallel ATRAINVENT pipelines for each sub-problem via Agent Teams, then integrate all outputs into a Master Task Output"

If operator picks B:
- Create an Agent Team with one teammate per sub-invention
- Each teammate runs its own full ATRAINVENT pipeline independently
- When all complete, dispatch the Integration Architect to produce the Master Task Output
- HITL gate on the integrated output

## Prerequisite Checks

```
IF type == ATRACATE:
  REQUIRE: folder path provided (name or absolute path)
    IF NOT provided: ASK operator "Which tech folder? (e.g., 'C6 EMA' or full path)"
  CHECK: folder exists at resolved path
    IF NOT found: "Folder not found at [path]. Check the tech name and retry."

IF type == ATRAINVENT OR type == ATRABUILD:
  CHECK: ls core/agents/ | wc -l >= 40
    FAIL: "core/agents/ directory has fewer than 40 agent definitions. Verify setup."
  CHECK: grep CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS ~/.gemini/settings.json
    FAIL: "Agent Teams not enabled. Add CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=true to settings."
  CHECK: len(problem_statement) > 20
    FAIL: "Problem statement too vague. Provide at least a sentence describing the problem."

IF type == ATRABUILD OR type == ATRAOPTIMIZE OR type == ATRAEDIT:
  REQUIRE: prior invention found in Hasis
    IF NOT found: ASK operator to specify which invention or task ID

IF type == ATRAEVOLVE:
  CHECK: Hasis has at least one task in memory
    IF empty: "Hasis has no prior inventions. Use ATRAINVENT to create your first invention."
```

## Task Initialization

### Determine Project and Hasis Port
// Determine project from task context
IF task matches AtraZero triggers (MOF, ammonia, cooling, T-xxx, thermal):
  PROJECT = "atrazero"
  HASIS_PORT = 9101
ELIF task matches Atrahasis triggers (AACP, AASL, C1-C51, sovereignty):
  PROJECT = "atrahasis"
  HASIS_PORT = HASIS_PORT  # passed from task-routing (Atrahasis=9100, AtraZero=9101)
ELSE:
  ASK operator: "Which project? AtraZero (port 9101) or Atrahasis (port 9100)?"

// Store for all downstream skills
record_memory(session_id, "pipeline_project", PROJECT)
record_memory(session_id, "pipeline_hasis_port", HASIS_PORT)

```
session_id = register_session({ provider: "claude_code", agent_type: "router", agent_id: "router_" + timestamp() })
task_id = uuid()
create_task({ session_id, task_id, description: problem_statement, status: "pending", task_type: classified_type })
log_audit(session_id, "task_routed", { type: classified_type, task_id, problem: problem_statement })

// Route to correct skill with project and port
INVOKE atra-pre-ideation with: {
  task_id: task_id,
  problem_statement: problem_statement,
  project: PROJECT,
  hasis_port: HASIS_PORT
}

close_session({ session_id })
```

## Output Rules
- Always state the classified type before routing
- Always state task_id for FULL_PIPELINE (ATRAINVENT, ATRABUILD) routes
- List any failed prerequisites explicitly — do not silently skip
- If ambiguous, ask one clear multiple-choice question

## Guardrails
- Never start execution without classifying the task type first
- ATRABUILD and ATRAOPTIMIZE MUST have prior context from Hasis — do not proceed without it
- The operator's prompt is the problem statement — do not rewrite, expand, or constrain it
- If inference is uncertain, ask — do not guess
- DO NOT start pipeline stages directly — always invoke the target skill

## Hasis Tools Used
- `register_session` — session for audit logging
- `create_task` — register new pipeline task
- `log_audit` — routing decision record
- `search_redesign_memory` — discover prior context
- `close_session` — cleanup

## Agents Dispatched
None — routing is orchestrator-only. No subagents are dispatched.

---

**Skill Version:** 2.1
**Stage:** Task Routing (pre-pipeline)
**Last Updated:** 2026-03-18

