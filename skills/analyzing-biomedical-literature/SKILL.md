---
name: analyzing-biomedical-literature
description: Use when one or more biological or biomedical original-research papers, supplementary PDFs, or official full texts need figure-by-figure experimental review, cross-paper comparison, or a defensible assessment of evidence, causality, and conclusion boundaries.
---

# Analyzing Biomedical Literature

## Overview

Reconstruct each paper's experimental logic, split it into independently assessable evidence units, and audit the evidence rather than merely summarizing the authors' narrative. Treat uploaded PDFs and supplements as the target evidence; use online material only under the source rules below.

## Choose the deliverable

| Input | Default deliverable |
|---|---|
| One main paper, with any supplements | Editable Chinese Word deep-reading report (`.docx`) |
| Two or more main papers | Editable Chinese Excel evidence matrix (`.xlsx`) |
| Review, editorial, protocol, or other non-primary paper | Use as background only unless the user explicitly requests another treatment |

Count supplements with their parent paper, not as separate papers. If paper-to-supplement mapping is ambiguous and changes the deliverable, ask before analysis.

## Load the required guidance

Always read:

- `references/evidence-unit-schema.md`
- `references/critical-appraisal.md`

For one paper, also read `references/single-paper-report.md`. For multiple papers, also read `references/multi-paper-matrix.md`.

Use the PDF capability to inspect text and pages, including visual panels when layout matters. Use the document capability for `.docx` and the spreadsheet capability for `.xlsx`, following their render/recalculation and visual-QA requirements.

## Enforce source boundaries

Maintain three explicit layers throughout notes and outputs:

- **TARGET** — evidence contained in the uploaded target paper and supplements, plus an official online full text used to recover or verify that same paper.
- **BACKGROUND** — external publications or authoritative resources used only for context, comparison, or interpretation. Cite these sources and never use them to fill a target paper's missing experiment.
- **ANALYST** — independent appraisal, inference, alternative explanation, and proposed next experiment.

Online retrieval is allowed for official full text and background support. Record URLs, versions, and access dates. Search snippets, abstracts, or inaccessible pages are not substitutes for full experimental evidence.

Analyze the uploaded version as the primary target. Use an official online version to recover or verify content, never to silently replace the upload. If the versions differ, keep their evidence separate, identify which version supports each statement, and ask before changing the primary target.

## Workflow

1. Inventory every main PDF, supplement, figure, table, appendix, and accessible version. Record missing, unreadable, or mismatched material.
2. Establish the paper's question, central claims, experimental systems, and claimed causal chain without adopting the authors' conclusions as facts.
3. Assign stable `Paper_ID`, `Claim_ID`, and `Evidence_ID` values using the evidence-unit schema.
4. Split figures and tables into independent evidence units at the level where hypothesis, manipulation/comparison, readout, controls, and conclusion can be judged together.
5. For every unit, reconstruct question → design → result → intended inference, with exact page/figure/panel/table/supplement location.
6. Independently audit controls, sample independence, statistics, causal force, alternative explanations, reproducibility, external validity, and conclusion boundary.
7. Trace how evidence units support or fail to support each claim. For multiple papers, synthesize only comparable units and use the controlled comparison labels.
8. Select zero to three highlights only when a result is both unusually important and genuinely innovative. A sound paper may have no highlight.
9. Generate the mode-specific artifact and run its completion gate. State uncertainties directly; do not invent missing values.

## Handle imperfect evidence

- Apply OCR to scanned pages, then visually verify scientific symbols, panel labels, units, sample sizes, and statistical notation.
- Mark absent information as `未报告`; mark information that may exist but cannot be checked from available material as `无法验证`.
- If a supplement is missing, identify which claims or units remain incomplete rather than extrapolating.
- If versions conflict, identify the version used for each conclusion and report the mismatch.
- If only an abstract, snippet, or paywalled landing page is available, do not perform a full evidence-unit assessment from it.

## Completion gates

Before delivery, confirm all of the following:

- Every target Figure/Table and supplement item has a recorded coverage status.
- Every substantive conclusion traces to at least one evidence unit or is labeled as analyst inference.
- TARGET, BACKGROUND, and ANALYST content are visibly separable.
- Controls, statistics, causality, alternatives, and conclusion boundaries were judged independently.
- Highlights number 0–3 and pass the importance-plus-innovation gate.
- Missing data, access limits, version mismatches, and unresolved ambiguity are explicit.
- The `.docx` or `.xlsx` passes the applicable artifact and visual-QA checks.

Do not replace experimental analysis with a narrative summary, assign pseudo-precise numeric evidence scores, treat biological replicates as technical replicates, or infer causality from association alone.
