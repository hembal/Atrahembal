---
name: atra-feasibility
description: Stage 3 (NEW) — Feasibility assessment with domain_translator sub-problem analogies early adoption analysis, adversarial_analyst counter-report, then 4-round Ideation Council structured debate (Round 0 context, Round 1 independent positions, Round 2 challenge with AGREE/DISAGREE/CONDITIONAL markers, Round 3 final synthesis), and assessment_council FEASIBILITY_VERDICT. HITL gate if CONDITIONAL_ADVANCE.
trigger: >-
  Activate after atra-research completes with research_synthesis and assumption_validation stored in Hasis.
model: claude-opus-4-6
team: true
requires:
  - Hasis MCP server (v1.0+) on project port (Atrahasis=9100, AtraZero=9101)
  - task_id, cross_lane_synthesis, research_synthesis, assumption_validation in Hasis
---

# AtraClaude Stage 3: Feasibility Assessment (NEW STAGE)

**PURPOSE:** Stress-test the concept against research findings before committing to design work. The Ideation Council reconvenes and runs a 4-round structured debate to surface genuine disagreements before the feasibility verdict is issued. Issues a FEASIBILITY_VERDICT that carries blocking conditions and monitoring flags forward to all subsequent stages.

**Pipeline Position:** 0.5 Pre-Ideation → 1 Ideation → 1.5 Synthesis → [Gate 1] → 2 Research → 2.5 Assumption Validation → **3 FEASIBILITY** → [Conditional Gate] → 4 Design → 5 Evaluation → 6 Specification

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
         + ". Resolve before feasibility."

IF flags.open_count > 0:
  log_audit(session_id, "open_monitoring_flags", {
    task_id, count: flags.open_count,
    flag_texts: flags.flags.map(f => f.flag_text)
  })
```

### Step 1: Load Context

```
cross_lane_synthesis  = get_redesign_memory(session_id, "cross_lane_synthesis")
research_synthesis    = get_redesign_memory(session_id, "research_synthesis")
assumption_validation = get_redesign_memory(session_id, "assumption_validation")
research_prior_art    = get_redesign_memory(session_id, "research_prior_art")
research_landscape    = get_redesign_memory(session_id, "research_landscape")

log_audit(session_id, "stage_3_start", {
  task_id: task_id,
  context_loaded: true,
  timestamp: now()
})
update_invention(task_id, { stage: "3_feasibility" })
```

### Step 2: Dispatch 3 Independent Assessors in Parallel

```
// Staggered 2+2 to avoid parallel rate-limit collisions

// BATCH 1: dispatch domain_translator (use Agent tool, 1 call in one message):

Agent("domain_translator", {
  description: "Sub-problem analogies for specific unresolved feasibility questions",
  prompt: "TASK_ID: {task_id}

RETRIEVE FROM HASIS (retrieve before proceeding):
  - cross_lane_synthesis     → key: cross_lane_synthesis
  - assumption_validation    → key: assumption_validation
  - research_synthesis       → key: research_synthesis

Keep your working context under 8,000 tokens; summarize retrieved content if needed.

MODE: FEASIBILITY_SUB_PROBLEMS

Your task is different from your pre-ideation framing work.

At this stage, identify 3-5 SPECIFIC UNRESOLVED FEASIBILITY QUESTIONS from the assumption validation
and research synthesis. For each question, provide a concrete mechanism analogy from a different
domain where this exact sub-problem has been solved.

Do NOT provide general framing analogies (that was Stage 0.5).
DO provide: mechanism-level analogies for specific technical or operational sub-problems.

For each:
- THE SUB-PROBLEM: specific question left unanswered or flagged as INVALIDATED/PARTIALLY_VALIDATED
- ANALOGY DOMAIN: which field has solved this sub-problem
- MECHANISM: exactly how that domain solves it (not metaphor — actual mechanism)
- TRANSFER: how this mechanism could apply to the invention concept
- CONFIDENCE: HIGH / MEDIUM / LOW (is this a real transfer or speculative?)

Store output in Hasis:
  record_memory(session_id, 'feasibility_sub_problem_analogies', [your output], scope='task', scope_id='{task_id}', agent_type='domain_translator')

Return: stored confirmation + list of sub-problems addressed."
})

WAIT FOR domain_translator. TIMEOUT: 30 minutes per agent.

IF any agent returned internal_error OR agent timed_out:
  log_audit(session_id, "agent_retry", { stage: "3", agent: agent.name, attempt: 1 })
  REDISPATCH agent with identical prompt  // one retry only
  WAIT FOR agent. TIMEOUT: 30 minutes.
  IF agent still fails:
    log_audit(session_id, "agent_failure", { stage: "3", agent: agent.name, attempts: 2, error: error_message })
    queue_hitl("agent_failure_feasibility", { task_id, agent: agent.name, error: error_message,
      question: "Feasibility agent [agent.name] failed. Retry or abort?" })
    WAIT FOR operator decision

// BATCH 2: dispatch adversarial_analyst after Batch 1 completes
DISPATCH (use Agent tool, 1 call):

Agent("adversarial_analyst", {
  description: "Independent counter-report arguing for abandonment",
  prompt: "TASK_ID: {task_id}

RETRIEVE FROM HASIS (retrieve before proceeding):
  - cross_lane_synthesis     → key: cross_lane_synthesis
  - research_synthesis       → key: research_synthesis
  - research_prior_art       → key: research_prior_art
  - assumption_validation    → key: assumption_validation

Keep your working context under 8,000 tokens; summarize retrieved content if needed.

Your task: Produce an INDEPENDENT COUNTER-REPORT arguing for abandonment of this concept.

You are arguing against this invention. Find the strongest case for stopping.

Do NOT seek balance. Do NOT hedge. Argue for REJECT.

Produce:
1. PRIOR ART DESTRUCTION: the single best prior art argument that kills novelty
2. TECHNICAL IMPOSSIBILITY: the deepest technical objection (mechanism that cannot work)
3. KILL SHOTS: ranked list of the 3 most lethal objections
4. OVERALL CASE FOR ABANDONMENT: your best argument in 2-3 paragraphs
5. VERDICT: REJECT | CONDITIONAL_ACCEPT (with specific required changes)

Store output in Hasis:
  record_memory(session_id, 'feasibility_adversarial_report', [your output], scope='task', scope_id='{task_id}', agent_type='adversarial_analyst')

Return: stored confirmation + verdict + single strongest kill shot."
})
```

### Step 3: Collect Parallel Outputs

```
WAIT FOR adversarial_analyst. TIMEOUT: 30 minutes.

IF adversarial_analyst returned internal_error OR adversarial_analyst timed_out:
  log_audit(session_id, "agent_retry", { stage: "3", agent: "adversarial_analyst", attempt: 1 })
  REDISPATCH adversarial_analyst with identical prompt  // one retry only
  WAIT FOR adversarial_analyst. TIMEOUT: 30 minutes.
  IF adversarial_analyst still fails:
    log_audit(session_id, "agent_failure", { stage: "3", agent: "adversarial_analyst", attempts: 2, error: error_message })
    queue_hitl("agent_failure_feasibility", { task_id, agent: "adversarial_analyst", error: error_message,
      question: "Feasibility agent adversarial_analyst failed. Retry or abort?" })
    WAIT FOR operator decision

sub_problem_analogies     = get_redesign_memory(session_id, "feasibility_sub_problem_analogies")
adversarial_report        = get_redesign_memory(session_id, "feasibility_adversarial_report")
```

---

## IDEATION COUNCIL STRUCTURED DEBATE (4 ROUNDS)

The Ideation Council reconvenes with full research and feasibility context. Rather than producing independent parallel reports, the council runs a structured 4-round debate to surface genuine disagreements and produce explicit convergence/divergence signals before the verdict is issued.

**Debate Participants:** visionary, systems_thinker, critic
**Debate Protocol:** Round 0 (context) → Round 1 (independent positions) → Round 2 (challenge) → Round 3 (synthesis)
**Forbidden:** Agents may NOT see other agents' outputs until the round that explicitly provides them.

---

### Step 4: Round 0 — Debate Context Preparation

```
// No agent dispatch. Prepare the debate context record.

debate_context = {
  participants: ["visionary", "systems_thinker", "critic"],
  task_id: task_id,
  round_0_inputs: {
    cross_lane_synthesis: cross_lane_synthesis,
    research_synthesis: research_synthesis,
    assumption_validation: assumption_validation,
    sub_problem_analogies: sub_problem_analogies,
    adversarial_report: adversarial_report
  },
  adversarial_kill_shots: extract(adversarial_report, "kill_shots"),
  assumption_failures: extract(assumption_validation, "blocking_contradictions"),
  started_at: now()
}

record_memory(session_id, "feasibility_debate_context", debate_context, scope='task', scope_id=task_id, agent_type='orchestrator')

log_audit(session_id, "stage_3_debate_round_0", {
  task_id: task_id,
  kill_shots: count(debate_context.adversarial_kill_shots),
  blocking_contradictions: count(debate_context.assumption_failures),
  timestamp: now()
})
```

### Step 5: Round 1 — Independent Positions (Parallel)

```
// Each council member independently reads the full feasibility context.
// They do NOT see each other's outputs yet.
// Each produces an explicit position with claims and soft spots.

// Staggered 2+2 to avoid parallel rate-limit collisions

// BATCH 1: dispatch visionary and systems_thinker
DISPATCH simultaneously (use Agent tool, 2 calls in one message):

Agent("visionary", {
  description: "Round 1: Independent position on concept feasibility",
  prompt: "TASK_ID: {task_id}
MODE: FEASIBILITY_DEBATE_ROUND_1

RETRIEVE FROM HASIS (retrieve before proceeding):
  - cross_lane_synthesis            → key: cross_lane_synthesis
  - research_synthesis              → key: research_synthesis
  - assumption_validation           → key: assumption_validation
  - feasibility_sub_problem_analogies → key: feasibility_sub_problem_analogies
  - feasibility_adversarial_report  → key: feasibility_adversarial_report

Keep your working context under 20,000 tokens; summarize retrieved content if needed.

You are participating in a structured feasibility debate. This is Round 1.
You will NOT see other agents' positions until Round 2.
Be honest. State your actual assessment including uncertainties.

Produce your ROUND 1 INDEPENDENT POSITION:

1. ROUND_1_ASSESSMENT: ADVANCE | CONDITIONAL_ADVANCE | BLOCK
   (Your honest current position — you will have a chance to revise in Round 3)

2. KEY_CLAIMS: top 3 specific claims that support your assessment
   Each claim: CLAIM_TEXT + EVIDENCE_BASIS (what in the research/analysis supports this)

3. WEAKNESSES_IN_MY_POSITION: 1-2 things that could change your assessment
   (Be honest — this is used in Round 2 to direct challenges at your soft spots)

4. RESPONSE_TO_ADVERSARIAL: direct response to the adversarial report's top kill shot
   - The kill shot: [quote it]
   - Your response: [engage directly — why it does or doesn't kill the concept]
   - KILL_SHOT_DISPOSITION: FATAL | SERIOUS_BUT_ADDRESSABLE | OVERSTATED | INAPPLICABLE

5. ANALOGY_ASSESSMENT: for each sub-problem analogy, is the transfer valid?
   - ANALOGY + VERDICT: VALID_TRANSFER | PARTIAL_TRANSFER | SUPERFICIAL_ANALOGY
   - One sentence explaining why

Store output in Hasis:
  record_memory(session_id, 'feasibility_debate_r1_visionary', [your output], scope='task', scope_id='{task_id}', agent_type='visionary')

Return: stored confirmation + ROUND_1_ASSESSMENT + count of key claims."
})

Agent("systems_thinker", {
  description: "Round 1: Independent systemic feasibility position",
  prompt: "TASK_ID: {task_id}
MODE: FEASIBILITY_DEBATE_ROUND_1

RETRIEVE FROM HASIS (retrieve before proceeding):
  - cross_lane_synthesis            → key: cross_lane_synthesis
  - research_synthesis              → key: research_synthesis
  - assumption_validation           → key: assumption_validation
  - feasibility_sub_problem_analogies → key: feasibility_sub_problem_analogies
  - feasibility_adversarial_report  → key: feasibility_adversarial_report

Keep your working context under 8,000 tokens; summarize retrieved content if needed.

You are participating in a structured feasibility debate. This is Round 1.
You will NOT see other agents' positions until Round 2.
Be honest. State your actual assessment including uncertainties.

Produce your ROUND 1 INDEPENDENT POSITION:

1. ROUND_1_ASSESSMENT: ADVANCE | CONDITIONAL_ADVANCE | BLOCK
   (Your honest current position — you will have a chance to revise in Round 3)

2. KEY_CLAIMS: top 3 specific claims that support your assessment
   Each claim: CLAIM_TEXT + EVIDENCE_BASIS (what in the research/analysis supports this)

3. WEAKNESSES_IN_MY_POSITION: 1-2 things that could change your assessment
   (Be honest — this is used in Round 2 to direct challenges at your soft spots)

4. ARCHITECTURAL_ASSUMPTIONS: which assumptions in the synthesis are now
   VALIDATED | INVALIDATED | UNRESOLVABLE given research findings
   (Focus on structural assumptions — what the system must be able to do)

5. INTEGRATION_RISKS: top 2 integration failure points the adversarial report may have missed
   (systemic risks that span components, not just single-component failures)

6. RESPONSE_TO_ADVERSARIAL: direct response to the adversarial kill shot you consider most dangerous
   - The kill shot: [quote it]
   - Your response: [engage directly]
   - KILL_SHOT_DISPOSITION: FATAL | SERIOUS_BUT_ADDRESSABLE | OVERSTATED | INAPPLICABLE

Store output in Hasis:
  record_memory(session_id, 'feasibility_debate_r1_systems_thinker', [your output], scope='task', scope_id='{task_id}', agent_type='systems_thinker')

Return: stored confirmation + ROUND_1_ASSESSMENT + top integration risk."
})

WAIT FOR visionary and systems_thinker. TIMEOUT: 30 minutes each.

IF any agent returned internal_error OR agent timed_out:
  log_audit(session_id, "agent_retry", { stage: "3_r1", agent: agent.name, attempt: 1 })
  REDISPATCH agent with identical prompt  // one retry only
  WAIT FOR agent. TIMEOUT: 30 minutes.
  IF agent still fails:
    log_audit(session_id, "agent_failure", { stage: "3_r1", agent: agent.name, attempts: 2, error: error_message })
    queue_hitl("agent_failure_feasibility", { task_id, agent: agent.name, error: error_message,
      question: "Feasibility Round 1 agent [agent.name] failed. Retry or abort?" })
    WAIT FOR operator decision

// BATCH 2: dispatch critic after Batch 1 completes
DISPATCH (use Agent tool, 1 call):

Agent("critic", {
  description: "Round 1: Independent adversarial position with analogy breakdown",
  prompt: "TASK_ID: {task_id}
MODE: FEASIBILITY_DEBATE_ROUND_1

RETRIEVE FROM HASIS (retrieve before proceeding):
  - cross_lane_synthesis            → key: cross_lane_synthesis
  - research_synthesis              → key: research_synthesis
  - assumption_validation           → key: assumption_validation
  - feasibility_sub_problem_analogies → key: feasibility_sub_problem_analogies
  - feasibility_adversarial_report  → key: feasibility_adversarial_report

Keep your working context under 8,000 tokens; summarize retrieved content if needed.

You are participating in a structured feasibility debate. This is Round 1.
You will NOT see other agents' positions until Round 2.
Be honest. State your actual assessment including uncertainties.

Produce your ROUND 1 INDEPENDENT POSITION:

1. ROUND_1_ASSESSMENT: ADVANCE | CONDITIONAL_ADVANCE | BLOCK
   (Your honest current position — you will have a chance to revise in Round 3)

2. KEY_CLAIMS: top 3 specific claims that support your assessment
   Each claim: CLAIM_TEXT + EVIDENCE_BASIS

3. WEAKNESSES_IN_MY_POSITION: 1-2 things that could change your assessment

4. ANALOGY_BREAKDOWN_ANALYSIS: for EVERY cross-domain analogy used in the synthesis
   and sub-problem analogies, produce an explicit breakdown:
   - ANALOGY: [what it claims to transfer]
   - STRUCTURAL_TEST: is the transfer genuinely structural, or superficial labeling?
   - IMPLEMENTATION_TEST: does the analogy hold at the implementation level, or break down?
   - VERDICT: VALID_TRANSFER | PARTIAL_TRANSFER | SUPERFICIAL_ANALOGY
   - DANGER: does a SUPERFICIAL_ANALOGY create false confidence in this concept?

5. RESEARCH_BACKED_OBJECTIONS: 2-3 objections that are specifically supported by research findings
   (not just intuition — cite the research basis)

6. ROUND_1_CRITICAL_VERDICT: ADVANCE | CONDITIONAL_ADVANCE | BLOCK
   If CONDITIONAL_ADVANCE: list exact conditions required
   If BLOCK: state the single blocking reason

Store output in Hasis:
  record_memory(session_id, 'feasibility_debate_r1_critic', [your output], scope='task', scope_id='{task_id}', agent_type='critic')

Return: stored confirmation + ROUND_1_CRITICAL_VERDICT + count of SUPERFICIAL analogies found."
})
```

### Step 6: Collect Round 1 Positions

```
WAIT FOR critic. TIMEOUT: 30 minutes.

IF critic returned internal_error OR critic timed_out:
  log_audit(session_id, "agent_retry", { stage: "3_r1", agent: "critic", attempt: 1 })
  REDISPATCH critic with identical prompt  // one retry only
  WAIT FOR critic. TIMEOUT: 30 minutes.
  IF critic still fails:
    log_audit(session_id, "agent_failure", { stage: "3_r1", agent: "critic", attempts: 2, error: error_message })
    queue_hitl("agent_failure_feasibility", { task_id, agent: "critic", error: error_message,
      question: "Feasibility Round 1 agent critic failed. Retry or abort?" })
    WAIT FOR operator decision

r1_visionary       = get_redesign_memory(session_id, "feasibility_debate_r1_visionary")
r1_systems_thinker = get_redesign_memory(session_id, "feasibility_debate_r1_systems_thinker")
r1_critic          = get_redesign_memory(session_id, "feasibility_debate_r1_critic")

// Extract Round 1 positions for logging
r1_assessment_visionary      = extract(r1_visionary, "ROUND_1_ASSESSMENT")
r1_assessment_systems_thinker = extract(r1_systems_thinker, "ROUND_1_ASSESSMENT")
r1_assessment_critic         = extract(r1_critic, "ROUND_1_ASSESSMENT")

log_audit(session_id, "stage_3_debate_round_1_complete", {
  task_id: task_id,
  assessments: {
    visionary: r1_assessment_visionary,
    systems_thinker: r1_assessment_systems_thinker,
    critic: r1_assessment_critic
  },
  unanimous: (r1_assessment_visionary == r1_assessment_systems_thinker == r1_assessment_critic),
  timestamp: now()
})
```

### Step 7: Round 2 — Challenge Round (Parallel)

```
// Each council member now receives the OTHER TWO agents' Round 1 positions.
// They do NOT receive their own Round 1 output (to prevent anchoring).
// Each produces explicit AGREE/DISAGREE/CONDITIONAL markers per claim.

// Staggered 2+2 to avoid parallel rate-limit collisions

// BATCH 1: dispatch visionary and systems_thinker
DISPATCH simultaneously (use Agent tool, 2 calls in one message):

Agent("visionary", {
  description: "Round 2: Challenge other agents' positions with explicit markers",
  prompt: "TASK_ID: {task_id}
MODE: FEASIBILITY_DEBATE_ROUND_2

RETRIEVE FROM HASIS (retrieve before proceeding):
  - feasibility_debate_r1_systems_thinker → key: feasibility_debate_r1_systems_thinker
  - feasibility_debate_r1_critic          → key: feasibility_debate_r1_critic

Keep your working context under 8,000 tokens; summarize retrieved content if needed.

This is Round 2 of the structured feasibility debate.
You will now see the other two agents' Round 1 positions.
You may NOT see your own Round 1 output.

YOUR ROLE IN ROUND 2:
- For each of the other agents' KEY_CLAIMS, respond with an explicit marker
- Identify where you genuinely disagree vs. where you can be persuaded
- Update your assessment if the other agents have raised points you hadn't considered

Produce your ROUND 2 CHALLENGE:

1. CHALLENGE_RESPONSES:
   For each KEY_CLAIM from systems_thinker and critic (respond to all of them):
   - AGENT: systems_thinker | critic
   - CLAIM: [quote the claim]
   - MARKER: AGREE | DISAGREE | CONDITIONAL
   - RESPONSE: 1-2 sentences explaining your position
   - If CONDITIONAL: state the exact condition that would change CONDITIONAL to AGREE

2. SOFT_SPOT_ACKNOWLEDGED: from YOUR Round 1 weaknesses — which of the other agents'
   arguments hit your soft spots? Be specific.
   - SOFT_SPOT: [your original weakness]
   - HIT_BY: systems_thinker | critic | neither
   - IMPACT: CHANGES_MY_ASSESSMENT | STRENGTHENS_MY_DOUBT | NO_IMPACT

3. ROUND_2_ASSESSMENT: ADVANCE | CONDITIONAL_ADVANCE | BLOCK
   (Has your Round 1 assessment changed? If so, what changed it?)
   - POSITION_CHANGE: YES | NO
   - If YES: what argument caused the change?

4. UNRESOLVED_WITH_SYSTEMS_THINKER: specific claims you and systems_thinker
   cannot resolve without additional evidence (or are principled disagreements)

5. UNRESOLVED_WITH_CRITIC: specific claims you and critic cannot resolve

Store output in Hasis:
  record_memory(session_id, 'feasibility_debate_r2_visionary', [your output], scope='task', scope_id='{task_id}', agent_type='visionary')

Return: stored confirmation + ROUND_2_ASSESSMENT + count of DISAGREE markers issued."
})

Agent("systems_thinker", {
  description: "Round 2: Challenge other agents' positions with explicit markers",
  prompt: "TASK_ID: {task_id}
MODE: FEASIBILITY_DEBATE_ROUND_2

RETRIEVE FROM HASIS (retrieve before proceeding):
  - feasibility_debate_r1_visionary → key: feasibility_debate_r1_visionary
  - feasibility_debate_r1_critic    → key: feasibility_debate_r1_critic

Keep your working context under 8,000 tokens; summarize retrieved content if needed.

This is Round 2 of the structured feasibility debate.
You will now see the other two agents' Round 1 positions.
You may NOT see your own Round 1 output.

Produce your ROUND 2 CHALLENGE:

1. CHALLENGE_RESPONSES:
   For each KEY_CLAIM from visionary and critic (respond to all of them):
   - AGENT: visionary | critic
   - CLAIM: [quote the claim]
   - MARKER: AGREE | DISAGREE | CONDITIONAL
   - RESPONSE: 1-2 sentences explaining your position
   - If CONDITIONAL: state the exact condition that would change CONDITIONAL to AGREE

2. ANALOGY_CHALLENGE: respond specifically to the critic's ANALOGY_BREAKDOWN_ANALYSIS.
   For each analogy the critic labeled SUPERFICIAL_ANALOGY:
   - ANALOGY: [quote it]
   - MY_VERDICT: AGREE_SUPERFICIAL | DISAGREE_IS_STRUCTURAL | CONDITIONAL
   - SYSTEMIC_IMPACT: does this analogy failure affect the system architecture or just the framing?

3. SOFT_SPOT_ACKNOWLEDGED: from YOUR Round 1 weaknesses — which of the other agents'
   arguments hit your soft spots?
   - SOFT_SPOT: [your original weakness]
   - HIT_BY: visionary | critic | neither
   - IMPACT: CHANGES_MY_ASSESSMENT | STRENGTHENS_MY_DOUBT | NO_IMPACT

4. ROUND_2_ASSESSMENT: ADVANCE | CONDITIONAL_ADVANCE | BLOCK
   - POSITION_CHANGE: YES | NO
   - If YES: what argument caused the change?

5. UNRESOLVED_WITH_VISIONARY: specific claims you and visionary cannot resolve
6. UNRESOLVED_WITH_CRITIC: specific claims you and critic cannot resolve

Store output in Hasis:
  record_memory(session_id, 'feasibility_debate_r2_systems_thinker', [your output], scope='task', scope_id='{task_id}', agent_type='systems_thinker')

Return: stored confirmation + ROUND_2_ASSESSMENT + count of DISAGREE markers issued."
})

WAIT FOR visionary and systems_thinker. TIMEOUT: 30 minutes each.

IF any agent returned internal_error OR agent timed_out:
  log_audit(session_id, "agent_retry", { stage: "3_r2", agent: agent.name, attempt: 1 })
  REDISPATCH agent with identical prompt  // one retry only
  WAIT FOR agent. TIMEOUT: 30 minutes.
  IF agent still fails:
    log_audit(session_id, "agent_failure", { stage: "3_r2", agent: agent.name, attempts: 2, error: error_message })
    queue_hitl("agent_failure_feasibility", { task_id, agent: agent.name, error: error_message,
      question: "Feasibility Round 2 agent [agent.name] failed. Retry or abort?" })
    WAIT FOR operator decision

// BATCH 2: dispatch critic after Batch 1 completes
DISPATCH (use Agent tool, 1 call):

Agent("critic", {
  description: "Round 2: Challenge other agents' positions with explicit markers",
  prompt: "TASK_ID: {task_id}
MODE: FEASIBILITY_DEBATE_ROUND_2

RETRIEVE FROM HASIS (retrieve before proceeding):
  - feasibility_debate_r1_visionary       → key: feasibility_debate_r1_visionary
  - feasibility_debate_r1_systems_thinker → key: feasibility_debate_r1_systems_thinker

Keep your working context under 8,000 tokens; summarize retrieved content if needed.

This is Round 2 of the structured feasibility debate.
You will now see the other two agents' Round 1 positions.
You may NOT see your own Round 1 output.

Produce your ROUND 2 CHALLENGE:

1. CHALLENGE_RESPONSES:
   For each KEY_CLAIM from visionary and systems_thinker (respond to all of them):
   - AGENT: visionary | systems_thinker
   - CLAIM: [quote the claim]
   - MARKER: AGREE | DISAGREE | CONDITIONAL
   - RESPONSE: 1-2 sentences explaining your position
   - If CONDITIONAL: state the exact condition that would change CONDITIONAL to AGREE
   - If DISAGREE: is this a RESOLVABLE disagreement (more evidence could resolve it) or
     a PRINCIPLED disagreement (genuinely different values about what counts as feasible)?

2. KILL_SHOT_SUPPORT: for each adversarial kill shot from the adversarial report,
   do the other agents' Round 1 responses adequately address it?
   - KILL_SHOT: [quote]
   - VISIONARY_RESPONSE_QUALITY: ADEQUATE | PARTIAL | INADEQUATE | NOT_ADDRESSED
   - SYSTEMS_THINKER_RESPONSE_QUALITY: ADEQUATE | PARTIAL | INADEQUATE | NOT_ADDRESSED
   - MY_VERDICT: is this kill shot now dead, wounded, or still lethal?

3. SOFT_SPOT_ACKNOWLEDGED: from YOUR Round 1 weaknesses
   - SOFT_SPOT: [your original weakness]
   - HIT_BY: visionary | systems_thinker | neither
   - IMPACT: CHANGES_MY_ASSESSMENT | STRENGTHENS_MY_DOUBT | NO_IMPACT

4. ROUND_2_ASSESSMENT: ADVANCE | CONDITIONAL_ADVANCE | BLOCK
   - POSITION_CHANGE: YES | NO
   - If YES: what argument caused the change?

5. UNRESOLVED_WITH_VISIONARY: specific claims you and visionary cannot resolve
6. UNRESOLVED_WITH_SYSTEMS_THINKER: specific claims you and systems_thinker cannot resolve

Store output in Hasis:
  record_memory(session_id, 'feasibility_debate_r2_critic', [your output], scope='task', scope_id='{task_id}', agent_type='critic')

Return: stored confirmation + ROUND_2_ASSESSMENT + count of DISAGREE markers issued."
})
```

### Step 8: Collect Round 2 Challenges

```
WAIT FOR critic. TIMEOUT: 30 minutes.

IF critic returned internal_error OR critic timed_out:
  log_audit(session_id, "agent_retry", { stage: "3_r2", agent: "critic", attempt: 1 })
  REDISPATCH critic with identical prompt  // one retry only
  WAIT FOR critic. TIMEOUT: 30 minutes.
  IF critic still fails:
    log_audit(session_id, "agent_failure", { stage: "3_r2", agent: "critic", attempts: 2, error: error_message })
    queue_hitl("agent_failure_feasibility", { task_id, agent: "critic", error: error_message,
      question: "Feasibility Round 2 agent critic failed. Retry or abort?" })
    WAIT FOR operator decision

r2_visionary       = get_redesign_memory(session_id, "feasibility_debate_r2_visionary")
r2_systems_thinker = get_redesign_memory(session_id, "feasibility_debate_r2_systems_thinker")
r2_critic          = get_redesign_memory(session_id, "feasibility_debate_r2_critic")

// Extract Round 2 positions
r2_assessment_visionary       = extract(r2_visionary, "ROUND_2_ASSESSMENT")
r2_assessment_systems_thinker = extract(r2_systems_thinker, "ROUND_2_ASSESSMENT")
r2_assessment_critic          = extract(r2_critic, "ROUND_2_ASSESSMENT")

// Detect convergence signal
r2_unanimous = (r2_assessment_visionary == r2_assessment_systems_thinker == r2_assessment_critic)
r2_split = count_distinct([r2_assessment_visionary, r2_assessment_systems_thinker, r2_assessment_critic])

log_audit(session_id, "stage_3_debate_round_2_complete", {
  task_id: task_id,
  assessments: {
    visionary: r2_assessment_visionary,
    systems_thinker: r2_assessment_systems_thinker,
    critic: r2_assessment_critic
  },
  unanimous: r2_unanimous,
  distinct_positions: r2_split,
  timestamp: now()
})
```

### Step 9: Round 3 — Final Synthesis (Parallel)

```
// Each council member now sees ALL Round 1 and Round 2 outputs from all agents.
// They produce their FINAL POSITION with explicit AGREE/DISAGREE/CONDITIONAL
// on the unresolved disputes from Round 2.
// This is the last word from each agent before the verdict is issued.

// Staggered 2+2 to avoid parallel rate-limit collisions

// BATCH 1: dispatch visionary and systems_thinker
DISPATCH simultaneously (use Agent tool, 2 calls in one message):

Agent("visionary", {
  description: "Round 3: Final synthesis position with convergence markers",
  prompt: "TASK_ID: {task_id}
MODE: FEASIBILITY_DEBATE_ROUND_3_SYNTHESIS

RETRIEVE FROM HASIS (retrieve before proceeding):
  - feasibility_debate_r1_visionary       → key: feasibility_debate_r1_visionary
  - feasibility_debate_r1_systems_thinker → key: feasibility_debate_r1_systems_thinker
  - feasibility_debate_r1_critic          → key: feasibility_debate_r1_critic
  - feasibility_debate_r2_visionary       → key: feasibility_debate_r2_visionary
  - feasibility_debate_r2_systems_thinker → key: feasibility_debate_r2_systems_thinker
  - feasibility_debate_r2_critic          → key: feasibility_debate_r2_critic

Keep your working context under 8,000 tokens; summarize retrieved content if needed.

This is Round 3 — the final round. You have the complete debate transcript.
After this round, the Assessment Council will issue the FEASIBILITY_VERDICT.

Produce your ROUND 3 FINAL SYNTHESIS:

1. FINAL_ASSESSMENT: ADVANCE | CONDITIONAL_ADVANCE | BLOCK
   (Your definitive position after seeing the full debate)

2. CONVERGENCE_SIGNAL: FULL_CONSENSUS | CONSENSUS_WITH_DISSENT | SPLIT | DEADLOCK
   Your assessment of where the debate has landed across all three agents

3. RESOLVED_DISPUTES: claims from Round 2 that are now resolved
   - CLAIM + HOW_RESOLVED

4. UNRESOLVED_DISPUTES: claims that remain genuinely in dispute after 3 rounds
   For each:
   - CLAIM: [the disputed claim]
   - MY_FINAL_POSITION: AGREE | DISAGREE | CONDITIONAL
   - CRITICALITY: BLOCKING | IMPORTANT | MINOR
   - What the Assessment Council needs to adjudicate

5. MINIMUM_REQUIRED_CONDITIONS: if CONDITIONAL_ADVANCE or ADVANCE, list
   the minimum conditions that MUST hold for this concept to be worth designing
   (even if you vote ADVANCE — what would make you change to BLOCK?)

6. REFINED_CONCEPT_SUGGESTION: 1-2 specific modifications to the synthesis concept
   that would address the strongest objections from the debate

Store output in Hasis:
  record_memory(session_id, 'feasibility_debate_r3_visionary', [your output], scope='task', scope_id='{task_id}', agent_type='visionary')

Return: stored confirmation + FINAL_ASSESSMENT + CONVERGENCE_SIGNAL."
})

Agent("systems_thinker", {
  description: "Round 3: Final synthesis position with convergence markers",
  prompt: "TASK_ID: {task_id}
MODE: FEASIBILITY_DEBATE_ROUND_3_SYNTHESIS

RETRIEVE FROM HASIS (retrieve before proceeding):
  - feasibility_debate_r1_visionary       → key: feasibility_debate_r1_visionary
  - feasibility_debate_r1_systems_thinker → key: feasibility_debate_r1_systems_thinker
  - feasibility_debate_r1_critic          → key: feasibility_debate_r1_critic
  - feasibility_debate_r2_visionary       → key: feasibility_debate_r2_visionary
  - feasibility_debate_r2_systems_thinker → key: feasibility_debate_r2_systems_thinker
  - feasibility_debate_r2_critic          → key: feasibility_debate_r2_critic

Keep your working context under 8,000 tokens; summarize retrieved content if needed.

This is Round 3 — the final round. You have the complete debate transcript.

Produce your ROUND 3 FINAL SYNTHESIS:

1. FINAL_ASSESSMENT: ADVANCE | CONDITIONAL_ADVANCE | BLOCK

2. CONVERGENCE_SIGNAL: FULL_CONSENSUS | CONSENSUS_WITH_DISSENT | SPLIT | DEADLOCK

3. RESOLVED_DISPUTES: claims now resolved after 3 rounds
   - CLAIM + HOW_RESOLVED + RESOLUTION_MARKER: AGREE | AGREE_CONDITIONAL | AGREED_TO_DISAGREE

4. UNRESOLVED_DISPUTES: claims that remain in dispute
   For each:
   - CLAIM: [the disputed claim]
   - MY_FINAL_POSITION: AGREE | DISAGREE | CONDITIONAL
   - CRITICALITY: BLOCKING | IMPORTANT | MINOR
   - What the Assessment Council needs to adjudicate

5. ARCHITECTURAL_IMPLICATIONS: what do the unresolved disputes imply for the
   architecture that Stage 4 must address? Be specific — these become
   hard gates that the architecture_designer must resolve.

6. MINIMUM_REQUIRED_CONDITIONS: conditions that must hold for this concept
   to survive architectural design

Store output in Hasis:
  record_memory(session_id, 'feasibility_debate_r3_systems_thinker', [your output], scope='task', scope_id='{task_id}', agent_type='systems_thinker')

Return: stored confirmation + FINAL_ASSESSMENT + CONVERGENCE_SIGNAL."
})

WAIT FOR visionary and systems_thinker. TIMEOUT: 30 minutes each.

IF any agent returned internal_error OR agent timed_out:
  log_audit(session_id, "agent_retry", { stage: "3_r3", agent: agent.name, attempt: 1 })
  REDISPATCH agent with identical prompt  // one retry only
  WAIT FOR agent. TIMEOUT: 30 minutes.
  IF agent still fails:
    log_audit(session_id, "agent_failure", { stage: "3_r3", agent: agent.name, attempts: 2, error: error_message })
    queue_hitl("agent_failure_feasibility", { task_id, agent: agent.name, error: error_message,
      question: "Feasibility Round 3 agent [agent.name] failed. Retry or abort?" })
    WAIT FOR operator decision

// BATCH 2: dispatch critic after Batch 1 completes
DISPATCH (use Agent tool, 1 call):

Agent("critic", {
  description: "Round 3: Final synthesis position with convergence markers",
  prompt: "TASK_ID: {task_id}
MODE: FEASIBILITY_DEBATE_ROUND_3_SYNTHESIS

RETRIEVE FROM HASIS (retrieve before proceeding):
  - feasibility_debate_r1_visionary       → key: feasibility_debate_r1_visionary
  - feasibility_debate_r1_systems_thinker → key: feasibility_debate_r1_systems_thinker
  - feasibility_debate_r1_critic          → key: feasibility_debate_r1_critic
  - feasibility_debate_r2_visionary       → key: feasibility_debate_r2_visionary
  - feasibility_debate_r2_systems_thinker → key: feasibility_debate_r2_systems_thinker
  - feasibility_debate_r2_critic          → key: feasibility_debate_r2_critic

Keep your working context under 8,000 tokens; summarize retrieved content if needed.

This is Round 3 — the final round. You have the complete debate transcript.

Produce your ROUND 3 FINAL SYNTHESIS:

1. FINAL_ASSESSMENT: ADVANCE | CONDITIONAL_ADVANCE | BLOCK

2. CONVERGENCE_SIGNAL: FULL_CONSENSUS | CONSENSUS_WITH_DISSENT | SPLIT | DEADLOCK

3. KILL_SHOT_FINAL_STATUS: for each adversarial kill shot, final disposition
   after 3 rounds of debate:
   - KILL_SHOT: [quote]
   - DEBATE_OUTCOME: KILLED_BY_DEBATE | WOUNDED_BUT_ALIVE | STILL_LETHAL | TRANSFORMED
   - FINAL_MARKER: AGREE (kill shot is dead) | DISAGREE (kill shot is still valid)
     | CONDITIONAL (context-dependent)

4. UNRESOLVED_DISPUTES: claims that remain genuinely in dispute
   For each:
   - CLAIM: [the disputed claim]
   - MY_FINAL_POSITION: AGREE | DISAGREE | CONDITIONAL
   - CRITICALITY: BLOCKING | IMPORTANT | MINOR

5. MINIMUM_BLOCKING_CONDITIONS: conditions whose failure would change your
   vote to BLOCK even if you currently vote ADVANCE or CONDITIONAL_ADVANCE

6. DISSENT_RECORD: if your FINAL_ASSESSMENT differs from the apparent consensus,
   state your dissent explicitly for the Assessment Council record.
   - DISSENT: YES | NO
   - DISSENT_REASON: [if YES]
   - WHAT_WOULD_CHANGE_MY_DISSENT: [specific evidence or condition]

Store output in Hasis:
  record_memory(session_id, 'feasibility_debate_r3_critic', [your output], scope='task', scope_id='{task_id}', agent_type='critic')

Return: stored confirmation + FINAL_ASSESSMENT + CONVERGENCE_SIGNAL + DISSENT status."
})
```

### Step 10: Collect Round 3 Positions

```
WAIT FOR critic. TIMEOUT: 30 minutes.

IF critic returned internal_error OR critic timed_out:
  log_audit(session_id, "agent_retry", { stage: "3_r3", agent: "critic", attempt: 1 })
  REDISPATCH critic with identical prompt  // one retry only
  WAIT FOR critic. TIMEOUT: 30 minutes.
  IF critic still fails:
    log_audit(session_id, "agent_failure", { stage: "3_r3", agent: "critic", attempts: 2, error: error_message })
    queue_hitl("agent_failure_feasibility", { task_id, agent: "critic", error: error_message,
      question: "Feasibility Round 3 agent critic failed. Retry or abort?" })
    WAIT FOR operator decision

r3_visionary       = get_redesign_memory(session_id, "feasibility_debate_r3_visionary")
r3_systems_thinker = get_redesign_memory(session_id, "feasibility_debate_r3_systems_thinker")
r3_critic          = get_redesign_memory(session_id, "feasibility_debate_r3_critic")

// Build debate summary for assessment_council
final_positions = {
  visionary: extract(r3_visionary, "FINAL_ASSESSMENT"),
  systems_thinker: extract(r3_systems_thinker, "FINAL_ASSESSMENT"),
  critic: extract(r3_critic, "FINAL_ASSESSMENT")
}
convergence_signals = {
  visionary: extract(r3_visionary, "CONVERGENCE_SIGNAL"),
  systems_thinker: extract(r3_systems_thinker, "CONVERGENCE_SIGNAL"),
  critic: extract(r3_critic, "CONVERGENCE_SIGNAL")
}
unresolved_disputes = merge(
  extract(r3_visionary, "UNRESOLVED_DISPUTES"),
  extract(r3_systems_thinker, "UNRESOLVED_DISPUTES"),
  extract(r3_critic, "UNRESOLVED_DISPUTES")
)
dissent_record = extract(r3_critic, "DISSENT_RECORD")

log_audit(session_id, "stage_3_debate_round_3_complete", {
  task_id: task_id,
  final_positions: final_positions,
  convergence_signals: convergence_signals,
  unresolved_count: count(unresolved_disputes),
  dissent: (dissent_record.DISSENT == "YES"),
  timestamp: now()
})
```

---

## FEASIBILITY VERDICT

### Step 11: Dispatch Assessment Council — Feasibility Verdict

```
Agent("assessment_council", {
  description: "Issue FEASIBILITY_VERDICT from 3-round structured debate + all feasibility inputs",
  prompt: "TASK_ID: {task_id}
MODE: FEASIBILITY_VERDICT

RETRIEVE FROM HASIS (retrieve before proceeding):
  - cross_lane_synthesis              → key: cross_lane_synthesis
  - research_synthesis                → key: research_synthesis
  - assumption_validation             → key: assumption_validation
  - feasibility_sub_problem_analogies → key: feasibility_sub_problem_analogies
  - feasibility_adversarial_report    → key: feasibility_adversarial_report
  - feasibility_debate_r1_visionary       → key: feasibility_debate_r1_visionary
  - feasibility_debate_r1_systems_thinker → key: feasibility_debate_r1_systems_thinker
  - feasibility_debate_r1_critic          → key: feasibility_debate_r1_critic
  - feasibility_debate_r2_visionary       → key: feasibility_debate_r2_visionary
  - feasibility_debate_r2_systems_thinker → key: feasibility_debate_r2_systems_thinker
  - feasibility_debate_r2_critic          → key: feasibility_debate_r2_critic
  - feasibility_debate_r3_visionary       → key: feasibility_debate_r3_visionary
  - feasibility_debate_r3_systems_thinker → key: feasibility_debate_r3_systems_thinker
  - feasibility_debate_r3_critic          → key: feasibility_debate_r3_critic

Keep your working context under 8,000 tokens; summarize retrieved content if needed.

Inline context (small, critical items):
  FINAL_POSITIONS: {final_positions}
  CONVERGENCE_SIGNALS: {convergence_signals}
  UNRESOLVED_DISPUTES_AFTER_3_ROUNDS: {unresolved_disputes}
  DISSENT_RECORD: {dissent_record}

You are receiving the complete output of a 3-round structured Ideation Council debate
plus independent assessor reports. Your task is to issue the definitive FEASIBILITY_VERDICT.

MANDATORY:
1. Address EVERY adversarial kill shot individually — the debate has assigned each
   a status (KILLED_BY_DEBATE / WOUNDED / STILL_LETHAL). Confirm or override that status.
   Per kill shot: RESOLVED | PARTIALLY_RESOLVED | NOT_RESOLVED + your reasoning.

2. Address EVERY unresolved dispute from Round 3 — the council could not agree.
   You must adjudicate each one:
   - DISPUTE: [quote]
   - YOUR_RULING: RESOLVED_FOR_CONCEPT | RESOLVED_AGAINST_CONCEPT | BECOMES_HARD_GATE
   - RULING_BASIS: [why]

3. Address EVERY blocking contradiction from assumption validation.

4. If there is a dissent in the debate record — address it explicitly.
   Do not smooth over genuine disagreements.

Produce:
1. FEASIBILITY_VERDICT: ADVANCE | CONDITIONAL_ADVANCE | BLOCK
2. DEBATE_VERDICT_ALIGNMENT: CONFIRMED_CONSENSUS | OVERRODE_MINORITY | OVERRODE_MAJORITY | DEADLOCK_BROKEN
   (Did the debate consensus match your verdict, or did you have to override?)
3. HARD GATES (if CONDITIONAL_ADVANCE): specific conditions MUST be resolved before design
   Each gate: id (HG-001, HG-002...), condition_text, must_be_addressed_in (ARCHITECTURE | SPECIFICATION | BOTH)
4. MONITORING FLAGS: conditions to track through subsequent stages
   Each flag: id (FMF-001, FMF-002...), flag_text, first_review_stage
5. ADVERSARIAL_RESPONSES: per-kill-shot disposition (see above)
6. DISPUTE_RULINGS: per-unresolved-dispute adjudication (see above)
7. SCORES: novelty (0-5), technical_feasibility (0-5), risk (0-10)
8. RESIDUAL_RISKS: risks that remain after feasibility analysis, to be carried forward
9. RATIONALE: 2-3 paragraphs explaining the verdict, including debate alignment

CRITICAL: All blocking conditions and monitoring flags from this verdict
MUST be carried forward to ALL subsequent stages.

Store output in Hasis:
  record_memory(session_id, 'feasibility_verdict', [your output], scope='task', scope_id='{task_id}', agent_type='assessment_council')

Return: stored confirmation + FEASIBILITY_VERDICT + count of hard gates + DEBATE_VERDICT_ALIGNMENT."
})
```

### Step 12: Collect Verdict and Check for HITL

```
WAIT FOR assessment_council. TIMEOUT: 20 minutes.

IF assessment_council returned internal_error OR assessment_council timed_out:
  log_audit(session_id, "agent_retry", { stage: "3_verdict", agent: "assessment_council", attempt: 1 })
  REDISPATCH assessment_council with identical prompt  // one retry only
  WAIT FOR assessment_council. TIMEOUT: 20 minutes.
  IF assessment_council still fails:
    log_audit(session_id, "agent_failure", { stage: "3_verdict", agent: "assessment_council", attempts: 2, error: error_message })
    queue_hitl("agent_failure_feasibility", { task_id, agent: "assessment_council", error: error_message,
      question: "Feasibility verdict agent assessment_council failed. Retry or abort?" })
    WAIT FOR operator decision

feasibility_verdict = get_redesign_memory(session_id, "feasibility_verdict")

verdict      = extract(feasibility_verdict, "FEASIBILITY_VERDICT")
hard_gates   = extract(feasibility_verdict, "hard_gates")
monitoring_flags = extract(feasibility_verdict, "monitoring_flags")

log_audit(session_id, "stage_3_verdict_issued", {
  task_id: task_id,
  verdict: verdict,
  hard_gates_count: count(hard_gates),
  monitoring_flags_count: count(monitoring_flags),
  debate_alignment: extract(feasibility_verdict, "DEBATE_VERDICT_ALIGNMENT")
})

IF verdict == "BLOCK":
  record_chronicle(session_id, "stage_3_blocked", { task_id, reason: extract(feasibility_verdict, "rationale") })
  queue_hitl("feasibility_block", {
    task_id,
    verdict: feasibility_verdict,
    question: "FEASIBILITY_VERDICT: BLOCK. Review reasons. Options: Accept block (stop pipeline), Override (proceed anyway, documented), Pivot (revise concept)."
  })
  WAIT FOR operator decision

IF verdict == "ADVANCE":
  // No HITL needed for clean ADVANCE
  PROCEED to Step 13

IF verdict == "CONDITIONAL_ADVANCE":
  // HITL required for operator to review conditions
  queue_hitl("feasibility_conditions_review", {
    task_id,
    verdict: feasibility_verdict,
    hard_gates: hard_gates,
    question: "FEASIBILITY_VERDICT: CONDITIONAL_ADVANCE. " + count(hard_gates) + " hard gate(s) must be resolved before design. Review and approve conditions."
  })
  WAIT FOR operator decision
  record_hitl_decision(session_id, "feasibility_conditions_review", {
    decision: operator_decision,
    conditions_acknowledged: hard_gates,
    operator_id: current_user
  })
```

### Step 13: Log Completion and Advance

```
// Stage completion check before advancing
stage_check = validate_stage_completion(task_id, "feasibility")
IF NOT stage_check.passed:
  log_audit(session_id, "stage_validation_failed", {
    stage: "feasibility", missing_keys: stage_check.missing_keys,
    unresolved_p0: stage_check.unresolved_p0
  })
  queue_hitl("stage_validation_failure", {
    task_id, stage: "feasibility", check_result: stage_check,
    question: "Stage 'feasibility' validation failed. Missing: "
              + stage_check.missing_keys + ". Retry verdict step or abort?"
  })
  WAIT FOR operator decision (RETRY | ABORT)
  IF operator_decision == "ABORT": STOP

record_chronicle(session_id, "stage_3_complete", {
  task_id: task_id,
  feasibility_verdict: verdict,
  hard_gates: hard_gates,
  monitoring_flags: monitoring_flags,
  debate_rounds_completed: 3,
  timestamp: now()
})

log_audit(session_id, "feasibility_complete", {
  task_id: task_id,
  verdict: verdict,
  hard_gates_count: count(hard_gates),
  blocking_conditions_carried_forward: hard_gates,
  debate_rounds_completed: 3,
  timestamp: now()
})

update_invention(task_id, { stage: "4_design", feasibility_verdict: verdict })

REPORT:
  "Stage 3 Feasibility complete."
  "Debate: 3 rounds, {count(unresolved_disputes)} unresolved disputes adjudicated."
  "FEASIBILITY_VERDICT: {verdict}"
  "Hard gates: {count(hard_gates)} | Monitoring flags: {count(monitoring_flags)}"
  "All blocking conditions will be carried forward to Stage 4."
  "Proceeding to Stage 4: Design."

// Dispatch Chronicler — update pipeline state after Stage 3 Feasibility
Agent("chronicler", {
  description: "Update pipeline state after Stage 3 Feasibility Assessment completion",
  prompt: "MODE: POST_STAGE
TASK_ID: {task_id}
STAGE_COMPLETED: 3_feasibility

STAGE OUTPUTS (Hasis keys available):
  feasibility_sub_problem_analogies
  feasibility_adversarial_report
  feasibility_debate_context
  feasibility_debate_r1_visionary
  feasibility_debate_r1_systems_thinker
  feasibility_debate_r1_critic
  feasibility_debate_r2_visionary
  feasibility_debate_r2_systems_thinker
  feasibility_debate_r2_critic
  feasibility_debate_r3_visionary
  feasibility_debate_r3_systems_thinker
  feasibility_debate_r3_critic
  feasibility_verdict

Inline context (small, critical items):
  FEASIBILITY_VERDICT: {verdict}
  DEBATE_ALIGNMENT: {extract(feasibility_verdict, 'DEBATE_VERDICT_ALIGNMENT')}
  HARD_GATES_COUNT: {count(hard_gates)}
  MONITORING_FLAGS_COUNT: {count(monitoring_flags)}
  HARD_GATES: {hard_gates}
  UNRESOLVED_DISPUTES_ADJUDICATED: {count(unresolved_disputes)}
  DISSENT_RECORDED: {dissent_record.DISSENT == 'YES'}

NEXT STAGE: 4_design

Update SESSION_BRIEF (include feasibility verdict prominently — CONDITIONAL_ADVANCE or BLOCK states need clear flags; note debate convergence signal and any dissent), INVENTION_DASHBOARD (feasibility_verdict = {verdict}, debate_rounds = 3), DECISIONS_LOG (add ADR entry: FEASIBILITY_VERDICT — {verdict} with hard gates, monitoring flags, and DEBATE_VERDICT_ALIGNMENT), PATTERN_REGISTER (this is the richest stage for debate patterns — did consensus emerge early or late? What types of kill shots survived 3 rounds? Were there principled vs. resolvable disagreements? Did analogy breakdowns from the critic change the outcome? Record convergence/deadlock patterns.), TRIBUNAL_LOG (YES — this is the most deliberative stage: record full 3-round debate transcript summary with per-agent positions per round, convergence trajectory, and assessment council override if any). Prepare active_injection for stage 4_design: what architectural patterns from prior inventions addressed similar hard gates? What pre-mortem scenarios are common in this domain? Which unresolved disputes from the debate must the architecture explicitly address?"
})

WAIT FOR chronicler. TIMEOUT: 10 minutes.

IF chronicler returned internal_error OR chronicler timed_out:
  log_audit(session_id, "agent_retry", { stage: "3_closeout", agent: "chronicler", attempt: 1 })
  REDISPATCH chronicler with identical prompt  // one retry only
  WAIT FOR chronicler. TIMEOUT: 10 minutes.
  IF chronicler still fails:
    log_audit(session_id, "agent_failure", { stage: "3_closeout", agent: "chronicler", attempts: 2, error: error_message })
    queue_hitl("agent_failure_feasibility", { task_id, agent: "chronicler", error: error_message,
      question: "Feasibility chronicler failed. Retry or abort?" })
    WAIT FOR operator decision

chronicle_update = get_redesign_memory(session_id, "chronicle_update_3_feasibility")
active_injection = extract(chronicle_update, "active_injection_for_next_stage")

INVOKE atra-design with: {
  task_id,
  problem_statement,
  cross_lane_synthesis,
  research_synthesis,
  assumption_validation,
  feasibility_verdict,
  blocking_conditions: hard_gates,
  monitoring_flags: monitoring_flags,
  active_injection
}
```

---

## OUTPUT RULES

- Feasibility verdict must be stored before any HITL gate is queued
- Hard gates and monitoring flags must be extracted and passed forward explicitly
- If BLOCK: require explicit operator decision (override is allowed but documented)
- If CONDITIONAL_ADVANCE: HITL is mandatory before proceeding to design
- All 3 debate rounds must complete before assessment_council is dispatched
- Round 2 agents must NOT receive their own Round 1 output (anti-anchoring rule)
- Round 3 agents receive the complete Round 1 + Round 2 transcript from all agents
- Unresolved disputes from Round 3 become mandatory adjudication items for assessment_council

## GUARDRAILS

- DO NOT advance to design without feasibility_verdict in Hasis
- DO NOT proceed past a BLOCK verdict without operator override decision
- DO NOT proceed past CONDITIONAL_ADVANCE without operator review of conditions
- DO NOT skip the structured debate — the 4-round protocol is not optional
- DO NOT allow agents to see their own Round 1 output in Round 2 (anchoring prevention)
- DO NOT skip dispute adjudication — every unresolved Round 3 dispute must be ruled on
- Blocking conditions from this stage are MANDATORY context for all later agents

## HASIS TOOLS USED

- `get_redesign_memory` — load all context
- `record_memory` — store debate context and per-round outputs
- `log_audit` — stage events, per-round completion events
- `record_chronicle` — stage 3 completion
- `update_invention` — advance stage
- `queue_hitl` — conditional/block gates
- `record_hitl_decision` — operator decision record

## AGENTS DISPATCHED

**Independent Assessors (parallel, before debate):**
1. `domain_translator` — MODE: FEASIBILITY_SUB_PROBLEMS
2. `adversarial_analyst` — counter-report arguing for abandonment

**Ideation Council — 4-Round Structured Debate:**
4. `visionary` — Round 1: Independent position (parallel)
5. `systems_thinker` — Round 1: Independent position (parallel)
6. `critic` — Round 1: Independent position with analogy breakdown (parallel)
7. `visionary` — Round 2: Challenge with AGREE/DISAGREE/CONDITIONAL markers (parallel)
8. `systems_thinker` — Round 2: Challenge with AGREE/DISAGREE/CONDITIONAL markers (parallel)
9. `critic` — Round 2: Challenge with kill shot re-evaluation (parallel)
10. `visionary` — Round 3: Final synthesis position (parallel)
11. `systems_thinker` — Round 3: Final synthesis with architectural implications (parallel)
12. `critic` — Round 3: Final synthesis with dissent record (parallel)

**Verdict (sequential, after all debate rounds):**
13. `assessment_council` — MODE: FEASIBILITY_VERDICT — adjudicates unresolved disputes + issues verdict

---

**Skill Version:** 2.0
**Stage:** 3 — Feasibility Assessment (NEW STAGE)
**Pipeline:** 0.5 → 1 → 1.5 → [Gate 1] → 2 → 2.5 → **3** → [Conditional Gate] → 4 → 5 → 6
**Last Updated:** 2026-03-17

