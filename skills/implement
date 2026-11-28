---
name: implement
description: Implement a single ticket from the requirements and acceptance criteria through tested code and a pull request. Use when asked to implement, build, or solve a specific ticket.
disable-model-invocation: true
---

# Implement Workflow

## Prerequisites
- Confirm a single ticket by the ID or URL provided. If multiple tickets are given, ask which one to implement first.
- Use the configured Jira MCP tool (e.g., Atlassian MCP) or CLI to fetch the ticket. If Jira access is unavailable, ask the user to paste the ticket description and acceptance criteria.

## Workflow

1. **Fetch & Validate Ticket Readiness**
   - Retrieve the target ticket details: summary, description, acceptance criteria (AC), comments, and linked Confluence docs/subtasks.
   - Check for blockers, unresolved questions, or missing AC. If critical requirements are ambiguous or missing, stop and list clarifying questions before writing code.

2. **Create an Isolated Branch**
   - Use git worktree to avoid any conflicts with the current state of the project.
   - Use the directory ~/Documents/worktrees/ to create the worktree folder. Use the Jira Ticket ID for the worktree folder name.
   - Check if the branch already exists. If it does, use it; if it doesn't, create a new branch from the main branch, named `pp/<TICKET-ID>-short-ticket-title` (e.g., `pp/ASAVS-1237-update-company-counts-locks`).

3. **Implement**
   - Implement the code following the "Project conventions" section of `AGENTS.md`.
   - Write tests.

4. **Verify**
   - Run the project's formatter, linter, type checker, and targeted tests.
   - Review the implementation against the requirements to ensure no scope creep or missed edge cases.

5. **Self-Review**
  - Review the implementation using the pr-review skill, and adapt it to focus the review on your local changes.
  - Address the findings using the pr-review-fix-comments skill; avoid nits and minor issues, and adapt it to focus the review on your local changes.

6. **Deliver**
   - Commit changes with a clear message referencing the ticket key (e.g., `feat(PROJ-123): ...`).
   - Summarize changes, test results, and any follow-up notes for the user; open a draft PR.

7. **GitHub Copilot reviews**
  - Ask Copilot to review and wait for the response
  - Address the findings using the pr-review-fix-comments skill
  - Ask Copilot to review again
  - Cap: at most three rounds of "push, check for new Copilot threads, fix" per PR. After the third round, stop.
  - Avoid redundant requests on ready PRs, and avoid an infinite push/review/fix loop.
