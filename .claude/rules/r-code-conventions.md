---
paths:
  - "**/*.R"
  - "Figures/**/*.R"
  - "scripts/**/*.R"
---

# R Code Standards

**Standard:** Senior Principal Data Engineer + PhD researcher quality

---

## 1. Reproducibility

- `set.seed()` called ONCE at top (YYYYMMDD format)
- All packages loaded at top via `library()` (not `require()`)
- All paths relative to repository root
- `dir.create(..., recursive = TRUE)` for output directories

## 2. Function Design

- `snake_case` naming, verb-noun pattern
- Roxygen-style documentation
- Default parameters, no magic numbers
- Named return values (lists or tibbles)

## 3. Domain Correctness (Quantitative Finance)

- Verify estimator implementations match slide formulas exactly
- **Look-ahead bias**: data at time `t` must not use information from `t+1` or later
- **Return conventions**: be explicit about arithmetic (`P_t/P_{t-1} - 1`) vs log returns (`log(P_t/P_{t-1})`); never mix without documenting
- **Sharpe ratio annualization**: multiply daily Sharpe by `sqrt(252)` (not 252); document frequency assumption
- **Survivorship bias**: if filtering to current constituents, document limitation explicitly
- **Transaction costs**: if omitted from backtest, state this as an assumption, not an oversight
- Check known package quirks (see Common Pitfalls below)

## 4. Visual Identity

```r
# --- FINM 33150 neutral academic palette ---
primary_navy  <- "#1f4e79"
primary_gold  <- "#c9a84c"
accent_gray   <- "#525252"
positive_green <- "#15803d"
negative_red  <- "#b91c1c"
light_gray    <- "#d6d6d6"
```

### Custom Theme
```r
theme_finm <- function(base_size = 14) {
  theme_minimal(base_size = base_size) +
    theme(
      plot.title    = element_text(face = "bold", color = primary_navy),
      plot.subtitle = element_text(color = accent_gray),
      legend.position = "bottom",
      panel.grid.minor = element_blank()
    )
}
```

### Figure Dimensions for Beamer (5in × 4in slides)
```r
ggsave(filepath, width = 9, height = 5, bg = "transparent")
# For wider charts: width = 12, height = 5
# For square: width = 5, height = 5
```

## 5. RDS Data Pattern

**Heavy computations saved as RDS; slide rendering loads pre-computed data.**

```r
saveRDS(result, file.path(out_dir, "descriptive_name.rds"))
```

## 6. Common Pitfalls

| Pitfall | Impact | Prevention |
|---------|--------|------------|
| Missing `bg = "transparent"` | White boxes on slides | Always include in ggsave() |
| Hardcoded absolute paths | Breaks on other machines | Use relative paths always |
| Mixing arithmetic and log returns | Silent strategy errors | Be explicit; document convention |
| Daily Sharpe × 252 (not sqrt) | Annualization factor 16× too big | Always `× sqrt(252)` |
| `dplyr::lag()` vs `stats::lag()` | Different default behavior | Use `dplyr::lag()` explicitly |
| Rolling window includes future data | Look-ahead bias | Use `zoo::rollapply()` with `align = "right"` |
| `merge()` on xts aligns by date correctly but drops NAs silently | Survivorship issues | Inspect NA patterns after merge |

## 7. Line Length & Mathematical Exceptions

**Standard:** Keep lines <= 100 characters.

**Exception: Mathematical Formulas** -- lines may exceed 100 chars **if and only if:**

1. Breaking the line would harm readability of the math (signal construction, Sharpe decomposition, portfolio optimization, formula implementations matching slide equations)
2. An inline comment explains the mathematical operation:
   ```r
   # Exponentially weighted variance: lambda decay, normalized by sum of weights
   ewvar <- sum(w * (r - ewmean)^2) / sum(w)
   ```
3. The line is in a numerically intensive section (simulation loops, estimation, optimization)

**Quality Gate Impact:**
- Long lines in non-mathematical code: minor penalty (-1 to -2 per line)
- Long lines in documented mathematical sections: no penalty

## 8. Code Quality Checklist

```
[ ] Packages at top via library()
[ ] set.seed() once at top (YYYYMMDD format)
[ ] All paths relative to repo root
[ ] Functions documented (Roxygen)
[ ] Figures: transparent bg, explicit dimensions
[ ] Return convention documented (arithmetic vs log)
[ ] Sharpe annualization: × sqrt(252), with frequency noted
[ ] No look-ahead: lag() applied correctly
[ ] RDS: every computed object saved
[ ] Comments explain WHY not WHAT
```
