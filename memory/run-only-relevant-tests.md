---
name: run-only-relevant-tests
description: Never run the full aryeo test suite; run only the test paths relevant to the change
metadata:
  node_type: memory
  type: feedback
  originSessionId: c1f8d845-9fac-4209-aa17-5a9bad0d3c87
  modified: 2026-11-04T17:20:47.673Z
---

Do not run the full test suite. Run only the tests relevant to the changes made (the touched domains and their direct dependents).

**Why:** The user said so on 2026-11-04, after a full parallel run (20,765 tests) was set to take about 4 hours.

**How to apply:** Pick the test directories of the changed classes and of code that reads the changed tables or models. Run them per path with `tripod run --rm tooling php artisan test --compact <path>`. Run one at a time; parallel runs on the shared test DB interfere. Related: [[aryeo-test-bootstrap-quirks]].
