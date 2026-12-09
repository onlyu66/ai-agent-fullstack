---
name: sync-contract
description: Use when exporting or updating openapi.json from NestJS Swagger, checking DTO parity with api-contract-standards.md, and generating a handoff summary or API changelog for paired Vite frontends or external clients (Next.js, Mobile, third-party).
---

# Skill: Sync OpenAPI Contract for Clients

Follow `.agents/rules/backend.md` and `docs/api-contract-standards.md`.

## Inputs (from user prompt)
- **Target scope (optional):** Specific module(s)/endpoints recently added or updated, or full API contract sync.
- **Action:** Validate Swagger/DTO parity against `Chế độ Client` (`vite-template` vs `external-client`), export `openapi.json`, and prepare handoff notes for a paired Vite frontend (`/connect-api` / `/build-feature`) or an OpenAPI changelog for non-Vite/external clients (Next.js, Mobile, third-party).

## Steps

1. **Inspect Controllers, DTOs & Contract Standards**
   - Read `docs/api-contract-standards.md` (`Chế độ Client` and any `Override (Client ngoài)`; if `Chế độ Client` is `auto` and confirmed by the prompt, update `docs/api-contract-standards.md` once so future sessions inherit it), target `*.controller.ts`, `dto/*.ts`, and global `src/main.ts` / `src/app.setup.ts` (`configureApp`) / `src/common/` (`ValidationPipe` `422` factory, exception filter, CORS config).
   - Audit Swagger coverage against `docs/api-contract-standards.md` (applying default rules for `vite-template`, or respecting documented `Override (Client ngoài)` when `external-client`):
     - Every endpoint declares `@ApiTags`, explicit request/query/param DTOs, and explicit response DTOs (`@ApiOkResponse`, `@ApiCreatedResponse`, `@ApiNoContentResponse` — no untyped `Object`/`any` schemas or leaked sensitive entity columns).
     - `DELETE` and `POST /auth/logout` endpoints return `204 No Content` (`@HttpCode(HttpStatus.NO_CONTENT)`); non-creating `POST` actions (`auth/login`, `auth/refresh`, state transitions) explicitly declare `200 OK` (`@HttpCode(HttpStatus.OK)`) instead of NestJS's default `201`.
     - List endpoints declare `{ items, total, page, limit }` and accept 1-based `page`, bounded `limit`, array `@Transform` filters, allowlisted `sortBy`, and `YYYY-MM-DD` date filters.
     - Form endpoints document/use `422` field-keyed `{ statusCode: 422, message, errors }` matching camelCase JSON payload keys.
     - Export endpoints document binary response + JSON error responses and CORS exposes `Content-Disposition` (for browser clients).
     - OpenAPI paths do not double-prefix `/api/api/...` (ensure `DocumentBuilder` does not set `.addServer('/api')` while `setGlobalPrefix('api')` already prefixes paths).
   - Flag any contract mismatches before exporting (fix DTO/Swagger gaps if requested or in scope, otherwise list them as blockers).

2. **Regenerate `openapi.json`**
   - Run the repo's configured OpenAPI export command (e.g., `pnpm openapi:export`) so `openapi.json` is regenerated directly from NestJS Swagger decorators. NEVER hand-edit `openapi.json`.
   - Inspect `git diff openapi.json` (if in Git) to summarize added, modified, or breaking endpoint/schema changes (renamed fields, changed enum values, required/optional shifts).

3. **Run Verification & Output Client Handoff Brief**
   - Run Section 6 `Verify Command` (`tsc --noEmit`, lint/check) to confirm Swagger/DTO changes compile cleanly.
   - Output a concise **Handoff / Changelog Brief** matching `Chế độ Client` in `docs/api-contract-standards.md` (or the target client named in the prompt):
     - **If `vite-template` (paired Vite/React repo):** Ready to paste into `/connect-api` or `/build-feature` — include `openapi.json` export location (and reminder to commit synced generated types/snapshot in the FE repo so FE CI builds independently without mounting the BE repo), changed/new endpoints, `422` keys, `multipart`/`Blob`/auth notes, and breaking changes.
     - **If `external-client` (Next.js, Mobile RN/Flutter, or external FE team):** Output a framework-agnostic **OpenAPI Changelog & Integration Brief** — `openapi.json` / Swagger location, auth mode (`Bearer` vs `Cookie`), pagination/filter contract, request/response & error envelope highlights, `multipart`/download headers (or signed URLs), and breaking changes (without assuming `/connect-api`, RHF, or Vite proxy).
