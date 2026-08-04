# Changelog

All notable changes to the `powerbi-ops-toolkit` plugin are documented here.

## 0.1.0 - Initial release

- New skills: `powerbi-project-orchestrator`, `powerbi-project-audit`,
  `powerbi-power-query`, `powerbi-dax-development`, `powerbi-data-modeling`,
  `powerbi-theme-and-layout`, `powerbi-performance`, `powerbi-validation`,
  `powerbi-warehouse-ops-patterns`.
- Reused unmodified from `microsoft/skills-for-fabric@0.3.10`:
  `check-updates`, `semantic-model-authoring`, `powerbi-report-planning`,
  `powerbi-report-design`, `powerbi-report-authoring`,
  `powerbi-report-management`.
- `powerbi-validation`'s defect checklist seeded with three real TMDL/DAX
  defects found while building a production warehouse-inventory dashboard
  with this toolkit: a circular `sortByColumn`/`RANKX` dependency, a
  quoted-column-name-in-brackets DAX syntax error, and an unguarded blank
  `CALENDAR()` endpoint.
