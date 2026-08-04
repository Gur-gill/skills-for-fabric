---
name: powerbi-data-modeling
description: >
  Design or extend a star-schema Power BI semantic model for operational data -
  inventory, warehouse, shipping/receiving, production. Covers fact/dimension
  split, relationship cardinality and direction, date-table setup, and when a
  disconnected calendar table is the right call for chart-only logic. Load
  before adding a table, a relationship, or restructuring an existing model's
  shape. Triggers: "design a star schema", "add a dimension table", "should
  this be one fact table or two", "fix this relationship".
  Defers all TMDL syntax to the bundled semantic-model-authoring skill - this
  skill is about model *shape*, not TMDL mechanics.
---

# Power BI Data Modeling

Load [modeling-guidelines.md](../semantic-model-authoring/references/modeling-guidelines.md)
and [tmdl-guidelines.md](../semantic-model-authoring/references/tmdl-guidelines.md)
before building or editing any table - this skill covers the *design*
decisions specific to operational/warehouse data; the mechanics of writing the
TMDL itself live there.

## Star schema for operational data

Typical fact/dimension split for inventory, warehouse, shipping/receiving,
production data:

- **Fact table(s)**: one row per transaction or per snapshot grain (e.g. one
  row per Item x Warehouse x snapshot Date for a daily inventory snapshot; one
  row per shipment line for a shipping fact). Numeric measures only
  (quantities, pallet/case counts, weights, dollar values) plus foreign keys
  to dimensions. **State the declared grain explicitly** when creating or
  documenting a fact table - "one row per Date + Item + Warehouse" - because
  every downstream duplicate-detection and reconciliation check depends on
  that grain being both stated and actually true.
- **DimDate**: a proper date dimension, not Auto Date/Time (see below).
- **DimWarehouse** (or DimWarehouseGroup): warehouse/location attributes,
  with a friendly display name separate from the raw source code where the
  two differ.
- **DimItem / DimProduct**: item-level attributes. If multiple business
  classifications hang off the item (production line, category, seasonality,
  brand), they commonly belong as columns on this one dimension rather than
  as separate one-column dimension tables *unless* the model genuinely needs
  independent slicers/relationships per classification at a different grain -
  don't split a dimension into several one-column tables just because each
  column has a name; that's snowflaking without a reason.
- **Multiple fact tables sharing dimensions** is normal and often preferable
  to force-merging genuinely different sources (e.g. a live current-year feed
  and a frozen historical extract) into one table - as long as both facts
  relate to the *same* dimensions at the *same* grain, downstream DAX and
  visuals can treat them as one for every practical purpose. Don't merge two
  working, independently-refreshing sources into a single table purely for
  "cleanliness" - that's a structural change with refresh-behavior
  consequences, not a pure refactor.

## Relationships

- One-to-many, **single-direction** (fact → dimension) by default. Reach for
  bidirectional only when a specific, named cross-filtering requirement can't
  be met with `TREATAS`/`CROSSFILTER` in a measure instead - bidirectional
  relationships are a common source of unintended filter propagation and
  ambiguous-relationship errors as a model grows.
- No many-to-many where a bridge table or a redesign (moving the shared
  attribute onto a proper dimension) would work instead. If many-to-many is
  genuinely the only correct shape (e.g. a bridge between products and
  promotions with no natural conformed grain), say so explicitly and document
  why a bridge table wasn't used.
- Both sides of every relationship must have matching data types - a common
  latent break is a fact key stored as text meeting a dimension key stored as
  a number (or vice versa) after a source system change; catch this in the
  audit, not after a refresh fails.
- Hide foreign key columns on fact tables (`isHidden`) - a user browsing
  fields should see business columns, not join plumbing.

## Date tables

- Prefer one authoritative `DimDate` built from the actual snapshot/transaction
  dates present in the fact data (or a proper contiguous calendar spanning
  the full analysis range), related physically to every fact table.
- **Turn off Auto Date/Time** (`__PBI_TimeIntelligenceEnabled = 0` at the
  model level) once a proper date table exists - leaving it on creates a
  hidden `LocalDateTable_*` and `DateTableTemplate_*` table per date column,
  which adds refresh overhead and confuses the field list with duplicate date
  hierarchies nobody intended to use.
- Configure `sortByColumn` on every text-form date part (Month name sorts by
  Month Number, Day-of-Week name sorts by Day-of-Week Number, Quarter sorts
  by Quarter Number) - this is straightforward when the sort-driver column is
  a **plain sourced column from the same calculated partition**. It is
  **not** straightforward, and can crash the model, when the sort-driver
  column is itself a separate calculated column whose formula reads the
  column it's sorting - see `powerbi-validation`'s circular-dependency entry
  before wiring any `sortByColumn` that isn't a plain partition column.
- A **disconnected** calculated calendar table (no physical relationship to
  the fact tables, joined virtually via `TREATAS` inside measures) is a
  legitimate, sometimes-better pattern specifically for a trend chart's own
  axis/legend logic (day/month/quarter drill, year-over-year legend) when you
  want that chart's hierarchy independent of the model's main date filtering.
  It is not a default - use the physically-related `DimDate` for everything
  else (slicers, other visuals' filtering, "current state" measures like
  averages and totals).

## Classification / mapping columns

When a dimension carries a business-friendly classification derived from a
raw source code (a standardized "Production Line" from a raw line code, a
cleaned "Category" from a messy source field):

- Keep the **raw source value** in a hidden audit column alongside the
  cleaned one - this is what makes "why did this get classified as X"
  traceable, and it's what an exception-reporting pattern (see
  `powerbi-warehouse-ops-patterns`) needs to flag unmapped values against.
- An unmapped/unrecognized raw value should produce a **visibly flagged**
  result (e.g. prefixed `"Unmapped - " & rawCode`), not a silent passthrough
  of the raw code and not a silent default - both of those hide the gap from
  whoever should be reviewing and extending the mapping.

## Performance-relevant modeling choices

- Prefer a Power Query column over a DAX calculated column whenever the value
  doesn't need row-context-sensitive DAX (most cleaning/derivation/lookup
  logic) - calculated columns compute at refresh time in the formula engine
  and are generally slower and less compressible than an equivalent M step.
- Minimize high-cardinality columns actually loaded into the model (raw
  timestamps to the second, free-text notes fields) - drop them in Power
  Query if the report doesn't use them; don't just hide them, hidden columns
  still cost memory and refresh time.
- Avoid unnecessary calculated tables where a Power Query table would do -
  reserve calculated tables for cases that genuinely need DAX (deriving a
  dimension by unioning/deduplicating across multiple fact sources, a
  disconnected calendar).

## Hard rules

- Never invent a relationship the source data doesn't actually support (no
  fabricated key column, no guessed cardinality) - if two tables *should*
  relate but don't share a real key, say so as a gap, don't paper over it.
- Never restructure a working relationship or table split "for cleanliness"
  without calling out that it's a structural change and confirming it's
  wanted - this includes merging fact tables, splitting a dimension, or
  changing cross-filter direction.
