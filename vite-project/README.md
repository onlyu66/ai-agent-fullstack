# Frontend Template (Vite + React)

Repository template Frontend Vite + React + TypeScript (đổi tên thư mục/repo theo tên dự án thật của bạn khi sử dụng, ví dụ `<frontend-repo>`). Có thể dùng **độc lập (chỉ làm FE với team Backend khác)** hoặc **làm Fullstack song song với Backend NestJS template**.

## Mở workspace đúng cách trong Antigravity
- Mở trực tiếp thư mục `<frontend-repo>/` bằng một cửa sổ Antigravity riêng (không mở ở thư mục cha chứa cả BE và FE) để hệ thống tự nạp [`.agents/rules/frontend.md`](.agents/rules/frontend.md) (`trigger: always_on`) và 6 skill.
- Nếu dùng `git worktree` song song trong `.worktrees/<feature>/`, hãy mở cửa sổ Antigravity trỏ thẳng vào từng worktree đó.

## Cấu trúc hiện có
- [`.agents/rules/frontend.md`](.agents/rules/frontend.md): Rule nền cho React/Vite, TanStack Router/Query/Table, React Hook Form + Zod, UI/A11y/Tokens, Testing và Verification gate.
- `.agents/skills/`:
  - [`/figma-screen`](.agents/skills/figma-screen/SKILL.md): Dựng màn hình mới từ Figma (UI + `mock.ts` cô lập).
  - [`/build-feature`](.agents/skills/build-feature/SKILL.md): Dựng tính năng mới từ spec + API (không cần Figma).
  - [`/figma-polish`](.agents/skills/figma-polish/SKILL.md): Tinh chỉnh UI/UX/responsive trên màn hình sẵn có.
  - [`/extract-component`](.agents/skills/extract-component/SKILL.md): Tạo shared UI primitive (`Tier 1`) hoặc tách component nội bộ (`Tier 2`).
  - [`/connect-api`](.agents/skills/connect-api/SKILL.md): Nối API thật (Query/Router/Table/RHF `422`) và dọn `mock.ts`.
  - [`/fe-review`](.agents/skills/fe-review/SKILL.md): Audit diff trước PR (mặc định read-only, hỗ trợ `/fe-review fix`).
- [`docs/api-contract-standards.md`](docs/api-contract-standards.md): Hồ sơ & chuẩn giao tiếp API hỗ trợ cả 2 chế độ (`nestjs-standard` cho Fullstack và `external-be` cho dự án chỉ làm FE).
- [`docs/frontend-workflow-guide.md`](docs/frontend-workflow-guide.md): Hướng dẫn vận hành đầy đủ cả 6 skill kèm mẫu prompt.
- [`docs/parallel-development-guide.md`](docs/parallel-development-guide.md): Hướng dẫn làm nhiều màn hình song song bằng `.worktrees/` hoặc `/teamwork` và chia PR nhỏ.

## Bước tiếp theo khi sẵn sàng code
1. Khởi tạo codebase Vite + React + TypeScript (Tailwind, UI Kit, TanStack Router/Query/Table, RHF + Zod, Oxc) theo các bất biến ở Section 2 của [`.agents/rules/frontend.md`](.agents/rules/frontend.md).
2. Điền **Section 0 (`Repo Config`)** trong [`.agents/rules/frontend.md`](.agents/rules/frontend.md).
3. Chốt **`Chế độ Contract`** trong [`docs/api-contract-standards.md`](docs/api-contract-standards.md) (hoặc để `auto` AI tự lưu sau khi bạn xác nhận ở lượt đầu):
   - **`nestjs-standard`** *(Fullstack cùng Backend NestJS template)*: Tự động áp dụng bộ chuẩn đã khóa (OpenAPI path `/api/...`, `VITE_API_BASE_URL=""` khi dùng Vite proxy hoặc origin thuần).
   - **`external-be`** *(Chỉ làm FE với team BE ngoài)*: Điền URL/file `openapi.json` hoặc các mục `Override (BE ngoài)` theo spec thực tế của team Backend.
