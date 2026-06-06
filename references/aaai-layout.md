# AAAI Two-Column Layout Rules

## Authority

Treat `aaai20xx.sty` and `aaai20xx.bst` as authoritative. A reference paper may teach writing structure, but it may use IJCAI, journal, or custom formatting.

Do not change:

- Page size and margins.
- Main font size.
- Column width or separation.
- Official heading style.
- Official bibliography style.

## Diagnostic Order for Blank Space

Before changing line spacing, inspect:

1. Forced `[H]` floats.
2. `\clearpage` and `\FloatBarrier`.
3. Pending `figure*` or `table*`.
4. Graphic aspect ratio.
5. Caption length.
6. `\flushbottom` stretching.
7. Actual `\baselineskip` or `\parskip`.

Blank space is usually a float-placement problem, not a line-spacing problem.

## Float Selection

- Use `figure*` and `table*` only for genuinely two-column content.
- Use single-column figures for compact circuits, small ablations, and narrow plots.
- Use `[t]` or `[!t]` for ordinary floats.
- Use `[H]` sparingly when exact order matters and the page has enough surrounding text.
- Avoid converting all floats to top placement in one edit; it can reorder algorithms and create float-only pages.

## Dense Multi-Panel Figures

- Match width to the number of panels.
- Reduce internal whitespace in the plotting script before shrinking text in LaTeX.
- Prefer a wide, shallow aspect ratio for two-column multi-model figures.
- Check axis labels at the final PDF scale.
- Avoid stacking two full-width figures unless the page remains readable.

## Local Appendix Compactness

If only the appendix needs tighter rhythm, scope the change:

```latex
\clearpage
\appendix
\begingroup
\raggedbottom
\renewcommand{\baselinestretch}{0.96}\selectfont
\setlength{\parskip}{0pt}
% Optional local section spacing definitions.
\section{Appendix}
...
\clearpage
\endgroup
\bibliography{references}
```

Use a modest factor such as `0.96`; do not globally shrink the manuscript. Keep appendix floats in their established positions if layout stability is a user requirement.

`\raggedbottom` may leave natural whitespace at the bottom of a column, but prevents `\flushbottom` from creating large artificial gaps between headings, paragraphs, algorithms, and tables.

## References

Use the official AAAI `.bst`. Do not imitate bracketed IJCAI reference labels merely because a reference paper uses them.

Check each BibTeX entry for:

- Correct type: article, proceedings paper, book, dataset, report, preprint.
- Complete authors or editors.
- Protected capitalization for acronyms and proper nouns.
- Journal/conference, year, volume, issue, pages/article number.
- DOI.
- No duplicated arXiv identifier.

## Compile and Render

Use a fresh job name:

```powershell
pdflatex -jobname=paper_check -interaction=nonstopmode -halt-on-error main.tex
bibtex paper_check
pdflatex -jobname=paper_check -interaction=nonstopmode -halt-on-error main.tex
pdflatex -jobname=paper_check -interaction=nonstopmode -halt-on-error main.tex
```

Check:

```powershell
Select-String paper_check.log -Pattern 'Overfull|undefined|Float too large'
pdfinfo paper_check.pdf
pdftoppm -png -r 100 paper_check.pdf rendered/page
```

Inspect every rendered page. Verify:

- Page 1 contains title, abstract, and Introduction in the correct order.
- No body sentence appears before its section.
- Algorithms remain after the appendix heading.
- Captions stay with the correct figures.
- Tables do not cross column boundaries.
- References start on the intended page.
- No page has accidental large blank regions.

If `main.pdf` is locked, copy the verified build to `main_build.pdf` and report the lock instead of terminating the PDF viewer.

