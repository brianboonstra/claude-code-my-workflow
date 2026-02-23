---
name: data-analysis
description: End-to-end data analysis workflow — R scripts for statistical analysis, or Python/Jupyter notebooks for course graphics and market data. Produces publication-ready tables and figures.
disable-model-invocation: true
argument-hint: "[dataset path or description of analysis goal]"
allowed-tools: ["Read", "Grep", "Glob", "Write", "Edit", "Bash", "Task"]
---

# Data Analysis Workflow

Run an end-to-end data analysis in R or Python/Jupyter, producing publication-ready output.

**Input:** `$ARGUMENTS` — a dataset path (e.g., `data/spreads.csv`) or a description of the analysis goal (e.g., "plot EWMA volatility cones for ES futures").

**Choose the appropriate path:**
- **R path:** statistical analysis, regressions, panel data, portfolio math
- **Python/Jupyter path:** course graphics, market data fetching, ML models, crypto data

---

## Path A: R Analysis

### Constraints

- Follow `.claude/rules/r-code-conventions.md` (palette, theme, finance pitfalls)
- Save all scripts to `scripts/R/` with descriptive names
- Save all outputs (figures, tables, RDS) to `output/`
- Use `saveRDS()` for every computed object
- Run `r-reviewer` on the generated script before presenting results

### Phases

1. **Setup** — read conventions, create R script with header, `library()`, `set.seed(YYYYMMDD)`, `dir.create()`
2. **EDA** — summary stats, distributions, time plots, group comparisons → `output/diagnostics/`
3. **Main analysis** — regressions (`fixest` for panel, `lm`/`glm` for cross-section), clustered SEs (document why)
4. **Output** — `modelsummary` tables (`.tex` + `.html`), `ggplot2` figures with `theme_finm`, `bg = "transparent"`, explicit dimensions
5. **Save and review** — `saveRDS()` all objects, run `r-reviewer` agent, fix Critical/High issues

### R Script Structure

```r
# ============================================================
# [Descriptive Title]
# Purpose: [What this script does]
# Inputs:  [Data files]
# Outputs: [Figures, tables, RDS files]
# ============================================================

# 0. Setup ----
library(tidyverse)
library(fixest)
library(modelsummary)

set.seed(20241015)  # YYYYMMDD format

dir.create("output/analysis", recursive = TRUE, showWarnings = FALSE)

# 1. Data Loading ----
# 2. Exploratory Analysis ----
# 3. Main Analysis ----
# 4. Tables and Figures ----
# 5. Export ----
```

---

## Path B: Python / Jupyter Notebook (Course Graphics)

### Constraints

- **New course graphics notebooks go in `tex/nb_tex_graphics/`** with mnemonic filenames
  (e.g., `ewma_vol_cones_ES_futures.ipynb`, not `analysis.ipynb`)
- **Python env:** `/Users/brian/6qts` conda environment
- **API keys / secrets:** Use `BrianBoonstraPrivateKeys` from `~/python_startup_config.py` — never hardcode keys
- **No absolute paths** — use relative paths or path construction from `__file__`
- **Figures saved to disk** — not just displayed inline (use `fig.savefig(...)`)
- **Notebook must run top-to-bottom** without manual intervention

### Phases

1. **Setup cell** — imports, load `python_startup_config.py` for keys, define output directory
2. **Data loading cell(s)** — fetch or load data; show shape, dtypes, first rows
3. **Analysis cell(s)** — computation; keep data and analysis separate
4. **Visualization cell(s)** — create figures; save to `tex/nb_tex_graphics/` as both `.png` and `.pdf`
5. **Execute and verify** — run notebook end-to-end using:
   ```bash
   cd /Users/brian/Library/Mobile\ Documents/com~apple~CloudDocs/pyprojects/tex33150
   conda run -n 6qts jupyter nbconvert --to notebook --execute --inplace \
       tex/nb_tex_graphics/your_notebook.ipynb
   ```
6. **Review** — run `py-reviewer` on the notebook

### Notebook Structure

```python
# Cell 1: Setup
import sys, os
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib as mpl

# Load secrets (API keys, etc.)
exec(open(os.path.expanduser("~/python_startup_config.py")).read())
# BrianBoonstraPrivateKeys is now available

OUTPUT_DIR = "tex/nb_tex_graphics"
os.makedirs(OUTPUT_DIR, exist_ok=True)

# Figure style
mpl.rcParams.update({
    "figure.dpi": 150,
    "font.size": 12,
    "axes.titlesize": 13,
    "axes.labelsize": 12,
})
NAVY   = "#1f4e79"
GOLD   = "#c9a84c"
GRAY   = "#525252"

# Cell 2: Data loading (clearly separated from analysis)
# ...

# Cell 3: Analysis
# ...

# Cell 4: Figures — save to disk
fig, ax = plt.subplots(figsize=(9, 5))
# ... plotting code ...
fig.savefig(f"{OUTPUT_DIR}/mnemonic_description.png", dpi=150, bbox_inches="tight")
fig.savefig(f"{OUTPUT_DIR}/mnemonic_description.pdf", bbox_inches="tight")
plt.show()
```

---

## Important (Both Paths)

- **No look-ahead.** Data at time `t` must not use information from `t+1` or later.
- **Return convention must be stated.** Arithmetic or log? Daily? Annualized?
- **Reproduce, don't guess.** If the user specifies a formula or chart style, implement exactly that.
- **Show your work.** Print data shapes and summary stats before analysis.
- **Use relative paths.** All paths relative to repository root.
