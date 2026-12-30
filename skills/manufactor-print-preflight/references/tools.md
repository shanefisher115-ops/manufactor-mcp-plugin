# Manufactor tool reference

Source checked 2026-12-30 against https://manufactor.primordialorigin.com/developers.

## Samples endpoint, no account

`https://manufactor.primordialorigin.com/api/v1/mcp/samples`

Exactly three tools:

- `manufactor_preflight_print_notes` with `{ notes }`. Note-supported rules only. Not a drawing. Not the full 83-check review.
- `manufactor_analyze_sample` with `{ sample_id }`. Twelve bundled samples. No upload.
- `manufactor_list_checks` with optional `{ check_id }`. All 83 checks or one explained.

Real-print tools refuse by name on this endpoint with `SAMPLES_ONLY_CONNECTOR`.

## Full endpoint

`https://manufactor.primordialorigin.com/api/v1/mcp`

Five tools. Without a key, the same three no-account tools. With a valid `x-api-key` header, also:

- `manufactor_analyze_print` with `{ file_name, pdf_base64 }`. CAD/vector PDF, 20 MB max. Everyone gets 3 free real blueprint checks before signup. Beyond those, API key and active subscription required.
- `manufactor_verify_vision_proposal` with `{ proposals, pdf_base64? }`. API key and active subscription required.

Scanned or raster prints are refused as Unverifiable in direct analysis. Scanned reading is not promised.

## Claim discipline

Say: 83 print checks on uploaded drawings, backed by 200+ enforced rules.

Never inflate the check count, claim absolute novelty, promise approval or guaranteed quotability, or promise scanned prints are read.

Competitor wording: exact composition not found in sets checked.
