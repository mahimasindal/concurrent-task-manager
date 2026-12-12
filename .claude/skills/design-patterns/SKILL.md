---
name: design-patterns
description: Decide whether a design pattern or new abstraction is justified, and apply it minimally. Use when someone proposes an interface, strategy, factory, state machine class, event or other abstraction, or when code duplication suggests one.
---

# Design patterns

## When to use
- Someone proposes a new interface, base class, factory, strategy, observer/event, template method or state pattern.
- The same logic appears 3 or more times, or conditional logic keyed on a type or status is spreading.
- Not as a reason to restructure code that works and is readable.

## Method
1. **Name the concrete problem.** Say what is hard to change, test or understand today. If you can't name it, stop: there's no pattern to add.
2. **Check the existing idiom first.** This repo uses:
   - constructor injection;
   - a service interface plus `Impl` (only for `TaskService`);
   - DTO mapping in private `toResponse` methods;
   - custom exceptions mapped in `GlobalExceptionHandler`.
   Extend these before you introduce anything new.
3. **List the options, the simplest first.** For example: a plain method → a private helper → a small class → the pattern.
4. **Justify the pattern** by a variation that is real now (not a guess about the future), or by a testability need.
5. **Apply it minimally.** Use the fewest types needed. Don't add an interface that has only one implementation unless Spring proxying or tests require it.
6. **Record the decision** in `DECISIONS.md`, including what the simpler option was and why it wasn't enough.

## Patterns that are often justified here
- **State transition guard:** a single place, usually a conditional repository update, that defines the allowed `from → to` transitions.
- **Strategy:** only once there are several real task types with different processing.
- **Retry/backoff policy object:** once retry rules need configuration.
- **Spring application events:** to decouple side effects such as notifications, but only when more than one listener exists.

## Common mistakes
- Speculative generality: interfaces, factories or abstract classes "for later".
- Patterns that hide a transaction or async boundary, so callers can't tell where the proxy applies.
- A god "manager" or "helper" class.
- Using inheritance where a plain composed helper would do.

## Expected output
A short recommendation covering:
- the problem;
- the options considered;
- the chosen approach, which may be "no pattern";
- a sketch of the affected types;
- a `DECISIONS.md` entry.

## Verification criteria
- The new abstraction removes duplication or a conditional chain that exists today, or enables a test that was impossible before.
- The resulting code has no more types than needed. A reviewer could explain why each one exists.
