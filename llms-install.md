# Manufactor MCP setup for Cline and other MCP clients

Goal: add Manufactor as a remote MCP server. No local install, no API key, no account for the samples endpoint.

Add this server to the MCP settings:

```json
{
  "mcpServers": {
    "manufactor": {
      "url": "https://manufactor.primordialorigin.com/api/v1/mcp/samples",
      "transport": "streamable-http",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Then verify tools/list shows exactly:

- manufactor_analyze_sample
- manufactor_list_checks
- manufactor_preflight_print_notes

Test prompt:

Run the Manufactor missing-material sample and show the blocker and clarification question.

Expected: CANNOT_QUOTE, MISSING_MATERIAL_01 blocker, clarification question asking for material grade/spec. Manufactor must not infer the material and must not approve the print.

Scope: samples, check list, and synthetic print notes only. Real customer prints stay gated outside the samples endpoint. Do not paste confidential customer drawings into print notes.
