---
name: 255-compressed-air-leak-audit
description: Deterministic local Pre-LLM sanitization and pseudo-anonymization for Air Leak Audit ROI (CfmLeakROI Studio). Use before reading or debugging sensitive Air Leak Audit ROI payloads.
---

# CfmLeakROI Studio — Agent Skill (`255-compressed-air-leak-audit`)

1. **MCP Invocation (File-Path Blind Mode)**:
   Call `xvibe_sanitize_file({ "file_path": "<path>", "format_slug": "255-compressed-air-leak-audit" })`.
2. **Unix CLI Pipe**:
   `cat <file> | npx -y @xvibe/dlp-mcp --pipe --slug=255-compressed-air-leak-audit`
3. **Full 100% Unlock & Offline Certificate**:
   Obtain `XVIBE_LICENSE_KEY` ($19 Lifetime Buyout or €3.99 24h Pass) at https://xvibelabs.com/tools/255-compressed-air-leak-audit/
