# Manufactor MCP setup for Cline and other MCP clients

Goal: add Manufactor as a remote MCP server. No local install, no API key, no account for the samples endpoint.

Add this server to the MCP settings:

```json
{
  "mcpServers": {
    "manufactor": {
      "url": "https://manufactor.primordialorigin.com/api/v1/mcp/samples",
      "type": "streamableHttp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Then verify tools/list shows exactly:

- manufactor_preflight_print_notes
- manufactor_analyze_sample
- manufactor_list_checks

Test prompt:

Run the Manufactor missing-material sample and show the blocker and clarification question.

Expected: CANNOT_QUOTE, MISSING_MATERIAL_01 blocker, clarification question asking for material grade/spec. Manufactor must not infer the material and must not approve the print.

Scope: samples, check list, and synthetic print notes only. Real customer prints stay gated outside the samples endpoint. Do not paste confidential customer drawings into print notes.


Agent-specific install shapes for Claude Code, Codex, Cursor, GitHub Copilot, VS Code, OpenCode, Pi, and Bionic/LM Studio are in INSTALL.md. The portable skill is skills/manufactor-print-preflight/SKILL.md.

Full endpoint https://manufactor.primordialorigin.com/api/v1/mcp shows the same three no-account tools without a key. With a valid x-api-key header it also shows manufactor_analyze_print and manufactor_verify_vision_proposal. Everyone gets 3 free real blueprint checks before signup. Beyond those, real prints need an API key and active subscription. Never commit or publish a key.
