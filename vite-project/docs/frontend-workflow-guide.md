# Hướng dẫn chi tiết quy trình phát triển Frontend với `.agents/`

Tài liệu này tổng hợp đầy đủ cách vận hành hệ thống **1 Rule + 6 Skills** trong thư mục `.agents/` của repo Frontend (`<frontend-repo>`, đổi tên từ template `vite-project` theo dự án thật) trên nền tảng **Antigravity**. Hỗ trợ cả **làm độc lập chỉ FE (`external-be`)** lẫn **làm Fullstack với Backend NestJS (`nestjs-standard`)**.

---

## 1. Kiến trúc hệ thống `.agents/` hiện tại

```text
.agents/
├── rules/
│   └── frontend.md              # Luật nền (trigger: always_on — tự nạp mỗi lượt chat)
└── skills/
    ├── figma-screen/SKILL.md    # Dựng màn hình mới từ Figma (UI + mock.ts cô lập)
    ├── build-feature/SKILL.md   # Dựng tính năng mới từ spec + API (không cần Figma)
    ├── figma-polish/SKILL.md    # Chỉnh giao diện/UX/responsive cho màn hình sẵn có
    ├── extract-component/SKILL.md # Tạo primitive dùng chung hoặc tách component nội bộ
    ├── connect-api/SKILL.md     # Nối API thật (Query/Router/Table/RHF) & xóa mock.ts
    └── fe-review/SKILL.md       # Audit diff/code trước khi tạo PR (+ tùy chọn fix)
```

| Thành phần | Vai trò | File cấu hình |
| :--- | :--- | :--- |
| **Rule nền (`always_on`)** | Định nghĩa stack, thứ tự ưu tiên plugin, cấu trúc thư mục, tiêu chuẩn UI/Data/TS/Test và Verification gate | [`.agents/rules/frontend.md`](../.agents/rules/frontend.md) |
| **Skill dựng UI từ Figma** | Biến thiết kế Figma thành màn hình chạy được với `mock.ts` sẵn sàng bàn giao cho API | [`figma-screen/SKILL.md`](../.agents/skills/figma-screen/SKILL.md) |
| **Skill dựng tính năng không Figma** | Xây màn hình/luồng Auth/CRUD hoàn chỉnh trực tiếp từ yêu cầu nghiệp vụ & API spec | [`build-feature/SKILL.md`](../.agents/skills/build-feature/SKILL.md) |
| **Skill chỉnh sửa UI** | Sửa lệch layout, spacing, token, trạng thái, responsive mà không làm hỏng logic | [`figma-polish/SKILL.md`](../.agents/skills/figma-polish/SKILL.md) |
| **Skill tách component** | Tạo shared UI primitive (`Tier 1`) hoặc tách gọn component trong feature (`Tier 2`) | [`extract-component/SKILL.md`](../.agents/skills/extract-component/SKILL.md) |
| **Skill nối API** | Thay `mock.ts` bằng TanStack Query, Router `loader`/`validateSearch`, Table, RHF `422` | [`connect-api/SKILL.md`](../.agents/skills/connect-api/SKILL.md) |
| **Skill audit trước PR** | Rà lỗi logic, bảo mật, a11y, `routeTree.gen.ts` và chạy verify read-only | [`fe-review/SKILL.md`](../.agents/skills/fe-review/SKILL.md) |

> [!NOTE]
> Hệ thống tự phối hợp thứ tự ưu tiên với các plugin đã cài: **Rule dự án & UI Kit** → **`figma` (`figma-design-to-code` / `figma-implement-motion`)** → **`modern-web-guidance`** (chỉ khi viết pattern HTML/CSS/DOM mới ngoài UI Kit có sẵn) → **`superpowers`** (chỉ dùng brainstorming/plan nặng cho việc nhiều màn hình hoặc mơ hồ ở cấp sản phẩm).

---

## 2. Thiết lập ban đầu trước khi code (Làm 1 lần khi dựng repo)

### Bước 2.1: Kiểm tra phiên chat mới (Smoke Check)
Trước khi code tính năng đầu tiên, hãy mở **1 cuộc trò chuyện mới** trong workspace và kiểm tra:
1. Gõ `/` trong khung nhập liệu → thấy đủ **6 lệnh**: `/figma-screen`, `/build-feature`, `/figma-polish`, `/extract-component`, `/connect-api`, `/fe-review`.
2. [`.agents/rules/frontend.md`](../.agents/rules/frontend.md) đã có `trigger: always_on` nên sẽ tự động áp dụng ở mọi lượt chat mới.

### Bước 2.2: Khởi tạo dự án Vite & Điền Section 0
Khi bạn khởi tạo codebase (`Vite + React + TypeScript + Tailwind + shadcn/ui + TanStack Router/Query/Table + RHF + Zod + Oxc`), hãy bảo AI thực hiện đúng các bất biến hạ tầng đã quy định ở Section 2 của [`.agents/rules/frontend.md`](../.agents/rules/frontend.md):
- Đăng ký `@tanstack/router-plugin/vite` (`autoCodeSplitting: true`, vô hiệu/an toàn khi chạy `VITEST`) **trước** React plugin trong `vite.config.*`.
- Thêm `src/routeTree.gen.ts`, file OpenAPI codegen và `dist/` vào danh sách ignore của `.oxlintrc.json` / `.oxfmtrc.json` (thêm `"**/*.md"` vào `ignorePatterns` của `.oxfmtrc.json` và dùng bản `oxfmt` hiện hành để tránh lỗi quét Markdown; tắt `react/incompatible-library` ở `oxlint` nếu dùng `useReactTable`), đồng thời loại trừ `.worktrees/` và `.handoff/` trong `.gitignore`, lint/format `ignorePatterns`, `tsconfig` (`exclude`) và `Vitest` (`test.exclude`).
- Đặt `staleTime` mặc định khác `0` cho `QueryClient`.
- Kiểm tra `package.json` trước để cấu hình HTTP client trong `src/lib/` theo đúng thư viện sẵn có (`axios` nếu đã cài hoặc bạn yêu cầu khi bootstrap, hoặc wrapper `fetch` chuẩn—tuyệt đối không tự ý cài thêm package) và `Chế độ Contract` ghi ở [`api-contract-standards.md`](./api-contract-standards.md) (`nestjs-standard` cho Fullstack NestJS hoặc `external-be` cho BE ngoài): chú ý **Phương án A** cho prefix `/api` (nếu `openapi.json` đã chứa `/api/...` thì đặt `VITE_API_BASE_URL=""` khi qua Vite proxy hoặc origin thuần để tránh `/api/api/...`), `withCredentials` / `credentials: 'include'`, single-flight refresh `401` bỏ qua `/auth/*`, `204 No Content`, tải `Blob` & đọc lỗi từ `Blob`, `FormData` không ép cứng `Content-Type`, `AbortSignal`/`AbortError`, và chuẩn hóa lỗi validation `422`/`400` *(riêng nếu dùng Axios thì thêm `paramsSerializer: { indexes: null }` để mảng ra `?statuses=a&statuses=b` không dính `[]`, xóa mặc định `application/x-www-form-urlencoded` cho `FormData`, decode lỗi `Blob` trong interceptor và xử lý `axios.isCancel`)*; đồng thời thiết lập script OpenAPI codegen (`openapi:sync`) nếu có `openapi.json` / Swagger URL.
- Nếu dự án bật đa ngôn ngữ, tổ chức gọn trong `src/i18n/` (tách `config.ts`/provider khỏi `locales/<lang>/common.ts`, `errors.ts` ánh xạ theo `code` từ BE, và `<feature>.ts`); kiểm tra `package.json` để dùng thư viện toast sẵn có (`sonner` hoặc thư viện toast của repo + gắn `<Toaster />` ở gốc app cho thông báo thành công/lỗi action, không để form `422` bị toast trùng 2 lần); tách query keys sang `keys.ts` riêng ở từng feature, tách input đặc thù (`PasswordInput`, `NumericInput`...) vào `src/components/ui/` và adapter RHF `useController` vào `src/components/form/`, giữ mỗi file gọn nhẹ (~`<= 200` dòng).
- Nếu cài `Vitest`, đặt script `"test": "vitest run"` (tránh treo ở watch mode).
- **Cập nhật Section 0 (`Repo Config`)** trong [`.agents/rules/frontend.md`](../.agents/rules/frontend.md) thay thế các placeholder `[e.g., ...]` bằng thông số thực tế của dự án (UI Kit, i18n, viewport mục tiêu, testing, lệnh `Verify Command`), đồng thời chốt hoặc để AI tự lưu `Chế độ Contract` trong [`api-contract-standards.md`](./api-contract-standards.md) khi thiết lập `src/lib/`.

---

## 3. Sơ đồ chọn luồng phát triển theo tình huống

```mermaid
flowchart TD
    Start["Bắt đầu công việc Frontend"] --> Type{"Loại công việc là gì?"}

    Type -->|"Tính năng mới có Figma"| FS["Phiên 1: /figma-screen"]
    FS --> CheckUI{"Cần chỉnh UI / QA không?"}
    CheckUI -->|"Có"| FP["/figma-polish (gom QA 1 lượt)"]
    CheckUI -->|"Không"| CheckAPI{"Đã có API chưa?"}
    FP --> CheckAPI
    CheckAPI -->|"Chưa"| WaitAPI["Giữ bản mock.ts sạch / Merge UI trước"]
    CheckAPI -->|"Rồi"| CA["Phiên 2: /connect-api"]

    Type -->|"Tính năng mới không có Figma"| BF["Phiên 1: /build-feature"]
    BF --> PR["Phiên cuối: /fe-review"]

    Type -->|"Tách hoặc tạo component dùng lại"| EC["/extract-component"]
    EC --> PR

    Type -->|"Chỉnh giao diện màn hình sẵn có"| FPOnly["/figma-polish"]
    FPOnly --> PR

    CA --> PR
    PR --> Fix{"Có Blocker an toàn?"}
    Fix -->|"Có"| PRFix["/fe-review fix"]
    Fix -->|"Không"| Done["Sẵn sàng mở PR"]
    PRFix --> Done
```

---

## 4. Luồng chuẩn tối ưu cho chức năng mới có Figma (Từng bước)

### Giai đoạn A — Chuẩn bị Figma (1–2 phút)
1. Lấy link Figma có tham số `?node-id=...` trỏ đúng vào **Frame màn hình hoặc Modal cụ thể** (tránh đưa link cả file lớn nhiều trang).
2. Nếu trên Figma có component dùng chung toàn app mà repo chưa có (ví dụ `StatusBadge`, `DateRangePicker`, `StatCard`), bạn có thể tách trước bằng `/extract-component`, hoặc để `/figma-screen` đề xuất tạo ở bước Plan.

### Giai đoạn B — Phiên chat 1: Dựng UI + Mock với `/figma-screen`
1. Gửi prompt `/figma-screen` kèm Figma URL, thư mục `src/features/<feature>/`, và đường dẫn `src/routes/...`.
2. **Duyệt kỹ bản Plan 4 mục** mà AI dừng lại hỏi trước khi code:
   - Component nào dùng lại từ `src/components/ui/` vs tạo mới.
   - Danh sách file sẽ tạo/sửa.
   - Bố trí trong layout cha (`_app`/`_authenticated`), chiến lược responsive và trạng thái `loading`/`empty`/`error`.
   - Các điểm Figma còn thiếu (mobile, trạng thái lỗi, danh sách trống) để chốt luôn 1 lần.
3. Kết quả bạn nhận được: Màn hình chạy được đầy đủ UI, giữ tách biệt dữ liệu giả ở `mock.ts` và kiểu dữ liệu ở `types.ts`/`schema.ts`.

### Giai đoạn C — Kiểm tra trình duyệt & Tinh chỉnh 1 lượt với `/figma-polish` *(Bỏ qua nếu UI đã đạt)*
1. Chạy app local, tự kiểm tra trên Desktop (`>= 1280px`) và Mobile (`375px`).
2. **Gom toàn bộ lỗi hiển thị thành 1 danh sách QA** (khoảng cách, tràn chữ, cột bảng, modal scroll, độ tương phản) kèm screenshot/Figma URL và chạy `/figma-polish` **1 lần duy nhất** thay vì sửa lắt nhắt nhiều lần.
3. Nếu phát hiện một khối UI vừa làm có thể tái sử dụng cho nhiều feature khác (≥ 2 nơi), chạy `/extract-component` để đưa ra `src/components/`.

### Giai đoạn D — Phiên chat 2 (Mở chat mới): Nối API thật với `/connect-api`
1. **Mở 1 cuộc trò chuyện mới** để ngữ cảnh sạch hoàn toàn.
2. Gửi `/connect-api` kèm: endpoint URLs, method, JSON mẫu request/response, cấu trúc lỗi `422` của backend, và quy tắc phân trang/lọc (server-side hay client-side).
3. AI sẽ tạo/cập nhật `keys.ts`, `queries.ts`, DTO mappers, nối `loader` / `validateSearch` / `useQuery` / `useMutation`, ánh xạ `code` lỗi BE qua `src/i18n/locales/<lang>/errors.ts` (nếu có i18n), giữ nguyên UI đã duyệt và **xóa sạch `mock.ts`**.

### Giai đoạn E — Phiên chat 3 (Mở chat mới): Audit trước PR với `/fe-review`
1. Mở một phiên chat mới đóng vai reviewer độc lập và gõ `/fe-review`.
2. AI sẽ rà toàn bộ diff theo `frontend.md` và các bẫy runtime (Auth/open-redirect, `useFieldArray` `key`, `skipToken` + `isPending`, `routeTree.gen.ts`, rò rỉ `mock.ts`, A11y), đồng thời chạy read-only `tsc`, `oxlint`, `oxfmt --check`, `test`.
3. Nếu còn **Blocker** an toàn có thể sửa tự động, gõ `/fe-review fix` để AI xử lý gọn trong phạm vi diff rồi chạy lại verify trước khi bạn tạo PR.

> [!TIP]
> **Khi nào dùng đường tắt?** Nếu màn hình rất đơn giản, dùng hoàn toàn component có sẵn (`DataTable`, `FormField`) và API đã có sẵn đầy đủ, bạn có thể dùng `/build-feature` (kèm link/ảnh Figma làm tham khảo bố cục) để dựng UI + nối API trong 1 lượt. Nhưng với màn hình phức tạp hoặc cần bám sát từng chi tiết Figma, tách `Phiên 1 (/figma-screen)` → `Phiên 2 (/connect-api)` → `Phiên 3 (/fe-review)` luôn ổn định và ít lỗi nhất.

---

## 5. Cẩm nang sử dụng & Mẫu Prompt cho cả 6 Skill

### 5.1. `/figma-screen` — Dựng màn hình từ Figma (Mock Only)
- **Dùng khi:** Cần biến thiết kế Figma thành màn hình giao diện sạch trước khi nối API.
- **Không dùng khi:** Không có Figma/layout spec, hoặc muốn nối API thật ngay (dùng `/build-feature`).

```text
/figma-screen
- Figma: https://figma.com/design/<fileKey>/<name>?node-id=<nodeId>
- Feature & Route: src/features/orders/ và src/routes/_authenticated/orders.tsx
- Luồng tương tác: Bảng đơn hàng (tìm kiếm, lọc trạng thái), modal tạo đơn mới, drawer xem chi tiết.
- Màn hình mục tiêu: Desktop >= 1280px và Mobile 375px.
```

### 5.2. `/build-feature` — Xây tính năng mới từ Spec & API (Không cần Figma)
- **Dùng khi:** Có yêu cầu nghiệp vụ + API contract (form master-detail, màn auth `/login` + `_authenticated`, trang cấu hình) mà không có Figma.
- **Không dùng khi:** Cần bám sát pixel của thiết kế Figma (dùng `/figma-screen`).

```text
/build-feature
- Màn hình & Route: Tạo/Sửa Phiếu Nhập Kho tại URL `/receipts/new` và `/receipts/$id/edit` (file route: `src/routes/_authenticated/receipts/new.tsx` và `$id.edit.tsx`)
- Nghiệp vụ:
  - Form master-detail thêm/xóa nhiều dòng sản phẩm (số lượng, đơn giá, tự tính thành tiền), mỗi dòng có Combobox tìm sản phẩm theo API.
  - Upload tối đa 3 file PDF/ảnh (xem trước, xóa file).
- API contract:
  - GET /api/products?q=<keyword> -> { items: [{ id, name, sku }] }
  - POST /api/receipts (multipart/form-data) -> trả Receipt hoặc 422 { errors: { "items.0.quantity": "..." } }
  - GET/PUT /api/receipts/:id
```

### 5.3. `/extract-component` — Tạo mới hoặc Tách component dùng lại
- **Dùng khi:**
  - **Tier 1 (`src/components/ui/`, `src/components/form/`, `src/components/`):** Tạo primitive chuẩn hoặc composite dùng ở ≥ 2 feature.
  - **Tier 2 (`src/features/<feature>/components/`):** Tách gọn một file feature đang quá dài (không bị gò bó bởi checklist thư viện nặng).

*Mẫu 1 — Tách từ code có sẵn (làm nhanh):*
```text
/extract-component làm luôn
- Nguồn tách: Khối bộ lọc ngày và trạng thái đang lặp ở src/features/orders/OrderFilters.tsx và src/features/invoices/InvoiceFilters.tsx
- Target: src/components/DateStatusFilter.tsx
- Áp dụng lại cho cả 2 file trên.
```

*Mẫu 2 — Tạo primitive mới từ Figma:*
```text
/extract-component
- Figma: https://figma.com/design/<fileKey>/<name>?node-id=<nodeId>
- Target: src/components/ui/StatusBadge.tsx
```

### 5.4. `/figma-polish` — Chỉnh UI/UX trên màn hình sẵn có
- **Dùng khi:** Đã có màn hình chạy được, cần căn chỉnh spacing, token màu, trạng thái `hover`/`focus-visible`/`loading`, overflow mobile theo Figma hoặc QA punchlist.
- **Lưu ý:** Mặc định **không sửa** `src/components/ui/*` hoặc global CSS tokens (nếu bắt buộc phải sửa, AI sẽ dừng hỏi riêng).

```text
/figma-polish
- Màn hình: src/features/orders/
- Nguồn đối chiếu: [Figma URL / ảnh chụp màn hình / danh sách QA]:
  1. Cột tổng tiền bị xuống dòng trên màn hình 1280px.
  2. Thanh toolbar sticky bị mất hiệu ứng dính khi cuộn bên trong Card bo góc.
  3. Modal tạo đơn trên mobile 375px bị che nút Lưu.
- Ràng buộc: Chỉ chỉnh trong src/features/orders/, không sửa src/components/ui/.
```

### 5.5. `/connect-api` — Nối API thật & Dọn `mock.ts`
- **Dùng khi:** Đã có màn hình UI (từ `/figma-screen`) đang dùng `mock.ts` và giờ muốn nối API thật.

```text
/connect-api
- Feature & Route: src/features/orders/ (xóa mock.ts) và src/routes/_authenticated/orders.tsx
- API contract:
  - GET /api/orders (params: page=1, limit=20, q, statuses[], dateFrom, dateTo — không gửi param rỗng) -> { items: Order[], total: number, page: number, limit: number }
  - GET /api/orders/:id -> Order
  - PATCH /api/orders/:id -> trả Order đầy đủ hoặc 422 { errors: { customerName: "..." } }
  - DELETE /api/orders/:id -> 204 No Content
  - GET /api/orders/export?... -> trả file CSV (Blob)
- Hành vi: Server-side pagination/filter đồng bộ URL searchParams, dùng modal Edit Order, toast khi xóa thành công.
```

### 5.6. `/fe-review` — Kiểm tra trước khi mở PR
- **Dùng khi:** Chuẩn bị commit hoặc mở PR.
- **Mặc định (`report-only`):** Tuyệt đối không sửa file repo, chỉ kiểm tra tĩnh + chạy lệnh đọc-chỉ (`tsc`, `oxlint`, `oxfmt --check`, `test`) và xuất báo cáo `Blocker` / `Warning` / `Verified`.

```text
/fe-review
Kiểm tra toàn bộ thay đổi hiện tại (hoặc so với nhánh develop) trước khi mình mở PR.
```

*(Hoặc nếu muốn AI tự sửa các Blocker an toàn trong phạm vi diff:)*
```text
/fe-review fix
Kiểm tra diff hiện tại và tự sửa các lỗi Blocker an toàn.
```

---

## 6. Cơ chế Plan vs. Làm thẳng (Tránh hỏi thừa mà vẫn an toàn)

| Tình huống | Hành vi mặc định của AI |
| :--- | :--- |
| Tạo màn hình/tính năng mới, khởi tạo kiến trúc, sửa `src/components/ui/*`, global tokens, router/HTTP setup | **Plan trước + STOP chờ duyệt** (bản plan 4 mục gọn theo Section 6) |
| Sửa bug rõ ràng 1–3 file, tách component nội bộ trong feature, nối 1 endpoint/sửa UI nhỏ, logic thuần không UI | **Làm thẳng** (không cần chờ duyệt plan) |
| Bạn gõ thêm `"làm thẳng"`, `"làm luôn"`, `"skip plan"`, `"go straight"` | **Làm thẳng** (bỏ qua bước chờ duyệt plan) |
| Thiếu Figma URL/spec, thiếu API endpoint/payload, hoặc buộc phải sửa `src/components/ui/*` khi chưa cho phép | **Luôn STOP và hỏi** (kể cả khi có `"làm thẳng"`) |

---

## 7. Các bẫy Frontend đã được bảo vệ & Cách tránh lỗi vận hành

### 7.1. Bẫy kỹ thuật tự động được kiểm soát
- **TanStack Router & Auth:** Kiểm tra `beforeLoad` (`isRedirect`/`isNotFound`), chặn open-redirect ở `?redirect=`, dọn cache + `await router.invalidate()` trước khi điều hướng login/logout, tách `notFound()` khỏi `errorComponent`, tái tạo `routeTree.gen.ts` đúng lúc.
- **URL `validateSearch`:** Ép `.int().min(1)` trước `.catch()`, chuẩn hóa mảng (không dùng `.catch([])` xóa mất tag hợp lệ), dùng `YYYY-MM-DD` thay cho `z.coerce.date()`, tránh `.catch()` ở root object làm bay toàn bộ filter khác khi `dateFrom > dateTo`.
- **TanStack Query & Blob:** `isLoading` (thay vì `isPending`) cho query dùng `skipToken`/`enabled`; `void prefetchQuery` cho danh sách có `keepPreviousData`; `await navigate(...)` trước `removeQueries` khi xóa; tách `queryKey` danh mục lookup với `staleTime` dài; debounce server-side search & async Combobox/lookup (~300ms, `replace: true`, không bounce khi reset URL); decode JSON error từ `Blob` + `URL.revokeObjectURL` khi Export CSV.
- **React Hook Form & `useFieldArray`:** Dùng `keyName: "fieldId"` + `key={field.fieldId}` khi item có `.id` từ backend (tránh trùng key `undefined` hoặc ghi đè `.id`), tính tổng bằng `useWatch`, chặn `Enter` trong Popover Combobox làm submit form, khóa thêm/xóa dòng khi `isPending`, map nested `422` an toàn không dùng `as any`.
- **UI/CSS & A11y:** Dùng `overflow-clip` thay `overflow-hidden` cho card bọc `position: sticky`; không lặp input stateful bằng `hidden md:block` / `md:hidden`; dùng `Slottable` + `type="button"` chỉ khi `!asChild`; kiểm tra `scrollWidth <= innerWidth`.

### 7.2. Thói quen sử dụng giúp đạt hiệu quả cao nhất
1. **Mỗi màn hình / bước lớn = 1 cuộc trò chuyện mới** (hoặc dùng `/compact` nếu hội thoại kéo dài) để tránh AI quên chi tiết do đầy context.
2. **Chọn đúng `Chế độ Contract` & đính kèm spec thực tế:**
   - Nếu làm **Fullstack với Backend NestJS template**, đặt `Chế độ Contract = nestjs-standard` trong [`api-contract-standards.md`](./api-contract-standards.md) để FE tự dùng bộ chuẩn đã khóa mà không cần hỏi lại, rồi sync `openapi.json` và dán bản Handoff Summary từ `/sync-contract` vào prompt `/connect-api` hoặc `/build-feature`.
   - Nếu **chỉ làm FE với team BE ngoài**, đặt `Chế độ Contract = external-be`, ghi các điểm khác biệt vào dòng `Override (BE ngoài)` trong [`api-contract-standards.md`](./api-contract-standards.md) và dán endpoint + JSON mẫu/OpenAPI spec vào prompt.
   - *(Mẹo nhanh: Nếu giữ `auto` ban đầu, bạn không cần sửa file tay — chỉ cần nêu rõ chuẩn đang dùng hoặc dán spec/OpenAPI vào prompt đầu tiên, AI sẽ tự cập nhật lại [`api-contract-standards.md`](./api-contract-standards.md) cho các phiên chat sau.)*
3. **Chỉ mở rộng thêm khi thật sự có nhu cầu lặp lại:**
   - Nếu AI hay hỏi lại cùng 1 mẫu code dự án (như format `422` riêng hoặc mẫu `http` client) từ 2 lần trở lên → lúc đó mới thêm file vào `references/` trong thư mục skill tương ứng.
   - Nếu sau này cần ép chạy lint/kiểm tra tự động sau mỗi lần sửa file → cấu hình thêm `.agents/hooks.json`.

---

## 8. Phát triển nhiều màn hình song song & Chia PR theo màn con

Nếu cần làm nhiều màn hình cùng lúc (qua `git worktree` hoặc `/teamwork`), hoặc chia 1 chức năng lớn thành nhiều PR nhỏ theo từng màn con (`list/`, `detail/`, `form/`), xem hướng dẫn chi tiết tại [`parallel-development-guide.md`](./parallel-development-guide.md).

---

## 9. Bàn giao khi hết token, đổi tài khoản hoặc ngắt phiên (`.handoff/`)

### 9.1. Cơ chế tự động lưu tiến độ (`.handoff/<feature>.md`)
Theo quy tắc ở Section 6 của [`.agents/rules/frontend.md`](../.agents/rules/frontend.md):
- **Áp dụng cho tác vụ có Plan** (`/figma-screen`, `/build-feature`, `/connect-api`, hoặc `/extract-component` / `/figma-polish` nhiều file) — **bỏ qua** với việc sửa nhỏ 1–3 file hoặc `"làm thẳng"`.
- Ngay khi bạn duyệt Plan xong, AI tự lưu **`.handoff/<feature>.md`** (bị `.gitignore` bỏ qua) chứa: skill đang chạy, nhánh Git, đầu vào gốc (Figma URL/`node-id` hoặc API contract), các quyết định đã chốt, và checklist `- [x]` / `- [ ]`.
- Sau mỗi bước hoàn tất, AI tự đánh dấu `[x]` vào file này. Nhờ vậy Plan và tiến độ không chỉ nằm trong chat cũ mà được lưu thẳng trên ổ cứng của workspace.

### 9.2. Quy trình 3 bước khi chuyển sang tài khoản mới
1. **Kiểm tra nhanh ở terminal tại thư mục đang làm:**
   ```bash
   git status -s
   pnpm check          # hoặc tsc --noEmit để biết phần sửa dở có đang lỗi không
   ```
   *(Nếu đã hoàn chỉnh 1 phần sạch sẽ trước đó thì nên `git commit` tạm dạng `wip(...)`; nếu đang sửa dở giữa file thì cứ giữ diff nguyên trạng để AI mới đọc thẳng `git diff`.)*
2. **Mở đúng workspace ở tài khoản mới & kiểm tra plugin:**
   - Mở đúng `<frontend-repo>/` (hoặc `.worktrees/<feature>/` nếu đang làm song song; không mở từ thư mục cha bên ngoài).
   - Kiểm tra plugin Figma (nếu đang chạy `/figma-screen` hoặc `/figma-polish`) đã đăng nhập ở tài khoản mới chưa, và bật lại `pnpm dev` nếu cần.
3. **Nhắn 1 câu bàn giao ngắn ở chat mới:**
   ```text
   Đọc .handoff/<feature>.md, kiểm tra git status và git diff rồi làm tiếp các mục [ ] còn lại theo đúng skill đang ghi trong file.
   ```
   *(Nếu bị ngắt đúng lúc đang chạy `/teamwork`, hãy chạy [`/fe-review`](../.agents/skills/fe-review/SKILL.md) trước để AI rà toàn bộ diff hiện tại rồi mới chạy tiếp phần còn thiếu.)*
