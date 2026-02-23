---
name: compile-latex
description: Compile a LaTeX slide deck with XeLaTeX (3 passes + bibtex). Use when compiling lecture slides.
argument-hint: "[filename without .tex extension]"
allowed-tools: ["Read", "Bash", "Glob"]
---

# Compile LaTeX Slides

Compile a slide deck using XeLaTeX with full citation resolution.

## Steps

1. **Navigate to tex/ directory** and compile with 3-pass sequence:

```bash
cd tex
# Preamble (FINM33150StandardPreamble.tex) lives in tex/ — no TEXINPUTS needed
# Bibliography (Bibliography_base.bib) lives at repo root — BIBINPUTS points up one level
xelatex -interaction=nonstopmode $ARGUMENTS.tex
BIBINPUTS=..:$BIBINPUTS bibtex $ARGUMENTS
xelatex -interaction=nonstopmode $ARGUMENTS.tex
xelatex -interaction=nonstopmode $ARGUMENTS.tex
```

**Alternative (latexmk):**
```bash
cd tex
BIBINPUTS=..:$BIBINPUTS latexmk -xelatex -interaction=nonstopmode $ARGUMENTS.tex
```

2. **Check for warnings:**
   - Grep output for `Overfull \\hbox` warnings
   - Grep for `undefined citations` or `Label(s) may have changed`
   - Report any issues found

3. **Open the PDF** for visual verification:
   ```bash
   open tex/$ARGUMENTS.pdf
   ```

4. **Report results:**
   - Compilation success/failure
   - Number of overfull hbox warnings
   - Any undefined citations
   - PDF page count

## Why 3 passes?
1. First xelatex: Creates `.aux` file with citation keys
2. bibtex: Reads `.aux`, generates `.bbl` with formatted references
3. Second xelatex: Incorporates bibliography
4. Third xelatex: Resolves all cross-references with final page numbers

## Important
- **Always use XeLaTeX**, never pdflatex
- **No TEXINPUTS needed**: `FINM33150StandardPreamble.tex` is in `tex/` alongside the source files
- **BIBINPUTS is required**: `Bibliography_base.bib` lives at repo root (one level up from `tex/`)
