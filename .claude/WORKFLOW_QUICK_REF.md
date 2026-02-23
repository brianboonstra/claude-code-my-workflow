# Workflow Quick Reference

**Model:** Contractor (you direct, Claude orchestrates)

---

## The Loop

```
Your instruction
    ↓
[PLAN] (if multi-file or unclear) → Show plan → Your approval
    ↓
[EXECUTE] Implement, verify, done
    ↓
[REPORT] Summary + what's ready
    ↓
Repeat
```

---

## I Ask You When

- **Design forks:** "Option A (fast) vs. Option B (robust). Which?"
- **Code ambiguity:** "Spec unclear on X. Assume Y?"
- **Replication edge case:** "Just missed tolerance. Investigate?"
- **Scope question:** "Also refactor Y while here, or focus on X?"

---

## I Just Execute When

- Code fix is obvious (bug, pattern application)
- Verification (tolerance checks, compilation, notebook execution)
- Documentation (logs, commits, session logs)
- Plotting (per established standards)
- Deployment (after you approve, I ship automatically)

---

## Quality Gates (No Exceptions)

| Score | Action |
|-------|--------|
| >= 80 | Ready to commit |
| < 80  | Fix blocking issues |

---

## Non-Negotiables

**LaTeX:**
- Compile with XeLaTeX from `tex/` directory — never pdflatex
- BIBINPUTS points to repo root (`BIBINPUTS=..:$BIBINPUTS bibtex`)
- Never use `\pause`, `\onslide`, `\only`, `\uncover` in any slide file

**R:**
- `set.seed()` once at top, YYYYMMDD format
- Relative paths only (from repo root)
- Transparent figure backgrounds: `bg = "transparent"` in `ggsave()`
- Sharpe annualization: `× sqrt(252)` daily, `× sqrt(52)` weekly
- Document return convention on first use: arithmetic or log

**Python / Jupyter:**
- No API keys in code — use `BrianBoonstraPrivateKeys` from `~/python_startup_config.py`
- Notebooks run top-to-bottom without manual intervention
- New course graphics notebooks go in `tex/nb_tex_graphics/` with mnemonic names
- Figures saved to disk (`.png` + `.pdf`), not just displayed inline
- Conda env: `/Users/brian/6qts`

**General:**
- No look-ahead bias (signals use only data available at signal time)
- Relative paths everywhere

---

## Preferences

**Reporting:** Concise bullets. Details on request.
**Session logs:** Always (post-plan, incremental, end-of-session)
**Visuals:** Neutral academic palette — navy `#1f4e79`, gold `#c9a84c`, gray `#525252`
**Replication:** Flag near-misses; investigate before calling it a pass

---

## Exploration Mode

For experimental work, use the **Fast-Track** workflow:
- Work in `explorations/` folder
- 60/100 quality threshold (vs. 80/100 for production)
- No plan needed — just a research value check (2 min)
- See `.claude/rules/exploration-fast-track.md`

---

## Next Step

You provide task → I plan (if needed) → Your approval → Execute → Done.
