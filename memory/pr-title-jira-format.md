---
name: pr-title-jira-format
description: "PR titles must be fix(JIRA-TICKET-ID): <Jira ticket title>, not a free-form conventional-commit summary"
metadata:
  node_type: memory
  type: feedback
  originSessionId: ee560b6e-a3b3-4318-88cc-a0630294eac8
  modified: 2026-11-05T22:08:05.523Z
---

PR titles follow the template `fix(JIRA-TICKET-ID): JIRA-TICKET-TITLE`, using the ticket's exact summary as the title text, e.g. `fix(ASAVS-1242): Normalize MIME types where Esoft and v1 uploads write photos, floor plans and files`.

**Why:** The user corrected PR #12371, which I had titled `fix(media): normalize MIME types where Esoft and v1 uploads write media` (scope was a domain, text was my own summary).

**How to apply:** When opening a PR, fetch the Jira ticket summary and use it verbatim after `fix(<ticket-id>): `. Related: [[jira-first-branch-naming]].
