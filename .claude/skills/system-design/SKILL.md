---
name: system-design
description: Technical design for changes that span layers or touch async execution, concurrency, transactions, reliability, retries or idempotency. Use when designing a feature, or evaluating an architectural change, in this Spring Boot task manager.
---

# System design

## When to use
- A change crosses controller → service → repository, or adds a new component.
- Anything touching `@Async`, the `taskExecutor` pool, `@Transactional` boundaries, task state transitions, retries, idempotency, locking or shutdown.
- Not for single-file fixes with an obvious shape.

## Method
1. **State the requirement precisely.** Cover inputs, outputs, the state transitions involved, and the guarantees needed (at-most-once? at-least-once? ordering?).
2. **Map the current flow.** Trace the request path, and mark every thread hop (`@Async`) and every transaction boundary. In this repo:
   - The submit path is a conditional `UPDATE`. It runs in its own transaction and commits first.
   - Then `@Async processTask` runs on `task-worker-*`.
   - Then there are separate transactions for start, complete and fail.
3. **Identify shared state and races.** Ask: who reads and writes the row, and on which thread? What happens if two requests interleave, or the worker crashes between two transactions?
4. **Choose the mechanism.**
   - Atomic conditional updates for state transitions.
   - `@Version` optimistic locking for read-modify-write.
   - Unique constraints for idempotency keys.
   - Pessimistic locks only with a stated reason.
5. **Define failure behaviour.** For each step, say what happens on an exception, a timeout, a rejected execution (queue full) or an app restart. Name the state the task ends in. Any state that can get stuck needs a recovery path.
6. **Consider operability.** What gets logged (task id, execution id, thread), what metrics would expose problems, and which settings should be configurable.
7. **Choose the simplest design that meets the guarantees.** Record the alternatives you rejected in `DECISIONS.md`.

## Best practices
- Keep transactions short. Never hold a transaction across slow work such as `Thread.sleep` or I/O.
- `@Async` and `@Transactional` only work through the Spring proxy. A call from inside the same class bypasses them, so put them on separate beans.
- An async method sees only data that was committed before it started. Commit state before you hand off work.
- Make state transitions explicit, and guard them in the database (`WHERE status IN (...)`), not just in Java.
- Plan for `TaskRejectedException` when the pool and queue are saturated.
- Pass ids between threads, not managed entities.

## Common mistakes
- Checking a status, then updating it, in two separate steps (a time-of-check/time-of-use race).
- Assuming `@Transactional` on a private or self-invoked method does anything.
- Lazy-loading an association outside its transaction (`LazyInitializationException`).
- Ignoring the window where a task is `PROCESSING` but the worker died, which leaves it stuck forever.
- Over-engineering: queues, events or brokers for in-process problems.

## Expected output
A design section for `PLAN.md` covering:
- the flow, with thread and transaction boundaries;
- the state machine changes;
- the concurrency mechanism and why it was chosen;
- failure handling per step;
- observability;
- risks.

Plus `DECISIONS.md` entries.

## Verification criteria
- Every new state transition has a database-level guard or a stated reason why it doesn't need one.
- Every failure path ends in a defined, recoverable state.
- No transaction spans slow work. No self-invocation of proxied methods.
- The design can be tested. The plan names how the concurrency guarantees will be tested.
