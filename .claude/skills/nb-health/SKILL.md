---
name: nb-health
description: Audit Jupyter notebook directories for FINM 33150. Scans nb_qts_llm/ (or specified dir), classifies each notebook as HEALTHY/NEEDS-UPDATE/DEPRECATE, and can apply updates or deprecation labels. Use when auditing the legacy notebook collection or maintaining nb_qts_llm/.
argument-hint: "[directory path, default: nb_qts_llm/]"
allowed-tools: ["Read", "Grep", "Glob", "Write", "Edit", "Bash", "Task"]
---

# Notebook Health Audit

Systematically assess Jupyter notebooks for health, classify them, and optionally apply fixes or deprecation markers.

**Input:** `$ARGUMENTS` — directory to audit (default: `nb_qts_llm/`), or a single notebook path.

---

## Phase 1: Inventory

```bash
# List all notebooks (excluding already-deprecated ones)
find $ARGUMENTS -name "*.ipynb" | grep -v "DEPRECATED_" | sort
# Count
find $ARGUMENTS -name "*.ipynb" | wc -l
find $ARGUMENTS -name "DEPRECATED_*.ipynb" | wc -l
```

Report: total notebooks, already deprecated, to be assessed.

---

## Phase 2: Quick Triage (Per Notebook)

For each notebook, perform a **quick scan** (read the file, don't execute):

1. **Import check** — list all `import` statements; flag any packages likely to fail:
   - `quandl` → replaced by `nasdaq_data_link`
   - Old `pandas_datareader` sources (Yahoo Finance, Google Finance, etc.)
   - Packages that no longer exist on PyPI
   - Heavy dependencies (`torch`, `tensorflow`) that may not be in `/Users/brian/6qts`

2. **Data source check** — identify how data is fetched:
   - API calls: which vendor? Is it still active?
   - Local files: do the referenced paths exist?
   - Database connections: still valid?

3. **Credential check** — does it use `BrianBoonstraPrivateKeys`? Or hardcoded keys?

4. **Relevance check** — is the analysis still relevant to FINM 33150 topics?

5. **Complexity check** — how much work to fix?

**Classification criteria:**

| Class | Criteria |
|-------|----------|
| `HEALTHY` | All imports likely resolve; data source still active; runs as-is |
| `NEEDS-UPDATE` | Clear fixable issue (API endpoint, package rename); < 1 hour to fix |
| `DEPRECATE` | Core data gone; no fix path; superceded; trivial/untitled notebook |

---

## Phase 3: Classification Report

Produce `quality_reports/nb_health_YYYY-MM-DD.md` with:

```markdown
# Notebook Health Report
**Date:** YYYY-MM-DD
**Directory:** nb_qts_llm/
**Assessed:** N notebooks (M already deprecated)

## Summary
| Status | Count |
|--------|-------|
| HEALTHY | X |
| NEEDS-UPDATE | Y |
| DEPRECATE | Z |

## HEALTHY Notebooks
- `notebook_name.ipynb` — [1-line description of what it does]

## NEEDS-UPDATE Notebooks
### `notebook_name.ipynb`
- **Issue:** [ImportError for quandl / Quandl API gone]
- **Fix:** Replace `import quandl` with `import nasdaq_data_link as quandl`; update API key lookup
- **Effort:** < 30 min

## DEPRECATE Notebooks
### `notebook_name.ipynb`
- **Reason:** [Zacks data no longer available via this API; no replacement]
- **Replacement:** none / [other_notebook.ipynb]
```

---

## Phase 4: Actions (Ask Before Applying)

After producing the report, **ask the user** which actions to take:

### Option A: Apply Deprecations

For each notebook classified as DEPRECATE:

1. Rename: `DEPRECATED_original_name.ipynb`
   ```bash
   mv "nb_qts_llm/original_name.ipynb" "nb_qts_llm/DEPRECATED_original_name.ipynb"
   ```

2. Add deprecation markdown cell at the top of the notebook:
   ```json
   {
    "cell_type": "markdown",
    "source": [
     "# DEPRECATED\n",
     "**Reason:** [reason]\n",
     "**Date deprecated:** YYYY-MM-DD\n",
     "**Replacement:** [filename or 'none']\n"
    ]
   }
   ```

### Option B: Apply Updates to NEEDS-UPDATE Notebooks

For each notebook classified as NEEDS-UPDATE, apply the minimum fix:

**Common fixes:**

```python
# quandl → nasdaq_data_link
# OLD: import quandl; quandl.ApiConfig.api_key = KEY
# NEW:
import nasdaq_data_link
nasdaq_data_link.ApiConfig.api_key = BrianBoonstraPrivateKeys["nasdaq_data_link"]

# pandas_datareader Yahoo Finance (discontinued)
# OLD: import pandas_datareader.data as web; web.DataReader(ticker, 'yahoo', ...)
# NEW: use yfinance
import yfinance as yf
df = yf.download(ticker, start=start, end=end)

# FRED data — still works but endpoint may have changed
# Check: https://fred.stlouisfed.org/docs/api/fred/
```

After each fix:
1. Run the notebook:
   ```bash
   conda run -n 6qts jupyter nbconvert --to notebook --execute --inplace \
       "nb_qts_llm/notebook_name.ipynb" --ExecutePreprocessor.timeout=120
   ```
2. Verify it ran without errors
3. Stage and commit: `fix: update data fetch in notebook_name.ipynb`

---

## Phase 5: Final Summary

Report what was done:
- N notebooks deprecated (renamed + header added)
- M notebooks updated (specific fixes applied)
- K notebooks left as-is (HEALTHY)
- Any notebooks that failed to update (with error details)

---

## Important Notes

- **Ask before acting** — always present the Phase 3 report before taking Phase 4 actions
- **Minimum viable fix** — don't refactor; apply the smallest change that restores functionality
- **Don't delete notebooks** — only rename with `DEPRECATED_` prefix
- **Check credentials** — some notebooks need `BrianBoonstraPrivateKeys`; verify keys exist before running
- **Timeout** — set `--ExecutePreprocessor.timeout=120` (2 min per notebook); skip if it times out
