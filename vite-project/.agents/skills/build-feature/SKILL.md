---
name: build-feature
description: Use when building a new frontend screen, auth flow, or full-stack UI and API feature directly from business requirements and API contracts without Figma designs.
---

# Skill: Build Feature from Specs & API (No Figma)

Follow `.agents/rules/frontend.md` (Sections 0–6) and delegate Query/Router/Table/Form wiring details to `/connect-api` (Steps 3–4) without forcing an intermediate `mock.ts`.

## Inputs (from user prompt)
- **Feature spec & routes:** User flow, fields/interactions, route path(s) (e.g., `/_authenticated/...` or `/login`), and auth requirements if any.
- **API contract:** Endpoint URLs, methods, request/response shapes (JSON or `multipart/form-data`), and backend error/422 structure.
- **Mode:** Follows Section 1 plan vs. execute-directly rules in `.agents/rules/frontend.md`.

## Steps

1. **Inspect Existing UI Kit, App Shell & API Contracts**
   - Inspect parent layout routes (`_app`, `_authenticated`), neighboring features, `src/components/ui/` & `src/components/form/`, CSS theme tokens, `src/lib/` HTTP client, `QueryClient` defaults, `docs/api-contract-standards.md` (check `Chế độ Contract`: `nestjs-standard` vs `external-be` vs `auto`), and OpenAPI/generated types (if an OpenAPI codegen script or updated `openapi.json` spec exists in the repo, sync/check generated types first without hand-editing codegen).
   - Verify required business rules and API contracts exist (endpoints, pagination, `422`/error shape, upload mode, auth rules — applying `nestjs-standard` defaults when selected, or checking `external-be` overrides/spec); if critical API contracts remain missing or ambiguous, **STOP and ask** before coding (even when executing directly). Once `Chế độ Contract` (and any `external-be` overrides) is confirmed from `auto`, update `docs/api-contract-standards.md` so future sessions inherit it without re-asking.
   - Invoke `modern-web-guidance` FIRST only if building new non-trivial HTML/CSS/DOM/Web API patterns outside existing UI Kit wrappers.

2. **Plan & Confirm (if required by Section 1 of `.agents/rules/frontend.md`)**
   - Present the concise 4-item plan per Section 6 (reused vs. new UI primitives/components, file scope, Router/Query/Table/Form architecture, and open assumptions — do NOT invoke `superpowers:brainstorming` spec docs for a single feature).
   - **STOP and wait for user approval** before creating or editing files.

3. **Create Missing Core Primitives (Two-Tier Rule)**
   - Reuse or extend existing primitives in `src/components/ui/` and `src/components/form/` using repo theme tokens (no Figma spec required for standard primitives derived from existing UI Kit styles).
   - Follow `/extract-component` Tier-1 rules when adding missing reusable primitives (`PasswordInput`, `Combobox`, `FileUpload`, `NumericInput`, `DataTable`, `FormField`) in `src/components/ui/` and typed RHF `useController` adapters (`RHFInputField`, `RHFPasswordField`, `RHFNumberField`, ...) in `src/components/form/`; keep one-off feature components inside `src/features/<feature>/` and dedicated `keys.ts` separate from `queries.ts`.

4. **Implement Feature UI, Routing & API Wiring**
   - **Routing & Auth:** Follow Section 4 of `.agents/rules/frontend.md` and `/connect-api` Step 4. For protected/auth routes: wire `beforeLoad` (`isRedirect`/`isNotFound` re-thrown), `notFound()`/`notFoundComponent`, safe `?redirect=` validation, and cache purge + `await router.invalidate()` on login/logout/401. For shared Create/Edit routes (`/new` & `/$id/edit`), `ensureQueryData` on Edit loader and guard dirty navigation.
   - **Data, Tables & Lists:** Apply `/connect-api` Steps 3–4 directly (`keys.ts`, `queries.ts`, `schema.ts`, `DataTable`, URL `searchParams` arrays/dates, `isLoading` vs `isPending`, `isError && !data`, Blob/CSV downloads).
   - **Complex Forms (`useFieldArray`, Combobox, Uploads, 422):**
     - Use `keyName: "fieldId"` + `key={field.fieldId}` for `useFieldArray` (never `index`, and never `key={field.id}` with `keyName: "fieldId"`); mount Edit forms after detail data resolves; compute row/summary totals during render via `useWatch`.
     - Keep async Combobox/lookup search local and debounced (~300ms via `src/hooks/useDebounce` or cleaned-up timer), hydrate Edit labels cleanly, prevent `Enter` from submitting the outer form, and attach `ref` to the focusable trigger.
     - Model Edit attachments as `existing` vs. `new` (`File`), validate MIME/size/count client-side, reset `input.value = ""` on pick, revoke `URL.createObjectURL` on remove/unmount, handle `FormData` without forcing JSON `Content-Type`, and disable row/file mutations while `isPending`.
     - Map nested/snake_case 422 paths via typed translation to `FieldPath` + `errors.root` (never `as any`).
   - **Tests:** When a test runner exists and flows are critical/complex, add unit + integration tests per Section 5 of `.agents/rules/frontend.md`.

5. **Verify & Report**
   - Execute Section 6 **Verification gate** in `.agents/rules/frontend.md` (including browser runtime smoke check if dev server is running).
   - Report briefly: routes/endpoints wired, reused vs. created primitives/components, any open contract assumptions, and verification output.
