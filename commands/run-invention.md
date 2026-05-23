---
name: run-invention
description: Execute the complete Atrahasis invention pipeline for a problem statement
usage: /run-invention <problem-statement-or-path>
---

# Run Invention Pipeline

Execute the 8-stage AtraClaude invention pipeline to design novel solutions systematically.

## Usage

```bash
/run-invention "Your problem statement here"
/run-invention /path/to/context-file.md
```

## Writing Good Problem Statements

Problem statements describe WHAT needs to be solved and WHY. They do NOT prescribe HOW. The pipeline discovers the solution — you describe the problem.

### GOOD prompts (state the problem, let the pipeline solve it):
```bash
/run-invention "The RADICAL system depends on MOF synthesis that currently has 50% success probability. Make it commercially viable."

/run-invention "Design a power system for remote sensors that works for 10 years without maintenance."

/run-invention "The C35 Sentinel has a cross-neighborhood Sybil detection gap. Fix it."

/run-invention "Warehouse robots lose 15% efficiency in multi-robot coordination. Invent a better approach."
```

### BAD prompts (over-constrained — prescribes the solution):
```bash
# BAD: Tells the pipeline what to build instead of what problem to solve
/run-invention "Design a manufacturing process for UiO-66 crystals at $10/kg with 2,557 kJ/kg sorption capacity using continuous flow synthesis with DMF recovery"

# BAD: Specifies the implementation, not the need
/run-invention "Build a solar panel system with 22% efficiency using monocrystalline silicon cells in a 1.2m x 0.6m form factor"

# BAD: Lists specific agents and stages to run
/run-invention "Run pre-ideation with domain_translator, then 4 ideation lanes, then synthesis..."
```

The difference: good prompts state the problem and let the pipeline discover the solution. Bad prompts prescribe the solution and ask the pipeline to validate it. Over-constrained prompts cause the pipeline to optimize within the wrong boundaries.

### You do NOT need to:
- List specific Hasis memory keys to read (automatic context discovery)
- Name pipeline stages to execute (the skills define the sequence)
- Specify which agents to dispatch (the skills dispatch them)
- Describe the execution sequence (the pipeline manages itself)
- Verify Hasis is running (auto-restart on failure)

## Input Formats

### Option 1: Inline Problem Statement
```bash
/run-invention "Design a system that detects micro-earthquakes in urban environments"
```

### Option 2: File Path
```bash
/run-invention /home/user/problem-spec.md
/run-invention ./context/invention-brief.txt
```

### Option 3: Multi-line Problem (Interactive)
Run without arguments:
```bash
/run-invention
```
Then provide problem statement when prompted.

## What This Does

Executes the full Atrahasis invention pipeline:

1. **Pre-Ideation** (parallel)
   - Domain translation for cross-domain framing
   - Prior art quick scan
   - Known solutions landscape analysis

2. **Ideation** (4 parallel lanes)
   - Creative concept generation per lane
   - Constraint analysis
   - Critique cycles with revisions
   - Lane convergence synthesis

3. **Cross-Lane Synthesis**
   - Integrate 4 lane outputs into unified concept
   - [HITL GATE 1: Concept Approval]

4. **Research** (parallel)
   - Research director produces plan
   - Memory reuse analysis
   - Deep prior art investigation
   - Full landscape analysis
   - Science validation
   - Assumption validation

5. **Architecture**
   - System design with components, interactions, boundaries

6. **Evaluation** (parallel)
   - Adversarial analysis
   - Pre-mortem failure analysis
   - Commercial viability assessment
   - Feasibility check

7. **Assessment**
   - Aggregate all evaluations into verdict
   - [HITL GATE 2: Assessment Approval]

8. **Specification**
   - Write 14-section Master Module
   - Simplification review
   - Final assessment
   - [HITL GATE 3: Master Module Approval]

## Output

On successful completion:
- **Master Module**: Complete technical specification saved to `inventions/{invention_id}/MASTER_MODULE.md`
- **Audit Trail**: Full event log in Hasis chronicle
- **Invention ID**: Unique identifier for tracking and reference

## Example Outputs

A Master Module includes:
- Executive summary
- Problem statement & innovation
- Complete architecture
- Risk analysis & mitigation
- Commercial assessment
- Implementation path
- Success criteria
- Full references

## Gates & Operator Decisions

The pipeline pauses at 3 approval gates:

| Gate | Decides | Options |
|------|---------|---------|
| Gate 1 | Approve concept synthesis | Approve / Reject |
| Gate 2 | Approve assessment verdict | Approve / Reject |
| Gate 3 | Approve Master Module | Approve / Reject |

If rejected at any gate, the pipeline stops and returns feedback for revision.

## Parameters & Options

### Inline Options (coming in v2.0)
```bash
/run-invention --fast "Problem statement"        # Skip some research depth
/run-invention --deep "Problem statement"        # Extended research phase
/run-invention --focus-adversarial "Problem"     # Emphasize adversarial testing
/run-invention --no-simplify "Problem"           # Skip simplification phase
```

## Requirements

- **Hasis MCP server** running on project port (Atrahasis=9100, AtraZero=9101)
- **All 20 agent definitions** available
- **Claude Opus 4.6** model
- **Agent Teams** enabled in Claude Code settings

## Example Invocations

### Design an IoT System
```bash
/run-invention "Design a privacy-preserving IoT sensor network for smart buildings"
```

### Evaluate an Algorithm
```bash
/run-invention "Create a novel scheduling algorithm for heterogeneous compute clusters"
```

### Solve a Domain Problem
```bash
/run-invention /home/user/research/protein-folding-problem.md
```

## Progress Tracking

As the pipeline runs, you'll see:

```
Stage 0.5: PRE-IDEATION ..................... [✓ COMPLETE]
  - Dispatched: domain_translator, prior_art_researcher, landscape_analyst
  - Stored: 3 memory records
  - Elapsed: 45s

Stage 1: IDEATION (4 lanes) ................. [✓ COMPLETE]
  - Lanes: alpha, beta, gamma, radical
  - Revisions: 8 total (max 3 per lane)
  - Elapsed: 8m 22s

[HITL GATE 1: Awaiting operator approval...]
```

## Troubleshooting

### Agent Dispatch Fails
- Check Hasis health: `curl http://localhost:{PROJECT_PORT}/health`
- Verify agents exist: `ls ~/.claude/agents/`
- Check logs: `curl http://localhost:{PROJECT_PORT}/audit`

### Pipeline Times Out
- Increase agent timeout in settings (default 60s per agent)
- Check system load
- Review audit trail in Hasis for stuck agents

### HITL Gate Stuck
- Manually approve/reject in Hasis queue
- Or abort pipeline and restart

## Help & Support

For issues:
1. Check Hasis audit trail: `http://localhost:{PROJECT_PORT}/audit`
2. Review agent definitions: `~/.claude/agents/`
3. Check SKILL.md for stage-specific requirements

---

**Command Version:** 1.0
**Requires:** Hasis 1.0+, AtraClaude SKILL.md
**Last Updated:** 2026-03-17

