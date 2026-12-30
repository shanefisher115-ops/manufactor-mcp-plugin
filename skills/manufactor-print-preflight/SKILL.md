---
name: manufactor-print-preflight
description: Use Manufactor MCP tools to preflight fabrication drawing notes, run bundled blueprint samples, list the 83 print checks, and analyze a real CAD/vector PDF only through the authenticated endpoint. Use when a fab shop print, RFQ drawing, title block, or drawing notes must be checked for quotability before pricing, with quoted evidence, blockers, and clarification questions. Never approve a drawing or assume missing information.
license: MIT
compatibility: Requires a Manufactor MCP server connection. Samples endpoint needs no account. Real prints need the full endpoint, 3 free checks before signup, then API key and active subscription.
metadata:
  version: "1.0.0"
  homepage: "https://manufactor.primordialorigin.com/developers"
---

# Manufactor print preflight

Manufactor runs 83 print checks on uploaded drawings, backed by 200+ enforced rules. It surfaces findings with quoted evidence, names blockers and clarification questions, and gives a quotability verdict before pricing.

Hard rules:

- Never approve a drawing. Quotable is not approval.
- Never assume missing material, grade, thickness, tolerance, finish, quantity, revision, thread, bend, or units.
- Never invent requirements, dimensions, standards, prices, ratings, or customer facts.
- CAD/vector preflight only. Scanned reading is not promised.
- Print notes are not a drawing and are not the full 83-check review.
- Do not paste confidential customer drawings into print notes.
- Do not send email, post, merge, or submit anything without the user's exact approval for that exact text or action.

## Choose the tool

1. Drawing notes or title block text only: call `manufactor_preflight_print_notes` with `{ notes }`. Report note-supported findings only. Say plainly that notes are not the full drawing review.
2. Demo or response-shape check: call `manufactor_analyze_sample` with a bundled `sample_id`. Start with `missing-material` when the user wants proof of refusal.
3. Check catalog question: call `manufactor_list_checks`, with `check_id` when one check is named.
4. Real CAD/vector PDF: use `manufactor_analyze_print` only on the full endpoint with `{ file_name, pdf_base64 }`. Confirm the user wants that file sent to Manufactor before encoding or uploading it. Everyone gets 3 free real blueprint checks before signup. Beyond those, an API key and active subscription are required. PDF limit is 20 MB.
5. Scanned print readings proposed by another reader: use `manufactor_verify_vision_proposal` only on the authenticated full endpoint. Certain means exact native-text match or agreement between two distinct readers plus field grammar. Everything else stays Unverifiable.

## Report format

Lead with the verdict in plain language. Then list blockers first.

For each finding, show:

- Finding
- Evidence, quoted exactly
- Risk to quote, build, or schedule
- Suggested review question for the customer

Separate Certain from Unverifiable. Name skipped or unreadable content. If the verdict is budgetary, name every assumption. If the verdict is CANNOT_QUOTE, do not price it as firm.

Close with the next action: clarification questions to send, a cleaner CAD/vector export to request, or a real print run. Draft customer email only when asked, and do not send it without exact approval.

## Endpoints

- No-account samples: `https://manufactor.primordialorigin.com/api/v1/mcp/samples`
- Full server: `https://manufactor.primordialorigin.com/api/v1/mcp`
- Install guide: `INSTALL.md` in this repository
- Developers page: https://manufactor.primordialorigin.com/developers

Keep API keys in environment variables or a secret store. Never commit a key or paste one into a public listing, issue, or chat.
