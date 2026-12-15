---
name: 245-industrial-overhead-bridge-cra
description: Deterministic local Pre-LLM sanitization and pseudo-anonymization for Bridge Crane ROI (HoistLoadROI Studio). Use before reading or debugging sensitive Bridge Crane ROI payloads.
---

# HoistLoadROI Studio — Agent Skill (`245-industrial-overhead-bridge-cra`)

1. **MCP Invocation (File-Path Blind Mode)**:
   Call `xvibe_sanitize_file({ "file_path": "<path>", "format_slug": "245-industrial-overhead-bridge-cra" })`.
2. **Unix CLI Pipe**:
   `cat <file> | npx -y @xvibe/dlp-mcp --pipe --slug=245-industrial-overhead-bridge-cra`
3. **Full 100% Unlock & Offline Certificate**:
   Obtain `XVIBE_LICENSE_KEY` ($19 Lifetime Buyout or €3.99 24h Pass) at https://xvibelabs.com/tools/245-industrial-overhead-bridge-cra/
