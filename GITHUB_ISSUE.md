# [BUG] `returnValidationErrors` called from middleware catch block throws instead of returning `validationErrors`

## Checklist

- [x] I verified that the issue exists in the latest next-safe-action release
- [x] I have searched the existing issues and found nothing that matches

## Describe the bug

When `returnValidationErrors` is called inside a **middleware** catch block (rather than directly inside the server code function), the resulting `ActionServerValidationError` is not handled by the action builder and instead propagates as an unhandled exception. This crashes the server action entirely instead of returning `{ validationErrors: { ... } }` to the client.

The bug is triggered by the combination of two common patterns:

1. A client configured with `handleServerError` that **rethrows** the error (e.g. to let error monitoring middleware handle it):
   ```ts
   createSafeActionClient({
     handleServerError(e) { throw e; }
   })
   ```

2. A middleware that wraps `next()` in a try/catch to intercept known domain errors and convert them to validation errors using `returnValidationErrors`:
   ```ts
   .use(async ({ next }) => {
     try {
       return await next();
     } catch (e) {
       if (e instanceof UniqueConstraintError) {
         return returnValidationErrors(schema, {
           [e.field]: { _errors: [e.message] },
         });
       }
       throw e;
     }
   })
   ```

This is a documented and recommended usage pattern — the `returnValidationErrors` docs say it can be called anywhere inside server-side action code to return early with validation errors.

### Root Cause

In `action-builder.ts`, the catch block that handles errors from the middleware stack has this guard:

```ts
} catch (e: unknown) {
  // Only handle server errors once. If already handled, rethrow to bubble up.
  if (serverErrorHandled) {
    throw e; // <-- BUG: fires even when e is ActionServerValidationError
  }

  if (e instanceof ActionServerValidationError) {
    // ... handle as validationErrors
  } else {
    serverErrorHandled = true;
    // ... call handleServerError
  }
}
```

The execution sequence is:

1. Server code throws a domain error (e.g. `FieldError`)
2. `executeMiddlewareStack` (deepest level) catches it, calls `handleServerError`, which **rethrows** → `serverErrorHandled = true`
3. The domain error propagates up to the middleware's `next()` call
4. The middleware catches it and calls `returnValidationErrors`, which throws `ActionServerValidationError`
5. `ActionServerValidationError` propagates back through the `.catch()` on the middleware invocation in `action-builder.ts`, which re-rethrows via `frameworkErrorHandler.handleError`
6. The outer `try/catch` in `executeMiddlewareStack` catches it — but **`serverErrorHandled` is already `true`** from step 2, so the guard at the top fires and re-throws `ActionServerValidationError` before the `instanceof` check can handle it
7. The error escapes the action builder entirely and surfaces as an unhandled server exception

## Reproduction steps

See the failing test in `packages/next-safe-action/src/__tests__/returnValidationErrors-in-middleware.test.ts` on the `repro/returnValidationErrors-in-middleware` branch. The test case `"returnValidationErrors called from a middleware catch block returns validationErrors on the result (not a thrown error)"` fails with:

```
Error: Server Action server validation error(s) occurred
  at returnValidationErrors (validation-errors.ts)
  at <middleware catch block>
```

A real-world reproduction: configure a Next.js action client that rethrows in `handleServerError`, add a middleware that converts database unique constraint violations to field-level validation errors via `returnValidationErrors`, trigger a unique constraint from the server action. The client receives an uncaught error boundary hit instead of `result.validationErrors`.

## Expected behavior

`result.validationErrors` should be populated with the errors passed to `returnValidationErrors` in the middleware, identical to if `returnValidationErrors` had been called directly in the server code function.

```ts
// Expected result from the action
{
  validationErrors: {
    username: { _errors: ["Username is already taken"] }
  }
}
```

## Link to a minimal reproduction of the issue

https://github.com/brandoncroberts/next-safe-action/tree/repro/returnValidationErrors-in-middleware

## Operating System

Linux / macOS / Windows (platform-independent)

## Library version

8.1.4 (latest)

## Next.js version

16.x

## Node.js version

20.x+
