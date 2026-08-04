---
name: powerbi-power-query
description: >
  Author and review Power Query (M) transformations for Power BI semantic
  models: source connections, staging vs. final query separation, data types,
  query folding, unused-column removal, folder-based file ingestion, and
  data-quality guard steps. Load this skill before writing or editing any M
  code, or before diagnosing a slow or fragile Power Query refresh. Triggers:
  "write a Power Query transformation", "clean this data source", "why is
  refresh slow", "ingest daily files from a folder", "the column names keep
  changing".
  Does NOT cover DAX or the semantic model side of import - see
  powerbi-dax-development and powerbi-data-modeling for that.
---

# Power BI / Power Query (M) Authoring

There is no dedicated Power Query skill upstream in `semantic-model-authoring` -
it treats the M partition as a fixed string to preserve. This skill fills that
gap: it's for when the M *itself* is the thing being written or fixed.

## Before writing anything

Inspect the actual source schema first - column names, data types, and sample
values - rather than assuming from a file name or a prior version of the query.
Source schemas drift (a vendor adds a column, a warehouse renames a field); a
query written from memory is a query that silently breaks or silently mis-types
data on the next refresh.

If the source is not reachable from the current session (a local Excel file on
someone's OneDrive, a gateway-only on-prem source), say so explicitly and work
from the schema the user provides or that's already encoded in the existing
partition's `Table.TransformColumnTypes` step - do not invent columns that
"probably" exist.

## Core structure: staging vs. final

Separate any query that does source connection + heavy shaping from the query
that actually loads into the model:

- **Staging query**: connects to the source, does the expensive
  transformation (folding-friendly filters, joins, unpivots). Set
  **Enable Load = false** unless it also needs to load standalone.
- **Final query**: references the staging query, does the last mile
  (rename to model-facing names, final type assignment) and loads.

This keeps the model's Query Dependencies view readable and means a schema
fix in the staging query doesn't require re-auditing every downstream step.

## Column discipline

- **Select only what the model needs, as early as possible.** Add a
  `Table.SelectColumns` step right after the source step (before
  `Table.TransformColumnTypes`), not at the end - trimming early reduces the
  data volume every subsequent step has to process, and it forces you to
  reconcile "unused" against a real grep of the model/report rather than a
  guess. Before removing a column, confirm no DAX measure or calculated
  column/table references it (`grep` the `.tmdl` files, or use
  `semantic-model-authoring`'s `INFO` metadata discovery) - a column that
  looks unused in the report can still be a hidden input to a calculated
  table.
- **Assign explicit, correct data types** in one `Table.TransformColumnTypes`
  step - don't leave `any`/inferred types flowing into the model. Match the
  literal source type (`type any` is sometimes correct for a column with
  mixed nulls, but should be a deliberate choice, not a leftover default).
- **Avoid fragile column-position logic** (`Table.RenameColumns` by position,
  `Table.Column(t, "Column1")` after a positional pivot). Reference columns
  by name. If a source genuinely has no headers, promote/name them
  immediately in one step and never touch positional access again downstream.

## Query folding

Prefer transformations the connector can fold back to the source (filters,
column selection, joins against other folding sources, simple type changes)
over transformations that force local evaluation (custom M functions applied
row-by-row, `Table.Buffer`, most text/date functions applied via
`Table.AddColumn` with a lambda). Folding matters most on the *first* filter
and select steps - once folding breaks, every later step runs locally even if
it would have folded on its own. Check fold status via "View Native Query" in
Desktop (right-click the last step) where the connector supports it; if it's
greyed out, folding already broke upstream.

## Handling change without silently breaking

- **Missing file / changed schema**: fail loudly with a clear error rather
  than silently producing nulls or an empty table. If a folder-based ingestion
  pattern needs to tolerate an occasionally-missing daily file, make that
  explicit (`try ... otherwise` with a comment explaining why, not a bare
  swallow).
- **Never silently replace invalid values** (e.g. coercing a bad numeric
  string to 0, or a bad date to a default date) without the user having asked
  for that specific replacement rule. Prefer surfacing invalid rows to a
  visible data-quality output (see `powerbi-warehouse-ops-patterns`'
  exception-table pattern) over quietly cleaning them away - a value made to
  look valid can no longer be caught by any downstream check.
- **Add lightweight data-quality guard steps** where the domain calls for
  them: a filter/flag step that counts or isolates blank keys, negative
  quantities, or duplicate natural keys, surfaced as a separate output rather
  than silently dropped from the loaded table.

## Folder-based ingestion (daily / weekly files)

For a pattern that ingests every file in a folder (e.g. one workbook per day):

1. `Folder.Files(path)` (or `SharePoint.Files` for a library) as the source
   step - filter by name pattern / extension before anything else, so folding
   or at least early pruning happens before the expensive part.
2. A single custom function (`(fileContent) => ...`) that extracts the table
   from one file's binary - defined once, applied via
   `Table.AddColumn(..., each ExtractTable([Content]))`, then expanded.
3. Add a column capturing the source file name and its modified date before
   expanding - this is what makes "why does this row look wrong" traceable
   back to a specific file later, and lets a data-quality check flag a file
   whose date doesn't match its expected snapshot date.
4. Parameterize the folder path as a Power Query parameter
   (`IsParameterQuery=true` - see `semantic-model-authoring`'s
   [Parameters](../semantic-model-authoring/references/tmdl-guidelines.md#parameters)
   section for the TMDL side) rather than hardcoding it in the M, so moving
   the drop folder doesn't require editing the query.

## Documentation

Document the source path/connection and any parameters directly in the query
(a comment step or a clearly named parameter), and note in the model's README
or audit output which queries are staging-only (`Enable Load = false`) so a
future editor doesn't "fix" what looks like a missing table.

## Hard rules

- Don't invent a source column that isn't in the actual schema you inspected.
- Don't remove a column without checking it's genuinely unreferenced anywhere
  downstream (DAX, calculated tables, report visuals).
- Don't silently coerce or drop invalid data - surface it.
- Don't hardcode a path/parameter that the model already parameterizes
  correctly - reuse the existing parameter.
