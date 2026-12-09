---
name: sync-contract
description: Use when exporting or updating openapi.json from NestJS Swagger, checking DTO parity with api-contract-standards.md, and generating a handoff summary for the sibling frontend repo.
---

# Skill: Sync OpenAPI Contract for Frontend

Follow `.agents/rules/backend.md` and `docs/api-contract-standards.md`.

## Inputs (from user prompt)
- **Target scope (optional):** Specific module(s)/endpoints recently added or updated, or full API contract sync.
- **Action:** Validate Swagger/DTO parity, export `openapi.json`, and prepare handoff notes for the sibling frontend repo (`/connect-api` or `/build-feature`).

## Steps

1. **Inspect Controllers, DTOs & Contract Standards**
   - Read target `*.controller.ts`, `dto/*.ts`, and global `src/main.ts` / `src/app.setup.ts` (`configureApp`) / `src/common/` (`ValidationPipe` `422` factory, exception filter, CORS config).
   - Audit Swagger coverage against `docs/api-contract-standards.md`:
     - Every endpoint declares `@ApiTags`, explicit request/query/param DTOs, and explicit response DTOs (`@ApiOkResponse`, `@ApiCreatedResponse`, `@ApiNoContentResponse` — no untyped `Object`/`any` schemas or leaked sensitive entity columns).
     - `DELETE` and `POST /auth/logout` endpoints return `204 No Content` (`@HttpCode(HttpStatus.NO_CONTENT)`); non-creating `POST` actions (`auth/login`, `auth/refresh`, state transitions) explicitly declare `200 OK` (`@HttpCode(HttpStatus.OK)`) instead of NestJS's default `201`.
     - List endpoints declare `{ items, total, page, limit }` and accept 1-based `page`, bounded `limit`, array `@Transform` filters, allowlisted `sortBy`, and `YYYY-MM-DD` date filters.
     - Form endpoints document/use `422` field-keyed `{ statusCode: 422, message, errors }` matching camelCase JSON payload keys.
     - Export endpoints document binary response + JSON error responses and CORS exposes `Content-Disposition`.
     - OpenAPI paths do not double-prefix `/api/api/...` (ensure `DocumentBuilder` does not set `.addServer('/api')` while `setGlobalPrefix('api')` already prefixes paths).
   - Flag any contract mismatches before exporting (fix DTO/Swagger gaps if requested or in scope, otherwise list them as blockers).

2. **Regenerate `openapi.json`**
   - Run the repo's configured OpenAPI export command (e.g., `pnpm openapi:export`) so `openapi.json` is regenerated directly from NestJS Swagger decorators. NEVER hand-edit `openapi.json`.
   - Inspect `git diff openapi.json` (if in Git) to summarize added, modified, or breaking endpoint/schema changes (renamed fields, changed enum values, required/optional shifts).

3. **Run Verification & Output Frontend Handoff Brief**
   - Run Section 6 `Verify Command` (`tsc --noEmit`, lint/check) to confirm Swagger/DTO changes compile cleanly.
   - Output a concise **Handoff Summary** ready to paste into a new chat in the frontend repo (`/connect-api` or `/build-feature`):
     - Export location of `openapi.json` (and reminder to commit synced generated types/snapshot in the frontend repo so FE CI and sandbox build independently without requiring the backend repo mounted).
     - Changed/new endpoints (method, path, query params, request/response highlights, `422` keys, `multipart`/`Blob`/auth notes).
     - Any breaking changes or contract warnings.
