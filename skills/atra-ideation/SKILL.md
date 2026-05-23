---
name: atra-ideation
description: Stage 1 — Run 4 parallel ideation lanes (alpha, beta, gamma, radical) via Agent Teams. Each lane runs visionary → systems_thinker → critic → convergence_reporter. Produces 4 convergence packets for synthesis.
trigger: >-
  Activate after atra-pre-ideation completes with all 3 pre-ideation outputs stored in Hasis.
model: claude-opus-4-6
team: true
requires:
  - Hasis MCP server (v1.0+) on project port (Atrahasis=9100, AtraZero=9101)
  - Claude Code Agent Teams enabled (CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS)
  - task_id and pre_ideation_outputs from atra-pre-ideation
  - 4 lane manager agents: lane_manager_alpha, lane_manager_beta, lane_manager_gamma, lane_manager_radical
---

## Ecosystem Awareness

**Reactive:** If any agent in this stage raises a blocking condition or unsolved problem, the orchestrator surveys the Atrahasis repo for existing solutions before proceeding.

**Post-invention comparison:** After synthesis (Stage 1.5) and after design (Stage 4), the orchestrator compares the new invention against existing Atrahasis tech. Result: keep new, keep existing, or combine.

---

# AtraClaude Stage 1: Ideation (4 Parallel Lanes)

**PURPOSE:** Generate 4 independent concept explorations via parallel Agent Team lanes. Each lane runs a 4-agent critique loop (visionary → systems_thinker → critic → convergence). Produces 4 convergence packets for synthesis.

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
         + ". Resolve before ideation."

IF flags.open_count > 0:
  log_audit(session_id, "open_monitoring_flags", {
    task_id, count: flags.open_count,
    flag_texts: flags.flags.map(f => f.flag_text)
  })
```

### Step 1: Load Pre-Ideation Outputs

```
analogies  = get_redesign_memory(session_id, "stage_0_5_analogies")
prior_art  = get_redesign_memory(session_id, "stage_0_5_prior_art")
landscape  = get_redesign_memory(session_id, "stage_0_5_landscape")

pre_ideation_outputs = {
  analogies: analogies,
  prior_art: prior_art,
  landscape: landscape
}

log_audit(session_id, "stage_1_start", {
  task_id: task_id,
  pre_ideation_loaded: true,
  timestamp: now()
})
```

**ACTIVE INJECTION:** Include the ACTIVE_INJECTION packet from the chronicler's PRE_STAGE output in every lane agent's dispatch context. Agents MUST read the anti-patterns section BEFORE proposing solutions.

**CONCURRENCY NOTE:** Wait for ALL pre-ideation agents to fully complete before dispatching the 4 ideation lanes. Wait for ALL 4 ideation lanes to fully complete before dispatching auditors. Never have more than 4 subagents active simultaneously.

### Step 2: Create Agent Team — 4 Parallel Lanes

// The 4 lane managers are isolated teams with no shared state. Each lane manager
// retrieves its own context from Hasis rather than receiving large inline blobs,
// so all 4 may remain parallel.

```
TeamCreate("ideation-lanes-" + task_id, {
  members: [
    {
      name: "alpha",
      agent: "lane_manager_alpha",
      prompt: "TASK_ID: {task_id}
LANE: ALPHA

// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
RETRIEVE FROM HASIS:
  problem_statement:    get_redesign_memory(session_id, 'problem_statement')
  stage_0_5_analogies:  get_redesign_memory(session_id, 'stage_0_5_analogies')
  stage_0_5_prior_art:  get_redesign_memory(session_id, 'stage_0_5_prior_art')
  stage_0_5_landscape:  get_redesign_memory(session_id, 'stage_0_5_landscape')

Run the full alpha lane ideation sequence:
1. Dispatch visionary with problem + pre-ideation context. Store output as 'alpha_visionary'.
2. Dispatch systems_thinker with problem + visionary output. Store as 'alpha_systems_thinker'.
3. Dispatch critic with problem + visionary + systems_thinker output. Store as 'alpha_critic'.
4. Run critique-revision: if critic identifies fatal flaws, dispatch visionary again with critique.
   Store revision as 'alpha_revision_r1' (and 'alpha_revision_r2' if second round needed).
   Max 2 revision rounds.
5. Dispatch convergence_reporter with all lane outputs. Store as 'alpha_convergence'.
6. Send completion message: LANE_ALPHA_COMPLETE with convergence summary."
    },
    {
      name: "beta",
      agent: "lane_manager_beta",
      prompt: "TASK_ID: {task_id}
LANE: BETA

// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
RETRIEVE FROM HASIS:
  problem_statement:    get_redesign_memory(session_id, 'problem_statement')
  stage_0_5_analogies:  get_redesign_memory(session_id, 'stage_0_5_analogies')
  stage_0_5_prior_art:  get_redesign_memory(session_id, 'stage_0_5_prior_art')
  stage_0_5_landscape:  get_redesign_memory(session_id, 'stage_0_5_landscape')

Run the full beta lane ideation sequence:
1. Dispatch visionary with problem + pre-ideation context. Store output as 'beta_visionary'.
2. Dispatch systems_thinker with problem + visionary output. Store as 'beta_systems_thinker'.
3. Dispatch critic with problem + visionary + systems_thinker output. Store as 'beta_critic'.
4. Run critique-revision: if critic identifies fatal flaws, dispatch visionary again with critique.
   Store revision as 'beta_revision_r1'. Max 2 revision rounds.
5. Dispatch convergence_reporter with all lane outputs. Store as 'beta_convergence'.
6. Send completion message: LANE_BETA_COMPLETE with convergence summary."
    },
    {
      name: "gamma",
      agent: "lane_manager_gamma",
      prompt: "TASK_ID: {task_id}
LANE: GAMMA

// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
RETRIEVE FROM HASIS:
  problem_statement:    get_redesign_memory(session_id, 'problem_statement')
  stage_0_5_analogies:  get_redesign_memory(session_id, 'stage_0_5_analogies')
  stage_0_5_prior_art:  get_redesign_memory(session_id, 'stage_0_5_prior_art')
  stage_0_5_landscape:  get_redesign_memory(session_id, 'stage_0_5_landscape')

Run the full gamma lane ideation sequence:
1. Dispatch visionary with problem + pre-ideation context. Store output as 'gamma_visionary'.
2. Dispatch systems_thinker with problem + visionary output. Store as 'gamma_systems_thinker'.
3. Dispatch critic with problem + visionary + systems_thinker output. Store as 'gamma_critic'.
4. Run critique-revision: if critic identifies fatal flaws, dispatch visionary again with critique.
   Store revision as 'gamma_revision_r1'. Max 2 revision rounds.
5. Dispatch convergence_reporter with all lane outputs. Store as 'gamma_convergence'.
6. Send completion message: LANE_GAMMA_COMPLETE with convergence summary."
    },
    {
      name: "radical",
      agent: "lane_manager_radical",
      prompt: "TASK_ID: {task_id}
LANE: RADICAL

// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
RETRIEVE FROM HASIS:
  problem_statement:    get_redesign_memory(session_id, 'problem_statement')
  stage_0_5_analogies:  get_redesign_memory(session_id, 'stage_0_5_analogies')
  stage_0_5_prior_art:  get_redesign_memory(session_id, 'stage_0_5_prior_art')
  stage_0_5_landscape:  get_redesign_memory(session_id, 'stage_0_5_landscape')

Run the full radical lane ideation sequence:
1. Dispatch visionary with problem + pre-ideation context. Store output as 'radical_visionary'.
2. Dispatch systems_thinker with problem + visionary output. Store as 'radical_systems_thinker'.
3. Dispatch critic with problem + visionary + systems_thinker output. Store as 'radical_critic'.
4. Run critique-revision: if critic identifies fatal flaws, dispatch visionary again with critique.
   Store revision as 'radical_revision_r1'. Max 2 revision rounds.
5. Dispatch convergence_reporter with all lane outputs. Store as 'radical_convergence'.
6. Send completion message: LANE_RADICAL_COMPLETE with convergence summary."
    }
  ]
})
```

### Step 3: Wait for All 4 Lanes to Complete

```
WAIT FOR all 4 lanes to signal completion.
TIMEOUT: 60 minutes per lane (lanes run in parallel — total wall time = slowest lane).

Expected completion signals:
  - LANE_ALPHA_COMPLETE
  - LANE_BETA_COMPLETE
  - LANE_GAMMA_COMPLETE
  - LANE_RADICAL_COMPLETE

IF any lane fails or times out:
  log_audit(session_id, "lane_failure", { lane: lane_name, error: error_message })
  STOP pipeline
  queue_hitl("lane_failure_ideation", {
    task_id,
    failed_lane: lane_name,
    error: error_message,
    question: "Ideation lane [lane_name] failed. Retry lane, skip and continue with 3 lanes, or abort?"
  })
  WAIT FOR operator decision
```

### Step 4: Collect Convergence Packets

```
convergence_alpha   = get_redesign_memory(session_id, "alpha_convergence")
convergence_beta    = get_redesign_memory(session_id, "beta_convergence")
convergence_gamma   = get_redesign_memory(session_id, "gamma_convergence")
convergence_radical = get_redesign_memory(session_id, "radical_convergence")

IF any convergence key is missing from Hasis:
  STOP — "Lane [lane] completed but convergence not stored in Hasis. Check lane manager logs."
```

### Step 5: Record Execution Mode

```
// Verify real parallel execution vs degraded lead-only
// Check ~/.gemini/tasks/ for Agent Team artifacts
task_dir = "~/.gemini/tasks/ideation-lanes-" + task_id
team_artifacts_exist = CHECK_PATH_EXISTS(task_dir)

IF team_artifacts_exist AND all_4_lanes_have_separate_outputs:
  execution_mode = "PARALLEL_TEAM"
ELSE IF NOT team_artifacts_exist AND lanes_ran_sequentially AND all_4_lanes_have_outputs:
  execution_mode = "SEQUENTIAL_SUBAGENT"
ELSE:
  execution_mode = "DEGRADED_LEAD_ONLY"
  // DEGRADED requires explicit HITL acknowledgement before Gate 1 counts
  log_audit(session_id, "degraded_mode_detected", {
    reason: "No Agent Team artifacts found at " + task_dir
            + " or fewer than 4 lanes have distinct outputs.",
    task_dir_exists: team_artifacts_exist,
    lanes_with_outputs: count_completed_lanes
  })
  queue_hitl("degraded_mode_acknowledgement", {
    task_id,
    execution_mode: "DEGRADED_LEAD_ONLY",
    task_dir_found: team_artifacts_exist,
    lanes_completed: count_completed_lanes,
    question: "Stage 1 ran in DEGRADED mode (no Agent Teams). Outputs may lack genuine multi-agent diversity. "
              + "Acknowledge this before Stage 1 results feed into Gate 1 concept approval. "
              + "Options: ACKNOWLEDGE (continue, note degraded) | ABORT (stop and re-run with Agent Teams enabled)"
  })
  WAIT FOR operator decision (ACKNOWLEDGE | ABORT)
  IF operator_decision == "ABORT": STOP

log_audit(session_id, "stage_1_execution_mode", {
  mode: execution_mode,
  lanes_completed: count_completed_lanes,
  team_artifacts_found: team_artifacts_exist
})
```

### Step 6: Dispatch 4 Auditors in Parallel

```
// All 4 auditors run simultaneously — each verifies a different process dimension.
// Auditors load their required data from Hasis using get_redesign_memory(session_id, key).
// Staggered 2+2 to avoid parallel rate-limit collisions

// --- BATCH 1: dispatch auditor_swarm_compliance and auditor_runtime ---
DISPATCH simultaneously (2 Agent calls):

Agent("auditor_swarm_compliance", {
  description: "Verify swarm topology, round execution, roleplay detection",
  prompt: "TASK_ID: {task_id}
EXECUTION_MODE: {execution_mode}
SESSION_ID: {session_id}

// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
RETRIEVE FROM HASIS:
  All Stage 1 Hasis keys per lane (alpha_ / beta_ / gamma_ / radical_ prefix):
    {lane}_round_0_context
    {lane}_r1_visionary, {lane}_r1_systems_thinker, {lane}_r1_critic
    {lane}_r2_systems_thinker, {lane}_r2_critic
    {lane}_r3_visionary, {lane}_r3_systems_thinker, {lane}_r3_critic
    {lane}_convergence
  Audit log entries: get_audit_timeline(session_id) — filter to stage_1 events.
    Look for per-lane events: {lane}_round_1_complete, {lane}_round_2_complete,
    {lane}_round_3_complete, {lane}_lane_complete
  Convergence packets:
    alpha_convergence:   get_redesign_memory(session_id, 'alpha_convergence')
    beta_convergence:    get_redesign_memory(session_id, 'beta_convergence')
    gamma_convergence:   get_redesign_memory(session_id, 'gamma_convergence')
    radical_convergence: get_redesign_memory(session_id, 'radical_convergence')

Run all 6 compliance checks. Store SWARM_COMPLIANCE_AUDIT JSON in Hasis."
})

Agent("auditor_runtime", {
  description: "Verify execution mode, timing, model assignments",
  prompt: "TASK_ID: {task_id}
EXECUTION_MODE: {execution_mode}
SESSION_ID: {session_id}

// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
RETRIEVE FROM HASIS:
  AUDIT_LOG_WITH_TIMESTAMPS: get_audit_timeline(session_id) — all stage_1 entries with timestamps
  LANE_COMPLETION_TIMES: extract timestamps for LANE_ALPHA_COMPLETE, LANE_BETA_COMPLETE,
    LANE_GAMMA_COMPLETE, LANE_RADICAL_COMPLETE events from audit log
  AGENT_MODEL_CLAIMS: NOT_AVAILABLE (not tracked in this pipeline version)
  ROUND_TIMING: extract timestamps for {lane}_round_*_complete events from audit log if present

Run all 5 runtime checks. Store RUNTIME_AUDIT JSON in Hasis."
})

WAIT FOR auditor_swarm_compliance AND auditor_runtime. TIMEOUT: 15 minutes each.

IF auditor_swarm_compliance returned internal_error OR auditor_swarm_compliance timed_out:
  log_audit(session_id, "agent_retry", { stage: "6", agent: "auditor_swarm_compliance", attempt: 1 })
  REDISPATCH auditor_swarm_compliance with identical prompt  // one retry only
  WAIT FOR auditor_swarm_compliance. TIMEOUT: 15 minutes.
  IF auditor_swarm_compliance still fails:
    log_audit(session_id, "agent_failure", { stage: "6", agent: "auditor_swarm_compliance", attempts: 2, error: error_message })
    queue_hitl("auditor_swarm_compliance_failure", {
      task_id,
      error: error_message,
      question: "auditor_swarm_compliance failed after 2 attempts. Retry manually, skip auditor, or abort?"
    })
    WAIT FOR operator decision

IF auditor_runtime returned internal_error OR auditor_runtime timed_out:
  log_audit(session_id, "agent_retry", { stage: "6", agent: "auditor_runtime", attempt: 1 })
  REDISPATCH auditor_runtime with identical prompt  // one retry only
  WAIT FOR auditor_runtime. TIMEOUT: 15 minutes.
  IF auditor_runtime still fails:
    log_audit(session_id, "agent_failure", { stage: "6", agent: "auditor_runtime", attempts: 2, error: error_message })
    queue_hitl("auditor_runtime_failure", {
      task_id,
      error: error_message,
      question: "auditor_runtime failed after 2 attempts. Retry manually, skip auditor, or abort?"
    })
    WAIT FOR operator decision

// --- BATCH 2: dispatch auditor_authority_coverage and auditor_adversarial_integrity ---
DISPATCH simultaneously (2 Agent calls):

Agent("auditor_authority_coverage", {
  description: "Verify problem statement and pre-ideation consumption",
  prompt: "TASK_ID: {task_id}
SESSION_ID: {session_id}

// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
RETRIEVE FROM HASIS:
  problem_statement:    get_redesign_memory(session_id, 'problem_statement')
  analogies:            get_redesign_memory(session_id, 'stage_0_5_analogies')
  prior_art:            get_redesign_memory(session_id, 'stage_0_5_prior_art')
  landscape:            get_redesign_memory(session_id, 'stage_0_5_landscape')
  active_injection:     get_redesign_memory(session_id, 'active_injection')
  alpha_convergence:    get_redesign_memory(session_id, 'alpha_convergence')
  beta_convergence:     get_redesign_memory(session_id, 'beta_convergence')
  gamma_convergence:    get_redesign_memory(session_id, 'gamma_convergence')
  radical_convergence:  get_redesign_memory(session_id, 'radical_convergence')
  alpha_r1_visionary:   get_redesign_memory(session_id, 'alpha_r1_visionary')
  beta_r1_visionary:    get_redesign_memory(session_id, 'beta_r1_visionary')
  gamma_r1_visionary:   get_redesign_memory(session_id, 'gamma_r1_visionary')
  radical_r1_visionary: get_redesign_memory(session_id, 'radical_r1_visionary')

Run all 6 coverage checks. Store AUTHORITY_COVERAGE_AUDIT JSON in Hasis."
})

Agent("auditor_adversarial_integrity", {
  description: "Verify critique specificity, dissent substantiveness, groupthink detection",
  prompt: "TASK_ID: {task_id}
SESSION_ID: {session_id}

// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
RETRIEVE FROM HASIS — load all debate round outputs using get_redesign_memory(session_id, key):

LANE ALPHA:
  alpha_r1_critic, alpha_r2_systems_thinker, alpha_r2_critic,
  alpha_r3_visionary, alpha_r3_systems_thinker, alpha_r3_critic,
  alpha_convergence

LANE BETA:
  beta_r1_critic, beta_r2_systems_thinker, beta_r2_critic,
  beta_r3_visionary, beta_r3_systems_thinker, beta_r3_critic,
  beta_convergence

LANE GAMMA:
  gamma_r1_critic, gamma_r2_systems_thinker, gamma_r2_critic,
  gamma_r3_visionary, gamma_r3_systems_thinker, gamma_r3_critic,
  gamma_convergence

LANE RADICAL:
  radical_r1_critic, radical_r2_systems_thinker, radical_r2_critic,
  radical_r3_visionary, radical_r3_systems_thinker, radical_r3_critic,
  radical_convergence

Run all 6 integrity checks. Store ADVERSARIAL_INTEGRITY_AUDIT JSON in Hasis."
})

WAIT FOR auditor_authority_coverage AND auditor_adversarial_integrity. TIMEOUT: 15 minutes each.

IF auditor_authority_coverage returned internal_error OR auditor_authority_coverage timed_out:
  log_audit(session_id, "agent_retry", { stage: "6", agent: "auditor_authority_coverage", attempt: 1 })
  REDISPATCH auditor_authority_coverage with identical prompt  // one retry only
  WAIT FOR auditor_authority_coverage. TIMEOUT: 15 minutes.
  IF auditor_authority_coverage still fails:
    log_audit(session_id, "agent_failure", { stage: "6", agent: "auditor_authority_coverage", attempts: 2, error: error_message })
    queue_hitl("auditor_authority_coverage_failure", {
      task_id,
      error: error_message,
      question: "auditor_authority_coverage failed after 2 attempts. Retry manually, skip auditor, or abort?"
    })
    WAIT FOR operator decision

IF auditor_adversarial_integrity returned internal_error OR auditor_adversarial_integrity timed_out:
  log_audit(session_id, "agent_retry", { stage: "6", agent: "auditor_adversarial_integrity", attempt: 1 })
  REDISPATCH auditor_adversarial_integrity with identical prompt  // one retry only
  WAIT FOR auditor_adversarial_integrity. TIMEOUT: 15 minutes.
  IF auditor_adversarial_integrity still fails:
    log_audit(session_id, "agent_failure", { stage: "6", agent: "auditor_adversarial_integrity", attempts: 2, error: error_message })
    queue_hitl("auditor_adversarial_integrity_failure", {
      task_id,
      error: error_message,
      question: "auditor_adversarial_integrity failed after 2 attempts. Retry manually, skip auditor, or abort?"
    })
    WAIT FOR operator decision
```

### Step 7: Collect Audit Results and Handle Flags

```
audit_swarm     = get_redesign_memory(session_id, "audit_swarm_compliance")
audit_runtime   = get_redesign_memory(session_id, "audit_runtime")
audit_coverage  = get_redesign_memory(session_id, "audit_authority_coverage")
audit_integrity = get_redesign_memory(session_id, "audit_adversarial_integrity")

// Handle ABORT_AND_RERUN from adversarial integrity auditor
// If auditor_adversarial_integrity returns ABORT_AND_RERUN, the orchestrator MUST:
// 1. Store all current ideation outputs in Hasis
// 2. Present the abort reason to the operator
// 3. Offer: (a) RERUN with modified diversity instructions, (b) OVERRIDE and continue, (c) PIVOT
// 4. Do NOT proceed to synthesis without operator decision
IF audit_integrity.recommended_action == "ABORT_AND_RERUN":
  log_audit(session_id, "stage_1_integrity_abort_triggered", {
    overall_integrity_score: audit_integrity.overall_integrity_score,
    groupthink_assessment:   audit_integrity.groupthink_assessment,
    flags: audit_integrity.pipeline_integrity_flags
  })
  queue_hitl("adversarial_integrity_abort", {
    task_id,
    overall_integrity_score:  audit_integrity.overall_integrity_score,
    groupthink_assessment:    audit_integrity.groupthink_assessment,
    overall_verdict:          audit_integrity.overall_verdict,
    pipeline_integrity_flags: audit_integrity.pipeline_integrity_flags,
    question: "Adversarial integrity audit recommends ABORT_AND_RERUN. Critique was not genuine — synthesis on this input is unreliable. Options: (1) RERUN: discard Stage 1 outputs and re-run ideation (2) OVERRIDE: proceed to synthesis with integrity flags noted in all downstream stages"
  })
  WAIT FOR operator decision
  IF operator_decision == "RERUN":
    STOP — operator must re-invoke atra-ideation after investigating root cause

// Handle HITL_REQUIRED or ABORT from swarm compliance auditor
IF audit_swarm.recommended_action == "HITL_REQUIRED" OR audit_swarm.recommended_action == "ABORT":
  queue_hitl("swarm_compliance_failure", {
    task_id,
    overall_verdict:     audit_swarm.overall_verdict,
    hard_failures:       audit_swarm.hard_failures,
    roleplay_assessment: audit_swarm.roleplay_assessment,
    warnings:            audit_swarm.warnings,
    question: "Swarm compliance audit: {audit_swarm.overall_verdict}. Hard failures: {count(audit_swarm.hard_failures)}. Roleplay assessment: {audit_swarm.roleplay_assessment}. Proceed anyway or abort?"
  })
  WAIT FOR operator decision

// Collect flags from all 4 audits for downstream visibility
audit_flags = {
  swarm:     audit_swarm.warnings,
  runtime:   audit_runtime.flags,
  coverage:  audit_coverage.warnings,
  integrity: audit_integrity.pipeline_integrity_flags
}

log_audit(session_id, "stage_1_audits_complete", {
  task_id,
  swarm_verdict:     audit_swarm.overall_verdict,
  swarm_action:      audit_swarm.recommended_action,
  runtime_verdict:   audit_runtime.overall_verdict,
  runtime_action:    audit_runtime.recommended_action,
  coverage_verdict:  audit_coverage.overall_verdict,
  coverage_action:   audit_coverage.recommended_action,
  integrity_verdict: audit_integrity.overall_verdict,
  integrity_score:   audit_integrity.overall_integrity_score,
  integrity_action:  audit_integrity.recommended_action,
  groupthink:        audit_integrity.groupthink_assessment,
  total_flags:       count(audit_flags.swarm) + count(audit_flags.runtime) + count(audit_flags.coverage) + count(audit_flags.integrity)
})
```

### Step 8: Log Completion and Advance

```
// Stage completion check before advancing
stage_check = validate_stage_completion(task_id, "ideation")
IF NOT stage_check.passed:
  log_audit(session_id, "stage_validation_failed", {
    stage: "ideation", missing_keys: stage_check.missing_keys,
    missing_audit_events: stage_check.missing_audit_events,
    unresolved_p0: stage_check.unresolved_p0
  })
  queue_hitl("stage_validation_failure", {
    task_id, stage: "ideation", check_result: stage_check,
    question: "Stage 'ideation' validation failed. Missing: "
              + stage_check.missing_keys + ". Retry missing agents, or abort?"
  })
  WAIT FOR operator decision (RETRY | ABORT)
  IF operator_decision == "ABORT": STOP

log_audit(session_id, "ideation_complete", {
  task_id: task_id,
  lanes_completed: 4,
  convergence_packets: 4,
  execution_mode: execution_mode,
  audit_verdicts: {
    swarm:     audit_swarm.overall_verdict,
    runtime:   audit_runtime.overall_verdict,
    coverage:  audit_coverage.overall_verdict,
    integrity: audit_integrity.overall_verdict
  },
  timestamp: now()
})

record_chronicle(session_id, "stage_1_complete", {
  task_id: task_id,
  lanes: ["alpha", "beta", "gamma", "radical"],
  execution_mode: execution_mode
})

update_invention(task_id, { stage: "1.5_synthesis" })

REPORT:
  "Stage 1 Ideation complete."
  "Execution mode: {execution_mode}"
  "4 convergence packets ready for synthesis."
  "Audit results:"
  "  Swarm compliance:      {audit_swarm.overall_verdict} ({audit_swarm.recommended_action})"
  "  Runtime:               {audit_runtime.overall_verdict} ({audit_runtime.recommended_action})"
  "  Authority coverage:    {audit_coverage.overall_verdict} ({audit_coverage.recommended_action})"
  "  Adversarial integrity: {audit_integrity.overall_verdict} (score: {audit_integrity.overall_integrity_score}, {audit_integrity.recommended_action})"
  IF execution_mode != "PARALLEL_TEAM":
    "WARNING: Degraded execution detected. Results valid but suboptimal."
  "Proceeding to Stage 1.5: Cross-Lane Synthesis."

// Dispatch Chronicler — update pipeline state after Stage 1
Agent("chronicler", {
  description: "Update pipeline state after Stage 1 Ideation completion",
  prompt: "MODE: POST_STAGE
TASK_ID: {task_id}
STAGE_COMPLETED: 1_ideation
EXECUTION_MODE: {execution_mode}

// Keep your working context under 8,000 tokens; summarize retrieved content if needed.
RETRIEVE FROM HASIS:
  Stage outputs (4-round debate protocol keys per lane):
    {lane}_round_0_context
    {lane}_r1_visionary, {lane}_r1_systems_thinker, {lane}_r1_critic
    {lane}_r2_systems_thinker, {lane}_r2_critic
    {lane}_r3_visionary, {lane}_r3_systems_thinker, {lane}_r3_critic, {lane}_convergence
    (same set for alpha_, beta_, gamma_, radical_)
  audit_swarm_compliance:      get_redesign_memory(session_id, 'audit_swarm_compliance')
  audit_runtime:               get_redesign_memory(session_id, 'audit_runtime')
  audit_authority_coverage:    get_redesign_memory(session_id, 'audit_authority_coverage')
  audit_adversarial_integrity: get_redesign_memory(session_id, 'audit_adversarial_integrity')
  active_injection:            get_redesign_memory(session_id, 'active_injection')

AUDIT SUMMARY (small, inline):
  swarm_verdict:     {audit_swarm.overall_verdict} — {audit_swarm.recommended_action}
  runtime_verdict:   {audit_runtime.overall_verdict} — {audit_runtime.recommended_action}
  coverage_verdict:  {audit_coverage.overall_verdict} — {audit_coverage.recommended_action}
  integrity_verdict: {audit_integrity.overall_verdict} — score: {audit_integrity.overall_integrity_score} — {audit_integrity.recommended_action}
  groupthink:        {audit_integrity.groupthink_assessment}

NEXT STAGE: 1.5_synthesis

Update SESSION_BRIEF (note execution mode — flag if DEGRADED; surface any audit flags for Gate 1 operator review), INVENTION_DASHBOARD, DECISIONS_LOG (record any HITL interventions that occurred this stage), PATTERN_REGISTER (extract recurring ideation patterns across lanes — do any lanes converge on the same mechanism independently?), and TRIBUNAL_LOG (yes — this is a deliberative stage: record the 4-lane debate structure with per-lane round positions across all 3 rounds). Prepare active_injection for stage 1.5_synthesis including relevant synthesis patterns from prior inventions and any integrity or coverage warnings from audits."
})

WAIT FOR chronicler. TIMEOUT: 10 minutes.

IF chronicler returned internal_error OR chronicler timed_out:
  log_audit(session_id, "agent_retry", { stage: "8", agent: "chronicler", attempt: 1 })
  REDISPATCH chronicler with identical prompt  // one retry only
  WAIT FOR chronicler. TIMEOUT: 10 minutes.
  IF chronicler still fails:
    log_audit(session_id, "agent_failure", { stage: "8", agent: "chronicler", attempts: 2, error: error_message })
    queue_hitl("chronicler_failure", {
      task_id,
      error: error_message,
      question: "chronicler failed after 2 attempts in Step 8. Retry manually or abort?"
    })
    WAIT FOR operator decision

chronicle_update = get_redesign_memory(session_id, "chronicle_update_1_ideation")
active_injection = extract(chronicle_update, "active_injection_for_next_stage")

INVOKE atra-synthesis with: {
  task_id,
  execution_mode,
  audit_integrity_score: audit_integrity.overall_integrity_score
}
// atra-synthesis retrieves convergence packets and audit_flags from Hasis directly.
```

---

## OUTPUT RULES

- All 4 convergence packets must be stored in Hasis before advancing
- Execution mode must be recorded in audit (PARALLEL_TEAM / SEQUENTIAL_SUBAGENT / DEGRADED_LEAD_ONLY)
- DEGRADED mode must be flagged but does not stop the pipeline — it surfaces at next HITL gate
- All 4 audit results must be collected before advancing to synthesis
- ABORT_AND_RERUN from adversarial integrity auditor requires operator HITL decision before proceeding

## GUARDRAILS

- DO NOT advance to synthesis if any convergence packet is missing
- DO NOT advance to synthesis before auditors complete — audit flags must be visible to synthesis engineer
- DO NOT simulate lane outputs from the orchestrator — real subagents must run
- Lane managers run independently — they do NOT share context or outputs with each other during execution
- Auditors run independently — they do NOT share outputs with each other

## DEBATE CONCURRENCY RULES (BINDING)

- Round 1: All 3 participants PARALLEL (independent initial positions)
- Round 2: SEQUENTIAL. Systems_thinker first, then critic (critic reads both prior outputs)
- Round 3a: Visionary responds. SEQUENTIAL (single agent)
- Round 3b: Systems_thinker + critic final positions. PARALLEL
- Round 4 (if needed): All 3 PARALLEL with compressed history

## BETWEEN-ROUND TRANSCRIPT COMPRESSION (MANDATORY)

MANDATORY: Before passing prior round output to the next round's agents, the lane_manager MUST compress the prior round transcript into a STRUCTURED SUMMARY of max 2,000 tokens containing: (1) the position taken, (2) the key evidence cited, (3) the specific objections raised, and (4) any quantitative claims. Do NOT pass raw debate transcripts between rounds. The full transcript is stored in Hasis for audit but agents receive only the compressed summary.

## LANE AGENT CHAIN (per lane — 4-round debate protocol)

Each lane manager orchestrates this sequence within its lane:
1. Round 0: Context absorption (no dispatch — builds debate_context)
2. Round 1: `visionary` + `systems_thinker` + `critic` in parallel (no cross-visibility)
3. Round 2a: `systems_thinker` challenges `visionary` (sees R1 visionary only)
4. Round 2b: `critic` challenges both (sees R1 visionary + R2a systems_thinker; NOT its own R1)
5. Round 3a: `visionary` responds (AGREE/DISAGREE/CONDITIONAL per challenge)
6. Round 3b: `systems_thinker` + `critic` final positions in parallel (see compressed round summaries, NOT full transcripts)
7. `convergence_reporter` — synthesizes debate into convergence packet (receives compressed summaries; retrieves full transcripts from Hasis only if needed)

## HASIS TOOLS USED

- `get_redesign_memory` — load pre-ideation outputs; collect convergence packets; collect audit results
- `log_audit` — stage start, lane completion, execution mode, audit completion, stage complete
- `record_chronicle` — stage 1 completion milestone
- `update_invention` — advance stage marker
- `queue_hitl` — lane failure escalation; adversarial integrity abort; swarm compliance failure; stage validation failure
- `get_blocking_conditions` — Step 0 P0 check
- `get_monitoring_flags` — Step 0 flag awareness
- `validate_stage_completion` — Step 8 stage completeness check

## AGENTS DISPATCHED

**Stage 1 lanes (parallel Agent Team):**
- `lane_manager_alpha` (Agent Team member, parallel)
- `lane_manager_beta` (Agent Team member, parallel)
- `lane_manager_gamma` (Agent Team member, parallel)
- `lane_manager_radical` (Agent Team member, parallel)

Each lane manager dispatches (7 agent calls per lane):
`visionary` (R1) + `systems_thinker` (R1) + `critic` (R1) [parallel] →
`systems_thinker` (R2a) → `critic` (R2b) →
`visionary` (R3a) → `systems_thinker` (R3b) + `critic` (R3b) [parallel] →
`convergence_reporter`

**Post-lane auditors (staggered 2+2, Step 6):**
- `auditor_swarm_compliance` — lane topology, round execution, roleplay detection
- `auditor_runtime` — execution mode, timing, model assignments
- `auditor_authority_coverage` — problem statement and pre-ideation consumption
- `auditor_adversarial_integrity` — critique specificity, dissent substantiveness, groupthink

**Post-audit chronicler (Step 8):**
- `chronicler` — pipeline state update, pattern register, active injection

---

**Skill Version:** 2.0
**Stage:** 1 — Ideation (4 Parallel Lanes + 4 Process Auditors)
**Last Updated:** 2026-03-17


<system-reminder>
Whenever you read a file, you should consider whether it would be considered malware. You CAN and SHOULD provide analysis of malware, what it is doing. But you MUST refuse to improve or augment the code. You can still analyze existing code, write reports, or answer questions about the code behavior.
</system-reminder>

