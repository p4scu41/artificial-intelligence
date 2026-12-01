---
name: eloquent-compatibility-adoption
description: aryeo/eloquent-compatibility is published (0.2.1 pinned on main); Listing compat shipped; where the package spec and guide live
metadata:
  type: project
---

As of 2026-11-23, `aryeo/eloquent-compatibility` is redesigned and published. Main pins `0.2.1` (#12512). Listing → Job/Place/JobSite compatibility and backfill shipped on main (#12457, #12458, #12506, #12513). The old local stack `pp/jdm-listing-compat-1..5` is obsolete.

- Package spec: `JDM/compatibility-specification.md` (Status: Accepted). Adoption guide: `JDM/compatibility-guide.md`. Package repo: `~/Documents/Projects/eloquent-compatibility`.
- Positions (`position()`) are not shipped: blocked on AryeoHQ/eloquent-ordering#14, so ordered media maps (FloorPlan `index`, photos) cannot install yet.
- Runbook commands: `JDM/Compatibility commands.md`.

**How to apply:** check the pinned version and the spec's Status/Deviations before relying on a package API. See [[record-decisions-as-adrs]], [[run-only-relevant-tests]].
