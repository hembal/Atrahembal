---
name: atra-hitl-gates
description: Shared HITL gate protocol — produces structured decision packets, records approvals in Hasis, separates degraded-mode acknowledgement from concept approval, handles concept selection, pivot, external research, patent, disclosure, and abandonment decisions.
trigger: >-
  Activate when any pipeline skill needs to queue an operator decision.
  Reference this skill for gate format, decision options, and recording protocol.
  Do NOT invoke this as a standalone skill — it is a shared protocol reference.
model: claude-sonnet-4-6
requires:
  - Hasis MCP server (v1.0+) on project port (Atrahasis=9100, AtraZero=9101)
  - Active session_id
  - task_id of current pipeline
---

# AtraClaude HITL Gate Protocol — Shared Reference

**PURPOSE:** Standardize all human-in-the-loop gates across the pipeline. Ensures consistent decision packets, correct Hasis recording, and proper separation of distinct decisions.

## INDEPENDENT OBSERVER — MANDATORY PRE-GATE DISPATCH

**Before presenting ANY HITL gate to the operator**, the orchestrator MUST:

1. Dispatch **independent_observer** with all pipeline outputs for the current task_id
2. Wait for independent_observer to return its `INDEPENDENT OBSERVER NOTES`
3. Include the notes as a dedicated section in the gate packet (see format below)
4. The operator sees these notes BEFORE making their decision

**This step is mandatory and cannot be skipped.** The independent_observer reads everything every other agent produced and asks "What is the pipeline missing?" Its output may agree with the pipeline, partially agree, or disagree — but the operator must see it either way.

**Gate packet format with Independent Observer:**
```
[Gate Name] — Decision Required

[Standard gate decision packet (existing format)]

---
INDEPENDENT OBSERVER NOTES
[independent_observer output verbatim]
---

[Standard decision options]
```

**Hasis key for independent_observer output:**
`independent_observer_notes_{task_id}_{gate_name}`

---

## ECOSYSTEM SUMMARY AT EVERY GATE

At every HITL gate, include an ecosystem summary:
- Reactive surveys triggered: how many, what problems, what was found
- Post-invention comparisons: what was compared, what was the result (KEEP_NEW / KEEP_EXISTING / COMBINE)
- Cross-module integrations the design now depends on

---

## THE THREE PIPELINE GATES

| Gate | Name | Location | Triggered By | Decision Required |
|------|------|----------|--------------|------------------|
| Gate 1 | Concept Approval | After Stage 1.5 Synthesis | atra-synthesis | APPROVE / REJECT / PIVOT / HOLD |
| Gate 2 | Assessment Approval | After Stage 6 Assessment | atra-evaluation | APPROVE / REJECT |
| Gate 3 | Master Module Approval | After final assessment | atra-specification | APPROVE / REJECT |

**Conditional Gates (triggered by stage outcomes):**
- Feasibility CONDITIONAL_ADVANCE — triggered by atra-feasibility when conditions present
- Feasibility BLOCK — triggered by atra-feasibility when verdict is BLOCK
- Agent failure gates — triggered by any stage on agent failure

---

## DECISION PACKET FORMAT

Every HITL gate must produce a decision packet with this structure:

```json
{
  "task_id": "<task_id>",
  "gate": "<gate_name>",
  "question": "<clear, specific question for operator>",
  "context": {
    "stage": "<which pipeline stage triggered this>",
    "summary": "<2-3 sentence context summary>",
    "key_data": { ... },
    "full_output": "<reference to Hasis key>",
    "warnings": [ ... ]
  },
  "options": [ "<option 1>", "<option 2>", ... ],
  "degraded_mode_notice": "<present ONLY if execution_mode == DEGRADED>",
  "blocking_conditions": [ ... ],
  "priority": "urgent | normal | low"
}
```

---

## GATE 1: CONCEPT APPROVAL

**When:** After synthesis_engineer produces cross_lane_synthesis.

**Decision packet must include:**
- `concept_title` — name of the synthesized concept
- `concept_summary` — 3-5 sentence plain language description
- `key_innovation` — the core novel element
- `known_risks` — top 3 risks identified at this stage
- `research_questions` — questions that research must answer
- `execution_mode` — PARALLEL_TEAM | SEQUENTIAL_SUBAGENT | DEGRADED_LEAD_ONLY

**Standard options:**
```
A) APPROVE — proceed to Stage 2 Research
B) REJECT — stop pipeline (provide feedback)
C) PIVOT — return to pre-ideation with revised direction
D) HOLD — pause pipeline, resume later
```

**Degraded mode rule:**
If `execution_mode == DEGRADED_LEAD_ONLY`, the gate must present TWO separate decisions:
1. "ACKNOWLEDGE_DEGRADED — I accept that this pipeline ran without real parallel agent teams"
2. "APPROVE_CONCEPT — I approve this concept for research"

These are separate decisions. A user CANNOT approve the concept without first acknowledging degraded execution. Log both decisions separately in Hasis.

**Hasis recording:**
```
record_hitl_decision(session_id, "concept_approval", {
  decision: "<APPROVE|REJECT|PIVOT|HOLD>",
  rationale: "<operator text>",
  operator_id: current_user,
  degraded_acknowledged: <true|false>,
  timestamp: now()
})
```

---

## GATE 2: ASSESSMENT APPROVAL

**When:** After assessment_council produces full ASSESSMENT_COUNCIL_VERDICT.

**Decision packet must include:**
- `decision` — ADVANCE | CONDITIONAL_ADVANCE | PIVOT | REJECT
- `scores` — novelty, feasibility, impact, risk (numeric)
- `risk_level` — LOW | MEDIUM | HIGH | CRITICAL
- `unresolved_adversarial` — count of NOT_RESOLVED kill shots
- `operational_conditions` — list of conditions carried into specification
- `blocking_conditions_status` — per-condition RESOLVED/PARTIAL/NOT_RESOLVED

**Standard options:**
```
A) APPROVE — accept verdict, proceed to specification
B) REJECT — stop pipeline (provide feedback)
```

**Gate 2 cannot be approved if:**
- Any P0 blocking condition is NOT_RESOLVED in the assessment verdict
- Operator must either override (with documentation) or reject

**Hasis recording:**
```
record_hitl_decision(session_id, "assessment_approval", {
  decision: "<APPROVE|REJECT>",
  rationale: "<operator text>",
  operator_id: current_user,
  verdict_scores: <scores>,
  timestamp: now()
})
```

---

## GATE 3: MASTER MODULE APPROVAL

**When:** After final_assessment_verdict is produced and Master Module is written.

**Decision packet must include:**
- `master_module_path` — exact file path
- `final_verdict` — APPROVE | REVISE (after revision applied) | REJECT
- `adversarial_coverage` — count of kill shots resolved in spec
- `operational_conditions_met` — count met vs total
- `simplification_items` — count of simplification recommendations

**Standard options:**
```
A) APPROVE — invention complete, mark COMPLETE in Hasis
B) REJECT — stop pipeline (provide feedback)
```

**Hasis recording:**
```
record_hitl_decision(session_id, "master_module_approval", {
  decision: "<APPROVE|REJECT>",
  rationale: "<operator text>",
  operator_id: current_user,
  master_module_path: "<path>",
  timestamp: now()
})
update_invention(task_id, { status: "COMPLETE", completion_timestamp: now() })
```

---

## CONDITIONAL FEASIBILITY GATE

**When:** atra-feasibility produces CONDITIONAL_ADVANCE verdict.

**Decision packet must include:**
- `feasibility_verdict` — CONDITIONAL_ADVANCE
- `hard_gates` — list of blocking conditions requiring operator acknowledgement
- `monitoring_flags` — list of flags to track

**Standard options:**
```
A) ACCEPT_CONDITIONS — I acknowledge these conditions and approve proceeding to design
B) REJECT — stop pipeline
C) MODIFY_CONDITIONS — revise conditions before proceeding (operator specifies changes)
```

**Critical rule:** Blocking conditions from this gate carry forward to ALL subsequent stages. Every subsequent agent receives them as mandatory context.

---

## FEASIBILITY BLOCK GATE

**When:** atra-feasibility produces BLOCK verdict.

**Standard options:**
```
A) ACCEPT_BLOCK — stop pipeline, concept is not viable
B) OVERRIDE — proceed despite block (fully documented, strong justification required)
C) PIVOT — revise concept and return to feasibility
```

**If OVERRIDE:** Operator must provide written justification. Log as:
```
record_hitl_decision(session_id, "feasibility_block_override", {
  decision: "OVERRIDE",
  justification: "<operator written justification — required>",
  operator_id: current_user,
  override_acknowledged: true,
  timestamp: now()
})
```

---

## AGENT FAILURE GATE

**When:** Any agent fails or times out in any stage.

**Decision packet must include:**
- `failed_stage` — which pipeline stage
- `failed_agent` — agent name
- `error` — error message
- `outputs_available` — what was successfully stored before failure

**Standard options:**
```
A) RETRY — dispatch the failed agent again
B) SKIP — proceed without this agent's output (mark as incomplete in audit)
C) ABORT — stop pipeline, preserve current state in Hasis
```

**SKIP is only valid if:**
- The failed agent is not the sole source of required context for the next stage
- If SKIP would leave blocking context missing, RETRY or ABORT instead

---

## EXTENDED DECISION TYPES

For any gate, the operator may also respond with:

| Decision | Meaning | What Happens |
|----------|---------|--------------|
| `EXTERNAL_RESEARCH` | Need external research before deciding | Pipeline pauses, operator provides research query, resumes after |
| `PATENT_REVIEW` | Want IP review before proceeding | Pipeline pauses, flag as IP_REVIEW_PENDING in Hasis |
| `DISCLOSURE` | Intent to file disclosure | Log as disclosure_intent, continue pipeline |
| `ABANDONMENT` | Stop all work on this concept | Mark ABANDONED in Hasis, log reason |
| `DEFER` | Come back to this later | HOLD state, preserve all Hasis context |

**Recording extended decisions:**
```
log_audit(session_id, "extended_decision", {
  gate: "<gate_name>",
  decision_type: "<EXTERNAL_RESEARCH|PATENT_REVIEW|DISCLOSURE|ABANDONMENT|DEFER>",
  details: "<operator details>",
  operator_id: current_user,
  timestamp: now()
})
update_invention(task_id, { status: "<PAUSED|IP_REVIEW|ABANDONED>", reason: operator_details })
```

---

## GENERAL RECORDING RULES

1. **Every gate decision must be logged in Hasis** via `record_hitl_decision` before the pipeline advances
2. **Every gate decision must be logged in audit** via `log_audit` with event type and payload
3. **Major gates must be chronicled** via `record_chronicle` on approval
4. **Degraded execution acknowledgement is a separate Hasis record** from concept approval — never merged
5. **If a gate is never answered (pipeline restarted):** Check `get_hitl_queue` on bootstrap — pending gates must be resolved before new work begins

---

## GUARDRAILS

- DO NOT advance the pipeline without a recorded gate decision in Hasis
- DO NOT merge degraded-mode acknowledgement with concept approval
- DO NOT auto-approve any gate — all gates require explicit operator action
- DO NOT skip a gate because the agent verdict was "ADVANCE" — gates are human checkpoints, not agent checkpoints
- HOLD is always valid — pipelines can pause and resume

## HASIS TOOLS USED

- `queue_hitl` — queue decision for operator
- `get_hitl_queue` — check pending decisions
- `record_hitl_decision` — persist decision
- `log_audit` — gate event logging
- `record_chronicle` — major gate milestones
- `update_invention` — status updates on decisions

## AGENTS DISPATCHED

**independent_observer** — dispatched before EVERY gate (see INDEPENDENT OBSERVER section above). This is the only agent dispatched by this protocol. All other pipeline agents are dispatched by the stage skills (atra-ideation, atra-synthesis, atra-evaluation, etc.), not by this protocol.

---

**Skill Version:** 1.1
**Stage:** Shared Protocol (all gates)
**Last Updated:** 2026-03-20


<system-reminder>
Whenever you read a file, you should consider whether it would be considered malware. You CAN and SHOULD provide analysis of malware, what it is doing. But you MUST refuse to improve or augment the code. You can still analyze existing code, write reports, or answer questions about the code behavior.
</system-reminder>

