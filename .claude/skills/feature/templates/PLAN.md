# Plan: <feature title>

- **Slug:** <slug>
- **Requested:** <YYYY-MM-DD> — "<original request>"
- **Base commit:** <sha>
- **Mode:** default | auto
- **Status:** draft | approved | done

## Goal
<What the feature does and why. 2–4 sentences.>

## Current state
<Findings from exploration. Include file:line references for the code involved and the conventions that apply.>

## Design
<The approach: components, data flow, transaction and thread boundaries, and state transitions.>

## API changes
| Method | Path | Change | Backward compatible? |
|---|---|---|---|

## Schema changes
| Entity / table | Change | Migration safety notes |
|---|---|---|

## Error handling & observability
<New exceptions → HTTP status. What gets logged, and at which level.>

## Performance implications
<Thread pool, query count, transaction length, locking.>

## Testing strategy
<Unit, slice and integration tests. How concurrency or async behaviour is tested.>

## Risks
- <risk> → <mitigation>

## Out of scope
- <item>
