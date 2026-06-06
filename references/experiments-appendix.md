# Experiments and Appendix Checklist

## Comparison Table Template

Group rows explicitly:

```text
Same-source published studies
Matched baselines in this work
Broader related studies
Proposed method
```

Recommended columns:

```text
Method | Target/protocol | Features | Split/CV | Accuracy | Macro-F1 or R2 | Note
```

Rules:

- Put citations in method names.
- Use `--` for unreported values.
- Do not convert accuracy into macro-F1.
- State whether numbers are holdout, fold mean, best fold, or repeated CV.
- Put the proposed model last.
- Bold only values under a matched protocol.
- Add a note when label construction differs.

## Result Interpretation Template

Use:

> Under the matched protocol, MODEL reaches METRIC, compared with BASELINE. The absolute difference is X points. Because TEST is non-significant / protocols differ, this is interpreted as competitive performance rather than universal superiority.

Avoid:

> MODEL significantly outperforms all existing methods.

unless the statistical and protocol evidence truly supports it.

## Multi-Task Reporting

For each task record:

- Task ID.
- Label/objective.
- Feature protocol.
- Model.
- Accuracy or R2.
- Macro-F1, MAE, RMSE as applicable.
- Mean fit time.

Discuss task dependence explicitly. A model can lead on a threshold-derived binary task and lose on original multiclass labels.

## Appendix Algorithm Template

Each algorithm should contain:

```text
Require: data, feature sets, parameters, seed
Ensure: prediction, representation, or audit output
1. Isolate data and remove target-derived fields.
2. Split raw data.
3. Fit preprocessing on training data only.
4. Construct the proposed representation.
5. Fit the supervised component.
6. Predict and save artifacts.
7. Return outputs.
```

Add a second algorithm for the proposed feature/model construction when the first algorithm is pipeline-level.

## Recommended Appendix Structure

### A.1 Reproducible Implementation

- Fold-local execution.
- Pipeline algorithm.
- Feature-construction algorithm.
- Final configuration.
- Isolation audit.

### A.2 Component Controls

- Full holdout metrics.
- Hybrid versus pure readout.
- Entanglement/no-entanglement.
- Per-class diagnostics.

### A.3 Robustness

- Finite shots or stochastic sampling.
- Random seeds.
- Input noise.
- Training-size sensitivity.

### A.4 Resource and Search Diagnostics

- Runtime and parameter counts.
- Topology comparisons.
- Search landscape.
- State clearly that search results are diagnostic, not independent confirmation.

### A.5 Provenance

- Dataset relationship.
- Leakage fields excluded.
- Code and cached artifact index.
- Calibration or confidence diagnostics when relevant.

## Evidence Triage

Keep in the main paper:

- Main matched comparison.
- Essential multitask evidence.
- One key interpretability panel.
- Evidence needed to support the title or central claim.

Move to appendix:

- Hyperparameter search histories.
- Repeated controls.
- Large per-class tables.
- Resource details.
- Extra confusion matrices.
- Diagnostic plots.

Delete:

- Redundant isolated bar charts.
- Decorative diagrams without a methodological role.
- Tables with no quantitative values.
- Results that cannot be traced to artifacts.

