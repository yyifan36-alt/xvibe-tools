---
name: 230-chain-link-fence-galvanized
description: Deterministic local Pre-LLM sanitization and pseudo-anonymization for Chain Link Fencing (FencePostROI Studio). Use before reading or debugging sensitive Chain Link Fencing payloads.
---

# FencePostROI Studio — Agent Skill (`230-chain-link-fence-galvanized`)

1. **MCP Invocation (File-Path Blind Mode)**:
   Call `xvibe_sanitize_file({ "file_path": "<path>", "format_slug": "230-chain-link-fence-galvanized" })`.
2. **Unix CLI Pipe**:
   `cat <file> | npx -y @xvibe/dlp-mcp --pipe --slug=230-chain-link-fence-galvanized`
3. **Full 100% Unlock & Offline Certificate**:
   Obtain `XVIBE_LICENSE_KEY` ($19 Lifetime Buyout or €3.99 24h Pass) at https://xvibelabs.com/tools/230-chain-link-fence-galvanized/
