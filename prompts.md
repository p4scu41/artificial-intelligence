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
