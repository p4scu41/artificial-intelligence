---
name: datadog-not-sentry
description: "Observability recommendations must use Datadog (Error Tracking, APM, logs, RUM), never Sentry"
metadata:
  node_type: memory
  type: feedback
  originSessionId: d7eee26a-c619-4c76-acda-7692be79f59d
  modified: 2026-11-10T06:20:53.117Z
---

For observability, error tracking, and alerting work in Aryeo, recommend and use Datadog only. Do not propose Sentry changes or new Sentry signals, even though `sentry/sentry-laravel` and `config/sentry.php` exist in the repo.

**Why:** The user rejected a checkout/payment observability plan (2026-11-10) that proposed Sentry fixes. They said: "Do not use Sentry, use Datadog instead."

**How to apply:** Route exception visibility through Datadog Error Tracking: span errors set by `DatadogTrace::recordException` and error-level logs carrying the `error.*` attributes. Scrub PII with Datadog Sensitive Data Scanner or log pipelines. Mention Sentry only when you describe the current state.
