# Backend Template (NestJS)

Repository template Backend NestJS độc lập (đổi tên thư mục/repo theo tên dự án thật của bạn khi sử dụng, ví dụ `<backend-repo>`), có thể làm việc song song với repo Frontend `<frontend-repo>`.

## Mở workspace đúng cách trong Antigravity
- Mở thư mục `<backend-repo>/` bằng một cửa sổ Antigravity riêng (không mở ở thư mục cha chứa cả BE và FE) để hệ thống tự nạp [`.agents/rules/backend.md`](.agents/rules/backend.md) (`trigger: always_on`) và 3 skill `/build-endpoint`, `/sync-contract`, `/be-review`.
- Không trộn rules Backend và Frontend trong cùng một workspace root để tránh nhiễu context của nhau.

## Cấu trúc hiện có
- [`.agents/rules/backend.md`](.agents/rules/backend.md): Rule nền cho NestJS, DTO/Swagger, chuẩn `422`, Database/Transaction, Bảo mật/RBAC và Verification gate.
- `.agents/skills/`:
  - [`/build-endpoint`](.agents/skills/build-endpoint/SKILL.md): Xây module/API mới theo spec + chuẩn OpenAPI & tests.
  - [`/sync-contract`](.agents/skills/sync-contract/SKILL.md): Xuất `openapi.json`, kiểm chuẩn contract và tạo bản bàn giao cho repo Frontend (khớp với `Chế độ Contract = nestjs-standard`).
  - [`/be-review`](.agents/skills/be-review/SKILL.md): Audit diff trước PR (mặc định read-only, hỗ trợ `/be-review fix`).
- [`docs/api-contract-standards.md`](docs/api-contract-standards.md): Chuẩn hợp đồng API dùng chung giữa Backend (`NestJS`) và Frontend (`Vite/React`).
- [`docs/backend-workflow-guide.md`](docs/backend-workflow-guide.md): Hướng dẫn vận hành đầy đủ từ bootstrap đến nối sang Frontend.
- [`.gitignore`](.gitignore): Chặn sẵn `node_modules/`, `dist/`, `.env`, `.handoff/`, `.worktrees/` và `*.tsbuildinfo`.

## Bước tiếp theo khi sẵn sàng code
Chốt **Package manager (`pnpm`/`npm`)**, **DB & ORM (`PostgreSQL + Prisma` / `TypeORM`)**, và **cơ chế Auth (`HttpOnly cookie` / `Bearer JWT`)**, sau đó yêu cầu AI bootstrap NestJS và cập nhật Section 0 trong [`.agents/rules/backend.md`](.agents/rules/backend.md).
