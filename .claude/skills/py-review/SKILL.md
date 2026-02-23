---
name: py-review
description: Run the Python/Jupyter code review protocol on a notebook or script. Two-tier review — publication quality for tex/nb_tex_graphics/, health assessment for nb_qts_llm/ legacy notebooks. Checks reproducibility, API key safety, figure standards, finance pitfalls, and executability. Produces a report without editing files.
argument-hint: "[path to .ipynb or .py file]"
allowed-tools: ["Read", "Grep", "Glob", "Task"]
---

# Python / Jupyter Review

Review a Python notebook or script for quality and correctness.

**Input:** `$ARGUMENTS` — path to a `.ipynb` or `.py` file.

---

## Steps

1. **Determine the tier** based on file path:
   - `tex/nb_tex_graphics/` → Tier 1 (publication quality)
   - `nb_qts_llm/` → Tier 2 (legacy health assessment)
   - Other locations → Tier 1 (publication quality by default)

2. **Delegate to the py-reviewer agent:**

```
Delegate to the py-reviewer agent:
"Review the notebook/script at $ARGUMENTS"
```

3. **Present the report** to the user with:
   - Overall verdict (PASS / MINOR ISSUES / MAJOR ISSUES / CRITICAL ERRORS)
   - Count of issues by severity
   - Prioritized list of fixes

4. **For Tier 1 critical issues** (API keys exposed, look-ahead bias, non-runnable):
   - Do NOT commit until resolved
   - Offer to fix immediately

5. **For Tier 2** (legacy health):
   - Present classification and recommended action
   - Ask user whether to apply deprecation or update

---

## Important

- This skill **only reviews** — it does not edit files
- To apply fixes, use the regular Edit/Write tools after review
- For batch review of the entire `nb_qts_llm/` collection, use `/nb-health` instead
