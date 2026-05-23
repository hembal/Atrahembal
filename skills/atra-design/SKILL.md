---
name: atra-design
description: Stage 4 — Architecture Designer produces system architecture, Pre-Mortem Analyst identifies failure scenarios, Simplification Agent runs first pass. Then Mid-Design Review Gate where assessment_arbiter reviews architecture before specification begins.
trigger: >-
  Activate after atra-feasibility completes with feasibility_verdict ADVANCE or CONDITIONAL_ADVANCE
  and operator has approved conditions.
model: claude-opus-4-6
requires:
  - Hasis MCP server (v1.0+) on project port (Atrahasis=9100, AtraZero=9101)
  - task_id, cross_lane_synthesis, research_synthesis, feasibility_verdict, blocking_conditions in Hasis
---

## Ecosystem Awareness

**Reactive:** If any agent in this stage raises a blocking condition or unsolved problem, the orchestrator surveys the Atrahasis repo for existing solutions before proceeding.

**Post-invention comparison:** After synthesis (Stage 1.5) and after design (Stage 4), the orchestrator compares the new invention against existing Atrahasis tech. Result: keep new, keep existing, or combine.

---

# AtraClaude Stage 4: Architecture Design + Mid-Design Review

**PURPOSE:** Produce validated system architecture before committing to full specification. Includes pre-mortem, first-pass simplification, and mid-design review gate to prevent wasted specification effort on flawed architecture.

---

## WORKFLOW

### Step 0: Check Blocking Conditions

```
// Check Hasis blocking_conditions table for unresolved P0s (carried from feasibility)
blocking = get_blocking_conditions(task_id, status="OPEN")
flags    = get_monitoring_flags(task_id, status="OPEN")

IF blocking.has_blocking_p0:
  STOP — "P0 blocking condition unresolved from "
         + blocking.p0_blocking[0].source_stage + ": "
         + blocking.p0_blocking[0].condition_text
         + ". Resolve before design."

IF flags.open_count > 0:
  log_audit(session_id, "open_monitoring_flags", {
    task_id, count: flags.open_count,
    flag_texts: flags.flags.map(f => f.flag_text)
  })
```

### Step 1: Load Context and Blocking Conditions

```
cross_lane_synthesis  = get_redesign_memory(session_id, "cross_lane_synthesis")
research_synthesis    = get_redesign_memory(session_id, "research_synthesis")
assumption_validation = get_redesign_memory(session_id, "assumption_validation")
feasibility_verdict   = get_redesign_memory(session_id, "feasibility_verdict")

// Critical: extract and carry forward blocking conditions
blocking_conditions = extract(feasibility_verdict, "hard_gates")
monitoring_flags    = extract(feasibility_verdict, "monitoring_flags")

log_audit(session_id, "stage_4_start", {
  task_id: task_id,
  blocking_conditions_loaded: count(blocking_conditions),
  monitoring_flags_loaded: count(monitoring_flags),
  timestamp: now()
})
update_invention(task_id, { stage: "4_design" })
```

### Step 2: Dispatch Architecture Designer

```
Agent("architecture_designer", {
  description: "Design system architecture for invention concept",
  prompt: "TASK_ID: {task_id}

// Context is stored in Hasis — retrieve each key before proceeding.
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

RETRIEVE FROM HASIS (session_id: {session_id}):
  - 'problem_statement'      → problem context
  - 'cross_lane_synthesis'   → synthesis concept
  - 'research_synthesis'     → research findings
  - 'assumption_validation'  → validated assumptions
  - 'feasibility_verdict'    → feasibility results

BLOCKING CONDITIONS (MUST be addressed in architecture):
{blocking_conditions}

MONITORING FLAGS (track in architecture):
{monitoring_flags}

Your task: Design the complete system architecture for this invention.

MANDATORY: For each blocking condition listed above, your architecture must explicitly
state how it is addressed. Do not ignore them.

Produce:
1. SYSTEM OVERVIEW: what the system does, its primary purpose, scope
2. DOES / DOES-NOT SCOPE: explicit boundary of what this invention handles vs defers
3. COMPONENTS: for each component — name, purpose, responsibilities, interface
4. INTERACTIONS: how components communicate, data flows, event flows
5. INTEGRATION POINTS: where this system connects to external systems
6. QUALITY ATTRIBUTES: performance targets, reliability guarantees, security model
7. BLOCKING CONDITION RESPONSES: explicit per-condition architecture decision
8. KNOWN OPEN QUESTIONS: architectural decisions not yet resolved

Use: clear component names, explicit interfaces, avoid vague 'module' or 'service' labels.

Store output in Hasis:
  record_memory(session_id, 'architecture', [your output], scope='task', scope_id='{task_id}', agent_type='architecture_designer')

Return: stored confirmation + component count + blocking condition coverage."
})
```

### Step 3: Collect Architecture

```
WAIT FOR architecture_designer. TIMEOUT: 40 minutes.

IF architecture_designer fails:
  log_audit(session_id, "agent_failure", { stage: "4", agent: "architecture_designer", error: error_message })
  queue_hitl("agent_failure_design", { task_id, error: error_message,
    question: "Architecture designer failed. Retry or abort?" })
  WAIT FOR operator decision

architecture = get_redesign_memory(session_id, "architecture")

log_audit(session_id, "stage_4_architecture_complete", {
  task_id: task_id,
  architecture_stored: true
})
```

### Step 4: Dispatch Pre-Mortem Analyst and Simplification Agent (Parallel)

```
DISPATCH simultaneously:

Agent("pre_mortem_analyst", {
  description: "Prospective failure analysis on architecture",
  prompt: "TASK_ID: {task_id}

MODE: FULL

// Context is stored in Hasis — retrieve each key before proceeding.
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

RETRIEVE FROM HASIS (session_id: {session_id}):
  - 'cross_lane_synthesis'  → synthesis concept (summary sufficient)
  - 'architecture'          → system architecture (full — primary input)
  - 'research_synthesis'    → research findings (summary sufficient)
  - 'feasibility_verdict'   → feasibility results (blocking conditions section priority)

Your task: Imagine it is 2 years from now and this invention has failed catastrophically.
What went wrong?

Produce:
1. FAILURE SCENARIOS: top 5, each with:
   - Rank (1=most likely catastrophic)
   - Title
   - Type: TECHNICAL | COMMERCIAL | OPERATIONAL | GOVERNANCE | EXTERNAL
   - Likelihood: HIGH | MEDIUM | LOW
   - Severity: CATASTROPHIC | MAJOR | MODERATE
   - Composite score (likelihood × severity)
   - Narrative (2-3 sentences — how it unfolds)
   - Root cause
   - Detection: could this be detected early? YES | NO
   - Mitigations: 2-3 specific countermeasures

2. CROSS-CUTTING FINDINGS: failure patterns common across multiple scenarios

Store output in Hasis:
  record_memory(session_id, 'pre_mortem_report', [your output], scope='task', scope_id='{task_id}', agent_type='pre_mortem_analyst')

Return: stored confirmation + top 2 failure scenarios."
})

Agent("simplification_agent", {
  description: "First-pass complexity reduction review on architecture",
  prompt: "TASK_ID: {task_id}

MODE: ARCHITECTURE_REVIEW (first pass)

// Context is stored in Hasis — retrieve each key before proceeding.
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

RETRIEVE FROM HASIS (session_id: {session_id}):
  - 'architecture'          → system architecture (full — primary input)
  - 'cross_lane_synthesis'  → synthesis concept (summary sufficient)

Your task: Identify unnecessary complexity in the proposed architecture.

For each candidate simplification:
- COMPONENT or MECHANISM to simplify or remove
- WHAT TO REMOVE: specific element
- CAPABILITY LOST: what the system loses if removed
- ESSENTIAL: YES | NO (is this capability truly required for the invention's core function?)
- RECOMMENDATION: SIMPLIFY | KEEP | DEFER
- IMPACT ESTIMATE: what simplifying would save (lines, components, interfaces)

Also produce:
- NET PARAMETER REDUCTION: how much simpler could this architecture be?
- MINIMUM VIABLE INVENTION: what is the smallest version that delivers the core innovation?

Store output in Hasis:
  record_memory(session_id, 'simplification_review_1', [your output], scope='task', scope_id='{task_id}', agent_type='simplification_agent')

Return: stored confirmation + candidate count + minimum viable assessment."
})
```

### Step 5: Collect Pre-Mortem and Simplification

```
WAIT FOR both agents. TIMEOUT: 30 minutes each.

// Retry logic: on internal error, retry once before HITL escalation.
FOR EACH agent IN [pre_mortem_analyst, simplification_agent]:
  IF agent returned internal_error OR agent timed_out:
    log_audit(session_id, "agent_retry", { stage: "4", agent: agent.name, attempt: 1 })
    REDISPATCH agent with identical prompt  // one retry only
    WAIT FOR agent. TIMEOUT: 30 minutes.
    IF agent still fails:
      log_audit(session_id, "agent_failure", { stage: "4", agent: agent.name, attempts: 2, error: error_message })
      queue_hitl("agent_failure_design_parallel", {
        task_id, agent: agent.name, error: error_message,
        question: agent.name + " failed after 1 retry. Proceed without its output, retry again, or abort?"
      })
      WAIT FOR operator decision

pre_mortem_report     = get_redesign_memory(session_id, "pre_mortem_report")
simplification_1      = get_redesign_memory(session_id, "simplification_review_1")
```

### Step 6: Mid-Design Review Gate

```
// Dispatch assessment_arbiter in MID_DESIGN_REVIEW mode
// This is a lightweight focused review — not a full assessment council debate.
// The arbiter checks specifically whether the architecture resolves feasibility blocking
// conditions and addresses pre-mortem scenarios before specification work begins.

Agent("assessment_arbiter", {
  description: "Mid-design review — verify architecture resolves feasibility blocking conditions before specification",
  prompt: "TASK_ID: {task_id}

MODE: MID_DESIGN_REVIEW

You are acting as the Mid-Design Review Arbiter. This is NOT the full assessment council.
Your job is narrowly scoped: determine whether the architecture is ready for specification
work to begin, or whether specific fixes are required first.

Do NOT produce a full ASSESSMENT_COUNCIL_VERDICT here.
Produce the MID_DESIGN_REVIEW output defined below.

// Context is stored in Hasis — retrieve each key before proceeding.
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

RETRIEVE FROM HASIS (session_id: {session_id}):
  - 'architecture'           → system architecture (full — primary input)
  - 'feasibility_verdict'    → feasibility results (blocking conditions section priority)
  - 'pre_mortem_report'      → pre-mortem failure scenarios (full)
  - 'simplification_review_1' → first-pass simplification review (full)

BLOCKING CONDITIONS (from Stage 3 feasibility — these MUST be resolved by the architecture):
{blocking_conditions}

---

Produce the MID_DESIGN_REVIEW:

1. BLOCKING_CONDITION_STATUS: for EACH blocking condition from feasibility (no omissions):
   - CONDITION_ID: [BC-xxx or HG-xxx from feasibility verdict]
   - CONDITION_TEXT: [quote the condition]
   - ARCHITECTURE_RESPONSE: what specific architecture element addresses this condition
     (quote the relevant architecture section if present; note if absent)
   - RESOLUTION: YES | PARTIALLY | NO
   - If PARTIALLY or NO: WHAT_IS_MISSING — specific gap in the architecture's response
   - If NO on a P0/critical condition: this alone triggers FIX_REQUIRED

2. PRE_MORTEM_COVERAGE: for the top 3 failure scenarios from the pre-mortem report:
   - SCENARIO_TITLE: [quote]
   - ARCHITECTURE_MITIGATION: does the architecture include countermeasures for this scenario?
   - COVERAGE: YES | PARTIALLY | NO
   - If NO on a HIGH-likelihood + CATASTROPHIC/MAJOR scenario: flag as design gap

3. SIMPLIFICATION_CRITICAL_ITEMS: from the first-pass simplification review, are there
   any SIMPLIFY recommendations that are architectural (not just cosmetic) and should be
   applied before specification begins?
   - For each critical item: ITEM + APPLY_NOW_OR_DEFER: NOW | DEFER_TO_SPEC

4. STRUCTURAL_CONCERNS: architectural issues not covered by the above checks:
   - Coupling problems (components too tightly bound)
   - Missing interfaces (required interactions not specified)
   - Scalability gaps (architecture won't scale as designed)
   - Security model gaps
   - Dependency issues (external dependencies not accounted for)
   For each concern: CONCERN + SEVERITY (BLOCKING | IMPORTANT | MINOR)

5. NEW_DESIGN_FLAGS: conditions introduced by THIS architecture that were NOT in the
   feasibility verdict — new risks or constraints that emerged from the design choices.
   For each new flag: FLAG_TEXT + RECOMMENDED_ACTION (carry_forward | fix_now | monitor)

6. VERDICT: PROCEED_TO_SPEC | FIX_REQUIRED

   PROCEED_TO_SPEC: all P0 blocking conditions are YES or PARTIALLY with minor gaps;
     no HIGH+CATASTROPHIC pre-mortem scenarios are unaddressed; no BLOCKING structural concerns.

   FIX_REQUIRED: any P0 blocking condition is NO; or HIGH+CATASTROPHIC scenario has NO coverage;
     or BLOCKING structural concern found.

   If FIX_REQUIRED: FIX_LIST — ordered list of specific required changes:
     - FIX_ID: FIX-001, FIX-002...
     - WHAT: specific architectural change required
     - WHY: which blocking condition, scenario, or structural concern triggers this fix
     - PRIORITY: P0 (must fix before spec) | P1 (should fix before spec)

Store output in Hasis:
  record_memory(session_id, 'mid_design_review', [your output], scope='task', scope_id='{task_id}', agent_type='assessment_arbiter')

Return: stored confirmation + VERDICT + count of unresolved blocking conditions (PARTIALLY + NO) + count of FIX_REQUIRED items if applicable."
})
```

### Step 7: Process Mid-Design Review

```
WAIT FOR assessment_arbiter. TIMEOUT: 20 minutes.

mid_design_review = get_redesign_memory(session_id, "mid_design_review")
review_verdict    = extract(mid_design_review, "verdict")

log_audit(session_id, "stage_4_mid_design_review_complete", {
  task_id: task_id,
  verdict: review_verdict,
  unresolved_blocking: count(extract(mid_design_review, "blocking_conditions_not_resolved")),
  new_design_flags: count(extract(mid_design_review, "new_design_flags")),
  timestamp: now()
})

IF review_verdict == "FIX_REQUIRED":
  fix_list      = extract(mid_design_review, "fix_list")
  p0_fixes      = filter(fix_list, priority == "P0")
  p0_fix_count  = count(p0_fixes)

  log_audit(session_id, "stage_4_fix_required", {
    task_id: task_id,
    total_fixes: count(fix_list),
    p0_fixes: p0_fix_count,
    fixes: fix_list
  })

  // Parent invention preservation check — runs BEFORE re-dispatching architecture_designer
  // For each fix in fix_list, check whether it recommends replacing a parent invention or
  // non-negotiable component with a commodity alternative.
  FOR EACH fix IN fix_list:
    IF fix.WHAT recommends replacing a parent invention / non-negotiable component with a commodity:
      REFRAME the fix:
        fix.WHAT = "Fix the integration architecture to accommodate [parent invention], do not replace it."
        fix.REFRAMED = true
        log_audit(session_id, "fix_reframed_parent_preservation", {
          fix_id: fix.FIX_ID,
          original: fix.WHAT,
          reframed: fix.WHAT
        })
  // The assessment_arbiter does not have authority to remove parent inventions.
  // Only the operator at a HITL gate can decide to replace a core invention with a commodity alternative.

  // Re-dispatch architecture_designer with full revision context
  Agent("architecture_designer", {
    description: "Revise architecture to address all FIX_REQUIRED items from mid-design review",
    prompt: "TASK_ID: {task_id}

// Context is stored in Hasis — retrieve each key before proceeding.
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

RETRIEVE FROM HASIS (session_id: {session_id}):
  - 'problem_statement'      → problem context
  - 'cross_lane_synthesis'   → synthesis concept (summary sufficient)
  - 'research_synthesis'     → research findings (summary sufficient)
  - 'assumption_validation'  → validated assumptions (summary sufficient)
  - 'feasibility_verdict'    → feasibility results
  - 'architecture'           → your prior architecture output (full)

// Context is stored in Hasis — retrieve each key before proceeding.
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

RETRIEVE FROM HASIS (session_id: {session_id}):
  - 'mid_design_review'  → mid-design review findings and fix list (full)
  - 'fix_list'           → ordered list of FIX_REQUIRED items extracted from mid-design review

BLOCKING CONDITIONS (MUST be addressed in architecture):
{blocking_conditions}

MONITORING FLAGS:
{monitoring_flags}

Your task: Revise the architecture to address ALL FIX_REQUIRED items.

MANDATORY:
- For each FIX_ID in the fix list: explicitly state what you changed and how it addresses the fix
- Do NOT silently ignore a fix item — if you believe a fix is wrong, explain why in KNOWN OPEN QUESTIONS
- All original blocking condition responses must remain present (revised if needed)
- If a P0 fix requires removing a component: explain what capability is lost and how it is replaced

Produce the same 8-section architecture format as your original output, plus:
9. REVISION SUMMARY: for each FIX_ID — CHANGE_MADE (or DISAGREED_BECAUSE if you believe the fix is wrong)

Store revised output in Hasis:
  record_memory(session_id, 'architecture_revised', [your output], scope='task', scope_id='{task_id}', agent_type='architecture_designer')

Return: stored confirmation + fixes_addressed count + any disagreements noted."
  })

  WAIT FOR architecture_designer revision. TIMEOUT: 40 minutes.

  IF architecture_designer revision fails:
    queue_hitl("architecture_revision_failed", {
      task_id,
      fix_list: fix_list,
      error: error_message,
      question: "Architecture revision failed after mid-design review. Manual intervention required. Retry, skip revision, or abort?"
    })
    WAIT FOR operator decision

  architecture = get_redesign_memory(session_id, "architecture_revised")

  log_audit(session_id, "stage_4_architecture_revised", {
    task_id: task_id,
    revision_triggered_by: "mid_design_review",
    fixes_addressed: count(fix_list),
    timestamp: now()
  })

  // Note: no second mid-design review — revision is one pass only
  // If the revision is still inadequate, the full evaluation stage will catch it
```

### Step 8: Log Completion and Advance

```
// Stage completion check before advancing
stage_check = validate_stage_completion(task_id, "design")
IF NOT stage_check.passed:
  log_audit(session_id, "stage_validation_failed", {
    stage: "design", missing_keys: stage_check.missing_keys,
    unresolved_p0: stage_check.unresolved_p0
  })
  queue_hitl("stage_validation_failure", {
    task_id, stage: "design", check_result: stage_check,
    question: "Stage 'design' validation failed. Missing: "
              + stage_check.missing_keys + ". Retry or abort?"
  })
  WAIT FOR operator decision (RETRY | ABORT)
  IF operator_decision == "ABORT": STOP

log_audit(session_id, "design_complete", {
  task_id: task_id,
  architecture_produced: true,
  mid_design_review_verdict: review_verdict,
  revision_required: (review_verdict == "FIX_REQUIRED"),
  timestamp: now()
})

record_chronicle(session_id, "stage_4_complete", {
  task_id: task_id,
  architecture_components: extract(architecture, "component_count"),
  mid_design_verdict: review_verdict
})

update_invention(task_id, { stage: "5_evaluation" })

REPORT:
  "Stage 4 Design complete."
  "Mid-design review: {review_verdict}"
  IF review_verdict == "FIX_REQUIRED": "Architecture revised per review."
  "Proceeding to Stage 5: Evaluation."

// Dispatch Chronicler — update pipeline state after Stage 4 Design
Agent("chronicler", {
  description: "Update pipeline state after Stage 4 Architecture Design completion",
  prompt: "MODE: POST_STAGE
TASK_ID: {task_id}
STAGE_COMPLETED: 4_design
MID_DESIGN_VERDICT: {review_verdict}
ARCHITECTURE_REVISED: {review_verdict == FIX_REQUIRED}

STAGE OUTPUTS (Hasis keys available):
  architecture (or architecture_revised if FIX_REQUIRED)
  pre_mortem_report
  simplification_review_1
  mid_design_review

BLOCKING_CONDITIONS_FROM_FEASIBILITY: {blocking_conditions}

NEXT STAGE: 5_evaluation

Update SESSION_BRIEF (note mid-design verdict and whether architecture was revised — FIX_REQUIRED cycles are notable events), INVENTION_DASHBOARD (stage = 5_evaluation), DECISIONS_LOG (add ADR if mid-design required revision: ARCHITECTURAL_CHOICE — architecture revised based on mid-design review), PATTERN_REGISTER (architectural patterns — what component shapes, interface structures, or design choices appear? Any repeated failure modes from the pre-mortem?), TRIBUNAL_LOG (null — design is single-agent, no deliberation unless mid-design review produced a significant challenge). Prepare active_injection for stage 5_evaluation: what adversarial patterns are common for this class of architecture? What commercial barriers typically emerge for this type of system?"
})

WAIT FOR chronicler. TIMEOUT: 10 minutes.
chronicle_update = get_redesign_memory(session_id, "chronicle_update_4_design")
active_injection = extract(chronicle_update, "active_injection_for_next_stage")

INVOKE atra-evaluation with: {
  task_id,
  blocking_conditions,   // short list — kept inline
  monitoring_flags       // short list — kept inline
}
// All other context (architecture, pre_mortem_report, feasibility_verdict, etc.)
// is stored in Hasis and retrieved by atra-evaluation agents directly.
```

---

## OUTPUT RULES

- Architecture must be stored before pre-mortem and simplification begin
- Mid-design review runs after all 3 architecture outputs (architecture, pre_mortem, simplification_1) are complete
- If FIX_REQUIRED: architecture must be revised exactly once (architecture_revised key) before advancing
- Blocking conditions from feasibility are mandatory context for both architecture_designer dispatches
- New design flags from mid-design review must be passed forward to atra-evaluation
- The mid-design review uses assessment_arbiter in MID_DESIGN_REVIEW mode — not the full assessment debate

## GUARDRAILS

- DO NOT skip the mid-design review gate — it is not optional
- DO NOT run architecture revision more than once — if revision still has issues, atra-evaluation will surface them
- DO NOT advance if mid_design_review shows any P0 blocking condition with RESOLUTION = NO
- DO NOT skip the FIX_REQUIRED path — if the arbiter issues FIX_REQUIRED, revision is mandatory
- Architecture designer MUST address every blocking condition explicitly (both initial and revision)
- assessment_arbiter here produces MID_DESIGN_REVIEW output — not a full ASSESSMENT_COUNCIL_VERDICT

## HASIS TOOLS USED

- `get_redesign_memory` — load context
- `record_memory` — store mid-design review via arbiter
- `log_audit` — stage events, review completion, revision events
- `record_chronicle` — stage 4 completion
- `update_invention` — advance stage
- `queue_hitl` — agent failure escalation, revision failure escalation

## AGENTS DISPATCHED

1. `architecture_designer` — initial system architecture (sequential)
2. `pre_mortem_analyst` — MODE: FULL (parallel with simplification)
3. `simplification_agent` — MODE: ARCHITECTURE_REVIEW first pass (parallel with pre-mortem)
4. `assessment_arbiter` — MODE: MID_DESIGN_REVIEW (sequential, after 2+3 complete)
5. `architecture_designer` — revision if FIX_REQUIRED (conditional, sequential, one pass only)

---

## SUB-INVENTION DECOMPOSITION (from GEMINI.md Override #24)

After the architecture_designer completes, if it recommends DECOMPOSITION (3+ independent sub-problems), the orchestrator evaluates the decomposition criteria:
(a) Are the sub-problems genuinely independent (no shared experimental gates)?
(b) Would solving them in one pipeline exceed 100K tokens of accumulated context?
(c) Do the sub-problems have different risk profiles requiring separate GO/KILL decisions?
If 2 of 3 criteria are YES, the orchestrator spawns parallel ATRAINVENT pipelines via Agent Teams. The integration_architect merges the independent Master Modules after all sub-pipelines complete.

---

**Skill Version:** 2.1
**Stage:** 4 — Architecture Design + Mid-Design Review Gate
**Last Updated:** 2026-03-25

