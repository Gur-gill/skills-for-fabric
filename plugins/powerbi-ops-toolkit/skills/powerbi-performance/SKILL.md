---
name: powerbi-performance
description: >
  Diagnose and improve Power BI refresh speed and report responsiveness -
  Power Query folding, DAX evaluation cost, model size, and visual/page load
  cost. Load when the request is about something being slow rather than about
  what it computes. Triggers: "refresh is slow", "this report is sluggish",
  "optimize this model", "why does this visual take forever to load".
  Routes deep DAX-specific optimization to the bundled semantic-model-authoring
  skill's dax-perf-decision-guide.md rather than duplicating it.
---

# Power BI Performance

Three independent places slowness comes from - diagnose which one before
proposing a fix, since the fixes don't overlap:

## 1. Refresh is slow → Power Query / model size

- Check query folding status first (see `powerbi-power-query`) - a broken
  fold early in a query means every later step runs locally against the full
  unfiltered source, which dominates refresh time far more than any DAX or
  visual issue ever will.
- Confirm columns are trimmed early (`Table.SelectColumns` right after the
  source step) - a wide source table carried through the whole query and only
  narrowed at the model boundary wastes both transformation time and import
  size.
- Check for accidental full-history reloads where an incremental or
  date-filtered load would do - a "load everything, then filter to 2024+ in
  DAX" pattern (filtering only downstream in a measure) means the excluded
  rows are still extracted, transformed, and imported every refresh for no
  benefit; the filter belongs in Power Query.
- High-cardinality columns (raw timestamps, free-text) inflate both import
  size and refresh time disproportionately to their analytical value - drop
  them in Power Query if unused, per `powerbi-data-modeling`.
- `excludeFromModelRefresh` on a genuinely-static historical table is correct
  and saves refresh time - confirm it's actually set on tables that don't
  need to move, rather than being refreshed pointlessly every time.

## 2. A specific number/visual is slow to compute → DAX

Load [dax-perf-decision-guide.md](../semantic-model-authoring/references/dax-perf-decision-guide.md)
first and follow its framework - it has the tier model, trace diagnostics,
and pattern catalog. Do not guess at a DAX optimization without first
identifying, via a trace-capable client, which specific measure/query is
actually the bottleneck - a plausible-looking rewrite of a fast measure is
wasted effort at best and a correctness regression at worst.

Common patterns worth checking before a full trace, since they're cheap to
spot by reading the DAX:

- An iterator (`SUMX`, `FILTER`, `AVERAGEX`) running over a full fact table
  instead of a pre-aggregated or pre-filtered table
- Repeated identical `CALCULATE` sub-expressions that could be a single `VAR`
- `FORMAT()` used inside a measure that's evaluated per-row or per-visual
  point rather than once for display (also a correctness issue, see
  `powerbi-dax-development`)
- Excessive `CALCULATE` nesting where breaking into variables would both
  clarify intent and let the engine reuse intermediate results

## 3. The report itself feels sluggish → visual/page load

- Count visuals per page - each one issues its own query; a page with 15+
  visuals (especially several high-cardinality tables/matrices) multiplies
  load time even if every individual query is fast.
- Check for visuals querying at unnecessarily high grain (a table showing
  every transaction row instead of a pre-aggregated summary) where the
  analytical question doesn't actually need row-level detail on that page -
  push row-level detail to a drillthrough/detail page instead of the
  overview.
- Auto Date/Time left on multiplies hidden date tables per date column across
  every fact table - confirm it's off (see `powerbi-data-modeling`).
- Use Performance Analyzer (Desktop, View ribbon) to get real per-visual
  timing before proposing which visual to fix - same principle as DAX: fix
  the actual bottleneck, not the one that looks suspicious.

## Hard rules

- Don't propose a DAX rewrite as a performance fix without having identified
  it as the actual bottleneck (via trace or Performance Analyzer where a live
  connection exists) - state clearly when a suggestion is a best-practice
  hygiene fix vs. a verified fix for a measured problem.
- Don't remove `excludeFromModelRefresh` or change incremental-refresh
  settings as a "performance fix" - those are refresh-behavior/business
  decisions, not pure performance levers; call out the tradeoff instead.
