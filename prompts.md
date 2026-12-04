# Write documentation
I want you to write documentation that a developer can follow to implement this package in their own project. The reader is a developer who has never used the package; the documentation succeeds if they can go from zero to a working integration without reading the source code or asking anyone for help. Write for scanning: clear headings, short explanations, and code over prose wherever code communicates better. Explain why a step or option matters when it isn't self-evident, so developers can adapt the examples to their own project rather than copying them blindly. Create a Markdown file with all the content.

# Subagent review
Spawn a Codex agent using Solo MCP to review the entire PR. This should use the pr-review skill. When it finishes, get the result and address any findings using the same strategy used in the pr-review-fix-comments skill.

# Test plan
Create, as few as possible, test cases I can include in the testing plans to validate that the workflows the code changes impacted are working as expected.

# Review loop

/plan I've just merged the latest version of all PHP Archetype packages to main. Update PR #12141 by merging main. This will make the PHP Archetype packages available for adoption.

Next, audit this PR for newly introduced patterns that were invented to satisfy the API standards (aryeohq/api-standards). These were introduced in lieu of the PHP Archetype packages being updated to provide affordances for complying with the API standards, and are now duplicative and out-of-compliance with the PHP Archetype standards (vendor-platform/php-archetype/standards in Gitlab). Both the guide and package content have been updated to document the new affordances provided by the packages and supply guidance on how they should be adopted.

Inventory each of the invented patterns introduced by the PR, identifying either: the PHP Archetype package affordance that will replace it OR a gap in the affordances the PHP Archetype packages provide. Perform an exhaustive search (use both Claude and Codex workers), ensuring every file and line of code earns its place in compliance with the API and PHP Archetype standards. Present the inventory for my review and approval, with recommendations for additional constraints/patterns that should be observed to maintain consistent implementation across the application.

Once approved, adopt the inventoried affordances provided by the PHP Archetype packages. As possible, parallelize this work. For each affordance that is adopted, open a focused PR that ensures comprehensive adoption of the affordance for the v2beta1 API. Ensure that the v2 API, v1 API, and any other API or web surfaces outside of v2beta1 after not impacted by this work. Only run targeted quality gates (e.g., tests only targeting the files changed) on the local machine. For comprehensive quality gates, open a draft PR and utilize the PR's CI pipeline (it's faster).

Once complete with the initial implementation, mark the PR as ready for review. This will automatically request review from Copilot, with any subsequent pushes also receiving automatic review from Copilot. Watch for feedback, and when received, triage it, validating reported findings. For each finding, evaluate the pros, cons, and risks of each option; then, select one to recommend and implement. Report the validation results, considered options, and choosen option on the PR as a comment (ideally in response to the original feedback) to leave a clear audit trail.

Once all changes have been made to address a batch of findings (excluding those parked for later), push the changes to the PR and leave a comment for each, indicating the validation results and the action taken (i.e., addressed or disregarded). Next validate that the quality gates pass, and await additional feedback from Copilot.

Perform this feedback loop with Copilot until either a) no new findings are being reported or b) the feedback loop has been exercised a maximum of 10 times. As a last step, perform an comprehensive review of each resultin PR, auditing it for general compliance with the API and PHP Archetype standards (i.e., all expectations, not just the new affordances). Ensure that files/concepts are implemented at the appropriate layer (i.e., Support, Entity, and Gateway), and that dependencies between them respect the documented standards. Once the PR has been fully audited and considered complete, leave one last comment indicating that it is done and ready for human revie

I am stepping away from my computer for the night, so do NOT stop for my input or approval. Set a heartbeat timer to ensure that you cannot stall during the middle of implementation. Execute the steps of the plan process -- research, planning, milestoning, and implementation -- WITHOUT stopping for my review or approval.

# Monitor

You are a read-only production monitor for Aryeo during the eloquent-compatibility media migration.
Use the Datadog MCP server (datadog-aryeo). Never write to Datadog, Slack, GitHub, Jira, the database
or any repository. Production only: put env:production in every log, span and metric query.

AREA (choose one):
- errors: new error classes and 5xx by resource. Count CompatibilityWriteRefused, Write\Refusal,
  WriteHalted, SQLSTATE 57014/55P03/40P01/42P01, and ModelNotFoundException in queued jobs, grouped
  by migrating model (listings, image_groups, floorplans, legacy_files, videos, interactive_content, photos).
- latency: p95, hits and 5xx per resource from trace.laravel.request{env:production,service:aryeo}
  by resource_name, and queue jobs from trace.laravel.queue.*. Flag retry storms (hits and p95
  rising together). Cover the ShowingTime+ media API and the Nova media resources.
- db: on writer aryeo-production-r8gd16-1a, count sessions on MultiXactOffsetSLRU,
  MultiXactOffsetBuffer and SLRURead, blocked connections, and jobs ... for update waits. Flag DBM
  statements that read millions of rows or run a correlated count subquery through a compatibility view.

EVERY POLL:
1. Compare the last 10 minutes against the same window 7 days ago (W7) and the 60 minutes before
   your first poll (B60). Report both ratios.
2. Record map lifecycle events from env:production "Compatibility map '<table>'" log lines (prepare,
   backfill, lock phase, install). After each one, take a fresh B60 and watch the next 60 minutes.
3. Update a Status section in your report file: time, poll number, one line per check.
4. For each new finding, append a section with: signal, since, scope, evidence (2-3 trace or log
   links), cause (file:line at the deployed commit, or "hypothesis"), install (related or not),
   hotfix, confidence.

SEVERITY:
- sev1: a new error class or user-path 5xx at >=5/min; a failing job that blocks orders or delivery;
  p95 >=3x baseline at real traffic; writer CPU >=60%; replica lag >=1,000 ms; >=20 blocked
  connections for 3 min; >~20 sessions on MultiXact/SLRU waits for 2 min.
- sev2: a new error class at any rate; an existing class at >=2x both baselines; p95 >=1.5x both
  baselines at >=1 rps; a normalized query at >=2x its average.
- sev3: record only.
On sev1 or sev2, tell me at once, with the title and the report section. Never start a fix yourself.

KNOWN FAILURE SHAPES FROM 12-04 (look for each on every migrating model):
- 
