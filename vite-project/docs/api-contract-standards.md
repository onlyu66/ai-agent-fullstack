# Hồ Sơ & Chuẩn Giao Tiếp API cho Frontend (`<frontend-repo>`)

Tài liệu này dùng để ghi nhận **hợp đồng API thực tế** cho repo Frontend (`<frontend-repo>`, đổi tên từ template `vite-project` theo dự án thật). Hỗ trợ cả 2 trường hợp sử dụng:
- **Làm Fullstack (`nestjs-standard`):** Phối hợp với Backend NestJS theo chuẩn template cùng bộ này (dùng ngay chuẩn mặc định ở Mục 1–5, không cần AI dừng hỏi lại).
- **Chỉ làm Frontend (`external-be`):** Phối hợp với team Backend khác (Java Spring, Go, Laravel, hoặc NestJS chuẩn riêng) bằng cách ghi đè các mục khác biệt ở dòng **`Override (BE ngoài)`**.

> [!IMPORTANT]
> **Nguyên tắc hành xử theo `Chế độ Contract`:**
> - Khi `Chế độ Contract = nestjs-standard`: Áp dụng trực tiếp toàn bộ **Chuẩn mặc định** bên dưới (trừ khi prompt hoặc `openapi.json` cụ thể ghi khác).
> - Khi `Chế độ Contract = external-be`: Đối chiếu `openapi.json`/Swagger/JSON mẫu trong prompt hoặc phần `Override (BE ngoài)`. Nếu mục bắt buộc còn trống và chưa có trong OpenAPI/prompt thì **STOP hỏi lại**.
> - Khi `Chế độ Contract = auto` *(trạng thái template ban đầu)*: AI suy luận **chỉ từ `openapi.json`, `src/lib/` trong repo FE hiện tại và prompt** (tuyệt đối KHÔNG dò tên thư mục anh em trên ổ cứng vì tên repo thật khác nhau và nằm ngoài sandbox). Nếu vẫn chưa rõ đang dùng `nestjs-standard` hay `external-be`, **STOP hỏi đúng 1 câu ngắn** trước khi code (kể cả khi dùng `"làm thẳng"`). Ngay sau khi bạn xác nhận trong chat (hoặc khi AI bootstrap `src/lib/` / sync OpenAPI lần đầu), AI **tự cập nhật luôn `Chế độ Contract`** (và các mục `Override (BE ngoài)` nếu có) trong file này để các phiên chat sau không phải hỏi lại.

---

## 0. Hồ sơ kết nối Backend (Điền 1 lần theo dự án)

- **Chế độ Contract:** `auto` *(chọn 1: `nestjs-standard` | `external-be` | `auto`)*
- **Nguồn Contract:** `[e.g., Swagger URL / openapi.json (file snapshot trong repo) -> src/lib/api/generated.ts via pnpm openapi:sync, hoặc JSON spec trong prompt]` *(tuyệt đối không sửa tay file codegen; nên commit file sinh/snapshot để FE CI build độc lập)*
- **Base URL & Prefix (Chống lặp `/api/api/...`):**
  - *Chuẩn mặc định (`nestjs-standard` — Phương án A):* OpenAPI path **đã bao gồm prefix `/api/...`** (từ `app.setGlobalPrefix('api')` của NestJS), nên `VITE_API_BASE_URL=""` (chuỗi rỗng khi chạy qua Vite proxy forward `/api`, **không** strip `/api`; schema validate env phải cho phép `""` hoặc fallback `""`, tránh dùng `.min(1)`/`.url()` gây crash lúc boot local) hoặc origin thuần (`https://api.example.com`, **không** gắn `/api` ở cuối).
  - *Override (`external-be`):* Nếu OpenAPI path của BE ngoài **đã kèm** `/api` (hoặc `/api/v1`) thì vẫn giữ `VITE_API_BASE_URL=""` (qua proxy) hoặc origin thuần; **chỉ** đặt `VITE_API_BASE_URL=/api` (hoặc prefix riêng) khi path trong spec/endpoint **chưa kèm** prefix. Tuyệt đối không để ghép thành `/api/api/...`.
- **Auth & Session:** `[e.g., HttpOnly Cookie + POST /api/auth/refresh + GET /api/auth/me — hoặc Bearer Token + refresh]`

---

## 1. Quy ước HTTP Status & Response Envelope

- **Success wrapper:**
  - *Chuẩn mặc định (`nestjs-standard`):* `200 OK` trả trực tiếp JSON entity/object rõ ràng trong OpenAPI (không trả `200` kèm `{ error }`).
  - *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định; nếu khác ghi rõ VD: bọc { data, message }]`
- **Tạo mới (`POST`):**
  - *Chuẩn mặc định (`nestjs-standard`):* `201 Created` trả JSON entity đầy đủ vừa tạo.
  - *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định]`
- **Cập nhật (`PUT`/`PATCH`):**
  - *Chuẩn mặc định (`nestjs-standard`):* `200 OK` (ưu tiên) trả entity đầy đủ để FE seed `detail(id)` bằng `setQueryData`, hoặc `204 No Content` (FE fallback theo giá trị submit sau `invalidateQueries`).
  - *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định]`
- **Xóa (`DELETE`):**
  - *Chuẩn mặc định (`nestjs-standard`):* `204 No Content` với **body rỗng** *(HTTP client ở `src/lib/` luôn xử lý an toàn `204` / `content-length: 0` không parse JSON)*.
  - *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định; VD: 200 OK { deleted: true }]`
- **Không tìm thấy (`404`):** `404 Not Found` trả Standard Error JSON → FE kích hoạt `notFound()` hoặc trạng thái not-found.

---

## 2. Chuẩn lỗi Validation & Business Error

- **Validation Error:**
  - *Chuẩn mặc định (`nestjs-standard`):* HTTP **`422 Unprocessable Entity`**:
    ```json
    {
      "statusCode": 422,
      "message": "Validation failed",
      "errors": {
        "customerName": "Customer name is required",
        "items.0.quantity": "Quantity must be at least 1"
      }
    }
    ```
    Key dùng tên thuộc tính camelCase + chấm chỉ số mảng (`items.0.quantity`); lỗi cấp mảng dùng key tên mảng (`"items"`), mapper FE dịch sang `form.setError("items.root", ...)` để UI đọc ở `errors.items?.root?.message`. Lỗi tổng quát nằm ở `message` (`formState.errors.root`).
  - *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định; VD: HTTP 400 { message: [...] } hoặc [{ field, message }]]`
- **Non-Validation Error (`400`/`401`/`403`/`404`/`409`/`500`):**
  - *Chuẩn mặc định (`nestjs-standard`):* `{ "statusCode": 409, "code": "UPPER_SNAKE_CASE", "message": "..." }` (không lộ stack trace/SQL).
  - *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định]`
- **Quy tắc bắt buộc phía FE (`src/lib/`):**
  - HTTP client và error mapper chuẩn hóa lỗi về cấu trúc thống nhất để RHF map vào `form.setError` (`FieldPath`, gồm mảng lồng nhau và `items.root`) và phần chưa map / lỗi chung đưa vào `formState.errors.root`.
  - Lỗi `401` / hết phiên thực hiện refresh single-flight (nếu có) hoặc xóa auth cache + `await router.invalidate()` trước khi về `/login` (bỏ qua luồng refresh/redirect khi `401` phát sinh từ chính `/auth/login` hoặc `/auth/refresh`).

---

## 3. Phân trang, Bộ lọc & Lookup (`GET` List)

- **Chỉ số trang, sắp xếp & giới hạn:**
  - *Chuẩn mặc định (`nestjs-standard`):* `page >= 1` (**1-based**, mặc định `1`), `limit >= 1` (mặc định `20`, trần server `<= 100`), `q` (không gửi `q=""`), `sortBy` & `sortOrder` (`asc` | `desc`). FE luôn quy đổi 0-based `pageIndex` của TanStack Table ↔ `page` tại `queries.ts` / `validateSearch`.
  - *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định; VD: 0-based page & size, hoặc cursor/offset]`
- **Response phân trang:**
  - *Chuẩn mặc định (`nestjs-standard`):* `{ "items": [], "total": 42, "page": 1, "limit": 20 }`.
  - *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định; VD: { data, meta: { total } } hoặc { content, totalElements }]`
- **Bộ lọc mảng (`statuses`):**
  - *Chuẩn mặc định (`nestjs-standard`):* Lặp tham số URL `?statuses=draft&statuses=paid` hoặc 1 giá trị `?statuses=draft`. *(Nếu dùng Axios v1+, bắt buộc cấu hình `paramsSerializer: { indexes: null }` để không bị tự gắn `[]` thành `?statuses[]=draft`.)*
  - *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định; VD: ?statuses=a,b]`
- **Ngày & Thời gian:**
  - *Chuẩn mặc định (`nestjs-standard`):* `dateFrom`, `dateTo` dạng chuỗi lịch `YYYY-MM-DD` (FE validate lịch thật và `dateFrom <= dateTo`, không dùng `z.coerce.date()`); timestamp JSON dùng **ISO-8601 UTC**.
  - *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định]`
- **Lookup / Async Combobox & Edit Hydration:**
  - *Chuẩn mặc định (`nestjs-standard`):* Lookup (VD `GET /api/products?q=<keyword>&limit=20`) trả tối thiểu `{ items: [{ id, label, ... }] }` (hoặc `{ id, name, sku }`); `GET /api/<resource>/:id` trả kèm object tham chiếu rút gọn (`supplier: { id, name }`) để Edit-mode Async Combobox hydrate label ngay.
  - *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định; nếu GET /:id chỉ trả ID thì ghi chú FE cần query phụ để lấy label]`

---

## 4. Upload File (`multipart/form-data`) & Export (`Blob`)

- **Upload:**
  - *Chuẩn mặc định (`nestjs-standard`):* Gửi `FormData` trực tiếp (không gán cứng `Content-Type: application/json`) hoặc pre-upload `POST /api/uploads` → `{ id, url, filename, mimeType, size }`.
  - *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định]`
- **Download / Export (`responseType: 'blob'`):**
  - *Chuẩn mặc định (`nestjs-standard`):* BE trả binary kèm `Content-Disposition: attachment; filename="..."` + CORS bật `exposedHeaders: ['Content-Disposition']`; lỗi `4xx`/`5xx` trả JSON chuẩn.
  - *Quy tắc phía FE:* Quản lý `AbortController`, khóa nút bằng `isPending`, trích tên file từ `Content-Disposition`, giải phóng `URL.createObjectURL`, và decode JSON error bằng `await blob.text()` khi nhận `4xx`/`5xx`.
  - *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định]`

---

## 5. Auth Endpoints Tối Thiểu

- *Chuẩn mặc định (`nestjs-standard`):* `POST /api/auth/login` (`200 OK`), `GET /api/auth/me` (`200 OK` / `401`), `POST /api/auth/refresh` (`200 OK` / `401`), `POST /api/auth/logout` (`204 No Content`), CORS bật `credentials: true` khi dùng cookie.
- *Override (BE ngoài):* `[Để trống = theo chuẩn mặc định]`

---

## 6. Nguyên tắc Adapter ở FE

Giữ UI components và domain types trong `src/features/<feature>/` sạch sẽ và ổn định. Mọi khác biệt kỹ thuật từ BE (`snake_case` ↔ `camelCase`, wrapper `{ data }`/`{ content }`, 0-based ↔ 1-based, chuẩn lỗi riêng) được cô lập hoàn toàn tại `src/lib/` HTTP client và pure DTO mappers trong `queries.ts` / `schema.ts`.
