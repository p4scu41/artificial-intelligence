---
name: jira-first-branch-naming
description: Create the Jira ticket before branching; branch name is pp/<TICKET-ID>-short-ticket-title
metadata:
  node_type: memory
  type: feedback
  originSessionId: c03aaf1d-99a0-4f8e-8565-5cf28eed1f01
  modified: 2026-11-03T22:02:06.101Z
---

When a task includes a Jira ticket, create the ticket first, then create the branch named `pp/<TICKET-ID>-short-ticket-title` (e.g. `pp/ASAVS-1237-update-company-counts-locks`).

**Why:** The user wants the ticket ID in the branch name, so the ticket must exist before any branch is created. On ASAVS-1237 I branched first and renamed later, without the `pp/` prefix.

**How to apply:** Order the work as ticket → branch → code. Use the `pp/` prefix and a short kebab-case title. Related: [[keep-changes-local-no-commits]].
