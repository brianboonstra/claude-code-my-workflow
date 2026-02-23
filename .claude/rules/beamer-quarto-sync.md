---
paths:
  - "tex/**/*.tex"
  - "Quarto/**/*.qmd"
---

# LaTeX → Quarto Auto-Sync Rule

**Every edit to a `.tex` file MUST be immediately synced to the corresponding Quarto `.qmd` file — automatically, without the user asking.** This is non-negotiable **when the Quarto file exists**.

> **Current status:** Quarto translations are not yet created for any lecture. The sync rule will become mandatory once Quarto files are added. For now, note the mapping below for future use.

## The Rule

When you modify a `.tex` file AND the corresponding `.qmd` file exists, you MUST also apply the equivalent change to the Quarto file **in the same task**, before reporting completion. Do NOT wait to be asked.

## Lecture Mapping

| # | LaTeX (in tex/) | Quarto (in Quarto/) | Status |
|---|-----------------|---------------------|--------|
| 1 | `01_Introduction_To_Quant_Trading.tex` | `Quarto/01_Introduction_To_Quant_Trading.qmd` | Not yet created |
| 2 | `02_A_Simple_Quant_Trading_Strategy_Example_Spread_Trading.tex` | `Quarto/02_Spread_Trading.qmd` | Not yet created |
| 3 | `03_Backtesting_Basics.tex` | `Quarto/03_Backtesting_Basics.qmd` | Not yet created |
| 4 | `04-Parameter_Reversion_And_Cones.tex` | `Quarto/04_Parameter_Reversion_And_Cones.qmd` | Not yet created |
| 5 | `05_Tick_Level_Analysis.tex` | `Quarto/05_Tick_Level_Analysis.qmd` | Not yet created |
| 6 | `06_The_Carry_Trade.tex` | `Quarto/06_The_Carry_Trade.qmd` | Not yet created |
| 7 | `07_CombiningModels.tex` | `Quarto/07_Combining_Models.qmd` | Not yet created |
| 8 | `08_Exponentially_Weighted_Statistics.tex` | `Quarto/08_EWMA_Statistics.qmd` | Not yet created |
| 9 | `09_Alpha_Trading.tex` | `Quarto/09_Alpha_Trading.qmd` | Not yet created |
| 10 | `10_Cryptotoken_Markets.tex` | `Quarto/10_Cryptotoken_Markets.qmd` | Not yet created |
| 11 | `11_Execution_Analysis.tex` | `Quarto/11_Execution_Analysis.qmd` | Not yet created |

## Workflow (When Quarto File Exists)

1. Apply fix to `.tex` file in `tex/`
2. **Immediately** apply equivalent fix to Quarto `.qmd` in `Quarto/`
3. Compile LaTeX: 3-pass xelatex from `tex/`
4. Render Quarto: `./scripts/sync_to_docs.sh LectureN`
5. Only then report task complete

## LaTeX → Quarto Translation Reference

| FINM33150 LaTeX Macro | Quarto Equivalent |
| --------------------- | ----------------- |
| `\defn{term}` | `[*term*]{style="color: red;"}` |
| `\Section{title}` | `## title` (slide break) |
| `\Subsection{title}` | `## title` |
| `\Expectation{X}` | `$\mathbb{E}[X]$` |
| `\indicator` | `$\mathbf{1}$` |
| `\vect{x}` | `$\boldsymbol{x}$` |
| `\begin{frame}{title}` | `## title` |
| `\item text` | `- text` |
| `$formula$` | `$formula$` (same) |
| `\textcolor{red}{text}` | `[text]{style="color: red;"}` |

## When NOT to Sync

- Quarto file doesn't exist yet (see status table above)
- Change is LaTeX-only infrastructure (preamble changes, FINM33150StandardPreamble.tex)
- Explicitly told to skip Quarto sync

## Enforcement

Before marking any `.tex` editing task as complete, check:
> "Does a corresponding Quarto file exist? Did I also update it?"

If the answer is yes/no respectively, **you are NOT done.**

## When to Update This Table

After creating a new Quarto translation, update the Status column to "Created".
