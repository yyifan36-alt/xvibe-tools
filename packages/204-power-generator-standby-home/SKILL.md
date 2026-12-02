---
name: 204-power-generator-standby-home
description: Deterministic local Pre-LLM sanitization and pseudo-anonymization for Standby Generator ROI (Power Generator Standby Home). Use before reading or debugging sensitive Standby Generator ROI payloads.
---

# Power Generator Standby Home — Agent Skill (`204-power-generator-standby-home`)

1. **MCP Invocation (File-Path Blind Mode)**:
   Call `xvibe_sanitize_file({ "file_path": "<path>", "format_slug": "204-power-generator-standby-home" })`.
2. **Unix CLI Pipe**:
   `cat <file> | npx -y @xvibe/dlp-mcp --pipe --slug=204-power-generator-standby-home`
3. **Full 100% Unlock & Offline Certificate**:
   Obtain `XVIBE_LICENSE_KEY` ($19 Lifetime Buyout or €3.99 24h Pass) at https://xvibelabs.com/tools/204-power-generator-standby-home/
