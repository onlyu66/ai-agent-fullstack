---
trigger: always_on
---

# Frontend Project Rules

## 0. Repo Config (edit only this section per project)
- **Styling & UI Kit:** `[e.g., Tailwind CSS v4 (@theme) + shadcn/ui + cn() from src/lib/utils]`
- **Language / i18n:** `[e.g., react-i18next, NEVER hardcode UI strings — or: Vietnamese UI, no i18n]`
- **Target Viewports:** `[e.g., Full mobile-first responsive — or: Admin Desktop-first >=1280px, no breakage at 1024px]`
- **Testing:** `[e.g., Vitest + Testing Library — or: No automated tests yet; write tests only when explicitly requested]`
- **Verify Command:** `[e.g., pnpm check — if empty, inspect package.json]`
- **API & OpenAPI:** `[e.g., OpenAPI/Swagger (openapi.json or URL) -> src/lib/api/generated.ts (or prompt JSON contract); VITE_API_BASE_URL="" via Vite proxy (or origin-only) when OpenAPI paths already start with /api, or /api when paths omit prefix — see docs/api-contract-standards.md]`
- **Fallback when unconfigured:** If any field still contains `[e.g., ...]`, inspect `package.json`, `tsconfig.json`, `src/`, CSS theme tokens, and i18n setup to infer repo conventions before acting (or report missing repo files cleanly if no codebase exists yet). Confirm remaining ambiguous targets (`Target Viewports`, i18n) during planning; when skipping plan, ask only if a missing target breaks correctness (or note unconfigured items in `/fe-review`).

## 1. Scope & Precedence
- **Apply when:** Bootstrapping frontend code, building UI from Figma or specs, modifying components/forms/tables/routes, or integrating APIs.
- **When to Plan vs. Execute Directly:**
  - **Execute directly (skip planning STOP)** for clear 1–3 file fixes, feature-local splits, single-endpoint/minor UI tweaks, pure non-UI logic, or explicit action intent (`"làm thẳng"`, `"làm luôn"`, `"skip plan"`, `"go straight"`). All technical rules below still apply.
  - **Plan first + STOP for approval** when creating a new multi-file feature/screen, bootstrapping architecture, modifying shared `src/components/ui/*` / global tokens / router or HTTP setup, or when specs/contracts are ambiguous.
- **Precedence with plugins (`figma`, `modern-web-guidance`, `superpowers`):**
  1. **Project rules & UI Kit first:** Reuse existing repo UI Kit primitives/wrappers (`Dialog`/`Modal`, `Popover`, `Tooltip`, `DataTable`, `FormField`) instead of rewriting them with raw HTML/CSS per `modern-web-guidance`, and adapt Figma output to repo tokens/components.
  2. **`figma` plugin (`figma-design-to-code`, `figma-implement-motion`):** When reading Figma URLs/node IDs, invoke `figma-design-to-code` (and `figma-implement-motion` if animated) BEFORE `get_design_context` (see Figma skill steps). `figma-implement-motion` CSS `@keyframes`, path-level inline SVG (`<motion.path>` / `stroke-dasharray`), and motion wrapper `position: absolute` are allowed exceptions to Section 3; use `motion/react` (or an already-installed motion library) only if installed, else CSS `@keyframes` (or ask first per Section 2).
  3. **`modern-web-guidance`:** Execute FIRST (`npx -y modern-web-guidance@latest` or `pnpx modern-web-guidance@latest`) after verifying inputs ONLY when authoring new non-trivial HTML/CSS/DOM/Web API patterns outside existing UI Kit wrappers. Skip for simple composition of existing UI Kit components, pure API/hook wiring, or read-only audits (`/fe-review` without `fix`). Prefer narrow module/attribute augmentation (or a justified narrow assertion) over `as any` for newly shipped HTML attributes.
  4. **`superpowers`:** When invoking `/figma-screen`, `/build-feature`, `/figma-polish`, `/extract-component`, or `/connect-api` for a single feature/component (or explicit project bootstrap), use only the concise 4-item plan in Section 6 — do NOT invoke `superpowers:brainstorming` or create `docs/superpowers/specs/` files. Reserve `superpowers` brainstorming/planning/TDD for multi-feature product ambiguity or complex core logic (apply TDD only when a test runner exists in Section 0 or `package.json`).

## 2. Stack, Bootstrap & Directory Structure
- **Fixed stack:** Vite + React + TypeScript, TanStack Router, TanStack Query, TanStack Table, React Hook Form + Zod, Oxc (detect React 18 `forwardRef` vs. React 19 `ref` prop, Tailwind v4 `@theme` vs. v3 config, and installed lint/format tools from `package.json`).
- **Package & config safety:** NEVER install new packages, run remote scaffolding CLIs (`npx`/`pnpm dlx`/`yarn dlx`/`bunx`), or modify Vite/Oxc/TSConfig files unless explicitly requested — except `modern-web-guidance` or explicitly requested project bootstrap / UI primitive installs (e.g., `shadcn`). NEVER hand-edit generated files (`routeTree.gen.ts`, OpenAPI/GraphQL codegen).
- **Bootstrap invariants (when initializing a new project):**
  - Populate Section 0 `Repo Config` after scaffolding (and update `Chế độ Contract` in `docs/api-contract-standards.md` once HTTP/API mode is confirmed).
  - Register `@tanstack/router-plugin/vite` (`autoCodeSplitting: true`, disabled/safe under `VITEST`) before the React plugin; exclude `src/routeTree.gen.ts`, generated API codegen, and `dist/` in `.oxlintrc.json`/`.oxfmtrc.json` (plus `"**/*.md"` in `.oxfmtrc.json` `ignorePatterns` using current `oxfmt`, and suppress `react/incompatible-library` warning on `useReactTable` if enabled in `oxlint`); add `.worktrees/` and `.handoff/` to `.gitignore` and lint/format `ignorePatterns`; and exclude `.worktrees/` and `.handoff/` in `tsconfig` and test runner config (e.g., Vitest `test.exclude`).
  - Set a non-zero global `staleTime` on `QueryClient`, configure `src/lib/` HTTP client (env `baseURL` allowing `""` when using Vite proxy, credentials/refresh flow per auth mode without refresh/redirect loops on `401` from `/auth/login` or `/auth/refresh`, `204 No Content`, `Blob` downloads/errors, `AbortSignal`/`AbortError`, and backend validation/error normalization), and set `"test": "vitest run"` (non-watch) if Vitest is added.
- **Code organization & two-tier reuse:**
  - App-wide shared: `src/components/ui/`, `src/components/form/`, `src/hooks/`, `src/lib/`. Avoid barrel `index.ts` re-exports in `ui/` and `features/` (hurts HMR and tree-shaking).
  - Routes (`src/routes/`): keep route files thin (`beforeLoad`, `validateSearch`, `loaderDeps`, `loader`, `pendingComponent`, `errorComponent`, `notFoundComponent`), delegating UI/logic to `src/features/<feature>/`. NEVER import `Route` from `src/routes/` into `src/features/` (use props or `getRouteApi`).
  - Features (`src/features/<feature>/`): organize `schema.ts`, `queries.ts`, `columns.tsx`, and feature components cleanly (for large multi-PR features, split into sub-folders such as `list/`, `detail/`, `form/` sharing `types.ts` and `keys.ts` so sub-screens stay decoupled).
  - **Reuse boundary:** Scan `src/components/` first and extend backward-compatibly instead of duplicating. Require generic wrappers under `src/components/ui/` or `src/components/form/` ONLY for core primitives (`Button`, `Input`, `Select`, `Dialog`/`Modal`, `Badge`, `DataTable<TData, TValue>`, `FormField`) or components reused in **2+ features**; keep one-off feature blocks, tiny static tables, standalone inputs, and local splits inside `src/features/<feature>/`.

## 3. UI/UX, Tokens, Responsive & Accessibility
- **Tokens & layout:** Map styles to repo semantic tokens and Tailwind utilities; NEVER scatter hardcoded hex/raw palette colors when tokens exist, fixed Figma frame dimensions (`w-[1440px]`), `h-screen`/`min-h-screen` inside inner authenticated layouts, duplicated app shell chrome, or `position: absolute` layout positioning. Avoid `!important` (except third-party CSS overrides with a brief comment).
- **Responsive & overflow (zero page-level horizontal overflow):**
  - Single DOM tree reflow with CSS Flex/Grid (`flex-wrap`, collapsing multi-column forms to 1 column) — NEVER duplicate stateful RHF/filter controls via `hidden md:block` / `md:hidden`.
  - Keep `min-w-0` on shrinking flex/grid children, `shrink-0` on icons/badges/action buttons, `truncate`/`line-clamp-*` on long text, `tabular-nums` on numbers/currency/dates/KPIs, `overflow-x-auto` around wide tables (portaling row menus/popovers), and `max-h-[90dvh]` body scrolling on dialogs/modals.
  - Use `overflow-clip` (never `overflow-hidden`) on rounded ancestors of `position: sticky` elements, and keep `focus-visible` rings unclipped (`focus-visible:ring-inset` where needed).
- **Assets, motion & performance:** Use the repo icon library (`currentColor`) without bloated inline `<svg>`s (except custom artwork or `figma-implement-motion` SVG path trim); download and verify static Figma assets locally without keeping expiring Figma MCP URLs or altering SVG root dimensions. Lock media with `aspect-*`, keep `loading="lazy"` strictly below the fold, match skeleton heights to real content (zero CLS), animate only `transform`/`opacity` with `motion-reduce:` without hover/active layout jitter (NEVER `transition-all`), use `React.lazy` for heavy widgets (charts/editors), and NEVER declare sub-components inside render functions.
- **States & A11y:** Handle `loading`, `empty` vs. empty filter results, `error` with Retry, and `disabled`. Use semantic `<button type="button">` / `<Link>` (no clickable `<div>` or nested interactives), `type`/`inputMode`/`autoComplete`, `<label>`/`aria-label` on icon-only buttons, comfortable tap targets, keyboard support (`Enter`/`Esc`), `rel="noopener noreferrer"` on external target links, and confirmation prompts before destructive actions.

## 4. State, Routing, Data, Tables & Forms
- **API layer & mocks:** Use the repo's HTTP client (`src/lib/`) aligned with `docs/api-contract-standards.md` when configured, NEVER raw `fetch` or hardcoded `localhost`/base URLs. For UI-only work, pass typed props or isolate deterministic mocks in `mock.ts` (no shared domain types inside `mock.ts`).
- **TanStack Router & Auth:**
  - Validate `searchParams` with Zod (`.int().min(1)` before `.catch()`/`fallback()`, `""` → `undefined`, safe array/date parsing); use `notFound()`/`notFoundComponent` for 404s alongside `errorComponent`; and only add type-safe `<Link to=...>` targets for routes that already exist or are created in the same PR.
  - In `beforeLoad`, re-throw `isRedirect`/`isNotFound` in `try/catch`; validate `?redirect=` to allow only safe same-origin relative paths (`startsWith('/') && !startsWith('//') && !/^\/\\/.test(...)`, excluding `/login` loops) and navigate via TanStack Router (NEVER `window.location.href`).
  - On login/logout/401, update or clear private/auth query cache before `await router.invalidate()` and `navigate({ ..., replace: true })`.
- **TanStack Query & Effects:**
  - Centralize hierarchical `queryKey` factories and `queryOptions` per feature; use `placeholderData: keepPreviousData` on paginated lists with `useQuery` (NEVER pair `keepPreviousData` with `useSuspenseQuery`).
  - **Effects:** NEVER use `useEffect` for data fetching, derived state, or form `reset()`; restrict `useEffect` to external DOM/browser/subscription sync with cleanup (`AbortController`, event removal, `URL.revokeObjectURL`).
  - **Mutations & actions:** Handle `isPending` (disable duplicate clicks), error states, and visible UI feedback (repo toast OR inline `form.setError`/`errors.root` for forms). Scope `invalidateQueries` to server-state-changing mutations (skip invalidation on non-mutating downloads/exports).
- **TanStack Table:** Use the repo `DataTable` wrapper (for paginated/sortable/selectable tables), hoisted `EMPTY_ROWS`, isolated `columns`, `getRowId` on IDs, and `manual*` props for server-side APIs.
- **React Hook Form + Zod:**
  - Use the repo `FormField` pattern, `z.infer<typeof schema>`, `zodResolver`, and complete `defaultValues`.
  - For async Edit forms: use memoized `values` + `resetOptions: { keepDirtyValues: true }`, OR mount only after detail data resolves (preferred for `useFieldArray` / attachment lists).
  - For `useFieldArray`: never key rows by `index`; pass `keyName: "fieldId"` when domain items have `.id` and key rows by `field.fieldId` (use `field.id` only with default `keyName: "id"`), and compute row/form totals during render via `useWatch` (never `useEffect` or root `watch()`).
  - Keep raw `number | undefined` in RHF state (guard `input type="number"` wheel scroll / format at display boundary); disable submit while `isPending || isSubmitting` and render both field-level and `errors.root` errors.

## 5. TypeScript, Testing & Diff Scope
- **Strict TS:** NEVER use `any`, silencing `as` assertions, or `// @ts-ignore` / `// oxlint-disable` without clear justification.
- **Testing (when a test runner is configured in Section 0 or `package.json`):**
  - Do NOT write tests for static Figma UI or trivial tweaks, NEVER install a test framework unrequested, and NEVER write snapshot tests or assert internal details (CSS classes, internal state).
  - Write focused unit tests for complex `schema.ts`/mappers/hooks and shared `ui/` primitives, plus user-centric integration tests (`role`/`label` queries, `userEvent.setup()`, `findBy*`) for critical auth/form/filter flows.
  - Per test: create a fresh `QueryClient` with `retry: false`, use `createMemoryHistory` + real `RouterProvider` for route/URL tests, mock only at the network boundary (MSW `onUnhandledRequest: 'error'` + `resetHandlers()`, or `fetch`/client spy if `msw` isn't installed), and stub `URL.createObjectURL`/`revokeObjectURL` for downloads.
- **Minimal diff:** NEVER refactor or reformat unrelated existing files.

## 6. Workflow & Verification
- **Planning step (when Section 1 requires a plan):** Present a concise 4-item plan, then STOP and wait for confirmation:
  1. **Reuse & Create:** Existing components/hooks/schemas to reuse vs. new files/primitives to create.
  2. **File Scope:** Exact files to create/modify.
  3. **Data & UI Architecture:** Router (`beforeLoad`/`searchParams`), Query (`queryKey`/invalidation), Table, and Form wiring (or UI-only notes).
  4. **Assumptions / Open Questions:** Missing specs, unconfigured Section 0 targets, new tokens, or edge cases.
- **Session handoff state (`.handoff/` — for planned multi-step tasks):**
  - Skip for small 1–3 file fixes, `"làm thẳng"` tweaks, `/fe-review`, or large `superpowers:writing-plans` tasks where a `docs/superpowers/plans/` checklist already tracks execution. For planned multi-step features/screens, ensure `.handoff/` is git-ignored in `.gitignore` before writing (warn/ignore first so scratch state never gets committed).
  - Once the plan is approved (before the first code edit), write a concise `.handoff/<feature>.md` recording active skill, branch, key inputs (Figma URL/`node-id` or API contract summary), approved decisions, and a `- [ ]` step checklist; mark `- [x]` after each completed step and remove (or keep git-ignored) once verified complete.
  - When resuming a task where `.handoff/<feature>.md` already exists (e.g., after token exhaustion, account switch, or context split), read it alongside `git status`/`git diff` before modifying files.
- **Verification gate (MANDATORY before reporting done):**
  - If files under `src/routes/` were added, renamed, moved, deleted, or edited, regenerate `routeTree.gen.ts` first via repo route-gen or direct `vite build` via package manager (never hand-edit `routeTree.gen.ts`).
  - For strictly read-only audits (`/fe-review`), verify `routeTree.gen.ts` statically and run non-mutating checks; in `/fe-review fix`, never run repo-wide mutating formatters (`oxfmt --write .`) — scope format-writes to touched files or use `--check`.
  - Run `Verify Command` (or `tsc --noEmit` + `oxlint`/`oxfmt`), relevant `test` (`--run` / `CI=true`), and `build` if present; if a dev server + browser tool are active for UI changes, run a quick read-only smoke check (zero console/React errors, no unexpected failed/duplicate mount requests, `scrollWidth <= innerWidth`). Report pass only after running checks on the final edit.
