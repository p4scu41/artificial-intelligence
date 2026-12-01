---
name: record-decisions-as-adrs
description: Record every aryeo design decision (mine or user-approved) as one ADR file in an untracked per-project decisions/ folder
metadata:
  node_type: memory
  type: feedback
  originSessionId: 32081d60-427a-42cd-a794-4d7fb3d9573a
  modified: 2026-11-13T23:08:50.044Z
---

Record each decision as an ADR (`# NNNN. Title`, `Status:` line, Context, Decision, Consequences), one file per decision. This covers decisions the user approves in planning, not only ones I take alone.

**Why:** On 2026-11-04 (JDM Listing rollout) the user asked to track the decisions I took. On 2026-11-11 (rate limiter package plan, ASAVS-1263) they asked to "keep track of all decisions in ADR format" for future implementations.

**How to apply:** Write ADRs as decisions happen. Keep them in untracked folders so they stay out of releasable branches: `JDM/decisions/` for JDM. The rate limiter package (`aryeo/rate-limiter`) has its own repo at `~/Documents/Projects/rate-limiter`, so its ADRs and `design.md` now live in its `docs/decisions/` and `docs/`; write new ones there, not in `aryeo/RateLimiter/`. Skip an ADR when a decision only confirms what the plan already says: on 2026-11-13 the user discarded ADR 0036 ("keep items 4 and 5 separate, as planned") as "not worth tracking". Status is Accepted (with date) for user-approved, Proposed for my unapproved choices, Open for the pending list; promote when approved or built. When a package repo exists, ADRs move to its `docs/decisions/`, like `aryeo/eloquent-concurrency`. Related: [[keep-changes-local-no-commits]].
