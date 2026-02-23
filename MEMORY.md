# Project Memory

Corrections and learned facts that persist across sessions.
When a mistake is corrected, append a `[LEARN:category]` entry below.

---

<!-- Append new entries below. Most recent at bottom. -->

## Workflow Patterns

[LEARN:workflow] Requirements specification phase catches ambiguity before planning → reduces rework 30-50%. Use spec-then-plan for complex/ambiguous tasks (>1 hour or >3 files).

[LEARN:workflow] Spec-then-plan protocol: AskUserQuestion (3-5 questions) → create `quality_reports/specs/YYYY-MM-DD_description.md` with MUST/SHOULD/MAY requirements → declare clarity status (CLEAR/ASSUMED/BLOCKED) → get approval → then draft plan.

[LEARN:workflow] Context survival before compression: (1) Update MEMORY.md with [LEARN] entries, (2) Ensure session log current (last 10 min), (3) Active plan saved to disk, (4) Open questions documented. The pre-compact hook displays checklist.

[LEARN:workflow] Plans, specs, and session logs must live on disk (not just in conversation) to survive compression and session boundaries. Quality reports only at merge time.

## Documentation Standards

[LEARN:documentation] When adding new features, update BOTH README and guide immediately to prevent documentation drift. Stale docs break user trust.

[LEARN:documentation] Always document new templates in README's "What's Included" section with purpose description. Template inventory must be complete and accurate.

[LEARN:documentation] Guide must be generic (framework-oriented) not prescriptive. Provide templates with examples for multiple workflows (LaTeX, R, Python, Jupyter), let users customize. No "thou shalt" rules.

[LEARN:documentation] Date fields in frontmatter and README must reflect latest significant changes. Users check dates to assess currency.

## Design Philosophy

[LEARN:design] Framework-oriented > Prescriptive rules. Constitutional governance works as a TEMPLATE with examples users customize to their domain. Same for requirements specs.

[LEARN:design] Quality standard for guide additions: useful + pedagogically strong + drives usage + leaves great impression + improves upon starting fresh + no redundancy + not slow. All 7 criteria must hold.

[LEARN:design] Generic means working for any academic workflow: pure LaTeX (no Quarto), pure R (no LaTeX), Python/Jupyter, any domain (not just econometrics). Test recommendations across use cases.

## File Organization

[LEARN:files] Specifications go in `quality_reports/specs/YYYY-MM-DD_description.md`, not scattered in root or other directories. Maintains structure.

[LEARN:files] Templates belong in `templates/` directory with descriptive names. Currently have: session-log.md, quality-report.md, exploration-readme.md, archive-readme.md, requirements-spec.md, constitutional-governance.md.

## Constitutional Governance

[LEARN:governance] Constitutional articles distinguish immutable principles (non-negotiable for quality/reproducibility) from flexible user preferences. Keep to 3-7 articles max.

[LEARN:governance] Example articles: Primary Artifact (which file is authoritative), Plan-First Threshold (when to plan), Quality Gate (minimum score), Verification Standard (what must pass), File Organization (where files live).

[LEARN:governance] Amendment process: Ask user if deviating from article is "amending Article X (permanent)" or "overriding for this task (one-time exception)". Preserves institutional memory.

## Skill Creation

[LEARN:skills] Effective skill descriptions use trigger phrases users actually say: "check citations", "format results", "validate protocol" → Claude knows when to load skill.

[LEARN:skills] Skills need 3 sections minimum: Instructions (step-by-step), Examples (concrete scenarios), Troubleshooting (common errors) → users can debug independently.

[LEARN:skills] Domain-specific examples beat generic ones: citation checker (psychology), protocol validator (biology), regression formatter (economics) → shows adaptability.

## Memory System

[LEARN:memory] Two-tier memory solves template vs working project tension: MEMORY.md (generic patterns, committed), personal-memory.md (machine-specific, gitignored) → cross-machine sync + local privacy.

[LEARN:memory] Post-merge hooks prompt reflection, don't auto-append → user maintains control while building habit.

## Meta-Governance

[LEARN:meta] Repository dual nature requires explicit governance: what's generic (commit) vs specific (gitignore) → prevents template pollution.

[LEARN:meta] Dogfooding principles must be enforced: plan-first, spec-then-plan, quality gates, session logs → we follow our own guide.

[LEARN:meta] Template development work (building infrastructure, docs) doesn't create session logs in quality_reports/ → those are for user work (slides, analysis), not meta-work. Keeps template clean for users who fork.

## FINM 33150 Project Setup (University of Chicago)

[LEARN:latex] LaTeX compilation: run from `tex/` directory with plain `xelatex` — no TEXINPUTS needed because `FINM33150StandardPreamble.tex` is in `tex/` alongside all source files. BIBINPUTS=..:$BIBINPUTS for bibliography at repo root.

[LEARN:latex] FINM33150 uses amsart (NOT beamer) in a custom slide mode. Key signal: `\def\FINMIsSlides{1}` before `\input{FINM33150StandardPreamble}` triggers 5in×4in slide layout. Without the define, it compiles as 8.5×11in article.

[LEARN:latex] Key preamble macros: `\Section`/`\Subsection`/`\nextframe` handle slide pagination; `\Expectation{X}` = 𝔼[X]; `\indicator` = 𝟙; `\vect{x}` = bold vector; `\defn{term}` = red italic definition; `\beq`/`\eeq` = equation shorthand.

[LEARN:python] Python environment for FINM 33150: conda env at `/Users/brian/6qts`. Run with `conda run -n 6qts jupyter nbconvert ...`. API keys/secrets via `BrianBoonstraPrivateKeys` dict from `~/python_startup_config.py` — never hardcode.

[LEARN:notebooks] Two notebook populations with different standards: (1) `tex/nb_tex_graphics/` = new course graphics, Tier 1 publication quality, run top-to-bottom; (2) `nb_qts_llm/` = ~51 legacy research notebooks, health-checked with `/nb-health`, some deprecated due to vendor API changes.

[LEARN:finance] Quant finance pitfalls to always check: look-ahead bias (signals use future data), Sharpe annualization (×sqrt(252) not ×252 for daily), return convention must be stated (arithmetic vs log), survivorship bias when filtering to current constituents.

[LEARN:colors] FINM 33150 neutral academic color palette: navy=#1f4e79, gold=#c9a84c, gray=#525252, green=#15803d, red=#b91c1c. Used in both R (theme_finm) and Python matplotlib rcParams.

[LEARN:latex] quality_score.py gives FALSE POSITIVES for FINM33150 .tex files — it flags long prose lines as "potential overfull hbox in frame" but the files use amsart with long paragraphs (not standard Beamer \begin{frame}). Use actual xelatex compilation log as authoritative: Lecture 1 compiled cleanly with only 6 minor overfull hbox. quality_score.py needs calibration for amsart prose style (future task).

[LEARN:latex] Reliable verification for FINM33150 .tex files: (1) `xelatex` compiles without fatal errors, (2) grep log for Overfull count (≤10 minor is acceptable for prose slides), (3) grep log for `undefined` (must be 0). Do NOT use quality_score.py score as blocking gate until it's calibrated for this project's style.
