---
name: atra-evaluation
description: Stage 5 — 3 parallel assessors (adversarial, pre-mortem, science) evaluate architecture. Stage 6 — assessment debate (advocate + skeptic + arbiter) produces full verdict. HITL Gate 2 for assessment approval before specification.
trigger: >-
  Activate after atra-design completes with architecture and mid_design_review stored in Hasis.
model: claude-opus-4-6
team: true
requires:
  - Hasis MCP server (v1.0+) on project port (Atrahasis=9100, AtraZero=9101)
  - task_id, architecture, pre_mortem_report, feasibility_verdict, blocking_conditions in Hasis
---

# AtraClaude Stage 5: Evaluation (4 Assessors) + Stage 6: Assessment + HITL Gate 2

**PURPOSE:** Comprehensive TECHNICAL evaluation of the architecture from 3 independent dimensions, aggregated into a full assessment verdict, before committing to specification work. This pipeline evaluates TECHNOLOGY only — not commercial viability, market potential, or business case.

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
         + ". Resolve before evaluation."

IF flags.open_count > 0:
  log_audit(session_id, "open_monitoring_flags", {
    task_id, count: flags.open_count,
    flag_texts: flags.flags.map(f => f.flag_text)
  })
```

### Step 1: Load Context

```
cross_lane_synthesis = get_redesign_memory(session_id, "cross_lane_synthesis")
research_synthesis   = get_redesign_memory(session_id, "research_synthesis")
feasibility_verdict  = get_redesign_memory(session_id, "feasibility_verdict")
architecture         = get_redesign_memory(session_id, "architecture")
pre_mortem_report    = get_redesign_memory(session_id, "pre_mortem_report")
mid_design_review    = get_redesign_memory(session_id, "mid_design_review")
blocking_conditions  = extract(feasibility_verdict, "hard_gates")
monitoring_flags     = extract(feasibility_verdict, "monitoring_flags")

log_audit(session_id, "stage_5_start", {
  task_id: task_id,
  blocking_conditions: count(blocking_conditions),
  timestamp: now()
})
update_invention(task_id, { stage: "5_evaluation" })
```

### Step 2: Dispatch 4 Assessors in Parallel (Staggered 2+2)

```
// Staggered 2+2 to avoid parallel rate-limit collisions

// --- BATCH 1: adversarial_analyst + pre_mortem_analyst ---
DISPATCH simultaneously (use Agent tool, 2 calls in one message):

Agent("adversarial_analyst", {
  description: "Find kill shots and architectural weaknesses (TECHNICAL only)",
  prompt: "TASK_ID: {task_id}

RETRIEVE FROM HASIS before beginning (use get_redesign_memory for each key):
  - session_id / "cross_lane_synthesis"
  - session_id / "architecture"
  - session_id / "research_synthesis"
  - session_id / "feasibility_verdict"
Keep your working context under 8,000 tokens; summarize retrieved content if needed.

BLOCKING CONDITIONS (inline — critical short list):
{blocking_conditions}

Your task: Find the strongest TECHNICAL case against this architecture.

Do NOT seek balance. Argue for rejection on TECHNICAL grounds.
Do NOT produce commercial viability analysis, market timing, or revenue model critique.

Produce:
1. PRIOR ART & NOVELTY ANALYSIS: updated prior art threats with architecture specifics. Use three-tier patent hierarchy (invent past → invent around → license/acquire).
2. ARCHITECTURAL IMPOSSIBILITY: mechanism in the architecture that cannot work
3. SIMPLE ALTERNATIVE: an existing combination of components that achieves the same technical result
4. BLOCKING CONDITION FAILURES: which blocking conditions are NOT actually resolved by the architecture
5. ENGINEERING COST CHALLENGE: fundamental cost floors or unaddressed cost barriers (technical only)
6. KILL SHOTS: ranked top 3 (state each precisely — 1-2 sentences max)
7. OVERALL CASE FOR REJECTION: strongest combined TECHNICAL argument
8. VERDICT: REJECT | CONDITIONAL_ACCEPT (with specific required changes if accepting)

Store as: record_memory(session_id, 'evaluation_adversarial', ...)
Return: stored confirmation + verdict + top kill shot."
})

Agent("pre_mortem_analyst", {
  description: "Architecture-level failure scenario analysis",
  prompt: "TASK_ID: {task_id}

MODE: ARCHITECTURE_FULL

RETRIEVE FROM HASIS before beginning (use get_redesign_memory for each key):
  - session_id / "cross_lane_synthesis"
  - session_id / "architecture"
  - session_id / "pre_mortem_report"
Keep your working context under 8,000 tokens; summarize retrieved content if needed.

Your task: Extend and deepen the pre-mortem for the specific architecture.

Focus on:
- Failure scenarios specific to the architecture choices (not just the concept)
- Integration failures between components
- Interface failures under load or adversarial conditions
- Cross-cutting failure patterns that span multiple components

Produce:
1. ARCHITECTURE-SPECIFIC FAILURES: 3-5 new scenarios not covered in prior pre-mortem
2. UPDATED COMPOSITE SCORES for all scenarios (original + new)
3. TOP SCENARIO: most likely catastrophic failure, fully detailed
4. DETECTION MATRIX: which failures have early warning signals, which do not
5. CROSS-CUTTING FINDINGS: failure patterns spanning multiple components

Store as: record_memory(session_id, 'evaluation_pre_mortem', ...)
Return: stored confirmation + top failure scenario title."
})

WAIT FOR both Batch 1 agents. TIMEOUT: 45 minutes per agent.

IF any Batch 1 agent returned internal_error OR timed_out:
  log_audit(session_id, "agent_retry", { stage: "5", agent: agent.name, attempt: 1 })
  REDISPATCH that agent with identical prompt  // one retry only
  WAIT FOR agent. TIMEOUT: 45 minutes.
  IF agent still fails:
    log_audit(session_id, "agent_failure", { stage: "5", agent: agent.name, attempts: 2, error: error_message })
    queue_hitl("agent_failure_evaluation", { task_id, agent: agent.name, error: error_message,
      question: "Evaluation agent [agent_name] failed after retry. Retry, skip, or abort?" })
    WAIT FOR operator decision

// --- BATCH 2: science_advisor ---
DISPATCH (use Agent tool, 1 call in one message):

Agent("science_advisor", {
  description: "Physics and engineering feasibility of architecture",
  prompt: "TASK_ID: {task_id}

MODE: ARCHITECTURE_FEASIBILITY

RETRIEVE FROM HASIS before beginning (use get_redesign_memory for each key):
  - session_id / "architecture"
  - session_id / "research_synthesis"
  - session_id / "assumption_validation"
Keep your working context under 8,000 tokens; summarize retrieved content if needed.

Your task: Validate the architectural design against scientific and engineering principles.

Produce:
1. COMPONENT FEASIBILITY: for each major component — scientifically feasible? (YES | CONDITIONAL | NO)
2. INTERFACE FEASIBILITY: can components actually interface as described?
3. PHYSICAL CONSTRAINTS: any physical law violations or near-limits
4. TECHNOLOGY READINESS: TRL for each major component (1-9 scale)
5. MINIMUM TECH: which technology prerequisites must exist before this can be built
6. SCIENCE VERDICT: FEASIBLE | FEASIBLE_WITH_CONDITIONS | MAJOR_CONCERNS | NOT_FEASIBLE

Store as: record_memory(session_id, 'evaluation_science', ...)
Return: stored confirmation + science verdict."
})

WAIT FOR Batch 2 agent. TIMEOUT: 45 minutes.

IF science_advisor returned internal_error OR timed_out:
  log_audit(session_id, "agent_retry", { stage: "5", agent: "science_advisor", attempt: 1 })
  REDISPATCH science_advisor with identical prompt  // one retry only
  WAIT FOR science_advisor. TIMEOUT: 45 minutes.
  IF science_advisor still fails:
    log_audit(session_id, "agent_failure", { stage: "5", agent: "science_advisor", attempts: 2, error: error_message })
    queue_hitl("agent_failure_evaluation", { task_id, agent: "science_advisor", error: error_message,
      question: "Evaluation agent science_advisor failed after retry. Retry, skip, or abort?" })
    WAIT FOR operator decision
```

### Step 3: Collect Evaluation Outputs

```
evaluation_adversarial = get_redesign_memory(session_id, "evaluation_adversarial")
evaluation_pre_mortem  = get_redesign_memory(session_id, "evaluation_pre_mortem")
evaluation_science     = get_redesign_memory(session_id, "evaluation_science")

// Stage completion check for Stage 5
stage_check_5 = validate_stage_completion(task_id, "evaluation")
IF NOT stage_check_5.passed:
  log_audit(session_id, "stage_validation_failed", {
    stage: "evaluation", missing_keys: stage_check_5.missing_keys
  })
  queue_hitl("stage_validation_failure", {
    task_id, stage: "evaluation", check_result: stage_check_5,
    question: "Stage 'evaluation' validation failed. Missing: "
              + stage_check_5.missing_keys + ". Retry or abort?"
  })
  WAIT FOR operator decision (RETRY | ABORT)
  IF operator_decision == "ABORT": STOP

log_audit(session_id, "evaluation_complete", {
  task_id: task_id,
  evaluations: 3,
  reports_produced: 3,
  timestamp: now()
})
```

---

## STAGE 6: FULL ASSESSMENT VERDICT (3-AGENT DEBATE)

The assessment uses a structured adversarial debate: assessment_advocate and assessment_skeptic run in parallel with opposing mandates, then assessment_arbiter reads both positions and issues the definitive verdict. All evaluation is on TECHNICAL dimensions only.

### Step 4: Dispatch Assessment Advocate + Skeptic (Parallel)

```
DISPATCH simultaneously (use Agent tool, 2 calls in one message):

Agent("assessment_advocate", {
  description: "Argue for the invention's merit — strongest novelty, feasibility, and TECHNOLOGICAL impact case",
  prompt: "TASK_ID: {task_id}

RETRIEVE FROM HASIS before beginning (use get_redesign_memory for each key):
  - session_id / "cross_lane_synthesis"
  - session_id / "architecture"
  - session_id / "research_synthesis"
  - session_id / "assumption_validation"
  - session_id / "feasibility_verdict"
  - session_id / "pre_mortem_report"
  - session_id / "evaluation_adversarial"
  - session_id / "evaluation_science"
  - session_id / "mid_design_review"
Keep your working context under 8,000 tokens; summarize retrieved content if needed.

BLOCKING CONDITIONS (inline — critical short list):
{blocking_conditions}

MONITORING FLAGS (inline — critical short list):
{monitoring_flags}

Produce the strongest honest case FOR this invention proceeding to specification.
Argue TECHNOLOGICAL merit — novelty, feasibility, and what becomes possible.
Do NOT argue commercial viability, market sizing, or revenue potential.
Per your agent instructions, address every adversarial kill shot with a rebuttal,
address every blocking condition with an adequacy claim, and include honest concessions.

Store output in Hasis:
  record_memory(session_id, 'assessment_advocate_position', [your output], scope='task', scope_id='{task_id}', agent_type='assessment_advocate')

Return: stored confirmation + ADVOCACY_VERDICT + count of STRONG rebuttals."
})

Agent("assessment_skeptic", {
  description: "Argue against the invention — prior art, technical infeasibility, engineering cost challenges",
  prompt: "TASK_ID: {task_id}

RETRIEVE FROM HASIS before beginning (use get_redesign_memory for each key):
  - session_id / "cross_lane_synthesis"
  - session_id / "architecture"
  - session_id / "research_synthesis"
  - session_id / "assumption_validation"
  - session_id / "feasibility_verdict"
  - session_id / "pre_mortem_report"
  - session_id / "evaluation_adversarial"
  - session_id / "evaluation_science"
  - session_id / "mid_design_review"
Keep your working context under 8,000 tokens; summarize retrieved content if needed.

BLOCKING CONDITIONS (inline — critical short list):
{blocking_conditions}

MONITORING FLAGS (inline — critical short list):
{monitoring_flags}

Produce the strongest honest TECHNICAL case AGAINST this invention proceeding to specification.
Argue prior art, technical infeasibility, and engineering cost challenges.
Do NOT argue commercial non-viability, market timing, or business case failure.
Per your agent instructions, assess every adversarial kill shot's current status,
critique every blocking condition's resolution, and include honest concessions.

Store output in Hasis:
  record_memory(session_id, 'assessment_skeptic_position', [your output], scope='task', scope_id='{task_id}', agent_type='assessment_skeptic')

Return: stored confirmation + SKEPTIC_VERDICT + count of STILL_LETHAL kill shots."
})
```

### Step 4b: Collect Advocate and Skeptic Positions

```
WAIT FOR both agents. TIMEOUT: 45 minutes each.

IF either agent returned internal_error OR timed_out:
  log_audit(session_id, "agent_retry", { stage: "6_assessment_debate", agent: agent.name, attempt: 1 })
  REDISPATCH that agent with identical prompt  // one retry only
  WAIT FOR agent. TIMEOUT: 45 minutes.
  IF agent still fails:
    log_audit(session_id, "agent_failure", { stage: "6_assessment_debate", agent: agent.name, attempts: 2, error: error_message })
    queue_hitl("agent_failure_assessment_debate", { task_id, agent: agent.name, error: error_message,
      question: "Assessment debate agent [agent_name] failed after retry. Retry or abort?" })
    WAIT FOR operator decision

assessment_advocate_position = get_redesign_memory(session_id, "assessment_advocate_position")
assessment_skeptic_position  = get_redesign_memory(session_id, "assessment_skeptic_position")

log_audit(session_id, "stage_6_debate_complete", {
  task_id: task_id,
  advocate_verdict: extract(assessment_advocate_position, "ADVOCACY_VERDICT"),
  skeptic_verdict: extract(assessment_skeptic_position, "SKEPTIC_VERDICT"),
  timestamp: now()
})
```

### Step 5: Dispatch Assessment Arbiter

```
Agent("assessment_arbiter", {
  description: "Issue definitive ASSESSMENT_COUNCIL_VERDICT after reading advocate and skeptic debate — TECHNICAL evaluation only",
  prompt: "TASK_ID: {task_id}

RETRIEVE FROM HASIS before beginning (use get_redesign_memory for each key):
  - session_id / "cross_lane_synthesis"
  - session_id / "architecture"
  - session_id / "research_synthesis"
  - session_id / "assumption_validation"
  - session_id / "feasibility_verdict"
  - session_id / "pre_mortem_report"
  - session_id / "evaluation_adversarial"
  - session_id / "evaluation_science"
  - session_id / "mid_design_review"
  - session_id / "assessment_advocate_position"
  - session_id / "assessment_skeptic_position"
Keep your working context under 8,000 tokens; summarize retrieved content if needed.

BLOCKING CONDITIONS (inline — critical short list):
{blocking_conditions}

MONITORING FLAGS (inline — critical short list):
{monitoring_flags}

Issue the definitive ASSESSMENT_COUNCIL_VERDICT after weighing both debate positions.
Evaluate on TECHNICAL dimensions only — do NOT evaluate commercial viability or business case.
Per your agent instructions:
- Characterize the debate (advocate/skeptic strength, key disagreement)
- Rule on every adversarial kill shot: RESOLVED | PARTIALLY_RESOLVED | NOT_RESOLVED
- Rule on every blocking condition disposition
- Issue DECISION with alignment vs. both positions
- Score novelty/feasibility/impact/spec_completeness/risk independently
- Issue operational conditions (including any patent licensing dependencies as business action items), monitoring flags, open questions, rationale

If any P0 blocking condition has ARCHITECTURE_RESOLUTION = NO: verdict CANNOT be ADVANCE.

Store output in Hasis:
  record_memory(session_id, 'assessment_verdict', [your output], scope='task', scope_id='{task_id}', agent_type='assessment_council')

Return: stored confirmation + DECISION + scores summary + count of NOT_RESOLVED kill shots."
})
```

### Step 5b: Collect Arbiter Verdict

```
WAIT FOR assessment_arbiter. TIMEOUT: 30 minutes.

IF assessment_arbiter returned internal_error OR timed_out:
  log_audit(session_id, "agent_retry", { stage: "6", agent: "assessment_arbiter", attempt: 1 })
  REDISPATCH assessment_arbiter with identical prompt  // one retry only
  WAIT FOR assessment_arbiter. TIMEOUT: 30 minutes.
  IF assessment_arbiter still fails:
    log_audit(session_id, "agent_failure", { stage: "6", agent: "assessment_arbiter", attempts: 2, error: error_message })
    queue_hitl("agent_output_missing", {
      task_id, agent: "assessment_arbiter", key: "assessment_verdict",
      question: "assessment_arbiter failed after retry. Retry or abort?"
    })
    WAIT FOR operator decision (RETRY | ABORT)
    IF operator_decision == "ABORT": STOP

assessment_verdict = get_redesign_memory(session_id, "assessment_verdict")

IF assessment_verdict is null OR empty:
  log_audit(session_id, "output_missing", { agent: "assessment_arbiter", key: "assessment_verdict" })
  queue_hitl("agent_output_missing", {
    task_id, agent: "assessment_arbiter", key: "assessment_verdict",
    question: "assessment_arbiter did not store verdict. Retry or abort?"
  })
  WAIT FOR operator decision (RETRY | ABORT)
  IF operator_decision == "ABORT": STOP

// Stage completion check for assessment
stage_check_6 = validate_stage_completion(task_id, "assessment")
IF NOT stage_check_6.passed:
  log_audit(session_id, "stage_validation_failed", {
    stage: "assessment", missing_keys: stage_check_6.missing_keys
  })
  queue_hitl("stage_validation_failure", {
    task_id, stage: "assessment", check_result: stage_check_6,
    question: "Stage 'assessment' validation failed. Missing: "
              + stage_check_6.missing_keys + ". Retry or abort?"
  })
  WAIT FOR operator decision (RETRY | ABORT)
  IF operator_decision == "ABORT": STOP

log_audit(session_id, "assessment_complete", {
  task_id: task_id, assessment_verdict_stored: true, timestamp: now()
})

log_audit(session_id, "stage_6_verdict_issued", {
  task_id: task_id,
  decision: extract(assessment_verdict, "decision"),
  scores: extract(assessment_verdict, "scores"),
  debate_alignment: {
    advocate: extract(assessment_verdict, "ADVOCATE_ALIGNMENT"),
    skeptic: extract(assessment_verdict, "SKEPTIC_ALIGNMENT")
  },
  timestamp: now()
})
```

### Step 6: Queue HITL Gate 2

```
queue_hitl("assessment_approval", {
  task_id: task_id,
  question: "Assessment complete. Review verdict and scores. Approve to proceed to specification?",
  context: {
    decision: extract(assessment_verdict, "decision"),
    scores: extract(assessment_verdict, "scores"),
    risk_level: extract(assessment_verdict, "risk_level"),
    unresolved_adversarial: count_not_resolved(assessment_verdict, "adversarial_responses"),
    operational_conditions: extract(assessment_verdict, "operational_conditions"),
    monitoring_flags: extract(assessment_verdict, "monitoring_flags"),
    full_verdict: assessment_verdict
  },
  priority: "normal"
})

record_chronicle(session_id, "hitl_gate_2_queued", {
  task_id: task_id,
  decision: extract(assessment_verdict, "decision"),
  scores: extract(assessment_verdict, "scores")
})

REPORT: "HITL Gate 2 queued. Awaiting assessment approval."
WAIT FOR operator response (infinite timeout)
```

### Step 7: Process Gate 2 Decision

```
IF operator_decision == "APPROVE":
  record_hitl_decision(session_id, "assessment_approval", {
    decision: "APPROVE",
    rationale: operator_rationale,
    operator_id: current_user
  })
  update_invention(task_id, { stage: "6_specification", status: "APPROVED_GATE_2" })
  record_chronicle(session_id, "gate_2_approved", {
    task_id: task_id,
    scores: extract(assessment_verdict, "scores"),
    timestamp: now()
  })
  REPORT: "Gate 2 approved. Proceeding to Stage 6: Specification."

  // Dispatch Chronicler — update pipeline state after Stage 5+6 and Gate 2 approval
  Agent("chronicler", {
    description: "Update pipeline state after Stage 5/6 Evaluation+Assessment and Gate 2 approval",
    prompt: "MODE: POST_STAGE
TASK_ID: {task_id}
STAGE_COMPLETED: gate_2_approved

RETRIEVE FROM HASIS before beginning (use get_redesign_memory for each key):
  - session_id / "evaluation_adversarial"
  - session_id / "evaluation_pre_mortem"
  - session_id / "evaluation_science"
  - session_id / "assessment_advocate_position"
  - session_id / "assessment_skeptic_position"
  - session_id / "assessment_verdict"
Keep your working context under 8,000 tokens; summarize retrieved content if needed.

HITL DECISION (inline — small critical items):
  gate: assessment_approval
  decision: APPROVE
  operator_id: {current_user}

ASSESSMENT_DECISION: {extract(assessment_verdict, decision)}
SCORES: {extract(assessment_verdict, scores)}
RISK_LEVEL: {extract(assessment_verdict, scores.risk_level)}
UNRESOLVED_ADVERSARIAL: {count NOT_RESOLVED in adversarial_response}
OPERATIONAL_CONDITIONS: {extract(assessment_verdict, operational_conditions)}
MONITORING_FLAGS: {extract(assessment_verdict, monitoring_flags)}

NEXT STAGE: 6_specification

Update SESSION_BRIEF (assessment approved — all scores, risk level, and conditions visible), INVENTION_DASHBOARD (assessment_verdict = {decision}, scores = {scores}, operational_conditions_count = {count}, monitoring_flags_count = {count}), DECISIONS_LOG (add ADR: ASSESSMENT_VERDICT — {decision} with scores + conditions; add HITL_APPROVAL — Gate 2 approved by {operator_id}), PATTERN_REGISTER (did adversarial report identify an attack pattern seen before? Did the cost analysis reveal a recurring cost challenge type? Did science advisor find a common domain constraint?), TRIBUNAL_LOG (yes — Assessment debate is a deliberative stage: record advocate, skeptic, and arbiter positions). Prepare active_injection for stage 6_specification: what specification patterns produce the clearest Master Modules? What adversarial arguments commonly resurface in specs and should be explicitly addressed?"
  })

  WAIT FOR chronicler. TIMEOUT: 10 minutes.

  IF chronicler returned internal_error OR timed_out:
    log_audit(session_id, "agent_retry", { stage: "7_chronicler", agent: "chronicler", attempt: 1 })
    REDISPATCH chronicler with identical prompt  // one retry only
    WAIT FOR chronicler. TIMEOUT: 10 minutes.
    IF chronicler still fails:
      log_audit(session_id, "agent_failure", { stage: "7_chronicler", agent: "chronicler", attempts: 2, error: error_message })
      queue_hitl("agent_failure_chronicler", { task_id, agent: "chronicler", error: error_message,
        question: "Chronicler (gate_2_approved) failed after retry. Retry or abort?" })
      WAIT FOR operator decision

  chronicle_update = get_redesign_memory(session_id, "chronicle_update_gate_2_approved")
  active_injection = extract(chronicle_update, "active_injection_for_next_stage")

  INVOKE atra-specification with: {
    task_id,
    problem_statement,
    cross_lane_synthesis,
    research_synthesis,
    feasibility_verdict,
    blocking_conditions,
    architecture,
    assessment_verdict,
    active_injection
  }

IF operator_decision == "REJECT":
  record_hitl_decision(session_id, "assessment_approval", {
    decision: "REJECT",
    rationale: operator_rationale,
    operator_id: current_user
  })
  log_audit(session_id, "pipeline_rejected_gate_2", { task_id, reason: operator_rationale })
  update_invention(task_id, { status: "REJECTED_GATE_2" })
  REPORT: "Pipeline stopped at Gate 2. Assessment rejected."
  STOP
```

---

## OUTPUT RULES

- All 3 evaluation reports must be stored before the assessment debate begins
- Advocate and skeptic must both complete before assessment_arbiter is dispatched
- Arbiter must address every adversarial kill shot and every blocking condition individually
- If any P0 blocking condition has ARCHITECTURE_RESOLUTION = NO, ADVANCE verdict is not permitted
- HITL Gate 2 requires full verdict context in decision packet (including debate alignment)
- Patent licensing dependencies (Tier 3) are documented as operational conditions, not blocking conditions

## GUARDRAILS

- DO NOT skip adversarial kill shot responses — arbiter must rule on each one
- DO NOT advance with unresolved P0 blocking conditions
- DO NOT skip HITL Gate 2 — no auto-approval
- DO NOT merge advocate and skeptic into a single agent — the debate structure is mandatory
- DO NOT produce commercial viability analysis, market sizing, revenue projections, or business case at any stage
- Parallel evaluation agents do NOT share context between themselves during execution
- Advocate and skeptic run in parallel — they do NOT see each other's positions

## HASIS TOOLS USED

- `get_redesign_memory` — load all context
- `log_audit` — stage events, per-agent completions, debate completion
- `record_chronicle` — gate queued, gate approved
- `update_invention` — advance stage
- `queue_hitl` — Gate 2 decision
- `record_hitl_decision` — persist operator decision

## AGENTS DISPATCHED

**Stage 5 — Independent Evaluators (parallel):**
1. `adversarial_analyst` — kill shots and architectural weaknesses (TECHNICAL only)
2. `pre_mortem_analyst` — MODE: ARCHITECTURE_FULL
3. `science_advisor` — MODE: ARCHITECTURE_FEASIBILITY

**Stage 6 — Assessment Debate (advocate + skeptic parallel, arbiter sequential):**
5. `assessment_advocate` — argues FOR the invention's TECHNOLOGICAL merit (parallel with skeptic)
6. `assessment_skeptic` — argues AGAINST the invention on TECHNICAL grounds (parallel with advocate)
7. `assessment_arbiter` — reads both positions, issues ASSESSMENT_COUNCIL_VERDICT (sequential, final)

---

**Skill Version:** 3.0
**Stage:** 5 — Evaluation + 6 — Assessment Debate + HITL Gate 2
**Last Updated:** 2026-03-22

