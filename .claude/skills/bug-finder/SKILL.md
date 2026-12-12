---
name: bug-finder
description: Independently hunt for real bugs and edge cases — races, null paths, transaction and async pitfalls, state-machine holes, error-handling gaps — each with a concrete trigger. Use when reviewing a diff or module for defects, or when debugging unexpected behaviour.
---

# Bug finder

## When to use
- After implementation, as an independent check (the `bug-hunter` agent preloads this skill).
- When investigating a defect or unexpected behaviour.

## Method
1. **Scope.** Get the diff (`git diff <base>`, plus new untracked files) and the code it calls into. Read the callers and callees, not just the changed lines.
2. **Walk each path**: the happy path, every exception path, and every early return. At each step ask what happens if:
   - a value is null;
   - a collection is empty;
   - the row is missing;
   - the call throws.
3. **Check the categories below** one by one.
4. **Build a concrete trigger** for each suspected bug: specific inputs, request sequence, thread interleaving or state. If you can't build one, drop the finding or mark it `low-confidence`.
5. **Confirm the bug where you can.** Run an existing test, or describe the exact test that would reproduce it. Don't change source files.
6. **Rank** the findings by severity: `critical` (data loss or corruption, stuck state, security) > `high` (wrong behaviour on a reachable path) > `medium` (edge case) > `low`.

## Categories (Spring/JPA/concurrency)
- **Concurrency:**
  - check-then-act without a database guard;
  - two workers on the same task;
  - attempt numbers computed from a count;
  - lost updates without `@Version`.
- **Transactions and proxies:**
  - self-invocation that bypasses `@Transactional` or `@Async`;
  - a transaction held across slow work;
  - a `@Modifying` query with no transaction;
  - state committed after the async handoff.
- **Async:**
  - `TaskRejectedException` when the pool is full;
  - exceptions swallowed in `void @Async` methods;
  - a task stuck in `PROCESSING` after a crash or failure inside the catch block.
- **Null and initialization:**
  - collections that were never initialized;
  - variables used in `catch` before they were assigned;
  - `Optional.get()`.
- **JPA:**
  - lazy loading outside a transaction;
  - bulk updates that skip `@PreUpdate`;
  - a stale persistence context after a bulk update;
  - setters with no effect.
- **State machine:** illegal transitions that are allowed, legal ones that are blocked, terminal states that can be left.
- **Error handling:** exceptions mapped to the wrong status, internal details leaked, a handler missing for a new exception.
- **Input:** missing validation, unbounded strings or lists, enum parsing errors returning `500`.

## Common mistakes
- Style comments presented as bugs. That's code review, not this.
- Findings without a trigger, such as "might be an issue".
- Reviewing only the diff when the bug is in how the diff interacts with existing code.
- Editing code. The finder reports; the orchestrator decides what to fix.

## Expected output
```
### [severity] <short title>
- Location: path/File.java:line
- Trigger: <concrete inputs / sequence / interleaving>
- Actual vs expected: <...>
- Evidence: <test run output, or exact reproducing test to write>
- Suggested fix: <minimal>
- Confidence: high | medium | low
```
End with a one-line count by severity. If there are no findings, say so explicitly and list what you checked.

## Verification criteria
- Every finding has a location, a trigger and a confidence level.
- Every finding above `low` severity is traceable in the code as written.
- No source files were modified.
