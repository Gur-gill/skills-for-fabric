---
name: powerbi-project-audit
description: >
  Inspect an existing Power BI project (PBIP folder, PBIX, or live Desktop/Fabric
  model) before making any change to it. Builds a factual inventory of tables,
  columns, data types, row-level grain, relationships, existing measures, report
  pages, theme, and data-quality signals - then produces a written audit and a
  proposed-change plan for approval. Load this skill FIRST whenever a request
  touches an existing project ("audit this report", "what's in this model",
  "before you change anything, tell me what's here", "is this project healthy").
  Never modify files as part of this skill - it is read-only.
---

# Power BI Project Audit

Read-only inspection. This skill never edits a file. Its output is a written
report plus a proposed plan; the actual edit happens afterward under
`powerbi-project-orchestrator`'s workflow, once the plan is confirmed.

## Why this exists

Every downstream skill in this toolkit (`powerbi-data-modeling`,
`powerbi-dax-development`, `powerbi-power-query`, `powerbi-report-authoring`)
assumes it already knows the real schema, the real grain, and what's already
working. Guessing any of that produces exactly the class of defect this toolkit
exists to prevent: invented columns, invented relationships, "helpful"
rewrites of DAX that was already correct, and silent business-logic changes.

## Step 1 - Locate the project

- **PBIP folder**: look for `<Name>.pbip`, `<Name>.Report/`, `<Name>.SemanticModel/`.
  Load [pbip.md](../semantic-model-authoring/references/pbip.md) for the folder
  contract before reading anything inside it.
- **PBIX only, no PBIP**: there is no text-editable definition. State this
  explicitly and stop before Step 2 - recommend the user save as PBIP from
  Desktop (File > Save As > Power BI Project) if file-based editing is wanted,
  or connect live via `powerbi-modeling-mcp` per
  [Tool Selection Priority](../semantic-model-authoring/SKILL.md#tool-selection-priority).
- **Live model** (Desktop or Fabric workspace, MCP connected): prefer MCP
  inspection over reading files - see the anti-pattern warning in
  `semantic-model-authoring`'s Tool Selection Priority. The live model is
  ground truth; stale TMDL on disk is not.

## Step 2 - Inventory the semantic model

For every table, record without embellishing or guessing:

- Table name, storage mode (import / DirectQuery / Direct Lake / dual),
  whether it's a calculated table, whether `excludeFromModelRefresh` is set
- Every column: name, `dataType`, `isHidden`, `sortByColumn`, whether it's a
  calculated column vs. a sourced column
- Every measure: name, `displayFolder`, whether its DAX references tables/columns
  that actually exist in the tables just inventoried
- Every relationship: from/to columns, cardinality, cross-filter direction,
  active/inactive
- The M partition source for every import-mode table - note file paths,
  parameters, and whether the source is reachable from the current environment
  (a Windows OneDrive path is not reachable from a Linux/cloud session; say so)

Use [Workflow: Discover Semantic Model Metadata](../semantic-model-authoring/SKILL.md#workflow-discover-semantic-model-metadata)
for the actual discovery mechanics (MCP TOM inspection, or DAX `INFO` functions
when MCP is unavailable or you lack Write access).

## Step 3 - Inventory the report

- Every page: display name, hidden/visible/tooltip/drillthrough type, filters
- Every visual per page: visual type, fields bound (category/values/tooltips),
  any conditional formatting rules and their literal color values, drillthrough
  wiring, sync-slicer group membership
- Existing bookmarks and what state each one captures
- The applied theme (base + custom overrides) and registered static resources
  (logos, images)

## Step 4 - Data-quality signals (schema-level, not row-level)

Without live data access you can only audit the *shape* of quality risk, not
actual row counts - say so explicitly rather than reporting fabricated numbers:

- Columns that look like they should never be blank (keys, dates) but have no
  constraint or cleansing step upstream
- Any classification/mapping logic (a `SWITCH` producing a business-friendly
  label from a raw code) - check whether it has a documented fallback for
  unmapped raw values, or whether it silently passes them through
- Any date-range filtering that happens only in DAX (e.g. `>= DATE(2024,1,1)`
  as a measure filter) rather than in Power Query - flag this: the excluded
  rows are still loaded into the model, wasting memory and refresh time, and
  any measure that forgets the filter will silently include them
- Duplicate-risk: is there a declared grain (e.g. one row per Date + Item +
  Warehouse)? Is anything enforcing it, or is it just assumed?

If live data access **is** available (MCP with Write, or a connected model),
run the row-level checks for real instead of describing them as hypothetical -
see `powerbi-validation`'s reconciliation checklist.

## Step 5 - Write the audit

Structure the output exactly like this - do not skip sections, and do not fill
a section with invented content if the answer is "none found" or "couldn't
verify without live data":

```markdown
## Project Audit: <name>

### Source
<PBIP folder / PBIX / live model, and how you connected>

### Semantic model
<tables, columns, types, relationships, measures - as a scannable table, not prose>

### Report
<pages, visuals, bookmarks, theme>

### Data-quality risks found
<schema-level risks from Step 4, each tagged VERIFIED (checked against live
data) or UNVERIFIED (schema-only, no live data)>

### Gaps vs. the request
<what the user asked for that the model/report does not yet support - missing
columns, missing dimensions, missing pages>

### Proposed plan
<the smallest set of changes that closes the gaps, each tagged with which file(s)
it touches>
```

## Hard rules

- Never invent a column, relationship, or measure that "should" exist. If the
  audit can't find something the request needs, say so in **Gaps vs. the
  request** and stop there - do not fabricate a plausible-sounding substitute.
- Never claim a PBIP project is structurally valid without actually checking
  for `<Name>.pbip`, `definition.pbism`, and `definition.pbir` per
  [pbip.md](../semantic-model-authoring/references/pbip.md).
- Never claim a report "opened successfully" or "should work" - you cannot
  render Power BI Desktop from a file-editing session. Say explicitly that
  rendering was not verified and by whom it needs to be (the user, in Desktop).
- Present the plan and stop. Do not proceed to `powerbi-project-orchestrator`'s
  edit workflow without the plan being confirmed, unless the user's original
  request already explicitly pre-approved the scope (e.g. "fix the X bug" is
  pre-approval for touching X; "rebuild the whole model" is not pre-approval
  for a specific implementation).
