---
name: service-development
description: Use when building or reviewing HTTP APIs, background workers or event consumers, especially configuration, health checks, retries, idempotency, graceful shutdown, observability, migrations and production readiness.
---

# Service Development

Trace one operation from acceptance to its durable outcome. At each step,
ask what the caller sees if the process stops or a dependency times out.
Use the answers to choose safeguards and tests proportional to the risk.

Use `system-architecture` for deployment boundaries, `domain-driven-design`
for business invariants and `software-architecture` for code dependencies.

## Define the contract

| Decision | HTTP API | Worker or event consumer |
| --- | --- | --- |
| Input | Validate method, content type, size and schema | Validate source, event type, version and payload |
| Access | Authenticate the caller; check authorization for the resource and action | Restrict publishers and consumer permissions; verify tenant scope |
| Success | Distinguish completion from acceptance; give accepted jobs a status lookup | Acknowledge only after the promised outcome or durable handoff |
| Failure | Return stable error codes and safe details; document retry behavior | Separate transient failures from invalid messages; quarantine with a replay procedure |
| Evolution | Check existing clients against the new response and error formats | Test old messages with new consumers, including delayed replays |

State ordering requirements, maximum work per request and how long clients
can retry. Check access on status and replay endpoints as well as submission.

## Bound failure and load

- Give an operation a deadline. Budget dependency calls, queue waits and
  retries within it. Decide what continues if the caller disconnects.
- Retry transient failures only when repeating the operation is safe. Assign
  one layer responsibility for retries, cap attempts and elapsed time, use
  backoff with jitter and honor server retry hints within the budget.
- Bound concurrency, queue depth and resource pools. Apply backpressure
  before memory or connections run out: reject excess traffic with a
  documented response or pause consumption. Monitor oldest pending work.
- Set lease or visibility timeouts for long jobs. If a lease expires, another
  worker may start the same job while the first is still running.

## Worked example: committed write, lost confirmation

A client submits a job. The database commits, then the connection drops
before the client sees the job ID. The client retries.

1. Scope an idempotency key to the authenticated account and operation.
   Store the request fingerprint and job ID under a unique constraint in
   the same transaction as the job. Let the database arbitrate concurrent
   submissions.
2. For the same key and input, return the existing job ID after checking
   access. Reject reuse with different input. Keep the record for the
   promised retry window.
3. If publishing to a separate broker, persist the event alongside the job
   in an outbox and retry publication. A database-backed queue may already
   provide the required atomic handoff.
4. A worker can also crash after committing its result and before acknowledging
   delivery. Record completion atomically with the local effect and recognize
   redelivery. For external effects, use downstream idempotency or reconcile
   uncertain outcomes before repeating them.

Test concurrent duplicates, a lost response and redelivery after a crash.
Assert one durable job and the intended number of external effects. Counting
handler invocations alone cannot establish either guarantee.

## Start, operate and stop

- Validate required settings before accepting work. Keep secrets out of
  artifacts, diagnostics and example configs. Use least-privilege credentials.
- **Readiness** indicates whether this instance can accept work. **Liveness**
  indicates whether restarting it would help. A shared database outage can
  make every instance unready; restarting every instance can amplify the outage.
- Choose a user-visible target such as completion latency or success rate.
  Record traffic, errors, latency and saturation metrics. For workers include
  queue age, retry counts and quarantined messages. Put high-cardinality IDs in
  structured logs or traces, keeping sensitive payloads out of both.
- On shutdown, become unready, stop accepting requests or claiming work,
  drain within a deadline and release resources. Leave unfinished jobs
  recoverable. Test abrupt termination separately from graceful shutdown.

## Release and recovery

Use the [Twelve-Factor checklist](references/twelve-factor.md) when choosing
configuration, packaging, storage and operational conventions. Record which
guarantees the hosting environment already provides.

Before changing durable state, test migration from the previous release,
compatibility during rollout, and rollback or forward repair. Test a restore
into a clean environment and verify actual records. Document acceptable data
loss and recovery time.

For a review, report the most consequential failure first: trigger, observable
impact, evidence, smallest useful change and a test that would catch it.
Distinguish verified behavior from assumptions about the deployment.
