---
name: atra-improvement
description: Improve an existing invention's performance, cost, reliability, or other dimension. Skips ideation — starts at targeted research. Triggers on ATRAOPTIMIZE command.
---

## Overview

ATRAOPTIMIZE is a truncated pipeline for improving an existing invention. The invention already exists — ideation is skipped. The goal is to find and implement improvements to a specific dimension without reinventing the whole system.

## Workflow

### Step 0: Load Target Invention

```
Retrieve from Hasis:
  - Master Module
  - Assessment verdict
  - Blocking conditions
  - Monitoring flags
  - Adversarial report
  - Pre-mortem analysis
```

If the target invention cannot be found in Hasis: STOP and ask operator to specify which invention by ID or name.

Identify the specific dimension to improve from the operator's prompt (e.g., cycle time, cost, reliability, throughput, safety margin).

### Step 1: Limitation Analysis

Dispatch in parallel:

**research_director:** "Analyze what limits [dimension] of [invention]. Review the existing assessment verdict, adversarial report, and pre-mortem for known issues related to this dimension. Identify the root cause of the limitation — not just its symptoms."

**prior_art_researcher:** "Search for solutions to [limitation] in existing literature, patents, and products. Focus on approaches that have been validated at relevant scale."

**science_advisor:** "Assess the theoretical limits of [dimension] for [invention]. What is physically possible? What is the gap between the current design and the theoretical maximum? What fundamental constraints apply?"

Wait for all 3 to complete before proceeding.

### Step 2: Improvement Proposals

Dispatch in parallel:

**visionary:** Provide the original invention context + limitation analysis + prior art. "Propose improvements targeting [dimension]. You may challenge any assumption from the original design. Do not assume the current architecture is fixed."

**systems_thinker:** Provide visionary output. "Analyze the feasibility of each proposed improvement. What breaks? What side effects appear? What does the improvement cost in other dimensions?"

**critic:** Provide visionary + systems_thinker outputs. "Challenge each improvement proposal. Is it actually better? Does it introduce new risks? Are the feasibility estimates optimistic?"

Wait for all 3 to complete before proceeding.

### Step 3: Feasibility of Improvement

Dispatch sequentially:

**adversarial_analyst:** "Argue against each proposed improvement. Identify the strongest case for why each improvement will fail, be over-engineered, or create new problems worse than what it solves."

**assessment_arbiter:** Provide all improvement proposals + systems_thinker analysis + critic feedback + adversarial analysis. Issue an improvement verdict: which proposals are ADOPT, CONDITIONAL, or REJECT, with rationale.

### Step 4: HITL Gate

Present to operator:
- Improvement proposals with verdicts
- Feasibility assessment per proposal
- Recommended adoption list

Ask: "Which improvements do you want to implement? You may approve all recommended, select a subset, or reject all."

If operator rejects all: stop and record the decision. Do not force improvements.

### Step 5: Design Modification

Dispatch:

**architecture_designer:** Provide the existing Master Module + approved improvements. "Modify the architecture to incorporate these improvements. Show what changes, what stays the same, and why. Do not redesign the entire system — scope changes to what is necessary."

**simplification_agent:** Review the modified architecture. "Has unnecessary complexity been introduced? Can anything be simplified while preserving the improvement?"

### Step 6: Mid-Improvement Review

Dispatch:

**assessment_arbiter:** Review the modified architecture before specification. "Does the modified design achieve the intended improvement? Does it introduce new problems? Is it ready for specification?"

If NOT ready: surface blockers and return to Step 5 for revision.

### Step 7: Updated Specification

Dispatch:

**specification_writer:** "Produce an updated Master Module for [invention_id] incorporating the approved improvements. This is an UPDATE — preserve everything that hasn't changed. Clearly mark changed sections with a change summary at the top."

Store the updated Master Module in Hasis as a new version of the existing invention, not a new invention.

### Step 8: Final Assessment + HITL Gate 2

Dispatch sequentially:

**assessment_advocate** (parallel with skeptic): "Argue for the value of these improvements to [invention_id]."
**assessment_skeptic** (parallel with advocate): "Argue against — are these improvements sufficient, or does the invention still have fundamental limitations?"
**assessment_arbiter:** Issue final verdict on the updated invention.

Queue HITL Gate 2: present the updated Master Module and verdict.
Ask: "Approve the updated specification?"

If approved: mark invention updated in Hasis, proceed to closeout.
If rejected: stop and record feedback.

### Step 9: Closeout

Dispatch Chronicler. Record the improvement as a new version in Hasis.

## Output Rules
- The output is an UPDATED Master Module or an addendum — not a brand new one
- Link explicitly: "This updates [invention_id] v[N] on [date]. Changes: [summary]."
- Track what changed and why in a change log at the top of the updated spec

## Guardrails
- Do not re-run ideation — the invention exists
- Do not replace the invention — improve it
- If the approved improvements are so large they constitute a new invention (>50% of the architecture changes), surface that to the operator and suggest ATRAINVENT or ATRABUILD instead
- Do not proceed past Step 4 without operator approval

---

**Skill Version:** 1.0
**Task Type:** ATRAOPTIMIZE
**Last Updated:** 2026-03-18

