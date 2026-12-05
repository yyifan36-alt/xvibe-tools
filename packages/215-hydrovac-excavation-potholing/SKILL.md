---
name: 215-hydrovac-excavation-potholing
description: Deterministic local Pre-LLM sanitization and pseudo-anonymization for Hydrovac Rig & Slurry ROI (Hydrovac Excavation Potholing). Use before reading or debugging sensitive Hydrovac Rig & Slurry ROI payloads.
---

# Hydrovac Excavation Potholing — Agent Skill (`215-hydrovac-excavation-potholing`)

1. **MCP Invocation (File-Path Blind Mode)**:
   Call `xvibe_sanitize_file({ "file_path": "<path>", "format_slug": "215-hydrovac-excavation-potholing" })`.
2. **Unix CLI Pipe**:
   `cat <file> | npx -y @xvibe/dlp-mcp --pipe --slug=215-hydrovac-excavation-potholing`
3. **Full 100% Unlock & Offline Certificate**:
   Obtain `XVIBE_LICENSE_KEY` ($19 Lifetime Buyout or €3.99 24h Pass) at https://xvibelabs.com/tools/215-hydrovac-excavation-potholing/
