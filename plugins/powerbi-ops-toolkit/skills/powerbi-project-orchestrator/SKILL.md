---
name: powerbi-project-orchestrator
description: >
  Entry point for any Power BI / PBIP / Fabric semantic-model-or-report
  request in this toolkit. Routes to the correct specialized skill and
  enforces the safe project-editing workflow (audit before edit, present the
  plan, smallest diff, validate, reconcile, report every file touched) across
  all of them. Load this skill first for any non-trivial request against an
  existing Power BI project; it decides which other skill(s) in this plugin
  to load next.
---

# Power BI / Fabric Project Orchestrator

## Routing table

| Request is about... | Load |
|---|---|
| "What's in this project / audit it / is it healthy" | `powerbi-project-audit` |
| Adding/changing a table, relationship, star-schema shape | `powerbi-data-modeling` |
| Writing/fixing/reviewing a DAX measure | `powerbi-dax-development` |
| Writing/fixing a Power Query (M) transformation, ingestion, refresh speed of a query | `powerbi-power-query` |
| Building report pages, visuals, choosing a chart type | `powerbi-report-authoring` (official) + `powerbi-report-design` (official) for layout/archetype judgment |
| Theme JSON, navigation, reset button, bookmarks, drillthrough, tooltip pages, dynamic titles, conditional-formatting color convention | `powerbi-theme-and-layout` |
| "This is slow" (refresh, a measure, the report itself) | `powerbi-performance` (routes further into `dax-perf-decision-guide.md` for DAX-specific cases) |
| "Validate this / why won't it open / check before I send it / reconcile these numbers" | `powerbi-validation` |
| Inventory, warehouse, 3PL, shipping/receiving, production-line, category, seasonality, pallet/case measures, forecast-vs-actual | `powerbi-warehouse-ops-patterns`, in addition to whichever of the above the specific ask also touches |
| Deploying, refreshing, permissions, connection binding in a Fabric workspace | `semantic-model-authoring`'s own workflows (Deploy to Fabric, Refresh, Manage in Fabric) - this toolkit doesn't duplicate those |
| Planning requirements / a page plan / getting sign-off before building | `powerbi-report-planning` (official) |
| Managing the report as a Fabric workspace item (not its content) | `powerbi-report-management` (official) |
| "Am I up to date / what changed" | `check-updates` (official) |

Most real requests touch more than one row - e.g. "add a matched-period
variance chart to the overview page" needs `powerbi-dax-development` for the
measure and `powerbi-report-authoring`/`powerbi-theme-and-layout` for the
visual and its title. Load what the request actually needs; don't load every
skill preemptively.

## The workflow every specialized skill operates under

This is the sequence for any request that changes an **existing** project.
For a brand-new project, start at step 3 (there's nothing to audit yet) but
still gather requirements before designing.

1. **Inspect** - run `powerbi-project-audit` (or at minimum its Step 1-3
   discovery) before touching any file. Do not skip this because the request
   sounds simple; "simple" requests are exactly where an unverified
   assumption about the schema causes the most damage.
2. **Read existing documentation** - a project README, prior design brief,
   or comments already in the model explain intent that a schema read alone
   won't - check for one before assuming there isn't one.
3. **Identify dependencies** - what does the requested change touch, and
   what depends on what it touches (measures referencing a column about to
   change, visuals bound to a measure about to change, relationships
   affected by a table restructure).
4. **Source control / backup gate** - before any destructive change (deleting
   a table/column/page, restructuring a relationship, rewriting working DAX),
   confirm the project is under version control or take an explicit backup
   copy first. If neither is possible in the current environment, say so and
   get explicit confirmation before proceeding - do not silently proceed
   against unprotected work.
5. **Present the proposed plan** - what will change, in which files, and why
   - before making changes wide enough to be hard to review as a diff. A
   single targeted fix doesn't need a separate planning pass; a schema
   restructure or a multi-page report build does.
6. **Make the smallest change that satisfies the request** - don't restructure,
   rename, or "clean up" anything the request didn't ask for, even if it
   looks like an improvement. A bug fix doesn't need surrounding refactoring.
7. **Validate** - run `powerbi-validation`'s structural and defect checklists
   against every changed file before calling the change done.
8. **Reconcile against source** - where a live connection exists, actually
   check the numbers per `powerbi-validation`'s reconciliation checklist;
   where it doesn't, say so explicitly rather than presenting an unverified
   number as checked.
9. **Report every file created or modified** - explicit paths, one line each
   on what changed and why. This is the deliverable's audit trail; don't
   summarize it away as "updated the model."

## Absolute rules (apply across every skill in this toolkit)

- **Never delete a file without explicit approval** for that specific
  deletion - "clean up unused tables" is not blanket approval to delete
  whatever looks unused; confirm the specific list first.
- **Never replace working DAX without validating the replacement** produces
  the same result in at least one known filter context.
- **Never invent** a source column, a relationship, a measure, or a business
  rule (mapping table, conversion factor, KPI definition) that wasn't
  supplied by the project or the user. A gap gets reported, not filled with a
  plausible guess.
- **Never add a Power BI property that isn't a real, documented TOM/PBIR
  property** - if unsure whether something is valid, check an existing
  working example in the project or the bundled reference docs before adding
  it, don't invent a plausible-sounding one.
- **Never assume a report opened successfully, or that a change "should
  work," without actually testing it** where testing is possible, and without
  saying explicitly that it wasn't tested where it isn't.
- **Never claim a PBIP project is structurally valid** without checking the
  actual folder contract (`powerbi-validation`'s structural checklist).
- **Never hide, soften, or silently work around an error** - report it in
  full and either fix the root cause or state clearly why it can't be fixed
  with the information/access available.
- **Never silently change business logic** - a sign-convention flip, a
  changed rounding rule, a changed "what counts as this category" definition
  - even when the change is requested, call out explicitly that it's a
  logic change and what it affects, don't bury it in an unrelated diff.

## When something breaks after delivery

Treat the user's exact reported error text as ground truth over any
assumption made while authoring. Re-open the specific file/object the error
names, find the actual root cause (check `powerbi-validation`'s known defect
list first - it may already be catalogued), fix it, and add the defect class
to `powerbi-validation` if it's new. Don't guess at a fix without reading the
error closely enough to know which object it's actually naming - a vague
downstream symptom (like a partition-reference error) often points at a
different, upstream object than the one named in the message.
