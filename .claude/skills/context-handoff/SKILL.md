---
name: context-handoff
description: Capture the current session's state in a self-contained handoff document so a fresh session can continue without the original conversation. Use when the user runs /context-handoff.
argument-hint: "[short topic slug, optional]"
disable-model-invocation: true
---

# /context-handoff — continue in a fresh session

Topic: `$ARGUMENTS`

The goal: a new session reads one file and can continue correctly. It must not need to see the original conversation or redo work. Write down only facts you have verified. Mark anything uncertain as such.

## 1. Collect state (verify, don't recall)
1. **Objectives:**
   - What the user asked for, quoted or paraphrased closely.
   - What "done" means.
   - Any scope limits the user set ("don't modify application code", "wait for approval").
2. **Approvals and decisions:**
   - What the user explicitly approved, and anything still waiting on approval.
   - Architecture and design decisions, with the reasons.
   - Rejected alternatives that the next session might otherwise propose again.
   - If this is part of a `/feature`, make sure these are also in that feature's `DECISIONS.md`.
3. **Files changed:** run `git status --porcelain` and `git diff --stat`. For each file, give one line on what changed and why. Separate committed from uncommitted work, and include the current branch and HEAD sha.
4. **Task status:**
   - If a feature is active in `engineering/features/<slug>/`, update its `TASKS.md` statuses (with evidence) and set `PROGRESS.md` `Current phase` and `Next action`. Those files stay the source of truth; the handoff links to them.
   - Otherwise, list the tasks in the handoff as done, in progress or todo.
5. **Tests:**
   - Each test command actually run in this session, with its real result line (`Tests run: ...`, BUILD SUCCESS/FAILURE).
   - Failures, with the first error and its location.
   - Write "not run" explicitly where that's the case. Never upgrade "should pass" to "passed".
6. **Unresolved issues:** open questions for the user, known bugs, blocked tasks, risky assumptions, and anything half-edited.
7. **Useful context that's expensive to rediscover:** key `file:line` pointers, non-obvious gotchas, commands that worked. Keep this short; the next session can read the code.

## 2. Write the handoff
Path: `engineering/handoffs/<YYYY-MM-DD-HHMM>-<slug>.md`. Create the directory if needed. If a feature is active, use its slug.

Keep it under about 150 lines. Link to files instead of copying them. Don't paste long diffs or logs.

## 3. Give the resume instruction
End your reply with the exact text to start the next session with:
- **Active `/feature`:** `/feature-resume <slug>`. Its files carry the state; the handoff adds conversation-only context.
- **Otherwise:**
  `Read engineering/handoffs/<file>.md and continue from "Next steps". Verify the "Current state" section against git before acting.`

## Common mistakes
- Writing from memory without checking git or the feature files, so the stated state doesn't match the actual state.
- Leaving out what was *not* approved, so the next session acts without permission.
- Recording an intention ("will add a test") as if it were finished.
- Dumping the whole conversation. The handoff should be a summary of the current state, not a transcript.
- Leaving secrets or env values in the document.

## Expected output (handoff file)
```
# Handoff: <topic> — <YYYY-MM-DD HH:MM>

## Objective
<goal, definition of done, user-imposed constraints>

## Current state
- Branch / HEAD: <branch> @ <sha>; uncommitted changes: yes/no
- Active feature: engineering/features/<slug>/ (phase: <phase>) | none

## Approved decisions
- <decision> — <why> (approved by user: yes/implicit/pending)

## Not approved / pending user input
- <item>

## Files changed
| File | Change | Committed? |
|---|---|---|

## Tasks
| Task | Status | Evidence / note |
|---|---|---|

## Tests
| Command | Result (real) |
|---|---|

## Unresolved issues
- <issue> — <impact> — <suggested next step>

## Key pointers
- path:line — why it matters

## Next steps
1. <first concrete action>
2. ...

## Resume with
<exact command/prompt>
```

## Verification criteria
- `git status` agrees with the "Files changed" section, and the HEAD sha matches.
- Every test result corresponds to a command actually run in this session. Anything else is marked "not run".
- If a feature is active, its `PROGRESS.md` and `TASKS.md` were updated in this step and agree with the handoff.
- Someone reading only this file, the linked files and the repo can carry out the first next step without asking what was meant.
