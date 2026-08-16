# Critical Appraisal Contract

## Contents

1. Review statement structure
2. Controls and design
3. Sample structure and independence
4. Statistics
5. Causality
6. Alternative explanations and confounding
7. Reproducibility and data integrity
8. External validity and conclusion boundaries
9. Evidence-chain audit
10. Suggested experiments
11. Common mistakes

## Review statement structure

Write each critique as a four-part review statement:

1. **Observation** — what the target paper reports or omits, with `Evidence_ID` and location.
2. **Adequacy judgment** — whether the design or analysis is adequate for the local question.
3. **Consequence** — exactly which claim is strengthened, weakened, narrowed, or left unresolved.
4. **Discriminating next step** — the smallest experiment or analysis that would separate the leading explanations.

Avoid generic praise or criticism. “Needs more controls” is incomplete until the missing control and the alternative it tests are named.

## Controls and design

For each unit, identify the controls that are logically required, then distinguish them from controls that merely show technical performance.

Check:

- negative, positive, vehicle, sham, untreated, wild-type, baseline, loading, isotype, mock, and batch controls as relevant;
- whether control and experimental samples share handling, timing, passage, batch, operator, imaging, and analysis conditions;
- randomization, allocation concealment, blinding, exclusion criteria, preregistration, and prespecified endpoints when relevant;
- whether a control rules out the claimed alternative or only confirms that the assay can produce a signal;
- whether perturbation specificity is supported by independent reagents, dose-response, genetic confirmation, or rescue;
- whether rescue restores expression alone or restores the biological function required by the claim;
- whether negative results include a sensitivity or positive-control check.

## Sample structure and independence

Determine the experimental unit before reading the P value.

- Distinguish biological replicates from technical replicates, fields, cells, wells, sections, repeated measures, and pooled samples.
- Detect pseudoreplication when sub-samples are analyzed as independent experimental units.
- Record cohort, litter, animal, donor, batch, plate, and paired structure.
- Check whether `n` refers to independent units and whether exclusions or attrition change it.
- Mark `未报告` when replicate type or unit is not defined.
- Treat power calculations cautiously: absence does not invalidate a result automatically, but imprecision or insensitive null results must limit the conclusion.

## Statistics

Audit the link between design, data structure, and statistical model.

- Match paired designs to paired tests and repeated observations to repeated-measures or mixed models.
- Check distributional assumptions, variance assumptions, transformations, and robust/nonparametric alternatives.
- Check hierarchy and clustering for cells within wells, sections within animals, repeated measurements, batches, and sites.
- Check multiple endpoints, groups, time points, panels, omics features, and post hoc comparisons for multiplicity control.
- Record effect sizes and units. Distinguish SD, SEM, CI, range, and distribution.
- Prefer raw data distributions and uncertainty over significance symbols alone.
- Check whether reported tests match figure legends, methods, and supplement.
- Separate statistical significance, biological magnitude, and mechanistic relevance.
- For omics and screening, inspect normalization, filtering, batch handling, missingness, false-discovery control, and validation on independent data.
- For survival, longitudinal, or diagnostic studies, inspect censoring, proportionality, calibration, discrimination, and validation as applicable.

Do not recompute or reinterpret statistics unless the available data support it. Label any new calculation as `ANALYST` and document assumptions.

## Causality

Assign the strongest causal grade directly supported, not the grade implied by the authors' wording.

| Grade | Minimum interpretation |
| --- | --- |
| `描述` | A state, pattern, or phenomenon is observed |
| `关联` | Variables co-vary; direction and common causes remain unresolved |
| `必要性` | Removing or blocking a factor reduces the outcome under tested conditions |
| `充分性` | Adding or activating a factor produces the outcome under tested conditions |
| `救援` | Restoring a factor reverses the relevant defect; verify that function, not abundance alone, is rescued |
| `直接机制` | Physical/biochemical connection and mechanism are directly demonstrated, with specificity controls |
| `正交验证` | The same proposition survives a meaningfully different method, reagent, or system |

Check reverse causation, common causes, selection effects, collider bias, off-target effects, assay artifacts, and missing intermediate steps. A sequence of adjacent correlations is not a demonstrated mechanism. Necessity does not prove sufficiency; overexpression sufficiency may not establish physiological necessity.

## Alternative explanations and confounding

Name alternatives that could produce the observed result while the focal mechanism is false or incomplete. Prioritize alternatives supported by the design or known assay behavior, not an exhaustive speculative list.

For each leading alternative:

- identify the evidence it also explains;
- state whether an existing control excludes it;
- identify the discriminating experiment;
- state how the main conclusion changes if it remains viable.

Consider baseline imbalance, batch, viability, expression level, cell composition, developmental timing, compensatory pathways, stress responses, measurement saturation, normalization artifacts, regression to the mean, and selective reporting when relevant.

## Reproducibility and data integrity

Check:

- independent biological replication and replication across batches, reagents, operators, or systems;
- protocol detail, reagent identity, code/data availability, accession validity, and reproducible preprocessing;
- consistency among text, figures, legends, methods, and supplements;
- unexplained duplicate images, discontinuities, impossible precision, inconsistent sample counts, or altered endpoints;
- correction, expression of concern, retraction, or version history from authoritative sources.

Do not imply misconduct from an anomaly. State the observation and what clarification or source data would resolve it.

## External validity and conclusion boundaries

State the narrowest domain directly studied:

- species, strain, sex, age, ancestry, cell type, tissue, disease stage, and cohort;
- perturbation type, dose, duration, and timing;
- in vitro, ex vivo, animal, observational human, interventional human, or computational context;
- endpoint type and assay limits.

Flag extrapolation from cell line to organism, animal to human, surrogate to clinical outcome, acute to chronic exposure, one genotype to a population, or engineered overexpression to endogenous physiology. A boundary narrows the conclusion; it does not automatically negate the local result.

## Evidence-chain audit

Reconstruct the paper as linked local propositions. For every link, ask:

1. What prior result motivated this experiment?
2. What local hypothesis was tested?
3. Which result supports it?
4. What alternative remains?
5. What next experiment depends on accepting this link?

Mark a downstream mechanistic claim as dependent when an earlier link is weak. Do not let a strong endpoint rescue an unsupported intermediate mechanism.

## Suggested experiments

Rank suggestions by information gain, not by size or technical impressiveness. Prefer experiments that:

- distinguish two live explanations;
- establish functional rescue rather than abundance rescue;
- test necessity and sufficiency with independent perturbations;
- add an orthogonal readout;
- correct the experimental unit or statistical model;
- replicate in the population or system to which the claim is extrapolated.

For each suggestion, state the competing predictions and how each outcome would change the conclusion.

## Common mistakes

- Restating the authors' limitations without independent analysis.
- Listing every conceivable caveat rather than the few that change interpretation.
- Treating a missing control as fatal without naming its logical role.
- Equating P value with effect magnitude, causality, or reproducibility.
- Calling abundance rescue functional rescue.
- Giving a numeric “quality score” without a validated model.
