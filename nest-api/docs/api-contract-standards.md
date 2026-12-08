# Chuẩn Hợp Đồng API Giữa Backend (NestJS) và Frontend (Vite/React)

Tài liệu này khóa cứng giao ước chung giữa 2 repo tách rời (`<backend-repo>` dùng NestJS và `<frontend-repo>` dùng Vite/React) để OpenAPI codegen, React Hook Form (`422`), TanStack Query/Table/Router (`searchParams`), Upload/Export (`Blob`) và Auth hoạt động đồng bộ mà không cần sửa tay giữa 2 bên.

---

## 1. Nguồn sự thật duy nhất: OpenAPI Codegen

1. **Backend (`<backend-repo>`) giữ quyền sở hữu schema:** Mọi endpoint đều khai báo DTO (`class-validator` + `@nestjs/swagger`) và xuất ra `openapi.json` (ví dụ qua script `openapi:export`).
2. **Frontend (`<frontend-repo>`) sinh type tự động & build độc lập:** Codegen (`openapi-typescript` hoặc client generator của repo) đọc `openapi.json` (từ đường dẫn tới repo Backend trên máy, Swagger URL local hoặc bản snapshot copy vào repo FE) để sinh type/client read-only (ví dụ `src/lib/api/generated.ts`). **Tuyệt đối không sửa tay file codegen.** Nên commit file type đã sinh (hoặc snapshot `openapi.json`) trong `<frontend-repo>` để CI và sandbox của FE vẫn typecheck/build độc lập khi không gắn repo Backend bên cạnh.
3. **Quy ước Prefix `/api` & `VITE_API_BASE_URL` (Chống lỗi `/api/api/...`):**
   - NestJS giữ global prefix (mặc định `/api` hoặc `/api/v1` qua `app.setGlobalPrefix`), nên các path xuất ra trong `openapi.json` **đã bao gồm sẵn prefix** (VD: `/api/orders`, `/api/auth/login`). *(Lưu ý: phía NestJS **không** gọi `.addServer('/api')` trong `DocumentBuilder` khi path đã có prefix để tránh Swagger UI / codegen tạo thành `/api/api/...`.)*
   - Do đó, ở FE **không hardcode host/port** và cấu hình `VITE_API_BASE_URL` theo nguyên tắc **không nhân đôi prefix**:
     - Khi dev qua Vite proxy (`server.proxy['/api']` forward sang Backend, **không** rewrite/strip `/api`): để `VITE_API_BASE_URL=""` (chuỗi rỗng).
     - Khi deploy tách domain: đặt `VITE_API_BASE_URL` là origin thuần (VD: `https://api.example.com`, **không** gắn `/api` ở đuôi).
     - *(Tuyệt đối không đặt `VITE_API_BASE_URL=/api` khi path trong OpenAPI/codegen đã bắt đầu bằng `/api/...`, tránh tạo request `/api/api/...`.)*

---

## 2. Quy ước HTTP Status & Envelope cơ bản

| Thao tác | Status | Payload thành công | Ghi chú đồng bộ FE |
| :--- | :--- | :--- | :--- |
| Lấy chi tiết / đọc tài nguyên | `200 OK` | JSON object entity (hoặc `{ data }` nếu thống nhất toàn app — mặc định trả trực tiếp entity/shape rõ ràng trong OpenAPI) | Tránh trả `200` kèm `{ error }` — luôn dùng HTTP status chuẩn |
| Tạo mới (`POST`) | `201 Created` | JSON entity đầy đủ vừa tạo | FE invalidate `lists()` hoặc cập nhật cache |
| Hành động / Auth (`POST login`, `refresh`, `approve`...) | `200 OK` | Payload session hoặc entity sau action (`@HttpCode(200)`) | NestJS mặc định `@Post()` trả `201`, phải gắn `@HttpCode(HttpStatus.OK)` cho action không tạo resource mới |
| Cập nhật (`PUT`/`PATCH`) | `200 OK` (ưu tiên) hoặc `204` | Entity đầy đủ (ưu tiên) để FE seed `detail(id)` bằng `setQueryData`, hoặc body rỗng nếu `204` | Với `204`, FE giữ/fallback theo giá trị submit sau `invalidateQueries` |
| Xóa (`DELETE`) & Đăng xuất (`POST /auth/logout`) | `204 No Content` | **Body rỗng** (`@HttpCode(204)`) | HTTP client FE bắt buộc xử lý `204` / `content-length: 0` không parse JSON |
| Không tìm thấy | `404 Not Found` | Standard Error JSON | FE kích hoạt `notFound()` hoặc state không tìm thấy |

---

## 3. Chuẩn Lỗi `422` & Standard Error Envelope

### 3.1. Validation Errors (`422 Unprocessable Entity`)
NestJS **mặc định trả `400`** với `message: string[]`. Để khớp với RHF `form.setError` ở FE, global `ValidationPipe` trong `<backend-repo>` phải cấu hình `errorHttpStatusCode: 422` và `exceptionFactory` trả JSON theo từng field (Global Exception Filter phải **giữ nguyên trường `errors`** cho lỗi `422`, không cắt bỏ khi chuẩn hóa `{ statusCode, code, message }`):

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

**Quy tắc khóa cứng:**
- Key trong `errors` dùng đúng tên thuộc tính JSON (camelCase) và nối nested/array bằng dấu chấm + chỉ số (`items.0.quantity`, `shippingAddress.city`).
- Lỗi cấp mảng (ví dụ mảng `items` không được rỗng) dùng key tên mảng (`items`); bên FE map key cấp mảng này vào `items.root` (`form.setError("items.root", ...)`) để hiển thị ở `errors.items?.root`.
- Mỗi field trả `string` thông báo rõ ràng (lấy constraint chính đầu tiên hoặc ghép gọn, hoặc `string[]` nếu toàn app chọn mảng — mặc định ưu tiên `string`).
- Lỗi không gắn riêng field nào (hoặc lỗi nghiệp vụ tổng quát) để ở `message` (FE hiển thị ở `formState.errors.root`).

### 3.2. Non-Validation Errors (`400`, `401`, `403`, `404`, `409`, `500`)
```json
{
  "statusCode": 409,
  "code": "RECEIPT_ALREADY_APPROVED",
  "message": "Receipt has already been approved"
}
```
- `code`: mã lỗi ổn định dạng `UPPER_SNAKE_CASE` để FE có thể i18n hoặc rẽ nhánh xử lý nếu cần.
- `message`: thông điệp an toàn hiển thị cho người dùng (không lộ stack trace hay câu SQL trong môi trường non-dev).

---

## 4. Phân trang, Tìm kiếm, Sắp xếp & Bộ lọc (`GET` List)

### 4.1. Query Params chuẩn
- `page`: số nguyên `>= 1` (**1-based**, mặc định `1`). FE tự quy đổi `pageIndex` (0-based) ↔ `page` (1-based).
- `limit`: số nguyên `>= 1` (mặc định `20`, BE giới hạn trần ví dụ `max: 100`).
- `q`: từ khóa tìm kiếm (BE tự `trim()`; FE không gửi `q=""`).
- `sortBy` & `sortOrder` (`asc` | `desc`): **BE bắt buộc đối chiếu allowlist/enum hợp lệ**, không nhận chuỗi cột thô truyền thẳng vào query.
- **Mảng filter** (VD `statuses`):
  - Chuẩn URL: lặp tham số (`?statuses=draft&statuses=paid`) hoặc 1 giá trị (`?statuses=draft`).
  - DTO NestJS dùng `@Transform` chuẩn hóa giá trị đơn thành mảng `[value]` và validate từng phần tử bằng `@IsEnum(..., { each: true })` (tương ứng chuẩn lọc từng phần tử của `validateSearch` bên FE).
- **Lọc theo ngày (`dateFrom`, `dateTo`):**
  - Truyền chuỗi lịch `YYYY-MM-DD` hợp lệ theo lịch thật (không chỉ khớp regex — tránh `"2026-02-31"` lọt xuống DB gây `500`; kiểm `dateFrom <= dateTo`, FE không dùng `z.coerce.date()`).
  - BE quy đổi ranh giới đầu/cuối ngày theo múi giờ nghiệp vụ/UTC đã thống nhất trước khi truy vấn DB.
  - Mọi timestamp trong JSON response/payload dùng **ISO-8601 UTC** (VD `2026-12-08T09:30:00.000Z`).

### 4.2. Paginated Response Envelope
```json
{
  "items": [],
  "total": 42,
  "page": 1,
  "limit": 20
}
```
*(Trường `items` và `total` là bắt buộc ở cấp gốc để khớp trực tiếp với TanStack Table `rowCount` và các ví dụ `/connect-api` / `/build-feature`.)*

### 4.3. Lookup / Combobox & Edit Hydration
- Endpoint lookup (VD `GET /api/products?q=<keyword>&limit=20`) trả tối thiểu `{ items: [{ id, label, ... }] }` (hoặc `{ id, name, sku }`).
- Endpoint chi tiết (`GET /api/<resource>/:id`) **nên trả kèm object tham chiếu rút gọn** (VD `supplier: { id, name }`, `product: { id, name, sku }`) cho các trường chọn bằng Async Combobox để màn Edit ở FE hydrate đúng label ngay lần render đầu mà không cần gọi thêm query phụ.

---

## 5. Upload File (`multipart/form-data`) & Export (`Blob`)

1. **Upload nhiều trường + file (`multipart/form-data`):**
   - FE gửi `FormData` (không gán cứng `Content-Type: application/json`, để trình duyệt tự sinh `boundary`).
   - Nếu chọn **pre-upload** (`POST /api/uploads` → `{ id, url, filename, mimeType, size }`): form Create/Edit gửi JSON chứa ID tệp đính kèm hiện có và tệp mới, tránh trộn multipart với nested JSON array.
   - Nếu gửi trực tiếp `multipart/form-data` kèm `items` nested: parse chuỗi JSON/bracket trong NestJS DTO (`@Transform`) an toàn (lỗi JSON sai cú pháp phải trả `422`, không để văng `500 SyntaxError`) và ràng buộc MIME/dung lượng/số lượng qua `ParseFilePipe`.
2. **Download / Export (`GET /api/.../export`):**
   - Trả stream binary với `Content-Type` chính xác (`text/csv; charset=utf-8`, `application/vnd.openxmlformats-officedocument...`, v.v.) và `Content-Disposition: attachment; filename="report.csv"`.
   - NestJS CORS **phải bật `exposedHeaders: ['Content-Disposition']`** để FE ở origin/port khác đọc được tên file.
   - Khi export gặp lỗi (`400`/`403`/`404`/`422`/`500`), BE trả JSON lỗi chuẩn (như Mục 3) để client `responseType: 'blob'` ở FE đọc `await blob.text()` và parse thông báo chính xác.

---

## 6. Auth & CORS Giữa 2 Origin / Port

1. **CORS:** NestJS đọc danh sách `CORS_ORIGIN` từ env (cho phép nhiều local port khi dev song song bằng `.worktrees/`, ví dụ `5173`, `5174`, `5175`), bật `credentials: true` nếu dùng cookie, và expose `Content-Disposition`.
2. **Bộ endpoint Auth tối thiểu:**
   - `POST /api/auth/login` → `200 OK` (`@Public()`, `@HttpCode(200)`), trả thông tin session/user (và token hoặc set HttpOnly cookie).
   - `GET /api/auth/me` → trả user hiện tại (`200`) hoặc `401` (dùng cho `beforeLoad` / auth query).
   - `POST /api/auth/refresh` (nếu có refresh token) → `200 OK` (`@Public()`, `@HttpCode(200)`), hoặc `401` khi hết hạn; FE chỉ retry 1 lần (single-flight) và không loop lại khi `/auth/refresh` hoặc `/auth/login` trả `401`.
   - `POST /api/auth/logout` → `204 No Content` (`@HttpCode(204)`), xóa cookie/thu hồi refresh token; FE xóa cache auth/private rồi `await router.invalidate()` trước khi về `/login`.
