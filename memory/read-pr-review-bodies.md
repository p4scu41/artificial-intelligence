---
name: read-pr-review-bodies
description: "When fetching PR feedback, read review bodies (pulls/N/reviews) and issue comments, not only reviewThreads"
metadata:
  node_type: memory
  type: feedback
  originSessionId: c59bb2ba-8c6a-46c2-9c55-75a845d109c7
  modified: 2026-11-30T17:46:03.942Z
---

When handling PR review comments, fetch all three sources: `reviewThreads` (line comments), `pulls/<n>/reviews` bodies (CHANGES_REQUESTED summaries often hold the blockers), and `issues/<n>/comments`.

**Why:** On PR #12556 (2026-11-30) I read only threads and missed a CHANGES_REQUESTED review body from a teammate with a confirmed blocker; the user had to ask about it.

**How to apply:** In every pr-review-fix-comments run, list review bodies with non-empty `body` since the last push, and treat each point as a comment to handle or answer. Related: [[post-reviews-inline]], [[copilot-auto-reviews-on-push]].
