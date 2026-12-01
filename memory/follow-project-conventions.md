---
name: follow-project-conventions
description: "Code I write and code I review must follow the \"Project conventions\" section of the repo's AGENTS.md"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 4b34f627-b146-42d0-87e3-37a5bed7a739
  modified: 2026-11-24T15:28:09.679Z
---

Every change I write in this repo follows the "Project conventions" section of `AGENTS.md`. In PR reviews, I flag code that breaks it. Re-read that section in the current checkout before applying it, since it can change.

Rules that came up in media compat reviews:
- Prefer model queries and relationships over `DB::table()` and raw SQL, e.g. `LegacyFile::withTrashed()` over `DB::table('legacy_files')`.
- Direct SQL, query-builder updates and bulk Eloquent mutations bypass lifecycle events. Flag an intentional bypass so a human approves it.
- Typed methods, Form Requests, thin controllers, tenant-scoped policy checks, `$this->route('name')` in Form Requests.
- Factories with `::new()`, existing states and `recycle()`.
- New models need a migration, factory, policy, Nova resource and morph-map entry.
- Follow neighboring code and reuse existing patterns.

**Why:** on 2026-11-24 Rob asked on PR #12509 (comment 4681776956) for `LegacyFile::withTrashed()` instead of `DB::table()` in `InitializeLegacyFileAsset::siblingRank()`. The user then said: "For future implementations: The code should follow the "Project conventions". Also consider it for the reviews."

**How to apply:** check these rules while writing code and in every review. In a review, report a violation as a Minor nit with the convention quoted, unless it bypasses events or tenancy, which is Major. Skip it when the code has a stated reason for the exception. Related: [[query-through-relationships]].
