---
name: 228-industrial-sandblasting-abrasi
description: Deterministic local Pre-LLM sanitization and pseudo-anonymization for Industrial Blasting (BlastPotROI Studio). Use before reading or debugging sensitive Industrial Blasting payloads.
---

# BlastPotROI Studio — Agent Skill (`228-industrial-sandblasting-abrasi`)

1. **MCP Invocation (File-Path Blind Mode)**:
   Call `xvibe_sanitize_file({ "file_path": "<path>", "format_slug": "228-industrial-sandblasting-abrasi" })`.
2. **Unix CLI Pipe**:
   `cat <file> | npx -y @xvibe/dlp-mcp --pipe --slug=228-industrial-sandblasting-abrasi`
3. **Full 100% Unlock & Offline Certificate**:
   Obtain `XVIBE_LICENSE_KEY` ($19 Lifetime Buyout or €3.99 24h Pass) at https://xvibelabs.com/tools/228-industrial-sandblasting-abrasi/
