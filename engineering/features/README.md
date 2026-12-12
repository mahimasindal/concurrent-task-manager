# Features

Each feature that `/feature` creates gets its own directory here, named `<slug>/`:

- `PLAN.md`: the goal, current state, design, API and schema changes, risks.
- `TASKS.md`: the task graph (agent, dependencies, file allow-list, verify command, status, evidence).
- `DECISIONS.md`: append-only decision records.
- `PROGRESS.md`: the current phase, an append-only log, verification runs, review triage and the final report.

Continue an interrupted feature with `/feature-resume <slug>`.
