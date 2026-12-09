# Hướng dẫn vận hành Backend (NestJS) với `.agents/`

Tài liệu này hướng dẫn cách vận hành hệ thống **1 Rule + 3 Skills** trong `.agents/` của repo Backend (`<backend-repo>`, đổi tên từ template `nest-api` theo dự án thật) trên **Antigravity**. Hỗ trợ cả **làm Fullstack với Vite/React template (`vite-template`)** lẫn **làm Backend độc lập cho Next.js, Mobile (RN/Flutter) hoặc team FE ngoài (`external-client`)**.

---

## 1. Kiến trúc `.agents/` trong repo Backend

```text
<backend-repo>/
├── .agents/
│   ├── rules/
│   │   └── backend.md                 # Luật nền NestJS (trigger: always_on)
│   └── skills/
│       ├── build-endpoint/SKILL.md    # Xây module/endpoint mới + DTO/Swagger/Test
│       ├── sync-contract/SKILL.md     # Kiểm chuẩn contract, xuất openapi.json & bàn giao Client
│       └── be-review/SKILL.md         # Audit diff trước PR (+ /be-review fix)
└── docs/
    ├── api-contract-standards.md      # Hồ sơ & chuẩn hợp đồng API (vite-template / external-client)
    └── backend-workflow-guide.md      # Tài liệu này
```

> [!IMPORTANT]
> **Mở riêng workspace cho repo Backend:** Khi làm backend trên Antigravity, hãy mở một cửa sổ riêng trỏ thẳng vào thư mục gốc của `<backend-repo>/` (không mở ở thư mục cha chứa cả BE và FE) để `backend.md` tự nạp sạch sẽ qua `trigger: always_on`, không bị lẫn rule từ repo khác hoặc context chéo.

---

## 2. Thiết lập ban đầu khi Bootstrap NestJS (Làm 1 lần)

### Bước 2.1: Smoke check phiên chat mới
Mở một cuộc trò chuyện mới trong workspace `<backend-repo>/` và kiểm tra:
1. Gõ `/` trong khung chat → thấy đủ **3 lệnh**: `/build-endpoint`, `/sync-contract`, `/be-review`.
2. [`.agents/rules/backend.md`](../.agents/rules/backend.md) có `trigger: always_on` nên sẽ tự nạp ở mọi lượt chat.

### Bước 2.2: Các bất biến hạ tầng cần dựng ngay khi khởi tạo NestJS
Khi bạn yêu cầu AI bootstrap NestJS trong `<backend-repo>/`, hãy chốt 3 thông số (**Package manager**, **DB/ORM**, **Auth mode & `Chế độ Client`**) và đảm bảo AI dựng đúng các nền tảng ở Section 2 của `backend.md`:
1. **Env validation ngay lúc khởi động:** Fail-fast nếu thiếu DB URL, JWT secret hoặc `CORS_ORIGIN` (nếu phục vụ browser client).
2. **Global `ValidationPipe` trả `422` theo từng field (dùng chung qua `configureApp(app)`):** Tách cấu hình dùng chung (`configureApp(app)` hoặc `APP_*` providers + helper prefix) cho cả `src/main.ts`, `openapi:export` và `test/*.e2e-spec.ts` để runtime, OpenAPI và E2E luôn khớp nhau. Cấu hình `errorHttpStatusCode: 422` và `exceptionFactory` đệ quy `ValidationError[]` thành object map đường dẫn (`"customerName"`, `"items.0.quantity"`, `"items"`), **tắt `enableImplicitConversion: true`**, không dùng `@Type(() => Boolean)` (tránh `"false"` bị ép thành `true`), và **parse số nguyên query `page`/`limit` trong một `@Transform` duy nhất** map `"" -> undefined` thay vì gắn `@Type(() => Number)` (vì `class-transformer` chạy `@Type` trước `@Transform`, biến `""` thành `0`), đồng thời Global Exception Filter phải **giữ nguyên `errors` cho lỗi `422`**, khớp hoàn toàn với [`api-contract-standards.md`](./api-contract-standards.md) (trừ khi `external-client` có `Override` riêng).
3. **CORS chuẩn cho Browser Client + `.worktrees/`:** Với Web/Vite/Next.js browser calls, đọc danh sách origin từ `CORS_ORIGIN`, bật `credentials: true` (nếu dùng cookie auth) và **`exposedHeaders: ['Content-Disposition']`** để tải file CSV/PDF đọc được tên file. *(Nếu API thuần Mobile `Bearer` hoặc server-to-server, không bật CORS rộng mở `*` kèm `credentials: true`.)*
4. **Swagger + Script xuất `openapi.json` offline:** Cấu hình `@nestjs/swagger` và script `openapi:export` chạy bằng JS biên dịch từ `tsc` hoặc SWC (tránh `tsx`/`esbuild` vì làm mất `emitDecoratorMetadata`; gọi chung `configureApp(app)` / prefix `/api` để path giữ nguyên `/api/...`, không thêm `.addServer('/api')`), dùng `import type` cho type `"express"` dưới `pnpm` và `unplugin-swc` + `@swc/core` nếu chạy Vitest, ghi `openapi.json` ở gốc `<backend-repo>/` (để client chạy codegen lấy type mà không cần boot production DB).
5. **Điền Section 0 (`Repo Config`)** trong [`.agents/rules/backend.md`](../.agents/rules/backend.md), chốt (hoặc để `auto` AI tự lưu) **`Chế độ Client`** trong [`api-contract-standards.md`](./api-contract-standards.md), và đảm bảo `.worktrees/` + `.handoff/` được chặn trong `.gitignore`, lint/format config, `tsconfig.json` và cấu hình `Vitest`/`Jest` (`exclude` / `testPathIgnorePatterns`).

*(Lưu ý: Plugin `modern-web-guidance` không áp dụng cho backend; khi thiết kế module phức tạp hoặc luồng nhiều bảng/concurrency, hãy tận dụng bộ `superpowers` như brainstorming/TDD song song với `backend.md`.)*

---

## 3. Luồng phát triển chuẩn từ Backend sang các Client

```mermaid
flowchart TD
    BE1["Cửa sổ Backend: /build-endpoint"] --> DB["Schema + DTO (Swagger + 422) + Service Transaction + Tests"]
    DB --> Sync["/sync-contract → Xuất openapi.json + Brief theo Chế độ Client"]
    Sync --> ReviewBE["Chat mới: /be-review → Push PR Backend"]
    Sync -->|"vite-template"| FE1["Cửa sổ Vite FE: Sync OpenAPI codegen"]
    FE1 --> FE2["/connect-api hoặc /build-feature"]
    FE2 --> ReviewFE["Chat mới: /fe-review → Push PR Frontend"]
    Sync -->|"external-client"| Ext["Next.js / Mobile / Client ngoài: Dùng openapi.json + Changelog"]
```

---

## 4. Cẩm nang dùng 3 Skill kèm mẫu Prompt

### 4.1. `/build-endpoint` — Xây Module / API mới
```text
/build-endpoint
- Module: src/modules/receipts/
- Endpoints:
  - GET /api/receipts (phân trang 1-based, filter q, statuses[], dateFrom, dateTo YYYY-MM-DD, sortBy)
  - POST /api/receipts (tạo phiếu nhập gồm nhiều dòng items[], trừ/cộng tồn kho trong transaction)
  - GET /api/receipts/export (xuất CSV kèm Content-Disposition; khai báo trước :id trong Controller)
  - GET /api/receipts/:id (trả kèm supplier { id, name } và items[].product { id, name, sku })
  - DELETE /api/receipts/:id (204 No Content, chỉ xóa phiếu trạng thái draft)
- Auth & Ownership: Yêu cầu đăng nhập, chỉ user thuộc cùng organizationId mới xem/sửa/xóa được.
```

### 4.2. `/sync-contract` — Kiểm chuẩn Contract, Xuất `openapi.json` & Bàn giao Client
Dùng sau khi hoàn thiện endpoint hoặc sửa DTO để bảo đảm `openapi.json` khớp [`api-contract-standards.md`](./api-contract-standards.md) và xuất tóm tắt phù hợp cho từng loại client:

*Mẫu 1 — Bàn giao cho repo Vite template (`vite-template`):*
```text
/sync-contract
Kiểm tra toàn bộ module receipts theo docs/api-contract-standards.md, xuất lại openapi.json và viết tóm tắt bàn giao cho repo Vite Frontend.
```

*Mẫu 2 — Xuất Changelog cho Next.js / Mobile / Client ngoài (`external-client`):*
```text
/sync-contract
Kiểm tra toàn bộ module receipts theo docs/api-contract-standards.md (Chế độ Client: external-client, Mobile dùng Bearer JWT), xuất lại openapi.json và tóm tắt OpenAPI Changelog cho team Mobile/Next.js.
```

### 4.3. `/be-review` — Audit trước khi mở PR
Mở một **phiên chat mới** để AI đóng vai reviewer độc lập kiểm tra các bẫy NestJS/DB/Security (Auth/IDOR, N+1, thiếu transaction, TOCTOU, trả `400` thay vì `422`, thiếu `204`, thiếu `exposedHeaders`, lộ `passwordHash`, `sortBy` không allowlist):
```text
/be-review
Kiểm tra diff hiện tại (hoặc so với nhánh develop) trước khi mở PR.
```
*(Nếu có Blocker an toàn có thể sửa tự động trong diff: `/be-review fix`.)*

---

## 5. Song song hóa (`.worktrees/`) & Bàn giao khi ngắt phiên (`.handoff/`)

### 5.1. Làm nhiều module song song bằng `.worktrees/`
- Đứng tại repo gốc `<backend-repo>/` (đang ở nhánh `develop`), tạo worktree cô lập cho từng module (`.worktrees/` đã được chặn trong `.gitignore`):
  ```bash
  git check-ignore -q .worktrees/ && git check-ignore -q .handoff/ && echo "IGNORED_OK"
  git worktree add .worktrees/<module> -b feat/<module> develop
  cd .worktrees/<module> && pnpm install
  ```
- Mở **1 cửa sổ Antigravity riêng trỏ thẳng vào `<backend-repo>/.worktrees/<module>/`**, chạy ở port/DB test riêng nếu cần chạy song song, audit bằng `/be-review` trước khi mở PR vào `develop`, và dọn worktree sau khi merge (`git worktree remove .worktrees/<module>`).
- **Nếu gặp conflict ở `openapi.json` khi kéo `develop` hoặc merge nhánh BE song song:** tuyệt đối không sửa tay `openapi.json` — hãy merge xong controllers/DTOs rồi chạy:
  ```bash
  git checkout --ours openapi.json
  pnpm openapi:export
  pnpm check                  # Chạy Verify Command ở Section 0
  git add openapi.json
  git commit -m "chore: merge develop and regenerate openapi.json"
  ```

### 5.2. Lưu tiến độ & bàn giao khi ngắt phiên (`.handoff/`)
- Với các tác vụ có Plan dài (bỏ qua cho sửa nhỏ 1–3 file, `"làm thẳng"`, `/be-review`, hoặc `superpowers:writing-plans`), ngay khi bạn duyệt Plan, AI tự lưu checklist vào `.handoff/<module>.md` (đã có trong `.gitignore`).
- Khi hết token / đổi tài khoản / mở lại máy, mở cửa sổ tại đúng `<backend-repo>/` (hoặc `.worktrees/<module>/`) và nhắn:
  ```text
  Đọc .handoff/<module>.md, kiểm tra git status và git diff rồi làm tiếp các mục [ ] còn lại theo đúng rule/skill đang ghi trong file.
  ```
