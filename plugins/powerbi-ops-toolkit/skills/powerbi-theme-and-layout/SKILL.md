---
name: powerbi-theme-and-layout
description: >
  Build the executive-dashboard chrome of a Power BI report - theme JSON,
  navigation menus, reset buttons/bookmarks, drillthrough and tooltip pages,
  dynamic titles, and conditional-formatting color conventions. Load when the
  request is about report look-and-feel or interaction plumbing rather than
  which visual to use for which question. Triggers: "build a theme", "add a
  reset button", "make the title change with the filter", "add a tooltip
  page", "build navigation between pages".
  Defers visual-mechanics (PBIR JSON structure, individual visual types) to
  the bundled powerbi-report-authoring skill and design/layout judgment to
  powerbi-report-design - this skill is the pattern library for the
  executive-dashboard-specific chrome those two don't cover in depth.
---

# Power BI Theme, Navigation & Interaction Chrome

Load [theming.md](../powerbi-report-authoring/references/theming.md) and
[re-theming.md](../powerbi-report-authoring/references/re-theming.md) for
theme JSON mechanics, and `powerbi-report-design`'s
[color.md](../powerbi-report-design/references/color.md) and
[layout.md](../powerbi-report-design/references/layout.md) for the underlying
design judgment. This skill is the pattern library for the specific
interactive chrome an executive/operational dashboard needs.

## Theme JSON

A custom theme is a base theme (Power BI's built-in or organizational base)
plus a registered override JSON in `StaticResources`. At minimum, define:

- `dataColors` - the categorical palette, ordered so the first 1-2 entries are
  the colors used most often (primary brand accent first)
- `background` / `foreground` - canvas and default text
- `good` / `neutral` / `bad` - **must match the report's actual variance
  convention**, not a generic traffic-light default. For operational
  inventory/warehouse reporting, a metric increasing is not automatically
  "good" - confirm with the user (or the existing report) which direction is
  favorable before setting these, and make sure every visual's conditional
  formatting uses the *same* convention. A theme's `good`/`bad` and a chart's
  hardcoded conditional-formatting hex values disagreeing is a real defect
  class, not a hypothetical - check both, not just one.
- `visualStyles` - container border/radius/shadow, `card`/`table`/`slicer`
  defaults so every visual doesn't need per-visual formatting overrides
- Register the logo/image as a `StaticResources/RegisteredResources` item, not
  a hardcoded external URL - it must render without network access

## Navigation

A `pageNavigator` visual with `showHiddenPages: false` auto-populates from the
report's visible pages in `pageOrder` - no manual page list to maintain. Prefer
this over hand-built navigation buttons per page unless the report needs a
non-standard nav layout the built-in visual can't produce. Keep hidden
pages (tooltip pages, admin/data-quality pages) genuinely hidden
(`"visibility": "HiddenInViewMode"` in the page JSON) so they don't appear in
the nav or get reached by accidental scrolling.

Navigation clicks must never alter filters - if navigation is built from
bookmarks instead of the native page-navigator visual, make sure each
navigation bookmark has **"Data" unchecked** in its bookmark options so it
only changes the active page/display state, not filter selections.

## Reset Filters

Two valid mechanisms - pick based on what "reset" needs to mean:

1. **Native `ClearAllSlicers` action button** (`visualLink.type =
   "ClearAllSlicers"` on an `actionButton` visual). Clears every slicer on
   the current page back to "all selected." Simple, low-risk, does not touch
   visual visibility, drill state, or navigation - because it can't, it only
   ever touches slicer selections.
2. **A captured bookmark** when "reset" needs to restore more than slicer
   state (a specific default drill level, a specific default visual
   visibility toggle). Bookmarks encode a full visual-state snapshot;
   capturing one correctly requires actually setting up that state in
   Desktop and clicking "Add" - **do not hand-author bookmark JSON from
   scratch**, the format is not designed to be guessed and a malformed
   bookmark can silently do nothing or do the wrong thing. If you don't have
   a live Desktop/MCP session to capture it in, use option 1 and say
   explicitly that a literal bookmark-based reset needs to be captured live.

Either way, verify the reset does **not** accidentally reset something it
shouldn't: page display settings, navigation state, or a drill level that's
meant to stay fixed.

## Drillthrough

- The drillthrough target page carries the drillthrough fields in its
  `filterConfig.filters` with `"howCreated": "Drillthrough"` - these must
  match fields that are actually bound on the source visual (category axis,
  legend), not arbitrary related fields.
- Cross-report drillthrough and "Keep all filters" are separate toggles from
  the field wiring - decide both deliberately; "Keep all filters" on by
  default is usually right for an operational drill-to-detail page (the user
  expects the detail page to still respect their date/warehouse/line
  selection), but confirm rather than assume.

## Tooltip pages

A tooltip page is a small page (`"type": "Tooltip"`, sized to the tooltip
footprint, not the full canvas) bound via `pageBinding`, with its filter
fields (`howCreated: "Drillthrough"`) matching whatever the host visual's
category/legend actually is. Keep it to a handful of cards/compact visuals -
a tooltip page cluttered with a full chart defeats the purpose. Never show a
raw blank or "(Blank)" label in a tooltip - guard every measure feeding it
with an `ISBLANK()` check that returns an empty string or a zero-width space
instead.

## Dynamic titles

Bind a chart's title `text` property to a measure (via the title's `fx`
button in Desktop, or the equivalent `Measure` expression node in the title
object's PBIR JSON) rather than leaving it static, whenever the chart's
meaning changes with the selection. The measure should handle exactly three
cases and nothing else ambiguous:

```dax
VAR SelectedCount = COUNTROWS ( ALLSELECTED ( Dim[Column] ) )
VAR TotalCount = CALCULATE ( DISTINCTCOUNT ( Dim[Column] ), REMOVEFILTERS ( Dim[Column] ) )
VAR SelectedName = SELECTEDVALUE ( Dim[Column] )
RETURN
    SWITCH (
        TRUE (),
        SelectedCount = TotalCount || SelectedCount = 0, "<default title>",
        SelectedCount = 1, SelectedName & " <suffix>",
        "Multiple <Things> <suffix>"
    )
```

Never let a multi-select selection produce a long concatenated list in a
title - cap it at 2-3 named items before falling back to "Multiple X
selected," or the title will overflow/wrap unpredictably.

## Conditional formatting

- Set boundary values as **Number**, not Percent, when the underlying measure
  is a raw number formatted as a percent for display - a Percent-typed rule
  boundary silently expects the measure to return e.g. `0.05` for "5%," which
  is easy to get backwards against a measure that already returns `5`.
- Confirm the actual favorable/unfavorable direction with the user (or infer
  it from explicit report requirements) before choosing which sign gets which
  color - do not default to "green = positive number, red = negative number"
  for a metric where an increase is operationally unfavorable (rising
  inventory, rising cost, rising defect rate). Getting this backwards is a
  silent, easy-to-miss defect: the chart renders fine, the colors are just
  telling the viewer the opposite of the truth.
- Any hardcoded hex color used in a conditional-formatting rule anywhere in
  the report should match the theme's `good`/`bad`/`neutral` values exactly -
  a report that gets its palette from the theme in most places but hardcodes
  a different shade of green in one chart's conditional formatting is a
  consistency defect, not a design choice.

## Accessibility

- Alt text on every visual (`visualContainerObjects.general.altText`) -
  written to describe what the visual shows, not restate its title.
- Verify text/background contrast against the theme's actual colors, not
  assumed - a navy header with a slightly-off-white active-state text color
  can fail contrast even when it "looks fine" in isolation.
- No visual clipped or overflowing its container at the report's designed
  canvas size.

## Hard rules

- Don't hand-author bookmark JSON from scratch - capture bookmarks live or
  use the native ClearAllSlicers action instead.
- Don't pick conditional-formatting colors before confirming the favorable
  direction for this specific metric.
- Don't add a dynamic title, tooltip page, or drillthrough wiring that
  references a field that doesn't actually exist on the model - verify
  against the audit first.
