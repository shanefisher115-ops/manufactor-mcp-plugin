# Install Manufactor in your agent

Manufactor runs 83 print checks on uploaded drawings, backed by 200+ enforced rules. It quotes evidence, names blockers and clarification questions, and gives a quotability verdict before pricing. It never approves a drawing, never assumes missing information, and never invents requirements. CAD/vector preflight only. Scanned reading is not promised.

Start with the no-account samples endpoint. It exposes exactly three tools: `manufactor_preflight_print_notes`, `manufactor_analyze_sample`, and `manufactor_list_checks`. Print notes are not a drawing and are not the full 83-check review. Do not paste confidential customer drawings into print notes.

```text
https://manufactor.primordialorigin.com/api/v1/mcp/samples
```

The full endpoint exposes five tools. Without a key it shows the same three no-account tools. With a valid `x-api-key` header it also shows `manufactor_analyze_print` and `manufactor_verify_vision_proposal`. Everyone gets 3 free real blueprint checks before signup. Beyond those, real prints need an API key and active subscription. Keep keys in environment variables or your client secret store. Never commit a key.

```text
https://manufactor.primordialorigin.com/api/v1/mcp
```

## Claude Code

```bash
claude mcp add --transport http manufactor https://manufactor.primordialorigin.com/api/v1/mcp/samples
claude mcp get manufactor
```

Full server with a key from your environment:

```bash
claude mcp add --transport http manufactor https://manufactor.primordialorigin.com/api/v1/mcp --header "x-api-key: ${MANUFACTOR_API_KEY}"
```

Project `.mcp.json` uses `mcpServers` and requires `"type": "http"` for a remote entry.

## Codex

```bash
codex mcp add manufactor --url https://manufactor.primordialorigin.com/api/v1/mcp/samples
codex mcp list
```

Or `~/.codex/config.toml` (project `.codex/config.toml` only loads in trusted projects):

```toml
[mcp_servers.manufactor]
url = "https://manufactor.primordialorigin.com/api/v1/mcp/samples"
```

For the full server, point `url` at `https://manufactor.primordialorigin.com/api/v1/mcp` and send the key through an environment-backed header. Do not paste the key into TOML.

```toml
[mcp_servers.manufactor]
url = "https://manufactor.primordialorigin.com/api/v1/mcp"
env_http_headers = { "x-api-key" = "MANUFACTOR_API_KEY" }
```

## Cursor

Project `.cursor/mcp.json` or global `~/.cursor/mcp.json`:

```json
{"mcpServers":{"manufactor":{"url":"https://manufactor.primordialorigin.com/api/v1/mcp/samples"}}}
```

Full server: change the URL to `https://manufactor.primordialorigin.com/api/v1/mcp` and add `"headers":{"x-api-key":"${env:MANUFACTOR_API_KEY}"}`.

## GitHub Copilot and VS Code

Current Copilot format: workspace-root `.mcp.json` for a team, or `~/.copilot/mcp-config.json` for one user. Copilot CLI shares the user file.

```json
{"mcpServers":{"manufactor":{"type":"http","url":"https://manufactor.primordialorigin.com/api/v1/mcp/samples"}}}
```

Full server: change the URL to `https://manufactor.primordialorigin.com/api/v1/mcp` and add `"headers":{"x-api-key":"${MANUFACTOR_API_KEY}"}`.

Legacy VS Code editor format `.vscode/mcp.json` uses a `servers` root key instead of `mcpServers`. Use it only for an existing setup.

## OpenCode

OpenCode 1, `opencode.json`:

```json
{"$schema":"https://opencode.ai/config.json","mcp":{"manufactor":{"type":"remote","url":"https://manufactor.primordialorigin.com/api/v1/mcp/samples","enabled":true}}}
```

OpenCode 2 places servers under `mcp.servers`, or use:

```bash
opencode mcp add manufactor --url https://manufactor.primordialorigin.com/api/v1/mcp/samples
opencode mcp list
```

Full server: change the URL to `https://manufactor.primordialorigin.com/api/v1/mcp` and add a headers object whose `x-api-key` value references your environment. Check your OpenCode version first because the config shape changed.

## Pi

```bash
pi mcp add manufactor --url https://manufactor.primordialorigin.com/api/v1/mcp/samples
pi mcp list
```

User config is `~/.pi/agent/mcp.json`. Project config is `.pi/mcp.json` and loads only after project trust. Pi uses streamable HTTP for a `url` entry and rejects legacy SSE.

Full server: use `https://manufactor.primordialorigin.com/api/v1/mcp` and an environment-backed `x-api-key` header. Do not store the key value in `mcp.json`.

## Bionic and LM Studio

Bionic is LM Studio's separate agent app. In Bionic, open Settings, then MCP, then Add custom MCP, and add a remote streamable HTTP server named `manufactor` with this URL:

```text
https://manufactor.primordialorigin.com/api/v1/mcp/samples
```

In LM Studio itself, open Program, then Install, then Edit mcp.json. The file is `~/.lmstudio/mcp.json` on macOS/Linux and `%USERPROFILE%\.lmstudio\mcp.json` on Windows. It follows Cursor notation:

```json
{"mcpServers":{"manufactor":{"url":"https://manufactor.primordialorigin.com/api/v1/mcp/samples"}}}
```

Use a tool-capable model. Full server: change the URL to `https://manufactor.primordialorigin.com/api/v1/mcp` and add an `x-api-key` header from your secret store. Never publish a one-click install link containing a key.

## Skill package

The portable skill is `skills/manufactor-print-preflight/SKILL.md`. Copy the whole `manufactor-print-preflight` folder to the skill folder your agent reads:

| Agent | Project skills | Personal skills |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.agents/skills/` or `.cursor/skills/` | `~/.agents/skills/` or `~/.cursor/skills/` |
| Copilot / VS Code | `.agents/skills/`, `.github/skills/`, or `.claude/skills/` | `~/.agents/skills/` or `~/.copilot/skills/` |
| OpenCode | `.agents/skills/` | `~/.agents/skills/` |
| Bionic | `.agents/skills/` | `~/.lmstudio/skills/` |
| Pi | Check your Pi version skill folders before copying | Check your Pi version skill folders before copying |

The skill teaches workflow and claim discipline. It does not replace the MCP server. The MCP tools do the checking.

## Verify

Ask your agent:

1. List the Manufactor tools you can see.
2. Run the Manufactor missing-material sample and show the blocker and clarification question.
3. Preflight synthetic bracket notes with no material named. Draft the clarification email. Do not send it.
4. List how many Manufactor print checks there are.

Expected: samples endpoint shows three tools. Missing-material sample returns CANNOT_QUOTE with quoted evidence and a material grade/spec question. Manufactor does not infer material and does not approve the print.

## Links

- Developers: https://manufactor.primordialorigin.com/developers
- Run one print: https://manufactor.primordialorigin.com/proof
- Pricing: https://manufactor.primordialorigin.com/pricing
- Official MCP Registry: `com.primordialorigin/manufactor`
