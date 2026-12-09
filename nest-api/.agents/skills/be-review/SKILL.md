---
name: be-review
description: Use when auditing git diffs, reviewing NestJS backend PRs, or checking DTOs, Swagger/OpenAPI parity, auth guards, transactions, and queries before opening a PR.
---

# Skill: Pre-PR Backend Audit (NestJS)

Audit against `.agents/rules/backend.md` (Sections 0–6), `docs/api-contract-standards.md`, and the high-impact NestJS/DB/contract traps below.

## Inputs (from user prompt)
- **Scope (optional):** Default current working changes (or branch diff against default base if working tree is clean); or specific base branch / file paths.
- **Action:** Default `report-only` (apply fixes only if prompt includes `"fix"` / `"tự sửa"`).

## Steps

1. **Gather Diff & Context**
   - Skip `modern-web-guidance`.
   - Inspect repo state (`git rev-parse --is-inside-work-tree`, `git rev-parse --verify HEAD`, `git status --short`) and resolve scope:
     - Specific file paths provided: inspect directly (works outside git or before first commit).
     - Not inside git & no file paths provided: inspect `src/` source files if present, else stop cleanly and ask for file paths.
     - Base branch specified (and `HEAD` exists): `git diff <base>...HEAD` + uncommitted + untracked files.
     - Default inside git: staged + unstaged + untracked files (or `src/` if no `HEAD` yet); if clean on a feature branch (not `origin/HEAD`/`main`/`master`/`develop`), diff `<default-base>...HEAD`. If empty, stop cleanly and report no changes found.
   - Skip style audits on lockfiles, generated ORM artifacts, and generated `openapi.json` — only verify `openapi.json` stays in sync when controllers/DTOs changed and flag manual edits to `openapi.json` when controllers/DTOs did not change.
   - Read touched files in full and **scope findings strictly to changed lines and direct regressions** (do not flag untouched legacy code as Blockers).

2. **Audit Against Rules, Traps & Severity Rubric**
   - Read `.agents/rules/backend.md` and `docs/api-contract-standards.md` (if present).
   - Scan touched diff for high-impact traps:
     - **Auth, RBAC, IDOR & Security (Blocker):** missing `AuthGuard` or unreviewed `@Public()` exposure; missing role/permission guard on privileged actions; missing ownership/tenant scope check (`where: { id, userId/organizationId }`) allowing IDOR; trusting client-supplied `userId`/`role`; raw SQL string interpolation or unvalidated `sortBy` column strings; hardcoded secrets/JWT fallbacks; CORS `origin: '*'` combined with `credentials: true`; exception filter leaking stack traces or raw SQL/ORM errors in non-dev responses; returning raw ORM entities with `passwordHash`/tokens/secrets; logging sensitive tokens/PII; missing `ParseFilePipe` MIME/size limits on uploads.
     - **Database, Transactions & Concurrency (Blocker):** DB queries inside loops (N+1); unbounded `findMany()` without `take`/`limit` cap on collection endpoints; multi-table mutations or balance/stock updates outside DB transaction; read-check-write TOCTOU race conditions; destructive schema/migration changes without safe migration handling.
     - **API Contract & Client Parity (`docs/api-contract-standards.md` — respecting `Chế độ Client` & `Override (Client ngoài)`):** `ValidationPipe` returning `400` array instead of `422` field-keyed `{ statusCode: 422, message, errors }` (unless `Override` explicitly specifies another error format), global exception filter stripping `errors` from `422` validation responses, or global `enableImplicitConversion: true` / `@Type(() => Boolean)` silently coercing `"false"` to `true` (**Blocker**); parametric `:id` route declared before static routes (`export`, `options`, `me`) shadowing static endpoints (**Blocker**); `DELETE` returning `200` with ad-hoc body instead of `204 No Content` (unless overridden) (**Blocker**); `POST` auth/state-transition endpoints (`login`, `refresh`, `logout`) missing explicit `@HttpCode` and leaking NestJS's default `201 Created` instead of `200`/`204` (**Blocker**); browser export endpoint missing `Content-Disposition`, missing CORS `exposedHeaders: ['Content-Disposition']` (when browser client is supported), or using raw `@Res()` without `{ passthrough: true }` bypassing JSON error filters (**Blocker**); list response breaking `{ items, total }` or 0-based `page` mismatch (unless overridden) (**Blocker**); `@Type(() => Number)` on `page`/`limit` converting `""` to `0` instead of single-`@Transform` `""` → `undefined` coercion, or missing `@Transform` coercion on array query DTOs, regex-only `YYYY-MM-DD` without calendar validity / `dateFrom <= dateTo` check, or naive `new Date()` range parsing (**Blocker**); unsafe `JSON.parse` on `multipart/form-data` fields throwing `500` instead of `422` (**Blocker**); controller containing direct DB/business logic (**Warning** unless causing transaction/security bug); missing Swagger `@ApiProperty`/response decorators or unregenerated `openapi.json` when routes/DTOs changed (**Warning** or **Blocker** if repo enforces OpenAPI CI sync).
     - **TS, Tests & Hygiene:** floating promises, unjustified `any`/`@ts-ignore`/disable comments (**Blocker**); `.only`/`.skip` committed in tests (**Blocker**); staged/tracked/unignored `.handoff/` or `.worktrees/` scratch files (**Blocker**); missing tests on critical invariants/auth/transactions (**Warning**); stray `console.log` (**Warning**).

3. **Run Strictly Read-Only Verification Checks**
   - Always keep this pass read-only (**NEVER mutate tracked files or overwrite `openapi.json` during `report-only` mode**). Verify `openapi.json` sync strictly read-only by checking whether `openapi.json` updated alongside controller/DTO diffs (or exporting to a `/tmp` path only if the repo script supports an explicit output flag).
   - Inspect `package.json`: run read-only equivalents of `Verify Command` (`tsc --noEmit`, lint, format `--check`) and non-interactive unit/e2e tests separately so one failure does not hide others; skip missing checks with reason.
   - Report pre-existing failures solely in untouched files separately as out-of-scope baseline issues.

4. **Report (and Optionally Fix)**
   - Start with a 1-line PR verdict (`Ready for PR` vs. `Fix Blockers first` vs. `No changes to audit`) and audited scope, grouping findings with `file:line` and rule/trap under **Blocker**, **Warning**, and **Verified** (exact commands run and outputs).
   - Only modify files when explicitly asked (`"fix"` / `"tự sửa"`) AND safe diff Blockers exist (never mutate schema migrations, auth designs, or hand-edit `openapi.json`); re-run Section 6 Verification gate after fixes.
