---
name: performance-optimization
description: Measure and improve throughput, latency and resource usage — thread pool sizing, queueing and rejection, transaction length, query counts, lock contention. Use when a change affects the worker pool or hot paths, or when there is a performance concern or goal.
---

# Performance optimization

## When to use
- Changes to `TaskExecutorConfig`, the async processing path, or high-volume endpoints or queries.
- A stated latency, throughput or resource concern.
- Not for speculative micro-optimizations.

## Method
1. **Define the goal and the workload.** Examples: "accept 50 submits/s", "p95 submit latency < 50 ms", "process N tasks within T". Without a goal, measure and report the numbers; don't optimize.
2. **Measure the baseline.** Use a test or a small harness. Record throughput, latency and the SQL statement count. Repeat runs, because one sample is noise.
3. **Find the bottleneck.** Check pool saturation (active threads, queue size), time spent holding transactions or database connections, lock waits, and N+1 queries.
4. **Change one variable at a time, then measure again.**
5. **Record** the before and after numbers in `PROGRESS.md`, and the trade-offs in `DECISIONS.md`.

## Thread pool guidance for this repo
- The current pool has 3 core threads, 5 max, and a queue of 100. Extra threads beyond the core count are created **only when the queue is full**, so max-pool only matters under heavy backlog.
- Work that mostly waits (I/O or `sleep`) can use more threads than there are CPU cores. CPU-heavy work should stay near the core count.
- When the pool and queue are full, `TaskRejectedException` is thrown on the caller's thread, which is the HTTP request. That leaves the task stuck in `PROCESSING` unless it is handled.
- Shutting down without `setWaitForTasksToCompleteOnShutdown` and `setAwaitTerminationSeconds` drops tasks that are still running.
- The database connection pool (Hikari, default size 10) must be at least the worker count plus the request threads that use the database.
- Make sizes configurable via `application.properties` before tuning them.

## Best practices
- Never hold a transaction or a database connection while doing slow work.
- Prefer limiting how much work is accepted over growing queues without bound.
- Expose metrics if you add Actuator: active count, queue size, completed and failed counts. Adding Actuator is a new dependency, so it needs approval.

## Common mistakes
- Increasing pool sizes without checking the database connection pool.
- Optimizing without a baseline, or reporting estimated gains as if they were measured.
- Measuring with `show-sql` logging on and comparing against a run with it off.
- Timing-based tests that are flaky on CI.

## Expected output
The goal, the workload, the baseline numbers, the change, the new numbers, the trade-offs, and any configuration that changed.

## Verification criteria
- The numbers come from real runs and are reproducible with the documented command.
- Functional tests still pass. Rejection and shutdown behaviour is tested if they changed.
