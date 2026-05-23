# ATRARESEARCH

## Purpose

Pure research command. Dispatches Claude research agents to find patents, academic literature, commercial products, technical specifications, and news on a topic. Produces markdown research files in the project's research directory. No invention, no ideation, no assessment, no Hasis.

## Skill

Read `core/skills/atra-research-standalone/SKILL.md` and execute its pipeline.

---

## Usage

### Basic (operator assigns agents)

```
ATRARESEARCH: MFM-300(Al) cost engineering for AtraZero Gen2 platform.

Save all outputs to: projects/atrazero/research/mfm300-forge/

Research questions:
1. What is the current commercial price per kg for H4BPTC linker?
2. Has anyone demonstrated mechanochemical synthesis of MFM-300?
3. Are there cheaper alternative linkers that maintain MFM-300 topology?
4. Which aluminum precursors have been used for MFM-300(Al) synthesis?
5. Has any aluminum MOF been produced at pilot scale (>1 kg)?
6. Is the $8.50/kg cost target realistic?

Dispatch science_advisor for 1-3, commercial_researcher for 4-5, technical_researcher for 6. Then research_synthesizer to consolidate.
```

### Auto-Assignment (operator does NOT specify agents)

```
ATRARESEARCH: What is the state of macro-scale solid-state thermal switching?

Save all outputs to: projects/atrazero/research/macro-thermal-switch/
```

The orchestrator reads `core/skills/atra-research-standalone/SKILL.md` and assigns agents automatically based on question type. See the Agent Assignment Rules in the skill file.

### With Patent Chain (deep patent analysis)

```
ATRARESEARCH: Patent landscape and FTO analysis for MOF-based thermal compressors.

Save all outputs to: projects/atrazero/research/thermal-compressor-patents/

Research questions:
1. Search USPTO and web for all patents related to adsorption-based thermal compressors
2. Deep retrieve full claims for any blocking patents found in Q1
3. Analyze blocking risk and freedom-to-operate for AtraZero's ammonia + MFM-300(Al) approach
4. What is the academic state-of-art for solid-state thermal compression?

Dispatch patent_searcher for 1, uspto_deep_searcher for 2, patent_analyzer for 3 (must read findings from 1 and 2 first), academic_researcher for 4. Then research_synthesizer to consolidate.
```

---

## Agent Roster

### Pro Agents (deep reasoning — shared quota pool)

| Agent | Specialization | Use When |
|-------|---------------|----------|
| science_advisor | Physics, chemistry, material science, mechanism validation | "Is this thermodynamically feasible?", "What is the isosteric heat?" |
| patent_analyzer | Claim interpretation, FTO, novelty, blocking risk | "Analyze these patents for blocking risk" (needs search results first) |
| research_synthesizer_Claude | Consolidate all findings into executive summary | ALWAYS last. Reads all other agent outputs. Never gets individual questions. |

### Pro Agents (retrieval — Pro pool)

| Agent | Specialization | Use When |
|-------|---------------|----------|
| prior_art_researcher | Broad search: patents + papers + products | "What exists for X?", "Find prior art on Y" |
| patent_searcher | USPTO and web patent search | "Find patents on X" |
| uspto_deep_searcher | Full patent text, claims, family retrieval | "Get full claims for patent US12345678" |
| academic_researcher | Literature review, paper search | "Published papers on X?", "Who researches Y?" |
| landscape_analyst | Market mapping, competitive landscape | "Map the competitive landscape for X" |
| commercial_researcher | Products, companies, pricing | "Who makes X?", "What does X cost?" |
| technical_researcher | Datasheets, specs, material properties | "316L fatigue data at 200°C", "Ammonia vapor pressure table" |
| news_researcher | Recent news, press releases, funding | "Recent funding in MOF startups" |
| web_scraper | Content extraction from specific URLs | "Scrape this URL for data" |

---

## Dispatch Order

Agents dispatch in this order to optimize quota usage:

```
PHASE 1: Pro agents (Pro pool, 30s cooldown between each)
PHASE 2: Pro agents (shared quota pool, 45s cooldown between each)
PHASE 3: research_synthesizer_Claude (always last, reads all files)
```

### Patent Chain (when deep patent analysis is requested)

Patents require a sequential chain — find first, then analyze:
```
1. patent_searcher ? finds patents (pro)
2. uspto_deep_searcher ? retrieves full claims (pro, optional)
3. patent_analyzer ? analyzes findings from steps 1-2 (pro)
```

NEVER dispatch patent_analyzer without first running patent_searcher or prior_art_researcher.

---

## Package Sizes

| Type | Agents | Questions | Duration |
|------|--------|-----------|----------|
| Quick | 1 researcher + synthesizer | 2-3 | 10-15 min |
| Standard | 2-3 researchers + synthesizer | 4-6 | 20-30 min |
| Comprehensive | 4-5 researchers + patent chain + synthesizer | 8-10 | 40-60 min |

Do not dispatch more than 6 research agents (excluding synthesizer) per package. If more than 10 questions, split into two packages.

---

## Output

Research folder at: `projects/{project}/research/{topic_slug}/`

One file per dispatched agent:
```
research_findings_science_advisor.md
research_findings_technical_researcher.md
research_findings_prior_art_researcher.md
research_findings_research_synthesizer_Claude.md
```

Every file follows this format:
```markdown
# Research: {Topic}
## Agent: {agent_name}
## Date: {YYYY-MM-DD}
## Query: {the specific questions this agent was asked}

## Key Findings
{Numbered findings, every claim with a citation}

## Sources
{Full citations: author, title, journal/site, date, URL or DOI}

## Confidence Assessment
{HIGH / MEDIUM / LOW per finding with reasoning}

## Open Questions
{What couldn't be answered}

## Relevance to AtraZero / Atrahasis
{How findings connect to the project}
```

---

## How Claude Uses the Output

When Claude's ATRAINVENT pipeline reaches Stage 2 Research, the operator's prompt includes:
```
Pre-completed research exists. Read ALL files in:
projects/atrazero/research/{topic}/
Skip Stage 2 for topics already covered. Use Stage 2 only for gap-filling.
```

Claude reads the markdown files from disk. The filesystem is the interface between Claude research and Claude invention. Claude never talks to Claude directly.

---

## Running Parallel Packages

Claude CLI and Antigravity have Pro pools. Run two packages simultaneously:

```
Terminal A (Claude CLI):     ATRARESEARCH Package 1 ? projects/atrazero/research/{topic-a}/
Terminal B (Antigravity):    ATRARESEARCH Package 2 ? projects/atrazero/research/{topic-b}/
```

Double throughput. No conflicts — different directories, different quota pools.

When using Antigravity, select Claude 3 Flash as the orchestrator model in the UI.

