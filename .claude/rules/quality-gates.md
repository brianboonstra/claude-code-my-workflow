---
paths:
  - "tex/**/*.tex"
  - "Quarto/**/*.qmd"
  - "scripts/**/*.R"
  - "tex/nb_tex_graphics/**/*.ipynb"
---

# Quality Gates & Scoring Rubrics

## Thresholds

- **80/100 = Commit** -- good enough to save
- **90/100 = PR** -- ready for deployment
- **95/100 = Excellence** -- aspirational

## Quarto Slides (.qmd)

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | Compilation failure | -100 |
| Critical | Equation overflow | -20 |
| Critical | Broken citation | -15 |
| Critical | Typo in equation | -10 |
| Major | Text overflow | -5 |
| Major | TikZ label overlap | -5 |
| Major | Notation inconsistency | -3 |
| Minor | Font size reduction | -1 per slide |
| Minor | Long lines (>100 chars) | -1 (EXCEPT documented math formulas) |

## R Scripts (.R)

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | Syntax errors | -100 |
| Critical | Domain-specific bugs (look-ahead, survivorship bias) | -30 |
| Critical | Hardcoded absolute paths | -20 |
| Major | Missing set.seed() | -10 |
| Major | Missing figure generation | -5 |

## LaTeX Slides (.tex in tex/)

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | XeLaTeX compilation failure | -100 |
| Critical | Undefined citation | -15 |
| Critical | Overfull hbox > 10pt | -10 |

## Jupyter Notebooks (.ipynb in tex/nb_tex_graphics/)

**Tier 1 — course graphics notebooks (publication quality):**

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | Kernel / execution error | -100 |
| Critical | Hardcoded API key or secret in code | -50 |
| Critical | Hardcoded absolute path | -20 |
| Major | Non-idempotent: re-run changes results | -15 |
| Major | Figure not saved to disk (only displayed inline) | -10 |
| Major | Missing top-to-bottom execution (cells depend on manual state) | -10 |
| Minor | No markdown docstring explaining notebook purpose | -5 |
| Minor | Output cells missing (notebook not been executed) | -3 |

**Note:** `nb_qts_llm/` notebooks are assessed by `/nb-health` (health/deprecation), not this rubric.

## Enforcement

- **Score < 80:** Block commit. List blocking issues.
- **Score < 90:** Allow commit, warn. List recommendations.
- User can override with justification.

## Quality Reports

Generated **only at merge time**. Use `templates/quality-report.md` for format.
Save to `quality_reports/merges/YYYY-MM-DD_[branch-name].md`.

## Tolerance Thresholds (Quantitative Finance)

| Quantity | Tolerance | Rationale |
|----------|-----------|-----------|
| Signal correlations | 1e-6 | Floating-point precision in factor models |
| Sharpe ratio (replications) | 1e-4 | Accounting for MC simulation variability |
| Portfolio weights (MVO) | 1e-6 | Optimizer convergence tolerance |
| Return series (daily) | 1e-8 | No excuse for arithmetic errors |
| PnL replication | 1e-4 | Rounding in price data acceptable |
