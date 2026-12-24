# No-Code AI Verbatim Triage (NotebookLM)

A no-code prompt workflow designed to filter raw customer reviews and verbatims so teams only review comments tied to an identifiable brand, product, and exact price—turning noisy feedback into actionable pricing and merchandising inputs.

## Overview
Basic keyword and rating filters often miss whether a comment is actually usable. This workflow uses a structured NotebookLM prompt to separate actionable price/product mentions from generic praise, complaints, or ambiguous references.

## What It Extracts
- **Actionability flag:** Keep only comments where a concrete follow-up is possible.
- **Brand & product identification:** Normalize the referenced item when clearly identifiable.
- **Exact price:** Capture the stated price and currency without inventing missing values.
- **Context & limitations:** Note ambiguities or missing fields instead of guessing.

## Repository Contents
- `prompts/notebooklm_verbatim_triage.md` — Copy-pasteable prompt and output rules.
- `examples/sample_verbatims_input.csv` — Fictional sample verbatims for testing.
- `examples/sample_triage_output.json` — Expected structured output format.

## Notes & Scope
- **No-code / non-reproducible benchmark:** Any daily time savings (such as reported multi-hour reductions across teams or later native product integration) are context-dependent estimates and not measured by scripts in this repository.
- **Sanitized:** All examples are synthetic and contain no proprietary data.
