---
trigger: always_on
---

# Backend Project Rules (NestJS)

## 0. Repo Config (edit only this section per project)
- **Runtime & Package Manager:** `[e.g., Node.js >= 20 + pnpm + NestJS + TypeScript]`
- **Database & ORM:** `[e.g., PostgreSQL + Prisma (prisma/schema.prisma) — or TypeORM / Drizzle]`
- **Auth & Session:** `[e.g., HttpOnly JWT Cookies + Refresh Rotation — or Bearer Access + Refresh]`
- **API Prefix & OpenAPI:** `[e.g., /api, @nestjs/swagger -> openapi.json via pnpm openapi:export]`
- **Testing:** `[e.g., Vitest / Jest unit (*.spec.ts) + Supertest e2e (test/*.e2e-spec.ts)]`
- **Verify Command:** `[e.g., pnpm check — if empty, inspect package.json]`
- **Fallback when unconfigured:** If any field still contains `[e.g., ...]`, inspect `package.json`, `tsconfig.json`, `nest-cli.json`, `src/main.ts`/`src/app.setup.ts`, `docs/api-contract-standards.md` (`Chế độ Client`), ORM schema/config, and `src/common/` to infer repo conventions before acting (or report missing source files cleanly if no NestJS codebase exists yet). Confirm ambiguous DB/ORM, Auth, or `Chế độ Client` (`vite-template` vs `external-client`) rules during planning (or before coding if `auto` is unresolved); never invent business invariants. Populate Section 0 and `Chế độ Client` once confirmed.

## 1. Scope & Precedence
- **Apply when:** Bootstrapping NestJS infrastructure, authoring modules/controllers/services/repositories, DTO validation, Swagger/OpenAPI schemas, DB migrations/queries, auth guards, or backend tests.
- **When to Plan vs. Execute Directly:**
  - **Execute directly (skip planning STOP)** for clear 1–3 file bugfixes, pure helper/mapper functions, isolated DTO/Swagger additions, or explicit action intent (`"làm thẳng"`, `"làm luôn"`, `"skip plan"`, `"go straight"`). All technical rules below still apply.
  - **Plan first + STOP for approval** when creating a new multi-file module/feature, bootstrapping NestJS, changing `main.ts` / global pipes / filters / CORS / guards, modifying DB schema/migrations, or when specs/contracts are ambiguous.
- **Precedence (`superpowers`, `modern-web-guidance`):**
  1. **Project rules & `docs/api-contract-standards.md` first:** Keep every endpoint, status code, error shape, query parameter, and OpenAPI schema aligned with `docs/api-contract-standards.md` (honoring `Chế độ Client` and any documented `Override (Client ngoài)`).
  2. **`superpowers`:** When invoking `/build-endpoint`, `/sync-contract`, or `/be-review` for a single clear module/endpoint (or explicit bootstrap), use only the concise 4-item plan in Section 6 — do NOT invoke `superpowers:brainstorming` spec docs. Reserve `superpowers` (`brainstorming`, `writing-plans`, `test-driven-development`, `systematic-debugging`) for multi-module product/schema ambiguity, complex state machines/concurrency, or non-trivial backend debugging (apply TDD when a test runner exists in Section 0 or `package.json`).
  3. **Skip `modern-web-guidance`:** NEVER trigger `modern-web-guidance` for NestJS backend work (API routes, DTOs, SQL, ORMs, auth).

## 2. Architecture, Bootstrap Invariants & Config Safety
- **Package & config safety:** NEVER install new packages, run remote scaffolding CLIs (`nest new`/`npx`/`pnpm dlx`/`yarn dlx`/`bunx`), or modify `tsconfig.json`/`nest-cli.json`/ORM/lint configs unless explicitly requested (except explicitly requested bootstrap). NEVER hand-edit generated files (`@prisma/client` generated artifacts or `openapi.json`).
- **Bootstrap invariants (when initializing NestJS):**
  - Populate Section 0 `Repo Config` after scaffolding (and update `Chế độ Client` in `docs/api-contract-standards.md` once confirmed).
  - Validate environment variables on boot with a strict schema (fail fast on missing DB URL, JWT secrets, or `CORS_ORIGIN`). Never hardcode secrets or fallback to weak default signing keys.
  - Extract a shared app-setup helper (e.g., `configureApp(app)` in `src/app.setup.ts`, or `APP_PIPE`/`APP_FILTER`/`APP_GUARD` + shared prefix/Swagger setup) called by `src/main.ts`, `openapi:export`, and `test/*.e2e-spec.ts` so runtime, exported OpenAPI paths, and E2E tests share identical behavior: global API prefix (`/api`, unless overridden in `docs/api-contract-standards.md`), `ValidationPipe({ whitelist: true, transform: true, errorHttpStatusCode: 422, exceptionFactory })` (NEVER enable global `transformOptions.enableImplicitConversion: true` or `@Type(() => Boolean)` — `"false"` silently coerces to `true`; coerce optional numeric query params like `page`/`limit` inside a single `@Transform` mapping `""` → `undefined` instead of stacking `@Type(() => Number)`, because `class-transformer` runs `@Type` before `@Transform` and turns `""` into `0`, and use explicit `@Transform` for booleans/arrays) emitting field-keyed `422` errors per `docs/api-contract-standards.md`, global HTTP/Prisma/ORM exception filter emitting `{ statusCode, code, message }` without leaking stack traces or SQL (MUST preserve `errors` on `422` validation exceptions from `ValidationPipe`), CORS from `CORS_ORIGIN` env for browser clients (`credentials: true` when cookie auth, `exposedHeaders: ['Content-Disposition']` for downloads; restrict/omit permissive CORS on Mobile-only or server-to-server APIs), `helmet()`, and `app.enableShutdownHooks()` (in `main.ts`).
  - Configure `@nestjs/swagger` (do NOT add `.addServer('/api')` in `DocumentBuilder` when `setGlobalPrefix('api')` is kept in paths, avoiding `/api/api/...`) + an offline `openapi:export` script compiled with `tsc` or SWC (NOT `tsx`/`esbuild`, which strips `emitDecoratorMetadata`; reuse the shared prefix/app setup so `openapi.json` keeps `/api/...` paths), use `unplugin-swc` + `@swc/core` if running NestJS under Vitest and `import type` for `"express"` types under `pnpm` strictness, and ignore `.worktrees/` and `.handoff/` in `.gitignore`, lint/format configs, `tsconfig.json`, and test runner config (Vitest `exclude` / Jest `testPathIgnorePatterns`).
- **Module layout & layering:**
  - App-wide shared: `src/config/`, `src/common/` (filters, pipes, guards, decorators, pagination/error helpers), `src/database/` (or `src/prisma/`).
  - Domain modules (`src/modules/<domain>/`): `<domain>.module.ts`, `<domain>.controller.ts`, `<domain>.service.ts`, optional `<domain>.repository.ts` (for complex queries), `dto/` (request + Swagger response DTOs), and colocated tests (`*.spec.ts`). Avoid circular module dependencies (`forwardRef` only as a last resort).

## 3. API Contract, DTOs, `422` & OpenAPI
- **Thin controllers & route order:** Declare static routes (`export`, `options`, `me`) BEFORE parametric routes (`:id`) so Express/Fastify never mistakes literal segments for `:id`. Keep controllers thin: route declaration, auth/role metadata, `@HttpCode`, and Swagger decorators, then delegate to services. NEVER place ORM calls, transactions, or business branching in controllers.
- **Explicit DTOs & Response safety:** Validate 100% of params (`ParseUUIDPipe`/`ParseIntPipe`/DTO), query, and body inputs using `class-validator` + `@nestjs/swagger` (`@ApiProperty` / `@ApiPropertyOptional`), and return explicit Swagger response DTOs (`@ApiOkResponse`, `@ApiCreatedResponse`, `@ApiNoContentResponse`). NEVER return raw ORM entities containing sensitive fields (`passwordHash`, refresh tokens, internal flags).
- **Contract compliance (`docs/api-contract-standards.md` — defaults unless overridden by `external-client`):**
  - **422 errors:** Flatten `ValidationError[]` recursively to dot-separated JSON property paths (`customerName`, `items.0.quantity`, array-level key `items`) so clients (and `vite-template` RHF `FieldPath` / `errors.<array>.root`) map cleanly.
  - **Lists & lookups:** Support 1-based `page` + server-capped `limit` (e.g., `<= 100`) returning `{ items, total, page, limit }`; normalize `""` → `undefined` and coerce single-or-array query params via `@Transform` + `@IsEnum(..., { each: true })`; validate filter dates strictly as real calendar `YYYY-MM-DD` dates (with `dateFrom <= dateTo`) and convert with explicit timezone bounds in queries; serialize timestamps as ISO-8601 UTC. Hydrate reference objects (`{ id, name/label }`) in detail responses so Edit-mode Async Comboboxes/selectors display labels immediately.
  - **Mutations & files:** Return `204 No Content` (`@HttpCode(HttpStatus.NO_CONTENT)`) on `DELETE` and `POST /auth/logout`; explicitly set `@HttpCode(HttpStatus.OK)` on non-creating `POST` actions (`auth/login`, `auth/refresh`, state transitions — NestJS defaults `@Post()` to `201`); return updated entity on `PATCH`/`PUT` when clients benefit from cache seeding; parse nested JSON fields in `multipart/form-data` safely (`422` on malformed JSON instead of `500 SyntaxError`) alongside `ParseFilePipe` MIME/size/count checks; stream exports via `StreamableFile` + `Content-Disposition` (with JSON error payloads on 4xx/5xx so client `Blob`/stream error decoding works).
  - Regenerate `openapi.json` whenever routes or DTO contracts change.

## 4. Database, Transactions, Concurrency & Security
- **Queries & N+1:** Use explicit `select`/projections, ALWAYS bound collection queries (`take`/`limit` cap), batch relations (`include` / `IN` query / lookup `Map`) instead of querying inside loops, and index foreign keys, filter/sort columns, and soft-delete predicates (`deletedAt`).
- **SQL & sort safety:** Parameterize all DB queries; validate `sortBy` against an explicit DTO allowlist/enum mapped to safe column keys (never pass raw client strings into `orderBy` or SQL).
- **Transactions & concurrency:** Wrap multi-table writes, stock/balance adjustments, and state transitions in atomic DB transactions (`$transaction` / `QueryRunner`). Guard invariants atomically (conditional `UPDATE ... WHERE stock >= qty` or optimistic version check) instead of read-check-then-write TOCTOU races.
- **Auth, RBAC & IDOR:** Enforce default-deny via global `AuthGuard` with explicit `@Public()` opt-in on public endpoints only (e.g., `auth/login`, `auth/refresh`, and `auth/logout` if revoking via cookie after access-token expiry). Verify role permissions AND record-level ownership/tenant isolation (`where: { id, organizationId/userId }`) in services/queries — NEVER trust `userId` or `role` sent from client body/query. Hash passwords with Argon2/bcrypt and never log secrets, tokens, or PII.

## 5. TypeScript, Testing & Diff Scope
- **Strict TS:** NEVER use `any`, silencing `as`, `@ts-ignore`/disable comments without justification, or unhandled floating promises (`await` or `void`). Never leave `.only` or `.skip` in tests.
- **Testing (when a test runner is configured):**
  - Unit tests (`*.spec.ts`): cover service invariants, state transitions, transaction rollbacks, `422` validation formatting, DTO `@Transform` edge cases, and auth/ownership guards.
  - E2E tests (`test/*.e2e-spec.ts`): verify real HTTP status codes (`200`/`201`/`204`/`401`/`403`/`404`/`422`), `422` error payload shape, DB persistence, and Swagger/OpenAPI boot using isolated test databases/cleanups.
- **Minimal diff:** NEVER refactor or reformat unrelated modules.

## 6. Workflow, `.handoff/` & Verification Gate
- **Planning step (when Section 1 requires a plan):** Present a concise 4-item plan, then STOP and wait for confirmation:
  1. **Reuse & Create:** Existing modules/DTOs/pipes/guards to reuse vs. new files/migrations to create.
  2. **File Scope:** Exact files to create/modify.
  3. **API Contract, DB & Auth Architecture:** Endpoints, HTTP status/`422`/OpenAPI shape, schema/transaction boundaries, and Auth/RBAC/ownership rules.
  4. **Assumptions / Open Questions:** Missing business rules, unconfigured Section 0 targets, or contract decisions needing confirmation.
- **Session handoff state (`.handoff/`):** Skip for small 1–3 file fixes, `"làm thẳng"` tweaks, `/be-review`, or large `superpowers:writing-plans` tasks where a `docs/superpowers/plans/` checklist already tracks execution. For planned multi-step work, ensure `.handoff/` is git-ignored before creating `.handoff/<module>.md` (tracking skill, branch, contract/schema summary, approved decisions, and `- [ ]` checklist); update progress as steps finish and remove once verified. When resuming, read `.handoff/<module>.md` alongside `git status`/`git diff` first.
- **Verification gate (MANDATORY before reporting done):**
  - If routes or DTO contracts changed and an `openapi:export` script exists, regenerate and verify `openapi.json` builds cleanly without manual edits first.
  - Run `Verify Command` (or `tsc --noEmit` + lint/format check) and relevant unit/e2e tests after final edits (including regenerated `openapi.json`). Report only observed tool output after the final edit.
