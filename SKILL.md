---
name: aaai-paper-writing
description: Revise, restructure, and visually validate LaTeX manuscripts for AAAI submission. Use when Codex must imitate the writing logic of a reference paper without copying it; rewrite Abstract, Introduction, Related Work, Preliminaries, Method, Experiments, Conclusion, or Appendix; organize formulas, algorithms, comparison tables, figures, and references; preserve a stable AAAI two-column layout; or compile and inspect an aaai20xx manuscript page by page.
---

# AAAI Paper Writing

## Objective

Turn an existing technical manuscript into a concise, defensible AAAI paper while preserving factual accuracy, reproducibility, and a stable two-column layout. Learn structural habits from a reference paper, not its wording.

## Required Inputs

Locate these before editing:

- The manuscript source, normally `main.tex`.
- The compiled manuscript PDF.
- The official `aaai20xx.sty` and `aaai20xx.bst`.
- Any reference paper named by the user.
- Experiment artifacts: CSV metrics, predictions, plots, configuration files, and code.
- The bibliography database.

If a result, formula, dataset split, or model component can be verified from code or artifacts, verify it before writing.

## End-to-End Workflow

### 1. Establish a Stable Baseline

Compile the current manuscript under a fresh job name. Record:

- Page count.
- Section order and page locations.
- Figure and table positions.
- Overfull boxes, undefined references, and float warnings.
- Pages with large blank regions or float-only layouts.

Render every page to images before changing layout. Never use an old PDF as evidence for the current source.

### 2. Deconstruct the Reference Paper

Extract its text with layout preservation. Analyze only transferable structure:

- The purpose of each section.
- Paragraph order and average paragraph length.
- How related work is grouped.
- Where formulas first appear.
- How experiments use inline labels such as **Datasets.**, **Implementation details.**, and **Evaluation metrics.**
- Whether captions carry interpretation or the body does.
- How the appendix motivates, specifies, and interprets supplementary evidence.

Do not copy sentences, domain claims, citations, or formatting that conflicts with the official AAAI template.

Read [references/section-writing.md](references/section-writing.md) before substantial rewriting.

### 3. Audit the Scientific Claims

Build a protocol map before comparing results:

| Item | Record |
|---|---|
| Dataset source/version | Exact public source and local file |
| Target | Binary, multiclass, regression, threshold-derived, etc. |
| Features | Full set, selected subset, transformed features |
| Split | Holdout ratio, seed, CV folds/repeats |
| Leakage controls | Duplicate isolation and fold-local preprocessing |
| Primary metric | Macro-F1, accuracy, R2, MAE, etc. |

Never rank results from different label definitions, feature sets, splits, or objectives as if they were directly comparable. Mark rows as matched, same-source but different protocol, or broader context.

### 4. Rewrite the Narrative

Use a compact AAAI rhythm:

- Introduction: background, unresolved gap, proposed idea, contributions.
- Related Work: two to four method-relevant research streams; end each stream by locating this work.
- Preliminaries: only definitions used immediately by Method.
- Method: follow the actual data flow and introduce notation once.
- Experiments: settings first, then tables/figures, then restrained interpretation.
- Conclusion: answer the research question, state limits, avoid repeating every score.

Prefer short direct paragraphs. Delete repeated motivation, repeated result narration, defensive filler, and claims already carried by captions or tables.

### 5. Align Method with Code

Read the implementation before strengthening Method. Every equation must map to an actual operation:

- Input selection and preprocessing.
- Encoding or feature transformation.
- Model block or circuit topology.
- Feature fusion.
- Objective, weights, and readout.
- Prediction rule.

Explain the innovation through a coherent sequence of equations, not by adding unrelated textbook formulas. Distinguish the proposed method from ablations and diagnostic baselines.

### 6. Organize Experimental Evidence

Use large comparison tables only when they answer a clear question. Group rows by protocol, not by visual convenience. Put the proposed method last within the relevant matched group and bold only legitimate best values.

Prefer information-dense multi-model panels over isolated favorable plots. Keep:

- Confusion matrices for class-specific errors.
- Cross-validation or repeated-run distributions.
- Ablations tied to a method claim.
- Runtime/resource evidence for efficiency claims.
- Interpretability figures that distinguish raw, transformed, and proposed feature blocks.

Move diagnostic, noisy, redundant, or protocol-mismatched evidence to the appendix.

Read [references/experiments-appendix.md](references/experiments-appendix.md) when editing results or supplementary material.

### 7. Build a Real Appendix

Start the appendix on a new page. Do not merely stack leftover figures and tables.

Use this progression when evidence exists:

1. Reproducible implementation details.
2. Algorithm workflows with Require/Ensure and numbered steps.
3. Component and readout controls.
4. Robustness and finite-sampling checks.
5. Resource/search diagnostics.
6. Data isolation and experiment provenance.

For every appendix item, state:

- Why it is included.
- What protocol produced it.
- What it shows.
- What it does not prove.

### 8. Preserve AAAI Layout

Treat the official style and bibliography files as authoritative. Do not imitate another conference's citation labels, margins, fonts, or heading definitions.

Before changing spacing, diagnose whether the apparent gap comes from:

- `\flushbottom` stretch.
- `[H]` forced floats.
- A float barrier or `\clearpage`.
- Oversized graphics or captions.
- A double-column float queue.
- Actual line or paragraph spacing.

Prefer moving or resizing the responsible float over global spacing changes. If the user requests appendix-only compactness, scope changes inside a group after `\appendix` and end the group before references.

Read [references/aaai-layout.md](references/aaai-layout.md) before modifying LaTeX layout.

### 9. Compile and Inspect Every Page

After each meaningful revision:

1. Compile under a fresh job name.
2. Run BibTeX.
3. Compile twice more.
4. Check logs for overfull boxes and undefined references.
5. Render all pages.
6. Inspect each page at readable resolution.
7. Confirm section order, captions, float positions, text flow, and references.

If a PDF is locked, write the verified build to `main_build.pdf`; do not kill the user's reader process.

## Editing Rules

- Keep existing experiments and user changes unless correction is necessary.
- Do not fabricate citations, metrics, significance, hardware runs, or external validation.
- Do not describe a hybrid model as a pure quantum model.
- Do not claim quantum advantage when matched statistical tests are non-significant.
- Do not present WQI-derived performance as ecological generalization without qualification.
- Do not move figures solely to fill space if it destroys narrative coherence, unless the user explicitly prioritizes layout.
- Do not alter official AAAI margins, font size, column width, or bibliography style.
- Do not solve blank space by increasing line spacing.
- Do not globally compress the manuscript before testing a local fix.
- Do not leave appendix algorithms unexplained or figures uninterpreted.

## Completion Criteria

Finish only when:

- Claims match code and artifacts.
- Direct comparisons use matched protocols.
- Equations explain the actual model.
- The appendix contains reproducible procedures.
- AAAI style files remain authoritative.
- Every page has been visually inspected.
- There are no overfull boxes or undefined references.
- The final verified PDF and source are clearly identified.

