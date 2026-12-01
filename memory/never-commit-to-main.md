---
name: never-commit-to-main
description: Never commit or push on the aryeo main branch; check the current branch before every commit and push
metadata:
  node_type: memory
  type: feedback
  originSessionId: 0c34cf29-e689-478a-be19-366d2bb3c80e
  modified: 2026-11-10T23:17:59.892Z
---

Never run `git commit` or `git push` while the aryeo checkout is on `main`, even when the task asks for a commit. Run `git branch --show-current` right before each commit, not just once at task start.

**Why:** On 2026-11-10 the checkout was switched to `main` between turns (by Pascual, for other work with staged files). I committed a PR #12414 fix there without checking and tried to push to `main`. The push was rejected only because local `main` was behind. Pascual then said: "DO NOT COMMIT OR PUSH TO THE main branch".

**How to apply:**
- If the branch is `main`, don't commit there. Use a temporary `git worktree` on the target branch, or ask.
- The checkout can change between turns, so recheck the branch before every commit.
- Commit by explicit paths (`git commit -- <paths>`), so Pascual's own staged files never ride along.
- Never push to `main`. Push only the named feature branch: `git push origin <branch>`.

Related: [[keep-changes-local-no-commits]], [[jira-first-branch-naming]].
