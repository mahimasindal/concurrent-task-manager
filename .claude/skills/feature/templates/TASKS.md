# Tasks: <slug>

Statuses: `todo` → `in_progress` → `implemented` → `verified` | `blocked`
A task is `verified` only when `evidence` holds real command output.
Only the orchestrator edits this file.

## Decision coverage
Every approved decision maps to at least one task and a verification method. Implementation does not start while any row has an empty cell.

| Decision | Implemented by | Verified by (test / command) |
|---|---|---|
| D01 | T1 | T2: `./mvnw test -Dtest=...` |

## Waves
| Wave | Tasks | Parallel? | Notes |
|---|---|---|---|
| 1 | T1, T2 | yes (disjoint files) | |
| 2 | T3 | — | depends on T1 |

---

## T1 — <title>
- **status:** todo
- **agent:** backend-engineer
- **depends_on:** —
- **decisions:** D01
- **files:**
  - `src/main/java/...`
- **verify:** `./mvnw test -Dtest=...`
- **acceptance:** <observable outcome>
- **evidence:** —
- **decision report:** — <!-- from the agent: decisions addressed, not fully implemented, deviations + reasons -->
- **notes:** —
