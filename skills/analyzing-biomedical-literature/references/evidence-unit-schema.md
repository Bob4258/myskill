# Evidence Unit Schema

## Contents

1. Source layers
2. Evidence-unit boundary
3. Identifiers
4. Required fields
5. Controlled values
6. Traceability and missing data
7. Figure and table coverage
8. Worked boundary example
9. Common mistakes

## Source layers

Assign every substantive statement to exactly one layer:

| Layer | Meaning | Allowed use |
| --- | --- | --- |
| `TARGET` | Evidence or reporting from the target paper, its supplement, or its verified official version | Reconstruct the paper's experiment and support target-paper claims |
| `BACKGROUND` | Other papers, authoritative databases, corrections, or contextual sources | Explain prior knowledge, novelty, agreement, disagreement, or biological context |
| `ANALYST` | Independent assessment made during review | Judge controls, statistics, causality, alternatives, strength, and boundaries |

Keep the layers visibly separate in prose and tables. Do not use `BACKGROUND` to fill a target paper's missing sample size, condition, statistical test, effect, or result. Attribute author interpretations to `TARGET`; attribute the reviewer's assessment to `ANALYST`.

## Evidence-unit boundary

Define one evidence unit as one group of experimental comparisons that answers one local scientific question.

Start a new unit when any conclusion-relevant element changes:

- local question or hypothesis;
- organism, cell, tissue, disease model, genotype, or cohort;
- perturbation, intervention, dose, duration, or time point;
- primary readout or comparison;
- control required for the local claim;
- causal role being tested.

Combine adjacent panels when they are different readouts or presentations of the same experiment and answer the same local question. Split one panel when it contains independent experiments or comparisons that support different claims. Treat a technical quality-control panel as `背景/质控` unless it directly establishes a core claim or determines whether downstream data are interpretable.

## Identifiers

Create stable, unique identifiers before synthesis:

- `Paper_ID`: `P001`, `P002`, ...
- `Claim_ID`: `P001-C01`, `P001-C02`, ... for paper-specific wording; create a separate normalized cross-paper claim label in the synthesis table.
- `Evidence_ID`: `P001-E001`, `P001-E002`, ...

Never reuse an ID. Keep the original author claim beside any normalized claim. Link each highlight, critique, synthesis statement, and suggested experiment to one or more `Evidence_ID` values or an external citation.

## Required fields

Record every field below. Use explicit missing states rather than leaving a field blank.

| Field | Required content |
| --- | --- |
| `Paper_ID` | Unique paper identifier |
| `Claim_ID` | Paper-specific claim supported or tested |
| `Evidence_ID` | Unique experiment/evidence identifier |
| Source layer | `TARGET`, `BACKGROUND`, or `ANALYST` |
| Source type | Main text, supplement, official online version, external paper, database, correction, or other authoritative source |
| Source location | Page, Figure, Panel, Table, Supplementary item, section, DOI, accession, or stable URL |
| Coverage status | Status for the source Figure/Table |
| Local question | One answerable scientific question |
| Evidence-chain role | Premise, discovery, validation, necessity, sufficiency, rescue, mechanism, boundary, or other explicit role |
| Biological system | Organism, cell, tissue, cohort, disease/model context |
| Genotype/state | Genotype, developmental stage, disease state, treatment status, or other relevant state |
| Intervention | Perturbation, exposure, dose, duration, and time point |
| Groups | All analyzed groups and comparison direction |
| Controls | Negative, positive, vehicle, sham, wild type, baseline, batch, loading, and other relevant controls |
| Method | Experimental and measurement method at decision-useful specificity |
| Sample size | Numeric `n` and unit of analysis, or `未报告` |
| Replicate type | Biological, technical, repeated measure, cohort, field, or `未报告` |
| Variables | Independent variable, dependent variable, and prespecified covariates |
| Readouts | Primary and supporting readouts |
| Comparison | Exact contrast or model coefficient interpreted |
| Result | Direction and qualitative result without overstatement |
| Effect | Effect size and unit, or `未报告` |
| Uncertainty | SD, SEM, CI, range, distribution, or `未报告` |
| Statistics | Test/model, multiplicity correction, P value, CI, and assumptions as reported |
| Author interpretation | The target authors' local interpretation |
| Analyst judgment | `支持`, `部分支持`, `不支持`, or `无法判断` |
| Control audit | What each control rules out and what remains unexcluded |
| Statistics audit | Independence, test fit, multiplicity, effect, uncertainty, power/sensitivity, and missing-data concerns |
| Causal grade | Strongest causal category directly supported |
| Limitations | Design- or data-bound limitations |
| Alternatives | Plausible alternative explanations |
| Confounders | Measured or unmeasured common causes and biases |
| Extrapolation boundary | Population, system, dose, time, disease stage, or assay boundary |
| Chain relation | What this unit depends on and what it enables next |
| Evidence strength | `充分`, `部分`, `不足`, or `无法判断` |
| Strength rationale | Short evidence-based reason; never a numeric score |
| Verification state | `已核验`, `未报告`, `无法验证`, or `版本不一致` |

## Controlled values

Use these exact controlled values in Word tables and Excel dropdowns.

| Concept | Allowed values |
| --- | --- |
| Analyst judgment | `支持`, `部分支持`, `不支持`, `无法判断` |
| Causal grade | `描述`, `关联`, `必要性`, `充分性`, `救援`, `直接机制`, `正交验证` |
| Evidence strength | `充分`, `部分`, `不足`, `无法判断` |
| Cross-paper synthesis | `一致支持`, `条件性支持`, `结果冲突`, `证据不足`, `无法比较` |
| Coverage status | `已分析`, `背景/质控`, `与核心问题无关`, `无法读取` |
| Verification state | `已核验`, `未报告`, `无法验证`, `版本不一致` |

Do not convert these categories into a summed score. Do not infer stronger causality from the number of papers using the same wording.

## Traceability and missing data

- Cite the most precise available location: Panel before Figure, Figure before page, stable DOI/accession before a search result.
- Use `未报告` when the target source does not state a value or method.
- Use `无法验证` when the source should contain the information but is inaccessible, unreadable, incomplete, or blocked by missing material.
- Use `版本不一致` when uploaded and official versions differ; record both values and the interpretive consequence.
- Do not treat an abstract, search snippet, graphical abstract, press release, or paywalled preview as experiment-level evidence.
- Label uploaded, preprint, accepted-manuscript, and published versions separately. The uploaded version is the primary target by default. Use an official version for recovery or verification, never as a silent substitute; ask before changing the primary target.

## Figure and table coverage

Create a coverage ledger before finishing. Include every main and supplementary Figure and Table, then assign exactly one coverage status and a reason. A multi-panel Figure may link to several `Evidence_ID` values. Coverage is incomplete when an item has no status, when an unreadable item lacks an impact statement, or when a supplement cited by the paper is missing from the inventory.

## Worked boundary example

Figure 3A measures pathway activation after gene knockout; Figure 3B measures the same samples with an orthogonal assay; Figure 3C performs rescue with re-expression.

- Combine 3A and 3B only if both answer the same local question and use the same samples/comparison; record 3B as orthogonal validation.
- Split 3C into a new unit because rescue tests a distinct causal proposition.
- If 3A contains results from two species, split them unless the design treats species as a prespecified factor in one statistical model.

## Common mistakes

- One row per paper: loses experiment-level evidence.
- One row per panel: fragments one experiment into presentation artifacts.
- Merging different systems: hides condition dependence.
- Calling a condition difference a conflict: requires comparable hypotheses and decisive opposite results.
- Treating statistical significance as strength or causality: inspect design, effect, uncertainty, and alternatives.
- Filling blanks from outside literature: violates source separation.
