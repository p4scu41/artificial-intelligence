---
name: no-diff-printing
description: Do not print code diffs during implementation; use stat or targeted reads instead
metadata:
  node_type: memory
  type: feedback
  originSessionId: c1f8d845-9fac-4209-aa17-5a9bad0d3c87
  modified: 2026-11-04T17:49:10.490Z
---

Do not print diffs of code changes, either with `git diff` in tool output or in replies.

**Why:** The user said on 2026-11-04 that it is not required during implementation.

**How to apply:** Use `git diff --stat` or `git status --short` to check scope. For a self-review, read only the changed lines you need, or grep them. Describe changes in a sentence instead of showing a diff. Related: [[run-only-relevant-tests]].
