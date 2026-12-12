# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A Spring Boot 4 / Java 21 learning project about concurrent task execution. Tasks are created over REST, submitted to a worker thread pool, and every run is recorded as execution history. The roadmap (see README) includes retries, idempotency, optimistic locking, graceful shutdown and tests.

## Commands

- Run: `./mvnw spring-boot:run` → serves on **port 8081**.
- Build: `./mvnw clean package`.
- Tests:
  - all: `./mvnw test`
  - one class: `./mvnw test -Dtest=ClassName`
  - one method: `./mvnw test -Dtest=ClassName#method`
- The database is in-memory H2 (`jdbc:h2:mem:taskmanager`, user `sa`, no password), with the schema from `ddl-auto=update` and SQL logged to stdout. There is no migration tool, and data is lost on restart.
- H2 console: `http://localhost:8081/h2-console`.

## Architecture

The layers are controller → service → repository, under `com.learning.concurrenttaskmanager`.

**Submit flow:**
1. `POST /api/tasks/{id}/submit` → `TaskServiceImpl.submitTask`.
2. `TaskRepository.updateStatusIfEligible` runs an atomic conditional UPDATE that moves the task to `PROCESSING` only from `PENDING`/`FAILED`. This is the duplicate-submit guard; losing it gives 409.
3. `@Async("taskExecutor") TaskProcessingService.processTask` runs on the `task-worker-*` pool (`config/TaskExecutorConfig`: core 3, max 5, queue 100). The controller returns 202.
4. `TaskExecutionService` runs separate short transactions: `startExecution` (new `TaskExecution`, attempt = count + 1, `RUNNING`), then `completeExecution` or `failExecution`, which update both the execution and the task status.

**Proxy rule:** `@Async`/`@Transactional` only apply across bean boundaries. That's why processing, execution tracking and status updates are separate services. `submitTask` is deliberately not transactional, so the status commits before the worker starts.

**Model:**
- `Task`: `PENDING → PROCESSING → COMPLETED | FAILED`. `FAILED` can be resubmitted.
- `TaskExecution`: one row per attempt, LAZY `@ManyToOne` to `Task`.
- Bulk JPQL updates bypass `@PreUpdate`, so they set `updatedAt` explicitly.

## Conventions

- Constructor injection.
- Controllers return DTOs from `dto/`, never entities. Services map with private `toResponse` methods.
- Errors use custom exceptions mapped in `GlobalExceptionHandler`. The body is `{timestamp, status, error, message}`, with 404 for missing, 409 for state conflicts, 400 for validation.
- Enums are stored as `EnumType.STRING`.
- New code logs with SLF4J and includes the task/execution ids, not `System.out`.

## Testing requirements

- Every behaviour change or bug fix comes with tests at the narrowest layer that proves it: unit, `@WebMvcTest`, `@DataJpaTest`, or `@SpringBootTest` only for async or transaction flows.
- Async and concurrency tests must be deterministic: wait with a timeout and start threads together with a latch or barrier, never a bare sleep.
- Report only real test output. Never claim a pass that wasn't observed.

## Engineering constraints

- Prefer the simplest solution. Add a pattern or abstraction only when there's a concrete reason, and record it.
- Preserve API backward compatibility. Breaking changes need explicit approval.
- Schema changes must be classified as additive-safe, needs-backfill or destructive. Destructive changes need approval.
- Consider error paths, logging, and the impact on the thread pool, transactions and queries for every change.
- Ask before: new dependencies, edits to `pom.xml` or `application*.properties`, destructive git or file operations, and anything touching secrets (`.env*`, `application-local.properties`).

## Feature workflow

- `/feature <description> [--auto]` explores, designs and writes `engineering/features/<slug>/{PLAN,TASKS,DECISIONS,PROGRESS}.md`. It waits for approval unless `--auto` is given, then executes in dependency waves via subagents, verifies, runs an independent review and decision-compliance audit, fixes valid findings and reports. A feature is done only when every decision (D01…) is PASS or a user-approved deviation (Definition of Done in the `feature` skill).
- `/feature-resume [slug]` continues an interrupted feature from those files.
- Agents are in `.claude/agents/`: `researcher`, `architect`, `backend-engineer`, `database-engineer`, `test-engineer`, `bug-hunter`, `code-reviewer`, `implementation-auditor`. Agents that write may modify only their task's file allow-list. Parallel tasks must have disjoint files.
- `/context-audit` reports what's consuming context and suggests where content should move. `/context-handoff` writes `engineering/handoffs/<timestamp>-<slug>.md` plus the exact prompt to resume in a fresh session.
- Skills are in `.claude/skills/` and load when relevant: system-design, design-patterns, api-design, database-design, sql-query-optimization, performance-optimization, test-engineering, bug-finder, review-code.
