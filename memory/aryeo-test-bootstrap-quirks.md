---
name: aryeo-test-bootstrap-quirks
description: "Non-obvious aryeo test-environment behaviours (frozen clock, swapped console Kernel, vendor/ mount) that cause confusing failures"
metadata:
  node_type: memory
  type: project
  originSessionId: ed0598e6-adfc-4091-baeb-6871f572ebe1
  modified: 2026-10-18T23:28:27.783Z
---

Three aryeo test-environment traps, found 2026-10-18 while adding tests under `support/Fifo`:

- `tests/TestCase::setUp` freezes the clock with `Carbon::setTestNow(...)`. Anything that measures elapsed time with `now()` (for example `Lock::block()`) spins until a Redis TTL expires. Call `Carbon::setTestNow()` in the test to unfreeze.
- `tests/CreatesApplication` rebinds the console Kernel contract to the framework's base Kernel, so `App\Core\Console\Kernel::schedule()` never runs under test and `app(Schedule::class)` is empty. To assert a Kernel schedule, build the app Kernel directly and call `resolveConsoleSchedule()`.
- The `tooling` compose service bind-mounts the repo, so a partial host `vendor/` (no `autoload.php`) breaks both `docker compose run ... tooling` and `tripod run`. Fix with `tripod run --rm tooling composer install` from the lockfile.

**How to apply:** Check these first when a Redis lock test hangs, a schedule assertion finds no events, or artisan fails on the autoloader.
