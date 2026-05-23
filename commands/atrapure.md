---
name: ATRAPURE
description: Convert Atrahasis infrastructure modules to AAPL-native execution. Full pipeline with 12 specialized agents, 5 phases, 14 stages, 4 HITL gates.
---

Usage: ATRAPURE <module name or folder path>

Examples:
- ATRAPURE "C7 RIF"
- ATRAPURE C:\Users\jever\OneDrive\Desktop\Atrahasis Tech Documentation\C23 SCR

What it does:
Converts an existing Atrahasis module from its current execution model to full AAPL-native execution. This is not a reinvention — it is a translation. The module's architecture, invariants, and decisions are preserved. Only the execution substrate changes: leased cognition is removed, AAPL replaces all external model calls, and sovereign execution contracts are established.

Pipeline: 5 phases, 14 stages, 4 HITL gates
- Phase 1: Inventory — catalog all external model dependencies and leased cognition touchpoints
- Phase 2: Mapping — map each dependency to AAPL-native equivalent
- Phase 3: Contract — establish sovereign execution contracts for each converted component
- Phase 4: Integration — verify AAPL contracts integrate with dependent modules
- Phase 5: Verification — confirm no leased cognition remains; produce updated Master Module

Agents: 12 specialized agents including legacy_analyst, architecture_designer, adversarial_analyst, science_advisor, specification_writer, and 7 ATRAPURE-specific conversion agents

