---
name: fe-review
description: Use when auditing git diffs, reviewing frontend PRs, or checking React, TanStack, RHF, or UI/A11y code against project rules before opening a PR.
---

# Skill: Pre-PR Frontend Audit

Audit against `.agents/rules/frontend.md` (Sections 0–6) and the high-impact traps below.

## Inputs (from user prompt)
- **Scope (optional):** Default current working changes (or branch diff against default base if working tree is clean); or specific base branch / file paths.
- **PR stage (optional):** Detect per-feature `ui-only` (mocked screen) vs. `api-connected` unless specified.
- **Action:** Default `report-only` (apply fixes only if prompt includes `"fix"` / `"tự sửa"`).

## Steps

1. **Gather Diff & Context**
   - Skip `modern-web-guidance` during default `report-only` audits; in `"fix"` mode, invoke it first only when fixing an HTML/CSS/DOM Blocker outside existing UI Kit wrappers.
   - Inspect repo state (`git rev-parse --is-inside-work-tree`, `git rev-parse --verify HEAD`, `git status --short`) and resolve scope:
     - Specific file paths provided: verify paths exist and inspect directly (works outside git or before first commit).
     - Not inside git & no file paths provided: inspect `src/` source files if present, else stop cleanly and ask for file paths.
     - Base branch specified (and `HEAD` exists): `git diff <base>...HEAD` + uncommitted + untracked files.
     - Default inside git: staged + unstaged + untracked files (or `src/` files if `HEAD` doesn't exist yet); if clean on a feature branch (not `origin/HEAD`/`main`/`master`/`develop`), diff `<default-base>...HEAD`. If empty, stop cleanly and report in Step 4 that no changes were found.
   - Skip style/architecture audits on lockfiles, binary assets, snapshots, build outputs, and generated files (`routeTree.gen.ts`, OpenAPI codegen) — only verify `routeTree.gen.ts` syncs with `src/routes/` changes and flag manual edits to `routeTree.gen.ts` (when `src/routes/` didn't change) or generated API codegen.
   - Read touched files in full for context, and **scope findings strictly to changed lines and direct regressions caused by the diff** (never flag untouched legacy code as Blockers).

2. **Audit Against Rules, Traps & Severity Rubric**
   - Read `.agents/rules/frontend.md` in full first (including Section 0 and its fallback inspection rules).
   - Audit touched code against Sections 1–5 of `.agents/rules/frontend.md` and scan for high-impact traps:
     - **Auth, Routing, TanStack & RHF traps (Blocker):** circular `Route` imports into `src/features/`; unvalidated `?redirect=` open redirect or `window.location.href` auth navigation; `beforeLoad` `try/catch` swallowing `redirect()`/`notFound()`; missing `router.invalidate()` or private cache purge on login/logout/401; missing `notFound()`/`notFoundComponent` handling; root `.catch()` in `validateSearch` wiping valid params or `z.coerce.date()` usage; `skipToken`/`enabled` paired with `isPending`; `isError` wiping cached `data`; `useSuspenseQuery` + `keepPreviousData`; `navigate({ search })` overwriting unrelated params; inline `data ?? []` or missing `getRowId` on selectable tables; missing `await navigate(...)` before `removeQueries` on detail delete; `useFieldArray` `key={index}`, default `keyName: "id"` overwriting backend `.id`, or `keyName: "fieldId"` mistakenly paired with `key={field.id}` instead of `key={field.fieldId}`; unguarded duplicate submits (`isPending || isSubmitting`); swallowed/`as any` 422s, unrendered mapped field/array errors, or non-422/auth/5xx form errors trapped in inline `errors.root` banners instead of the repo toast library (when installed); Combobox `Enter` submitting outer form; duplicate error toasts or unhandled `AbortError` toasts; Blob/Export actions missing `AbortController`/Blob error decoding/disabled state or calling `invalidateQueries`.
     - **UI/UX, A11y & Performance traps:** duplicated global chrome or `h-screen`/`min-h-screen` inside inner layouts (auth routes like `/login` excluded) (**Blocker**); `hidden md:block`/`md:hidden` duplicating stateful RHF/filter DOM (**Blocker**); missing `type="button"` on non-submit form buttons or nested interactives (**Blocker**); hotlinked expiring Figma URLs or missing local asset paths (**Blocker**); unpruned 100%-occluded stacked Figma images, oversized multi-MB raster PNGs convertible to WebP, or shared logos/icons trapped inside per-screen asset folders instead of `src/assets/{images,svg}/` (**Warning**); unclipped wide tables or unreachable modal footers (**Blocker**); unrevoked `URL.createObjectURL` leaks (**Blocker**); hardcoded hex/raw palette colors when tokens exist (**Warning** unless breaking contrast); `loading="lazy"` on LCP images or `fetchPriority="high"` paired with `loading="lazy"` (**Warning**); `transition-all` or sub-components inside render (**Warning**, or **Blocker** if causing input focus loss/bug); un-debounced server-side search or async Combobox/lookup firing API requests or URL navigation per keystroke, missing `replace: true` on debounced URL search, or Back/reset URL search bouncing back to stale input (**Warning**, or **Blocker** if causing focus loss/loop).
     - **Security, HTTP Client, Architecture & Hygiene:** unsanitized `dangerouslySetInnerHTML`, hardcoded secrets/`localhost` API URLs, double `/api/api/...` prefix between HTTP client `baseURL` (e.g., `VITE_API_BASE_URL=/api`) and OpenAPI/endpoint paths already starting with `/api/`, Axios array queries missing `paramsSerializer: { indexes: null }` (sending `?statuses[]=...` against strict REST endpoints), or missing `rel="noopener noreferrer"` on external target links (**Blocker**); staged, tracked, or untracked/unignored `.handoff/` or `.worktrees/` scratch files (**Blocker**); unjustified `as any`/`@ts-ignore`/disable comments (**Blocker**); leftover `mock.ts` imports in `api-connected` screens (**Blocker** — evaluate per-screen/sub-feature on mixed PRs; allow intentional `mock.ts` in `ui-only` screens); inline `queryKey` arrays outside dedicated `keys.ts`, oversized multi-responsibility files (`> ~250` lines) needing sub-component/hook split, flat unmodularized i18n files mixing shared/`code`-mapped errors/feature strings, duplicated specialized input behavior (e.g., inline eye toggle instead of shared `PasswordInput`), or stray `console.log`/`window.alert`/dead handlers (**Warning**). When tests are touched: shared `QueryClient`, missing `retry: false`, mocked router hooks instead of `createMemoryHistory`, snapshot/CSS assertions, or `fireEvent`/flaky `waitFor(() => getBy*)` (**Warning** or **Blocker** if broken/flaky).

3. **Run Strictly Read-Only Verification Checks**
   - Always run this pass strictly read-only (**NEVER modify tracked repository files**).
   - Inspect `package.json` and `vite.config.*`: run read-only equivalents of `Verify Command` (`tsc --noEmit`, `oxlint`, `oxfmt --check`) and non-interactive `test` (`CI=true` / `--run`) separately so one failure doesn't mask others; skip missing checks with reason.
   - If `src/routes/` files were added, renamed, moved, deleted, or had route declarations edited, statically verify `routeTree.gen.ts` matches; if stale/missing, flag as a **Blocker** and skip `build`. Otherwise run `build` only if neither `package.json` nor `vite.config.*` invokes tracked-file generators — except if `@tanstack/router-plugin` is the sole generator and `routeTree.gen.ts` is already up to date, in which case `build` may run provided `routeTree.gen.ts` stays byte-identical before and after `build`.
   - Report verification failures originating solely in untouched legacy files separately as out-of-scope baseline issues.

4. **Report (and Optionally Fix)**
   - Start with a 1-line PR verdict (`Ready for PR` vs. `Fix Blockers first` vs. `No changes to audit`) and audited scope, then group findings citing `file:line` and rule/trap:
     - **Blocker:** Rule violations (unless rated **Warning** in Step 2), runtime/security/a11y bugs, stale/manually-edited `routeTree.gen.ts`, or verification failures in touched files.
     - **Warning:** Non-blocking UX/perf/test improvements or out-of-scope baseline failures in untouched files.
     - **Verified:** Exact commands executed (or skipped with reason), pass/fail results, and any unconfigured Section 0 targets if relevant.
   - Only modify files when explicitly asked (`"fix"` / `"tự sửa"`) AND safe Blockers exist:
     - Fix only safe, unambiguous **Blocker** items within the diff (never auto-edit global setup, codegen, or missing API contracts).
     - Execute Section 6 **Verification gate** in `.agents/rules/frontend.md` (NEVER running repo-wide mutating formatters like `oxfmt --write .` — scope format-writes to touched files or use `--check`).
