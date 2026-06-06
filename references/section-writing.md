# AAAI Section Writing Patterns

## Contents

1. Abstract
2. Introduction
3. Related Work
4. Preliminaries
5. Method
6. Experiments
7. Conclusion
8. Caption and prose division

## Abstract

Use one continuous paragraph:

1. State the practical or scientific problem.
2. Identify the methodological gap.
3. Name the proposed method and its defining mechanism.
4. State the evaluation scope and leakage controls.
5. Report only the strongest essential matched results.
6. Give the honest interpretation and principal limitation.

Avoid citation lists, broad literature surveys, unexplained acronyms, and more than two or three numerical comparisons.

## Introduction

Use four conceptual paragraphs:

1. **Context and importance.** Establish the task and why it matters.
2. **Gap.** Explain why existing strong results do not settle the question.
3. **Proposed direction.** Introduce the design choice and why it addresses the gap.
4. **Paper statement and contributions.** Name the method and summarize three contributions.

Contributions should cover method, evaluation discipline, and scientific evidence. Avoid listing ordinary implementation steps as contributions.

## Related Work

Open with one sentence naming the streams reviewed. Use two to four bold inline headings or paragraphs. A useful pattern is:

- Domain-specific modelling.
- Core method family.
- Closest architectural or representation family.

Within each stream:

1. Establish the main approach.
2. Cite representative work.
3. State the unresolved limitation.
4. End with how the present paper differs.

Do not report a long sequence of isolated paper summaries.

## Preliminaries

Include only concepts immediately required by Method:

- Task setting and notation.
- The minimum mathematical operation needed later.
- The output or measurement used as a feature.

Do not turn Preliminaries into a textbook chapter.

## Method

Begin with a short overview that follows the figure and data flow. Then use subsections in implementation order:

1. Inputs and preprocessing.
2. Core representation or model block.
3. Feature fusion or interaction.
4. Objective/readout.
5. Prediction.

Introduce each symbol once. Put motivations before equations and interpretations after them. Keep ablations in Experiments unless they are necessary to define the method.

## Experiments

Start directly with inline labels:

**Datasets.** Source, versions, sample counts, targets, excluded leakage fields.

**Feature protocols.** Full and selected feature sets, with reasons.

**Implementation details.** Models, hyperparameters, seeds, software, simulator/hardware.

**Evaluation metrics.** Primary and secondary metrics, holdout and CV design.

Then present the main comparison before diagnostic analyses. Report result differences in absolute points and avoid repeating every table cell.

## Conclusion

Use one or two compact paragraphs:

- Restate the method and central result.
- State where it wins and where it does not.
- Give the scientific interpretation.
- Name the most important external-validity limitation and future test.

Do not introduce new experiments or citations.

## Caption and Prose Division

Use longer captions when the figure needs protocol context or panel definitions. The body should then explain only:

- The main pattern.
- The implication.
- Any caveat.

Do not describe every color, marker, or matrix cell twice.

