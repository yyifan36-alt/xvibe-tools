---
name: 224-commercial-refrigeration-walk
description: Deterministic local Pre-LLM sanitization and pseudo-anonymization for Walk-In Refrigeration (ColdRackROI Studio). Use before reading or debugging sensitive Walk-In Refrigeration payloads.
---

# ColdRackROI Studio — Agent Skill (`224-commercial-refrigeration-walk`)

1. **MCP Invocation (File-Path Blind Mode)**:
   Call `xvibe_sanitize_file({ "file_path": "<path>", "format_slug": "224-commercial-refrigeration-walk" })`.
2. **Unix CLI Pipe**:
   `cat <file> | npx -y @xvibe/dlp-mcp --pipe --slug=224-commercial-refrigeration-walk`
3. **Full 100% Unlock & Offline Certificate**:
   Obtain `XVIBE_LICENSE_KEY` ($19 Lifetime Buyout or €3.99 24h Pass) at https://xvibelabs.com/tools/224-commercial-refrigeration-walk/
