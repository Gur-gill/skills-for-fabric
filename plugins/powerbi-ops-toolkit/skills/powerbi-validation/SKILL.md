---
name: powerbi-validation
description: >
  Validate a PBIP project, TMDL, or DAX before calling it done - structural
  checks, a checklist of specific TMDL/DAX defects that pass a naive read but
  fail on open, and a reconciliation-against-source checklist. Load after
  making any change to a semantic model or report, and before telling the
  user a change is complete. Triggers: "validate this model", "why won't this
  open", "check this before I send it", "reconcile these numbers".
  This is where session-specific hand-authoring pitfalls belong - update it
  whenever a new TMDL/DAX defect class is discovered, rather than
  re-discovering it from scratch next time.
---

# Power BI / TMDL / DAX Validation

The gap this skill exists to close: TMDL and PBIR JSON are hand-editable text,
which means they can be *syntactically plausible* and still fail the moment
Power BI Desktop actually tries to build the model - and without a live
MCP/Desktop connection, that failure is invisible until the user opens the
file and reports the error back. Everything in this checklist is a defect
that looked correct on read-through and only surfaced on actual load.

## Structural checklist (PBIP)

Load [pbip.md](../semantic-model-authoring/references/pbip.md) for the full
folder contract. At minimum, confirm:

- [ ] `<Name>.pbip` exists and its `report` path points at the actual
      `<Name>.Report` folder
- [ ] `<Name>.SemanticModel/definition.pbism` exists
- [ ] `<Name>.Report/definition.pbir` exists and its `byPath` reference points
      at the correct `../<Name>.SemanticModel`
- [ ] Every table referenced by `ref table <Name>` in `model.tmdl` has a
      corresponding `tables/<Name>.tmdl` file, and vice versa - no orphaned
      file, no missing ref
- [ ] `relationships.tmdl` references only columns that exist on tables that
      exist - a relationship left pointing at a column removed in the same
      change is a common self-inflicted break
- [ ] Every page listed in `pageOrder` (`pages.json`) has a corresponding
      page folder with a `page.json`

## TMDL/DAX defect checklist - known failure modes

Each of these reads as correct on a plain review and fails only when the
model actually processes. Check every one after any TMDL/DAX edit:

### Circular `sortByColumn` dependency

**Symptom on open**: `A circular dependency was detected: Table[Column],
Table[Column Sort], Table[Column]`.

**Cause**: a calculated column (e.g. `'X Sort' = RANKX(ALL(Table[X]),
Table[X],,ASC,Dense)`) is set as the `sortByColumn` of the very column `X` it
ranks. The `sortByColumn` metadata edge plus the DAX-level dependency close a
cycle that Analysis Services rejects outright.

**Check**: for every `sortByColumn: 'Y'` property, confirm `Y`'s own formula
does **not** reference the column it's sorting. This is safe when `Y` is a
plain sourced/partition column (e.g. `Month Number` feeding `Month`'s sort);
it is **not** safe when `Y` is a separate calculated column whose `RANKX` (or
any other expression) reads the sorted column itself.

**Fix**: either don't wire `sortByColumn` at all (fine when the target
ordering is plain alphabetical - the default text sort already gives that
result), or compute the rank as part of the table's own calculated-partition
DAX (so it's not a downstream calculated column with a back-reference), or
base the rank on an explicit priority list/lookup that doesn't self-reference.

### Quoted column name inside brackets

**Symptom on open**: `This expression refers to a Partition object named
'Table[Table]', which has an error` (a vague downstream symptom - the actual
parse failure is upstream in the referenced table's own partition).

**Cause**: writing `['Column Name']` or `Table['Column Name']` - putting
single quotes *inside* the square brackets around a column name. This is
invalid DAX. Single quotes wrap a **table** name that contains spaces or
special characters (`'Table Name'[Column]`); the column name inside brackets
never takes quotes, regardless of whether it contains spaces
(`Table[Column Name]` is correct even for a spaced name).

This is an easy mistake specifically because **TMDL's own object-declaration
syntax does use quotes for spaced identifiers** (`column 'Raw Production
Line'`) - that convention does not carry into DAX expressions referencing the
column.

**Check**: grep every changed `.tmdl` file for `['` and `']` (bracket
immediately followed/preceded by a single quote) - zero matches should
remain. `grep -rn "\['\|'\]" definition/tables/*.tmdl`.

**Fix**: remove the inner quotes - `[Column Name]` or `Table[Column Name]`.

### Blank start/end value into `CALENDAR()`

**Symptom on open**: `The start date or end date in Calendar function can not
be Blank value`, referring to a calculated table's partition.

**Cause**: `CALENDAR(StartDate, EndDate)` where `StartDate`/`EndDate` are
derived via `MINX`/`MAXX` over a table that can legitimately be empty - most
commonly the union of dates from fact tables that haven't populated yet
(a cold open with no cached data, a fact table whose source is temporarily
unreachable, a fresh PBIP with no prior refresh). `MAXX` over zero rows
returns `BLANK()`, `MAX(nonBlankDate, BLANK())` does not reliably rescue it
for both endpoints, and `CALENDAR` rejects a blank endpoint outright.

**Check**: every calculated date table sourced from `MIN`/`MAX` over fact
data - does it have an explicit non-blank fallback for **both** endpoints,
not just the start?

**Fix**:
```dax
VAR RawMinDate = MINX ( AllSnapshotDates, [SnapshotDate] )
VAR RawMaxDate = MAXX ( AllSnapshotDates, [SnapshotDate] )
VAR StartDate = MAX ( <FloorDate>, COALESCE ( RawMinDate, <FloorDate> ) )
VAR EndDate = COALESCE ( RawMaxDate, StartDate )
```
`EndDate` falling back to `StartDate` produces a valid degenerate one-day
calendar instead of crashing when there's genuinely no data yet - the table
builds, and it'll correct itself on the next successful refresh.

### General pattern behind all three

Every one of these is the same root cause: **a formula or metadata edge that
is fine under the data/state the author was implicitly assuming, and breaks
under a state (empty table, self-reference, quoted literal) the author didn't
consider.** When hand-authoring TMDL/DAX without a live connection to test
against, explicitly ask for each new formula: *what does this do on an empty
table, a blank value, or the very first evaluation before anything else in
the dependency chain has run?*

## Reconciliation checklist (when live data/connection is available)

Do these for real when a live model connection exists; when it doesn't, say
explicitly that reconciliation was not performed rather than presenting an
unverified number as checked:

- [ ] A new or changed measure's total, at the report's default filter state,
      matches a simple `SUM`/`COUNTROWS` sanity check in the same context
- [ ] A matched-period comparison's "prior period" total, spot-checked for
      one filter combination, matches a manual pivot of the source data for
      the same calendar window
- [ ] A new dimension's row count for a spot-checked key matches the distinct
      count of that key in the source
- [ ] Blank/`BLANK()` cases actually render as blank in the report, not as 0
      (check the visual's format, not just the measure's DAX)
- [ ] A conditional-formatting rule's actual rendered color, for a known
      positive and a known negative test value, matches the intended
      favorable/unfavorable convention

## Before telling the user a change is complete

- [ ] Every file touched is listed explicitly (path + one-line reason)
- [ ] Every assumption made without live-data confirmation is stated as an
      assumption, not presented as verified fact
- [ ] The structural and defect checklists above have been run against every
      changed `.tmdl` file
- [ ] If no live connection was available to actually open/refresh the
      model, say so plainly - "I validated syntax and structure; opening in
      Desktop is the first real test" is honest, "this works" when it hasn't
      been opened is not

## Hard rules

- Never claim a model or report "should work" as a substitute for actually
  checking it against this list.
- Never hide or soften a validation failure to make a change look more
  complete than it is - report it and fix it, or report it as a known
  limitation if it can't be fixed without information you don't have.
- When the user reports an error from Desktop, treat the exact error text as
  ground truth over any assumption made while authoring - re-read the
  specific object it names before proposing a fix.
