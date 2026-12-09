---
name: build-endpoint
description: Use when building a new NestJS module, CRUD resource, auth endpoints, file upload/export endpoint, or business API from specs.
---

# Skill: Build NestJS Module & API Endpoints

Follow all invariants, security rules, and verification gates in `.agents/rules/backend.md` (Sections 0–6) and `docs/api-contract-standards.md`.

## Inputs (from user prompt)
- **Target module/domain:** Module folder (`src/modules/<domain>/`) and endpoints/routes needed.
- **Business spec & invariants:** Validation rules, state transitions, atomic calculations/stock checks, and soft-delete or audit expectations.
- **Auth & ownership rules:** Public vs. authenticated, required roles/permissions, and tenant/user ownership scope.
- **Mode:** Follows Section 1 plan vs. execute-directly rules in `.agents/rules/backend.md`.

## Steps

1. **Inspect Existing Codebase, Schema & Contract**
   - Skip `modern-web-guidance` (backend API/DB work only).
   - Inspect existing `src/main.ts` / `src/app.setup.ts`, `src/common/` (`422` `ValidationPipe`, exception filters, auth guards, pagination helpers), ORM schema/migrations, neighboring modules, `docs/api-contract-standards.md` (check `Chế độ Client`: `vite-template` vs `external-client` vs `auto` and any `Override (Client ngoài)`), and `openapi.json` (if present).
   - Verify critical business rules, auth/ownership boundaries, and contract details (pagination, upload mode, `422`/error keys, error codes — applying `vite-template` defaults when selected, or checking `external-client` overrides); if critical rules remain ambiguous, **STOP and ask** before coding (even when executing directly). Once `Chế độ Client` (and any `external-client` overrides) is confirmed from `auto`, update `docs/api-contract-standards.md` so future sessions inherit it without re-asking.

2. **Plan & Confirm (if required by Section 1 of `.agents/rules/backend.md`)**
   - Present the concise 4-item plan per Section 6 (reused vs. new files/migrations, file scope, API contract + DB transactions + Auth/IDOR rules, and open questions — do NOT invoke `superpowers:brainstorming` spec docs for a single module).
   - **STOP and wait for user approval** before creating or editing files.

3. **Implement Schema, DTOs & Swagger Contract**
   - Update ORM schema/migrations cleanly if new tables/columns/indexes are required (index foreign keys, filter/sort columns, and `deletedAt`).
   - Create Request, Query, Param, and explicit Response DTOs under `dto/` with `class-validator` + `@nestjs/swagger` (`@ApiProperty` / `@ApiPropertyOptional`):
     - Use `@Transform` to trim strings, coerce optional integers like `page`/`limit` inside a single `@Transform` helper mapping `""` → `undefined` (do NOT combine with `@Type(() => Number)`, because `class-transformer` applies `@Type` before `@Transform` and turns `""` into `0`), parse booleans explicitly (`'true'`/`'false'`, NEVER `@Type(() => Boolean)`), and coerce single-or-array query filters cleanly (`?statuses=a` and `?statuses=a&statuses=b`) without relying on global `enableImplicitConversion`.
     - Validate `page >= 1`, bound `limit` (e.g., max `100`), allowlist `sortBy` enum keys, and validate date filters as real calendar `YYYY-MM-DD` dates (not regex alone) with `dateFrom <= dateTo`.
     - Include nested/array DTOs so global `ValidationPipe` generates exact `422` field paths (`items.0.quantity`, `items`).
     - Exclude sensitive fields from Response DTOs and hydrate `{ id, name/label }` objects needed by Edit-mode Comboboxes/selectors on detail responses (unless `Override (Client ngoài)` specifies otherwise).

4. **Implement Service, Transactions & Security Layer**
   - Keep business invariants, RBAC, and tenant/ownership checks (`where: { id, organizationId/userId }`) inside the service/repository layer — NEVER trust client-supplied `userId` or `role`.
   - Wrap multi-table writes and state/balance transitions in atomic DB transactions; guard stock/version invariants atomically to eliminate TOCTOU race conditions.
   - Avoid N+1 queries (batch `IN` / `include` / lookup `Map`s) and convert `YYYY-MM-DD` date filters with explicit timezone start/end boundaries.

5. **Implement Thin Controller & File/Export Endpoints**
   - Declare static routes (`@Get('export')`, `@Get('options')`, `@Get('me')`) BEFORE parametric routes (`:id`) so literal paths are never shadowed. Bind `@UseGuards`/roles metadata (default deny; `@Public()` only when explicitly intended), `@HttpCode(HttpStatus.NO_CONTENT)` on `DELETE` and `POST /auth/logout`, `@HttpCode(HttpStatus.OK)` on non-creating `POST` actions (`login`, `refresh`, state transitions — NestJS defaults `@Post()` to `201`), and Swagger decorators (`@ApiOkResponse`, `@ApiCreatedResponse`, `@ApiNoContentResponse`).
   - For file uploads: enforce `ParseFilePipe` (MIME allowlist, size limit, max file count) and parse/validate nested multipart JSON fields safely (`422` on malformed JSON instead of `500`).
   - For downloads/exports: return `new StreamableFile(stream, { type, disposition })` (or use `@Res({ passthrough: true })` with `Content-Type` and `Content-Disposition: attachment; filename="..."`, ensuring CORS exposes `Content-Disposition`), and throw structured HTTP exceptions so error responses stay JSON — NEVER inject raw `@Res()` without `passthrough: true`, which bypasses the global exception filter.

6. **Tests, OpenAPI Export & Verification**
   - When tests are configured, write focused unit tests (`.spec.ts`: invariants, rollback/race paths, DTO transforms, guards) and E2E tests (`test/*.e2e-spec.ts`: auth `401`/`403`, `422` field error shape, `200`/`201`/`204`, DB state).
   - Regenerate `openapi.json` via the repo export script (if present) without hand-editing it.
   - Execute Section 6 **Verification gate** in `.agents/rules/backend.md` and report: endpoints implemented, schema/migration changes, `openapi.json` sync status, contract assumptions, and verification results.
