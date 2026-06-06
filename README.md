# aaai-paper-writing

A reusable Codex skill for revising, structuring, and visually validating
LaTeX manuscripts submitted to AAAI.

## Capabilities

- Deconstructs a reference paper's writing logic without copying its text.
- Rewrites Abstract, Introduction, Related Work, Preliminaries, Method,
  Experiments, Conclusion, and Appendix.
- Aligns mathematical descriptions with the actual implementation.
- Organizes protocol-aware experiment tables and multi-panel figures.
- Converts supplementary evidence into reproducible appendix algorithms.
- Preserves the official AAAI two-column template and bibliography style.
- Compiles and visually inspects every PDF page before completion.

## Structure

```text
aaai-paper-writing/
|-- SKILL.md
|-- agents/
|   `-- openai.yaml
`-- references/
    |-- aaai-layout.md
    |-- experiments-appendix.md
    `-- section-writing.md
```

## Installation

Copy or clone this repository into the Codex skills directory:

```powershell
git clone https://github.com/acsa1-de/aaai-paper-writing.git `
  "$env:USERPROFILE\.codex\skills\aaai-paper-writing"
```

## Usage

Invoke the skill explicitly:

```text
Use $aaai-paper-writing to revise this manuscript for concise AAAI-style
writing and stable two-column layout.
```

The skill is intended specifically for AAAI submissions. Official
`aaai20xx.sty` and `aaai20xx.bst` files remain authoritative.
