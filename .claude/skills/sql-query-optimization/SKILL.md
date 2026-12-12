---
name: sql-query-optimization
description: Write and optimize Spring Data JPA / JPQL / SQL queries — N+1 detection, fetch strategy, conditional and bulk updates, indexes, projections. Use when adding or changing repository methods, or when a query is slow or issues too many statements.
---

# SQL query optimization

## When to use
- Adding or changing a repository method or an `@Query`.
- More SQL in the log than expected (`spring.jpa.show-sql=true` is on).
- List endpoints, loops over entities, or anything that touches `Task.executions`.

## Method
1. **Find the access pattern.** Ask:
   - Which columns are filtered, sorted and returned?
   - How many rows today, and how many at 100× that?
2. **Look at the actual SQL.** Run the scenario through a test or the app, and count the statements in the log. One logical operation should produce a predictable, small number of them.
3. **Fix N+1 queries** with `JOIN FETCH`, `@EntityGraph` or a DTO projection. Never fetch-join two collections in one query.
4. **Prefer database-side work:**
   - `exists`/`count` queries instead of loading the rows;
   - conditional `UPDATE ... WHERE status IN (...)` instead of load-check-save;
   - `MAX(attemptNumber)` instead of loading the whole history to count it.
5. **For bulk updates** use `@Modifying(clearAutomatically = true, flushAutomatically = true)`. Bulk updates skip entity callbacks and `@Version`, so set `updatedAt` and the version manually if they matter.
6. **Add indexes** for frequent filters, sorts and foreign keys (`@Table(indexes = ...)`), and explain the choice in the plan.
7. **Paginate** any collection that can grow without limit.

## Best practices
- Use derived query names for simple lookups and `@Query` for anything with joins or conditions on several fields.
- Use read-only transactions (`@Transactional(readOnly = true)`) for queries.
- Use projections (interfaces or records) when only a few columns are needed.
- Use parameter binding, never string concatenation in JPQL.

## Common mistakes
- Using `findAll()` and then filtering in Java.
- Calling `existsById`, then `findById`: two round trips that can race.
- Counting the elements of a loaded collection to derive the next attempt number. This is O(n), and two concurrent workers get the same number unless a unique constraint protects it.
- Calling a `@Modifying` query without a transaction.
- Fetching lazy associations inside a loop.

## Expected output
For each query:
- its purpose and access pattern;
- the final JPQL/SQL;
- the expected statement count;
- the index used or added;
- the before/after statement counts if it was an optimization.

## Verification criteria
- A `@DataJpaTest` covers the query's results, including edge cases: empty results, the filter boundary, several statuses.
- Optimizations show a statement count or timing measured before and after, not an estimate.
- A conditional update test proves that losing a race returns `0` rows updated.
