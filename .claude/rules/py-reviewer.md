---
paths:
  - "tex/nb_tex_graphics/**/*.ipynb"
  - "nb_qts_llm/**/*.ipynb"
  - "**/*.py"
---

# Python / Jupyter Code Standards

Two notebook populations with different quality tiers.

---

## Tier 1: Course Graphics Notebooks (`tex/nb_tex_graphics/`)

**Standard:** Publication quality — equivalent to a production data pipeline.

### Reproducibility (Hard Requirements)

- Notebook runs **top-to-bottom without manual intervention**
- All cells execute in order; no hidden state from manual execution
- Figures saved to disk (`.png` + `.pdf`) — not just displayed inline
- No absolute paths — use relative paths from repo root or `os.path.dirname(__file__)`
- No hardcoded API keys or tokens anywhere in code (use `BrianBoonstraPrivateKeys`)
- Output directory created programmatically: `os.makedirs(OUTPUT_DIR, exist_ok=True)`

### Data Loading

- Separate data loading cells from analysis cells
- Log data shape, dtypes, and first rows after loading
- Document the data source in a markdown cell (vendor, date range, frequency)
- If using `BrianBoonstraPrivateKeys`: load it at the top setup cell, not scattered through the notebook

```python
# Correct: Load once at top
exec(open(os.path.expanduser("~/python_startup_config.py")).read())
api_key = BrianBoonstraPrivateKeys["my_vendor_key"] or sometimes BrianBoonstraPrivateKeys["my_vendor_key"]["API]
```

### Figure Standards

```python
# Required: explicit size, dpi, and saved to disk
fig, ax = plt.subplots(figsize=(9, 5))
# ... plotting ...
fig.savefig("tex/nb_tex_graphics/mnemonic_name.png", dpi=150, bbox_inches="tight")
fig.savefig("tex/nb_tex_graphics/mnemonic_name.pdf", bbox_inches="tight")
plt.show()  # Show after saving, not before
```

Color palette:
```python
NAVY = "#1f4e79"
GOLD = "#c9a84c"
GRAY = "#525252"
GREEN = "#15803d"
RED = "#b91c1c"
```

### Finance-Specific Checks

- **No look-ahead bias** — signals must use only data available at `t`, not `t+1`
- **Return convention explicit** — state arithmetic vs log at first use
- **Sharpe annualization** — `× np.sqrt(252)` daily; document frequency
- **Transaction costs** — if omitted from backtest, say so explicitly

### Code Quality

- Functions have docstrings
- No bare `except:` — catch specific exceptions
- No magic numbers — define constants with descriptive names
- Import order: stdlib → third-party → local (each group alphabetical)

### Notebook Filename Convention

Use mnemonic, descriptive names that identify the analysis and data:
- Good: `ewma_vol_cones_ES_futures.ipynb`
- Bad: `analysis.ipynb`, `test.ipynb`, `Untitled3.ipynb`

---

## Tier 2: Legacy Notebooks (`nb_qts_llm/`)

**Standard:** Health assessment, not publication quality.

The `nb_qts_llm/` directory contains research notebooks accumulated over ~10 years. Not all notebooks are working,  due to data vendor changes and API deprecations. Apply a **health** lens:

### Status Classification

| Status | Meaning | Signs |
|--------|---------|-------|
| `HEALTHY` | Runs cleanly, data still available | No import errors, data loads, cells execute |
| `NEEDS-UPDATE` | Salvageable with data vendor or API updates | Import or HTTP errors at data-fetch step, rest is fine |
| `DEPRECATE` | Cannot be updated economically | Core library removed, proprietary data gone, superceded by better notebook |

### Health Checks (Not Enforcement)

- Does it have `DEPRECATED_` prefix already? If yes, record as deprecated and skip.
- Do all imports resolve? Flag specific missing packages.
- Does the data-fetching cell work? (Try with available credentials)
- Are there obvious API/URL changes (quandl → nasdaqdatalink, etc.)?
- Is the analysis still pedagogically relevant to FINM 33150?

### Deprecation Protocol

When classifying as DEPRECATE:
1. Add `DEPRECATED_` prefix to filename
2. Create a small markdown cell at the top with:
   ```
   # DEPRECATED
   **Reason:** [data vendor discontinued / API changed / superceded by X]
   **Date deprecated:** YYYY-MM-DD
   **Replacement:** [filename or "none"]
   ```
3. Do NOT delete the notebook (keep for reference)

### Update Protocol

When classifying as NEEDS-UPDATE:
1. Document the specific failure (which cell, which error)
2. Identify the fix (new API endpoint, new package name, etc.)
3. Apply the minimum fix needed to restore functionality
4. Re-run to confirm it works
5. Commit with message: `fix: update data fetch in [notebook_name].ipynb`

---

## Shared Standards (Both Tiers)

- No bare `except:` blocks — catch specific exceptions
- Functions/classes usually do not use docstrings
- Data loading clearly separated from analysis
- No `import *` (use explicit imports)
- All imports at top, no scattered imports
- Absolute paths must refer to directories that exist on disk. Check with a shell command.
- Long lines (>120 chars) are acceptable only in mathematical expressions with comments

## Code Quality Checklist (Tier 1)

```
[ ] Runs top-to-bottom without manual intervention
[ ] No hardcoded API keys (uses BrianBoonstraPrivateKeys)
[ ] Absolute paths must refer to directories that exist on disk. Check with a shell command.
[ ] Figures shown, and saved to disk only if in `tex/nb_tex_graphics/` or a save cell is placed there by the suer
[ ] Output directory not created programmatically
[ ] No look-ahead bias
[ ] All imports at top, no scattered imports
[ ] Notebook output cells present (notebook has been executed)
```
