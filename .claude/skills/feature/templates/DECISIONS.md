# Decisions: <slug>

Record every explicit decision: architectural, business, technical and operational. That includes requirements the user stated, constraints from the approval discussion, and non-obvious design choices. Each one gets an ID (D01, D02, …) that is never reused.

Add new entries at the bottom. Never rewrite an approved decision. To change one, add a new entry that supersedes it, and record who approved the change.

---

## D01 — <decision title>
- **Date:** <YYYY-MM-DD>
- **Type:** architectural | business | technical | operational
- **Source:** user request | approval feedback | architect | review finding
- **Status:** proposed | approved | superseded by D<nn> | accepted deviation (approved by user on <date>)
- **Context:** <the problem and the constraints>
- **Decision:** <what we chose>
- **Required behaviour and constraints:** <the exact, checkable behaviour: inputs → outputs, status codes, state transitions, limits, invariants. An auditor must be able to check the code against this line alone.>
- **Verification method:** <the test(s) or observation that will prove it, e.g. `TaskServiceTest#resubmitFailedTask` asserts …>
- **Implemented by:** T<n>, T<n>
- **Alternatives rejected:** <option — why not>
- **Consequences:** <trade-offs, follow-ups>
