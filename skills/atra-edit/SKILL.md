---
name: atra-edit
description: Modify an existing specification without running the full invention pipeline. Triggers on ATRAEDIT command.
---

## Overview

ATRAEDIT makes targeted changes to an existing specification. It is NOT a full pipeline run — there is no ideation, no new invention, no assessment debate. The goal is to make a specific, well-scoped change to something that already exists.

If the change is too large (requires ideation, changes the invention's core concept, or affects >30% of the specification), surface that and recommend ATRAINVENT or ATRAOPTIMIZE instead.

## Workflow

### Step 0: Load Target Specification

```
Retrieve from Hasis:
  - Target specification (Master Module or named artifact)
  - All related specifications (anything the target spec references or that references it)
  - Assessment verdict for the target invention
```

If the target specification cannot be found in Hasis: STOP and ask operator to specify which invention or artifact by ID or name.

Parse the operator's edit request: what specifically needs to change, and in which section?

### Step 1: Targeted Research

If the change has technical content that needs validation, dispatch:

**prior_art_researcher:** "Research specifically: [the change being made]. Are there established approaches, known failure modes, or relevant prior art that should inform this edit?"

**science_advisor:** "Assess feasibility of [the specific modification]. Is this change technically sound? Does it introduce new risks or constraints?"

If the change is purely editorial (wording, formatting, correction of obvious error): skip Step 1.

### Step 2: Specification Update

Dispatch:

**specification_writer** in EDIT MODE: "Modify [target specification] to incorporate [edit request]. You are in EDIT MODE — do NOT rewrite sections that aren't being changed. Track what changed: for each modification, show BEFORE and AFTER text. Preserve everything that isn't being changed, including formatting, section numbering, and cross-references."

The specification_writer must produce:
- A change log listing every modification
- The updated specification with changes clearly marked
- A list of cross-references that may be affected by this change

### Step 3: Consistency Validation

Check the updated specification against related specifications in Hasis:
- Do the changes conflict with anything the related specs say?
- Are any cross-references now broken?
- Does any other invention depend on the section that was changed?

If conflicts or broken references are found: surface them to the operator before proceeding.

### Step 4: HITL Gate

Queue HITL gate presenting:
- Change log (what was modified, section by section)
- Why each change was made
- Impact on related specifications (if any)
- Any consistency issues found

Ask: "Approve these edits?"

If approved: proceed to closeout.
If rejected: stop and record feedback.

### Step 5: Closeout

Dispatch Chronicler. Record the edit as a decision (ADR) in Hasis. Update the invention's version in Hasis.

## Output Rules
- Every modification must appear in the change log — no silent changes
- The updated specification must be stored as the new canonical version in Hasis
- Related specification conflicts must be surfaced, not silently resolved

## Guardrails
- Do not convert a small edit into a full pipeline run
- If the edit requires ideation (the change is to the core invention concept), stop and recommend ATRAINVENT or ATRAOPTIMIZE
- If the edit affects >30% of the specification, stop and recommend ATRAOPTIMIZE
- Preserve everything that isn't being changed
- Do not proceed past Step 4 without operator approval

---

**Skill Version:** 1.0
**Task Type:** ATRAEDIT
**Last Updated:** 2026-03-18

