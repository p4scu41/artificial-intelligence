---
name: stacked-prs-share-context
description: "For stacked PRs (e.g. #12557 on #12556), each PR's agent must read the other's review threads and changes and keep both consistent"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 4b34f627-b146-42d0-87e3-37a5bed7a739
  modified: 2026-11-30T17:05:21.507Z
---

When PRs are stacked (base PR and the PR built on it, e.g. #12556 ← #12557), each PR must be aware of the other's review comments and changes. (User instruction, 2026-11-30.)

**Why:** reviewers comment on shared files and on guards that live in the other PR; answering one PR blind contradicts or duplicates the other.

**How to apply:**
- In every subagent brief for a stacked PR, name the other PR, its branch, worktree and agent, and tell it to read the other PR's unresolved threads and latest commits before changing or replying.
- Pass the other PR's current state (recent fixes, open findings, replies that point across PRs).
- Each agent edits only its own PR and reports when the other needs a rebase or a matching change.
- After a base-PR push, rebase the stacked PR before working its comments.

Related: [[copilot-auto-reviews-on-push]], [[watch-spawned-agents]].
