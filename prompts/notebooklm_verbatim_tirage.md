# No-Code AI Verbatim Triage (NotebookLM → Connected Google Sheet)

## Overview
A no-code workflow that uses a strict prompt inside **NotebookLM** to filter raw customer verbatims down to actionable entries—requiring a clearly identified brand, a recognizable product, and an exact price—and outputs a markdown/table format ready to copy-paste into a **connected Google Sheet**.

## Problem
Basic keyword and native website filters were not enough to separate noise from actionable pricing/assortment feedback. Analysts and ops teams wasted time reviewing vague comments without clear product or price signals.

## Workflow
1. **Ingest:** Load sanitized verbatim exports into a NotebookLM notebook.
2. **Triage Prompt:** Run the extraction prompt below to keep only actionable comments and flag missing/ambiguous fields.
3. **Export:** Copy the generated table into a connected Google Sheet for downstream routing, QA, and team review.
4. **Native Vision (Context):** In production, this triage logic informed broader AI-assisted filtering integrated into internal workflows (internal context; not reproducible here).

## Output Schema (Google Sheets Ready)
| verbatim_id | brand | product | exact_price | currency | actionability | sentiment | summary | source_quote |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

## NotebookLM Prompt (EN-US)
```text
You are a retail pricing and merchandising QA analyst.
Analyze ONLY the customer verbatims in the provided sources.

Task:
Extract a clean Markdown table containing ONLY verbatims that are actionable for pricing or assortment teams.

Strict inclusion rules (ALL must be met):
1. Brand is clearly identified.
2. Product is specific and identifiable (not a generic category alone).
3. An exact price is explicitly stated in the verbatim (do not estimate, infer, or convert currencies).
4. A concrete team action is possible (e.g., price check, promo review, listing/assortment verification).

Exclusion rules:
- Drop comments lacking an exact price, brand, or identifiable product.
- Never fabricate SKUs, prices, or currencies. If a field is ambiguous, exclude the row.

Columns (exact order):
verbatim_id | brand | product | exact_price | currency | actionability | sentiment | summary | source_quote

Formatting:
- Output ONLY the Markdown table so it can be pasted directly into a connected Google Sheet.
- Use "N/A" only if explicitly allowed; otherwise omit non-qualifying rows.
