---
name: atra-closeout
description: Post-pipeline cleanup — update invention dashboard, session brief, decisions log, run final validators, archive debate transcripts, and report completion summary. Activates after Gate 3 approval.
trigger: >-
  Activate after HITL Gate 3 approval in atra-specification when invention is COMPLETE.
  Also activate for REVIEW requests routed by atra-task-routing.
model: claude-sonnet-4-6
requires:
  - Hasis MCP server (v1.0+) on project port (Atrahasis=9100, AtraZero=9101)
  - task_id with status COMPLETE in Hasis
  - Master Module written at projects/{project}/inventions/{task_id}/MASTER_MODULE.md
---

# AtraClaude Closeout — Post-Pipeline Cleanup

**PURPOSE:** Finalize and archive all pipeline outputs. Update system state. Report completion. Ensure the system is clean for the next invention.

---

## WORKFLOW

### Step -1: Generate Cascade Collaboration Documents (ATRACATE only)

```
// Only execute for ATRACATE pipelines (task_type == "ATRACATE")
IF task_type == "ATRACATE":

  // Load the completed Master Module
  master_module_path = "[tech folder]\MASTER_MODULE.md"
  master_module_content = read_file(master_module_path)

  // Dispatch integration_architect to identify affected modules and generate collaboration docs
  Agent("integration_architect", {
    description: "Generate cascade collaboration documents for affected modules",
    prompt: "TASK_ID: {task_id}
MODE: cascade_collaboration_only

RETRIEVE FROM HASIS:
  - 'master_module_written' → final master module (primary input)

Note: Keep your working context under 8,000 tokens; summarize retrieved content if needed.

MASTER MODULE PATH: {master_module_path}
SOURCE MODULE: {module_name}

Your task: Read the Master Module. For every other Atrahasis module affected by its decisions, generate a COLLABORATE_FROM_{module_name}.md file in that module's tech folder. Follow the CASCADE COLLABORATION DOCUMENTS protocol in your agent definition.

After generating all collaboration docs, store the list in Hasis: cascade_{task_id}
Return: list of affected folders, impact types, filenames written."
  })

  WAIT FOR integration_architect. TIMEOUT: 20 minutes.

  cascade_results = get_redesign_memory(session_id, "cascade_{task_id}")

  log_audit(session_id, "cascade_docs_generated", {
    task_id: task_id,
    affected_modules: cascade_results.affected_count,
    files_written: cascade_results.files_written
  })

  // Delete source documents (all files except MASTER_MODULE.md and COLLABORATE_FROM_*.md)
  source_files_deleted = DELETE_ALL_EXCEPT(
    folder: master_module_folder,
    keep: ["MASTER_MODULE.md", "COLLABORATE_FROM_*.md"]
  )

  log_audit(session_id, "source_docs_deleted", {
    task_id: task_id,
    files_deleted: source_files_deleted
  })

  REPORT: "Cascade collaboration docs generated: {cascade_results.affected_count} modules notified."
  REPORT: "Source documents deleted. Kept: MASTER_MODULE.md + {cascade_results.files_written.length} COLLABORATE_FROM files."

// For ATRAINVENT pipelines, skip this step
```

### Step 0: Check Blocking Conditions

```
blocking = get_blocking_conditions(task_id, status="OPEN")
IF blocking.has_blocking_p0:
  STOP — "P0 blocking condition unresolved: "
         + blocking.p0_blocking[0].condition_text
         + ". Cannot close out with unresolved P0 conditions."
```

### Step 1: Load Completion State

```
invention_record = get_invention(task_id)  // or search_redesign_memory for invention metadata

IF invention_record.status != "COMPLETE":
  STOP — "Cannot run closeout: invention status is {status}, not COMPLETE."

// Load all major outputs for archiving
cross_lane_synthesis  = get_redesign_memory(session_id, "cross_lane_synthesis")
research_synthesis    = get_redesign_memory(session_id, "research_synthesis")
feasibility_verdict   = get_redesign_memory(session_id, "feasibility_verdict")
assessment_verdict    = get_redesign_memory(session_id, "assessment_verdict")
final_verdict         = get_redesign_memory(session_id, "final_assessment_verdict")
audit_trail           = get_audit_timeline(session_id, { scope_id: task_id })
chronicle             = get_chronicle(session_id)

log_audit(session_id, "closeout_start", {
  task_id: task_id,
  status: "COMPLETE",
  timestamp: now()
})
```

### Step 2: Run Final Validators

```
VALIDATE each of the following — log result for each:

2a. Master Module exists:
    CHECK: file exists at projects/{project}/inventions/{task_id}/MASTER_MODULE.md
    CHECK: file size > 0
    RESULT: PASS | FAIL

2b. All required Hasis keys present:
    REQUIRED KEYS:
      stage_0_5_analogies, stage_0_5_prior_art, stage_0_5_landscape
      cross_lane_synthesis
      research_synthesis, assumption_validation
      feasibility_verdict
      architecture, pre_mortem_report
      assessment_verdict
      master_module_written, final_assessment_verdict
    CHECK: each key exists in Hasis via get_redesign_memory
    RESULT per key: PRESENT | MISSING

2c. All HITL gates recorded:
    CHECK gate decisions in Hasis:
      concept_approval — APPROVE
      assessment_approval — APPROVE
      master_module_approval — APPROVE
    RESULT: ALL_GATES_PASSED | MISSING_GATE_DECISIONS

2d. Chronicle completeness:
    EXPECTED milestones:
      stage_0_5_complete, stage_1_complete, stage_1_5_complete (or hitl_gate_1_queued + gate_1_approved),
      stage_2_and_2_5_complete, stage_3_complete, stage_4_complete, hitl_gate_2_queued, gate_2_approved,
      hitl_gate_3_queued, invention_complete
    CHECK: all expected milestones exist in chronicle
    RESULT: COMPLETE | GAPS (list missing)

2e. Invention status is COMPLETE in Hasis:
    CHECK: invention_record.status == "COMPLETE"
    RESULT: PASS | FAIL

log_audit(session_id, "validation_complete", {
  task_id: task_id,
  all_validators_passed: <true|false>,
  failures: [<list of failed validators>]
})
```

### Step 3: Update Invention Dashboard

```
// The Invention Dashboard is a structured Hasis memory key tracking all inventions
existing_dashboard = get_redesign_memory(session_id, "INVENTION_DASHBOARD")

new_entry = {
  task_id: task_id,
  title: extract(cross_lane_synthesis, "concept_title"),
  status: "COMPLETE",
  completion_date: now(),
  master_module_path: "projects/{project}/inventions/{task_id}/MASTER_MODULE.md",
  scores: {
    novelty: extract(assessment_verdict, "scores.novelty"),
    feasibility: extract(assessment_verdict, "scores.feasibility"),
    impact: extract(assessment_verdict, "scores.impact"),
    risk: extract(assessment_verdict, "scores.risk"),
    risk_level: extract(assessment_verdict, "scores.risk_level")
  },
  feasibility_verdict: extract(feasibility_verdict, "FEASIBILITY_VERDICT"),
  final_assessment_verdict: extract(final_verdict, "final_verdict"),
  operational_conditions_count: count(extract(assessment_verdict, "operational_conditions")),
  monitoring_flags_count: count(extract(assessment_verdict, "monitoring_flags"))
}

updated_dashboard = append(existing_dashboard, new_entry)

record_memory(session_id, "INVENTION_DASHBOARD", updated_dashboard, scope="global")

log_audit(session_id, "dashboard_updated", { task_id: task_id })
```

### Step 4: Update Session Brief

```
// Session brief is a 1-2 page structured summary of current pipeline state
existing_brief = get_redesign_memory(session_id, "SESSION_BRIEF")

updated_brief = {
  last_updated: now(),
  pipeline_state: "IDLE — no active inventions",
  last_completed_invention: {
    task_id: task_id,
    title: extract(cross_lane_synthesis, "concept_title"),
    completion_date: now(),
    master_module: "projects/{project}/inventions/{task_id}/MASTER_MODULE.md"
  },
  pending_hitl_gates: get_hitl_queue(session_id),  // should be empty
  active_tasks: get_task_list(session_id, { status: "in_progress" })
}

record_memory(session_id, "SESSION_BRIEF", updated_brief, scope="global")

log_audit(session_id, "session_brief_updated", { task_id: task_id })
```

### Step 5: Record Decisions Log Entry

```
// Add ADR-format entry for this invention's key decisions
decisions_log = get_redesign_memory(session_id, "DECISIONS_LOG")

adr_entry = {
  date: now(),
  invention_id: task_id,
  title: extract(cross_lane_synthesis, "concept_title"),
  status: "ACCEPTED",
  context: "Full invention pipeline completed through 6 stages and 3 HITL gates.",
  key_decisions: [
    {
      decision: "Concept approved at Gate 1",
      operator_rationale: get_hitl_decision(task_id, "concept_approval").rationale
    },
    {
      decision: "Assessment approved at Gate 2",
      scores: extract(assessment_verdict, "scores")
    },
    {
      decision: "Master Module approved at Gate 3",
      path: "projects/{project}/inventions/{task_id}/MASTER_MODULE.md"
    }
  ],
  operational_conditions: extract(assessment_verdict, "operational_conditions"),
  monitoring_flags: extract(assessment_verdict, "monitoring_flags"),
  consequences: "Invention available for implementation at projects/{project}/inventions/{task_id}/MASTER_MODULE.md"
}

updated_decisions = append(decisions_log, adr_entry)
record_memory(session_id, "DECISIONS_LOG", updated_decisions, scope="global")

log_audit(session_id, "decisions_log_updated", { task_id: task_id })
```

### Step 6: Archive Debate Transcripts

```
// Collect all debate/council outputs for archival record
debate_archive = {
  task_id: task_id,
  archived_at: now(),
  transcripts: {
    // Ideation lane outputs
    alpha: {
      visionary: get_redesign_memory(session_id, "alpha_visionary"),
      systems_thinker: get_redesign_memory(session_id, "alpha_systems_thinker"),
      critic: get_redesign_memory(session_id, "alpha_critic"),
      convergence: get_redesign_memory(session_id, "alpha_convergence")
    },
    beta: {
      visionary: get_redesign_memory(session_id, "beta_visionary"),
      systems_thinker: get_redesign_memory(session_id, "beta_systems_thinker"),
      critic: get_redesign_memory(session_id, "beta_critic"),
      convergence: get_redesign_memory(session_id, "beta_convergence")
    },
    gamma: {
      visionary: get_redesign_memory(session_id, "gamma_visionary"),
      systems_thinker: get_redesign_memory(session_id, "gamma_systems_thinker"),
      critic: get_redesign_memory(session_id, "gamma_critic"),
      convergence: get_redesign_memory(session_id, "gamma_convergence")
    },
    radical: {
      visionary: get_redesign_memory(session_id, "radical_visionary"),
      systems_thinker: get_redesign_memory(session_id, "radical_systems_thinker"),
      critic: get_redesign_memory(session_id, "radical_critic"),
      convergence: get_redesign_memory(session_id, "radical_convergence")
    },
    // Feasibility council
    feasibility_council: {
      visionary: get_redesign_memory(session_id, "feasibility_council_visionary"),
      systems_thinker: get_redesign_memory(session_id, "feasibility_council_systems_thinker"),
      critic: get_redesign_memory(session_id, "feasibility_council_critic"),
      verdict: get_redesign_memory(session_id, "feasibility_verdict")
    },
    // Assessment council
    assessment: {
      adversarial: get_redesign_memory(session_id, "evaluation_adversarial"),
      verdict: get_redesign_memory(session_id, "assessment_verdict"),
      final: get_redesign_memory(session_id, "final_assessment_verdict")
    }
  }
}

record_memory(session_id, "debate_archive_{task_id}", debate_archive, scope="global")

log_audit(session_id, "debate_transcripts_archived", { task_id: task_id })
```

### Step 6.5: Re-index RAG

```
// After Master Module is finalized, re-index RAG so new/updated sections are searchable
// This runs the indexer for the current project only (change detection skips unchanged files)
RUN: python hasis_rag_indexer.py --project {project_name}
// project_name = "atrazero" for T-TEST/T-GEN2/T-SPACE/T-VOLT tasks
// project_name = "atrahasis" for ATRACATE/C-module/AACP/AASL tasks

log_audit(session_id, "rag_reindex_complete", {
  task_id: task_id,
  project: project_name
})
```

### Step 6.6: Rebuild GraphRAG Knowledge Graph

After RAG re-index, extract entities from the new Master Module and rebuild the knowledge graph so cross-module relationships are updated for future pipelines.

```
// Step 1: Extract entities from the new Master Module into GraphRAG extraction JSON
Agent("general-purpose", {
  description: "Extract entities for GraphRAG",
  prompt: "You are an entity extraction agent for the AtraZero GraphRAG knowledge graph.

Read the Master Module at: {master_module_path}

Extract ALL entities and relationships according to this schema:

ENTITY TYPES: material, mechanism, component, property, constraint, working_fluid, product, failure_mode, patent_claim

RELATIONSHIP TYPES: uses, enables, constrains, interfaces_with, supersedes, mitigates, degrades

Be thorough — extract every named entity and every relationship you can identify. Include cross-references to other modules/products.

Write the output as a JSON file to: projects/atrazero/graphrag/extractions/{task_id}.json

Format: {\"module_id\": \"{task_id}\", \"module_title\": \"...\", \"entities\": [{\"name\": \"...\", \"type\": \"...\", \"description\": \"...\", \"attributes\": {}}], \"relationships\": [{\"source\": \"...\", \"target\": \"...\", \"type\": \"...\", \"description\": \"...\"}]}",
  mode: "bypassPermissions"
})

WAIT FOR extraction agent. TIMEOUT: 10 minutes.

// Step 2: Also extract PHYSICS.md entries as graph entities (if project is atrazero)
// PHYSICS.md contains validated physics findings that constrain ALL products.
// These should be in the graph as constraint/property entities with relationships
// to every product they affect.
IF project_name == "atrazero":
  physics_extraction_path = "projects/atrazero/graphrag/extractions/PHYSICS.json"
  IF NOT file_exists(physics_extraction_path) OR physics_md_changed():
    Agent("general-purpose", {
      description: "Extract PHYSICS.md entities for GraphRAG",
      prompt: "You are an entity extraction agent. Read the AtraZero PHYSICS.md file at:

projects/atrazero/PHYSICS.md

Extract ALL validated physics findings as graph entities. Each finding becomes:
- A 'property' entity (quantitative findings like 'MFM-300(Al) isosteric heat = 37-42 kJ/mol')
- A 'constraint' entity (fatal incompatibilities like 'Ammonia + UiO-66 = FATAL')
- Connected to affected products via 'constrains' relationships

For fatal incompatibilities, create a constraint entity AND a 'constrains' relationship to EVERY product that uses either material in the incompatible pair.

For validated measurements, create a property entity AND an 'enables' or 'constrains' relationship to every product that depends on that value.

Write output as JSON to: projects/atrazero/graphrag/extractions/PHYSICS.json

Format: {\"module_id\": \"PHYSICS\", \"module_title\": \"Validated Physics Constraints\", \"entities\": [...], \"relationships\": [...]}

Use the same entity/relationship schema as Master Module extractions.",
      mode: "bypassPermissions"
    })
    WAIT FOR PHYSICS extraction agent. TIMEOUT: 10 minutes.

// Step 3: Rebuild the graph from all extractions (includes new module + PHYSICS)
RUN: python hasis_rag_indexer.py --project {project_name} --rebuild-graph

log_audit(session_id, "graphrag_rebuild_complete", {
  task_id: task_id,
  project: project_name,
  extraction_file: "projects/atrazero/graphrag/extractions/{task_id}.json"
})
```

### Step 7: Final Chronicle Entry and Report

```
log_audit(session_id, "closeout_complete", { task_id: task_id, timestamp: now() })

record_chronicle(session_id, "closeout_complete", {
  task_id: task_id,
  invention_title: extract(cross_lane_synthesis, "concept_title"),
  master_module_path: "projects/{project}/inventions/{task_id}/MASTER_MODULE.md",
  validators_passed: all_validators_passed,
  timestamp: now()
})

PRINT:
========================================
AtraClaude CLOSEOUT COMPLETE
========================================
Invention ID      : {task_id}
Title             : {concept_title}
Master Module     : projects/{project}/inventions/{task_id}/MASTER_MODULE.md

SCORES:
  Novelty         : {novelty}/5.0
  Feasibility     : {feasibility}/5.0
  Impact          : {impact}/5.0
  Risk            : {risk}/10 ({risk_level})

PIPELINE VALIDATION:
  Master Module   : {PASS|FAIL}
  Required Keys   : {count_present}/{total_required} present
  HITL Gates      : {ALL_GATES_PASSED|issues}
  Chronicle       : {COMPLETE|gaps}

STATE UPDATED:
  Invention Dashboard : UPDATED
  Session Brief       : UPDATED
  Decisions Log       : UPDATED (ADR entry added)
  Debate Transcripts  : ARCHIVED

SYSTEM STATE: IDLE — ready for next invention
========================================

close_session({ session_id: session_id })
```

---

## OUTPUT RULES

- Validators must run before any state update — if validation fails, report failures but still update state
- All 4 state updates (dashboard, brief, decisions, archive) must complete
- Final chronicle entry is the last Hasis write
- Report must include validation results and state update confirmation

## GUARDRAILS

- DO NOT run closeout unless invention status is COMPLETE
- DO NOT skip validation — log failures rather than ignoring them
- DO NOT modify the Master Module during closeout — read-only
- DO NOT clear Hasis memory — archive and index, do not delete

## HASIS TOOLS USED

- `get_redesign_memory` — load all outputs for archiving
- `get_audit_timeline` — collect full audit trail
- `get_chronicle` — collect all milestones
- `get_hitl_queue` — verify no pending gates remain
- `record_memory` (scope=global) — update INVENTION_DASHBOARD, SESSION_BRIEF, DECISIONS_LOG, debate_archive
- `log_audit` — closeout events, validation results
- `record_chronicle` — closeout_complete milestone
- `close_session` — final session cleanup

## AGENTS DISPATCHED

None — closeout is orchestrator-only. No subagents are dispatched.

---

**Skill Version:** 1.0
**Stage:** Closeout (post-pipeline)
**Last Updated:** 2026-03-17

