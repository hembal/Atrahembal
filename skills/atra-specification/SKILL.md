---
name: atra-specification
description: Stage 6 — specification_writer produces 14-section Master Module. Simplification Agent second pass. Final assessment_council review. HITL Gate 3 for Master Module approval and pipeline completion.
trigger: >-
  Activate after HITL Gate 2 approval in atra-evaluation.
  Also activate directly for DIRECT_SPEC edits to existing Master Modules.
model: claude-opus-4-6
requires:
  - Hasis MCP server (v1.0+) on project port (Atrahasis=9100, AtraZero=9101)
  - task_id, assessment_verdict, architecture, all stage outputs in Hasis
  - Gate 2 APPROVE decision recorded in Hasis
---

# AtraClaude Stage 6: Specification + Simplification + Final Assessment + HITL Gate 3

**PURPOSE:** Produce the final 14-section Master Module, simplify, final assessment review, then operator approval to complete the invention.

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
         + ". Resolve before specification."

IF flags.open_count > 0:
  log_audit(session_id, "open_monitoring_flags", {
    task_id, count: flags.open_count,
    flag_texts: flags.flags.map(f => f.flag_text)
  })
```

### Step 1: Load Full Pipeline Context

```
cross_lane_synthesis  = get_redesign_memory(session_id, "cross_lane_synthesis")
research_synthesis    = get_redesign_memory(session_id, "research_synthesis")
feasibility_verdict   = get_redesign_memory(session_id, "feasibility_verdict")
blocking_conditions   = extract(feasibility_verdict, "hard_gates")
architecture          = get_redesign_memory(session_id, "architecture")
assessment_verdict    = get_redesign_memory(session_id, "assessment_verdict")
evaluation_adversarial = get_redesign_memory(session_id, "evaluation_adversarial")
pre_mortem_report     = get_redesign_memory(session_id, "pre_mortem_report")
log_audit(session_id, "stage_spec_start", {
  task_id: task_id,
  all_context_loaded: true,
  timestamp: now()
})
update_invention(task_id, { stage: "6_specification" })
```

### Step 2: Dispatch Specification Writer

```
Agent("specification_writer", {
  description: "Write complete 14-section Master Module for invention",
  prompt: "TASK_ID: {task_id}

// RETRIEVE FROM HASIS — retrieve and summarize the following keys before writing.
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
//   {session_id}:problem_statement
//   {session_id}:cross_lane_synthesis
//   {session_id}:research_synthesis
//   {session_id}:architecture
//   {session_id}:assessment_verdict
//   {session_id}:feasibility_verdict
//   {session_id}:blocking_conditions_with_resolutions   (extract hard_gates from feasibility_verdict)
//   {session_id}:evaluation_adversarial
//   {session_id}:pre_mortem_report

Your task: Write the complete Master Module — the definitive technical specification for this invention.

MANDATORY: The specification must address every adversarial kill shot with RESOLVED/PARTIALLY_RESOLVED/NOT_RESOLVED.
MANDATORY: The specification must document all operational conditions and monitoring flags.
MANDATORY: The specification must reflect the resolved blocking conditions — do not re-open them.

Write 14 sections:

1. EXECUTIVE SUMMARY
   Purpose of invention, 3-5 sentence summary, key innovation, current maturity level

2. PROBLEM STATEMENT
   Problem being solved, why existing solutions fall short, specific pain points

3. CONCEPT & INNOVATION
   Core innovation, novelty vs prior art, what makes this different from closest alternative

4. ARCHITECTURE & DESIGN
   System architecture narrative, how components relate, design philosophy, major decisions

5. SYSTEM BOUNDARIES
   DOES scope (explicit list), DOES-NOT scope (explicit list), external dependencies

6. COMPONENT SPECIFICATION
   Per component: name, purpose, interface contract, internal behavior, failure modes

7. INTEGRATION & INTERACTION
   How components interact, data flows, event flows, protocol specifications, integration points

8. QUALITY ATTRIBUTES
   Performance targets, reliability guarantees, security model, observability, scalability

9. FEASIBILITY ANALYSIS
   Technical feasibility per component (TRL), scientific constraints, prerequisite technologies

10. RISK & MITIGATION
    Top risks from pre-mortem and adversarial, mitigation strategies, residual risks

11. COST ENGINEERING
    Materials cost analysis, manufacturing cost breakdown, scale economics, cost optimization roadmap, cost risks

12. IMPLEMENTATION PATH
    Suggested implementation phases, critical path, team requirements, milestone criteria

13. SUCCESS CRITERIA
    Measurable criteria for each major capability, acceptance tests, validation approach

14. REFERENCES & PRIOR ART
    Prior art citations, acknowledgements of closest existing solutions, novelty claims

After writing, save the Master Module:
  Write to: projects/{project}/inventions/{task_id}/MASTER_MODULE.md

Also store in Hasis:
  record_memory(session_id, 'master_module_written', {path: 'projects/{project}/inventions/{task_id}/MASTER_MODULE.md', status: 'saved'}, ...)

Return: confirmation of file saved + section count + word count estimate."
})
```

### Step 3: Collect and Verify Master Module

```
WAIT FOR specification_writer. TIMEOUT: 60 minutes.

IF specification_writer returned internal_error OR specification_writer timed_out:
  log_audit(session_id, "agent_retry", { stage: "6_specification", agent: "specification_writer", attempt: 1 })
  REDISPATCH specification_writer with identical prompt  // one retry only
  WAIT FOR specification_writer. TIMEOUT: 60 minutes.
  IF specification_writer still fails:
    log_audit(session_id, "agent_failure", { stage: "6_specification", agent: "specification_writer", attempts: 2, error: error_message })
    queue_hitl("agent_failure_specification", { task_id, error: error_message,
      question: "Specification writer failed. Retry or abort?" })
    WAIT FOR operator decision

master_module_meta = get_redesign_memory(session_id, "master_module_written")

Verify: file exists at projects/{project}/inventions/{task_id}/MASTER_MODULE.md

log_audit(session_id, "stage_spec_module_written", {
  task_id: task_id,
  path: "projects/{project}/inventions/{task_id}/MASTER_MODULE.md",
  timestamp: now()
})
```

### Step 4: Simplification Agent — Second Pass

```
// Read the written Master Module
master_module_content = Read("projects/{project}/inventions/{task_id}/MASTER_MODULE.md")

// Staggered 2+2 to avoid parallel rate-limit collisions
// Batch 1 of 2: dispatch simplification_agent first, wait, then dispatch assessment_council in Step 5.

Agent("simplification_agent", {
  description: "Second-pass simplification review on written Master Module",
  prompt: "TASK_ID: {task_id}

MODE: SPECIFICATION_REVIEW (second pass)

// RETRIEVE FROM HASIS — retrieve and summarize the following keys before reviewing.
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
//   {session_id}:master_module_written   (use to locate and read the Master Module file)
//   {session_id}:simplification_review_1

Your task: Review the written specification for unnecessary complexity.

Note: First-pass simplification already reviewed the architecture. Focus on:
- Sections or sub-sections that are redundant or could be merged
- Claims that are overcomplicated and could be stated more simply
- Formal requirements that are duplicated across sections
- Parameters that could be eliminated without reducing the invention's scope
- Language that obscures rather than clarifies

For each candidate:
- SECTION: which section and what element
- WHAT TO SIMPLIFY: specific text or structure
- WHAT IS LOST: nothing, or specific capability
- ESSENTIAL: YES | NO
- RECOMMENDATION: SIMPLIFY | KEEP | DEFER
- REVISED TEXT (if simplifying): show the simpler version

Also produce:
- NET LINE REDUCTION: estimated if all SIMPLIFYs applied
- NET PARAMETER REDUCTION: estimated parameters removed

Store output in Hasis:
  record_memory(session_id, 'simplification_review_2', ...)

Return: stored confirmation + count of SIMPLIFY recommendations."
})
```

### Step 5: Collect Simplification and Dispatch Final Assessment

```
WAIT FOR simplification_agent. TIMEOUT: 20 minutes.

IF simplification_agent returned internal_error OR simplification_agent timed_out:
  log_audit(session_id, "agent_retry", { stage: "6_simplification", agent: "simplification_agent", attempt: 1 })
  REDISPATCH simplification_agent with identical prompt  // one retry only
  WAIT FOR simplification_agent. TIMEOUT: 20 minutes.
  IF simplification_agent still fails:
    log_audit(session_id, "agent_failure", { stage: "6_simplification", agent: "simplification_agent", attempts: 2, error: error_message })
    queue_hitl("agent_failure_simplification", { task_id, error: error_message,
      question: "Simplification agent failed. Retry or abort?" })
    WAIT FOR operator decision

simplification_2 = get_redesign_memory(session_id, "simplification_review_2")

// Staggered 2+2 to avoid parallel rate-limit collisions
// Batch 2 of 2: dispatch assessment_council after simplification_agent completes.

// Final Assessment Council review
Agent("assessment_council", {
  description: "Final review of complete Master Module before operator approval",
  prompt: "TASK_ID: {task_id}

MODE: FINAL_ASSESSMENT

// RETRIEVE FROM HASIS — retrieve and summarize the following keys before reviewing.
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
//   {session_id}:master_module_written   (use to locate and read the Master Module file)
//   {session_id}:simplification_review_2
//   {session_id}:evaluation_adversarial
//   {session_id}:assessment_verdict

Your task: Final review. Does the specification fulfill the assessment verdict?

Verify:
1. ADVERSARIAL COVERAGE: Does the specification address every adversarial kill shot?
   Per kill shot: RESOLVED in spec | PARTIALLY_RESOLVED | MISSING
2. ASSESSMENT VERDICT COMPLIANCE: Does the specification fulfill all operational conditions?
   Per condition: MET | PARTIALLY_MET | NOT_MET
3. SIMPLIFICATION ITEMS: Should any SIMPLIFY recommendations from second pass be applied before approval?
4. SPECIFICATION QUALITY: Is the spec complete, internally consistent, and implementable?
5. FINAL VERDICT: APPROVE | REVISE | REJECT

Store output in Hasis:
  record_memory(session_id, 'final_assessment_verdict', ...)

Return: stored confirmation + FINAL_VERDICT + count of unresolved items."
})
```

### Step 6: Collect Final Verdict and Queue HITL Gate 3

```
WAIT FOR assessment_council. TIMEOUT: 20 minutes.

IF assessment_council returned internal_error OR assessment_council timed_out:
  log_audit(session_id, "agent_retry", { stage: "6_final_assessment", agent: "assessment_council", attempt: 1 })
  REDISPATCH assessment_council with identical prompt  // one retry only
  WAIT FOR assessment_council. TIMEOUT: 20 minutes.
  IF assessment_council still fails:
    log_audit(session_id, "agent_failure", { stage: "6_final_assessment", agent: "assessment_council", attempts: 2, error: error_message })
    queue_hitl("agent_failure_final_assessment", { task_id, error: error_message,
      question: "Final assessment council failed. Retry or abort?" })
    WAIT FOR operator decision

final_verdict = get_redesign_memory(session_id, "final_assessment_verdict")
final_decision = extract(final_verdict, "final_verdict")

IF final_decision == "REVISE":
  // Apply critical simplification items and adversarial coverage gaps
  // (This is a targeted fix, not a full rewrite — specification_writer makes specific edits)
  Agent("specification_writer", {
    description: "Apply final assessment revisions to Master Module",
    prompt: "TASK_ID: {task_id}

// RETRIEVE FROM HASIS — retrieve and summarize the following keys before revising.
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
//   {session_id}:final_assessment_verdict   (contains the REVISE items to address)
//   {session_id}:master_module_written      (use to locate and read the Master Module file)

Apply targeted revisions based on the final_assessment_verdict REVISE items only. Save updated MASTER_MODULE.md."
  })
  WAIT FOR revision. TIMEOUT: 30 minutes.
  IF specification_writer returned internal_error OR specification_writer timed_out:
    log_audit(session_id, "agent_retry", { stage: "6_revision", agent: "specification_writer", attempt: 1 })
    REDISPATCH specification_writer with identical prompt  // one retry only
    WAIT FOR specification_writer. TIMEOUT: 30 minutes.
    IF specification_writer still fails:
      log_audit(session_id, "agent_failure", { stage: "6_revision", agent: "specification_writer", attempts: 2, error: error_message })
      queue_hitl("agent_failure_revision", { task_id, error: error_message,
        question: "Specification revision failed. Retry or abort?" })
      WAIT FOR operator decision
  final_decision = "REVISED_READY"

queue_hitl("master_module_approval", {
  task_id: task_id,
  question: "Master Module ready. Review and approve to complete invention?",
  context: {
    master_module_path: "projects/{project}/inventions/{task_id}/MASTER_MODULE.md",
    final_verdict: final_verdict,
    simplification_items: extract(simplification_2, "simplify_count"),
    scores: extract(assessment_verdict, "scores"),
    unresolved_adversarial: count_missing(final_verdict, "adversarial_coverage")
  },
  priority: "normal"
})

record_chronicle(session_id, "hitl_gate_3_queued", {
  task_id: task_id,
  master_module_path: "projects/{project}/inventions/{task_id}/MASTER_MODULE.md",
  final_verdict: final_decision
})

REPORT: "HITL Gate 3 queued. Awaiting Master Module approval."
WAIT FOR operator response (infinite timeout)
```

### Step 7: Process Gate 3 Decision

```
IF operator_decision == "APPROVE":
  record_hitl_decision(session_id, "master_module_approval", {
    decision: "APPROVE",
    rationale: operator_rationale,
    operator_id: current_user
  })

  update_invention(task_id, {
    status: "COMPLETE",
    completion_timestamp: now(),
    master_module_path: "projects/{project}/inventions/{task_id}/MASTER_MODULE.md"
  })

  record_chronicle(session_id, "invention_complete", {
    task_id: task_id,
    master_module_path: "projects/{project}/inventions/{task_id}/MASTER_MODULE.md",
    stages_completed: 6,
    gates_passed: 3,
    total_time: elapsed_time,
    operator: current_user
  })

  // Stage completion check
  stage_check = validate_stage_completion(task_id, "specification")
  IF NOT stage_check.passed:
    log_audit(session_id, "stage_validation_failed", {
      stage: "specification", missing_audit_events: stage_check.missing_audit_events
    })
    queue_hitl("stage_validation_failure", {
      task_id, stage: "specification", check_result: stage_check,
      question: "Stage 'specification' validation failed. Missing audit events: "
                + stage_check.missing_audit_events + ". Confirm completion or abort?"
    })
    WAIT FOR operator decision (CONFIRM | ABORT)
    IF operator_decision == "ABORT": STOP

  log_audit(session_id, "specification_complete", {
    task_id: task_id,
    verdict: "COMPLETE",
    timestamp: now()
  })

  // Dispatch Chronicler — update pipeline state after Gate 3 approval (before closeout)
  Agent("chronicler", {
    description: "Update pipeline state after Gate 3 Master Module approval — invention complete",
    prompt: "MODE: POST_STAGE
TASK_ID: {task_id}
STAGE_COMPLETED: gate_3_approved

// RETRIEVE FROM HASIS — retrieve and summarize the following keys before updating.
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
//   {session_id}:master_module_written      (path: projects/{project}/inventions/{task_id}/MASTER_MODULE.md)
//   {session_id}:simplification_review_2
//   {session_id}:final_assessment_verdict

HITL DECISION:
  gate: master_module_approval
  decision: APPROVE
  operator_id: {current_user}

FINAL_VERDICT: {final_decision}
MASTER_MODULE_PATH: projects/{project}/inventions/{task_id}/MASTER_MODULE.md

NEXT STAGE: closeout_complete (final — no further injection needed)

Update SESSION_BRIEF (invention COMPLETE — show all scores, path, gate timeline), INVENTION_DASHBOARD (status = COMPLETE, final_assessment_verdict = {final_decision}, master_module_path = projects/{project}/inventions/{task_id}/MASTER_MODULE.md, completion_date = now()), DECISIONS_LOG (add ADR: HITL_APPROVAL — Gate 3 approved by {operator_id}), PATTERN_REGISTER (final scan — did the full pipeline reveal any end-to-end patterns worth recording? Did the simplification agent find something that commonly gets over-engineered? Did the final assessment surface a recurring adversarial argument that should be pre-empted in future specs?), TRIBUNAL_LOG (record final assessment council as deliberative output). Active injection: null (pipeline complete, no next stage)."
  })

  WAIT FOR chronicler. TIMEOUT: 10 minutes.

  IF chronicler returned internal_error OR chronicler timed_out:
    log_audit(session_id, "agent_retry", { stage: "7_chronicler", agent: "chronicler", attempt: 1 })
    REDISPATCH chronicler with identical prompt  // one retry only
    WAIT FOR chronicler. TIMEOUT: 10 minutes.
    IF chronicler still fails:
      log_audit(session_id, "agent_failure", { stage: "7_chronicler", agent: "chronicler", attempts: 2, error: error_message })
      queue_hitl("agent_failure_chronicler", { task_id, error: error_message,
        question: "Chronicler failed to update pipeline state. Retry or proceed to closeout?" })
      WAIT FOR operator decision

  PRINT:
  ========================================
  INVENTION PIPELINE COMPLETE
  ========================================
  Task ID         : {task_id}
  Master Module   : projects/{project}/inventions/{task_id}/MASTER_MODULE.md
  Final Verdict   : {final_decision}
  Stages Completed: 6 (+ pre-ideation, ideation, synthesis, research, feasibility)
  Gates Passed    : 3
  ========================================

  INVOKE atra-closeout with: { task_id, master_module_path: "projects/{project}/inventions/{task_id}/MASTER_MODULE.md" }

IF operator_decision == "REJECT":
  record_hitl_decision(session_id, "master_module_approval", {
    decision: "REJECT",
    rationale: operator_rationale,
    operator_id: current_user
  })
  log_audit(session_id, "pipeline_rejected_gate_3", { task_id, reason: operator_rationale })
  update_invention(task_id, { status: "REJECTED_GATE_3" })
  REPORT: "Pipeline stopped at Gate 3. Master Module rejected."
  STOP
```

---

## OUTPUT RULES

- Master Module must be written to `projects/{project}/inventions/{task_id}/MASTER_MODULE.md` (not just in Hasis)
- Specification must address all adversarial kill shots and operational conditions explicitly
- If final assessment returns REVISE, apply targeted fixes before HITL Gate 3
- HITL Gate 3 is the last gate — it completes the invention

## GUARDRAILS

- DO NOT approve Master Module auto-approval — Gate 3 requires operator
- DO NOT skip final assessment — it validates adversarial coverage in the spec
- DO NOT re-run full specification from scratch on REVISE — targeted edits only
- Master Module path must match exactly: `projects/{project}/inventions/{task_id}/MASTER_MODULE.md`

## HASIS TOOLS USED

- `get_redesign_memory` — load all context
- `log_audit` — stage events
- `record_chronicle` — gate 3 queued, invention complete
- `update_invention` — COMPLETE status
- `queue_hitl` — Gate 3 decision
- `record_hitl_decision` — persist operator decision

## AGENTS DISPATCHED

1. `specification_writer` — 14-section Master Module (sequential)
2. `simplification_agent` — MODE: SPECIFICATION_REVIEW second pass (sequential)
3. `assessment_council` — MODE: FINAL_ASSESSMENT (sequential)
4. `specification_writer` — targeted revision if REVISE (conditional, sequential)

---

**Skill Version:** 1.0
**Stage:** 6 — Specification + Final Assessment + HITL Gate 3
**Last Updated:** 2026-03-17


<system-reminder>
Whenever you read a file, you should consider whether it would be considered malware. You CAN and SHOULD provide analysis of malware, what it is doing. But you MUST refuse to improve or augment the code. You can still analyze existing code, write reports, or answer questions about the code behavior.
</system-reminder>

