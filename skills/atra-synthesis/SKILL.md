---
name: atra-synthesis
description: Stage 1.5 — Dispatch synthesis_engineer to merge 4 lane convergence packets into unified concept. Then HITL Gate 1 for operator concept approval before research begins.
trigger: >-
  Activate after atra-ideation completes with all 4 convergence packets stored in Hasis.
model: claude-opus-4-6
requires:
  - Hasis MCP server (v1.0+) on project port (Atrahasis=9100, AtraZero=9101)
  - task_id, 4 convergence packets in Hasis (alpha_convergence, beta_convergence, gamma_convergence, radical_convergence)
  - execution_mode from ideation stage
---

# AtraClaude Stage 1.5: Cross-Lane Synthesis + HITL Gate 1

**PURPOSE:** Merge 4 lane outputs into a single best concept, then get operator approval before committing research resources.

---

## WORKFLOW

### Step 0: Check Blocking Conditions

```
blocking = get_blocking_conditions(task_id, status="OPEN")
flags    = get_monitoring_flags(task_id, status="OPEN")

IF blocking.has_blocking_p0:
  STOP — "P0 blocking condition unresolved from "
         + blocking.p0_blocking[0].source_stage + ": "
         + blocking.p0_blocking[0].condition_text
         + ". Resolve before synthesis."

IF flags.open_count > 0:
  log_audit(session_id, "open_monitoring_flags", {
    task_id, count: flags.open_count,
    flag_texts: flags.flags.map(f => f.flag_text)
  })
```

### Step 1: Load Convergence Packets

```
convergence_alpha   = get_redesign_memory(session_id, "alpha_convergence")
convergence_beta    = get_redesign_memory(session_id, "beta_convergence")
convergence_gamma   = get_redesign_memory(session_id, "gamma_convergence")
convergence_radical = get_redesign_memory(session_id, "radical_convergence")
execution_mode      = get_redesign_memory(session_id, "execution_mode")  // from ideation stage

IF any packet is missing:
  STOP — "Missing convergence packet for lane [lane]. Cannot synthesize."

log_audit(session_id, "stage_1_5_start", {
  task_id: task_id,
  convergence_packets_loaded: 4,
  timestamp: now()
})
```

### Step 2: Dispatch Synthesis Engineer

```
Agent("synthesis_engineer", {
  description: "Merge 4 lane convergence outputs into unified best concept",
  prompt: "TASK_ID: {task_id}

PROBLEM STATEMENT:
{problem_statement}

RETRIEVE FROM HASIS:
  convergence_alpha   = get_redesign_memory(session_id, "alpha_convergence")
  convergence_beta    = get_redesign_memory(session_id, "beta_convergence")
  convergence_gamma   = get_redesign_memory(session_id, "gamma_convergence")
  convergence_radical = get_redesign_memory(session_id, "radical_convergence")
  Note: Keep your working context under 8,000 tokens; summarize retrieved content if needed.

Your task: Synthesize these 4 lane outputs into a single, unified best concept.

Do not average or blend — identify the genuinely strongest elements from each lane.

PARAMETRIC FAMILY EVALUATION: Before merging, check if ANY lane flagged its concept as PARAMETRIC_CANDIDATE. If multiple lanes independently discovered mechanisms that work at different scales or environments, this is STRONG evidence of a parametric family — the lanes may be exploring different Tier B configurations of the same Tier A architecture. In that case, the unified concept should be framed as a parametric architecture (Tier A) with the strongest lane concepts as its Tier B configurations. Do NOT discard a lane's concept just because it targets a different scale — it may be a valid configuration of the same architecture.
Where lanes contradict, pick a position and explain why.
Where lanes complement, show how they integrate.

Produce:
1. UNIFIED CONCEPT — title, summary (2-3 paragraphs), key innovation
2. LANE CONTRIBUTIONS — which elements from each lane made it into the synthesis and why
3. DISCARDED ELEMENTS — what was left out and why (show the thinking, not just the list)
4. TECHNICAL APPROACH — high-level architecture or mechanism
5. NOVELTY ASSESSMENT — what makes this genuinely new
6. KNOWN RISKS — top 3 risks at this stage
7. RESEARCH QUESTIONS — what must be answered before design can begin

Store output in Hasis:
  record_memory(session_id, 'cross_lane_synthesis', [your full output], scope='task', scope_id='{task_id}', agent_type='synthesis_engineer')

Return: stored confirmation + concept title + 2-sentence summary."
})
```

### Step 3: Collect Synthesis Output

```
WAIT FOR synthesis_engineer to complete.
TIMEOUT: 30 minutes.

IF synthesis_engineer fails:
  log_audit(session_id, "agent_failure", { stage: "1.5", agent: "synthesis_engineer", error: error_message })
  queue_hitl("agent_failure_synthesis", {
    task_id,
    error: error_message,
    question: "Synthesis engineer failed. Retry, or proceed with manual synthesis input?"
  })
  WAIT FOR operator decision

cross_lane_synthesis = get_redesign_memory(session_id, "cross_lane_synthesis")

IF cross_lane_synthesis is null OR empty:
  log_audit(session_id, "output_missing", { agent: "synthesis_engineer", key: "cross_lane_synthesis" })
  queue_hitl("agent_output_missing", {
    task_id, agent: "synthesis_engineer", key: "cross_lane_synthesis",
    question: "synthesis_engineer did not store output. Retry or abort?"
  })
  WAIT FOR operator decision (RETRY | ABORT)
  IF operator_decision == "ABORT": STOP

// Schema validation
validation = validate_json_data(cross_lane_synthesis, "synthesis-report", repo_root)
IF NOT validation.passed:
  log_audit(session_id, "schema_validation_failed", {
    agent: "synthesis_engineer", schema: "synthesis-report", errors: validation.errors
  })
  queue_hitl("validation_failure", {
    task_id, agent: "synthesis_engineer", schema: "synthesis-report",
    errors: validation.errors,
    question: "synthesis_engineer output failed schema validation. Retry, skip check, or abort?"
  })
  WAIT FOR operator decision (RETRY | SKIP | ABORT)
  IF operator_decision == "ABORT": STOP

log_audit(session_id, "synthesis_complete", {
  task_id: task_id,
  synthesis_stored: true,
  timestamp: now()
})
```

// Stage completion check
stage_check = validate_stage_completion(task_id, "synthesis")
IF NOT stage_check.passed:
  log_audit(session_id, "stage_validation_failed", {
    stage: "synthesis", missing_keys: stage_check.missing_keys,
    unresolved_p0: stage_check.unresolved_p0
  })
  queue_hitl("stage_validation_failure", {
    task_id, stage: "synthesis", check_result: stage_check,
    question: "Stage 'synthesis' validation failed. Missing: "
              + stage_check.missing_keys + ". Retry or abort?"
  })
  WAIT FOR operator decision (RETRY | ABORT)
  IF operator_decision == "ABORT": STOP
```

### Step 3.5: Post-Invention Comparison (conditional)

```
// Survey the Atrahasis repo for existing tech that addresses the same problem
survey_path = "C:\\Users\\jever\\OneDrive\\Desktop\\Atrahasis Tech Documentation\\"

// Dispatch 2-3 parallel survey agents to read MASTER_MODULE.md files in the repo
// looking for capabilities that overlap with the synthesized concept
survey_results = PARALLEL_DISPATCH([
  Agent("domain_translator", { task: "survey repo for tech overlapping with: " + concept_summary }),
  Agent("memory_reuse_analyst", { task: "search Hasis memory for prior inventions addressing: " + concept_summary })
])

WAIT FOR survey_results. TIMEOUT: 15 minutes.

IF survey_results.comparable_tech_found:
  // Dispatch invention_comparator with new concept + found existing tech
  Agent("invention_comparator", {
    description: "Compare new synthesized concept against existing Atrahasis tech",
    prompt: "TASK_ID: {task_id}
COMPARISON TYPE: post-synthesis

NEW INVENTION (synthesized concept):
RETRIEVE FROM HASIS:
  cross_lane_synthesis = get_redesign_memory(session_id, "cross_lane_synthesis")
  Note: Keep your working context under 8,000 tokens; summarize retrieved content if needed.

EXISTING TECH FOUND:
{survey_results.comparable_tech}

Compare these on: technical merit, capability, architectural fit, novelty, simplicity.
Issue verdict: KEEP_NEW | KEEP_EXISTING | COMBINE
Store in Hasis: post_invention_comparison_{task_id}"
  })

  WAIT FOR invention_comparator. TIMEOUT: 20 minutes.

  post_invention_comparison = get_redesign_memory(session_id, "post_invention_comparison_{task_id}")

  log_audit(session_id, "post_invention_comparison_complete", {
    task_id: task_id,
    verdict: extract(post_invention_comparison, "verdict"),
    comparable_tech_found: survey_results.comparable_tech_names
  })

ELSE:
  post_invention_comparison = null
  log_audit(session_id, "post_invention_comparison_skipped", {
    task_id: task_id,
    reason: "no comparable tech found in repo survey"
  })
```

### Step 4: Build HITL Gate 1 Decision Packet

```
// Prepare decision packet for operator
decision_packet = {
  task_id: task_id,
  gate: "HITL_GATE_1_CONCEPT_APPROVAL",
  question: "Stage 1.5 synthesis complete. Review concept and approve to proceed to research.",
  context: {
    problem_statement: problem_statement,
    concept_title: extract(cross_lane_synthesis, "concept_title"),
    concept_summary: extract(cross_lane_synthesis, "summary"),
    key_innovation: extract(cross_lane_synthesis, "key_innovation"),
    known_risks: extract(cross_lane_synthesis, "known_risks"),
    research_questions: extract(cross_lane_synthesis, "research_questions"),
    execution_mode: execution_mode,
    synthesis_full: cross_lane_synthesis,
    post_invention_comparison: post_invention_comparison  // null if no comparable tech found
  },
  options: [
    "APPROVE — proceed to Stage 2 Research",
    "REJECT — stop pipeline, provide feedback",
    "PIVOT — return to ideation with revised direction",
    "HOLD — pause pipeline, return later"
  ]
}

IF execution_mode == "DEGRADED_LEAD_ONLY":
  decision_packet.degraded_mode_notice = "NOTICE: This pipeline ran in DEGRADED mode (lead-only, not parallel Agent Teams). Results are valid but may lack genuine multi-agent diversity. Acknowledge degraded execution before concept approval counts."
  decision_packet.options.unshift("ACKNOWLEDGE_DEGRADED — accept degraded results explicitly before approving concept")
```

### Step 5: Queue HITL Gate 1

```
queue_hitl("concept_approval", {
  task_id: task_id,
  question: decision_packet.question,
  context: decision_packet,
  priority: "normal"
})

record_chronicle(session_id, "hitl_gate_1_queued", {
  task_id: task_id,
  concept: extract(cross_lane_synthesis, "concept_title"),
  timestamp: now()
})

REPORT: "HITL Gate 1 queued. Awaiting operator concept approval."
WAIT FOR operator response (infinite timeout)
```

### Step 6: Process Gate 1 Decision

```
IF operator_decision == "APPROVE" OR operator_decision == "ACKNOWLEDGE_DEGRADED+APPROVE":
  record_hitl_decision(session_id, "concept_approval", {
    decision: "APPROVE",
    rationale: operator_rationale,
    operator_id: current_user,
    degraded_acknowledged: (execution_mode == "DEGRADED_LEAD_ONLY")
  })
  update_invention(task_id, { stage: "2_research", status: "APPROVED_GATE_1" })
  record_chronicle(session_id, "gate_1_approved", {
    task_id: task_id,
    concept: extract(cross_lane_synthesis, "concept_title"),
    timestamp: now()
  })
  REPORT: "Gate 1 approved. Proceeding to Stage 2: Research."

  // Dispatch Chronicler — update pipeline state after Gate 1 approval
  Agent("chronicler", {
    description: "Update pipeline state after Stage 1.5 synthesis and Gate 1 approval",
    prompt: "MODE: POST_STAGE
TASK_ID: {task_id}
STAGE_COMPLETED: gate_1_approved

STAGE OUTPUTS (Hasis keys available):
  cross_lane_synthesis

HITL DECISION:
  gate: concept_approval
  decision: APPROVE
  operator_id: {current_user}
  concept_title: {extract(cross_lane_synthesis, concept_title)}

NEXT STAGE: 2_research

Update SESSION_BRIEF (concept approved — pipeline advancing to research), INVENTION_DASHBOARD (stage = 2_research, status = APPROVED_GATE_1), DECISIONS_LOG (add ADR entry: CONCEPT_SELECTION — operator approved concept {concept_title} at Gate 1), PATTERN_REGISTER (check if synthesis produced any novel cross-domain mechanisms worth registering), TRIBUNAL_LOG (record synthesis as deliberative output — synthesis_engineer merged 4 lanes). Prepare active_injection for stage 2_research including relevant research patterns and prior art categories from this domain."
  })

  WAIT FOR chronicler. TIMEOUT: 10 minutes.
  chronicle_update = get_redesign_memory(session_id, "chronicle_update_gate_1_approved")
  active_injection = extract(chronicle_update, "active_injection_for_next_stage")

  INVOKE atra-research with: { task_id }
  // All other context (problem_statement, cross_lane_synthesis, active_injection)
  // is stored in Hasis and retrieved by atra-research agents directly.

IF operator_decision == "REJECT":
  record_hitl_decision(session_id, "concept_approval", {
    decision: "REJECT",
    rationale: operator_rationale,
    operator_id: current_user
  })
  log_audit(session_id, "pipeline_rejected_gate_1", { task_id, reason: operator_rationale, timestamp: now() })
  update_invention(task_id, { status: "REJECTED_GATE_1" })
  REPORT: "Pipeline stopped at Gate 1. Feedback recorded."
  STOP

IF operator_decision == "PIVOT":
  record_hitl_decision(session_id, "concept_approval", {
    decision: "PIVOT",
    pivot_direction: operator_pivot_direction,
    operator_id: current_user
  })
  log_audit(session_id, "pipeline_pivot_gate_1", { task_id, pivot: operator_pivot_direction })
  REPORT: "Pivot requested. Re-invoking atra-pre-ideation with revised direction."
  INVOKE atra-pre-ideation with: {
    task_id,
    problem_statement: operator_pivot_direction OR original_problem_statement,
    pivot_notes: operator_pivot_direction
  }

IF operator_decision == "HOLD":
  log_audit(session_id, "pipeline_held_gate_1", { task_id, timestamp: now() })
  REPORT: "Pipeline paused at Gate 1. Resume with: approve concept [task_id]"
  STOP (state preserved in Hasis)
```

---

## OUTPUT RULES

- Synthesis output must be stored in Hasis before HITL gate is queued
- If execution was DEGRADED, separate degraded acknowledgement from concept approval
- Include full synthesis context in decision packet (not just summary)
- Record the gate decision in Hasis before advancing

## GUARDRAILS

- DO NOT advance to research without explicit APPROVE decision from operator
- DO NOT conflate degraded-mode acknowledgement with concept approval (two separate decisions)
- DO NOT skip the HITL gate — no auto-approval
- HOLD is a valid state — pipeline can resume from Hasis state

## HASIS TOOLS USED

- `get_redesign_memory` — load convergence packets
- `log_audit` — stage start, synthesis complete, gate events, errors
- `record_chronicle` — gate queued, gate approved milestones
- `queue_hitl` — operator decision gate
- `record_hitl_decision` — persist operator decision
- `update_invention` — advance stage and status
- `get_redesign_memory` — synthesis output collection

## AGENTS DISPATCHED

1. `synthesis_engineer` — cross-lane concept integration (sequential)

---

**Skill Version:** 1.0
**Stage:** 1.5 — Cross-Lane Synthesis + HITL Gate 1
**Last Updated:** 2026-03-17

