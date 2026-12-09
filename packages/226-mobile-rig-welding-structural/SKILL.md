---
name: 226-mobile-rig-welding-structural
description: Deterministic local Pre-LLM sanitization and pseudo-anonymization for Mobile Rig Welding (RigWeldROI Studio). Use before reading or debugging sensitive Mobile Rig Welding payloads.
---

# RigWeldROI Studio — Agent Skill (`226-mobile-rig-welding-structural`)

1. **MCP Invocation (File-Path Blind Mode)**:
   Call `xvibe_sanitize_file({ "file_path": "<path>", "format_slug": "226-mobile-rig-welding-structural" })`.
2. **Unix CLI Pipe**:
   `cat <file> | npx -y @xvibe/dlp-mcp --pipe --slug=226-mobile-rig-welding-structural`
3. **Full 100% Unlock & Offline Certificate**:
   Obtain `XVIBE_LICENSE_KEY` ($19 Lifetime Buyout or €3.99 24h Pass) at https://xvibelabs.com/tools/226-mobile-rig-welding-structural/
