---
name: worktree-docker-isolation-and-cleanup
description: "Worktree Docker containers must bind free ports; closing a subagent deletes the containers, databases and other resources made for its worktree"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 4b34f627-b146-42d0-87e3-37a5bed7a739
  modified: 2026-11-30T05:28:29.726Z
---

When working in a worktree and starting Docker containers, bind free host ports (check first, e.g. `lsof -iTCP:<port> -sTCP:LISTEN`) so parallel instances don't conflict. Never reuse the main checkout's ports.

When closing a subagent, delete every resource created specifically for its worktree:
- containers (and their volumes/networks if made for it)
- test databases (e.g. `aryeo_testing_<ticket>`)
- copied `.env`/other files, and the worktree itself once its PR no longer needs it

After finishing a worktree's setup (.env copied, DB/containers ready), run `tripod artisan compatibility:cache` before the first `artisan` command or `git commit` in that worktree. Skip it when only reading files. If tripod fails from the worktree, run `php artisan compatibility:cache` through the docker local-tooling fallback. (User instruction, 2026-11-30.)

(User instruction, 2026-11-29.)

**Why:** parallel worktree instances collided on ports, and leftover per-worktree resources piled up.

**How to apply:**
- Put the free-port rule and a list-what-you-create rule in every subagent brief; have the agent record created resources in its report.
- Before `close_process`, read that list and remove each item; report what was removed.
- Ask before deleting a worktree whose PR is still open with uncommitted or unpushed work.

Related: [[watch-spawned-agents]], [[aryeo-test-bootstrap-quirks]].
