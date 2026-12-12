---
name: test-engineering
description: Design and write unit, slice and integration tests for Spring Boot — including async and concurrency tests — and report real results. Use when adding tests, deciding test scope, or verifying a change.
---

# Test engineering

## When to use
- Every feature or bug fix, and every verification step.

## Repo context
- Spring Boot 4, JUnit 5, Java 21. The test starters (`data-jpa-test`, `webmvc-test`, `validation-test`) are in the pom.
- Tests live under `src/test/java/com/learning/concurrenttaskmanager/`, in the same package structure as the main code.
- Run them with:
  - `./mvnw test`
  - `./mvnw test -Dtest=ClassName`
  - `./mvnw test -Dtest=ClassName#method`

## Method
1. **Derive cases from behaviour, not from implementation.** Cover the happy path, validation, not-found, illegal state transitions, the failure path, and boundaries.
2. **Pick the narrowest layer that proves the behaviour:**
   - plain unit tests with Mockito for service logic;
   - `@WebMvcTest` for controllers: status codes, the JSON shape, the error body;
   - `@DataJpaTest` for repositories, queries and constraints;
   - `@SpringBootTest` only for flows that cross the `@Async` or transaction boundaries.
3. **Test async behaviour deterministically.**
   - Wait for a condition with a timeout: poll the repository until the task reaches its final state, with a deadline.
   - Shorten slow work, for example by making the simulated delay configurable, rather than sleeping for the full duration in the test.
   - Never use a bare `Thread.sleep(n)` and then assert.
4. **Test concurrency explicitly.** Start N threads with a `CountDownLatch` or `CyclicBarrier`, release them together, and assert the invariant: exactly one submit wins and the others get `409`, or no duplicate attempt numbers.
5. **Isolate the tests.** Each test sets up its own data. Use `@Transactional` rollback for slice tests. For `@SpringBootTest` with async work, clean up explicitly, because the rollback doesn't cover worker threads.
6. **Run the tests and report the real output.** Include the `Tests run: X, Failures: Y, Errors: Z, Skipped: W` line and BUILD SUCCESS/FAILURE.

## Best practices
- One behaviour per test. Name tests `method_condition_expectedResult` or as a readable sentence.
- Assert on outcomes the caller can observe, not on private calls.
- Before you write the fix for a bug, write a test that reproduces it and confirm that the test fails.

## Common mistakes
- **Fabricating results, or saying "should pass".** If tests weren't run, say so.
- Flaky timing-based async assertions.
- Using `@SpringBootTest` everywhere, which is slow and hides which layer broke.
- Mocking the thing under test, or mocking JPA in repository tests.
- Weakening an existing test so a change passes. Fix the code, or flag the contract change instead.

## Expected output
A list of the tests added, each with the behaviour it covers; the command run; the real result summary; and any gaps that weren't covered, with the reason.

## Verification criteria
- New tests fail without the change (or the bug) and pass with it. For bug fixes this is mandatory: show the failing run.
- The full `./mvnw test` passes, and the output is recorded.
- Ten consecutive local runs of any concurrency test show no flakiness, if you changed concurrency code.
