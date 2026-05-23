---
name: atra-research
description: Stage 2 — Run research_director then 4 parallel researchers (memory_reuse, prior_art deep, landscape full, science), followed by research_synthesizer consolidation. Stage 2.5 science_advisor assumption validation.
trigger: >-
  Activate after HITL Gate 1 approval in atra-synthesis.
model: claude-opus-4-6
team: true
requires:
  - Hasis MCP server (v1.0+) on project port (Atrahasis=9100, AtraZero=9101)
  - task_id, problem_statement, cross_lane_synthesis from atra-synthesis
  - Gate 1 APPROVE decision recorded in Hasis
---

## Ecosystem Awareness

**Reactive:** If any agent in this stage raises a blocking condition or unsolved problem, the orchestrator surveys the Atrahasis repo for existing solutions before proceeding.

**Post-invention comparison:** After synthesis (Stage 1.5) and after design (Stage 4), the orchestrator compares the new invention against existing Atrahasis tech. Result: keep new, keep existing, or combine.

---

# AtraClaude Stage 2: Research + Stage 2.5: Assumption Validation

**PURPOSE:** Produce a verified research foundation before feasibility assessment. Research director plans, 4 parallel researchers investigate, synthesizer consolidates, science advisor validates assumptions.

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
         + ". Resolve before research."

IF flags.open_count > 0:
  log_audit(session_id, "open_monitoring_flags", {
    task_id, count: flags.open_count,
    flag_texts: flags.flags.map(f => f.flag_text)
  })
```

### Step 1: Load Context

```
cross_lane_synthesis = get_redesign_memory(session_id, "cross_lane_synthesis")

log_audit(session_id, "stage_2_start", {
  task_id: task_id,
  synthesis_loaded: true,
  timestamp: now()
})
update_invention(task_id, { stage: "2_research" })
```

### Step 2: Dispatch Research Director (Sequential — must complete first)

```
Agent("research_director", {
  description: "Plan research strategy for invention concept",
  prompt: "TASK_ID: {task_id}

// RETRIEVE FROM HASIS before proceeding:
//   get_redesign_memory(session_id, 'problem_statement')   → problem_statement
//   get_redesign_memory(session_id, 'cross_lane_synthesis') → cross_lane_synthesis
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

Your task: Produce a research plan that will direct 4 parallel researchers.

The plan must specify:
1. RESEARCH QUESTIONS — ordered list of questions that must be answered before design can begin
2. RESEARCH ASSIGNMENTS — for each of the 4 researchers (memory_reuse, prior_art, landscape, science):
   - What specific questions to answer
   - What depth of investigation is needed
   - What success criteria mean this assignment is complete
3. KEY ASSUMPTIONS — list of assumptions in the synthesis concept that need validation
4. DEPENDENCIES — any research question that must be answered before another can begin
5. RISK FLAGS — topics where research might reveal a showstopper

Store output in Hasis:
  record_memory(session_id, 'research_plan', [your output], scope='task', scope_id='{task_id}', agent_type='research_director')

Return: stored confirmation + list of 4 researcher assignments."
})
```

### Step 3: Collect Research Plan

```
WAIT FOR research_director to complete. TIMEOUT: 20 minutes.

IF research_director returned internal_error OR research_director timed_out:
  log_audit(session_id, "agent_retry", { stage: "2", agent: "research_director", attempt: 1 })
  REDISPATCH research_director with identical prompt  // one retry only
  WAIT FOR research_director. TIMEOUT: 20 minutes.
  IF research_director still fails:
    log_audit(session_id, "agent_failure", { stage: "2", agent: "research_director", attempts: 2, error: error_message })
    queue_hitl("agent_failure_research_director", { task_id, error: error_message,
      question: "Research director failed. Retry or abort?" })
    WAIT FOR operator decision

research_plan = get_redesign_memory(session_id, "research_plan")
```

### Step 3.5: Load Pre-Completed Research (if available)

Pre-completed research is produced by ATRARESEARCH (Gemini pipeline) BEFORE the ATRAINVENT pipeline starts. The operator runs ATRARESEARCH separately, and its outputs are saved as markdown files in the project's research directory. Gemini agents do NOT dispatch Gemini directly.

```
// Check for pre-completed research files referenced in the operator's ATRAINVENT prompt
research_base = "projects/" + PROJECT + "/research/"

IF operator_prompt references research directories (e.g., "Read ALL files in projects/atrazero/research/macro-thermal-switch/"):
  precompleted_research = {}
  FOR each referenced directory in operator_prompt:
    dir_path = research_base + directory_name
    files = list_markdown_files(dir_path)
    FOR each file in files:
      content = read_file(file)
      key_name = "precompleted_" + directory_name + "_" + filename_without_extension
      record_memory(session_id, key_name, content, scope="task", scope_id=task_id)
      precompleted_research[key_name] = content

  log_audit(session_id, "precompleted_research_loaded", {
    task_id: task_id,
    directories: list(referenced_directories),
    files_loaded: total_file_count,
    timestamp: now()
  })

ELSE:
  precompleted_research = {}
  log_audit(session_id, "no_precompleted_research", {
    task_id: task_id,
    note: "No pre-completed research referenced in operator prompt. Stage 2 researchers will conduct research from scratch.",
    timestamp: now()
  })
```

When pre-completed research is available, it is passed to the 4 parallel researchers in Step 4 as additional context. Each researcher synthesizes the pre-completed Gemini findings with their own analysis — they do not simply echo them. Researchers should challenge, extend, and cross-reference the pre-completed findings.

When no pre-completed research is available, the researchers conduct their own research from first principles. The pipeline works either way.

### Step 4: Dispatch Researchers (Batched for Concurrency)

**CONCURRENCY NOTE:** Dispatch in two staggered batches of 2. Wait for each batch to complete before dispatching the next. Never have more than 4 subagents active simultaneously.

```
// Staggered 2+2 to avoid parallel rate-limit collisions

// --- BATCH 1: memory_reuse_analyst + prior_art_researcher ---
DISPATCH simultaneously (use Agent tool, 2 calls in one message):

Agent("memory_reuse_analyst", {
  description: "Search prior workspaces for reusable patterns",
  prompt: "TASK_ID: {task_id}

// RETRIEVE FROM HASIS before proceeding:
//   get_redesign_memory(session_id, 'research_plan')        → research_plan
//   get_redesign_memory(session_id, 'cross_lane_synthesis') → cross_lane_synthesis
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

Your task: Search Hasis for prior invention work that is relevant to this concept.

Use: search_redesign_memory, get_workspace_history, get_redesign_memory to query
all prior invention memory accessible to you.

Identify:
- Prior inventions with overlapping problem space or approach
- Proven patterns that apply to this concept
- Anti-patterns or failure modes from prior work
- Components or mechanisms that could be reused directly
- Lessons that should inform the architecture

Store output in Hasis:
  record_memory(session_id, 'research_memory_reuse', [your output], scope='task', scope_id='{task_id}', agent_type='memory_reuse_analyst')

Return: stored confirmation + top 3 most relevant prior patterns."
})

Agent("prior_art_researcher", {
  description: "Deep patent and literature search",
  prompt: "TASK_ID: {task_id}

// RETRIEVE FROM HASIS before proceeding:
//   get_redesign_memory(session_id, 'research_plan')        → research_plan
//   get_redesign_memory(session_id, 'cross_lane_synthesis') → cross_lane_synthesis
//   get_redesign_memory(session_id, 'precompleted_research_keys') → precompleted_research keys (if available)
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

If pre-completed research is available in Hasis, use it as a starting point but do NOT
accept it uncritically. Cross-reference, challenge, and extend. Your final
output is authoritative — the pre-completed research is input, not gospel.

MODE: DEEP_REPORT

Your task: Conduct exhaustive prior art research for this invention concept.

Search:
- Patents (global, including recent filings in this space)
- Academic publications and preprints
- Standards and technical specifications
- Open source implementations

Produce:
- PATENTS FOUND: list with claim overlap analysis
- PAPERS FOUND: list with technical relevance
- PRODUCTS FOUND: commercial implementations
- CLOSEST PRIOR ART: the single most dangerous prior art reference (could block novelty)
- NOVELTY ASSESSMENT: what remains genuinely novel
- OPPORTUNITY GAPS: what is explicitly not covered by prior art
- FREEDOM TO OPERATE: risks and clearance areas

Store output in Hasis:
  record_memory(session_id, 'research_prior_art', [your output], scope='task', scope_id='{task_id}', agent_type='prior_art_researcher')

Return: stored confirmation + novelty assessment summary."
})

// --- WAIT FOR BATCH 1 ---
WAIT FOR memory_reuse_analyst AND prior_art_researcher to complete. TIMEOUT: 45 minutes per agent.

IF memory_reuse_analyst returned internal_error OR memory_reuse_analyst timed_out:
  log_audit(session_id, "agent_retry", { stage: "2", agent: "memory_reuse_analyst", attempt: 1 })
  REDISPATCH memory_reuse_analyst with identical prompt  // one retry only
  WAIT FOR memory_reuse_analyst. TIMEOUT: 45 minutes.
  IF memory_reuse_analyst still fails:
    log_audit(session_id, "agent_failure", { stage: "2", agent: "memory_reuse_analyst", attempts: 2, error: error_message })
    queue_hitl("agent_failure_research", { task_id, agent: "memory_reuse_analyst", error: error_message,
      question: "Research agent memory_reuse_analyst failed. Retry, skip, or abort?" })
    WAIT FOR operator decision

IF prior_art_researcher returned internal_error OR prior_art_researcher timed_out:
  log_audit(session_id, "agent_retry", { stage: "2", agent: "prior_art_researcher", attempt: 1 })
  REDISPATCH prior_art_researcher with identical prompt  // one retry only
  WAIT FOR prior_art_researcher. TIMEOUT: 45 minutes.
  IF prior_art_researcher still fails:
    log_audit(session_id, "agent_failure", { stage: "2", agent: "prior_art_researcher", attempts: 2, error: error_message })
    queue_hitl("agent_failure_research", { task_id, agent: "prior_art_researcher", error: error_message,
      question: "Research agent prior_art_researcher failed. Retry, skip, or abort?" })
    WAIT FOR operator decision

// --- BATCH 2: landscape_analyst + science_advisor ---
DISPATCH simultaneously (use Agent tool, 2 calls in one message):

Agent("landscape_analyst", {
  description: "Full competitive and market landscape analysis",
  prompt: "TASK_ID: {task_id}

// RETRIEVE FROM HASIS before proceeding:
//   get_redesign_memory(session_id, 'research_plan')        → research_plan
//   get_redesign_memory(session_id, 'cross_lane_synthesis') → cross_lane_synthesis
//   get_redesign_memory(session_id, 'precompleted_research_keys') → precompleted_research keys (if available)
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

If pre-completed research is available in Hasis, use it as a starting point but do NOT
accept it uncritically. Cross-reference, challenge, and extend. Your final
output is authoritative — the pre-completed research is input, not gospel.

MODE: FULL_REPORT

Your task: Complete competitive and market landscape analysis for this invention.

Produce:
- MARKET PLAYERS: who is in this space, their approach, their strengths/weaknesses
- MARKET TRENDS: direction of travel in this space over the next 3-5 years
- UNDERSERVED NEEDS: what no current player addresses adequately
- TRL ASSESSMENT: Technology Readiness Level of this concept vs current state of art
- REGULATORY LANDSCAPE: any regulatory requirements or barriers
- COMPETITIVE MOAT: what would defend this invention's position
- ENTRY STRATEGY: where would this invention fit into the current landscape

Store output in Hasis:
  record_memory(session_id, 'research_landscape', [your output], scope='task', scope_id='{task_id}', agent_type='landscape_analyst')

Return: stored confirmation + TRL assessment + top competitive risk."
})

Agent("science_advisor", {
  description: "Domain science validation of concept fundamentals",
  prompt: "TASK_ID: {task_id}

// RETRIEVE FROM HASIS before proceeding:
//   get_redesign_memory(session_id, 'research_plan')        → research_plan
//   get_redesign_memory(session_id, 'cross_lane_synthesis') → cross_lane_synthesis
//   get_redesign_memory(session_id, 'precompleted_research_keys') → precompleted_research keys (if available)
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

If pre-completed research is available in Hasis, use it as a starting point but do NOT
accept it uncritically. Cross-reference, challenge, and extend. Your final
output is authoritative — the pre-completed research is input, not gospel.

MODE: DOMAIN_VALIDATION

Your task: Validate this concept against scientific principles in the relevant domains.

Identify:
- DOMAIN CONSTRAINTS: physical, chemical, biological, or engineering laws that apply
- SCIENTIFIC SHOWSTOPPERS: fundamental principles that would prevent this from working
- PRINCIPLE VALIDATION: core claims in the synthesis concept that are scientifically sound
- OPEN SCIENTIFIC QUESTIONS: what science does not yet know that matters here
- ANALOGOUS MECHANISMS: scientifically validated mechanisms in other domains that could apply
- TRL from a scientific perspective (not commercial)

Be rigorous. Do not assume the concept is sound — test it against known science.

Store output in Hasis:
  record_memory(session_id, 'research_science', [your output], scope='task', scope_id='{task_id}', agent_type='science_advisor')

Return: stored confirmation + any scientific showstoppers identified."
})
```

### Step 5: Collect Research Outputs

```
// --- WAIT FOR BATCH 2 ---
WAIT FOR landscape_analyst AND science_advisor to complete. TIMEOUT: 45 minutes per agent.

IF landscape_analyst returned internal_error OR landscape_analyst timed_out:
  log_audit(session_id, "agent_retry", { stage: "2", agent: "landscape_analyst", attempt: 1 })
  REDISPATCH landscape_analyst with identical prompt  // one retry only
  WAIT FOR landscape_analyst. TIMEOUT: 45 minutes.
  IF landscape_analyst still fails:
    log_audit(session_id, "agent_failure", { stage: "2", agent: "landscape_analyst", attempts: 2, error: error_message })
    queue_hitl("agent_failure_research", { task_id, agent: "landscape_analyst", error: error_message,
      question: "Research agent landscape_analyst failed. Retry, skip, or abort?" })
    WAIT FOR operator decision

IF science_advisor returned internal_error OR science_advisor timed_out:
  log_audit(session_id, "agent_retry", { stage: "2", agent: "science_advisor", attempt: 1 })
  REDISPATCH science_advisor with identical prompt  // one retry only
  WAIT FOR science_advisor. TIMEOUT: 45 minutes.
  IF science_advisor still fails:
    log_audit(session_id, "agent_failure", { stage: "2", agent: "science_advisor", attempts: 2, error: error_message })
    queue_hitl("agent_failure_research", { task_id, agent: "science_advisor", error: error_message,
      question: "Research agent science_advisor failed. Retry, skip, or abort?" })
    WAIT FOR operator decision

memory_findings  = get_redesign_memory(session_id, "research_memory_reuse")
prior_art_report = get_redesign_memory(session_id, "research_prior_art")
landscape_report = get_redesign_memory(session_id, "research_landscape")
science_report   = get_redesign_memory(session_id, "research_science")
```

### Step 6: Dispatch Research Synthesizer

```
Agent("research_synthesizer", {
  description: "Consolidate all 4 research streams into unified research state",
  prompt: "TASK_ID: {task_id}

// RETRIEVE FROM HASIS before proceeding:
//   get_redesign_memory(session_id, 'problem_statement')    → problem_statement
//   get_redesign_memory(session_id, 'cross_lane_synthesis') → cross_lane_synthesis
//   get_redesign_memory(session_id, 'research_memory_reuse') → memory_findings
//   get_redesign_memory(session_id, 'research_prior_art')   → prior_art_report
//   get_redesign_memory(session_id, 'research_landscape')   → landscape_report
//   get_redesign_memory(session_id, 'research_science')     → science_report
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

Your task: Consolidate these 4 research streams into a single unified research state.

Produce:
1. KEY FINDINGS: most important discoveries across all streams
2. CONTRADICTIONS: where streams disagree — pick a position and explain
3. OPPORTUNITIES: what research reveals about the concept's potential
4. CONSTRAINTS: hard constraints the design must respect
5. BLOCKING RISKS: findings that could kill the project
6. REFINED RESEARCH QUESTIONS: questions still unanswered after this research
7. RESEARCH SYNTHESIS VERDICT: overall research outlook (STRONG / MIXED / CONCERNING)

Store output in Hasis:
  record_memory(session_id, 'research_synthesis', [your output], scope='task', scope_id='{task_id}', agent_type='research_synthesizer')

Return: stored confirmation + verdict + top 3 key findings."
})
```

### Step 7: Collect Synthesis

```
WAIT FOR research_synthesizer. TIMEOUT: 20 minutes.

IF research_synthesizer returned internal_error OR research_synthesizer timed_out:
  log_audit(session_id, "agent_retry", { stage: "2", agent: "research_synthesizer", attempt: 1 })
  REDISPATCH research_synthesizer with identical prompt  // one retry only
  WAIT FOR research_synthesizer. TIMEOUT: 20 minutes.
  IF research_synthesizer still fails:
    log_audit(session_id, "agent_failure", { stage: "2", agent: "research_synthesizer", attempts: 2, error: error_message })
    queue_hitl("agent_failure_research_synthesizer", { task_id, error: error_message,
      question: "Research synthesizer failed. Retry or abort?" })
    WAIT FOR operator decision

research_synthesis = get_redesign_memory(session_id, "research_synthesis")

log_audit(session_id, "research_complete", {
  task_id: task_id,
  research_sources: 4,
  synthesis_produced: true,
  timestamp: now()
})
```

---

## STAGE 2.5: ASSUMPTION VALIDATION

### Step 8: Dispatch Science Advisor — Assumption Validation Mode

```
// Load original ideation concepts for assumption extraction
alpha_visionary = get_redesign_memory(session_id, "alpha_visionary")
beta_visionary  = get_redesign_memory(session_id, "beta_visionary")

Agent("science_advisor", {
  description: "Map ideation assumptions to research findings, flag contradictions",
  prompt: "TASK_ID: {task_id}

MODE: ASSUMPTION_VALIDATION

// RETRIEVE FROM HASIS before proceeding:
//   get_redesign_memory(session_id, 'cross_lane_synthesis')  → cross_lane_synthesis
//   get_redesign_memory(session_id, 'alpha_visionary')       → alpha_visionary
//   get_redesign_memory(session_id, 'beta_visionary')        → beta_visionary
//   get_redesign_memory(session_id, 'research_synthesis')    → research_synthesis
//   get_redesign_memory(session_id, 'research_prior_art')    → prior_art_report
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

Your task: Extract every assumption embedded in the synthesis concept and map each one to research findings.

For each assumption:
- STATE the assumption explicitly
- MAP to relevant research findings (cite which stream: memory/prior_art/landscape/science)
- VERDICT: VALIDATED | PARTIALLY_VALIDATED | INVALIDATED
- If INVALIDATED or PARTIALLY_VALIDATED: state the contradiction precisely
- If blocking: flag as BLOCKING_CONTRADICTION

Also:
- List any architectural changes the research findings recommend
- List any assumptions that could not be validated (no relevant research found)

Store output in Hasis:
  record_memory(session_id, 'assumption_validation', [your output], scope='task', scope_id='{task_id}', agent_type='science_advisor')

Return: stored confirmation + count of validated/partially/invalidated + any blocking contradictions."
})
```

### Step 9: Collect Validation and Advance

```
WAIT FOR science_advisor. TIMEOUT: 20 minutes.

IF science_advisor returned internal_error OR science_advisor timed_out:
  log_audit(session_id, "agent_retry", { stage: "2.5", agent: "science_advisor", attempt: 1 })
  REDISPATCH science_advisor with identical prompt  // one retry only
  WAIT FOR science_advisor. TIMEOUT: 20 minutes.
  IF science_advisor still fails:
    log_audit(session_id, "agent_failure", { stage: "2.5", agent: "science_advisor", attempts: 2, error: error_message })
    queue_hitl("agent_failure_assumption_validation", { task_id, error: error_message,
      question: "Science advisor (assumption validation) failed. Retry or abort?" })
    WAIT FOR operator decision

assumption_validation = get_redesign_memory(session_id, "assumption_validation")

// Stage completion checks
stage_check_2 = validate_stage_completion(task_id, "research")
IF NOT stage_check_2.passed:
  log_audit(session_id, "stage_validation_failed", {
    stage: "research", missing_keys: stage_check_2.missing_keys
  })
  queue_hitl("stage_validation_failure", {
    task_id, stage: "research", check_result: stage_check_2,
    question: "Stage 'research' validation failed. Missing: "
              + stage_check_2.missing_keys + ". Retry or abort?"
  })
  WAIT FOR operator decision (RETRY | ABORT)
  IF operator_decision == "ABORT": STOP

stage_check_2_5 = validate_stage_completion(task_id, "assumption-validation")
IF NOT stage_check_2_5.passed:
  log_audit(session_id, "stage_validation_failed", {
    stage: "assumption-validation", missing_keys: stage_check_2_5.missing_keys
  })
  queue_hitl("stage_validation_failure", {
    task_id, stage: "assumption-validation", check_result: stage_check_2_5,
    question: "Stage 'assumption-validation' validation failed. Missing: "
              + stage_check_2_5.missing_keys + ". Retry or abort?"
  })
  WAIT FOR operator decision (RETRY | ABORT)
  IF operator_decision == "ABORT": STOP

log_audit(session_id, "assumption_validation_complete", {
  task_id: task_id,
  assumption_validation_produced: true,
  timestamp: now()
})

record_chronicle(session_id, "stage_2_and_2_5_complete", {
  task_id: task_id,
  research_verdict: extract(research_synthesis, "verdict"),
  blocking_contradictions: extract(assumption_validation, "blocking_count")
})

update_invention(task_id, { stage: "3_feasibility" })

REPORT:
  "Stage 2 Research + Stage 2.5 Assumption Validation complete."
  "Research verdict: {verdict}"
  "Blocking contradictions: {blocking_count}"
  "Proceeding to Stage 3: Feasibility."

// Dispatch Chronicler — update pipeline state after Stage 2 + 2.5
Agent("chronicler", {
  description: "Update pipeline state after Stage 2 Research and Stage 2.5 Assumption Validation completion",
  prompt: "MODE: POST_STAGE
TASK_ID: {task_id}
STAGE_COMPLETED: 2.5_assumption_validation

// RETRIEVE FROM HASIS before proceeding:
//   get_redesign_memory(session_id, 'research_synthesis')   → research_synthesis (for verdict)
//   get_redesign_memory(session_id, 'assumption_validation') → assumption_validation (for blocking count)
// Keep your working context under 8,000 tokens; summarize retrieved content if needed.

STAGE OUTPUTS (Hasis keys available):
  research_plan
  research_memory_reuse
  research_prior_art
  research_landscape
  research_science
  research_synthesis
  assumption_validation

NEXT STAGE: 3_feasibility

Update SESSION_BRIEF (include research verdict and blocking contradiction count — these affect feasibility), INVENTION_DASHBOARD (stage = 3_feasibility), DECISIONS_LOG (none unless operator made intervention), PATTERN_REGISTER (extract: did any research findings reveal a recurring domain pattern? Did prior art overlap in a way seen before? Did assumption validation produce a typical failure mode?), TRIBUNAL_LOG (null — no deliberation this stage). Prepare active_injection for stage 3_feasibility: what patterns from similar feasibility assessments are relevant? What analogous mechanisms were found in prior inventions in this domain?"
})

WAIT FOR chronicler. TIMEOUT: 10 minutes.

IF chronicler returned internal_error OR chronicler timed_out:
  log_audit(session_id, "agent_retry", { stage: "2.5", agent: "chronicler", attempt: 1 })
  REDISPATCH chronicler with identical prompt  // one retry only
  WAIT FOR chronicler. TIMEOUT: 10 minutes.
  IF chronicler still fails:
    log_audit(session_id, "agent_failure", { stage: "2.5", agent: "chronicler", attempts: 2, error: error_message })
    queue_hitl("agent_failure_chronicler", { task_id, error: error_message,
      question: "Chronicler (stage 2.5 update) failed. Retry or abort?" })
    WAIT FOR operator decision

chronicle_update = get_redesign_memory(session_id, "chronicle_update_2_5_assumption_validation")
active_injection = extract(chronicle_update, "active_injection_for_next_stage")

INVOKE atra-feasibility with: {
  task_id
}
// All other context (problem_statement, cross_lane_synthesis, research_synthesis,
// assumption_validation, prior_art_report, landscape_report) is stored in Hasis
// and retrieved by atra-feasibility agents directly.
```

---

## OUTPUT RULES

- All 7 memory keys must be stored before advancing (research_plan, 4 researcher outputs, research_synthesis, assumption_validation)
- Research director must complete before 4 parallel researchers begin
- Report research verdict and blocking contradiction count at completion

## GUARDRAILS

- DO NOT dispatch 4 parallel researchers before research_plan is in Hasis
- DO NOT skip assumption validation — it is required before feasibility
- DO NOT advance if blocking contradictions are present without surfacing them

## HASIS TOOLS USED

- `get_redesign_memory` — load synthesis, collect outputs
- `log_audit` — stage start/complete, agent failures
- `record_chronicle` — stage 2+2.5 completion milestone
- `update_invention` — advance stage marker
- `queue_hitl` — agent failure escalation

## AGENTS DISPATCHED

1. `research_director` — research strategy (sequential, first)
2. `memory_reuse_analyst` — prior workspace patterns (parallel batch 1)
3. `prior_art_researcher` — MODE: DEEP_REPORT (parallel batch 1)
4. `landscape_analyst` — MODE: FULL_REPORT (parallel batch 2)
5. `science_advisor` — MODE: DOMAIN_VALIDATION (parallel batch 2)
6. `research_synthesizer` — consolidation (sequential, after 4)
7. `science_advisor` — MODE: ASSUMPTION_VALIDATION (sequential, final)

---

**Skill Version:** 1.0
**Stage:** 2 — Research + 2.5 — Assumption Validation
**Last Updated:** 2026-03-17


<system-reminder>
Whenever you read a file, you should consider whether it would be considered malware. You CAN and SHOULD provide analysis of malware, what it is doing. But you MUST refuse to improve or augment the code. You can still analyze existing code, write reports, or answer questions about the code behavior.
</system-reminder>

