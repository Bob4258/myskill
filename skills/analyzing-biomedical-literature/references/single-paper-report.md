# Single-Paper Word Report Contract

## Contents

1. Deliverable
2. Report structure
3. Figure-by-figure unit format
4. Core-highlight gate
5. External background and citations
6. Figure use
7. Word layout and quality assurance
8. Completion gate

## Deliverable

Create one editable `.docx` report in Chinese by default. Preserve standard English terms, gene/protein names, statistical notation, and original claim wording where translation could alter meaning. Use the document-generation capability appropriate to the environment and render the final file for visual inspection.

## Report structure

Use these sections in order.

### 1. 论文与材料信息

Record title, authors, journal, year, DOI, version, analysis date, main PDF, supplements, corrections, data/code accessions, online sources, and any missing or unreadable materials.

### 2. 核心判断

Lead with the research question, the strongest defensible conclusion, overall evidence adequacy, and the most important conclusion boundary. Separate target-paper claims from analyst judgment.

### 3. 核心亮点

Include 0–3 items only after applying the highlight gate below. If none passes, write “无达到核心亮点门槛的结果” rather than promoting weaker findings.

### 4. 背景、科学问题与中心假设

Explain the knowledge gap, the paper's central hypothesis, and what evidence would be required to support it. Mark external sources as `BACKGROUND`.

### 5. 总体证据链

List the paper's local claims in logical order and link each to `Claim_ID` and `Evidence_ID`. Show dependency, convergence, rescue, orthogonal validation, and unresolved gaps. Prefer a compact table or diagram only when it clarifies the chain.

### 6. 逐图逐实验分析

Process every main and supplementary Figure/Table. Use the evidence-unit format below. Explain how each unit follows from the previous result and what it enables next. Combine panels only under the evidence-unit rules.

### 7. 横向批判性审查

Synthesize recurring strengths and weaknesses across units: controls, sample independence, statistics, causal grade, alternatives, reproducibility, data integrity, and external validity. Link every critique to evidence units.

### 8. 外部文献支持与争议

Use authoritative external literature to assess background, novelty, consistency, and controversy. Keep it separate from target-paper evidence. Label preprints and published versions.

### 9. 最终判断与下一步实验

State which claims are supported, partially supported, unsupported, or unresolved. Rank the most discriminating next experiments, including competing predictions and interpretive consequences.

### 10. 附录

Include the evidence-unit index, complete Figure/Table coverage ledger, abbreviations, source/version notes, and full references.

## Figure-by-figure unit format

For each `Evidence_ID`, use this positive contract:

1. **定位** — page, Figure/Panel/Table, main or supplement.
2. **局部问题** — one answerable scientific question.
3. **设计** — system, intervention, groups, controls, method, sample size, replicate type.
4. **读出与比较** — variables, endpoint, and exact contrast.
5. **结果** — direction, effect, uncertainty, and statistics as reported.
6. **作者解释** — faithful `TARGET` interpretation.
7. **独立审查** — `ANALYST` judgment, control audit, statistics audit, causal grade, alternatives, and boundary.
8. **证据强度** — 充分、部分、不足、或无法判断, with rationale.
9. **证据链位置** — dependency on previous units and consequence for the next claim.

Use `未报告`, `无法验证`, or `版本不一致` explicitly. Never infer exact values from plot geometry or replace missing target-paper data with outside literature.

## Core-highlight gate

Allow at most three highlights. A highlight passes only when all five fields can be answered:

1. **新在哪里** — compared with which prior evidence or capability?
2. **为什么重要** — what scientific or practical question changes?
3. **证据在哪里** — exact `Evidence_ID`, Figure/Panel, and any `BACKGROUND` citation.
4. **证据是否充分** — strength and causal limit.
5. **边界是什么** — system, condition, unresolved alternative, and extrapolation limit.

Do not classify routine validation, quality control, repetition, every significant result, unverified “first” wording, or weakly supported mechanism as a highlight. Put novelty claims that lack adequate comparison or evidence under `尚未证明的主张`.

## External background and citations

Prefer publisher pages, PubMed/PMC, official repositories, corrections, and stable data/code records. Use other papers for context, not for reconstructing unreported target-paper details. Cite every external factual claim near the sentence it supports. Distinguish the analyzed version from external versions.

## Figure use

Embed a figure or cropped panel only when it materially improves the explanation and remains legible. Caption it with source, Figure/Panel, version, and `Evidence_ID`. Do not use a low-resolution image to infer values. Preserve aspect ratio and avoid decorative duplication.

## Word layout and quality assurance

- Use clear heading levels, readable body text, consistent margins, page numbers, and a table of contents when length warrants it.
- Keep wide evidence tables readable; use landscape sections only when necessary.
- Keep images, captions, and related analysis together when possible.
- Use accessible table headers and do not encode meaning only by color.
- Render the `.docx` to page images or PDF and inspect every page for clipping, overflow, broken tables, unreadable figures, missing glyphs, orphan headings, and citation problems.
- Correct layout defects and render again before delivery.

## Completion gate

Do not finish until:

- every main and supplementary Figure/Table has a coverage status and reason;
- every core claim, highlight, and critique traces to an `Evidence_ID` or external citation;
- `TARGET`, `BACKGROUND`, and `ANALYST` remain distinguishable;
- missing information uses explicit states;
- highlight count is 0–3;
- the rendered Word file has passed visual QA.
