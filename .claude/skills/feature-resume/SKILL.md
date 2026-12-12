---
name: feature-resume
description: Resume an interrupted /feature run from its persistent files in engineering/features/<slug>/. Use only when the user runs /feature-resume.
argument-hint: "[slug] [--auto]"
disable-model-invocation: true
---

# /feature-resume — continue an incomplete feature

Arguments: `$ARGUMENTS`

## 1. Pick the feature
- If a slug was given, use `engineering/features/<slug>/`.
- If not, list the features whose `PROGRESS.md` says something other than `Current phase: 8-done`, and show each one's phase and last log line. If there's exactly one, propose it. If there are several, ask which one.

## 2. Rebuild state
Read all four files: `PLAN.md`, `DECISIONS.md`, `TASKS.md` and `PROGRESS.md`. Then:
1. Run `git status --porcelain` and `git diff --stat <base commit>`. Compare the actual changes with what `TASKS.md` claims.
2. **Re-check every task marked `in_progress` or `implemented`.** The session may have died partway through. For each one:
   - Run its verify command. If it passes and the files match the acceptance criteria, mark it `verified` with the new evidence.
   - Otherwise reset it to `todo`. Note any partial edits in the task's `notes` so the next agent continues from them rather than overwriting them blindly.
3. Never trust a `verified` status that has no evidence. Re-verify it.
4. Rebuild the decision ledger. Every approved decision in `DECISIONS.md` must have a ledger row and appear in "Decision coverage". Add missing rows as `pending`. A PASS only counts if the audit that set it ran after the last code change. If any code changed since then, reset all audit verdicts to `pending`, because Phase 6 has to run again.
5. Check for drift: did the user or someone else change files in a task's allow-list since the base commit, outside the feature? If so, report it before continuing.

## 3. Report and confirm
Give a short summary:
- the phase;
- tasks by status;
- decisions by ledger status;
- what was re-verified or reset;
- the next action.

Then:
- If the plan was never approved (phase 1–3), continue with `/feature` Phase 2 or 3, including the approval gate.
- If it was approved, continue execution. In default mode, ask for one confirmation first. With `--auto`, continue straight away.

## 4. Continue
Load the `feature` skill and follow its phases from the recorded phase onward, with all of its invariants. Log `Resumed at <phase>` in `PROGRESS.md`.

## Common mistakes
- Re-running completed waves. Only resume tasks that aren't verified.
- Overwriting partial work without reading it first.
- Skipping the approval gate because a previous session "almost" got approval. Approval counts only if `PROGRESS.md` logged it.
