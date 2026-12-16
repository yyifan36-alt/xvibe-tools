---
name: 248-bowling-alley-lane-oiling
description: Deterministic local Pre-LLM sanitization and pseudo-anonymization for Bowling Lane ROI (LaneOilROI Studio). Use before reading or debugging sensitive Bowling Lane ROI payloads.
---

# LaneOilROI Studio — Agent Skill (`248-bowling-alley-lane-oiling`)

1. **MCP Invocation (File-Path Blind Mode)**:
   Call `xvibe_sanitize_file({ "file_path": "<path>", "format_slug": "248-bowling-alley-lane-oiling" })`.
2. **Unix CLI Pipe**:
   `cat <file> | npx -y @xvibe/dlp-mcp --pipe --slug=248-bowling-alley-lane-oiling`
3. **Full 100% Unlock & Offline Certificate**:
   Obtain `XVIBE_LICENSE_KEY` ($19 Lifetime Buyout or €3.99 24h Pass) at https://xvibelabs.com/tools/248-bowling-alley-lane-oiling/
