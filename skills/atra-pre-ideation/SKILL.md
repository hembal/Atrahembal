---
name: atra-pre-ideation
description: Stage 0.5 — Run 3 parallel pre-ideation agents (domain_translator, prior_art_researcher, landscape_analyst) to produce framing analogies, prior art scan, and competitive landscape before ideation begins.
trigger: >-
  Activate at pipeline start after task routing confirms FULL_PIPELINE.
  Also activate directly when user says: start pre-ideation, run stage 0.5,
  begin invention pipeline.
model: claude-opus-4-6
team: true
requires:
  - Hasis MCP server (v1.0+) on project port (Atrahasis=9100, AtraZero=9101)
  - task_id from atra-task-routing
  - problem_statement confirmed
---

# AtraClaude Stage 0.5: Pre-Ideation

**PURPOSE:** Produce framing analogies, prior art quick scan, and competitive landscape in parallel before ideation begins.

---

## WORKFLOW

### Step 0a: Dispatch Chronicler for Active Injection

Dispatch chronicler in PRE_STAGE mode to produce ACTIVE_INJECTION packet. This packet is included in the context of ALL pre-ideation agents and ALL ideation lane agents. The chronicler searches PHYSICS.md, PATTERN_REGISTER, and completed products for anti-patterns, prior HITL decisions, validated mechanisms, and binding physics.

### Step 0b: Check Blocking Conditions

```
// Check for unresolved P0 blocking conditions before proceeding
blocking = get_blocking_conditions(task_id, status="OPEN")
flags    = get_monitoring_flags(task_id, status="OPEN")

IF blocking.has_blocking_p0:
  STOP — "P0 blocking condition unresolved from "
         + blocking.p0_blocking[0].source_stage + ": "
         + blocking.p0_blocking[0].condition_text
         + ". Resolve via update_condition_status() before this stage."

IF flags.open_count > 0:
  log_audit(session_id, "open_monitoring_flags", {
    task_id, count: flags.open_count,
    flag_texts: flags.flags.map(f => f.flag_text)
  })
```

### Step 1: Initialize Pipeline State

```
1. session_id = register_session({
     provider: "claude_code",
     agent_type: "pipeline_orchestrator",
     agent_id: "pre_ideation_" + task_id
   })

2. create_invention(task_id, {
     title: problem_statement,
     stage: "0.5_pre_ideation",
     status: "ACTIVE"
   })

3. update_task_status(session_id, task_id, "in_progress")

4. log_audit(session_id, "stage_0_5_start", {
     task_id: task_id,
     problem: problem_statement,
     timestamp: now()
   })
```

### Step 1.5: MANDATORY Internal Product Mechanism Search (GraphRAG + Hasis RAG)

Before dispatching any external research, search ALL completed products in the platform for transferable mechanisms. This is not optional — it is the highest-value research input. GraphRAG is the FIRST search tool.

```
// 1. Identify the PROBLEM CLASS from the problem statement
//    "Move heat" = heat_transport, "Separate X from Y" = separation, etc.
problem_class = classify_problem(problem_statement)  // one of: heat_transport, separation, flow_control, energy_storage, sensing, switching, structural

// 1a. GraphRAG PORTFOLIO QUERY (MANDATORY — run BEFORE any LIKE search)
//     This returns the full mechanism landscape for the problem class.
mechanism_portfolio = query_graph(query_type="mechanism_portfolio")

//     Extract the relevant class from the portfolio results
relevant_class = mechanism_portfolio.classes[problem_class]
//     relevant_class.mechanisms = list of all mechanisms in this class
//     relevant_class.modules = list of all modules with mechanisms in this class

// 1b. GraphRAG ENTITY SEARCH — search for key terms from the problem statement
//     Extract 3-5 domain keywords and search each
FOR EACH keyword IN extract_keywords(problem_statement):
  graph_results = search_graph(query=keyword)
  FOR EACH entity IN graph_results.results:
    IF entity.module_count >= 2:
      // Cross-module entity — high-value transfer candidate
      entity_detail = traverse_graph(entity=entity.name, depth=2)
      // Record all connected mechanisms, materials, constraints

// 1c. GraphRAG CONSTRAINT SEARCH — find binding constraints for the problem domain
constraint_results = query_graph(query_type="cross_module_entities", min_modules=2, entity_type="constraint")
// These are constraints that span multiple products — likely to apply to the new invention

// 1d. GraphRAG FAILURE MODE SEARCH — pre-load known cross-portfolio risks
failure_clusters = query_graph(query_type="shared_failure_modes", min_modules=3)
// Pass these to ideation lanes as MANDATORY risk awareness context

// 2. THEN search via LIKE for full-text detail on modules identified by graph
internal_mechanisms = search_redesign_memory(query=problem_class)

// 3. For each result, check: does this product solve the same CLASS of problem at ANY scale?
transferable_mechanisms = []
FOR EACH result IN internal_mechanisms:
  IF result.solves_problem_class(problem_class):
    transferable_mechanisms.append({
      source_product: result.invention_id,
      mechanism: result.core_mechanism,
      scale: result.operating_scale,
      path: result.master_module_path,
      transfer_notes: "Evaluate whether this mechanism applies at " + target_scale
    })

// 4. Store for downstream agents
record_memory(session_id, 'internal_mechanism_transfers', transferable_mechanisms,
              scope='task', scope_id=task_id, agent_type='orchestrator')

log_audit(session_id, "internal_mechanism_search", {
  task_id: task_id,
  problem_class: problem_class,
  mechanisms_found: count(transferable_mechanisms),
  source_products: transferable_mechanisms.map(m => m.source_product)
})
```

Pass `internal_mechanism_transfers` to ALL ideation lanes as mandatory context. At least ONE lane concept must evaluate an internal mechanism transfer if any were found.

### Step 2: Dispatch 3 Agents in Parallel

```
DISPATCH simultaneously (use Agent tool, 3 calls in one message):

Agent("domain_translator", {
  description: "Generate cross-domain framing analogies",
  prompt: "TASK_ID: {task_id}

RETRIEVE FROM HASIS:
  - 'problem_statement' → problem context

Note: Keep your working context under 8,000 tokens; summarize retrieved content if needed.

MODE: PRE_IDEATION_FRAMING

Your task: Generate 3-5 cross-domain framing analogies for this problem.

For each analogy:
- Source domain and phenomenon
- Structural parallel to the target problem
- Transfer mechanism breakdown
- Design insight this analogy suggests
- Why this domain is relevant (not superficial)

Avoid: obvious analogies, same-domain examples, forced mappings.
Prioritize: domains far from the problem space that reveal structural truths.

Store output in Hasis:
  record_memory(session_id, 'stage_0_5_analogies', [your output], scope='task', scope_id='{task_id}', agent_type='domain_translator')

Return: stored confirmation + brief summary."
})

Agent("prior_art_researcher", {
  description: "Quick scan for patents, papers, existing solutions",
  prompt: "TASK_ID: {task_id}

RETRIEVE FROM HASIS:
  - 'problem_statement' → problem context

Note: Keep your working context under 8,000 tokens; summarize retrieved content if needed.

MODE: QUICK_SCAN

Your task: Identify 3-5 key prior art references most relevant to this problem.

For each reference:
- Title, source type (patent/paper/product/open-source), approximate date
- What it solves and how
- Relevance to this problem
- Key limitation or gap

Also identify:
- Closest known analogue (existing solution that addresses same problem differently)
- Most relevant patent family (if any)
- Key academic group working in this space

Store output in Hasis:
  record_memory(session_id, 'stage_0_5_prior_art', [your output], scope='task', scope_id='{task_id}', agent_type='prior_art_researcher')

Return: stored confirmation + brief summary."
})

Agent("landscape_analyst", {
  description: "Competitive and technology landscape scan",
  prompt: "TASK_ID: {task_id}

RETRIEVE FROM HASIS:
  - 'problem_statement' → problem context

Note: Keep your working context under 8,000 tokens; summarize retrieved content if needed.

MODE: QUICK_SCAN

Your task: Map the competitive and technology landscape for this problem domain.

Cover:
- Major players (companies, labs, startups) working on similar problems
- Technology readiness levels of existing approaches
- Market gaps this invention could fill
- Adoption barriers and enablers
- Emerging trends that favor or threaten this approach

Store output in Hasis:
  record_memory(session_id, 'stage_0_5_landscape', [your output], scope='task', scope_id='{task_id}', agent_type='landscape_analyst')

Return: stored confirmation + brief summary."
})

WAIT FOR all 3 agents. TIMEOUT: 15 minutes each.
```

### Step 3: Collect and Verify Outputs

```
// Verify all 3 agents produced output
analogies = search_redesign_memory(query="stage_0_5_analogies")
prior_art = search_redesign_memory(query="stage_0_5_prior_art")
landscape = search_redesign_memory(query="stage_0_5_landscape")

IF any missing:
  log_audit(session_id, "pre_ideation_agent_failure", {
    task_id: task_id,
    missing: [list of missing outputs]
  })
  // Retry failed agent once, then proceed with available outputs
```

### Step 4: Compose Pre-Ideation Brief

```
// Combine all outputs into a single pre-ideation brief
pre_ideation_brief = {
  task_id: task_id,
  problem_statement: problem_statement,
  internal_mechanisms: transferable_mechanisms,
  graphrag_portfolio: mechanism_portfolio,
  graphrag_failure_clusters: failure_clusters,
  analogies: analogies,
  prior_art: prior_art,
  landscape: landscape
}

record_memory(session_id, 'pre_ideation_brief', pre_ideation_brief,
              scope='task', scope_id=task_id, agent_type='orchestrator')

update_invention(task_id, { stage: "0.5_complete" })

log_audit(session_id, "stage_0_5_complete", {
  task_id: task_id,
  mechanisms_found: count(transferable_mechanisms),
  analogies_count: count(analogies),
  prior_art_count: count(prior_art),
  timestamp: now()
})
```

### Step 5: Advance to Ideation

```
// Pre-ideation complete — advance to Stage 1 (Ideation)
// The pre_ideation_brief is passed to all 4 ideation lanes as context
// Execute: core/skills/atra-ideation/SKILL.md
```

