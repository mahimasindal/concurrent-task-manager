---
name: api-design
description: Design or change REST endpoints, request/response DTOs, status codes, validation and error responses while preserving backward compatibility. Use for any change under controller/ or dto/, or to the error responses in GlobalExceptionHandler.
---

# API design

## When to use
- Adding or changing an endpoint, a DTO, a query parameter, a status code or an error body.

## Method
1. **Inventory the existing contract.** Read `TaskController`, the DTOs and `GlobalExceptionHandler`. Conventions in use:
   - The base path is `/api/tasks`.
   - Responses are DTOs, never entities.
   - Create returns `201`. Async submit returns `202` with `{message, taskId}`.
   - Errors are a body with `timestamp, status, error, message` (validation errors use `messages`). Missing → `404`, illegal state → `409`, validation → `400`.
2. **Design the resource shape.** Use nouns, nested sub-resources (`/{id}/executions`) and action endpoints only for non-CRUD commands (`/{id}/submit`). For filters, use query parameters on the collection (`?status=`).
3. **Pick status codes by what actually happens.** Use `200`/`201`/`202`/`204` for success. For errors: `400` validation, `404` missing, `409` state conflict or duplicate, `422` semantic rejection only if the repo starts using it.
4. **Define validation** with Jakarta annotations on request DTOs plus `@Valid`. Validate enums and ids at the boundary.
5. **Map errors.** Each new exception type gets a handler in `GlobalExceptionHandler` that uses the existing body shape.
6. **Check backward compatibility**, field by field and endpoint by endpoint (see below).
7. **Document** the change in the `PLAN.md` API table, and in the README endpoint table if the endpoint is public.

## Backward compatibility rules
- **Allowed:** new endpoints, new optional request fields, new response fields, new enum values (but note the risk to clients).
- **Breaking, and needs explicit approval:** removing or renaming a field or endpoint, changing a type, making an optional field required, changing a status code or the error shape, changing the default of a filter.
- If a breaking change is necessary, propose the additive alternative first, such as a new field or endpoint with the old one deprecated.

## Best practices
- Make commands idempotent where possible. For example, resubmitting must not create a duplicate run; a conflict is reported as `409`.
- Don't expose internal ids or stack traces in error messages.
- Lists that can grow without limit need pagination (`Pageable`) before they're exposed.
- Keep controllers thin. They validate, delegate, then map the status code.

## Common mistakes
- Returning JPA entities, which leaks lazy proxies and causes recursion through `Task ↔ TaskExecution`.
- Doing an existence check in the controller *and* the service, which costs two queries and can race.
- A `@GetMapping(params=...)` that overlaps an existing mapping ambiguously.
- `200` for async work that hasn't finished yet.
- Error handling that bypasses `GlobalExceptionHandler`.

## Expected output
- An endpoint table (method, path, request, response, status codes).
- The DTO definitions.
- The error mappings.
- A compatibility statement for each change.

## Verification criteria
- A `@WebMvcTest` covers each new or changed endpoint, including its success, validation (`400`), not found (`404`) and conflict (`409`) cases where they apply.
- Existing endpoint tests still pass unchanged. A test that had to change is a compatibility red flag.
