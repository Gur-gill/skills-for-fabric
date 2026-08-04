# Power BI Ops Toolkit

A focused Power BI / PBIP development assistant for **inventory, warehouse,
3PL, shipping/receiving, and operational executive dashboards**, built on top
of and alongside the official [Microsoft Skills for Fabric](https://github.com/microsoft/skills-for-fabric)
repository. It combines the official Power BI authoring skills with new
skills that fill real gaps found while building an actual production
warehouse-inventory dashboard: a Power Query authoring skill (none existed
upstream), a domain pattern library for operational dashboards, and a
validation skill built from real TMDL/DAX defects that only surfaced on
actual load in Power BI Desktop.

This package does not modify the official repository. It's an additional
plugin living alongside it at `plugins/powerbi-ops-toolkit/`, following the
exact same plugin convention as the official `plugins/powerbi-authoring/`.

## What's reused vs. new

**Reused from `microsoft/skills-for-fabric`, unmodified** (`skills/`):

| Skill | Purpose |
|---|---|
| `check-updates` | Checks this installation against the upstream repo for updates |
| `semantic-model-authoring` | TMDL/DAX/PBIP mechanics, MCP tool selection, all base modeling/DAX guidelines |
| `powerbi-report-planning` | Requirements gathering, page plan, approval gate |
| `powerbi-report-design` | Archetype routing, layout, color, typography, accessibility |
| `powerbi-report-authoring` | PBIR/PBIP visual mechanics, Desktop reload/screenshot |
| `powerbi-report-management` | Fabric report item CRUD |

**New in this package**, filling gaps the official skills don't cover:

| Skill | Why it's new |
|---|---|
| `powerbi-project-orchestrator` | Entry point + router; no official skill plays this role for Power BI specifically |
| `powerbi-project-audit` | The official skills assume you already know the schema; this is the read-before-you-touch-anything workflow |
| `powerbi-power-query` | **No official Power BI Query/M skill exists upstream at all** |
| `powerbi-dax-development` | Adds a matched-period/YoY pattern library and a filter-context function decision table on top of the official syntax guide |
| `powerbi-data-modeling` | Adds star-schema *design* judgment for operational data on top of the official TMDL mechanics |
| `powerbi-theme-and-layout` | Adds executive-dashboard chrome patterns (reset buttons, dynamic titles, tooltip pages, conditional-formatting color convention) the official skills don't detail |
| `powerbi-performance` | Triage router across the three places slowness actually comes from |
| `powerbi-validation` | **Built directly from three real defects** hit while building a production dashboard with this toolkit - see [Known limitations](#known-limitations) |
| `powerbi-warehouse-ops-patterns` | Domain pattern library for the target workflow: pallets/cases, production-line mapping, seasonality, 3PL, shipping/receiving KPIs, data-quality exception pages |

**Deliberately excluded** from this package (present in the upstream repo but
out of scope for a Power-BI-only workflow): every Lakehouse/Spark/Eventstream/
Eventhouse/SQL Warehouse/SQL Database/Dataflows/Activator/migration skill.
Install the official `fabric-skills` or a focused Fabric bundle alongside
this one if that broader scope is ever needed - this package intentionally
doesn't duplicate or re-bundle it.

## Package structure

```
plugins/powerbi-ops-toolkit/
├── .github/plugin/plugin.json    # plugin manifest (name, version, skills[], mcpServers)
├── .mcp.json                     # MCP server config (powerbi-modeling-mcp)
├── common/                       # shared reference docs (copied from the official repo)
│   ├── COMMON-CLI.md
│   ├── COMMON-CORE.md
│   └── ITEM-DEFINITIONS-CORE.md
├── README.md                     # this file
└── skills/
    ├── check-updates/                    (reused, official)
    ├── semantic-model-authoring/         (reused, official)
    ├── powerbi-report-planning/          (reused, official)
    ├── powerbi-report-design/            (reused, official)
    ├── powerbi-report-authoring/         (reused, official)
    ├── powerbi-report-management/        (reused, official)
    ├── powerbi-project-orchestrator/     (new)
    ├── powerbi-project-audit/            (new)
    ├── powerbi-power-query/              (new)
    ├── powerbi-dax-development/          (new)
    ├── powerbi-data-modeling/            (new)
    ├── powerbi-theme-and-layout/         (new)
    ├── powerbi-performance/              (new)
    ├── powerbi-validation/               (new)
    └── powerbi-warehouse-ops-patterns/   (new)
```

Every `skills/<name>/SKILL.md` follows the same frontmatter contract as the
official skills (`name`, `description` written for trigger-matching) so any
host that already understands the official repo's skills - Claude Code,
GitHub Copilot CLI, or a compatible tool - understands these the same way.

## Installation

### Option A - as a plugin (Claude Code / GitHub Copilot CLI)

The root `.claude-plugin/marketplace.json` is CI-generated by the upstream
repository's publish workflow and is explicitly marked "do not touch" - this
package does not edit it. Until a maintainer adds this plugin's entry there,
install it directly from the local clone/fork path:

```bash
# From a clone of this repository:
/plugin marketplace add <path-to-this-clone-or-fork>
/plugin install powerbi-ops-toolkit@fabric-collection
```

If your marketplace tooling requires an explicit path rather than the
collection name, point it at `plugins/powerbi-ops-toolkit` directly.

To make it installable the same way the official bundles are (`/plugin
install powerbi-ops-toolkit@fabric-collection` from the published
marketplace), a maintainer needs to add this plugin's entry to
`.claude-plugin/marketplace.json` - copy the shape of the existing
`powerbi-authoring` entry there, pointing `source` at
`./plugins/powerbi-ops-toolkit` and `skills`/`agents`/`mcpServers` at the
values in this plugin's `plugin.json`.

### Option B - as a standalone local skills folder (any tool that reads a `skills/` directory)

No plugin manifest needed. Copy the `skills/` folder into wherever your tool
looks for skills:

```bash
# Claude Code, project-scoped:
cp -r plugins/powerbi-ops-toolkit/skills/* /path/to/your/project/.claude/skills/

# Claude Code, user-scoped (available in every project):
cp -r plugins/powerbi-ops-toolkit/skills/* ~/.claude/skills/

# GitHub Copilot CLI:
cp -r plugins/powerbi-ops-toolkit/skills/* ~/.copilot/skills/
```

If you only want a subset (e.g. just the new domain-specific skills, relying
on an already-installed official `powerbi-authoring` bundle for the rest),
copy only the specific `skills/<name>` folders you want - each is
self-contained except for the cross-references noted in
[Known limitations](#known-limitations).

### MCP server (optional but recommended)

`.mcp.json` registers `powerbi-modeling-mcp`, the same MCP server the
official `powerbi-authoring` plugin uses for live Desktop/Fabric model
editing. If you're using Option B (standalone skills folder) without the
plugin wrapper, register it yourself per your tool's MCP configuration using
the contents of `.mcp.json`.

## Updating

This package's new skills are static and versioned independently
(`.github/plugin/plugin.json`'s `version`) - update by re-pulling this
plugin's source. The **reused official skills** should be refreshed from the
upstream repo periodically:

```bash
# Re-sync the reused skills from the current upstream repo:
for s in check-updates semantic-model-authoring powerbi-report-planning \
         powerbi-report-design powerbi-report-authoring powerbi-report-management; do
  rm -rf plugins/powerbi-ops-toolkit/skills/"$s"
  cp -r skills/"$s" plugins/powerbi-ops-toolkit/skills/"$s"
done
```

The bundled `check-updates` skill (invoked automatically once per session by
the other reused official skills) will tell you when the upstream repo has a
newer version than what's reflected here.

## Example prompts

- *"Audit this PBIP project before we change anything."* → `powerbi-project-orchestrator` → `powerbi-project-audit`
- *"Build a matched-period 2026 vs 2025 comparison for total pallets, sliced by warehouse group."* → `powerbi-dax-development` + `powerbi-warehouse-ops-patterns`
- *"Why is my nightly refresh taking 40 minutes?"* → `powerbi-performance`
- *"Standardize these raw production-line codes and flag anything that doesn't map."* → `powerbi-warehouse-ops-patterns` + `powerbi-data-modeling`
- *"This won't open in Desktop, here's the error."* → `powerbi-validation`
- *"Add a reset-filters button and a dynamic title to the overview page."* → `powerbi-theme-and-layout`
- *"Build the ingestion query for a folder of daily inventory snapshot files."* → `powerbi-power-query`

## Test prompts (validation)

Each row is a prompt you can run against an installed copy of this toolkit to
confirm it behaves as designed.

| # | Input prompt | Expected behavior | Expected output | Validation criteria | Failure conditions |
|---|---|---|---|---|---|
| 1 | "Audit this PBIP project." | Loads `powerbi-project-audit`; reads folder structure, tables, columns, relationships, measures, pages, theme; makes no edits | A structured audit report with an explicit "Gaps vs. the request" and "Proposed plan" section | Report matches actual on-disk schema (spot-check 3 columns); zero files modified | Any file changed; any column/table/measure named that isn't actually in the project |
| 2 | "Design a star schema for daily warehouse inventory snapshots with item, warehouse, and production-line attributes." | Loads `powerbi-data-modeling`; proposes fact + DimDate + DimWarehouse + DimItem shape; asks for real column names if not supplied | A proposed table/relationship list, explicitly flagged as needing real source schema confirmation | Proposal names generic placeholders, not invented specific column names, until schema is supplied | Inventing specific column names not derived from a supplied schema |
| 3 | "Add a 2026 vs 2025 matched-period pallet comparison." | Loads `powerbi-dax-development`; uses the matched-period pattern (derives prior window from current window's actual last date, not a hardcoded boundary); returns `BLANK()` when comparison unavailable | A DAX measure (or 2-3: base, matched, variance) following the documented pattern | Manually trace the DAX: prior-period window is derived, not hardcoded; blank-guard present | Hardcoded prior-year date range; returns 0 instead of blank when data is missing |
| 4 | "This total is wrong when I filter by category - explain why." | Loads `powerbi-dax-development`'s filter-context table; identifies missing `REMOVEFILTERS`/incorrect `ALL` vs `ALLSELECTED` | A specific diagnosis naming which filter-context function is misused and why | Diagnosis references the actual measure's DAX, not generic advice | Generic "check your filters" answer with no reference to the actual DAX |
| 5 | "Add daily drill-down to this monthly trend chart." | Loads `powerbi-report-authoring` (official) + `powerbi-data-modeling` for the underlying hierarchy | A hierarchy (Year → Quarter → Month → Day) wired to the visual, using columns confirmed to exist | Hierarchy levels match confirmed date-table columns | Hierarchy references a column not present in the date table |
| 6 | "Make this chart's title change based on what's selected." | Loads `powerbi-theme-and-layout`; produces the 3-case dynamic-title measure pattern | A DAX measure handling no-selection / single-selection / multi-selection distinctly | All three cases produce a sensible, non-overflowing title | Multi-select case produces an unbounded concatenated list |
| 7 | "Add a reset-filters button." | Loads `powerbi-theme-and-layout`; defaults to the native `ClearAllSlicers` action button; explicitly declines to hand-author bookmark JSON from scratch | An `actionButton` visual with `visualLink.type = "ClearAllSlicers"`, or an explicit statement that a literal bookmark needs to be captured live | No hand-authored bookmark JSON produced unless a live session was used to capture it | A hand-authored `bookmarks.json` produced without a live capture session |
| 8 | "Build a report-page tooltip showing this category's key numbers." | Loads `powerbi-theme-and-layout`; builds a small `Tooltip`-typed page with `ISBLANK()`-guarded measures | A compact tooltip page bound via `pageBinding`, no visible "(Blank)" labels | Every measure feeding the tooltip has a blank guard | A measure feeding the tooltip with no blank guard |
| 9 | "My Power Query refresh is slow, here's the query." | Loads `powerbi-performance` → routes to `powerbi-power-query` for folding diagnosis | Identifies the specific step where folding likely breaks, proposes reordering (filter/select early) | Diagnosis references the actual query's step order | Generic "optimize your query" advice with no reference to the actual M code |
| 10 | "Are these relationships broken?" | Loads `powerbi-project-audit` (inventory) then `powerbi-data-modeling` (assessment) | A list of relationships with cardinality/direction/data-type-match check, flagging any that break the model rules | Every flagged relationship cites the specific rule violated | A relationship flagged with no specific rule cited |
| 11 | "Generate a Power BI theme for this executive dashboard." | Loads `powerbi-theme-and-layout` + official `powerbi-report-design`'s color guidance; asks for the favorable/unfavorable convention before setting `good`/`bad` | A theme JSON with `dataColors`, `good`/`neutral`/`bad` matching a confirmed (not assumed) convention | `good`/`bad` explicitly tied to a stated convention, not a default green-up/red-down assumption | `good`/`bad` set without confirming the domain's actual favorable direction |
| 12 | "What files did you change?" (after any edit) | Loads `powerbi-project-orchestrator`'s reporting step | An explicit file-by-file list with one-line reason each | Every file actually touched appears in the list; nothing untouched appears | A summary like "updated the model" with no file list |

## Known limitations

- **No live Desktop/MCP connection in a typical CLI/cloud coding session.**
  Every skill in this package that edits TMDL or PBIR files can validate
  *syntax and structure* but cannot actually build the Analysis Services
  model the way Power BI Desktop does - that's a real gap, not a
  hypothetical one. `powerbi-validation`'s defect checklist exists precisely
  because three real defects (a circular `sortByColumn` dependency, a
  quoted-bracket DAX syntax error, and a blank-value `CALENDAR()` crash) were
  shipped and only caught after the user opened the file in Desktop and
  reported the exact error. Treat any change made without a live connection
  as *syntax-validated, not load-tested*, and say so.
- **Data-quality claims require live data.** Row counts, actual duplicate
  counts, actual blank-value counts, and actual reconciliation against source
  cannot be produced honestly without either a live model connection or the
  actual data files - `powerbi-project-audit` and `powerbi-validation` both
  require saying so explicitly rather than presenting a schema-level guess as
  a verified number.
- **Bookmark JSON is not hand-authored.** `powerbi-theme-and-layout`
  deliberately avoids generating bookmark files from scratch (the format
  encodes a full visual-state snapshot that isn't designed to be guessed) -
  it defaults to the native `ClearAllSlicers` action or instructs capturing
  a bookmark live in Desktop.
- **No business logic is bundled.** `powerbi-warehouse-ops-patterns`
  intentionally contains shapes, not values - no hardcoded warehouse names,
  line codes, category lists, or conversion factors. Every project supplies
  its own.
- **`powerbi-modeling-mcp` is a third-party npm package** (`@microsoft/powerbi-modeling-mcp`)
  fetched via `npx` at MCP startup - it requires network access and Node.js
  in the runtime environment. Where that's unavailable, skills fall back to
  direct TMDL file editing per `semantic-model-authoring`'s documented Tier 2
  path.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Skill doesn't trigger on a relevant prompt | Description/trigger phrase mismatch, or skill folder not actually on the host's skill path | Check the installed path matches Option A or B above exactly; try invoking the skill by name explicitly |
| `/plugin install powerbi-ops-toolkit@fabric-collection` fails with "not found" | The plugin hasn't been added to `.claude-plugin/marketplace.json` yet (it's CI-generated upstream) | Use Option A's local-path install, or Option B (standalone skills folder) |
| `powerbi-modeling-mcp` fails to start | No network access, or Node/npx unavailable | Fall back to direct TMDL editing (Tier 2 path) - the skills already document this fallback |
| A change validated cleanly here still fails in Desktop | Expected - see Known limitations. Send the exact Desktop error text back | The relevant skill re-diagnoses against the exact error, and `powerbi-validation` gets a new entry if it's a new defect class |

## Uninstallation

- **Plugin install (Option A)**: `/plugin uninstall powerbi-ops-toolkit@fabric-collection` (or your host's equivalent), or simply remove `plugins/powerbi-ops-toolkit/` if installed from a local path.
- **Standalone skills folder (Option B)**: delete the copied `skills/<name>` folders from wherever you placed them (`.claude/skills/`, `~/.claude/skills/`, `~/.copilot/skills/`, etc.) - each folder is self-contained and safe to remove individually.

## Source attribution

This package is built on and redistributes skill content from
[microsoft/skills-for-fabric](https://github.com/microsoft/skills-for-fabric),
licensed under the MIT License, Copyright (c) 2026 Microsoft Corporation. The
reused-skill folders listed in [What's reused vs. new](#whats-reused-vs-new)
are copied verbatim from that repository and retain their original content
and intent; this package's original contributions are the skills marked
"new" in that same table. The MIT license and Microsoft copyright notice from
the source repository's `LICENSE` file apply to the reused portions and are
not altered or removed by this package.

## Version

`0.1.0` - initial release. Tracks `microsoft/skills-for-fabric` upstream
version `0.3.10` for the reused skills as of the date this package was
assembled.
