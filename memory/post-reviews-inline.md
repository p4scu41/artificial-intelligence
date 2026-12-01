---
name: post-reviews-inline
description: "When posting PR review findings to GitHub, post them as inline comments on the code lines, never as one summary comment"
metadata:
  node_type: memory
  type: feedback
  originSessionId: c1f8d845-9fac-4209-aa17-5a9bad0d3c87
  modified: 2026-11-17T20:58:27.917Z
---

When asked to post review findings on a PR, post each finding as an inline comment on its code line. Do this in one review, through `POST /pulls/{n}/reviews` with `comments[]`.

**Why:** on 2026-11-17 I posted the PR #12458 findings as one summary comment. The user corrected that: "post the review findings as inline comments on the code lines".

**How to apply:**
- Build the RIGHT-side commentable lines from each file's `patch`, and check every anchor against them.
- Pin `commit_id` to the PR head.
- The review body holds only findings on code outside the diff and missing tests. No verdict, branch-state notes, questions or recap (user correction, 2026-11-17).
- Strip the `[V]`/`[I]`/`[G]` tags from the posted text.
- Use the COMMENT event unless the user asks for Request changes.
- Related: [[watch-spawned-agents]].
