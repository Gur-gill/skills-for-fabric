---
name: powerbi-warehouse-ops-patterns
description: >
  Domain pattern library for inventory, warehouse, 3PL, shipping/receiving,
  and production-operations Power BI dashboards - pallet/case measures,
  production-line and category mapping with an exception table for unmapped
  values, warehouse-group rollups, seasonality analysis, shipping/receiving
  KPIs, forecast-vs-actual, and a data-quality exception page. Load when the
  request names any of these domain concepts, or the report is clearly an
  operational/logistics dashboard rather than a general BI request.
  Contains no hard-coded business names - every pattern below takes the
  actual project's table/column/category names as given by
  powerbi-project-audit, never invents them.
---

# Warehouse / Inventory / Logistics Dashboard Patterns

These are shapes, not business logic - every pattern here needs the actual
column names, category values, and business rules from the current project
(via `powerbi-project-audit`) before it can be applied. Never fill in a
plausible-sounding warehouse name, line code, or category as a stand-in for
a real one.

## Pallet / case / unit measures

Warehouse quantities are usually expressed in more than one unit
(each/case/pallet) with a fixed or per-item conversion factor. Base measures
should exist per unit that's actually tracked, plus derived
average/peak/latest variants built by calling the base measure, not
re-deriving the aggregation:

```dax
[Total Pallets]          = SUM ( Fact[Pallet Qty] )               // base
[Average Daily Pallets]  = AVERAGEX ( VALUES ( DimDate[Date] ), [Total Pallets] )
[Peak Daily Pallets]     = MAXX ( VALUES ( DimDate[Date] ), [Total Pallets] )
[Latest Pallets]         = CALCULATE ( [Total Pallets], DimDate[Date] = MAX ( DimDate[Date] ) )
```

If the source only tracks each/case counts and pallets are derived via a
conversion factor, do the conversion in Power Query (a stable, auditable
per-item or per-category factor) rather than in a DAX measure, unless the
factor itself is dynamic per current context - see `powerbi-power-query`.

## Production-line / category standardization with an exception table

Raw source codes for a production line, machine, or category are frequently
inconsistent (multiple raw codes mapping to one business-friendly line,
codes that changed over time, typos). The pattern:

1. A mapping expression (in Power Query or a calculated dimension) that maps
   known raw codes to a standardized business name - built from the actual
   approved mapping the business supplies, never invented.
2. Preserve the raw code in a hidden audit column alongside the standardized
   one.
3. An unmapped raw code produces a **visibly flagged** result
   (`"Unmapped - " & rawCode`), not a silent passthrough and not a silent
   default category.
4. A small **exception table** (calculated table, or a Power Query query)
   that filters the dimension down to just the flagged rows, exposed on a
   data-quality page - so someone reviewing the report can see exactly which
   raw codes need to be added to the mapping, without hunting through the
   full dimension.

See `powerbi-data-modeling`'s classification-column section and
`powerbi-validation`'s reconciliation checklist for the surrounding
guardrails.

## Warehouse-group rollup

When individual warehouse/location codes need a business-friendly grouped
name (e.g. several 3PL codes rolled into "3PL", several regional codes rolled
into a region), keep both the raw code and the display name as separate
columns on the warehouse dimension - never collapse the raw code away
entirely, since a future data-quality check or drill-to-detail may need it.

## Seasonality analysis

Seasonality is usually a static classification on the item/product dimension
(not date-driven) - "Holiday," "Summer," "Year-Round," etc. Treat it exactly
like production line/category for mapping and exception-handling. Standard
report elements: trend by seasonality classification, year-over-year
comparison per classification (reuse the matched-period pattern from
`powerbi-dax-development`), and a peak-period identification measure
(`MAXX` over the date range, per classification).

## Shipping / receiving KPIs

Typical base measures, adapted to the actual fact grain present: units/cases/
pallets shipped or received per period, on-time percentage (needs an
expected-vs-actual date pair on the fact - confirm both exist before building
this, don't invent an "expected date" column), dock-to-stock or
receiving-to-putaway cycle time (needs two timestamps on the same
transaction). Do not build an on-time or cycle-time measure without
confirming the underlying date/timestamp pair actually exists in the audited
schema - a plausible-sounding KPI built on columns that don't exist is worse
than not building it.

## 3PL inventory and activity

Where a 3PL is just another warehouse/location value, it needs no special
modeling - it's covered by warehouse-group rollup. Where 3PL data arrives via
a separate feed with a different grain or refresh cadence than owned-warehouse
data, treat it as its own fact table sharing the same dimensions (per
`powerbi-data-modeling`'s multiple-fact-tables guidance) rather than forcing
a union that papers over a genuinely different grain or timing.

## Forecast vs. actual

Needs a forecast fact (or a forecast column on the same fact) at a grain that
can actually align with the actual fact - confirm the grains match (same
date grain, same item/location grain) before building a variance measure; a
forecast at weekly grain compared naively to daily actuals will produce a
misleading number unless explicitly aggregated to match first. Variance
measure follows the same `BLANK()`-when-unavailable and matched-period
patterns as year-over-year (`powerbi-dax-development`).

## Data-quality exception page

A hidden/admin page (`"visibility": "HiddenInViewMode"`) surfacing, at
minimum, whatever of these actually apply to the current model: unmapped
classification codes (from the exception table above), blank required
attributes (blank category/line/seasonality counts), a duplicate-record
count against the fact's declared grain, a missing-snapshot-date count, an
invalid-quantity count (commonly: negative values, since a documented upper
bound is rarely available without asking), and the latest successful refresh
timestamp. See `powerbi-theme-and-layout` for keeping this page out of the
main navigation while still reachable, and `powerbi-power-query`/
`powerbi-validation` for how to compute each count honestly rather than
guessing at a plausible-sounding number.

## Hard rules

- No pattern here is a substitute for `powerbi-project-audit` - every measure
  and mapping needs the real column/category names first.
- Don't build a KPI (on-time %, cycle time, forecast variance) on a column
  pair that hasn't been confirmed to exist - report the gap instead.
- Don't invent conversion factors, mapping rules, or category lists - if the
  business hasn't supplied them, say so and ask, don't approximate.
