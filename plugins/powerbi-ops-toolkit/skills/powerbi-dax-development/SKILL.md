---
name: powerbi-dax-development
description: >
  Write and review DAX measures for operational/executive Power BI dashboards,
  with emphasis on year-over-year and matched-period comparisons, filter-context
  correctness, and display-folder organization. Load before writing any new
  measure or modifying an existing one. Triggers: "create a DAX measure",
  "compare this year to last year", "matched period", "why is this total wrong
  when I filter", "fix this measure".
  Defers all base DAX syntax rules to the bundled semantic-model-authoring
  skill's dax-guidelines.md - this skill adds pattern library and review
  checklist on top, it does not repeat the syntax reference.
---

# Power BI DAX Development

Load [dax-guidelines.md](../semantic-model-authoring/references/dax-guidelines.md)
for syntax rules (column/measure reference style, `SUMMARIZECOLUMNS` vs.
`SUMMARIZE`, `CALCULATE` filter restrictions, etc.) before writing any DAX -
this skill assumes those rules and does not repeat them.

## Before writing a new measure

1. **List existing measures first.** Reuse a base measure inside a new one
   (`[Total Pallets]` inside a variance measure) instead of re-deriving the
   same aggregation with different DAX - two measures computing "the same
   number" via different expressions is how a report ends up with a KPI card
   and a table that silently disagree.
2. **Confirm the columns/tables the measure will reference actually exist**
   in the audited schema (see `powerbi-project-audit`) - do not write a
   measure against a column name that "should" be there.
3. **Decide numeric vs. display now.** A measure that charts, sums, or feeds
   conditional formatting must return a number/blank - never wrap it in
   `FORMAT()`. If a formatted string is also needed (a tooltip like "▲ 12.4%"),
   create a **second**, separate `<Measure Name> - Display` (or similar)
   measure that calls the numeric one and formats it. Never make the chart
   bind to the display measure.

## Matched-period / year-over-year pattern

The standard shape for "compare partial-year 2026 to the same partial period
in 2025" (generalizes to any two years):

```dax
VAR LastCurrentYearDate =
    MAXX ( FILTER ( ALL ( DimDate ), DimDate[Year] = <CurrentYear> ), DimDate[Date] )
VAR CurrentYearDates =
    CALCULATETABLE (
        VALUES ( DimDate[Date] ),
        REMOVEFILTERS ( DimDate ),
        DimDate[Year] = <CurrentYear>,
        DimDate[Date] <= LastCurrentYearDate
    )
VAR PriorYearDates =
    SELECTCOLUMNS ( CurrentYearDates, "ComparisonDate", EDATE ( DimDate[Date], -12 ) )
RETURN
    CALCULATE (
        [Base Measure],
        REMOVEFILTERS ( DimDate ),
        TREATAS ( PriorYearDates, DimDate[Date] )
    )
```

Key properties this pattern guarantees - verify any variant you write against
these, they're the actual point of the pattern, not the specific syntax:

- **Never compares a partial current period to a full prior period** - the
  prior-period window is derived *from* the current window's actual last date,
  not from a hardcoded month/quarter boundary.
- **Responds correctly to any filter** (a Line, Category, Warehouse, or
  Seasonality slicer) because `LastCurrentYearDate` and the date sets are
  recomputed inside the current filter context, not fixed once.
- **Returns `BLANK()`, not 0, when comparison data is unavailable** - wrap the
  final variance/percentage measure in an `ISBLANK()` guard:
  ```dax
  VAR _current = [Current Period Measure]
  VAR _prior = [Prior Period Measure]
  RETURN IF ( ISBLANK ( _current ) || ISBLANK ( _prior ), BLANK (), _current - _prior )
  ```
  A card showing `0` for "no data yet" reads as "flat/no change," which is a
  different, wrong, claim. Blank must render as blank (or an explicit "—") in
  the visual, not get coerced to 0 by a `formatString` default.
- **Use `TREATAS`, not `INTERSECT`**, for the virtual date-set join - it's the
  documented faster pattern and is what makes this work against a disconnected
  date table if the model uses one for chart-only logic (see
  `powerbi-data-modeling`'s disconnected-calendar note).

For a rolling N-period window (not calendar-year matched), use
`DATESINPERIOD` per `dax-guidelines.md`'s Time Intelligence section - the
period offset must exactly match the window size (`-12` for 12 months, not
`-11`); an off-by-one here is silent and easy to miss in review.

## Filter-context functions - when to reach for which

| Function | Use when | Common mistake |
|---|---|---|
| `ALL(Table[Column])` | Remove filters to compute a "% of total" or grand-total denominator | Using it when `REMOVEFILTERS` is clearer intent (no difference in result for a plain filter-remove; prefer `REMOVEFILTERS`) |
| `ALLSELECTED(Table[Column])` | Respect the user's slicer picks but ignore a visual's own axis/legend filters (e.g. "% of selected total" in a bar chart) | Using it inside a measure that's also used outside a visual context (a card) - `ALLSELECTED` behaves inconsistently there since there's no visual context to "select" |
| `REMOVEFILTERS(...)` | Explicitly clear filters before reapplying a specific one via `CALCULATE` | Forgetting it, then wondering why a `CALCULATE` filter argument doesn't override an existing slicer selection |
| `KEEPFILTERS(...)` | Add a filter as an *intersection* with existing context, not a replacement (common in a threshold filter you don't want to override an existing category filter) | Omitting it and getting a silent filter *replacement* instead of intersection |
| `ISINSCOPE(Table[Column])` | Detect which level of a hierarchy/matrix is currently being rendered, to switch measure behavior per level (e.g. show a bridge/interpolated value only at the daily level, not the month/quarter level) | Checking the wrong column - must be the exact column that defines the hierarchy level, not a related one |
| `TREATAS(table, column)` | Build a virtual relationship between an unrelated (or disconnected) table and a real column, or apply a matched-period date-set filter | Using `INTERSECT` instead (slower, and doesn't apply as a filter the same way) |
| `USERELATIONSHIP(col1, col2)` | Activate an inactive relationship for one calculation (e.g. Ship Date vs. Order Date role-playing dimension) | Forgetting the relationship must exist as `isActive: false` in the model first - `USERELATIONSHIP` doesn't create relationships |
| Calculation group / calculation item | Apply the same time-intelligence transform (YTD, PY, matched-period) across many base measures without duplicating DAX per measure | Reaching for one before the model has more than 2-3 measures that need identical treatment - premature for a small model |

## Review checklist before shipping a measure

- [ ] Uses `VAR` for every intermediate value used more than once, named
      meaningfully (prefix `_` per the syntax guide if there's any risk of
      shadowing a column name)
- [ ] Uses `DIVIDE(...)`, not `/`, for any division outside a
      pre-filtered iterator
- [ ] No `FORMAT()` inside a measure that feeds a chart, conditional
      formatting rule, or another measure's arithmetic
- [ ] Returns `BLANK()` (not 0 or an error) when the comparison/inputs are
      genuinely unavailable
- [ ] Tested mentally (or via `EVALUATE { [Measure] }` if connected) under:
      **no selection**, **single-item selection**, **multi-item selection** -
      a measure that only works with nothing selected is a measure that will
      look broken to the first person who clicks a slicer
- [ ] If it's a variant of an existing measure, it's built by *calling* the
      existing measure (`[Total Pallets]`), not by re-deriving the aggregation
- [ ] Has a `displayFolder` and lives in a sensible location (a dedicated
      measures table, or the table it most logically belongs to - match the
      model's existing convention, don't introduce a second one)
- [ ] Totals/subtotals were sanity-checked against a simple `SUM`/`COUNTROWS`
      of the same filter context where the model is connected live - not
      assumed correct from reading the DAX alone

## Hard rules

- Never replace a working measure's logic without validating the replacement
  produces the same result on at least one known filter context - "this looks
  more correct" is not validation.
- Never invent a measure name that duplicates an existing one with subtly
  different logic - grep first.
- Never silently change what a measure means (e.g. flipping a variance's sign
  convention) without calling it out explicitly - this is a business-logic
  change, not a refactor, even when it's a one-line diff.
