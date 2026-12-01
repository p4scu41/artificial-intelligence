---
name: compatibility-install-sql-reference
description: "JDM/compatibility-install-sql.md holds the `compatibility:sql install` output (view SQL, locks, triggers) for each Compatibility model; read it before compat implementations or reviews"
metadata:
  node_type: memory
  type: reference
  originSessionId: 4b34f627-b146-42d0-87e3-37a5bed7a739
  modified: 2026-11-28T04:11:21.726Z
---

`/Users/pascualalonsop/Documents/aryeo/JDM/compatibility-install-sql.md` (~108 KB, development env, compiled 2026-11-28) holds the `php artisan compatibility:sql install <Model>` output for every Compatibility model. User-provided 2026-11-27 "for future implementations".

Sections (grep `^## Model:` for current line numbers; the file is too large to read whole):
- Listing, FloorPlan, Image, ImageGroup, InteractiveContent, LegacyFile, Video

Each section shows what `Compatibility::install()` runs: the `LOCK TABLE` set, the schema fingerprint check, the `*_retained` rename, the served view SQL (CASE/JOIN expressions for moved columns), and triggers.

**How to apply:** before implementing or reviewing a query against a served compat model, read that model's section to see the real view columns, joins and index-usability instead of inferring them from the package source. Re-run the command if the file looks stale relative to the package version.

Related: [[eloquent-compatibility-adoption]], [[media-compat-tracking-artifact]], [[media-compat-jira-epic]].
