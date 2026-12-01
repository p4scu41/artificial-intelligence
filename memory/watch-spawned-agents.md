---
name: watch-spawned-agents
description: "After spawning a Solo (or any background) agent, arm a completion watch in the same turn so I hear when it finishes"
metadata:
  node_type: memory
  type: feedback
  originSessionId: c1f8d845-9fac-4209-aa17-5a9bad0d3c87
  modified: 2026-11-17T20:06:01.786Z
---

When I spawn a Solo agent or other background worker, arm a completion notification in the same turn. Don't leave it for the user to tell me when it's done.

**Why:** on 2026-11-17 I spawned the PR #12458 review and said "I won't hear when it finishes". The user corrected that: "For future implementation, you should hear when the sub-process finishes".

**How to apply:**
- Tell the agent to write a report file to the scratchpad.
- Start a `run_in_background` Bash `until` loop that waits for the file to be non-empty and unchanged for 60s.
- Give the loop a timeout branch, so a hung or crashed agent still sends a notification.
- When the notification arrives, read the report and act on it.
- If my session is itself a Solo process, `timer_fire_when_idle_any` also works.
