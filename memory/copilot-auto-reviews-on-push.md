---
name: copilot-auto-reviews-on-push
description: "In AryeoHQ/aryeo, Copilot auto-reviews each push only on non-draft PRs; drafts need a manual request; max 3 Copilot fix rounds per PR"
metadata:
  node_type: memory
  type: project
  originSessionId: 4b34f627-b146-42d0-87e3-37a5bed7a739
  modified: 2026-11-27T22:00:17.847Z
---

In AryeoHQ/aryeo, GitHub Copilot reviews automatically on every push while a PR is open and not a draft. It does not review draft PRs on its own: request it manually there. (User correction, 2026-11-27.)

Cap: at most three rounds of "push, check for new Copilot threads, fix" per PR. After the third round, stop and report what is left instead of pushing again.

**Why:** avoid redundant requests on ready PRs, and avoid an infinite push/review/fix loop.

**How to apply:**
- Draft PR: request Copilot manually when a review is wanted.
- Ready PR: don't request it; expect new threads after each push and check them (fix with pr-review-fix-comments).
- Count rounds per PR; stop at three. Batch fixes into fewer pushes.
- When briefing agents, state the draft rule and the three-round cap.

Related: [[post-reviews-inline]].
