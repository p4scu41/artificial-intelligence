---
name: keep-changes-local-no-commits
description: Default to no commits/pushes/PRs in the aryeo repo; local commits are fine only when Pascual explicitly asks for them in the current task
metadata:
  node_type: memory
  type: feedback
  originSessionId: ed0598e6-adfc-4091-baeb-6871f572ebe1
  modified: 2026-10-18T23:28:26.754Z
---

In the aryeo repo, keep work in the local working tree by default. Do not run `git commit`, `git push`, `gh pr create`, or any branch/remote operation unless the current request explicitly asks for it.

**Why:** Pascual reviews changes himself before anything reaches the repository and handles the commit/PR step manually (stated 2026-07-27 on `pp/aws-rekognition-experiment`). On 2026-10-18 he explicitly asked for one local commit per code-review finding on `pp/ASAVS-ID-fifo-redis-queue-v2`, so an explicit ask in the task overrides the default. Pushing and PR creation were still not requested.

**How to apply:** Finish the work and leave it uncommitted unless the message asks for commits. When it does, commit locally only, one commit per logical change with a short issue-and-fix message, and never push or open a PR without a separate explicit request. Pre-commit hooks run Pint and php-cs-fixer on staged files, so don't run them by hand. See [[aryeo-test-bootstrap-quirks]] for test-environment traps hit while doing this.
