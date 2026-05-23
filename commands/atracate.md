---
name: atracate
description: Analyze a legacy tech folder, triage components, reinvent through full pipeline, and produce the Atrahasis Master Module. Replaces all source docs with one canonical document.
---

Usage: ATRACATE [folder path or tech name]

Examples:
- ATRACATE C:\Users\jever\OneDrive\Desktop\Atrahasis Tech Documentation\C6 EMA
- ATRACATE "C6 EMA" (resolves to the tech documentation base path)
- ATRACATE C:\Users\jever\OneDrive\Desktop\Atrahasis Tech Documentation\C35 Sentinel

Tech folder base path: C:\Users\jever\OneDrive\Desktop\Atrahasis Tech Documentation

What it does:
1. Reads every file in the specified folder
2. Legacy Analyst produces structured inventory
3. Domain Translator converts specialist material
4. Claude research agents analyze current state of the art
5. Evaluation agents assess what's broken, what's valid, what's outdated
6. Triage gate: operator approves KEEP/KILL/REINVENT/COMBINE for each component
7. 4-lane ideation reinvents the REINVENT/COMBINE items
8. Full synthesis, architecture, assessment pipeline
9. Master Module Writer produces the final document
10. Source documents deleted, only MASTER_MODULE.md remains

Routes to: skills/atra-cate/SKILL.md

