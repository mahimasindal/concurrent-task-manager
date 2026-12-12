---
name: review-code
description: Independent code review of a diff for correctness, fit with repository conventions, simplicity, API/schema compatibility, error handling, observability, performance and test adequacy. Use when reviewing changes before they are considered done. Named review-code to avoid clashing with the built-in /code-review.
---

# Code review

## When to use
- After implementation and before a feature is reported done (the `code-reviewer` agent preloads this skill).
- When the user asks for a review of local changes.

## Method
1. **Understand the intent.** Read `PLAN.md` (or the stated goal) before the diff. A review is about whether the change fits its purpose.
2. **Read the full diff**: `git diff <base>`, plus new untracked files from `git status --porcelain`. Open the surrounding code for context.
3. **Review in priority order:**
   1. **Correctness**: logic, edge cases, concurrency, transaction and async boundaries.
   2. **Contract safety**: API backward compatibility, schema and migration safety, behaviour changes to existing endpoints.
   3. **Error handling and observability**:
      - exceptions mapped through `GlobalExceptionHandler`;
      - nothing swallowed;
      - log lines include the task or execution id;
      - no `System.out` or `printStackTrace` in new code.
   4. **Tests**: they exist at the right layer, assert behaviour, aren't flaky, and the bug-fix tests would fail without the fix.
   5. **Conventions**: constructor injection, DTOs at the boundary, `toResponse` mapping, naming and package placement that match the neighbouring code.
   6. **Simplicity**: no speculative abstractions, no dead code, no duplicated logic that should reuse an existing helper.
   7. **Performance**: query counts, transaction length, pool impact.
   8. **Security and configuration**: no secrets, no new config without a default, input is validated.
4. **Check the plan against the change.** Is everything in `PLAN.md` implemented? Was anything changed that wasn't planned?
5. **Write the findings** with a verdict for each.

## Verdicts
- **must-fix**: incorrect, unsafe, breaks a contract, or untested critical behaviour.
- **should-fix**: a convention violation, missing logging or tests for a secondary path, unnecessary complexity.
- **nit**: optional polish. Keep these few.

## Common mistakes
- Bikeshedding on style while missing a logic bug.
- Vague comments ("consider refactoring"). Every finding needs a location and a concrete change.
- Reviewing without reading the plan, then flagging intended behaviour.
- Rewriting code in the review. Suggest, don't implement.

## Expected output
```
## Summary
<1–3 sentences: does the change achieve the plan? overall risk>

## Findings
### [must-fix|should-fix|nit] <title>
- Location: path/File.java:line
- Issue: <what and why>
- Suggestion: <concrete change>

## Plan conformance
<missing / unplanned changes, or "matches plan">

Counts: must-fix N, should-fix N, nit N
```

## Verification criteria
- Every finding has a location, a reason and a concrete suggestion.
- Every changed file was read.
- Must-fix items cover correctness and contract issues, not style.
