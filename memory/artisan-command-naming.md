---
name: artisan-command-naming
description: "New artisan commands are named aryeo:<domain>:<verb-noun>, e.g. aryeo:media:backfill-unknown-legacy-files"
metadata:
  node_type: memory
  type: feedback
  originSessionId: ee560b6e-a3b3-4318-88cc-a0630294eac8
  modified: 2026-11-05T22:59:23.186Z
---

Name new artisan commands `aryeo:<domain>:<action>` (e.g. `aryeo:media:backfill-unknown-legacy-files`), not the older unprefixed style some neighbours use (`media:fix-images-missing-extensions`). Backfill commands use the `backfill-` verb.

**Why:** The user corrected my proposed `media:move-unknown-legacy-files` for ASAVS-1243.

**How to apply:** When proposing a command signature, use the `aryeo:` prefix and the domain segment even if the nearest precedent doesn't.
