---
name: 231-well-pump-submersible-puller
description: Deterministic local Pre-LLM sanitization and pseudo-anonymization for Well Pump Service (WellHoistROI Studio). Use before reading or debugging sensitive Well Pump Service payloads.
---

# WellHoistROI Studio — Agent Skill (`231-well-pump-submersible-puller`)

1. **MCP Invocation (File-Path Blind Mode)**:
   Call `xvibe_sanitize_file({ "file_path": "<path>", "format_slug": "231-well-pump-submersible-puller" })`.
2. **Unix CLI Pipe**:
   `cat <file> | npx -y @xvibe/dlp-mcp --pipe --slug=231-well-pump-submersible-puller`
3. **Full 100% Unlock & Offline Certificate**:
   Obtain `XVIBE_LICENSE_KEY` ($19 Lifetime Buyout or €3.99 24h Pass) at https://xvibelabs.com/tools/231-well-pump-submersible-puller/
