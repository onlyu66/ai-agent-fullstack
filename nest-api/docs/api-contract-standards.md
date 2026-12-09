# Hồ Sơ & Chuẩn Hợp Đồng API cho Backend (`<backend-repo>` — NestJS)

Tài liệu này định nghĩa chuẩn hợp đồng API mặc định của repo Backend NestJS (`<backend-repo>`, đổi tên từ template `nest-api` theo dự án thật). Hỗ trợ cả 2 trường hợp sử dụng:
- **Làm Fullstack (`vite-template`):** Phối hợp với repo Frontend Vite/React theo chuẩn template cùng bộ này (dùng ngay toàn bộ chuẩn mặc định ở Mục 1–5 để OpenAPI codegen, RHF `422`, TanStack Query/Table/Router, Upload/Export `Blob` và Auth khớp 1-1, không cần AI dừng hỏi lại).
- **Backend độc lập cho Client ngoài (`external-client`):** Phối hợp với **Next.js SSR, Nuxt, Angular, Mobile (React Native/Flutter), hoặc team FE/Public API khác** — dùng chuẩn mặc định nếu client chưa có spec riêng, hoặc ghi đè các yêu cầu đặc thù ở dòng **`Override (Client ngoài)`**.

> [!IMPORTANT]
> **Nguyên tắc hành xử theo `Chế độ Client`:**
> - Khi `Chế độ Client = vite-template`: Áp dụng trực tiếp toàn bộ **Chuẩn mặc định** bên dưới (khớp với `Chế độ Contract = nestjs-standard` ở repo FE).
> - Khi `Chế độ Client = external-client`: Đối chiếu spec của client ngoài trong prompt hoặc phần `Override (Client ngoài)`. Nếu mục bắt buộc còn trống hoặc chưa rõ yêu cầu của client (Auth Cookie vs `Bearer`, prefix, format phân trang/lỗi khi client ép chuẩn riêng) thì **STOP hỏi lại**.
> - Khi `Chế độ Client = auto` *(trạng thái template ban đầu)*: AI suy luận **chỉ từ `src/main.ts` / `src/app.setup.ts`, `openapi.json`, file này và prompt của bạn** (tuyệt đối KHÔNG dò tên thư mục anh em trên ổ cứng vì tên repo thật khác nhau và nằm ngoài sandbox). Nếu chưa rõ đang phục vụ `vite-template` hay `external-client` (hoặc thiếu Auth mode Cookie vs `Bearer`), **STOP hỏi ngắn trước khi code** (kể cả khi dùng `"làm thẳng"`). Ngay sau khi bạn xác nhận trong chat (hoặc khi bootstrap `src/main.ts` / `configureApp`), AI **tự cập nhật luôn `Chế độ Client`** (và các mục `Override (Client ngoài)` nếu có) trong file này để các phiên chat sau không phải hỏi lại.

---

## 0. Hồ sơ Client & Triển khai API (Điền 1 lần theo dự án)

- **Chế độ Client:** `auto` *(chọn 1: `vite-template` | `external-client` | `auto`)*
- **Loại Client & Auth thực tế:** `[e.g., Vite SPA (HttpOnly Cookie hoặc Bearer) / Next.js SSR / Mobile RN-Flutter (Bearer JWT + Refresh) / Public API]`
- **Prefix & Swagger (`openapi.json`):**
  - *Chuẩn mặc định (`vite-template` — Phương án A):* NestJS giữ global prefix (`/api` hoặc `/api/v1` qua `app.setGlobalPrefix`), không gọi `.addServer('/api')` trong `DocumentBuilder`, nên `openapi.json` xuất ra **đã bao gồm prefix** (VD: `/api/orders`, `/api/auth/login`). Client web/Vite dùng `VITE_API_BASE_URL=""` (qua proxy không strip `/api`) hoặc origin thuần (`https://api.example.com`) để tránh lặp `/api/api/...`.
  - *Override (`external-client`):* `[Để trống = giữ /api trong OpenAPI paths; ghi rõ nếu client/Next.js/API Gateway yêu cầu đổi sang /api/v1 hoặc bỏ global prefix]`
- **Nguồn sự thật OpenAPI:** Mọi endpoint đều khai báo DTO (`class-validator` + `@nestjs/swagger`) và xuất `openapi.json` qua script offline (VD `pnpm openapi:export`). Tuyệt đối không sửa tay `openapi.json`. Với repo FE đồng bộ, nên commit file codegen/snapshot ở phía client để CI/sandbox build độc lập không phụ thuộc repo BE gắn bên cạnh.

---

## 1. Quy ước HTTP Status & Envelope cơ bản

| Thao tác | Status mặc định | Payload thành công | Ghi chú đồng bộ Client |
| :--- | :--- | :--- | :--- |
| Lấy chi tiết / đọc tài nguyên | `200 OK` | JSON object entity (hoặc `{ data }` nếu thống nhất toàn app — mặc định trả trực tiếp entity rõ ràng trong OpenAPI) | Tránh trả `200` kèm `{ error }` — luôn dùng HTTP status chuẩn |
| Tạo mới (`POST`) | `201 Created` | JSON entity đầy đủ vừa tạo | Client invalidate list hoặc cập nhật cache |
| Hành động / Auth (`POST login`, `refresh`, `approve`...) | `200 OK` | Payload session hoặc entity sau action (`@HttpCode(200)`) | NestJS mặc định `@Post()` trả `201`, phải gắn `@HttpCode(HttpStatus.OK)` cho action không tạo resource mới |
| Cập nhật (`PUT`/`PATCH`) | `200 OK` (ưu tiên) hoặc `204` | Entity đầy đủ (ưu tiên) để client seed `detail(id)` vào cache, hoặc body rỗng nếu `204` | Với `204`, client fallback theo giá trị submit sau khi refetch |
| Xóa (`DELETE`) & Đăng xuất (`POST /auth/logout`) | `204 No Content` | **Body rỗng** (`@HttpCode(204)`) | Client không parse JSON khi status là `204` / `content-length: 0` |
| Không tìm thấy | `404 Not Found` | Standard Error JSON | Client kích hoạt `notFound()` hoặc state không tìm thấy |

- *Override (Client ngoài):* `[Để trống = theo bảng mặc định; VD: client yêu cầu bọc { data, message } hoặc DELETE trả 200 { deleted: true }]`

---

## 2. Chuẩn Lỗi `422` & Standard Error Envelope

### 2.1. Validation Errors (`422 Unprocessable Entity`)
NestJS **mặc định trả `400`** với `message: string[]`. Theo chuẩn mặc định, global `ValidationPipe` trong `<backend-repo>` cấu hình `errorHttpStatusCode: 422` và `exceptionFactory` trả JSON theo từng field (Global Exception Filter phải **giữ nguyên trường `errors`** cho lỗi `422`, không cắt bỏ khi chuẩn hóa `{ statusCode, code, message }`):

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

**Quy tắc khóa cứng (mặc định):**
- Key trong `errors` dùng đúng tên thuộc tính JSON (camelCase) và nối nested/array bằng dấu chấm + chỉ số (`items.0.quantity`, `shippingAddress.city`).
- Lỗi cấp mảng (ví dụ mảng `items` không được rỗng) dùng key tên mảng (`items`); với client `vite-template` (RHF), FE map key cấp mảng này vào `items.root` (`form.setError("items.root", ...)`) để hiển thị ở `errors.items?.root`.
- Mỗi field trả `string` thông báo rõ ràng (lấy constraint chính đầu tiên hoặc ghép gọn, hoặc `string[]` nếu toàn app chọn mảng — mặc định ưu tiên `string`).
- Lỗi không gắn riêng field nào (hoặc lỗi nghiệp vụ tổng quát) để ở `message` (RHF hiển thị ở `formState.errors.root`).

- *Override (Client ngoài):* `[Để trống = theo chuẩn 422 mặc định; ghi rõ nếu client ngoài yêu cầu HTTP 400 hoặc RFC 7807 / mảng [{ field, message }]]`

### 2.2. Non-Validation Errors (`400`, `401`, `403`, `404`, `409`, `500`)
```json
{
  "statusCode": 409,
  "code": "RECEIPT_ALREADY_APPROVED",
  "message": "Receipt has already been approved"
}
```
- `code`: mã lỗi ổn định dạng `UPPER_SNAKE_CASE` để client i18n hoặc rẽ nhánh xử lý nếu cần.
- `message`: thông điệp an toàn hiển thị cho người dùng (không lộ stack trace hay câu SQL trong môi trường non-dev).
- *Override (Client ngoài):* `[Để trống = theo chuẩn mặc định]`

---

## 3. Phân trang, Tìm kiếm, Sắp xếp & Bộ lọc (`GET` List)

### 3.1. Query Params chuẩn
- `page`: số nguyên `>= 1` (**1-based**, mặc định `1`).
- `limit`: số nguyên `>= 1` (mặc định `20`, BE giới hạn trần ví dụ `max: 100`).
- `q`: từ khóa tìm kiếm (BE tự `trim()`; client không cần gửi `q=""`).
- `sortBy` & `sortOrder` (`asc` | `desc`): **BE bắt buộc đối chiếu allowlist/enum hợp lệ**, không nhận chuỗi cột thô truyền thẳng vào query.
- **Mảng filter** (VD `statuses`):
  - Chuẩn URL: lặp tham số (`?statuses=draft&statuses=paid`) hoặc 1 giá trị (`?statuses=draft`).
  - DTO NestJS dùng `@Transform` chuẩn hóa giá trị đơn thành mảng `[value]` và validate từng phần tử bằng `@IsEnum(..., { each: true })`.
- **Lọc theo ngày (`dateFrom`, `dateTo`):**
  - Truyền chuỗi lịch `YYYY-MM-DD` hợp lệ theo lịch thật (không chỉ khớp regex — tránh `"2026-02-31"` lọt xuống DB gây `500`; kiểm `dateFrom <= dateTo`).
  - BE quy đổi ranh giới đầu/cuối ngày theo múi giờ nghiệp vụ/UTC đã thống nhất trước khi truy vấn DB.
  - Mọi timestamp trong JSON response/payload dùng **ISO-8601 UTC** (VD `2026-12-08T09:30:00.000Z`).
- *Override (Client ngoài):* `[Để trống = theo chuẩn mặc định; VD: 0-based page & size, cursor, hoặc ?statuses=a,b]`

### 3.2. Paginated Response Envelope
```json
{
  "items": [],
  "total": 42,
  "page": 1,
  "limit": 20
}
```
*(Trường `items` và `total` mặc định đặt ở cấp gốc để khớp trực tiếp với TanStack Table `rowCount` ở `vite-template` và gọn cho mọi client.)*
- *Override (Client ngoài):* `[Để trống = theo chuẩn mặc định; VD: { data, meta: { total } } hoặc { content, totalElements }]`

### 3.3. Lookup / Combobox & Edit Hydration
- Endpoint lookup (VD `GET /api/products?q=<keyword>&limit=20`) trả tối thiểu `{ items: [{ id, label, ... }] }` (hoặc `{ id, name, sku }`).
- Endpoint chi tiết (`GET /api/<resource>/:id`) **nên trả kèm object tham chiếu rút gọn** (VD `supplier: { id, name }`, `product: { id, name, sku }`) cho các trường chọn bằng Async Combobox để màn Edit ở client hydrate đúng label ngay lần render đầu mà không cần gọi thêm query phụ.
- *Override (Client ngoài):* `[Để trống = theo chuẩn mặc định]`

---

## 4. Upload File (`multipart/form-data`) & Export (`Blob`)

1. **Upload nhiều trường + file (`multipart/form-data`):**
   - Client gửi `FormData` (không gán cứng `Content-Type: application/json`, để client/trình duyệt tự sinh `boundary`).
   - Nếu chọn **pre-upload** (`POST /api/uploads` → `{ id, url, filename, mimeType, size }`): form Create/Edit gửi JSON chứa ID tệp đính kèm hiện có và tệp mới, tránh trộn multipart với nested JSON array.
   - Nếu gửi trực tiếp `multipart/form-data` kèm `items` nested: parse chuỗi JSON/bracket trong NestJS DTO (`@Transform`) an toàn (lỗi JSON sai cú pháp phải trả `422`, không để văng `500 SyntaxError`) và ràng buộc MIME/dung lượng/số lượng qua `ParseFilePipe`.
2. **Download / Export (`GET /api/.../export`):**
   - Trả stream binary với `Content-Type` chính xác (`text/csv; charset=utf-8`, `application/vnd.openxmlformats-officedocument...`, v.v.) và `Content-Disposition: attachment; filename="report.csv"`.
   - Với browser client khác origin, NestJS CORS **phải bật `exposedHeaders: ['Content-Disposition']`** để FE đọc được tên file.
   - Khi export gặp lỗi (`400`/`403`/`404`/`422`/`500`), BE trả JSON lỗi chuẩn (như Mục 2) để client đọc thông báo lỗi chính xác.
- *Override (Client ngoài):* `[Để trống = theo chuẩn mặc định; VD: Mobile tải file qua pre-signed URL]`

---

## 5. Auth & CORS Theo Từng Loại Client

1. **CORS (cho Browser Client như Vite SPA / Next.js gọi từ trình duyệt):**
   - Đọc danh sách `CORS_ORIGIN` từ env (cho phép nhiều local port khi dev song song bằng `.worktrees/`, ví dụ `5173`, `5174`, `5175`), bật `credentials: true` nếu dùng cookie, và expose `Content-Disposition`.
   - Với API thuần **Mobile / Server-to-Server** không gọi từ trình duyệt: không mở `origin: '*'` kèm `credentials: true`; giữ CORS chặt theo policy bảo mật của hệ thống.
2. **Đặc thù theo loại Client:**
   - **Browser SPA (`vite-template` / Vue / Angular):** Hỗ trợ HttpOnly Cookie + CSRF/CORS hoặc `Bearer` token.
   - **Mobile (`React Native` / `Flutter`):** Dùng **`Bearer Access Token + Refresh Token`** qua JSON body + header `Authorization: Bearer ...` (không phụ thuộc cookie trình duyệt hay Vite proxy).
   - **Next.js (App Router / SSR):** Lưu ý forward `Cookie` hoặc `Authorization` khi Server Components / Route Handlers gọi server-to-server sang NestJS; tránh trùng prefix `/api` nếu Next.js tự có `/api/*` Route Handlers trên cùng domain.
3. **Bộ endpoint Auth tối thiểu:**
   - `POST /api/auth/login` → `200 OK` (`@Public()`, `@HttpCode(200)`), trả thông tin session/user (và token hoặc set HttpOnly cookie).
   - `GET /api/auth/me` → trả user hiện tại (`200`) hoặc `401`.
   - `POST /api/auth/refresh` (nếu có refresh token) → `200 OK` (`@Public()`, `@HttpCode(200)`), hoặc `401` khi hết hạn; browser client chỉ retry 1 lần (single-flight) và không loop lại khi `/auth/refresh` hoặc `/auth/login` trả `401`.
   - `POST /api/auth/logout` → `204 No Content` (`@HttpCode(204)`), xóa cookie/thu hồi refresh token.
- *Override (Client ngoài):* `[Để trống = theo chuẩn mặc định]`
