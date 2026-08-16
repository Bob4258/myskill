# Multi-Paper Excel Evidence Matrix Contract

## Contents

1. Deliverable
2. Workbook structure
3. Cross-paper claim normalization
4. Synthesis rules
5. Spreadsheet behavior
6. Quality assurance
7. Completion gate

## Deliverable

Create one editable `.xlsx` workbook in Chinese by default, retaining core English identifiers and technical terms. Use one independent experiment or evidence unit per row in the central matrix. Do not use one row per paper, one row per conclusion paragraph, or one row per panel without applying the evidence-unit boundary rules.

## Workbook structure

Create exactly these seven sheets in this order.

### `01_总览`

Include:

- review question and inclusion boundary;
- analyzed papers, versions, and material completeness;
- normalized core claims;
- counts by evidence strength, causal grade, synthesis state, and coverage status;
- 0–3 cross-paper highlights linked to `Evidence_ID` values;
- strongest convergent evidence, important condition dependence, true conflicts, and major gaps;
- analysis date and source-boundary note.

Counts summarize inventory; they do not constitute evidence strength.

### `02_论文信息`

One row per paper. Include `Paper_ID`, citation, DOI, journal, year, target version, uploaded files, official sources, supplement completeness, correction/retraction status, organism/model, central question, scope, and material limitations.

### `03_证据矩阵`

One row per `Evidence_ID`. Include every required field from `evidence-unit-schema.md`. Freeze identifiers and source-location columns for navigation. Keep original claim wording and normalized claim linkage in separate columns.

### `04_主张整合`

One row per normalized claim and comparison context. Include normalized claim, original `Claim_ID` values, linked `Evidence_ID` values, comparable conditions, non-comparable conditions, supporting evidence, limiting evidence, synthesis state, analyst rationale, and unresolved discriminator.

### `05_外部背景`

One row per external source. Include citation, DOI/URL, source type, background proposition, relevance to novelty or interpretation, publication status, and which claims/evidence units it contextualizes. Never place target-paper experiments here.

### `06_缺口与实验建议`

One row per priority gap. Include affected claim, current live alternatives, missing evidence, proposed experiment/analysis, control requirements, competing predictions, decision consequence, feasibility note, and linked evidence units.

### `07_字段说明`

Define every field, controlled value, identifier pattern, missing-data state, source layer, causal grade, evidence strength, synthesis state, and coverage status. Explain that color is auxiliary and scores are not used.

## Cross-paper claim normalization

- Preserve each paper's original wording and `Claim_ID`.
- Create a normalized claim only when papers test the same proposition at a useful abstraction level.
- Keep species, cell, tissue, genotype, disease state, dose, duration, time, endpoint, and method in explicit context columns.
- Do not erase biological condition differences to force a shared conclusion.
- When a broad claim contains distinct mechanistic links, split it into local normalized claims.

## Synthesis rules

Use exactly one controlled value with a written rationale:

| State | Use when |
| --- | --- |
| `一致支持` | Comparable experiments support the same local proposition and no adequate comparable experiment gives a decisive opposite result |
| `条件性支持` | Support depends on an explicit system, condition, dose, time, genotype, endpoint, or methodological boundary |
| `结果冲突` | Adequate experiments test the same local proposition under sufficiently comparable conditions and support incompatible conclusions |
| `证据不足` | Available experiments are weak, incomplete, insensitive, or unable to exclude key alternatives |
| `无法比较` | The questions, systems, perturbations, readouts, or conditions do not support a defensible direct comparison |

Do not call a result conflicting merely because direction differs across non-comparable contexts. Do not count papers or significant P values as a quality score. Weight design quality, directness, controls, effect, uncertainty, replication, and causal relevance in the written rationale.

## Cross-paper highlights

Allow 0–3 highlights across the corpus. Apply the same five-part gate used for a single-paper report: novelty, importance, exact supporting evidence, sufficiency, and boundary. Link every highlight to `Evidence_ID` values and relevant external citations. Allow zero highlights.

## Spreadsheet behavior

- Do not merge cells in data sheets.
- Freeze the header row and useful identifier columns.
- Enable filters on every tabular sheet.
- Wrap long text and set practical column widths.
- Use hyperlinks for DOI, URL, and stable source locations.
- Add data-validation dropdowns for source layer, analyst judgment, causal grade, evidence strength, synthesis state, coverage status, and verification state.
- Use color only as a secondary cue and include text labels.
- Use formulas only for transparent counts and summaries; avoid hidden logic, volatile formulas, and pseudo-scores.
- Preserve full text in cells; do not rely on comments or color for essential reasoning.
- Keep `Paper_ID`, `Claim_ID`, and `Evidence_ID` as text to prevent automatic conversion.

## Quality assurance

Verify with the spreadsheet capability appropriate to the environment:

- seven sheets exist in the exact order;
- headers match their definitions;
- IDs are unique and relations resolve;
- every target Figure/Table appears in the coverage data;
- filters, frozen panes, wrapping, hyperlinks, and dropdowns work;
- formulas recalculate without errors;
- no data sheet contains merged cells;
- long text, Chinese characters, and links remain readable;
- the workbook opens successfully after saving.

Inspect representative rows from every sheet and all summary formulas. Correct defects before delivery.

## Completion gate

Do not finish until:

- each matrix row is one independent evidence unit;
- context differences remain visible;
- every synthesis statement links to evidence units;
- controlled values are used consistently;
- highlights remain 0–3;
- missing information and version differences are explicit;
- workbook structure and behavior pass QA.
