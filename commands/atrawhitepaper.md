---
name: ATRAWHITEPAPER
description: Generate professional white paper from completed Master Module. 12-20 pages, no component IDs, tailored to audience.
---

Usage: ATRAWHITEPAPER <invention name or Master Module path> [--audience <technical|executive|public>]

Examples:
- ATRAWHITEPAPER "Tidal Noosphere"
- ATRAWHITEPAPER C:\Users\jever\OneDrive\Desktop\Atrahasis Tech Documentation\C3 Noosphere\MASTER_MODULE.md
- ATRAWHITEPAPER "C8 Settlement Plane" --audience executive

What it does:
1. Reads the specified Master Module
2. Strips all internal component IDs (C-xxx, T-xxx, MF-xxx, OC-xxx)
3. Translates technical specification language into readable prose
4. Produces a 12-20 page white paper tailored to the specified audience
5. Outputs to the invention folder as WHITEPAPER.md

Audience modes:
- technical (default): full technical depth, architecture diagrams described, implementation details preserved
- executive: strategic framing, capability focus, cost and timeline language minimized
- public: accessible language, analogies, no jargon

