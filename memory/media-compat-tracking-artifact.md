---
name: media-compat-tracking-artifact
description: "Live claude.ai artifact tracking the Media compatibility PR stack, rollout steps and open issues; read it before reviewing a media compat PR"
metadata:
  node_type: memory
  type: reference
  originSessionId: 4b34f627-b146-42d0-87e3-37a5bed7a739
  modified: 2026-11-24T15:01:00.263Z
---

Media compatibility tracking artifact: https://claude.ai/artifact/AwQjcztB3dF8N2K83e5H3y?sk=6g2P5zuEs8EZR0Fs8dE7-w (shared, someone else owns it; read with Artifact `action: read`). The user said it is updated after every PR merges and releases.

It holds the PR order (#12469 image groups, #12505 shared, #12509 legacy files, then #12522 / #12523 / #12525 / #12534 as siblings on #12509), the 14 rollout steps, the Listing-first install rule, the `media:classify-legacy-types` cutoff (the #12505 release finish time), and open issues (positions, photo locks, pivot writes, decisions D1-D12, no prod installs before HD PhotoHub GA on 2026-12-08).

**How to apply:** read it before reviewing a media compat PR, and check its stated rollout order against the review's assumptions. Status labels can lag GitHub, so confirm merges with `gh`. Related: [[eloquent-compatibility-adoption]].
