# CLAUDE.MD -- Quantitative Trading Strategies Course Design And Presentations

**Project:** Quantitative Trading Strategies Course Design And Presentations
**Institution:** University of Chicago — Financial Mathematics (FINM 33150)
**Branch:** main

---

## Core Principles

- **Plan first** -- enter plan mode before non-trivial tasks; save plans to `quality_reports/plans/`
- **Verify after** -- compile/render and confirm output at the end of every task
- **Single source of truth** -- LaTeX `.tex` files in `tex/` are authoritative; Quarto `.qmd` derives from them
- **Quality gates** -- nothing ships below 80/100
- **[LEARN] tags** -- when corrected, save `[LEARN:category] wrong → right` to MEMORY.md

---

## Folder Structure

```
tex33150/
├── CLAUDE.md                    # This file
├── .claude/                     # Rules, skills, agents, hooks
├── Bibliography_base.bib        # Centralized bibliography (at repo root)
├── Preambles/                   # Scaffolded; unused (preamble lives in tex/)
├── Slides/                      # Scaffolded; unused (slides live in tex/)
├── Quarto/                      # Future RevealJS .qmd files (currently unused)
├── docs/                        # GitHub Pages (auto-generated)
├── tex/                         # LaTeX source: lectures + problem sets
│   ├── FINM33150StandardPreamble.tex   # Master preamble (all .tex files input this)
│   ├── 01_Introduction_To_Quant_Trading.tex
│   ├── ...
│   ├── ProblemSets/             # Homework .tex files (~42 assignments)
│   └── nb_tex_graphics/         # Jupyter notebooks producing course figures
├── nb_qts_llm/                  # Legacy research notebooks (~51 .ipynb files)
├── scripts/                     # Utility scripts + R code
├── quality_reports/             # Plans, session logs, merge reports
├── explorations/                # Research sandbox (see rules)
├── templates/                   # Session log, quality report templates
└── master_supporting_docs/      # Papers and existing slides
```

---

## Commands

```bash
# LaTeX (3-pass, XeLaTeX only)
# Preamble (FINM33150StandardPreamble.tex) is in tex/ — compile from there
cd tex && xelatex -interaction=nonstopmode file.tex
BIBINPUTS=..:$BIBINPUTS bibtex file
xelatex -interaction=nonstopmode file.tex
xelatex -interaction=nonstopmode file.tex

# Python / Jupyter (course graphics in tex/nb_tex_graphics/)
conda run -n 6qts jupyter nbconvert --to notebook --execute --inplace notebook.ipynb

# Deploy Quarto to GitHub Pages (future capability)
./scripts/sync_to_docs.sh LectureN

# Quality score
python scripts/quality_score.py tex/file.tex
```

---

## Quality Thresholds

| Score | Gate | Meaning |
|-------|------|---------|
| 80 | Commit | Good enough to save |
| 90 | PR | Ready for deployment |
| 95 | Excellence | Aspirational |

---

## Python Environment

```
Base conda:  /Users/brian/6conda
Active env:  /Users/brian/6qts       (use for all course notebooks)
Secrets:     ~/python_startup_config.py  →  BrianBoonstraPrivateKeys dict
```

**Rule:** Never hardcode API keys or tokens. All secrets via `BrianBoonstraPrivateKeys`.

---

## Skills Quick Reference

| Command | What It Does |
|---------|-------------|
| `/compile-latex [file]` | 3-pass XeLaTeX + bibtex from tex/ |
| `/deploy [LectureN]` | Render Quarto + sync to docs/ (future) |
| `/extract-tikz [LectureN]` | TikZ → PDF → SVG |
| `/proofread [file]` | Grammar/typo/overflow review |
| `/visual-audit [file]` | Slide layout audit |
| `/pedagogy-review [file]` | Narrative, notation, pacing review |
| `/review-r [file]` | R code quality review |
| `/py-review [file]` | Python/Jupyter notebook review |
| `/nb-health [dir]` | Audit notebook dir: classify + triage |
| `/qa-quarto [LectureN]` | Adversarial Quarto vs Beamer QA (future) |
| `/slide-excellence [file]` | Combined multi-agent review |
| `/translate-to-quarto [file]` | Beamer → Quarto translation (future) |
| `/validate-bib` | Cross-reference citations |
| `/devils-advocate` | Challenge slide design |
| `/create-lecture` | Full lecture creation |
| `/commit [msg]` | Stage, commit, PR, merge |
| `/lit-review [topic]` | Literature search + synthesis |
| `/research-ideation [topic]` | Research questions + strategies |
| `/interview-me [topic]` | Interactive research interview |
| `/review-paper [file]` | Manuscript review |
| `/data-analysis [dataset]` | End-to-end R or Python analysis |

---

## LaTeX Preamble Macros (FINM33150StandardPreamble.tex)

All `.tex` files: `\def\FINMIsSlides{1}` (slides mode) then `\input{FINM33150StandardPreamble}`.
Omit `\def\FINMIsSlides{1}` to compile as article/notes (8.5×11in).

### Structural Macros

| Macro | Slides | Article |
|-------|--------|---------|
| `\Section{t}` / `\Subsection{t}` / `\Subsubsection{t}` | New page + centered title | `\section` / `\subsection` / `\subsubsection` |
| `\nextframe{title}` | New page + centered | no-op |
| `\beginframe{t}` / `\stopframe` | `\begin{frame}` / `\end{frame}` | no-op |
| `\SlidesOnly{content}` | Rendered | Suppressed |
| `\Footnote{text}` | Suppressed | `\footnote` |

### Math / Notation Macros

| Macro | Renders As | Notes |
|-------|-----------|-------|
| `\Expectation{X}` | 𝔼[X] | Bold expectation |
| `\expectation` | 𝔼 | Bold E symbol |
| `\indicator` | 𝟙 | Bold indicator function |
| `\reals` | ℝ | Bold reals |
| `\vect{x}` | **x** | Bold vector |
| `\beq` / `\eeq` | `\begin{equation}` / `\end{equation}` | Shorthand |
| `\argmin` / `\argmax` | arg min / arg max | Math operators |
| `\defn{term}` | *term* (red italic) | Definition highlight |
| `\mathcolor{color}{expr}` | Colored expression | Deprecated, still works |
| `\tikzmark{name}` / `\DrawBox[opt]{a}{b}{label}` | Anchor / red box | Equation annotation |

---

## Beamer Custom Environments

| Environment | Effect | Use Case |
|-------------|--------|----------|
| `finm33150` | Class slide framing | Future theme (not yet active) |

## Quarto CSS Classes

| Class | Effect | Use Case |
|-------|--------|----------|
| `.finm33150` | Class slide styling | Future theme (not yet active) |

---

## Current Project State

| # | TeX File | Key Content |
|---|----------|-------------|
| 1 | `01_Introduction_To_Quant_Trading.tex` | What is quant trading; sources of profit; risk |
| 2 | `02_A_Simple_Quant_Trading_Strategy_Example_Spread_Trading.tex` | Spread trading as strategy + control |
| 3 | `03_Backtesting_Basics.tex` | Backtesting methodology and pitfalls |
| 4 | `04-Parameter_Reversion_And_Cones.tex` | Mean reversion; cones of uncertainty |
| 5 | `05_Tick_Level_Analysis.tex` | High-frequency data analysis |
| 6 | `06_The_Carry_Trade.tex` | FX carry; yield-based strategies |
| 7 | `07_CombiningModels.tex` | Signal combination; ensemble methods |
| 8 | `08_Exponentially_Weighted_Statistics.tex` | EWMA; decay factors; online updates |
| 9 | `09_Alpha_Trading.tex` | Alpha generation; information ratio |
| 10 | `10_Cryptotoken_Markets.tex` | Cryptocurrency market structure |
| 11 | `11_Execution_Analysis.tex` | Transaction costs; implementation shortfall |

**Problem Sets:** ~42 `.tex` files in `tex/ProblemSets/`
**Legacy Notebooks:** ~51 `.ipynb` in `nb_qts_llm/` (health varies; use `/nb-health` to audit)
**Course Graphics:** New notebooks in `tex/nb_tex_graphics/` (mnemonic names, publication quality)
