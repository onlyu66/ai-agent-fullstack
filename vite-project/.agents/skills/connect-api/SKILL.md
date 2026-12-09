---
name: connect-api
description: Use when replacing UI-only mock data with real API integration using TanStack Query, TanStack Router, TanStack Table, and React Hook Form + Zod.
---

# Skill: Connect API to Existing UI

Follow all invariants, plugin precedence, and verification rules in `.agents/rules/frontend.md` (Sections 0–6).

## Inputs (from user prompt)
- **Target feature/screen:** Feature or sub-screen folder (`src/features/<feature>/` or `src/features/<feature>/<sub-screen>/`), `mock.ts`, or route path(s).
- **API contract:** Endpoint URLs, methods, request/response shapes (JSON, `multipart/form-data`, or `Blob`), and backend error/422 shape.
- **Behavior notes:** Server vs. client pagination/sort/filter, URL `searchParams`, invalidation scope, toasts, or post-mutation navigation.
- **Mode:** Follows Section 1 plan vs. execute-directly rules in `.agents/rules/frontend.md`.

## Steps

1. **Inspect Existing UI, Mock Files & API Layer**
   - Skip `modern-web-guidance` when wiring within existing UI Kit wrappers; execute it first only if authoring new non-trivial HTML/CSS/DOM patterns outside existing wrappers.
   - Read target files under the feature/sub-screen folder (`src/features/<feature>/...`), `mock.ts`, and `src/routes/`.
   - Verify required API contracts exist in the prompt, `mock.ts`/feature types, OpenAPI/Swagger spec, or generated API types (check `Chế độ Contract` in `docs/api-contract-standards.md`: `nestjs-standard` vs `external-be` vs `auto`; if an OpenAPI codegen script or updated spec exists, sync/check generated types first without hand-editing codegen); if critical endpoints, pagination envelopes, error formats, or payload shapes remain missing or unconfirmed, **STOP and ask** before coding (even when executing directly). Once `Chế độ Contract` (and any `external-be` overrides) is confirmed from `auto`, update `docs/api-contract-standards.md` so future sessions inherit it without re-asking.
   - Inspect `package.json` and `src/lib/` HTTP client first (follow the already-installed client—`axios` or native `fetch`/installed wrapper—without installing unrequested HTTP libraries; verify `withCredentials`/`credentials: 'include'`, `paramsSerializer: { indexes: null }` if Axios is used, single-flight `401` skipping `/auth/*`, `responseType: 'blob'` & `Blob` error decoding, `multipart/form-data` without forcing JSON/`urlencoded` `Content-Type`, non-JSON HTTP status fallback codes like `5xx → INTERNAL_SERVER_ERROR`, `AbortSignal`/`AbortError`/`axios.isCancel`, and `204 No Content`), `package.json` toast library (`sonner`, `react-hot-toast`, etc. + root `<Toaster />`), `QueryClient` defaults (`staleTime`), `src/i18n/` (`errors` mapped by backend `code` if multi-language), generated API types (never edit codegen), router `context`, `@tanstack/zod-adapter`, debounce helpers, global error/toast hooks (`meta` opt-out flags), and existing `keys.ts`/`queries.ts`.
   - Note Form-vs-API payload mismatches, 0-based Table vs. 1-based API/URL pagination, and backend error formats.

2. **Plan & Confirm (if required by Section 1 of `.agents/rules/frontend.md`)**
   - Present the concise 4-item plan per Section 6 covering `queries.ts`, `schema.ts`/DTO mappers, thin routes/Table/Form wiring, and `mock.ts` cleanup + contract assumptions (do NOT invoke `superpowers:brainstorming` spec docs).
   - **STOP and wait for user approval** before editing or creating files.

3. **Implement Data, Schema & Mapper Layer**
   - **Schemas & Mappers (`schema.ts`):** Keep Form Zod schemas free of input/output-diverging `.transform()`/`.default()` so `zodResolver` and `z.infer` match (or explicitly type `z.input`/`z.output` on `useForm`). Put conversions (`Date` ↔ ISO, `{ id, label }` ↔ ID, `""` ↔ `null`/`undefined`, formatted input ↔ number, `FormData` serialization) in pure DTO mappers.
   - **Query Factory (`keys.ts` + `queries.ts`):** Always separate hierarchical `queryKey` factories into `src/features/<feature>/keys.ts` (`all` → `lists()` / `list(params)` / `details()` / `detail(id)`), keeping lookup/reference data (`statuses`, `categories`) under a separate key root with longer `staleTime`/`gcTime` so list mutations never refetch dropdown options. Keep `queryOptions` and hooks in `queries.ts`. Forward `signal` in `queryFn` (never surface `AbortError`/`ERR_CANCELED` as user error/toast), set `placeholderData: keepPreviousData` on paginated lists with `useQuery` (NEVER pair `keepPreviousData` with `useSuspenseQuery`), and set a short `staleTime` on loader-backed queries if global `staleTime` is `0`.
   - **Conditional Queries:** Keep loader `queryOptions` strictly typed for required params; compose conditional `useQuery` via `id ? detailQueryOptions(id) : { queryKey: featureKeys.detail("idle"), queryFn: skipToken }` (or a `conditionalDetailOptions` wrapper) — NEVER pass `skipToken` to `ensureQueryData`/`useSuspenseQuery` or use `!` assertions.
   - **Mutations, Uploads & Downloads:**
     - Keep cache updates in hook-level `useMutation({ onSuccess })`. When an update returns the full entity, seed `detail(id)` via `setQueryData` alongside invalidating `lists()` (`return` the `invalidateQueries` promise when callers must wait for refreshed lists, or `void invalidateQueries(...)` to close an Edit modal immediately while refreshing in the background); otherwise `return` `invalidateQueries`.
     - *Detail deletion:* invalidate only `lists()` (never the deleted `detail` key).
     - *List-row deletion:* accept an explicit custom flag (`skipListRefetch?: boolean` stripped before HTTP call, or hook option — NOT a fake `MutateOptions` key) switching `invalidateQueries` to `refetchType: "none"` when stepping back a page, and disable concurrent row deletes while a delete is pending.
     - *File/Blob actions:* Use `FormData` (without forcing `Content-Type: application/json`) or pre-upload flows for attachments; for CSV/file exports (`responseType: 'blob'`), manage manual `AbortController`, decode `Blob` errors (`await blob.text()`), extract `Content-Disposition` filename, clean up `URL.createObjectURL` via `URL.revokeObjectURL`, guard clicks with `isPending`, and skip `invalidateQueries`.
   - **Error & Success Toast Ownership:** Check `package.json` for an installed toast library (`sonner`, etc.; fall back to accessible inline status only if none exists) to announce action/mutation success and auth/network/5xx/non-422/export/unexpected error toasts (translating BE `code` via `src/i18n/` if active); NEVER hardcode blind `toast.error` on form mutations that map `422` field errors inline (opt out of global error toasts via `meta` when supported) or surface `AbortError`/`ERR_CANCELED` toasts.
   - **Unit Tests:** Add focused unit tests for complex schemas/mappers when a test runner is configured in Section 0 or `package.json`.

4. **Wire Thin Routes, Table, Form, Modals & Clean Up Mocks**
   - **Routes & Auth (`src/routes/`):**
     - Wire Zod `validateSearch` with `.catch()`/`fallback()`: constrain `page`/`limit` via `.int().min(1)` before fallback, normalize `""` → `undefined`, normalize array filters (single-to-array coercion, per-element enum filtering instead of wiping valid tags via `.catch([])`, sort/dedupe for stable `queryKey`s, `[]` → `undefined`), validate dates strictly as `YYYY-MM-DD` (NEVER `z.coerce.date()`), and use targeted cross-field recovery for `dateFrom > dateTo` (never wrap the root search object in `.catch()` or let `.refine()` throw uncaught into `errorComponent`). Use `@tanstack/zod-adapter` if installed.
     - Wire `beforeLoad` (re-throwing `isRedirect`/`isNotFound`), `loaderDeps`, `pendingComponent`, `errorComponent`, and `notFound()`/`notFoundComponent`. For login/logout/401: validate `?redirect=` (same-origin relative only, no `//` or `/login` loop), update/clear private auth cache before `await router.invalidate()` and `navigate({ ..., replace: true })`.
     - Pass identical normalized `queryOptions(params)` to `loader` and `useQuery`: use `await ensureQueryData` for critical/detail routes and unawaited `void prefetchQuery` for paginated lists (noting `void prefetchQuery` errors surface via component `isError && !data` + Retry).
   - **Table & URL Sync:**
     - Pass hoisted `EMPTY_ROWS`, stable `columns`, and `getRowId` to `DataTable`/`useReactTable`; prune deleted IDs from `rowSelection` in delete `onSuccess` (and clear stale selection on filter resets if needed).
     - *Server-side:* Use `useQuery` + `manual*` props + `rowCount`/`pageCount`; update search via `search: (prev) => ({ ...prev, ... })`, stripping `""`; convert 0-based `pageIndex` ↔ 1-based `page`, resetting to page `1` on filter/search/pageSize changes. When deleting the last row on `page > 1`, pass `skipListRefetch: true`, `await navigate({ replace: true })` to `page - 1` in `onSuccess`, and THEN call `removeQueries` on the empty `page` key (plus any inactive `detail(id)`) so the empty page never refetches and `keepPreviousData` doesn't flash the deleted row. Debounce search cleanly (~300ms via `src/hooks/useDebounce` or cleaned-up timer with stable callback ref) using `replace: true`, no focus-breaking `key={search.q}`, and non-bouncing sync when URL search resets externally (Back/Clear). Use `isPending` for initial skeletons and non-shifting `isFetching`/`isPlaceholderData` indicators.
     - *Client-side:* Use built-in table models without `manual*`.
   - **Error & Retry States:** Render full-panel error only when `isError && !data`; show non-destructive notice if cached `data` exists on failed refetch. Wire Retry to `refetch()`/`router.invalidate()` (calling `useQueryErrorResetBoundary().reset()` before `router.invalidate()` with `useSuspenseQuery`).
   - **Forms, Modals, Combobox & Uploads:**
     - Conditional detail/modal queries: use `isLoading` (`isPending && isFetching`), NEVER `isPending`.
     - Async Edit forms: use memoized `values` + `resetOptions: { keepDirtyValues: true }`, OR mount only after detail data resolves (preferred for `useFieldArray` / file lists); key Edit forms by record ID or unmount modals on close.
     - Master-detail & Combobox: use `keyName: "fieldId"` + `key={field.fieldId}` (never `index` or `field.id` when `keyName` is overridden), `useWatch` per row, debounced local Combobox/lookup search state (~300ms via `src/hooks/useDebounce` or cleaned-up timer so typing never fires API requests per keystroke), Edit-mode `{ id, label }` hydration, and `existing` vs. `new` discriminated attachments with `URL.revokeObjectURL` cleanup.
     - Submit & 422 handling: disable submit and lock structural row/file add/delete while `isPending || isSubmitting`; clear stale `root` errors on submit. Map 422 paths (including nested/snake_case paths translated to typed `FieldPath`, never `as any`, and mapping array-level keys like `"items"` to `"items.root"`) via `form.setError(..., { shouldFocus: true })` on the first mapped field (and render `errors.<array>?.root?.message` on arrays); surface non-422 or unmapped server/auth/network errors via the repo toast library without duplicating inline banners (falling back to `formState.errors.root` inline only if no toast library is installed or an explicit form-wide `422` validation summary is needed).
     - Dialogs stay open on error and block dismissal while `isPending`. On persistent Edit page success, call `form.reset(...)` after cache sync using mapped response or `getQueryData(detailKey)` (fallback to submitted values on `204`). On detail-page delete, `await navigate(...)` away BEFORE calling `removeQueries` on the deleted `detail` key.
   - **Cleanup & Tests:** Delete `mock.ts` and mock handlers while keeping real `loading`/`empty`/`error`/`disabled` states. Add integration tests per Section 5 when configured.

5. **Verify & Report**
   - Execute Section 6 **Verification gate** in `.agents/rules/frontend.md`.
   - Report briefly: wired endpoints, files created/modified/deleted (`mock.ts`), contract assumptions, and verification results.
