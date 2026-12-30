# Free listing drafts, exact approval required

Nothing in this file has been submitted. Free listings only. Stop at any paid, card, featured, or queue-jump gate. Shane must approve exact text and destination before any submit, post, claim, or send.

## Canonical listing copy

Name: Manufactor

Short description: Blueprint preflight for fab shops. Paste drawing notes, run a bundled sample, or list the checks before pricing a print.

Long description: Manufactor runs 83 print checks on uploaded drawings, backed by 200+ enforced rules. It quotes evidence, names blockers and clarification questions, and gives a quotability verdict before pricing. It never approves a drawing, never assumes missing information, and never invents requirements. The no-account MCP endpoint exposes print-notes preflight, bundled samples, and the check list. Print notes are not a drawing and are not the full 83-check review. Real CAD/vector prints use the full endpoint. Everyone gets 3 free real blueprint checks before signup. Scanned reading is not promised.

No-account MCP endpoint: https://manufactor.primordialorigin.com/api/v1/mcp/samples

Full MCP endpoint: https://manufactor.primordialorigin.com/api/v1/mcp

Developers: https://manufactor.primordialorigin.com/developers

Run one print: https://manufactor.primordialorigin.com/proof

Pricing: https://manufactor.primordialorigin.com/pricing

Repository: https://github.com/shanefisher115-ops/manufactor-mcp-plugin

Official MCP Registry: com.primordialorigin/manufactor

Tools, no account: manufactor_preflight_print_notes, manufactor_analyze_sample, manufactor_list_checks.

Tools, full endpoint with key: manufactor_analyze_print, manufactor_verify_vision_proposal.

## Agent install one-liners

Claude Code: `claude mcp add --transport http manufactor https://manufactor.primordialorigin.com/api/v1/mcp/samples`

Codex: `codex mcp add manufactor --url https://manufactor.primordialorigin.com/api/v1/mcp/samples`

OpenCode 2: `opencode mcp add manufactor --url https://manufactor.primordialorigin.com/api/v1/mcp/samples`

Pi: `pi mcp add manufactor --url https://manufactor.primordialorigin.com/api/v1/mcp/samples`

Cursor, Copilot/VS Code, Bionic/LM Studio: see INSTALL.md and configs/.

## Free lanes to check before any resubmit

Already live or submitted in prior work. Check current state first. Do not resubmit blind.

- Official MCP Registry, Glama, mcpservers.org, HOL Plugins, Grok Build Directory, Gemini CLI Extensions: live in prior record.
- GitHub MCP Registry, MCP Pub, mcp.directory, PickAPlugin, awesome-remote-mcp-servers PR, MCP Hunter free window, Future Tools, DevHunt, AlternativeTo: submitted or queued in prior record.
- ConnectorCrew: listing unclaimed in prior record, free claim only, verify copy before claim.
- LobeHub: packet prepared, owner login and exact approval required.
- Cline MCP Marketplace: free GitHub issue route, real Cline setup test still owed. Do not claim tested.
- Cursor Marketplace: sign-in gate in prior record. Do not submit until sign-in clears and exact bundle is approved.

## Closed or paid lanes, do not submit

- ChatGPT plugin: paused at identity/debit-card gate.
- Claude directory: paid plan gate in prior record.
- mcp.so, MCP Market: paid.
- Smithery: no free self-serve publish in prior record.
- Docker MCP Catalog: upstream archived in prior record.
- PulseMCP: submissions paused in prior record.
- awesome-mcp-servers: local installable only in prior record. Remote lane is awesome-remote-mcp-servers.

## Claim sweep

Checked against live developers page 2026-12-30: five tools, three need no account, print notes first, 83 checks backed by 200+ rules, CAD/vector only, scanned reading not promised, 3 free real checks before signup, real prints beyond free checks need key and subscription.

Forbidden claims absent: inflated check counts, absolute novelty claims, approval guarantees, scanned-reading promises, invented ratings, invented walkthroughs, or invented revenue.
