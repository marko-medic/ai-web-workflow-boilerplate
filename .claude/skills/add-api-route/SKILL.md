---
name: add-api-route
description: Scaffold a new API route/handler with input validation and error handling, matching repo conventions. Use when asked to add an API endpoint/route/handler.
---

# Add API route

1. Detect the framework from `package.json` / dir layout (e.g. Next.js `app/api/**/route.ts`,
   Express `routes/*.ts`, other). Match its existing routing convention — don't
   introduce a second pattern.
2. Put the handler's real logic in `src/features/<feature-name>/api/` (see the
   Structure section in `AGENTS.md`). Where the framework mandates a route file
   location (Next.js `app/api/**/route.ts`), keep that file thin — parse, validate,
   delegate into the feature. Never create a top-level `api/` or `routes/` bucket
   of unrelated handlers.
3. Find an existing route as a template for shape: error response format, auth
   check pattern. If another validation lib is already established in the repo,
   match it instead of switching.
4. Validate all input at this boundary (body, query, params) with Zod schemas
   before using it. Add `zod` as a dependency if not already present.
5. Type the handler fully — no `any`, infer request/response types from the Zod
   schema (`z.infer<typeof schema>`) rather than hand-writing a parallel type.
6. Return errors in the format existing routes already use; don't invent a new
   error envelope.
7. If the frontend is React and `@tanstack/react-query` is already a dependency,
   pair the route with a query/mutation hook in the same feature
   (`src/features/<feature-name>/hooks/`). Don't add tanstack-query if it isn't
   already in use — that's a separate call.
8. **No test file** — tests are a separate pass owned by `test-writer`, so this
   skill stays usable inside `feature`/`fix`, which forbid tests. Note the route as
   outstanding for that pass in your hand-off.
9. Never log or echo back secrets/tokens from the request.
