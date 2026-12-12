---
name: context-audit
description: Audit what is consuming context in this project's Claude Code setup (CLAUDE.md, skills, agents, rules, MCP tools, session messages) and produce an actionable optimization report. Use when the user runs /context-audit.
argument-hint: "[paste of /context output, optional]"
disable-model-invocation: true
---

# /context-audit — context optimization report

Input: `$ARGUMENTS`

The goal is to make each session start smaller, and keep it small, without losing guidance that's actually needed. **This skill only produces a report.** Don't edit any files until the user approves specific changes.

## 1. Get usage data
- `/context` is a user command, and you can't run it yourself. Use its output if it's already in the conversation or in the arguments. If it isn't, ask the user to run `/context` (or `/context all` for the per-item breakdown) and paste the result. Continue with the static audit in the meantime.
- Record these figures:
  - total used and the context window size;
  - the breakdown by category (system prompt, system tools, MCP tools, skills, memory files, messages);
  - the largest individual items.

## 2. Static audit: what loads every session
Measure each file with `wc -c` and estimate tokens as about chars ÷ 4.

1. **CLAUDE.md** (root, plus any nested `CLAUDE.md` and `CLAUDE.local.md`), and the memory index if there is one. Flag:
   - anything over about 150 lines;
   - sections that duplicate a skill or agent;
   - step-by-step procedures, which belong in a skill;
   - file or component lists you could find with Glob;
   - generic advice ("write good tests");
   - stale facts. Verify that the files, commands and classes it mentions still exist.
2. **Rules** (`.claude/rules/**`, if any). Flag always-on rules that only apply to some paths; they should get `paths:` scoping or move to a skill.
3. **Skill descriptions.** Every skill's `description` loads every session. Flag:
   - descriptions over about 300 chars;
   - descriptions that repeat the body or list every feature;
   - overlapping trigger conditions between skills;
   - skills that only make sense when the user calls them but don't set `disable-model-invocation: true` (that setting keeps the description out of the session).
4. **Skill bodies and agent definitions.** These load on demand, so their size matters less. Flag:
   - bodies over about 500 lines, which should be split into supporting files that load only when referenced;
   - agents whose `skills:` preloads aren't needed for their role.
5. **MCP tools.** Flag connected servers whose tools are never used in this project. The user can disable them via `/mcp` or settings.

## 3. Session audit: what grew during the conversation
Review the current conversation for:
- **Repeated tool output**: the same file read more than once, or the same command run more than once with large output.
- **Oversized output**: full test logs, `cat` of large files, wide `git diff`s. Recommend `-q`, `grep`, `--stat`, `head`, or reading only the lines needed.
- **Research done inline that should have been delegated**: multi-file searches or reads whose conclusions were all that mattered. These should go to `researcher` or `Explore` agents.
- **Long finished threads** that should have been handed off (`/context-handoff`) or compacted.

## 4. Recommend where each item should live
| Content type | Home |
|---|---|
| Facts needed in nearly every task (commands, core architecture, hard constraints) | CLAUDE.md, kept short |
| Procedures and checklists for a kind of task | Skill (on demand) |
| Guidance for one role | Agent prompt or preloaded skill |
| Path-specific conventions | Rule with `paths:`, or a nested CLAUDE.md in that directory |
| Reference material for people | `README.md` or docs, not loaded by default |
| Per-feature state | `engineering/features/<slug>/` |

## Common mistakes
- Cutting guidance that prevents real mistakes just to save tokens. Keep the constraints; move the procedures.
- Estimating savings without measuring. Use real sizes or `/context` figures.
- Recommending that skill descriptions be removed entirely, when Claude uses them to decide when to load the skill.
- Editing files during the audit.

## Expected output
```
# Context audit — <date>

## Snapshot
<total / window, top categories, top 5 items with tokens; note if /context data was unavailable>

## Findings
| # | Area | Issue | Evidence (size / location) | Recommendation | Est. saving |
|---|---|---|---|---|---|

## Proposed changes (ordered by saving ÷ effort)
1. <file> — <exact change: move section X to skill Y / trim description / add disable-model-invocation / scope rule>

## Session habits
- <delegation / output-trimming / handoff recommendations>

## Keep as-is
- <items reviewed and deliberately unchanged, with reason>
```
Then ask which changes to apply.

## Verification criteria
- Every finding cites a file and line or section, plus a measured size.
- Estimated savings add up to a believable total that doesn't exceed the measured usage.
- No proposed change removes a constraint that `CLAUDE.md` marks as required, unless it moves somewhere that will still load when needed.
- After changes are applied, a fresh `/context` confirms the reduction. Report the real before and after numbers.
