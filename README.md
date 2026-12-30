# Manufactor MCP Plugin

[![Manufactor MCP connector](https://glama.ai/mcp/connectors/com.primordialorigin/manufactor/badges/score.svg)](https://glama.ai/mcp/connectors/com.primordialorigin/manufactor)

Blueprint preflight for fab shops.

Manufactor runs **83 print checks** on uploaded drawings in the full product, backed by 200+ enforced rules across quoting, DFM notebook rules, standards packs, and release gates. It surfaces findings with quoted evidence, names blockers and clarification questions, and gives a quotability verdict before pricing.

It never approves. It never assumes missing material or specifications. It never invents requirements.

## What this public plugin connects to

This repository is a public plugin and MCP listing pack. It does not contain the private Manufactor engine.

It points MCP clients at the no-auth samples endpoint:

```text
https://manufactor.primordialorigin.com/api/v1/mcp/samples
```

Transport: Streamable HTTP. Authentication: none for samples, check list, and synthetic print notes.

Tools exposed by the samples endpoint, print notes first:

- `manufactor_preflight_print_notes`
- `manufactor_analyze_sample`
- `manufactor_list_checks`

Real customer prints stay gated outside the samples endpoint. Do not paste confidential customer drawings into print notes.

## Install in an MCP client

Add this remote MCP server:

```json
{
  "mcpServers": {
    "manufactor": {
      "url": "https://manufactor.primordialorigin.com/api/v1/mcp/samples",
      "type": "streamableHttp"
    }
  }
}
```

## Try it

Ask your agent:

- Run the Manufactor missing-material sample and show the blocker and clarification question.
- Look up Manufactor check 1 and show its severity.
- Preflight these synthetic bracket notes and draft the customer clarification email. Do not send it.
- List how many Manufactor print checks there are.

## Links

- Website: https://manufactor.primordialorigin.com/
- Developers: https://manufactor.primordialorigin.com/developers
- Support: https://manufactor.primordialorigin.com/support
- Privacy: https://manufactor.primordialorigin.com/privacy
- Terms: https://manufactor.primordialorigin.com/terms
- Official MCP Registry: `com.primordialorigin/manufactor`

## License

MIT for this listing pack only. The Manufactor service and private engine are not open source under this repository.


## Agent install and skill

Verified install shapes for Claude Code, Codex, Cursor, GitHub Copilot, VS Code, OpenCode, Pi, and Bionic/LM Studio are in [INSTALL.md](INSTALL.md). Copy-paste config files are in [configs/](configs/).

The portable Agent Skill is [skills/manufactor-print-preflight/SKILL.md](skills/manufactor-print-preflight/SKILL.md). It teaches print-notes, sample, check-list, and authenticated real-print workflow with quoted evidence and refusal discipline. The skill does not replace the MCP server.

Full endpoint: `https://manufactor.primordialorigin.com/api/v1/mcp`. Without a key it shows the same three no-account tools. With a valid `x-api-key` header it also shows `manufactor_analyze_print` and `manufactor_verify_vision_proposal`. Everyone gets 3 free real blueprint checks before signup. Beyond those, real prints need an API key and active subscription.
