---
name: feature
description: End-to-end feature development orchestrator. Explores the repo, designs the solution, writes a persistent plan under engineering/features/<slug>/, waits for approval, executes tasks via specialized subagents, verifies, reviews, fixes and reports. Use only when the user runs /feature.
argument-hint: "<feature description> [--auto]"
disable-model-invocation: true
---

# /feature — feature development orchestrator

Request: `$ARGUMENTS`

You (the main session) are the **orchestrator**. The project agents have no `Agent` tool, so all delegation happens from here and only you decide what runs in parallel. You own the feature files and every status change in them. Subagents implement, research or review. They never edit `TASKS.md` or `PROGRESS.md`.

`--auto` in the request means autonomous mode: skip the approval gate in Phase 3. Without it, stop at the gate. Destructive or high-impact operations (listed in Phase 3) need approval even in `--auto` mode.

Templates are in `templates/` next to this file. Copy them, then fill them in.

---

## Phase 0 — Set up

1. Derive a kebab-case `<slug>` of at most 5 words from the request.
2. If `engineering/features/<slug>/` already exists, stop and ask whether to resume it (`/feature-resume <slug>`) or pick a new slug.
3. Run `git status --porcelain` and `git rev-parse HEAD`. Record the HEAD sha as the **base commit**. If the working tree is dirty, list the files and ask whether to continue, because reviewers diff against the base commit.
4. Create the feature directory from the templates. Set `PROGRESS.md` → `Current phase: 1-explore`.

## Phase 1 — Explore

Launch `researcher` agents **in parallel in one message**, one per area the request touches. Typical split for this repo:
- API layer: controller, DTOs, exception handler.
- Persistence: entities, repositories, queries, `application.properties`.
- Async and concurrency: executor config, processing and execution services, transaction boundaries.

Give each one the feature request and a specific question. If the request is small enough that you already know the relevant files, read them yourself instead.

Collect the answers to these questions. They go into PLAN.md under "Current state":
- Which modules, endpoints, entities/tables and dependencies are affected?
- Which conventions must the change follow?
- What existing behaviour must not break (API contracts, state transitions)?

## Phase 2 — Design

1. For anything beyond a trivial change, delegate to the `architect` agent. Pass it the research findings and the request. It returns the design, the decisions and a task breakdown.
2. Load whichever skills apply to the change:
   - `system-design` for cross-layer, async or concurrency work.
   - `api-design` for endpoint or DTO changes.
   - `database-design` for entity or schema changes.
   - `sql-query-optimization` for repository or query changes.
   - `performance-optimization` for throughput or latency concerns.
   - `design-patterns` only when someone proposes an abstraction.
3. Write `PLAN.md` and `DECISIONS.md`. **Extract every explicit decision**: architectural, business, technical and operational. Include the requirements and constraints the user stated in the request, not just your own design choices. Give each one an ID (D01, D02, …). For each, write the exact required behaviour and constraints, so they can be checked against code, and a verification method. Record the alternatives that were rejected. Keep the user's wording where it matters; don't paraphrase a constraint into something weaker.
4. Write `TASKS.md`. Every task must have:
   - **agent**: `backend-engineer` | `database-engineer` | `test-engineer` (or `orchestrator` for trivial edits).
   - **depends_on**: task ids, or `—`.
   - **decisions**: the decision IDs the task implements or verifies.
   - **files**: the exact paths the task may create or modify (its allow-list).
   - **verify**: a concrete command whose output proves the task works. This is usually `./mvnw test -Dtest=...`, or `./mvnw -q compile` for pure refactors.
   - **acceptance**: one or two observable outcomes.
5. Keep tasks small. A task should change one concern in no more than about 3 files, and be verifiable on its own. Tests are either separate `test-engineer` tasks that depend on the implementation task, or part of the same task when they're trivial.
6. **Compute waves.** Wave N contains tasks whose dependencies are all in earlier waves. Within a wave, tasks may run in parallel **only if their `files` lists are disjoint**. If two tasks in a wave overlap, make one depend on the other. These shared files always serialize:
   - `pom.xml`
   - `application.properties`
   - `GlobalExceptionHandler.java`
   - `TaskExecutorConfig.java`
   - any entity touched by more than one task
7. **Map decisions to tasks.** Fill in the "Decision coverage" table in `TASKS.md` and each decision's `Implemented by` line. Every decision needs at least one implementing task and a verification method (a test task or a verify command that exercises it). Add tasks until there are no gaps. Any decision you still can't cover goes to the approval gate as a flagged gap. Seed the "Decision ledger" in `PROGRESS.md` with one `pending` row per decision.
8. Set `Current phase: 3-approval`.

## Phase 3 — Approval gate

Present a short summary:
- Goal.
- Approach, in a few sentences.
- Affected files.
- API and schema changes, with a backward-compatibility statement for each.
- The decision list (ID, one line each) and any decision without a task or verification method.
- The wave/task table.
- Risks.
- Links to the four files.

**Default mode:** stop and wait. Apply any requested changes to the files and present again. Feedback that changes behaviour becomes a new or superseding decision (source: approval feedback), mapped to tasks like the rest. Once approved, set every decision to `approved` and log `Plan approved` in `PROGRESS.md`.

**Never start implementation while a decision has no implementing task or verification method**, in either mode.

**`--auto` mode:** log `Plan auto-approved (--auto)` and continue, **unless** the plan includes any of these. If it does, stop for approval regardless:
- a breaking API change
- a destructive schema change (dropping or renaming a column or table, a data rewrite)
- a new dependency in `pom.xml`
- a change to security or secrets configuration
- deleting files that aren't part of this feature

## Phase 4 — Execute

Set `Current phase: 4-execute`. For each wave in order:

1. Mark the wave's tasks `in_progress` in `TASKS.md` and log the start in `PROGRESS.md`.
2. Launch every task in the wave **in one message** (parallel), using the agent named in the task. Use exactly this prompt contract:
   ```
   Feature: <slug>   Task: <id> — <title>
   Goal / acceptance: <from TASKS.md>
   Decisions you implement (verbatim from DECISIONS.md — Decision, Required behaviour and constraints, Verification method):
     D<nn>: ...
   Allowed files (you may modify ONLY these): <list>
   Context: <relevant PLAN.md excerpt, file:line pointers>
   Verify with: <command>
   Rules: if you need a file outside the allow-list, STOP and report it — do not edit it.
          Implement the decisions as written. If you can't, or you think one is wrong,
          don't reinterpret it: report it as a deviation or as not fully implemented.
          Report the real verify output. Never claim a pass you did not observe.
   ```
   Copy the decision text verbatim. Never summarise it in the prompt.
3. When the agents return:
   - Check that only allowed files changed (`git status --porcelain`).
   - Re-run the verify command yourself if the reported output is missing or ambiguous.
   - Check the agent's **Decision report** (decisions addressed, files changed, tests, not fully implemented, deviations). Copy it into the task's `decision report` and fill in the ledger's "Claimed by" column. A claim isn't a status: ledger rows stay `pending` until the audit.
   - A deviation or an incompletely implemented decision either becomes a re-plan (a new task, or a superseding decision for the user to approve) or is listed for the user at the end of the wave. Never let one pass silently.
4. Update statuses:
   - `verified`: only when the verify output shows success **and** the agent reports no unimplemented decisions or unapproved deviations. Paste the key output lines (test counts, BUILD SUCCESS) into the task's `evidence`.
   - `implemented`: the code was written but verification failed or couldn't run. Retry once with the failure output. If it fails again, mark it `blocked` with the reason and ask the user.
   - `blocked`: the agent stopped because it needed files outside its allow-list, or it hit a design gap. Re-plan the task (update `TASKS.md` and `DECISIONS.md`), then re-run it.
5. Log the outcome of the wave in `PROGRESS.md` before you start the next wave.

## Phase 5 — Full verification

Set `Current phase: 5-verify`. Run `./mvnw test`. Record the real summary line (`Tests run: X, Failures: Y, ...` and BUILD SUCCESS/FAILURE) in `PROGRESS.md`. Fix any failures through new tasks (back to Phase 4) before moving on.

## Phase 6 — Independent review and compliance audit

Set `Current phase: 6-review`. Launch `bug-hunter`, `code-reviewer` and `implementation-auditor` **in parallel in one message**. Give each:
- the base commit;
- the list of changed and new files;
- the `PLAN.md` path, plus the `DECISIONS.md` path for the auditor.

None of them gets your reasoning, task statuses, evidence or agent summaries. Their independence is the point. Don't give the auditor `TASKS.md` or `PROGRESS.md`.

Write the auditor's verdicts into the decision ledger with its code and test evidence. Its verdict replaces any earlier status for that decision.

## Phase 7 — Triage and fix

Set `Current phase: 7-fix`.

**Review findings** (bug-hunter, code-reviewer). For each finding:
1. Confirm it against the code. Check whether you can reproduce it or trace it.
2. Classify it as `valid-fix`, `valid-defer` (real but out of scope, which becomes a follow-up) or `rejected` (give a reason).
3. Record the triage table in `PROGRESS.md`.

**Audit verdicts.** Every `PARTIAL`, `FAIL` and `UNVERIFIED` decision gets exactly one outcome:
- **fix**: a task whose prompt carries the auditor's gap (expected, found, missing tests, fix) and the decision text verbatim;
- **accepted deviation**: only when the **user** explicitly accepts it. Even in `--auto` mode, you can't accept one yourself. Log the user's words, set the decision's status to `accepted deviation`, and record the actual behaviour in a new superseding decision.
You can't reject an audit verdict on your own. If you think the auditor is wrong, show the user the evidence and let them decide.

Turn each `valid-fix` and each audit fix into a new task `F<n>` in `TASKS.md`, with its `decisions`. Then run Phases 4–6 again for those tasks. The re-run must include `./mvnw test` and a **fresh** `implementation-auditor` run over the full diff, not only the fixed decisions, because a fix can break another decision.

Run **at most 2 fix rounds**. If findings or non-PASS decisions are still open after that, list them for the user instead of looping.

## Phase 8 — Report

**Definition of Done.** Only set `8-done` when every item holds. Otherwise report the feature as **incomplete**, say which items fail, and stay in phase 7:
- [ ] Every approved decision has an explicit ledger status. None is `pending`.
- [ ] Every decision is `PASS` or `accepted deviation` (approved by the user, and logged).
- [ ] Every implementation task is `verified`.
- [ ] The latest `./mvnw test` run passes, with the real output recorded.
- [ ] The latest independent audit ran after the last code change and found no unapproved PARTIAL, FAIL or UNVERIFIED.
- [ ] Deviations are documented in `DECISIONS.md` with the user's approval.

Set `Current phase: 8-done`. Append a final report to `PROGRESS.md`, then give a concise version in chat:
- **Definition of Done**: the checklist above, with each item ticked.
- **Decision evidence**: for each important decision, its verdict, code location and proving test.
- **What changed**: per file, one line each.
- **API and schema changes**: with backward compatibility and migration notes.
- **Verification evidence**: the real test summary.
- **Review findings**: fixed, deferred and rejected, with counts and the key items.
- **Follow-ups and known limitations**.

Do not commit or push unless the user asks.

---

## Invariants

- A task is never `verified` without recorded command output. Never invent or "expect" output.
- All tasks being complete doesn't make the feature complete. Only the Definition of Done does.
- Never silently reinterpret, weaken or drop an approved decision. Changes go through a superseding decision that the user approves.
- Only the independent audit sets PASS, PARTIAL, FAIL or UNVERIFIED. Only the user accepts a deviation.
- Never edit files outside a task's allow-list, including during fixes. Add or extend a task instead.
- Never run two writing agents in parallel on overlapping files.
- Read-only agents (`researcher`, `bug-hunter`, `code-reviewer`, `implementation-auditor`) may always run in parallel.
- Update `PROGRESS.md` at every phase and wave transition, so `/feature-resume` can recover.
- Follow the engineering constraints in `CLAUDE.md`.
